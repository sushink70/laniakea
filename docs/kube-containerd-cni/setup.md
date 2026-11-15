# Docker + Kubernetes on Ubuntu for learning CNI

Kubernetes no longer uses Docker as its runtime (dockershim was removed in v1.24). It uses **containerd**, which Docker installs anyway. So the setup is: install Docker for building and running containers, and use containerd as the Kubernetes runtime.

This assumes Ubuntu 22.04 or 24.04 with at least 2 CPUs, 2 GB RAM (4 GB is better), and sudo access. A VM or a spare machine is better than your daily laptop.

## 1. Prepare the system

```bash
sudo apt update && sudo apt upgrade -y

# Kubernetes requires swap off
sudo swapoff -a
sudo sed -i '/ swap / s/^/#/' /etc/fstab

# Kernel modules needed for pod networking
cat <<EOF | sudo tee /etc/modules-load.d/k8s.conf
overlay
br_netfilter
EOF
sudo modprobe overlay
sudo modprobe br_netfilter

# Sysctl settings
cat <<EOF | sudo tee /etc/sysctl.d/k8s.conf
net.bridge.bridge-nf-call-iptables  = 1
net.bridge.bridge-nf-call-ip6tables = 1
net.ipv4.ip_forward                 = 1
EOF
sudo sysctl --system
```

## 2. Install Docker (includes containerd)

```bash
sudo apt install -y ca-certificates curl gnupg
sudo install -m 0755 -d /etc/apt/keyrings
curl -fsSL https://download.docker.com/linux/ubuntu/gpg | sudo gpg --dearmor -o /etc/apt/keyrings/docker.gpg
echo "deb [arch=$(dpkg --print-architecture) signed-by=/etc/apt/keyrings/docker.gpg] https://download.docker.com/linux/ubuntu $(. /etc/os-release && echo $VERSION_CODENAME) stable" | sudo tee /etc/apt/sources.list.d/docker.list
sudo apt update
sudo apt install -y docker-ce docker-ce-cli containerd.io docker-buildx-plugin docker-compose-plugin

sudo usermod -aG docker $USER   # log out/in afterwards
docker run hello-world
```

## 3. Configure containerd for Kubernetes

```bash
sudo containerd config default | sudo tee /etc/containerd/config.toml
sudo sed -i 's/SystemdCgroup = false/SystemdCgroup = true/' /etc/containerd/config.toml
sudo systemctl restart containerd
sudo systemctl enable containerd
```

## 4. Install kubeadm, kubelet, kubectl

Check the current stable minor version at kubernetes.io and set it below (`v1.34` is just an example).

```bash
K8S_VERSION=v1.34

sudo mkdir -p /etc/apt/keyrings
curl -fsSL https://pkgs.k8s.io/core:/stable:/$K8S_VERSION/deb/Release.key | sudo gpg --dearmor -o /etc/apt/keyrings/kubernetes-apt-keyring.gpg
echo "deb [signed-by=/etc/apt/keyrings/kubernetes-apt-keyring.gpg] https://pkgs.k8s.io/core:/stable:/$K8S_VERSION/deb/ /" | sudo tee /etc/apt/sources.list.d/kubernetes.list

sudo apt update
sudo apt install -y kubelet kubeadm kubectl
sudo apt-mark hold kubelet kubeadm kubectl
```

## 5. Initialize the cluster

The pod CIDR matters because each CNI expects a particular range. Flannel uses `10.244.0.0/16`, while Calico defaults to `192.168.0.0/16`.

```bash
sudo kubeadm init --pod-network-cidr=10.244.0.0/16

mkdir -p $HOME/.kube
sudo cp /etc/kubernetes/admin.conf $HOME/.kube/config
sudo chown $(id -u):$(id -g) $HOME/.kube/config

kubectl get nodes     # shows NotReady, which is expected
```

The node stays `NotReady` and CoreDNS stays `Pending` until a CNI plugin is installed. This is a good first lesson in what the CNI does.

For a single-node lab, allow workloads on the control plane:

```bash
kubectl taint nodes --all node-role.kubernetes.io/control-plane-
```

To add worker nodes, run the `kubeadm join ...` command printed by `kubeadm init` (or regenerate it with `kubeadm token create --print-join-command`).

## 6. Install a CNI plugin

Pick one. Installing them one at a time and comparing is the best way to learn.

**Flannel** (simplest, VXLAN overlay):
```bash
kubectl apply -f https://github.com/flannel-io/flannel/releases/latest/download/kube-flannel.yml
```

**Calico** (network policies, BGP or VXLAN). Follow the current manifest or operator instructions at docs.tigera.io, and make sure the CIDR matches what you passed to `kubeadm init`.

**Cilium** (eBPF-based):
```bash
# install the cilium CLI first (see docs.cilium.io), then:
cilium install
cilium status --wait
```

Verify:
```bash
kubectl get nodes                 # should become Ready
kubectl get pods -A               # CoreDNS should be Running
```

## 7. Explore how CNI actually works

```bash
ls /etc/cni/net.d/        # CNI config the runtime reads
cat /etc/cni/net.d/*      # the plugin chain and its settings
ls /opt/cni/bin/          # plugin binaries (bridge, host-local, portmap...)

# Test pod networking
kubectl create deployment web --image=nginx --replicas=3
kubectl get pods -o wide                      # note the pod IPs and nodes
kubectl run test --rm -it --image=busybox -- wget -qO- <pod-ip>

# Inspect what the CNI created on the host
ip addr                    # flannel.1, cni0, cali*, cilium_* interfaces
ip route                   # routes to pod CIDRs
bridge link                # veth pairs attached to the bridge
sudo iptables -t nat -L -n # kube-proxy and CNI rules
```

Things to try next:
- Run `kubectl describe pod` and `journalctl -u kubelet` to watch the CNI ADD call happen.
- Inspect a pod's network namespace: `sudo crictl inspect <container-id> | grep pid`, then `sudo nsenter -t <pid> -n ip addr`.
- Apply a `NetworkPolicy`. Flannel ignores it, while Calico and Cilium enforce it, which shows what a CNI is responsible for beyond connectivity.
- Use `cnitool` from the `containernetworking/cni` repo to call a plugin manually with a JSON config, without Kubernetes.
- Switch CNIs: `sudo kubeadm reset`, remove `/etc/cni/net.d/*`, reboot, re-init, and install a different plugin.

## Lighter alternative

If you only want to experiment quickly without managing VMs, **kind** (Kubernetes in Docker) runs multi-node clusters as containers. You can disable the default CNI (`networking.disableDefaultCNI: true` in the kind config) and install your own.

Want me to go deeper on any part, such as writing a CNI config by hand, a multi-node setup, or comparing Calico and Cilium internals?

Connection refused on port 6443 means kubectl is configured correctly (it knows the API server address), but nothing is listening there. The kube-apiserver isn't running. On a VMware VM, the usual causes are swap re-enabled after a reboot, containerd or kubelet not running, or the VM's IP having changed.

## Diagnose in this order

**1. Is kubelet running?**
```bash
sudo systemctl status kubelet
sudo journalctl -u kubelet -n 50 --no-pager
```
The kubelet starts the API server as a static pod, so if kubelet is down, everything is down.

**2. Is swap back on?** This is the most common cause after a reboot.
```bash
swapon --show
free -h
```
If anything shows up, turn it off:
```bash
sudo swapoff -a
sudo sed -i '/ swap / s/^/#/' /etc/fstab   # make it permanent
sudo systemctl restart kubelet
```
On Ubuntu, also check for `/swap.img` or `/swapfile` entries in `/etc/fstab`.

**3. Is containerd running?**
```bash
sudo systemctl status containerd
sudo systemctl restart containerd
```

**4. Are the control plane containers running?**
```bash
sudo crictl ps -a | grep -E "apiserver|etcd"
```
If you get a runtime endpoint error, use:
```bash
sudo crictl --runtime-endpoint unix:///run/containerd/containerd.sock ps -a
```
Look for `kube-apiserver` and `etcd` in `Running` state. If they are `Exited`, check why:
```bash
sudo crictl logs <container-id>
```

**5. Did the VM IP change?** Your VM is on `192.168.17.135`, which is likely DHCP from VMware.
```bash
ip addr | grep 192.168
grep server ~/.kube/config
```
If the IP differs from the one in your kubeconfig, the API server certificate and config no longer match. The cleanest fix for a lab is to set a static IP and re-run `kubeadm reset` and `kubeadm init`. Setting a static IP (or a DHCP reservation in VMware) is worth doing before you rebuild.

**6. Is port 6443 listening?**
```bash
sudo ss -tlnp | grep 6443
```

## Quick fix for most cases

After a reboot, this sequence resolves the majority of cases:
```bash
sudo swapoff -a
sudo systemctl restart containerd
sudo systemctl restart kubelet
sleep 30
kubectl get nodes
```

## If it never worked

If you ran `kubeadm init` and it failed or was interrupted, there may be no cluster at all. Check:
```bash
ls /etc/kubernetes/manifests/
```
If that directory is empty or missing, `kubeadm init` didn't complete. Reset and retry:
```bash
sudo kubeadm reset -f
sudo rm -rf /etc/cni/net.d $HOME/.kube
sudo kubeadm init --pod-network-cidr=10.244.0.0/16
```

Please paste the output of steps 1, 2, and 4 (kubelet status/logs, `swapon --show`, and `crictl ps -a`) and I can tell you exactly which cause it is.

Those errors mean `kubeadm init` already completed earlier. The manifests and etcd data are still on disk, so you don't need to init again. Your earlier connection refused error most likely came from the API server not starting after a reboot. The **Swap** warning in your output shows swap is still on, which is the usual culprit.

## Path A: Recover the existing cluster (recommended)

```bash
# Turn swap off now and permanently
sudo swapoff -a
sudo sed -i '/swap/ s/^/#/' /etc/fstab
swapon --show        # should print nothing

# Restart the runtime and kubelet
sudo systemctl restart containerd
sudo systemctl restart kubelet

# Wait about a minute, then check
sleep 60
sudo ss -tlnp | grep 6443
kubectl get nodes
```

On Ubuntu, the swap entry in `/etc/fstab` is often `/swap.img`, so the `sed` above covers it. Check with `grep swap /etc/fstab` that the line is commented out.

If it still fails, send me the output of:

```bash
sudo systemctl status kubelet --no-pager
sudo journalctl -u kubelet -n 40 --no-pager
sudo crictl ps -a | grep -E "apiserver|etcd"
```

Also check whether the VM IP changed, since DHCP can reassign it:

```bash
ip addr | grep 192.168
grep server ~/.kube/config
```

If the IP is different from `192.168.17.135`, the certificates no longer match, so use Path B.

## Path B: Wipe and start fresh

This is fine for a lab and often the fastest fix if the IP changed or the cluster state is broken. It deletes the cluster and everything in it.

```bash
sudo swapoff -a
sudo kubeadm reset -f
sudo rm -rf /etc/cni/net.d /var/lib/etcd $HOME/.kube
sudo systemctl restart containerd

sudo kubeadm init --pod-network-cidr=10.244.0.0/16

mkdir -p $HOME/.kube
sudo cp /etc/kubernetes/admin.conf $HOME/.kube/config
sudo chown $(id -u):$(id -g) $HOME/.kube/config

kubectl taint nodes --all node-role.kubernetes.io/control-plane-
kubectl apply -f https://github.com/flannel-io/flannel/releases/latest/download/kube-flannel.yml
```

Before rebuilding, set a static IP or a DHCP reservation for the VM so this doesn't happen again. Otherwise every IP change breaks the cluster.

I'd try Path A first. If `kubectl get nodes` works afterward, you're back in business.

# Permanently disable swap on Ubuntu

## 1. Turn it off now

```bash
sudo swapoff -a
```

## 2. Comment out the swap entry in `/etc/fstab`

```bash
sudo sed -i '/\sswap\s/ s/^/#/' /etc/fstab
grep swap /etc/fstab
```

The line (usually `/swap.img none swap sw 0 0`) should now start with `#`. You can also edit it manually with `sudo nano /etc/fstab`.

## 3. (Optional) Delete the swap file to reclaim disk space

```bash
sudo rm -f /swap.img      # or /swapfile, depending on what fstab showed
```

## 4. Check for systemd swap units

Ubuntu can sometimes activate swap outside of `/etc/fstab`:

```bash
systemctl list-units --type=swap
```

If a unit appears (for example `swap.img.swap`), mask it:

```bash
sudo systemctl mask swap.img.swap
```

## 5. Check for zram or other swap generators (Ubuntu desktop)

```bash
swapon --show
zramctl
```

If zram swap shows up:

```bash
sudo systemctl disable --now zramswap.service 2>/dev/null
sudo apt remove -y zram-config 2>/dev/null
```

## 6. Verify, then reboot to confirm it persists

```bash
swapon --show        # should print nothing
free -h              # Swap line should show 0B
sudo reboot
```

After the reboot, run `swapon --show` and `free -h` again. If both are empty/0, swap is permanently off.

## 7. Then restart Kubernetes components

```bash
sudo systemctl restart containerd
sudo systemctl restart kubelet
sleep 60
kubectl get nodes
```

If the cluster still isn't up after this, send me the output of `sudo journalctl -u kubelet -n 40 --no-pager`.

# Audit your current Docker + Kubernetes setup

Run these in order. Each section is safe and read-only. You can paste the whole output back to me and I can tell you what state things are in.

## 1. System basics

```bash
hostnamectl
lsb_release -a
uname -r
nproc && free -h
ip -4 addr show | grep inet
```

## 2. Swap status (should be empty/0B)

```bash
swapon --show
free -h | grep -i swap
grep -n swap /etc/fstab
systemctl list-units --type=swap
```

## 3. Kernel modules and sysctl

```bash
lsmod | grep -E "overlay|br_netfilter"
sysctl net.bridge.bridge-nf-call-iptables net.bridge.bridge-nf-call-ip6tables net.ipv4.ip_forward
cat /etc/modules-load.d/k8s.conf
cat /etc/sysctl.d/k8s.conf
```

All three sysctl values should be `1`, and both modules should be loaded.

## 4. Docker and containerd

```bash
docker --version
sudo systemctl status docker --no-pager | head -5
containerd --version
sudo systemctl status containerd --no-pager | head -5
grep SystemdCgroup /etc/containerd/config.toml    # should be true
groups $USER                                      # should include docker
docker ps -a
```

## 5. Kubernetes packages

```bash
kubeadm version -o short
kubelet --version
kubectl version --client
apt-mark showhold                                 # should list kubelet, kubeadm, kubectl
cat /etc/apt/sources.list.d/kubernetes.list
```

## 6. Kubelet and control plane state

```bash
sudo systemctl status kubelet --no-pager
sudo journalctl -u kubelet -n 30 --no-pager
ls /etc/kubernetes/ /etc/kubernetes/manifests/
sudo ss -tlnp | grep -E "6443|2379|10250"
```

## 7. Control plane containers

```bash
sudo crictl --runtime-endpoint unix:///run/containerd/containerd.sock ps -a
```

You should see `kube-apiserver`, `etcd`, `kube-scheduler`, and `kube-controller-manager` in `Running` state.

## 8. Kubeconfig

```bash
ls -l ~/.kube/config
grep server ~/.kube/config
kubectl config view --minify
```

The `server:` IP should match your current VM IP from step 1.

## 9. Cluster state (works only once the API server is up)

```bash
kubectl get nodes -o wide
kubectl get pods -A -o wide
kubectl cluster-info
kubectl get events -A --sort-by=.lastTimestamp | tail -20
```

## 10. CNI state

```bash
ls /etc/cni/net.d/
cat /etc/cni/net.d/* 2>/dev/null
ls /opt/cni/bin/
kubectl get pods -n kube-flannel 2>/dev/null
ip link | grep -E "flannel|cni0|cali|cilium"
```

Empty `/etc/cni/net.d/` means no CNI has been installed yet, which is why nodes would show `NotReady`.

## 11. Shell history of what you ran

This shows the commands you actually typed so far:

```bash
history | grep -E "kubeadm|kubectl|apt|docker|systemctl|swap|containerd" | tail -60
```

## One-shot report to a file

To collect everything at once and paste it back:

```bash
{
echo "=== SYSTEM ==="; hostnamectl; ip -4 addr | grep inet
echo "=== SWAP ==="; swapon --show; grep swap /etc/fstab
echo "=== SYSCTL ==="; sysctl net.bridge.bridge-nf-call-iptables net.ipv4.ip_forward; lsmod | grep -E "overlay|br_netfilter"
echo "=== VERSIONS ==="; docker --version; containerd --version; kubeadm version -o short; kubectl version --client
echo "=== CONTAINERD CGROUP ==="; grep SystemdCgroup /etc/containerd/config.toml
echo "=== SERVICES ==="; for s in docker containerd kubelet; do echo "$s: $(systemctl is-active $s)"; done
echo "=== MANIFESTS ==="; ls /etc/kubernetes/manifests/
echo "=== PORTS ==="; sudo ss -tlnp | grep -E "6443|2379|10250"
echo "=== CONTAINERS ==="; sudo crictl --runtime-endpoint unix:///run/containerd/containerd.sock ps -a
echo "=== KUBECONFIG ==="; grep server ~/.kube/config
echo "=== CNI ==="; ls /etc/cni/net.d/ /opt/cni/bin/
echo "=== KUBELET LOG ==="; sudo journalctl -u kubelet -n 20 --no-pager
} > ~/k8s-report.txt 2>&1

cat ~/k8s-report.txt
```

Paste the contents of `~/k8s-report.txt` here and I'll summarize what is configured correctly, what is missing, and what to fix next.

I've written `k8s-check.sh`, a read-only audit script. It checks your setup and prints a PASS, WARN or FAIL for each item.

## How to run it

Download `k8s-check.sh` to your VM, then:

```bash
chmod +x k8s-check.sh
sudo ./k8s-check.sh
```

It also saves the output to `~/k8s-report.txt`. The script only reads state and never changes anything on your system.

## What it checks

1. **System**: OS, kernel, CPUs (need 2 or more), RAM, IP addresses, cgroup version.
2. **Swap**: whether it's on now, whether `/etc/fstab` would bring it back after a reboot, and any systemd swap units.
3. **Kernel**: the `overlay` and `br_netfilter` modules, the three sysctl values, and whether they persist after reboot.
4. **Docker and containerd**: installed, running, enabled at boot, and `SystemdCgroup = true`.
5. **Kubernetes packages**: kubeadm, kubelet and kubectl versions, and whether they are held.
6. **Control plane**: kubelet status, manifests, listening ports (6443, 2379, 10250, and others), and running containers.
7. **kubeconfig**: whether the server IP still matches your VM's current IP. This catches the DHCP IP-change problem.
8. **Cluster**: API reachability, node readiness, and pod status.
9. **CNI**: config in `/etc/cni/net.d`, binaries in `/opt/cni/bin`, network interfaces, and which CNI it detects (Flannel, Calico, Cilium or Weave).

At the end it prints a summary count and a numbered list of suggested fix commands for anything that failed.

Run it and paste the summary section (or the whole `~/k8s-report.txt`) here. I can tell you which fix to apply first.

Yes, your cluster is healthy and ready for CNI learning. The audit shows 38 passes, 0 failures and 1 minor warning.

## What the report confirms

- **Swap is off** and stays off after a reboot (no fstab entry, no systemd swap units).
- **Kernel modules and sysctl** are correct and persistent.
- **containerd v2.4.2** is running with `SystemdCgroup = true`, and Docker is working.
- **Kubernetes v1.34.12** is installed consistently (kubeadm, kubelet, kubectl).
- **The control plane is up**: all 5 ports are listening and the node is `Ready`.
- **The kubeconfig IP matches** your VM IP (192.168.17.135).
- **Flannel is installed and working**: `10-flannel.conflist` and the `flannel` binary exist, the `flannel.1` and `cni0` interfaces are present, and the pod CIDR is `10.244.0.0/16`. CoreDNS pods have Flannel-assigned IPs (10.244.0.2 and 10.244.0.3), which proves the CNI is assigning addresses.

## Things I noticed

**1. The kubelet errors are old and resolved.** The `CreatePodSandbox failed` lines at 06:31:14 are what you'd expect while CoreDNS tried to start before Flannel was ready. By 06:31:26 CoreDNS was running, and every pod is now `Running`. This is the "no CNI yet, so pods can't get a network" behavior from earlier in this conversation.

**2. The warning is only `crictl` missing.** It's a tool for inspecting containers and is very useful for CNI learning:
```bash
sudo apt install -y cri-tools
printf 'runtime-endpoint: unix:///run/containerd/containerd.sock\n' | sudo tee /etc/crictl.yaml
sudo crictl ps
```

**3. Single-node taint.** The report didn't show whether the control-plane taint is still there. Check with:
```bash
kubectl describe node | grep -i taint
```
If it shows `NoSchedule`, remove it so your test pods can run on this node:
```bash
kubectl taint nodes --all node-role.kubernetes.io/control-plane-
```

**4. A stray line in my script.** It contains `kc taint nodes --all`, which does nothing (it just errors) and is harmless, but it doesn't belong in a read-only audit. You can delete that line.

**5. Optional cleanup.** `/swap.img` still exists. You can reclaim the disk space with `sudo rm -f /swap.img`.

## Quick CNI sanity test

```bash
kubectl create deployment web --image=nginx --replicas=3
kubectl get pods -o wide
kubectl run test --rm -it --image=busybox --restart=Never -- wget -qO- <pod-ip>
```
Use one of the pod IPs shown by `get pods -o wide`. If you get the nginx welcome page, pod-to-pod networking works.

## What to explore first

1. `cat /etc/cni/net.d/10-flannel.conflist` shows the plugin chain (flannel, then portmap).
2. `ip addr show flannel.1` and `ip route | grep 10.244` show the VXLAN interface and the pod routes.
3. `bridge link` shows the veth pairs from each pod attached to `cni0`.
4. `cat /run/flannel/subnet.env` shows the subnet this node got.
5. Compare Flannel with Calico or Cilium. For that, run `sudo kubeadm reset -f`, remove `/etc/cni/net.d/*`, reboot, re-init, and install the other plugin. Calico and Cilium also enforce NetworkPolicy, which Flannel ignores.

If you'd like, I can walk you through tracing one pod's packet path (pod, veth, cni0, flannel.1, VXLAN, other node) step by step, or write a hands-on lab for NetworkPolicy.

Both outputs look good. `crictl` works, and `Taints: <none>` means the control-plane taint is already removed, so your test pods can schedule on this single node. All 8 containers are `Running`: the 5 control-plane components, kube-proxy, Flannel, and 2 CoreDNS pods.

The `ATTEMPT 2` on etcd, apiserver, scheduler and controller-manager just means those containers restarted a couple of times. That's expected after your earlier swap and restart troubleshooting, and they've been stable for 15 minutes.

## Lab 1: Trace how a pod gets its network

**Step 1: Create test pods**
```bash
kubectl create deployment web --image=nginx --replicas=2
kubectl get pods -o wide
```
Note the pod IPs. They should be in `10.244.0.x`.

**Step 2: Test pod-to-pod connectivity**
```bash
kubectl run test --rm -it --image=busybox --restart=Never -- wget -qO- <pod-ip>
```
You should see the nginx welcome page.

**Step 3: Read the CNI config the runtime uses**
```bash
cat /etc/cni/net.d/10-flannel.conflist
cat /run/flannel/subnet.env
```
You'll see the plugin chain (`flannel`, then `portmap`) and the subnet assigned to this node.

**Step 4: See what the CNI built on the host**
```bash
ip addr show cni0          # the bridge, usually 10.244.0.1
ip addr show flannel.1     # the VXLAN device
bridge link                # veth pairs, one per pod, attached to cni0
ip route | grep 10.244
```

**Step 5: Look inside one pod's network namespace**
```bash
sudo crictl pods --name web          # get a POD ID
sudo crictl inspectp <pod-id> | grep -i '"pid"'
sudo nsenter -t <pid> -n ip addr     # eth0 inside the pod
sudo nsenter -t <pid> -n ip route    # default route via 10.244.0.1
```
The `eth0@ifXX` in the pod pairs with a `vethXXXX@ifYY` on the host. This veth pair is what the CNI creates.

**Step 6: Watch the CNI being called**
```bash
kubectl delete pod -l app=web
sudo journalctl -u containerd -f | grep -i -E "cni|sandbox"
```
In another terminal, watch new pods get IPs. The sequence is: kubelet asks containerd for a sandbox, containerd creates the network namespace, then it calls the CNI `ADD`, which creates the veth, assigns an IP via `host-local`, and attaches the veth to `cni0`.

**Step 7: Call a CNI plugin manually (optional, advanced)**
```bash
sudo ip netns add demo
sudo CNI_COMMAND=ADD CNI_CONTAINERID=demo1 CNI_NETNS=/var/run/netns/demo \
  CNI_IFNAME=eth0 CNI_PATH=/opt/cni/bin /opt/cni/bin/bridge <<'EOF'
{"cniVersion":"1.0.0","name":"demo","type":"bridge","bridge":"demobr0",
 "isGateway":true,"ipMasq":true,
 "ipam":{"type":"host-local","subnet":"10.99.0.0/24"}}
EOF
sudo ip netns exec demo ip addr
```
This is the CNI spec in action: environment variables plus JSON in, JSON with the assigned IP out. Clean up with `sudo ip netns del demo; sudo ip link del demobr0`.

## Suggested learning order

1. Lab 1 above (single-node Flannel basics).
2. Apply a `NetworkPolicy` and confirm Flannel ignores it, which shows that enforcement is a CNI feature, not core Kubernetes.
3. Switch to Calico, repeat the NetworkPolicy test, and see it enforced.
4. Switch to Cilium and explore the eBPF approach with `cilium status` and `cilium monitor`.
5. Add a second VM as a worker node to watch VXLAN encapsulation across nodes with `sudo tcpdump -i ens33 udp port 8472`.

Before you start experimenting with CNI switching, take a VMware snapshot of this working state. It lets you roll back in seconds instead of rebuilding the cluster.

Want me to write the NetworkPolicy lab (with the YAML and expected results for Flannel vs Calico) next?

Your VM is a good fit for this. Kernel 7.0 is far newer than the 5.10 or so Cilium needs, and 8 CPUs and 15 GB of RAM is plenty. The plan is to snapshot, remove Flannel, rebuild the cluster without kube-proxy, install Cilium, then do a separate hands-on XDP lab.

Cilium's current stable line is 1.19.x. The 1.19.7 patch was published on Aug 18, 2026. The CLI installs the latest stable by default, so you don't need to pin a version. Check what you got with `cilium version`.

## Phase 0: Snapshot and pre-checks

Take a VMware snapshot of the working Flannel cluster first, so you can roll back.

```bash
# Kernel eBPF support
grep -E "CONFIG_BPF=|CONFIG_BPF_SYSCALL=|CONFIG_BPF_JIT=|CONFIG_NET_CLS_BPF=|CONFIG_NET_SCH_INGRESS=" /boot/config-$(uname -r)

# bpffs mount (Cilium needs it, systemd normally mounts it)
mount | grep bpf

# Your NIC name and driver (matters for XDP later)
ip -br link
ethtool -i ens33        # use your interface name, may be ens160
```

Note the driver name from `ethtool -i`. On VMware it is usually `vmxnet3` or `e1000`. This decides whether XDP can run in native mode (see Phase 4).

## Phase 1: Remove Flannel and rebuild without kube-proxy

Cilium can replace kube-proxy with eBPF, which is the interesting part to learn. This means re-initializing the cluster.

```bash
sudo kubeadm reset -f
sudo rm -rf /etc/cni/net.d /var/lib/cni $HOME/.kube
sudo ip link del flannel.1 2>/dev/null
sudo ip link del cni0 2>/dev/null

# kubeadm reset does not clean iptables
sudo iptables -F && sudo iptables -t nat -F && sudo iptables -t mangle -F && sudo iptables -X
sudo ip6tables -F && sudo ip6tables -t nat -F && sudo ip6tables -t mangle -F && sudo ip6tables -X

sudo systemctl restart containerd
sudo systemctl restart docker      # Docker rebuilds the chains you just flushed
```

Re-initialize and skip the kube-proxy addon:

```bash
sudo kubeadm init --pod-network-cidr=10.244.0.0/16 --skip-phases=addon/kube-proxy

mkdir -p $HOME/.kube
sudo cp /etc/kubernetes/admin.conf $HOME/.kube/config
sudo chown $(id -u):$(id -g) $HOME/.kube/config

kubectl taint nodes --all node-role.kubernetes.io/control-plane-
```

The node will be `NotReady` and CoreDNS `Pending` until Cilium is installed.

## Phase 2: Install Cilium

Install the CLI:

```bash
CILIUM_CLI_VERSION=$(curl -s https://raw.githubusercontent.com/cilium/cilium-cli/main/stable.txt)
CLI_ARCH=amd64
curl -L --fail --remote-name-all https://github.com/cilium/cilium-cli/releases/download/${CILIUM_CLI_VERSION}/cilium-linux-${CLI_ARCH}.tar.gz{,.sha256sum}
sha256sum --check cilium-linux-${CLI_ARCH}.tar.gz.sha256sum
sudo tar xzvfC cilium-linux-${CLI_ARCH}.tar.gz /usr/local/bin
rm cilium-linux-${CLI_ARCH}.tar.gz*
```

Install Cilium with kube-proxy replacement. The API server address is required because there is no kube-proxy to reach it:

```bash
cilium install \
  --set kubeProxyReplacement=true \
  --set k8sServiceHost=192.168.17.135 \
  --set k8sServicePort=6443 \
  --set ipam.mode=kubernetes

cilium status --wait
kubectl get nodes
kubectl get pods -A
```

`ipam.mode=kubernetes` makes Cilium use the pod CIDR kubeadm gave the node (10.244.0.0/16). The default tunnel mode (VXLAN) is fine for a single node.

Enable Hubble for flow visibility:

```bash
cilium hubble enable --ui
cilium status --wait

# Hubble CLI
HUBBLE_VERSION=$(curl -s https://raw.githubusercontent.com/cilium/hubble/master/stable.txt)
curl -L --fail --remote-name-all https://github.com/cilium/hubble/releases/download/$HUBBLE_VERSION/hubble-linux-amd64.tar.gz{,.sha256sum}
sha256sum --check hubble-linux-amd64.tar.gz.sha256sum
sudo tar xzvfC hubble-linux-amd64.tar.gz /usr/local/bin
cilium hubble port-forward &
hubble observe --follow
```

Run the built-in test (it creates a temporary namespace and pulls images):

```bash
cilium connectivity test
```

## Phase 3: Explore the eBPF side

```bash
# Install bpf tooling on the host
sudo apt install -y bpftool clang llvm libbpf-dev xdp-tools linux-tools-common linux-tools-generic ethtool tcpdump
# If bpftool is not found, try: sudo apt install -y linux-tools-$(uname -r)

# Programs Cilium loaded
sudo bpftool prog show | head -30
sudo bpftool net show                  # XDP and tc programs per interface
sudo bpftool map show | head -30

# Cilium's own view (the agent binary is cilium-dbg)
kubectl -n kube-system exec ds/cilium -- cilium-dbg status --verbose
kubectl -n kube-system exec ds/cilium -- cilium-dbg service list
kubectl -n kube-system exec ds/cilium -- cilium-dbg bpf lb list
kubectl -n kube-system exec ds/cilium -- cilium-dbg bpf endpoint list
kubectl -n kube-system exec ds/cilium -- cilium-dbg bpf ct list global | head

# tc hooks on pod veths (lxc*) and cilium_host
tc filter show dev cilium_host ingress
ip -br link | grep -E "lxc|cilium"
```

Things to try:
- Create a Service and compare `cilium-dbg service list` with what `iptables -t nat -L` shows. With no kube-proxy, there are no per-service iptables rules because eBPF maps do the load balancing.
- Apply a `NetworkPolicy` or `CiliumNetworkPolicy`, then watch drops live with `hubble observe --verdict DROPPED`.
- Run `kubectl -n kube-system exec ds/cilium -- cilium-dbg monitor` while pinging between pods.

## Phase 4: Enable XDP acceleration in Cilium

Cilium uses XDP for NodePort and Service load balancing at the NIC driver level. Native XDP needs driver support. `vmxnet3` support has been added in newer kernels, but I'm not certain of the exact behavior on your VMware setup, so use `best-effort`, which falls back safely:

```bash
cilium upgrade --reuse-values \
  --set loadBalancer.acceleration=best-effort \
  --set devices=ens33        # use your real interface name

kubectl -n kube-system rollout status ds/cilium
sudo bpftool net show dev ens33     # look for an xdp entry
kubectl -n kube-system exec ds/cilium -- cilium-dbg status | grep -i -E "xdp|accel"
```

If the driver doesn't support native XDP, Cilium simply won't attach XDP, and you lose nothing. To learn XDP in a way that always works, use the standalone lab below.

## Phase 5: Your own XDP program (safe lab with a veth pair)

This uses an isolated namespace and virtual interfaces, so it cannot cut your SSH or VM network. Never attach a drop program to `ens33` while learning.

Create `xdp_drop_icmp.c`:

```c
#include <linux/bpf.h>
#include <linux/if_ether.h>
#include <linux/ip.h>
#include <linux/in.h>
#include <bpf/bpf_helpers.h>
#include <bpf/bpf_endian.h>

SEC("xdp")
int xdp_drop_icmp(struct xdp_md *ctx)
{
    void *data = (void *)(long)ctx->data;
    void *end  = (void *)(long)ctx->data_end;

    struct ethhdr *eth = data;
    if ((void *)(eth + 1) > end) return XDP_PASS;
    if (eth->h_proto != bpf_htons(ETH_P_IP)) return XDP_PASS;

    struct iphdr *ip = (void *)(eth + 1);
    if ((void *)(ip + 1) > end) return XDP_PASS;

    if (ip->protocol == IPPROTO_ICMP) {
        bpf_printk("xdp: dropping ICMP\n");
        return XDP_DROP;
    }
    return XDP_PASS;
}

char _license[] SEC("license") = "GPL";
```

Compile, build the lab, and attach:

```bash
clang -O2 -g -target bpf -I/usr/include/$(uname -m)-linux-gnu -c xdp_drop_icmp.c -o xdp_drop_icmp.o

sudo ip netns add ns1
sudo ip link add veth0 type veth peer name veth1
sudo ip link set veth1 netns ns1
sudo ip addr add 10.50.0.1/24 dev veth0 && sudo ip link set veth0 up
sudo ip netns exec ns1 ip addr add 10.50.0.2/24 dev veth1
sudo ip netns exec ns1 ip link set veth1 up
sudo ip netns exec ns1 ip link set lo up

sudo ip netns exec ns1 ping -c2 10.50.0.1          # works

sudo ip link set dev veth0 xdpgeneric obj xdp_drop_icmp.o sec xdp
sudo ip netns exec ns1 ping -c2 10.50.0.1          # now 100% loss

sudo bpftool net show dev veth0
sudo cat /sys/kernel/tracing/trace_pipe            # shows the bpf_printk lines (Ctrl+C to stop)
```

Clean up:

```bash
sudo ip link set dev veth0 xdpgeneric off
sudo ip link del veth0
sudo ip netns del ns1
```

`xdpgeneric` runs in the kernel network stack and works on any interface. Native XDP (`xdp` or `xdpdrv`) runs in the driver and is faster, but needs driver support. That difference is a core XDP concept.

## Suggested learning order

1. Phases 0 to 2: get Cilium running with kube-proxy replacement.
2. Phase 3: inspect the eBPF programs and maps behind pod-to-pod traffic and Services.
3. Hubble plus NetworkPolicy: write policies and watch verdicts.
4. Phase 5: write and attach your own XDP programs. Then try counting packets with a BPF map and `bpftool map dump`.
5. Phase 4: XDP acceleration inside Cilium.
6. Later: add a second node, try native routing mode, or try Cilium's Gateway API and BGP features.

Run `cilium status` after install and paste the output here if anything looks off. I can also write a `cilium-check.sh` audit script like the earlier one, or a NetworkPolicy and Hubble lab, if you'd like.

Packaging the lab bundle now. I'm removing stray `__pycache__` files from the archive, then I'll hand it over with the setup steps.

I've built the whole lab as `grpc-cni-lab.tar.gz`. I could not run it here because the sandbox has no internet for `grpcio`, so I only checked the Python, YAML, JSON and shell syntax. The first real run will be on your VM, so send me any error you hit.

## Architecture

```
curl → NodePort :30080 → [Node B: api-service (REST)] --gRPC :50051--> [Node A: data-service + db.json]
                                    pod → CNI → VXLAN tunnel → CNI → pod
```

- **Service A (`data-service`)** is a gRPC server using a JSON file as a mock database, seeded with 6 products. It logs the caller's pod IP for every call.
- **Service B (`api-service`)** is a FastAPI REST gateway with `GET /products`, `GET /products/{id}`, `POST /products` and `DELETE /products/{id}`. Each request becomes a gRPC call to A.
- **`GET /whoami`** returns the pod, node and pod IP of both services, so you can see they run on different nodes.
- B reaches A by DNS name (`data-service.demo.svc.cluster.local:50051`), and `nodeSelector` labels pin each service to its own node.

## What you need first: a second node

You currently have one node, so A and B would land on the same machine and never cross the CNI. You need a second VM, which works with Flannel or Cilium.

**1. Prepare the worker VM.** Use a fresh Ubuntu VM, or a clone. If you clone, the machine-id must be regenerated, and the hostname must differ from the control plane.
```bash
tar xzf grpc-cni-lab.tar.gz && cd grpc-cni-lab
sudo ./scripts/worker-prep.sh k8s-worker
```
This script repeats the earlier setup on the worker (swap off, kernel modules, containerd, kubeadm v1.34).

**2. Join the worker.** On the control plane run `kubeadm token create --print-join-command`, then run that output with `sudo` on the worker. Check `kubectl get nodes` until both nodes are `Ready`.

**3. Build and load the images.** On the control plane, run this with your worker's user and IP:
```bash
./scripts/build-and-load.sh iamcloud@<worker-ip>
```
It builds both images with Docker, then imports them into containerd on both nodes, so you don't need a registry. The manifests use `imagePullPolicy: Never`, so a missing image fails with a clear error.

**4. Deploy.** Use the node names from `kubectl get nodes`:
```bash
./scripts/deploy.sh iamcloud-vmware-virtual-platform k8s-worker
```
It labels the nodes `lab-role=node-a` and `lab-role=node-b`, applies the manifests, and shows the pods with their nodes. Service A goes to the control-plane node (you already removed its taint) and B goes to the worker.

**5. Test.**
```bash
./scripts/test.sh http://192.168.17.135:30080
```
Run it first and look at the `/whoami` output, which should show two different nodes and pod IPs. It then covers GET, POST, a 404, a 422 validation error and DELETE. Swagger UI is at `http://<node-ip>:30080/docs`.

## Watch the traffic cross the CNI

```bash
./scripts/cni-trace.sh        # pod IPs, service → endpoint mapping, A's log showing B's pod IP
```
While you curl the API, run these in other terminals:
```bash
# Cilium: flow-level view
cilium hubble port-forward &
hubble observe --namespace demo --port 50051 --follow

# Raw tunnel packets between the two VMs (VXLAN, UDP 8472)
sudo tcpdump -ni <vm-nic> udp port 8472

# Decapsulated gRPC inside the tunnel
sudo tcpdump -ni cilium_vxlan tcp port 50051      # flannel.1 if you're on Flannel
```

## Experiments to try

- Run `kubectl -n demo delete pod -l app=data-service`. The `emptyDir` database resets to the seed data, and B returns 503 briefly while A restarts.
- Apply a `NetworkPolicy` that allows only `app=api-service` to reach `data-service` on port 50051. Flannel ignores it, while Cilium enforces it and Hubble shows the DROPPED verdicts.
- With Cilium, run `kubectl -n kube-system exec ds/cilium -- cilium-dbg service list` and compare it with the iptables rules. You'll see the eBPF service map doing the load balancing.

## Known risks

- `docker save` followed by `ctr import` can fail on Docker 29's containerd image store with "content digest not found". The script retries with `--all-platforms` automatically. If that also fails, tell me and I'll switch you to a local registry.
- If `curl` to `127.0.0.1:30080` doesn't work on the control plane, use the node's IP (`192.168.17.135`) instead.

Files are in `grpc-cni-lab.tar.gz`; start with `README.md` inside it.

I rewrote the lab with no Python, in `grpc-cni-lab-rust-go.tar.gz`. I split it by role, with **Service A in Rust** and **Service B in Go**, so you see gRPC working across two languages. If you'd rather have both in Rust or both in Go, tell me and I'll change it.

Neither toolchain exists in my sandbox, so I could not compile or run any of it. I only checked the YAML and shell scripts. Your first `docker build` is the real test, and I'll fix whatever it reports.

## What's in it

```
curl → NodePort :30080 → [Node B: api-service (Go REST)] --gRPC :50051--> [Node A: data-service (Rust) + db.json]
                                   pod → CNI → VXLAN tunnel → CNI → pod
```

| Part | Tech | What it does |
|---|---|---|
| `data-service-rust/` (A) | Rust, tonic, serde | gRPC server using a JSON file as the mock database (6 seeded products). It logs the caller's pod IP on every call. |
| `api-service-go/` (B) | Go, `net/http`, grpc-go | `GET /products`, `GET /products/{id}`, `POST /products`, `DELETE /products/{id}`, `/whoami`, `/healthz`. Each request becomes a gRPC call to A. |
| `proto/products.proto` | protobuf | The shared contract. Both languages generate their code from it during the image build, so there are no generated files to commit. |
| `k8s/` | YAML | Namespace `demo`, one Deployment and Service per microservice, and `nodeSelector` labels that pin A and B to different nodes. |
| `scripts/` | bash | Worker prep, build and load, deploy, test, CNI trace. |

B finds A by DNS (`data-service.demo.svc.cluster.local:50051`). Both services handle SIGTERM for clean pod shutdowns.

## Setup steps

You need a second node, otherwise A and B land on the same machine and never cross the CNI.

```bash
tar xzf grpc-cni-lab-rust-go.tar.gz && cd grpc-cni-lab-rust-go
```

1. **Prepare the worker VM.** Run `sudo ./scripts/worker-prep.sh k8s-worker` on it.
2. **Join the worker.** On the control plane run `kubeadm token create --print-join-command`, then run that output with `sudo` on the worker. Check that `kubectl get nodes` shows both nodes `Ready`.
3. **Build and load the images** on the control plane: `./scripts/build-and-load.sh iamcloud@<worker-ip>`. The first Rust build downloads and compiles all crates, which takes several minutes.
4. **Deploy:** `./scripts/deploy.sh <control-plane-node-name> <worker-node-name>`. It labels the nodes and applies the manifests, so A goes to the control plane and B to the worker.
5. **Test:** `./scripts/test.sh http://192.168.17.135:30080`. Check that `/whoami` shows two different nodes and pod IPs.
6. **Watch the CNI:** `./scripts/cni-trace.sh`. It prints the pod IPs, the Service-to-endpoint mapping, and A's log showing B's pod IP.

Packet-level views (`hubble observe`, `tcpdump` on UDP 8472 and on the tunnel interface) are listed at the end of `cni-trace.sh`.

## Things worth knowing

- **Image names are new.** They are `lab/data-service-rs:1.0` and `lab/api-service-go:1.0`, so they won't clash with the Python version if you loaded it earlier. The namespace is still `demo`, so run `kubectl delete ns demo` first if you deployed the Python version.
- **Dependency choices.** Rust is pinned to tonic 0.12 and prost 0.13, which work together. Go resolves the latest grpc-go during the build (`go mod tidy`), so Go compile errors, if any, are most likely there.
- **Build matching.** Both builders use Debian bookworm, matching the runtime images, so the binaries find the right glibc.
- **Database resets.** The JSON database lives in an `emptyDir`, so it resets to the seed data when A's pod is recreated. You can see this by deleting the pod.
- **Image import.** If `ctr import` fails with a "content digest not found" error, the script retries automatically with `--all-platforms`. If both attempts fail, send me the error and I'll switch you to a local registry.

If a build fails, paste the last 30 lines of the `docker build` output here.

# How the two services talk through the CNI

The IP addresses below are illustrative. Your actual pod IPs will differ. Where Flannel and Cilium differ, both are shown (`flannel | cilium`), since you may be running either.

## 1. Cluster architecture

```
+----------------------------------------------+              +----------------------------------------------+
| NODE A (control-plane)  192.168.17.135       |              | NODE B (worker)         192.168.17.136       |
| pod CIDR for this node: 10.244.0.0/24        |              | pod CIDR for this node: 10.244.1.0/24        |
|                                              |              |                                              |
| apiserver  etcd  scheduler  controller-mgr   |              |                                              |
| kubelet  containerd  CNI plugin + agent      |              | kubelet  containerd  CNI plugin + agent      |
|                                              |              |                                              |
| +------------------------------+             |              | +------------------------------+             |
| | POD data-service (Rust)      |             |              | | POD api-service (Go)         |             |
| | IP 10.244.0.15  gRPC :50051  |             |              | | IP 10.244.1.23  REST :8080   |             |
| |  [eth0]                      |             |              | |  [eth0]                      |             |
| +-------||---------------------+             |              | +-------||---------------------+             |
|         || veth pair                         |              |         || veth pair                         |
|   [lxcA - host side of the veth]             |              |   [lxcB - host side of the veth]             |
|         |                                    |              |         |                                    |
|   [cni0 bridge | Cilium eBPF]                |              |   [cni0 bridge | Cilium eBPF]                |
|         |                                    |              |         |                                    |
|   [flannel.1 | cilium_vxlan]                 |<==VXLAN====> |   [flannel.1 | cilium_vxlan]                 |
|         |                                    |              |         |                                    |
|   [ens33] 192.168.17.135                     |              |   [ens33] 192.168.17.136                     |
+----------------------------------------------+              +----------------------------------------------+
        |                                                             |
      ========= VMware network 192.168.17.0/24 (underlay) ===============
```

Each node owns a slice of the pod network (a /24 of 10.244.0.0/16), so the CNI knows which node every pod IP lives on. That is how it can route between nodes.

## 2. What happens when a pod is created (CNI `ADD`)

```
 kubectl apply -f k8s/
        |
        v
 kube-apiserver --stores--> etcd
        |
        v
 kube-scheduler: picks node B (nodeSelector lab-role=node-b)
        |
        v
 kubelet on node B --- CRI (gRPC over unix socket) ---> containerd
                                                           |
                                    RunPodSandbox          v
                        1. create pause container + EMPTY network namespace
                        2. read /etc/cni/net.d/*   (which CNI to call)
                        3. exec /opt/cni/bin/<plugin>
                           env  : CNI_COMMAND=ADD  CNI_NETNS=...  CNI_IFNAME=eth0
                           stdin: JSON network config
                                                           |
                                                           v
              +--------------- CNI plugin (Flannel / Cilium) ----------------+
              | a. create a veth pair: one end -> pod netns as eth0,          |
              |    the other end stays on the host                            |
              | b. IPAM: take a free IP from this node's CIDR (10.244.1.23)   |
              | c. inside the pod: set the IP, default route, gateway         |
              | d. host side: attach to cni0 bridge (Flannel)                 |
              |    or load eBPF programs on lxc* (Cilium)                     |
              | e. print JSON result {ip, routes} on stdout                   |
              +----------------------------+----------------------------------+
                                           |
                                           v
              containerd starts the app containers inside that namespace
              --> Pod Ready.   On pod delete: same flow with CNI_COMMAND=DEL
                                (the IP is released)
```

The CNI is a plain executable plus a JSON config. Kubernetes never touches pod networking itself.

## 3. Journey of one request: `curl .../products`

```
 curl http://192.168.17.136:30080/products
    |
    | (1) NodePort :30080 -> Service api-service -> pod 10.244.1.23:8080
    v
 [ api-service pod (Go)  10.244.1.23 ]
    |
    | (2) Go dials "data-service.demo.svc.cluster.local:50051"
    | (3) DNS: query goes to CoreDNS (ClusterIP 10.96.0.10), which is itself
    |     a pod reached over the CNI. Answer: 10.96.77.12 (Service ClusterIP)
    | (4) connect() to 10.96.77.12:50051
    |       The ClusterIP is virtual: no interface owns it. It is translated
    |       to a real endpoint pod IP, 10.244.0.15:50051:
    |         Flannel + kube-proxy : iptables DNAT on the node
    |         Cilium (kube-proxy replacement): eBPF rewrites at connect() time
    v
   src 10.244.1.23  -->  dst 10.244.0.15:50051
    |
    | (5) pod eth0 -> veth -> node B host
    | (6) node B routing table: 10.244.0.0/24 is not local -> send into the tunnel device
    | (7) VXLAN encapsulation (see packet layout below)
    v
 ===== VMware network =====  node B 192.168.17.136 ---> node A 192.168.17.135
    |
    | (8) node A removes the outer headers
    | (9) routes 10.244.0.15 -> lxcA -> veth -> pod eth0
    v
 [ data-service pod (Rust)  10.244.0.15 ]
    |  (10) tonic reads db.json, logs "ListProducts from 10.244.1.23"
    |  (11) reply takes the same path in reverse (connection tracking:
    |       iptables conntrack or Cilium's BPF conntrack map)
    v
 Go converts protobuf -> JSON -> HTTP 200 -> curl
```

What the wire looks like between the VMs:

```
 [ Outer IP 192.168.17.136 -> 192.168.17.135 ][ UDP :8472 ][ VXLAN header ]
 [ Inner IP 10.244.1.23 -> 10.244.0.15       ][ TCP :50051 ][ HTTP/2 + gRPC protobuf ]
   ^ the VMware network only sees the outer part       ^ the original pod packet, untouched
```

Both Flannel and Cilium use UDP 8472 for VXLAN by default.

## 4. Who does what

| Component | Job |
|---|---|
| **kubelet** | Runs pods and asks containerd to create them |
| **containerd** | Creates the network namespace and calls the CNI plugin |
| **CNI plugin** | Gives the pod an interface, IP and routes (on pod create and delete) |
| **CNI agent** (Flannel or Cilium DaemonSet) | Keeps routes, tunnels or eBPF maps in sync as nodes and pods change |
| **kube-proxy** or Cilium eBPF | Translates Service IPs (ClusterIP, NodePort) to pod IPs |
| **CoreDNS** | Resolves `data-service.demo.svc...` to the ClusterIP |
| **NetworkPolicy** | Enforced by the CNI. Cilium does, Flannel ignores it |

## 5. Key ideas

- **Kubernetes network model:** every pod gets its own IP, any pod can reach any pod without NAT, and nodes can reach pods. The CNI makes this true. This is why your Rust log shows B's real pod IP rather than a node IP.
- **A Service is not a network device:** it is just a translation rule from a virtual IP to pod IPs. The CNI only ever carries traffic between pod IPs.
- **Flannel versus Cilium:**

| | Flannel | Cilium |
|---|---|---|
| Host side wiring | Linux bridge `cni0` | `lxc*` veths with eBPF programs |
| Service translation | kube-proxy (iptables) | eBPF at `connect()` |
| Tunnel device | `flannel.1` | `cilium_vxlan` |
| NetworkPolicy | not enforced | enforced |
| Visibility | `tcpdump`, `iptables` | Hubble, `cilium-dbg` |

## 6. See each hop on your cluster

```bash
kubectl -n demo get pods -o wide                 # pod IPs and nodes
ip route | grep 10.244                           # on node B: route to 10.244.0.0/24 via the tunnel
ip -br link | grep -E "lxc|cni0|flannel|cilium"  # veth host sides and tunnel device
sudo tcpdump -ni ens33 udp port 8472             # the VXLAN packets between VMs
sudo tcpdump -ni cilium_vxlan tcp port 50051     # the inner gRPC (flannel.1 for Flannel)
hubble observe --namespace demo --port 50051     # Cilium only: flow view
```

`./scripts/cni-trace.sh` in the bundle prints the Service-to-endpoint mapping and A's log with the caller's pod IP.

If you'd like, I can add an ASCII diagram of the Cilium-only eBPF path, covering the hooks on `lxc*` and `cilium_vxlan` and the service map. It shows what happens inside step 4 and step 6 in more detail.

# How veth works in your cluster

## What a veth pair is

A veth pair is a virtual network cable with two ends. A packet sent into one end comes out of the other. The two ends can sit in different network namespaces, which is why the CNI uses them to connect a pod to its node.

```
   POD network namespace                  HOST (root) network namespace
 +--------------------------+           +------------------------------+
 |  eth0                    |           |  vethab12cd  (Flannel)       |
 |  10.244.1.23             |<=========>|  or lxcXXXXX (Cilium)        |
 |  ifindex 5  (peer = 12)  | veth pair |  no IP address               |
 |                          |           |  ifindex 12 (peer = 5)       |
 +--------------------------+           +------------------------------+
   packet leaves the pod here  ------->   arrives here (as received traffic)
```

- Packets sent out of the pod's `eth0` arrive as received traffic on the host end, and the reverse.
- The pod end is moved into the pod's own namespace and renamed `eth0`. The host end stays in the host namespace.
- Only the pod end has an IP. That is why `ip addr` on the host never shows pod IPs.
- Deleting either end deletes both, so when a pod is removed the CNI's `DEL` step cleans up the pair.

## How the CNI wires it up

During the CNI `ADD` call (step 2 of the previous diagram), the plugin does this:

1. Creates the pair with `ip link add ... type veth peer name ...`.
2. Moves one end into the pod's namespace and renames it `eth0`.
3. Assigns the IP and sets the pod's default route, which points at the node's gateway.
4. Attaches the host end to something that forwards traffic. That part differs between Flannel and Cilium.

## Flannel: the host end plugs into a bridge

```
 NODE B (host namespace)
 +------------------------------------------------------------------+
 |                                                                  |
 |   POD api-service            POD other-pod                       |
 |   [eth0 10.244.1.23]         [eth0 10.244.1.9]                   |
 |        ||                         ||                             |
 |   [veth-aaa]                 [veth-bbb]       <- host ends       |
 |        \                         /                               |
 |      +--[ cni0 bridge  10.244.1.1 ]--+   <- virtual switch       |
 |                     |                       AND pod gateway      |
 |            host routing table                                    |
 |       10.244.0.0/24 -> via flannel.1 (other node)                |
 |                     |                                            |
 |               [flannel.1] ---> [ens33] ---> VXLAN to node A      |
 +------------------------------------------------------------------+
```

- **Pod to pod on the same node:** the bridge switches the frame from one veth to the other at layer 2. It never leaves the node.
- **Pod to a pod on another node (your A and B):** the pod sends to its default gateway, which is `10.244.1.1`, the bridge's own IP. The frame crosses the veth, the host's IP stack routes it, and the route for `10.244.0.0/24` points into `flannel.1`, which encapsulates it.

## Cilium: no bridge, eBPF on the host end

```
 POD [eth0] ==veth== [lxcXXXXX]
                         |
                 BPF program attached at tc ingress ("from-container")
                         |
        +----------------+------------------+---------------------+
        | destination is |  destination is  |  every packet       |
        | a local pod    |  a remote pod    |                     |
        v                v                  v                     
  redirect straight   redirect to        identity-based policy
  to that pod's lxc   cilium_vxlan       check: allow or drop
                      (encapsulate)
```

- There is no `cni0` bridge. The eBPF program on the host end makes the forwarding decision itself and redirects the packet directly to the target interface.
- NetworkPolicy is enforced at this same hook, before the packet goes anywhere. This is why Cilium can drop traffic that Flannel passes.
- The Service translation (ClusterIP to pod IP) already happened at `connect()` time inside the pod's cgroup, as in the earlier request journey.

## Your two services, hop by hop

```
 api pod [eth0] ==veth== [host end on B] -> (cni0 | eBPF) -> [tunnel on B]
      ==VXLAN across ens33==>
 [tunnel on A] -> (cni0 | eBPF) -> [host end on A] ==veth== [eth0] data pod
```

Each pod has its own veth on its own node. The VXLAN tunnel is what joins the two sides.

## Find the pair on your cluster

**1. Get the pod's side of the pair:**
```bash
kubectl -n demo exec deploy/api-service -- cat /sys/class/net/eth0/iflink
# prints e.g. 12 = the ifindex of the peer on the host
```

**2. Find that interface on the host (run on the node where the pod lives):**
```bash
ip -o link | awk -F': ' '$1==12'
# 12: vethab12cd@if5 ...   (Flannel)   or   12: lxc3f9a21b@if5 ...   (Cilium)
```
The `@if5` is the pod end's ifindex. The `@ifN` suffix on both sides is how you match a pair.

**3. See who it is attached to:**
```bash
bridge link | grep veth            # Flannel: shows "master cni0"
ip -br link | grep -E "lxc|veth"   # Cilium: lxc* with no bridge master
sudo bpftool net show              # Cilium: tc BPF programs on each lxc*
```

**4. Watch traffic on the veth itself:**
```bash
sudo tcpdump -ni vethab12cd tcp port 8080     # or the lxc* name for Cilium
```
You will see the pod's own traffic with pod IPs, before any VXLAN encapsulation.

## Build one by hand

This is the same thing the CNI does, without Kubernetes:

```bash
sudo ip netns add podlab
sudo ip link add veth-host type veth peer name veth-pod
sudo ip link set veth-pod netns podlab

sudo ip addr add 10.99.0.1/24 dev veth-host
sudo ip link set veth-host up
sudo ip netns exec podlab ip addr add 10.99.0.2/24 dev veth-pod
sudo ip netns exec podlab ip link set veth-pod up
sudo ip netns exec podlab ip link set lo up

ping -c2 10.99.0.2                             # host -> "pod" through the veth
sudo tcpdump -ni veth-host icmp &              # watch the packets cross the cable
ping -c2 10.99.0.2

# cleanup (deleting one end removes both)
sudo ip link del veth-host
sudo ip netns del podlab
```

## Things to know

- **MTU:** a veth defaults to 1500, but VXLAN adds about 50 bytes of headers, so the CNI sets the pod MTU to about 1450. A wrong MTU causes large gRPC or HTTP responses to hang while small ones work.
- **veth is for the node boundary only:** it carries traffic between a pod and its own node. Moving traffic between nodes is the tunnel's job (VXLAN here).
- **Performance:** a veth costs an extra hop through the host's network stack. Cilium can shorten this with eBPF host routing (`bpf.hostLegacyRouting=false`), where the packet is redirected from the pod's veth straight to the NIC, skipping parts of the host stack.

If you'd like, I can write a script that, for every pod in `demo`, prints its IP, its host-side veth name, and what that veth is attached to (bridge or BPF), so you can see all the pairs at once.

# Packet monitoring and tracing for your cluster

No single tool covers every level of detail. Different tools answer different questions, so you combine a few. Here is what each one is for:

| Question you're asking | Tool | Level |
|---|---|---|
| Who talks to whom, and was it allowed or dropped? | **Hubble** (Cilium) | flows |
| Show me the real packets and bytes, save to pcap | **tcpdump / Wireshark** | per packet |
| Decode the gRPC and HTTP messages | **Kubeshark** | L7 payloads |
| Where inside the kernel did this packet go, and why was it dropped? | **pwru** | per packet, kernel path |
| What did Cilium's eBPF datapath decide? | **cilium-dbg monitor** | datapath events |
| Which pod opens connections, DNS lookups, retransmits? | **Inspektor Gadget** | per pod |
| How did one request travel across Go and Rust services? | **OpenTelemetry + Jaeger** | app-level trace |

Hubble and `cilium-dbg monitor` need Cilium. If you're still on Flannel, the others work as they are.

## Where each tool taps into the path

```
 POD eth0 --veth--> lxc*/veth* --(eBPF|bridge)--> tunnel dev --> ens33 --VMware--> node A ...
    |                   |              |               |            |
    |                   |              |               |            +- tcpdump -i ens33 udp port 8472   (outer VXLAN packet)
    |                   |              |               +-------------- tcpdump -i cilium_vxlan | flannel.1 (inner pod packet)
    |                   |              +------------------------------ cilium-dbg monitor / Hubble        (verdict, identity)
    |                   +--------------------------------------------- tcpdump -i lxc* | veth*              (pod packet on host)
    +----------------------------------------------------------------- kubectl debug + tcpdump             (inside the pod)

 Across the whole path:
   pwru        = every kernel function the packet touches (per-packet trace)
   Kubeshark   = decoded L7 (gRPC method, status, payload) with pod/service names
   Hubble UI   = service map + flow table
```

## 1. Hubble: flow visibility (Cilium)

```bash
cilium hubble enable --ui          # skip if already enabled
cilium hubble port-forward &

hubble observe -n demo --follow                         # live flows in the demo namespace
hubble observe -n demo --to-port 50051 --protocol tcp   # only the gRPC traffic
hubble observe -n demo --verdict DROPPED                # only drops
hubble observe -n demo -o json | head -1                # full detail of one flow

cilium hubble ui                                        # service map in the browser
```

Hubble shows the source and destination pod, verdict and TCP flags per flow. By default it reports at the L3 and L4 level, and Cilium aggregates its trace events. So it is not literally every packet. For every packet, use tcpdump or pwru.

## 2. Cilium datapath monitor

```bash
kubectl -n kube-system get pods -l k8s-app=cilium -o wide     # one agent pod per node
kubectl -n kube-system exec <cilium-pod-on-node-B> -- cilium-dbg monitor -v
kubectl -n kube-system exec <cilium-pod-on-node-B> -- cilium-dbg monitor --type drop
```

Run it against the agent on the node where the api-service pod runs. The `-v` output shows the packet headers along with Cilium's identity and verdict for each event.

## 3. tcpdump and Wireshark: raw packets

**Capture inside a pod.** An ephemeral debug container shares the pod's network namespace:

```bash
POD=$(kubectl -n demo get pod -l app=api-service -o name)
kubectl -n demo debug -it $POD --image=nicolaka/netshoot --target=api-service -- \
  tcpdump -ni eth0 -w /tmp/b.pcap port 50051
```

**Stream live into Wireshark** on your desktop:

```bash
kubectl -n demo debug $POD -q -i --image=nicolaka/netshoot --target=api-service -- \
  tcpdump -U -n -w - port 50051 | wireshark -k -i -
```

**Capture on the node.** First find the pod's veth using the ifindex trick from earlier:

```bash
IDX=$(kubectl -n demo exec $POD -- cat /sys/class/net/eth0/iflink)
ip -o link | awk -F': ' -v i=$IDX '$1==i{print $2}'       # run on the node hosting the pod
sudo tcpdump -ni <that-veth> -w /tmp/pod.pcap tcp port 50051
sudo tcpdump -ni ens33 -w /tmp/outer.pcap udp port 8472    # the VXLAN packets between VMs
```

In Wireshark, open the pcap and use **Analyze → Decode As → HTTP2** on port 50051, since it isn't a standard port. With the `.proto` file added in the gRPC protocol settings, Wireshark can decode the protobuf messages too.

Comparing the pod-level capture with the `ens33` capture shows the encapsulation. The same packet appears with pod IPs inside and VM IPs outside.

## 4. Kubeshark: Wireshark for Kubernetes

Kubeshark captures cluster-wide network traffic at the kernel level using eBPF, and parses protocols such as HTTP, gRPC and DNS with pod, service, namespace and node context attached. For your two services it shows each gRPC method call with its status, between named pods.

```bash
# helm is needed: sudo snap install helm --classic
helm repo add kubeshark https://helm.kubeshark.com
helm install kubeshark kubeshark/kubeshark
kubectl port-forward service/kubeshark-front 8899:80
# open http://localhost:8899, then run ./scripts/test.sh and watch the calls appear

helm uninstall kubeshark       # cleanup
```

Those install steps come from the Kubeshark docs, which recommend Helm. The dashboard can also export snapshots as pcap for Wireshark. Capturing uses CPU and memory, so remove it when you're done.

## 5. pwru: trace one packet through the kernel

pwru is the closest thing to "track and trace each packet". It is an eBPF tool that traces network packets inside the Linux kernel, with strong filtering, and needs kernel 5.3 or newer (your 7.0 kernel is fine). It prints each kernel function the packet passes through, so you see exactly where it goes or where it gets dropped.

Run it on the node while you send a request:

```bash
docker run --privileged --rm -t --pid=host \
  -v /sys/kernel/debug/:/sys/kernel/debug/ \
  cilium/pwru pwru --output-tuple --filter-track-skb 'tcp and port 50051'
```

- `--output-tuple` prints the source and destination of every hop.
- `--filter-track-skb` keeps following the packet after NAT or tunnel decapsulation, so you can follow it across VXLAN.
- A pcap-style filter goes at the end of the command, as shown.

Look for the function names as they change from the veth through the bridge or eBPF stage to the tunnel (`vxlan_xmit` and similar) and out through the NIC.

## 6. Inspektor Gadget: per-pod network events

Inspektor Gadget runs small eBPF tools called gadgets, each capturing one kind of activity such as DNS queries or network connections, and matches the results with Kubernetes metadata.

```bash
kubectl krew install gadget          # needs krew, see krew.sigs.k8s.io
kubectl gadget deploy                # privileged DaemonSet on each node

kubectl gadget run trace_tcp --namespace demo
kubectl gadget run trace_dns --namespace demo
```

You should see B opening a TCP connection to A's pod IP on port 50051, and the DNS lookup of `data-service.demo.svc.cluster.local` right before it. Remove it later with `kubectl gadget undeploy`.

## 7. Request-level tracing (OpenTelemetry and Jaeger)

The tools above see packets. To follow one REST request through your Go service and into the Rust service as a single trace with timings, the services need OpenTelemetry instrumentation (otelhttp and otelgrpc in Go, `tracing-opentelemetry` with tonic metadata propagation in Rust), plus Jaeger to display it. You can then copy a trace ID and look for that exact request in the Kubeshark or Wireshark view. I haven't added this to the bundle yet.

## A good first exercise

Open three terminals on node B and then run `./scripts/test.sh` from a fourth:

1. `hubble observe -n demo --follow` (the verdict view)
2. `sudo tcpdump -ni ens33 udp port 8472` (the outer VXLAN packets)
3. the pwru command above (the kernel path)

The same request shows up three ways: as a flow, as an encapsulated packet, and as a chain of kernel functions. Then add this to find out what a drop looks like:

```bash
kubectl -n demo apply -f - <<'EOF'
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata: {name: deny-all-to-data, namespace: demo}
spec:
  podSelector: {matchLabels: {app: data-service}}
  policyTypes: [Ingress]
EOF
```

With Cilium, B's requests fail with a 503 or 504, and `hubble observe --verdict DROPPED` and pwru show exactly where and why. Remove it with `kubectl -n demo delete networkpolicy deny-all-to-data`. With Flannel, nothing changes, which is the point.

If you'd like, I can write a `trace-request.sh` script that finds the pod's veth, starts tcpdump, Hubble and pwru in the right places, sends one request and saves the outputs together. I can also add the OpenTelemetry and Jaeger instrumentation to the Rust and Go code.

# Yes, you can inspect everything by hand

The Linux kernel exposes the network stack through `/proc`, `/sys`, netlink tools (`ip`, `ss`, `tc`), netfilter counters, and the tracing system (ftrace, tracepoints, kprobes). The eBPF tools from the last answer are built on these same interfaces. Run everything below as root, on the node where the pod runs.

## 1. The path a packet takes through the kernel

```
 RECEIVE                                                    SEND
 NIC / veth / vxlan device
   |  driver RX (NAPI poll)
   v
 XDP (native, optional)            <- ip link show | grep xdp ; bpftool net
   |
   v
 tc ingress (clsact, eBPF)         <- Cilium's lxc* / cilium_vxlan hooks ; tc filter show
   |
   v
 netfilter PREROUTING              <- raw -> conntrack -> mangle -> nat (Service DNAT by kube-proxy)
   |
   v
 ROUTING DECISION                  <- ip route get ; ip rule
   |-- destined to this node? --> INPUT --> socket --> your Go/Rust process
   |                                                      |  app writes
   |                                                      v
   |                                                   OUTPUT (conntrack, nat)
   |-- destined elsewhere? ----> FORWARD  ------------+   |
                                                      v   v
                               POSTROUTING (mangle, nat / masquerade)
                                                      |
                                                      v
                               tc egress (clsact, eBPF)
                                                      |
                                                      v
                               qdisc (queue) --> driver TX --> NIC / veth / vxlan device
```

For your two pods, a request from B to A crosses this stack several times:

```
 Node B:  pod eth0 -> veth TX  ==> host RX on lxc/veth -> [PREROUTING] -> route says "10.244.0.0/24 via tunnel"
          -> [FORWARD] -> [POSTROUTING] -> vxlan_xmit() encapsulates -> UDP socket send -> [OUTPUT] -> ens33 TX
 Node A:  ens33 RX -> [PREROUTING] -> INPUT -> vxlan's UDP socket (port 8472) -> vxlan_rcv() decapsulates
          -> packet re-enters the stack as RX on the tunnel device -> [PREROUTING] -> route -> [FORWARD]
          -> veth TX ==> pod eth0 RX
```

Each arrow is a place where you can read a counter or attach a trace.

## 2. Layer by layer: what to check

### Interfaces and driver counters
```bash
ip -s -s link show ens33                 # RX/TX packets, errors, dropped, overruns
ip -s link show dev <pod-veth>           # find it with the iflink trick from before
ethtool -S ens33 | grep -iE "drop|err|miss"
cat /proc/net/softnet_stat               # per-CPU: processed, dropped, time_squeeze
ip -d link show flannel.1                # or cilium_vxlan: shows vxlan id, dstport 8472, local IP
ip link show | grep mtu                  # tunnel MTU should be ~50 less than ens33
ping -M do -s 1422 <pod-ip>              # tests that big packets fit (don't-fragment)
```
In `softnet_stat`, a non-zero dropped column means the CPU's backlog queue overflowed.

### Routing and neighbors
```bash
ip route                                 # route per pod CIDR
ip route get 10.244.0.15                 # what the kernel would do for this destination
ip route get 10.244.0.15 from 10.244.1.23 iif <pod-veth>   # simulate arriving from the pod's veth
ip neigh show                            # ARP / neighbor table
ip rule
bridge fdb show dev flannel.1            # Flannel: remote VTEP MAC -> node IP
ip neigh show dev flannel.1
kubectl -n kube-system exec <cilium-pod> -- cilium-dbg bpf tunnel list   # Cilium: pod CIDR -> node IP
```
`ip route get ... iif` runs the kernel's real routing lookup, so it is the quickest way to see where a packet would go.

### Netfilter and connection tracking
```bash
iptables -V                              # "nf_tables" means the nft backend is in use
sudo iptables -t nat -L -n -v --line-numbers | head -60    # per-rule packet/byte counters
sudo iptables -t nat -S | grep -E "KUBE-SVC|KUBE-SEP"      # Service DNAT rules (empty with Cilium KPR)
sudo nft list ruleset | head -80
sudo apt install -y conntrack
sudo conntrack -L | grep 50051           # current connection table entries
sudo conntrack -E -p tcp --dport 50051   # live new/destroy events
cat /proc/sys/net/netfilter/nf_conntrack_count
```
To watch counters change while you send requests: `sudo watch -n1 'iptables -t nat -L KUBE-SERVICES -n -v'`.

Netfilter has a built-in per-packet trace that prints which rules each packet hit:
```bash
sudo nft add table ip tracedbg
sudo nft 'add chain ip tracedbg pre { type filter hook prerouting priority -400; }'
sudo nft add rule ip tracedbg pre tcp dport 50051 meta nftrace set 1
sudo nft monitor trace                   # run a request, read the chain-by-chain walk
sudo nft delete table ip tracedbg        # cleanup, don't leave it running
```

### tc, XDP and eBPF hooks
```bash
ip link show ens33 | grep -i xdp         # shows "xdp" if a program is attached
tc qdisc show dev <lxc-or-veth>
tc filter show dev <lxc> ingress         # Cilium programs (names start with cil_)
tc filter show dev <lxc> egress
sudo bpftool net show
sudo bpftool prog show | grep cil_
sudo bpftool prog tracelog               # prints bpf_printk output
```

### Sockets and TCP state
```bash
PODID=$(sudo crictl pods --name api-service -q)
sudo crictl inspectp $PODID | grep -m1 '"pid"'            # get the pod's PID
sudo nsenter -t <pid> -n ss -tinp                         # sockets inside the pod's namespace
sudo nsenter -t <pid> -n ss -tin state established '( dport = :50051 )'   # rtt, cwnd, retrans, bytes
nstat -az | grep -iE "retrans|drop|overflow"              # kernel-wide TCP/IP counters
cat /proc/net/snmp ; cat /proc/net/netstat
ss -uanp | grep 8472                                      # the VXLAN UDP socket
```
`ss -tin` shows RTT, congestion window and retransmits for each connection.

## 3. Tracing inside the kernel yourself

### ftrace: see the call tree of one function
```bash
sudo -i
cd /sys/kernel/tracing                   # or /sys/kernel/debug/tracing
grep -E "^vxlan_xmit$|^veth_xmit$|^ip_forward$" available_filter_functions

echo 0 > tracing_on; echo > trace
echo function_graph > current_tracer
echo vxlan_xmit > set_graph_function     # trace only this function and what it calls
echo 1 > tracing_on
# send a request from another terminal, then:
echo 0 > tracing_on
less trace                               # nested call tree with timings
echo nop > current_tracer ; echo > set_graph_function   # reset
```
Always filter. An unfiltered function tracer traces everything and slows the VM.

### Tracepoints: stable kernel events
```bash
grep -E "^(net|skb|tcp|sock|netfilter):" available_events | head -30
echo 1 > events/net/netif_receive_skb/enable
echo 1 > events/net/net_dev_xmit/enable
echo 1 > events/skb/kfree_skb/enable     # fires when a packet is dropped
echo 1 > events/tcp/tcp_retransmit_skb/enable
cat trace_pipe                           # live events (Ctrl+C), then write 0 to each enable file
```
On recent kernels `kfree_skb` includes a drop reason, which tells you why the kernel dropped the packet.

### perf: find where drops come from
```bash
sudo apt install -y linux-tools-common linux-tools-generic
sudo perf record -e skb:kfree_skb -ag -- sleep 10
sudo perf script | head -60              # drop call stacks
sudo perf trace -e 'net:*' -a -- sleep 5
```

### bpftrace: one-liners on the same hooks
```bash
sudo apt install -y bpftrace
sudo bpftrace -e 'tracepoint:skb:kfree_skb { @[ksym(args->location)] = count(); }'   # who drops packets
sudo bpftrace -e 'tracepoint:net:netif_receive_skb { @[args->name] = count(); }'     # RX per device
sudo bpftrace -e 'kprobe:vxlan_xmit { printf("vxlan_xmit by %s\n", comm); }'
```
`dropwatch` (`sudo apt install dropwatch`, then `sudo dropwatch -l kas`) is a simpler tool for the same drop question.

## 4. Do it by hand: count one ping through every hop

On the node where the api-service pod runs:

```bash
# 1. Snapshot counters before (replace names with yours)
for d in <pod-veth> flannel.1 ens33; do ip -s link show $d | sed -n '4p;6p' > /tmp/$d.before; done

# 2. Send exactly 5 pings from the pod to the data pod
POD=$(kubectl -n demo get pod -l app=api-service -o name)
kubectl -n demo debug $POD -it --image=nicolaka/netshoot --target=api-service -- ping -c5 10.244.0.15

# 3. Snapshot after and compare
for d in <pod-veth> flannel.1 ens33; do echo "== $d"; ip -s link show $d | sed -n '4p;6p'; cat /tmp/$d.before; done
```

You should see:
- The pod veth RX goes up by 5.
- The tunnel TX goes up by 5.
- `ens33` TX goes up by at least 5, since VXLAN adds about 50 bytes to each packet, so the byte count rises more than the packet count would suggest.

Add `sudo conntrack -L | grep icmp` to see the connection-tracking entry the kernel created for the flow. Combine it with `ip route get` and a tracepoint for a full manual trace of one packet.

## Where to read the source

The function names you see in traces map to files in the kernel source. Search for them at elixir.bootlin.com, or run `apt source linux` for your exact kernel.

| Stage | Function | File |
|---|---|---|
| Generic receive | `__netif_receive_skb_core` | `net/core/dev.c` |
| IP receive | `ip_rcv` | `net/ipv4/ip_input.c` |
| Forwarding | `ip_forward` | `net/ipv4/ip_forward.c` |
| veth transmit | `veth_xmit` | `drivers/net/veth.c` |
| VXLAN encap and decap | `vxlan_xmit`, `vxlan_rcv` | `drivers/net/vxlan/vxlan_core.c` |
| TCP receive | `tcp_v4_rcv` | `net/ipv4/tcp_ipv4.c` |

## Safety notes
- Tracing and netfilter-trace rules cost CPU, so remove them when done (`echo nop > current_tracer`, delete the nft table).
- Writing to `/sys/kernel/tracing` and loading kprobes need root.
- Don't run unfiltered function tracing on a busy node.

If you'd like, I can write a `stack-inspect.sh` script that finds the pod's veth, snapshots all these counters before and after a request, and prints a hop-by-hop report of what changed.

# Kubernetes and the CNI in one view

I covered pieces of this earlier (pod creation, the packet journey, the veth). This answer puts everything into one picture. The IPs are illustrative.

## 1. The layers

```
+---------------------------------------------------------------------+
| YOUR APPS      api-service (Go)  --gRPC-->  data-service (Rust)      |
+---------------------------------------------------------------------+
| SERVICE LAYER  Service name -> ClusterIP -> pod IP                   |
|                CoreDNS (names), kube-proxy or Cilium eBPF (load bal) |
+---------------------------------------------------------------------+
| CNI LAYER      pod IP, interface (veth), routes, cross-node tunnel   |
|                CNI plugin (on pod create/delete) + CNI agent (always)|
+---------------------------------------------------------------------+
| LINUX KERNEL   network namespaces, veth, bridge, routing, netfilter, |
|                eBPF, VXLAN                                           |
+---------------------------------------------------------------------+
| UNDERLAY       VMware network 192.168.17.0/24 (ens33)                |
+---------------------------------------------------------------------+
```

Each layer only talks to the one below it. Your Go code just dials a name. The CNI layer is what makes the pod IPs behind that name reachable.

## 2. The cluster

```
+--------------------------------------------------------------------------------------+
|  CONTROL PLANE (node A):  kube-apiserver <--> etcd   scheduler   controller-manager  |
+--------------------------------------------------------------------------------------+
                 ^                                                  ^
                 |                                                  |   <- watch/report: pods, nodes, services, endpoints
+-----------------------------------+              +-----------------------------------+
| NODE A (control-plane)            |              | NODE B (worker)                   |
| 192.168.17.135 CIDR 10.244.0.0/24 |              | 192.168.17.136 CIDR 10.244.1.0/24 |
|                                   |              |                                   |
| kubelet --CRI--> containerd       |              | kubelet --CRI--> containerd       |
|                     |             |              |                     |             |
|                  exec CNI         |              |                  exec CNI         |
|                     v             |              |                     v             |
| CNI plugin   /opt/cni/bin         |              | CNI plugin   /opt/cni/bin         |
| CNI agent    (DaemonSet)          |              | CNI agent    (DaemonSet)          |
| kube-proxy | Cilium eBPF          |              | kube-proxy | Cilium eBPF          |
|                                   |              |                                   |
| [POD data-service Rust]           |              | [POD api-service Go]              |
| [10.244.0.15  :50051]             |              | [10.244.1.23  :8080]              |
|       | veth                      |              |       | veth                      |
| [bridge | eBPF]                   |              | [bridge | eBPF]                   |
|       |                           |              |       |                           |
| [flannel.1 | cilium_vxlan]        |<==VXLAN====> | [flannel.1 | cilium_vxlan]        |
|       |                           |              |       |                           |
| [ens33] 192.168.17.135            |              | [ens33] 192.168.17.136            |
+-----------------------------------+              +-----------------------------------+
                 |                                                  |
========================================================================================
                        underlay: VMware network 192.168.17.0/24
```

Each node owns a slice of the pod network (a /24 of 10.244.0.0/16). That is what lets the CNI know which node a pod IP lives on and route to it.

## 3. How the CNI is involved: two separate jobs

**Job 1: setting up a pod (once, at creation).** This is the CNI plugin, a short-lived executable.

```
 scheduler picks node B
        |
 kubelet (node B) --CRI--> containerd
        |
        | 1. create pause container + EMPTY network namespace
        | 2. read /etc/cni/net.d/*          (which plugin?)
        | 3. exec /opt/cni/bin/<plugin>     env: CNI_COMMAND=ADD, CNI_NETNS, CNI_IFNAME=eth0
        v                                   stdin: JSON config
 CNI plugin:  create veth pair  ->  allocate IP (IPAM)  ->  set IP + routes in the pod
              ->  attach host end (bridge | eBPF)  ->  print JSON result
        |
 containerd starts your app inside that namespace.   On delete: CNI_COMMAND=DEL
```

**Job 2: keeping the network working (continuously).** This is the CNI agent, a DaemonSet that runs on every node. It watches the API server for nodes and pods, and keeps the routes, VXLAN forwarding entries (Flannel) or eBPF maps (Cilium) current. When a pod appears on node A, the agent on node B learns that `10.244.0.0/24` is reachable via node A.

## 4. A request end to end

```
 curl http://192.168.17.136:30080/products
   |  (1) NodePort -> Service api-service -> pod 10.244.1.23:8080
   v
 api-service (Go)
   |  (2) dial data-service.demo.svc.cluster.local:50051
   |  (3) DNS: CoreDNS (a pod, reached via the CNI) -> ClusterIP 10.96.77.12
   |  (4) ClusterIP -> real pod IP 10.244.0.15
   |        Flannel: kube-proxy iptables DNAT      Cilium: eBPF at connect()
   |  (5) packet 10.244.1.23 -> 10.244.0.15 leaves eth0 -> veth -> node B
   |  (6) node B routing: 10.244.0.0/24 is remote -> tunnel device
   |  (7) VXLAN: outer UDP 8472  192.168.17.136 -> .135,  inner = the pod packet
   v
 ==== VMware network ====
   |  (8) node A strips the outer headers, routes to the veth of 10.244.0.15
   v
 data-service (Rust)  -> reads db.json -> replies the same way in reverse
   v
 Go: protobuf -> JSON -> HTTP 200 -> curl
```

## 5. The key ideas

- **Flat pod network.** Every pod gets its own IP, and any pod can reach any other pod without NAT. That is the contract every CNI implements. It is why the Rust service sees B's real pod IP in its log.
- **A Service is a rule, not a device.** The ClusterIP exists only as a translation to a pod IP, done by kube-proxy (iptables) or Cilium (eBPF). The CNI only carries traffic between pod IPs.
- **Plugin plus agent.** The plugin runs briefly when pods are created or deleted, and the agent runs forever and keeps cross-node connectivity up to date.
- **Overlay versus underlay.** The VXLAN tunnel hides pod IPs inside ordinary UDP packets between the VMs, so the VMware network doesn't need to know about 10.244.x.x.
- **Same job, different method.** Flannel is simple (bridge `cni0`, VXLAN, iptables) and does no NetworkPolicy. Cilium replaces the bridge and iptables with eBPF, and adds policy and visibility with Hubble.

## 6. See it on your cluster

```bash
kubectl get nodes -o wide
kubectl get pods -A -o wide                    # CNI agent pods (one per node) and your demo pods
kubectl get node -o custom-columns=NAME:.metadata.name,CIDR:.spec.podCIDR
cat /etc/cni/net.d/*                           # which plugin containerd will call
ls /opt/cni/bin                                # the plugin binaries
ip route | grep 10.244                         # the route to the other node's pod CIDR
```

I can go deeper on any one box in these diagrams. The Cilium eBPF path (what happens at connect() and on the veth hook) and the exact Flannel VXLAN tables (`bridge fdb`, `ip neigh`) are the two I'd suggest next.

# Editing Cilium and analyzing the A↔B traffic

I couldn't run any of this (my sandbox has no cluster), so treat the commands as a verified plan, not tested output. The commands come from Cilium's docs and the code layout from its source, but file and function names shift between releases. Always `grep` your own checkout before trusting a name.

## Choose your approach

| Goal | Approach | Rebuild needed? |
|---|---|---|
| See what Cilium does with A↔B packets | Turn on Cilium's built-in debug and monitor | No |
| Change how Cilium handles packets (new log, new rule, new metric) | Edit the source, build an image, roll it into your cluster | Yes |
| Iterate quickly on code changes | Cilium's kind-based dev loop | Yes, but fast |

I'd start with the first and only edit code once you know what you want to change.

## 1. Analyze the traffic without editing code

Cilium has verbose debug groups. Run `cilium config set debug true` and `cilium config set debug-verbose datapath`, or use the Helm settings `debug.enabled=true` and `debug.verbose=datapath` to make it permanent. Turn it off when done, because it is noisy.

```bash
cilium config set debug true
cilium config set debug-verbose datapath

# find the agent pod on the node where api-service runs, and the pods' endpoint IDs
kubectl -n kube-system get pods -l k8s-app=cilium -o wide
kubectl -n kube-system exec <cilium-pod-on-node-B> -- cilium-dbg endpoint list

# per-packet datapath events for the api-service endpoint
kubectl -n kube-system exec <cilium-pod-on-node-B> -- \
  cilium-dbg monitor --related-to <api-endpoint-id> --type trace --type drop --type policy-verdict -v
```

The monitor can filter by event type: agent, capture, debug, drop, l7, policy-verdict, trace and trace-sock, with `-v` for more detail. For the most detail on a single pod, `cilium-dbg endpoint config <id> debug=true` turns on BPF-level debug for that endpoint, and setting `monitor-aggregation=none` temporarily stops Cilium from hiding individual trace events.

Each event shows the direction, the source and destination identities, connection state (new, established, reply), the 5-tuple and TCP flags. Send a request with `./scripts/test.sh` and match the events to hops 5 to 9 of the packet journey from earlier.

Cilium's state tables are also readable:
```bash
kubectl -n kube-system exec <cilium-pod> -- cilium-dbg bpf ct list global | grep 50051   # connection tracking
kubectl -n kube-system exec <cilium-pod> -- cilium-dbg bpf lb list                        # Service -> backend
kubectl -n kube-system exec <cilium-pod> -- cilium-dbg bpf tunnel list                    # pod CIDR -> node IP
```

## 2. Where the code lives

Cilium attaches `cil_from_container` to each pod's `lxc` interface, and `cil_from_overlay` and `cil_to_overlay` to `cilium_vxlan`. You can confirm this on your nodes with `sudo bpftool net show`.

```
 api pod eth0 --veth--> lxcB   [tc ingress: cil_from_container]   bpf/bpf_lxc.c
          |                      service lookup, conntrack, policy, encap decision
          |                      -> sends trace/drop events to `monitor` and Hubble
          v
 cilium_vxlan [tc egress: cil_to_overlay]                         bpf/bpf_overlay.c
          |
       ens33 ---- VMware network ----> node A ens33
          |
 cilium_vxlan [tc ingress: cil_from_overlay]                      bpf/bpf_overlay.c
          v
 lxcA  (policy check for delivery to the data pod)                bpf/bpf_lxc.c
          v
 data pod eth0
```

In `bpf_lxc.c`, the program on the pod's veth enters through `handle_xgress`, then `tail_handle_ipv4` and `handle_ipv4_from_lxc`, where Service destinations are handled. Trace events are sent by `send_trace_notify()` in `bpf/lib/trace.h`, and the event types are defined in `pkg/monitor/api/types.go`. These are the places to read first.

| What you want to change | Look in |
|---|---|
| Per-packet decisions on the pod's veth | `bpf/bpf_lxc.c` |
| VXLAN encapsulation and decapsulation | `bpf/bpf_overlay.c` |
| The physical NIC and host-side hooks | `bpf/bpf_host.c` |
| Trace and drop events | `bpf/lib/trace.h`, `bpf/lib/drop.h` |
| Event types shown by `monitor` | `pkg/monitor/api/types.go` |
| Agent logic, endpoint management | `daemon/`, `pkg/endpoint/` |
| Hubble flow parsing | `pkg/hubble/` |

## 3. Build your own Cilium and run it in your cluster

You need Docker, Go, git, make, about 20 GB of free disk space and plenty of patience. The first build takes a long time. Do it on the control-plane VM, which has 8 CPUs and 15 GB of RAM, and take a VMware snapshot first.

**Get the matching source.** Use the same version you have installed, so your changes sit on code you know works:
```bash
cilium version                      # note the installed agent version, e.g. 1.19.x
git clone https://github.com/cilium/cilium.git && cd cilium
git checkout v<that-version>
make dev-doctor
```
`make dev-doctor` checks that your dev environment has the tools it needs.

**Edit, then build the images:**
The documented build command is `make docker-cilium-image` for the agent and `make docker-operator-generic-image` for the operator, which produce `quay.io/cilium/cilium:latest` and `quay.io/cilium/operator-generic:latest` locally.
```bash
make docker-cilium-image            # builds the agent image (long on first run)
docker tag quay.io/cilium/cilium:latest lab/cilium-dev:dev1
docker save lab/cilium-dev:dev1 -o /tmp/cilium-dev1.tar
```
You only need to rebuild the operator if you changed it.

**Load it on both nodes** (same method as the lab images, no registry needed):
```bash
sudo ctr -n k8s.io images import /tmp/cilium-dev1.tar
scp /tmp/cilium-dev1.tar iamcloud@<worker-ip>:/tmp/
ssh -t iamcloud@<worker-ip> "sudo ctr -n k8s.io images import /tmp/cilium-dev1.tar"
```

**Roll it out:**
```bash
cilium upgrade --reuse-values \
  --set image.repository=lab/cilium-dev \
  --set image.tag=dev1 \
  --set image.useDigest=false \
  --set image.pullPolicy=Never

kubectl -n kube-system rollout status ds/cilium
cilium status --wait
kubectl -n kube-system exec ds/cilium -- cilium-dbg version
```

For each new change, build under a new tag (`dev2`, `dev3`), import it, and re-run the upgrade with the new tag. Reusing a tag makes Kubernetes skip the restart.

## 4. Example edit: log every A↔B packet in the eBPF datapath

This is a sketch to adapt, not a drop-in patch. Names, signatures and variables differ between versions, so open the file and copy the style of the nearby code.

In `bpf/bpf_lxc.c`, find `handle_ipv4_from_lxc()`. After the connection tuple is filled in, add a block like this:

```c
/* LAB: flag gRPC traffic from the api pod to the data service */
#ifdef DEBUG
if (tuple->dport == bpf_htons(50051))
    cilium_dbg(ctx, DBG_GENERIC, 50051, ct_status);   /* shows up in `monitor --type debug` */
#endif
```

Things to know when editing eBPF:
- `cilium_dbg()` messages only appear when Cilium's debug mode is on, and show up with `cilium-dbg monitor --type debug`.
- You can also copy an existing `send_trace_notify(...)` call from nearby code to send your own trace event.
- The kernel's **verifier** must accept the program: no unbounded loops, a small stack (512 bytes), and checked bounds on every packet read. A rejected program means the agent fails to regenerate that endpoint.
- Compile errors and verifier rejections appear in the agent log: `kubectl -n kube-system logs ds/cilium | grep -iE "error|verifier|compile"`.
- `make -C bpf checkpatch` checks your BPF changes against the project's coding style.

After you load the new image, send a request and watch:
```bash
kubectl -n kube-system exec <cilium-pod-on-node-B> -- cilium-dbg monitor --type debug
sudo bpftool prog tracelog          # if you used a printk-style helper instead
```

## 5. A faster dev loop with kind

Cilium's own development flow uses kind: `make kind` creates a cluster, `make kind-image` builds the images and loads them in, and `make kind-install-cilium` installs Cilium. On Linux, `make kind-image-fast` builds locally and mounts the new binary and the BPF source into the running container, which shortens the edit cycle a lot. The `WORKERS` variable sets how many worker nodes the cluster gets, so you can reproduce your two-node A and B layout:

```bash
cd cilium
WORKERS=1 make kind
make kind-image
make kind-install-cilium
# then load the lab images into kind and deploy as before:
kind load docker-image lab/data-service-rs:1.0 lab/api-service-go:1.0
./scripts/deploy.sh <kind-control-plane-node> <kind-worker-node>
```

I'd do the actual editing here, because a broken change in kind costs you nothing. Then run the finished build in your kubeadm cluster as in section 3.

## 6. Safety and rollback

- **A broken Cilium breaks pod networking.** A bad BPF change can leave pods without connectivity, including CoreDNS. Snapshot the VM before the first rollout.
- **Roll back** with `helm -n kube-system rollback cilium` (you'll have helm from the Kubeshark step), or run the upgrade again with the stock image repository and tag.
- **Debug mode is expensive.** Turn it off afterwards with `cilium config set debug false`.
- **Pin versions.** Build from the tag that matches your installed Cilium. Mixing a new agent with an old operator or chart can fail in confusing ways.

## 7. Suggested learning path

1. Do section 1 with `./scripts/test.sh` running, and read the events line by line.
2. Open `bpf/bpf_lxc.c` and follow `handle_ipv4_from_lxc` for the path you saw in the monitor. Use `grep -rn send_trace_notify bpf/` to find the exact trace points.
3. Make the smallest possible change (one `cilium_dbg` line) in a kind cluster.
4. Move on to a real behavior change, such as counting A-to-B packets in a BPF map, and read it with `cilium-dbg bpf` or `bpftool map dump`.
5. Roll the finished build into your kubeadm cluster.

If you'd like, I can write a `build-cilium-dev.sh` script that builds the image, loads it on both nodes and upgrades Cilium in one command, or walk through reading `handle_ipv4_from_lxc` section by section once you've checked out the code.

The BPF C file passes a syntax and type check. I'm now adding the lab runner, the bpftrace scripts, the netfilter kernel module and the README, then I'll package it all.

# Tracking packets in the kernel network stack, by editing kernel source and at the XDP/eBPF level

I put a working lab in `kernel-net-lab.tar.gz`. I could not run it, because my sandbox has no kernel to load programs into. The eBPF C passed a syntax and type check with stub headers, and the shell scripts passed `bash -n`. The kernel module and bpftrace scripts are unchecked. Your first run on the VM is the real test, so send me any error.

## Three levels, from safest to most invasive

| Level | Method | Reboot? | Risk |
|---|---|---|---|
| Observe | bpftrace, kprobes, tracepoints | no | very low |
| Extend | eBPF (XDP and tc), a netfilter kernel module | no | low (a module can crash the kernel) |
| Modify | patch the kernel source, build, boot | yes | highest |

For tracking packets, eBPF is usually enough. Patch the kernel itself only when you want to learn how the stack works, or need something no hook gives you.

## Where each hook sits in the kernel path

```
 RX:  NIC / veth / vxlan device
        |
        v
      [ XDP ]            generic (skb) or native (driver)        eBPF   earliest, raw frame
        |
        v
      [ tc ingress ]     cls_bpf / tcx                           eBPF   skb + mark, ifindex
        |
        v
      [ AF_PACKET taps ]  tcpdump sees packets here
        |
        v
      [ ip_rcv ] -> netfilter PREROUTING -> routing -> LOCAL_IN | FORWARD    kprobe / module hook
        |
        v
      [ tcp_v4_rcv ] -> socket queue -> your Go/Rust process

 TX:  app write -> tcp_sendmsg -> ip_output -> netfilter OUTPUT/POSTROUTING
        -> [ dev_queue_xmit ] -> [ tc egress ] -> driver / veth_xmit / vxlan_xmit
        (XDP does not see ordinary TX traffic, only RX)
```

Any function in this path can take a kprobe or fentry. The stable tracepoints are in the `net:*`, `skb:*` and `tcp:*` groups.

## How to identify "the same packet"

The kernel has no per-packet ID, so pick one:

- **skb pointer.** It stays the same on one host while the packet lives. It changes after a clone, and it never carries across nodes.
- **Flow tuple plus TCP sequence number.** This is stable across hops, tunnels (log the inner header) and nodes. Use this one for A↔B across VXLAN.
- **XDP metadata or `skb->mark`.** Advanced: pass a tag from XDP to tc on the same host.

The lab logs the tuple, sequence number and flags at each hook, so you can line up one packet's journey.

## Level 1: Patch the kernel source

Take a VMware snapshot first, because a bad kernel can fail to boot. You also need about 40 GB of free disk space, and the first build takes 30 to 90 minutes.

```bash
# 1. enable source packages (Ubuntu's deb822 format) and get the tools
sudo sed -i 's/^Types: deb$/Types: deb deb-src/' /etc/apt/sources.list.d/ubuntu.sources
sudo apt update
sudo apt install -y build-essential bc bison flex libssl-dev libelf-dev libncurses-dev dwarves fakeroot rsync cpio kmod

# 2. fetch the source and check it matches your running kernel
apt source linux
cd linux-*/ && head -1 debian.master/changelog       # compare with: uname -r

# 3. start from your running kernel's config
cp /boot/config-$(uname -r) .config
scripts/config --disable SYSTEM_TRUSTED_KEYS --disable SYSTEM_REVOCATION_KEYS
scripts/config --set-str LOCALVERSION "-netlab"
make olddefconfig

# 4. build and install
make -j$(nproc) bindeb-pkg
sudo dpkg -i ../linux-image-*netlab*.deb ../linux-headers-*netlab*.deb
sudo reboot            # pick the "-netlab" kernel in GRUB if it isn't the default
```

Keep BTF enabled (the default in Ubuntu's config), because bpftrace and CO-RE eBPF programs need it. If the new kernel fails to boot, choose the old one under **GRUB → Advanced options**.

**Where to edit**

| What you want to see | File and function |
|---|---|
| Generic receive, generic XDP, tc ingress, taps | `net/core/dev.c`: `__netif_receive_skb_core` |
| IP receive and forward | `net/ipv4/ip_input.c` (`ip_rcv`), `net/ipv4/ip_forward.c` (`ip_forward`) |
| IP transmit | `net/ipv4/ip_output.c` (`ip_output`) |
| TCP receive | `net/ipv4/tcp_ipv4.c`: `tcp_v4_rcv` |
| veth hop | `drivers/net/veth.c`: `veth_xmit` |
| VXLAN encap and decap | `drivers/net/vxlan/vxlan_core.c`: `vxlan_xmit`, `vxlan_rcv` |
| Drop reasons | `include/net/dropreason*.h` |
| Existing tracepoints | `include/trace/events/net.h` |

**Example patch:** in `tcp_v4_rcv()`, add this right after the line that re-reads `iph = ip_hdr(skb);` and before the `TCP_SKB_CB` assignments:

```c
	/* NETLAB: trace the gRPC port */
	if (unlikely(ntohs(th->dest) == 50051 || ntohs(th->source) == 50051))
		trace_printk("netlab tcp_v4_rcv skb=%px dev=%s %pI4:%u -> %pI4:%u seq=%u\n",
			     skb, skb->dev->name,
			     &iph->saddr, ntohs(th->source),
			     &iph->daddr, ntohs(th->dest), ntohl(th->seq));
```

Rebuild only what changed, which is much faster than the first build:

```bash
make -j$(nproc) && sudo make modules_install install && sudo reboot
sudo cat /sys/kernel/tracing/trace_pipe          # after boot, run a request
```

`trace_printk` is fine for a lab and prints a "NOTICE" banner in the log. The proper long-term method is a real tracepoint defined with `TRACE_EVENT` in `include/trace/events/net.h`, which `perf` and bpftrace can then attach to.

To avoid rebooting your VM on every change, `virtme-ng` (`vng`) can build and boot a kernel from your source tree inside QEMU. Run `vng --help` for the exact flags on your version.

## Level 2: A kernel module with netfilter hooks

This changes nothing in the kernel itself. `module/netlab_hook.c` registers hooks at all five IPv4 netfilter points and logs every TCP packet on the port you choose:

```bash
cd module
sudo apt install -y linux-headers-$(uname -r) build-essential
make
sudo insmod netlab_hook.ko port=50051
sudo dmesg -w | grep netlab          # in another terminal run ./scripts/test.sh
sudo rmmod netlab_hook
```

You get one line per hook (PRE_ROUTING, FORWARD, POST_ROUTING and so on) with the skb pointer, in and out devices, tuple and sequence number. Two limits:

- It only sees the host network namespace.
- With Cilium's eBPF host routing, packets between a pod's veth and the NIC can skip netfilter completely. An eBPF or kprobe tracer will still see them.

An unsigned module is refused if Secure Boot is on.

## Level 3: XDP and eBPF

`ebpf/pkt_track.bpf.c` has four programs, all observe-only (`XDP_PASS` and `TC_ACT_OK`):

| Program | Hook | What it logs |
|---|---|---|
| `xdp_track` | XDP | TCP packets for the tracked port |
| `xdp_vxlan_track` | XDP | the pod's inner TCP packet, read through the VXLAN header (UDP 8472) |
| `tc_ingress` | tc/tcx ingress | same, after XDP |
| `tc_egress` | tc/tcx egress | same, on the way out |

Each event prints the interface index, source and destination IP and port, TCP sequence and ack numbers, the flags byte and the payload size. A per-hook counter map named `hits` counts packets. Output goes to the kernel trace buffer through `bpf_printk`.

**Run the safe lab.** It uses a private veth pair and a namespace, so it can't touch `ens33` or Cilium's devices:

```bash
sudo apt install -y clang llvm libbpf-dev bpftool netcat-openbsd iproute2
cd kernel-net-lab/ebpf
./lab.sh 8080
```

The script builds the object, creates the veth lab, attaches the programs, sends one TCP exchange with `nc`, and prints the trace. You should see the same packet at `XDP`, then at `TC-IN`, with the reply at `TC-OUT`. The flags byte reads `0x02` for SYN, `0x12` for SYN-ACK, `0x10` for ACK, `0x18` for PSH-ACK and `0x11` for FIN-ACK. That order is the real kernel order: generic XDP runs first, then tc ingress, then the IP stack.

**Verifier note:** the kernel's verifier checks every packet read against `data_end`. The code does that on each header. If you edit it and the load fails, `bpftool prog loadall` prints the verifier log.

## Applying this to your A↔B cluster

Cilium already manages tc programs on every `lxc*` interface and `cilium_vxlan`, and possibly XDP on `ens33` if you enabled acceleration. Attaching your own programs there can conflict or replace Cilium's. Safer options on the real cluster:

1. **Passive probes** (kprobe, fentry, tracepoints) never conflict. Use the bpftrace scripts below.
2. **XDP on the VXLAN interface:** use `xdp_vxlan_track` on `ens33` in generic mode, but first check `ip link show ens33 | grep xdp` and `bpftool net show dev ens33`. If Cilium has an XDP program there, use a chaining tool such as `xdp-loader` from xdp-tools instead of replacing it.
3. **tc:** tcx lets several programs share a hook, but mixing it with classic `tc filter` on the same device can fail. Check `bpftool net show dev <if>` before attaching.
4. **Rebuild with the port:** `make TRACK_PORT=50051`.

For cross-node tracking, record the tuple plus TCP sequence number on both nodes and match them. Timestamps from the trace buffer are per-machine, so they aren't directly comparable. Sync both clocks with `chrony` and expect millisecond-level accuracy at best.

## bpftrace: time each packet through the stack

```bash
sudo bpftrace bpftrace/stack_path.bt 50051
```

`stack_path.bt` records a timestamp at `ip_rcv`, keyed by the skb pointer. It prints the time elapsed when the same skb reaches `tcp_v4_rcv`, for packets on your port. This gives per-packet latency through the IP stack on that node, which is useful to compare with and without Cilium policies.

`fn_trace.bt` prints every pass through `veth_xmit`, `ip_rcv`, `ip_forward`, `ip_output`, `vxlan_xmit`, `vxlan_rcv` and `tcp_v4_rcv` with the skb pointer. Run it on a quiet node with one request and follow one `skb=0x...` down the list. Check that each function exists on your kernel with `sudo bpftrace -l 'kprobe:vxlan*'`, and delete the lines for any that don't, because an unknown probe aborts the whole script. Inlined functions can also fail to attach.

## Suggested path

1. Run `./lab.sh` and read the XDP, TC-IN and TC-OUT lines for one exchange.
2. Run `stack_path.bt` on the node while you send requests with `./scripts/test.sh`.
3. Load the netfilter module and compare its hook order with the eBPF output.
4. Run `fn_trace.bt` once and map each function to the files in the table above.
5. Optionally build the patched kernel and watch your `trace_printk` appear.
6. For a real tool, replace `bpf_printk` with a ring buffer and write the user-space reader in Go (`cilium/ebpf` with `bpf2go`) or Rust (`aya`). It would merge events from both nodes into one timeline.

If you'd like, I can write that Go or Rust reader next. It would take events from a ring buffer, group them by tuple and sequence number, and print a hop-by-hop timeline for each request.

# How to learn cloud, networking, security, Linux kernel, Kubernetes, containers, CNI and microservices

You are already learning the best way. You build something, break it, and trace what actually happens. The rest of this is about putting those topics in a good order and picking good sources.

## 1. The order matters

```
 Linux basics --> Networking --> Containers --> Kubernetes --> CNI / eBPF --> Service mesh
      |              |               |              |
      +--> Kernel ---+--- Security --+--------------+
 Cloud (VPC, IAM, managed K8s) rests on networking + security
 Microservices + observability sit on top of Kubernetes
```

Containers are Linux features (namespaces, cgroups, veth). Kubernetes networking is Linux networking. CNI and eBPF are the Linux kernel. If the bottom layers are shaky, everything above feels like magic. If they're solid, the upper layers are mostly names for things you already understand.

## 2. Habits that work for all of it

- **Build, break, trace.** Every concept gets a lab, then a deliberate failure, then a trace of what happened. Keep one GitHub repo as a lab journal.
- **Read primary sources.** Man pages (`man 7 namespaces`, `man 7 ip`), kernel docs at docs.kernel.org, RFCs (791 IP, 793 TCP, 7348 VXLAN), the CNI spec and Kubernetes enhancement proposals (KEPs).
- **Write it up.** Explaining a packet's path in your own words (like the diagrams earlier) finds gaps fast.
- **Time-box.** A steady 8 to 10 hours a week beats bursts: about 3 reading, 5 hands-on, 1 writing, 1 review.
- **Treat certifications as checkpoints, not goals.** Check the current curriculum on the issuer's site before you pay.

## 3. Topic by topic

### Linux and the kernel
- **Books:** *How Linux Works* (Ward), *The Linux Programming Interface* (Kerrisk), *Operating Systems: Three Easy Pieces* (free online), *Linux Kernel Development* (Love), *Systems Performance* (Gregg).
- **Free:** man7.org, LWN.net (read the networking and BPF articles), kernelnewbies.org, docs.kernel.org/networking, Bootlin's free training slides, MIT 6.S081 (xv6) if you want the OS internals course.
- **Projects:** a tracing session with `bpftrace` and `perf`, the kernel build and `trace_printk` patch from the last answer, and a small kernel module.
- **Go further:** read `net/core/dev.c` and `net/ipv4/tcp_ipv4.c` along with a trace of a real packet. Later, send a documentation fix or a selftest to the kernel.

### Networking
- **Books:** *Computer Networking: A Top-Down Approach* (Kurose and Ross), *TCP/IP Illustrated Vol. 1* (Stevens, Fall), *High Performance Browser Networking* (Grigorik, free online).
- **Free:** Beej's Guide to Network Programming, Julia Evans' zines on networking and debugging, Cloudflare's blog, packagecloud's "Monitoring and Tuning the Linux Networking Stack" series, and Stanford CS144 (you build a TCP stack).
- **Skills to build:** read packets in Wireshark and `tcpdump` until the TCP handshake, retransmission and MTU issues feel ordinary. Learn subnetting, routing, NAT, DNS, TLS, and how VXLAN and VLAN work.
- **Projects:** the veth and namespace lab, then a bridge, then a VXLAN tunnel between two VMs by hand (without Kubernetes).

### Containers
- **Learn:** namespaces, cgroups, overlay filesystems, OCI images, and the split between Docker, containerd and runc.
- **Resources:** Liz Rice's "Containers from Scratch" talk, *Container Security* (Rice), and iximiuz Labs for hands-on playgrounds.
- **Project:** build a mini container runtime in Go or Rust that uses `clone` with namespaces, a `chroot` or pivot_root, and a cgroup limit. This single project explains Docker, Kubernetes pods and CNI at once.

### Kubernetes
- **Start:** the official tutorials, then *Kubernetes in Action* (Lukša).
- **Go deep:** Kelsey Hightower's *Kubernetes The Hard Way*, then *Production Kubernetes* and *Kubernetes Patterns*. Read the architecture docs and a few KEPs.
- **Practice:** killercoda.com for free browser labs, or killer.sh if you plan to sit CKA or CKAD.
- **Projects:** your two-node kubeadm cluster is a good start. Add RBAC, resource limits, probes, rolling updates, PodDisruptionBudgets and a failed-node exercise (shut a node down and watch).

### CNI, eBPF and XDP
- **Spec:** read the CNI `SPEC.md` in the containernetworking/cni repository. It's short.
- **Books:** *Learning eBPF* (Rice), *BPF Performance Tools* (Gregg).
- **Hands-on:** the xdp-project's `xdp-tutorial` on GitHub (the best structured XDP course), ebpf.io, Cilium's docs and Isovalent's free labs, and the Cilium community Slack.
- **Projects:** write your own CNI plugin in Go (a simple bridge plugin using the `containernetworking/plugins` library) and run it in your cluster. Then build the packet tracker with a ring buffer and a user-space reader, and finally read Cilium's `bpf_lxc.c`.

### Security
- **Layers:** Linux (capabilities, seccomp, AppArmor or SELinux), containers (rootless, image scanning, supply chain), Kubernetes (RBAC, Pod Security, NetworkPolicy, secrets), network (TLS, mTLS, zero trust), application (OWASP Top 10).
- **Resources:** *Container Security* (Rice), *Security Engineering* (Anderson, free online), PortSwigger Web Security Academy (free), OWASP cheat sheets, the CIS benchmarks, and the Kubernetes security docs.
- **Hands-on:** Kubernetes Goat (a deliberately vulnerable cluster), TryHackMe or Hack The Box, kube-bench, Trivy and Falco or Tetragon.
- **Projects:** attack your own lab (escape a privileged pod, read a service account token), then fix it with RBAC, NetworkPolicy and Pod Security. Write a Cilium policy that only lets api-service reach data-service. Consider CKS later.

### Cloud
- **Pick one provider first.** AWS is the most common, and what you learn maps to Azure and GCP.
- **Path:** Cloud Practitioner basics, then Solutions Architect Associate content (courses from Adrian Cantrill or Stephane Maarek are well regarded). Spend your hands-on time on VPC, subnets, route tables, security groups, IAM, load balancers and managed Kubernetes.
- **Infrastructure as code:** Terraform or OpenTofu, using the provider's own tutorials.
- **Project:** rebuild your A and B lab on managed Kubernetes (EKS or GKE) with Terraform. Compare how its CNI differs from Flannel and Cilium.
- **Set a budget alert on day one** and destroy resources when you finish a lab, so a forgotten cluster doesn't cost you money.

### Microservices and observability
- **Books:** *Building Microservices* (Newman), *Designing Data-Intensive Applications* (Kleppmann, the single best book for this area), *Release It!* (Nygard), the free *Site Reliability Engineering* book, *Observability Engineering*.
- **Skills:** timeouts, retries, circuit breakers, idempotency, API versioning, service discovery, tracing, metrics, logs.
- **Tools:** gRPC docs, OpenTelemetry, Prometheus and Grafana, Jaeger, and a service mesh (Istio, Linkerd or Cilium's).
- **Projects:** extend your Rust and Go services with a third service, OpenTelemetry tracing across A and B, Prometheus metrics, a timeout and retry policy, and failure injection (kill pods, add latency with `tc netem`) to see how the system behaves.

## 4. A six-month sketch (about 10 hours a week)

| Months | Focus | Milestone project |
|---|---|---|
| 1 | Linux and networking fundamentals | Build a container by hand with netns, veth, a bridge and VXLAN |
| 2 | Containers and Docker internals | A mini container runtime in Go or Rust |
| 3 | Kubernetes (Hard Way, CKA content) | Your two-node cluster, RBAC and a node-failure drill |
| 4 | CNI, eBPF and XDP | Your own CNI plugin plus the packet tracker with a user-space reader |
| 5 | Security | Attack and harden your cluster, write NetworkPolicy and Cilium policy |
| 6 | Cloud, microservices and observability | Deploy A and B on managed Kubernetes with tracing and metrics, via Terraform |

The kernel track runs alongside all six months: read an LWN article a week, and build and patch the kernel once.

## 5. Build a portfolio as you go

Put every lab in a repo with a README that has your diagrams and what you learned, the way we've done in this conversation. A well-explained packet-trace project, a CNI plugin, or an eBPF tracer shows more than a certificate does. Open source is a good next step: documentation and "good first issue" tickets in Cilium, Kubernetes or Linux kernel selftests are realistic places to start.

## 6. Pitfalls to avoid

- **Collecting tutorials without building.** If you read for more than two hours without touching a terminal, switch to a lab.
- **Skipping the foundations** to reach Kubernetes or eBPF faster. You'll hit confusing problems that are really TCP or Linux routing questions.
- **Learning every cloud at once.** Go deep on one.
- **Fixing instead of understanding.** When a lab breaks, trace why before you fix it. That is where most of the learning happens.

If you tell me your goal (platform or SRE, network or security engineering, or kernel and eBPF development) and how many hours a week you can spare, I can turn this into a week-by-week plan with specific exercises built on the cluster and code you already have.

# Protocols and technologies in cloud, cloud-native and microservices

This is a map of what you will meet and what each piece does in a real cloud. The earlier answers covered how to practice them.

## 0. The layers

```
 APPLICATION   REST/JSON  gRPC  GraphQL  WebSocket  Kafka  AMQP  MQTT  CloudEvents
 SECURITY      TLS/mTLS  OAuth2/OIDC  JWT  SPIFFE  IAM  WireGuard/IPsec
 SERVICE       DNS  load balancing  service mesh (xDS)  API gateway  Gateway API
 TRANSPORT     TCP  UDP  QUIC
 NETWORK       IPv4/IPv6  ICMP  BGP  NAT  ECMP/Anycast
 OVERLAY       VXLAN  Geneve  GRE  (pod and VPC networks)
 LINK          Ethernet  ARP/NDP  VLAN  veth  bridges
 PLATFORM      KVM/virtio  containers (OCI)  CRI  CNI  CSI  Kubernetes API
```

## 1. Cloud networking protocols

| Protocol | What it does | Where it shows up in cloud |
|---|---|---|
| **Ethernet, ARP/NDP, VLAN** | Local delivery and address resolution | Virtual NICs, node networks, veth pairs |
| **IPv4 / IPv6, ICMP** | Addressing, routing, errors and ping | VPC and subnet CIDRs, pod IPs, path MTU discovery |
| **TCP** | Reliable byte stream | Nearly all service traffic |
| **UDP** | Connectionless datagrams | DNS, tunnels, video, QUIC |
| **QUIC / HTTP/3** | Encrypted transport over UDP | CDNs and some load balancers |
| **DNS** (and DoH/DoT, DNSSEC) | Name to address, service discovery | Managed DNS, CoreDNS in Kubernetes |
| **DHCP** | Hands addresses to instances | VPC DHCP options, node boot |
| **NAT (SNAT/DNAT)** | Address translation | NAT gateways, Services, masquerading |
| **BGP** | Exchanges routes between networks | Dedicated links to on-prem, Cilium and Calico BGP, MetalLB |
| **ECMP, Anycast** | Spreads traffic over equal paths, one IP at many places | Global load balancers, CDNs |
| **VXLAN, Geneve, GRE** | Overlay tunnels (L2 or L3 inside UDP/IP) | Flannel, Cilium, OVN, gateway appliances |
| **IPsec, WireGuard** | Encrypted tunnels | Site-to-site VPNs, node-to-node pod encryption |
| **TLS 1.3, mTLS, X.509** | Encryption and identity | HTTPS everywhere, service-to-service security |
| **PROXY protocol, X-Forwarded-For** | Preserve client IP through proxies | L4 and L7 load balancers |
| **BFD, LACP** | Fast failure detection, link aggregation | Underlay data-centre networks |
| **NetFlow, IPFIX, sFlow, VPC Flow Logs** | Flow telemetry | Security analysis, troubleshooting |

**How to use these in the cloud**
1. Design a VPC with subnets, route tables and an internet gateway, and put private workloads behind a NAT gateway.
2. Control traffic with security groups (stateful, per instance) and network ACLs (stateless, per subnet).
3. Connect networks with peering, a transit hub, a VPN (IPsec) or a dedicated line (BGP).
4. Put a load balancer in front: L4 for raw TCP and UDP, L7 for HTTP routing and TLS termination.
5. Use private endpoints so traffic to managed services never crosses the public internet.
6. Turn on flow logs and read them when something is blocked.

## 2. Cloud computing: compute, storage, identity and management

| Area | Technologies | What to know |
|---|---|---|
| **Virtualization** | KVM/QEMU, Xen, Hyper-V, virtio, SR-IOV, DPDK, SmartNICs | Virtio gives VMs fast virtual NICs and disks. SR-IOV and DPDK skip the kernel for speed. |
| **Lightweight isolation** | Firecracker microVMs, gVisor, Kata Containers | Used for serverless and multi-tenant safety. |
| **Block storage** | iSCSI, NVMe over Fabrics | Network-attached disks for VMs and volumes |
| **File storage** | NFS, SMB/CIFS | Shared volumes (managed file services speak these) |
| **Object storage** | S3 API (HTTP, REST, signed requests), Ceph/Rook | Backups, artefacts, data lakes, static sites |
| **Identity and auth** | OAuth 2.0, OpenID Connect, SAML, JWT, LDAP, Kerberos, SCIM, API-signing schemes | Single sign-on, tokens, roles for machines |
| **Workload identity** | IAM roles, IRSA and similar, SPIFFE/SPIRE | Pods and VMs get short-lived credentials with no stored keys |
| **Management APIs** | REST over HTTPS (some gRPC), OpenAPI | Everything in a cloud is an API call |
| **Infrastructure as code** | Terraform/OpenTofu, CloudFormation, Bicep, Pulumi, Ansible, Crossplane | Declare infrastructure in files, review it and apply it |
| **Provisioning** | cloud-init, Packer, PXE, IPMI/Redfish | First boot configuration and image building |
| **Time** | NTP, PTP, chrony | Needed for logs, certificates and distributed systems |
| **Remote access** | SSH, RDP, session managers | Prefer short-lived and audited access |

**How to use these in the cloud**
- Never use long-lived keys. Give each workload a role (or a workload identity) and let it fetch temporary credentials.
- Put everything in Terraform so environments are reproducible and reviewable.
- Use object storage for anything that isn't a database, and lock down its bucket policies.
- Use a secrets service and a key service (KMS) for passwords and encryption keys.

## 3. Cloud-native: containers and Kubernetes

| Technology | What it does |
|---|---|
| **OCI image, runtime and distribution specs** | The standard container formats (Docker, containerd, runc, registries) |
| **CRI** (gRPC) | How kubelet talks to containerd or CRI-O |
| **CNI** (exec plus JSON) | How a runtime gives a pod its network (Flannel, Calico, Cilium, cloud VPC CNIs) |
| **CSI** (gRPC) | How Kubernetes attaches storage from any vendor |
| **Kubernetes API** (REST/HTTPS with watch) | The control interface; everything is an object |
| **etcd** (Raft consensus, gRPC) | The cluster's database |
| **CRDs and operators** | Extend Kubernetes with your own object types and controllers |
| **Admission webhooks, OPA/Gatekeeper, Kyverno** | Enforce policy when objects are created |
| **Service, EndpointSlice, CoreDNS** | Stable names and virtual IPs for pods |
| **kube-proxy** (iptables, IPVS, nftables) or **Cilium eBPF** | Implements Services |
| **Ingress, Gateway API** | HTTP routing into the cluster |
| **NetworkPolicy, CiliumNetworkPolicy** | Who may talk to whom |
| **RBAC, Pod Security, seccomp, AppArmor** | Access control and sandboxing |
| **Helm, Kustomize** | Package and customize manifests |
| **GitOps (Argo CD, Flux)** | Git is the source of truth, the cluster syncs from it |
| **eBPF and XDP** (Cilium, Tetragon, Falco) | Fast networking, observability and runtime security |
| **Sigstore/cosign, SBOM (SPDX, CycloneDX), SLSA** | Supply chain security: signed images and bills of materials |
| **Knative, KEDA** | Serverless and event-driven autoscaling |
| **HPA, VPA, Cluster Autoscaler** | Scale pods and nodes |

**How to use these in the cloud**
1. Use the managed Kubernetes service so the control plane is run for you.
2. Learn which CNI the provider uses. Some give pods real VPC IPs with no overlay, and some are Cilium-based. This changes how you plan IP space and policy.
3. Build images in CI, scan and sign them, and push them to the provider's registry.
4. Deploy through GitOps instead of running `kubectl apply` by hand.
5. Set resource requests, probes and autoscaling for every workload.
6. Enforce NetworkPolicy and Pod Security from the start.

## 4. Microservices: how services talk and how they survive failure

### Synchronous communication

| Protocol | Style | Use when |
|---|---|---|
| **HTTP/1.1 + JSON (REST)** | Resources and verbs, human-readable | Public APIs, browsers, broad compatibility |
| **gRPC** (HTTP/2 + protobuf) | Typed contracts, streaming, compact | Internal service-to-service calls (like your A and B) |
| **GraphQL** | Client chooses fields | Aggregating data for web and mobile clients |
| **WebSocket, Server-Sent Events** | Long-lived push | Chat, live dashboards |
| **JSON-RPC, Thrift** | Other RPC styles | Specific ecosystems |

### Asynchronous communication

| Technology | What it is | Typical use |
|---|---|---|
| **Kafka** (binary over TCP) | Distributed log | Event streams, high volume, replay |
| **RabbitMQ / AMQP** | Broker with queues and routing | Task queues, work distribution |
| **MQTT** | Lightweight pub/sub | IoT devices |
| **NATS, Pulsar** | Messaging and streaming | Low-latency messaging, multi-tenant streaming |
| **Cloud queues and topics** | Managed queue, pub/sub and event buses | Decoupling without running brokers |
| **CloudEvents, AsyncAPI** | Event envelope and event API description | Interoperable event formats |
| **Webhooks** | HTTP callbacks | Notifying third parties |

### Data formats and contracts
- **Formats:** JSON, Protocol Buffers, Avro (with a schema registry), MessagePack, FlatBuffers, YAML.
- **Contracts:** OpenAPI for REST, `.proto` files for gRPC, AsyncAPI and schema registries for events.
- **Rule:** never change a published contract in a breaking way. Add fields, version endpoints, and keep old versions alive until clients move.

### Resilience and design patterns

| Pattern | Purpose |
|---|---|
| **Timeouts, retries with backoff and jitter** | Survive slow or flaky dependencies without piling on load |
| **Circuit breaker, bulkhead** | Stop failures spreading between services |
| **Idempotency keys** | Make retries safe |
| **Rate limiting, load shedding** | Protect a service from overload |
| **API gateway, BFF** | One entry point (auth, routing, throttling) per client type |
| **Saga** | Multi-service transactions without a distributed lock |
| **CQRS and event sourcing** | Separate read and write models, keep history as events |
| **Transactional outbox plus change data capture** (Debezium) | Publish events reliably when data changes |
| **Sidecar and service mesh** | Move retries, mTLS and telemetry out of application code |
| **Service discovery** | DNS or a registry so services find each other |
| **Blue-green and canary releases** | Roll out safely and roll back fast |
| **Feature flags** | Release code without turning it on |
| **Strangler fig** | Move from a monolith gradually |

### Data and coordination
- **Databases:** PostgreSQL and MySQL (their own wire protocols), Redis (RESP), Cassandra (CQL), MongoDB, and the managed equivalents.
- **Consensus and membership:** Raft (etcd, Consul), Paxos, gossip protocols (SWIM) and CRDTs, which sit under many distributed systems.
- **Rule of thumb:** each service owns its data. Share through APIs or events, not through a shared database.

### Observability

| Technology | Role |
|---|---|
| **OpenTelemetry** (OTLP over gRPC or HTTP) | Traces, metrics and logs from your code |
| **W3C Trace Context** (`traceparent` header) | Carries a trace ID across services |
| **Prometheus** (pull model, text exposition format) | Metrics |
| **Grafana, Loki, Tempo, Jaeger** | Dashboards, logs, traces |
| **Fluent Bit and similar** | Log shipping |
| **Hubble, flow logs** | Network-level visibility |

## 5. Security protocols and technologies (across all layers)

| Layer | Technologies |
|---|---|
| **Transport** | TLS 1.3, mTLS, WireGuard, IPsec, certificate automation (ACME, cert-manager) |
| **Identity** | OAuth 2.0, OIDC, SAML, JWT, SPIFFE/SPIRE, cloud IAM roles, workload identity |
| **Network** | Security groups, NetworkPolicy, firewalls, WAF, DDoS protection, private endpoints |
| **Secrets and keys** | Vault, cloud KMS and secret managers, envelope encryption |
| **Workload** | seccomp, AppArmor/SELinux, capabilities, rootless containers, Pod Security |
| **Runtime detection** | Falco, Tetragon (eBPF) |
| **Supply chain** | Image scanning, cosign signatures, SBOMs, SLSA |
| **Posture and compliance** | CIS benchmarks, kube-bench, cloud posture tools |

**How to use these in the cloud**
- Zero trust: every call is authenticated and authorized, even inside the VPC.
- Terminate TLS at the edge, and use mTLS inside the cluster (a service mesh or Cilium can provide it).
- Issue users tokens through OIDC, and issue services short-lived identities.
- Apply least privilege everywhere: IAM roles, RBAC, NetworkPolicy.

## 6. The same ideas as named cloud services

| Concept | AWS | Azure | Google Cloud |
|---|---|---|---|
| Virtual network | VPC | VNet | VPC |
| L4 load balancer | Network Load Balancer | Load Balancer | Network Load Balancer |
| L7 load balancer | Application Load Balancer | Application Gateway | Application Load Balancer |
| DNS | Route 53 | Azure DNS | Cloud DNS |
| NAT | NAT Gateway | NAT Gateway | Cloud NAT |
| Private access to services | PrivateLink | Private Link | Private Service Connect |
| Dedicated link to on-prem | Direct Connect | ExpressRoute | Cloud Interconnect |
| VPN | Site-to-Site VPN | VPN Gateway | Cloud VPN |
| Hub routing | Transit Gateway | Virtual WAN | Network Connectivity Center |
| Firewalling | Security Groups, NACLs | NSGs | VPC firewall rules |
| Managed Kubernetes | EKS | AKS | GKE |
| Container registry | ECR | ACR | Artifact Registry |
| Object storage | S3 | Blob Storage | Cloud Storage |
| Messaging | SQS, SNS, EventBridge | Service Bus, Event Grid | Pub/Sub |
| Identity | IAM | Entra ID and RBAC | Cloud IAM |
| Keys and secrets | KMS, Secrets Manager | Key Vault | KMS, Secret Manager |
| Observability | CloudWatch, X-Ray | Azure Monitor | Cloud Monitoring, Cloud Trace |
| Serverless | Lambda | Functions | Cloud Functions, Cloud Run |
| API management | API Gateway | API Management | API Gateway, Apigee |

Service names and features change, so check each provider's docs before you design around one.

## 7. Your own lab, mapped to these protocols

```
 curl ----HTTP/1.1 + JSON----------------------> api-service (Go)
 api-service --DNS (UDP 53)-------------------> CoreDNS
 api-service --gRPC = HTTP/2 + protobuf-------> data-service (Rust)
      carried by:  TCP -> IP -> [VXLAN in UDP 8472] -> Ethernet (ARP finds the next hop)
 kubectl --HTTPS + TLS + RBAC REST------------> kube-apiserver --gRPC--> etcd (Raft)
 kubelet --CRI (gRPC)--> containerd --CNI (exec + JSON)--> Flannel / Cilium plugin
```

In your cluster you have already touched about twenty of the technologies above. Moving to a cloud mostly swaps names: the overlay becomes the VPC's own networking, `kubeadm` becomes a managed control plane, and your NodePort becomes a cloud load balancer.

## 8. A practical way to learn them

1. **Pick one protocol per week** and capture it in Wireshark (DNS, TCP, TLS, HTTP/2 and gRPC, VXLAN).
2. **Add a protocol to your lab each time:** a TLS or mTLS setup, a Kafka or NATS event from A to a third service, OpenTelemetry tracing, a NetworkPolicy.
3. **Take the lab to one cloud** with Terraform: VPC, managed Kubernetes, a load balancer, DNS and IAM roles for the pods.
4. **Break things deliberately:** drop UDP 8472 and see the tunnel fail, expire a certificate, add 200 ms of latency with `tc netem`, and watch your timeouts and retries.

If you'd like, I can take one section from this map and turn it into a hands-on lab on your cluster. Good candidates are mTLS between A and B, adding Kafka or NATS as a third service, or OpenTelemetry tracing across the Go and Rust services.

# API gateways and Emissary-Ingress in your setup

You don't need one. Service B already does the API job for your lab: it takes REST requests and turns them into gRPC calls to A. A gateway is an optional component at the edge of the cluster. It becomes worth adding if you want TLS, several services behind one address, auth, rate limits or canary releases. It's also a good thing to learn, because real clusters almost always have one.

## What an API gateway is

A gateway is a smart reverse proxy at the cluster edge. It receives client requests first and decides what happens to them.

```
 NOW                                       WITH A GATEWAY

 curl                                      curl  https://api.lab.local/products
   |  :30080 (NodePort)                      |  :443
   v                                         v
 [ api-service B ]                         [ Gateway (Envoy) ]   TLS, routing, auth, limits
   |  gRPC                                   |  HTTP
   v                                         v
 [ data-service A ]                        [ api-service B ] --gRPC--> [ data-service A ]
```

It handles north-south traffic (clients into the cluster). Traffic between your services (B to A) is east-west traffic, which stays with the CNI, Services and optionally a service mesh.

| Term | What it means |
|---|---|
| **Load balancer** | Spreads connections across nodes or pods (L4 or L7). In the cloud, it's the entry point in front of everything. |
| **Ingress controller** | Implements the older Kubernetes `Ingress` object: HTTP routing by host and path. |
| **API gateway** | Ingress plus API features: auth, rate limiting, request transformation, quotas, API keys. |
| **Gateway API** | The newer Kubernetes standard that replaces Ingress, with `Gateway`, `HTTPRoute`, `GRPCRoute` and others. Many controllers implement it. |
| **Service mesh** | Sidecar or eBPF layer for east-west traffic: mTLS, retries, telemetry between services. |
| **BFF / app gateway** | Code you write that aggregates backends for a client. Your Go service is a small one. |

## What Emissary-Ingress is

Emissary-ingress is an open-source Kubernetes-native API gateway, Layer 7 load balancer and Ingress controller built on Envoy Proxy. It is a CNCF incubating project, formerly called Ambassador API Gateway. You configure it through its own CRDs (such as `Mapping`, `Host` and `Listener`), and it adds rate limiting, authentication filters, canary routing and more on top of Envoy.

Things to know about its current state:

- The project moved to a fully community-driven model, with a 4.0 line planned around a CRD API-group change, a side-by-side migration and a pivot toward the Kubernetes Gateway API. A 4.1.0 release is listed as of August 2026.
- One 2026 ecosystem overview says Emissary is still maintained but has lost mindshare to Envoy Gateway, which uses the same Envoy with the standard Gateway API on top, and suggests new deployments default to Envoy Gateway. That is one author's view, but it matches where the ecosystem is heading.
- The same article notes that the community ingress-nginx project reached end of life in March 2026. If you see older tutorials built on ingress-nginx, check them before copying.

Emissary is worth learning if your workplace uses it. For a new lab, a Gateway API implementation is the better investment, because the skills transfer across products.

## Which one to use

| Option | Good for | Notes |
|---|---|---|
| **Cilium Gateway API** | Your lab as it is | Already part of Cilium, and Hubble can see it. Standard features only. |
| **Envoy Gateway** | Learning gateway features beyond routing | Standard Gateway API plus policy resources for things like auth and rate limiting. Extra component to install. |
| **Emissary-Ingress** | Existing Emissary shops, Ambassador-style APIs | Own CRDs, rich features, smaller community than before. |
| **Kong, Traefik, NGINX Gateway Fabric** | Teams already on those products | Each has its own strengths and plugin ecosystem. |
| **Cloud load balancer controllers** | Managed Kubernetes in a cloud | The provider's L7 load balancer acts as the gateway. |
| **Service mesh (Istio, Linkerd, Cilium)** | mTLS and telemetry between A and B | A different problem (east-west), not a replacement for a gateway. |

## Adding Cilium Gateway API to your cluster

You already run Cilium with kube-proxy replacement, which is the main prerequisite. Enabling it means installing the Gateway API CRDs and setting the Cilium Helm option, after which the operator turns Gateway API resources into Cilium's Envoy configuration.

**1. Install the CRDs for your Cilium version.** The required version changes between releases. For Cilium 1.19 the guide uses Gateway API v1.4.1, while the latest Cilium docs reference v1.5.1. Check `cilium version` and the Gateway API page in the Cilium docs for the matching one:

```bash
kubectl apply --server-side -f https://github.com/kubernetes-sigs/gateway-api/releases/download/<version>/standard-install.yaml
```

**2. Enable it and restart the Cilium pods:**

```bash
cilium upgrade --reuse-values --set kubeProxyReplacement=true --set gatewayAPI.enabled=true
kubectl -n kube-system rollout restart deployment/cilium-operator
kubectl -n kube-system rollout restart ds/cilium
kubectl get gatewayclass            # should list "cilium"
```

**3. Create a Gateway and a route to service B:**

```yaml
apiVersion: gateway.networking.k8s.io/v1
kind: Gateway
metadata: {name: lab-gateway, namespace: demo}
spec:
  gatewayClassName: cilium
  listeners:
    - name: http
      protocol: HTTP
      port: 80
      allowedRoutes: {namespaces: {from: Same}}
---
apiVersion: gateway.networking.k8s.io/v1
kind: HTTPRoute
metadata: {name: api-route, namespace: demo}
spec:
  parentRefs: [{name: lab-gateway}]
  hostnames: ["api.lab.local"]
  rules:
    - matches: [{path: {type: PathPrefix, value: /}}]
      backendRefs: [{name: api-service, port: 8080}]
```

**4. Reach it.** Cilium expects a load balancer IP from a cloud provider or MetalLB. On your VMware nodes there is neither, so the generated service shows `<pending>` for its external IP, but it still gets a NodePort. This should work, though I haven't run it:

```bash
kubectl -n demo get gateway,httproute
kubectl -n demo get svc | grep cilium-gateway
NODEPORT=$(kubectl -n demo get svc cilium-gateway-lab-gateway -o jsonpath='{.spec.ports[0].nodePort}')
curl -H "Host: api.lab.local" http://192.168.17.135:$NODEPORT/products
```

If that fails, install MetalLB or enable Cilium's own load balancer IP management to give the gateway a real address.

**5. Tighten the setup.** Once the gateway works, change `api-service` to a ClusterIP Service so the gateway is the only way in, and add a NetworkPolicy so `data-service` accepts traffic only from `api-service`. With Cilium, allow traffic from the gateway proxy to `api-service` in the policy too.

## What this adds to your CNI learning

```
 curl -> node NodePort -> Cilium Envoy proxy (the Gateway)
      -> eBPF/CNI path to the api-service pod (same node, or across VXLAN if it's on the other node)
      -> api-service -> gRPC -> data-service pod
```

Compared with the earlier request path, there's one more hop, and the first leg ends in a proxy that opens a new connection to B. Hubble now shows traffic from the gateway's identity to B, and B's log shows the proxy's address rather than the client's (unless you use the `X-Forwarded-For` header).

## Exercises to try with a gateway

1. Route by path to two versions of the service: `/v1` to the current `api-service` and `/v2` to a copy.
2. Split traffic by weight (90/10 canary) using `backendRefs` weights, and watch it in Hubble.
3. Add a request header or URL rewrite with an `HTTPRoute` filter.
4. Terminate TLS: a self-signed certificate (or cert-manager) in a Secret referenced from an HTTPS listener.
5. Add timeouts and see how a slow `data-service` (use `tc netem` for delay) affects the response the client gets.
6. For JWT auth or rate limiting, which standard Gateway API routes don't cover, try Envoy Gateway or Emissary next.

## My suggestion

1. Keep the NodePort for now, since it's enough to study the CNI path.
2. Add Cilium Gateway API as the first gateway exercise. It builds on what you've set up.
3. Later, add Envoy Gateway to learn auth and rate limiting.
4. Learn Emissary-Ingress only if you meet it at work.
5. Treat a service mesh for A↔B mTLS as a separate, later topic.

If you'd like, I can write the full Gateway lab as files (the YAML, the weighted canary with a second version of the Go service, and a test script) in the same style as the earlier bundles.

# How gRPC works in your lab

Start from a plain function call. gRPC lets service B call a function that lives inside service A, as if it were local. Everything else is the machinery that makes that possible across two pods and two nodes.

```
 inside one program:      product = get_product(1)
 gRPC, across the network:   B calls get_product(1)  ──network──>  A runs it and returns the product
```

## 1. The four ingredients

| Ingredient | What it is | In your lab |
|---|---|---|
| **Contract** | A `.proto` file listing the functions and the data shapes | `proto/products.proto` |
| **Protobuf** | A compact binary format for the data | the bytes inside each call |
| **Generated code** | Functions generated from the contract, so you never write networking code | Go client stub in B, Rust server trait in A |
| **HTTP/2** | The transport that carries the calls over one TCP connection | port 50051 |

REST sends text (JSON) over HTTP/1.1, and you design the URLs yourself. gRPC sends binary over HTTP/2, and the URLs are generated from the contract.

## 2. The contract

This is the heart of it. Both services read the same file:

```proto
service ProductService {
  rpc GetProduct(GetProductRequest) returns (Product);
  rpc ListProducts(ListProductsRequest) returns (ListProductsResponse);
  ...
}

message GetProductRequest { int32 id = 1; }
message Product {
  int32  id = 1;
  string name = 2;
  string category = 3;
  double price = 4;
  int32  stock = 5;
}
```

Each `rpc` line is one remote function with its input type and output type. The numbers (`= 1`, `= 2`) are field numbers. They identify fields on the wire, so the names never travel over the network.

## 3. From the contract to your code

A tool called `protoc` reads the contract and generates code for each language. Your Dockerfiles run it at build time.

```
                    products.proto
                         |
          +--------------+---------------+
          v                              v
  Go (service B)                   Rust (service A)
  generates a CLIENT:              generates a SERVER trait:
  client.GetProduct(ctx, req)      trait ProductService { async fn get_product(...) }
```

In service B (Go) you call it like a local function:
```go
p, err := s.client.GetProduct(ctx, &pb.GetProductRequest{Id: id})
```

In service A (Rust) you implement the function:
```rust
async fn get_product(&self, request: Request<GetProductRequest>)
        -> Result<Response<Product>, Status> {
    let id = request.get_ref().id;
    // look up db.json, return the product (or Status::not_found)
}
```

Neither side writes any socket, HTTP or serialization code. The generated stub does it all. The two languages work together because both follow the same contract.

## 4. What happens when B calls `GetProduct(1)`

```
 B (Go)                                                A (Rust)
 handler calls client.GetProduct({Id: 1})              your get_product() runs
      |                                                     ^
      v   generated stub                                    |   generated server code
 1. protobuf encode  ->  08 01                         6. protobuf decode -> request struct
      |                                                     ^
      v                                                     |
 2. gRPC framing  ->  00 | 00 00 00 02 | 08 01          5. parse framing
      |                                                     ^
      v                                                     |
 3. HTTP/2 stream (HEADERS + DATA) --- TCP :50051 ------>  4. HTTP/2 stream
      |
      v
 pod eth0 -> veth -> node B -> VXLAN -> node A -> veth -> pod eth0      <- the CNI's job
```

The reply makes the same trip in reverse, ending with your Go code receiving a `Product`.

## 5. What is actually on the wire

The request `GetProductRequest{id: 1}` is encoded as two bytes:

```
 08 01
 |  |
 |  +-- value 1
 +----- field number 1, type "number" (tag = field<<3 | type = 0x08)
```

gRPC adds a 5-byte prefix (a compression flag and a 4-byte length), and HTTP/2 wraps it in frames:

```
 CLIENT (B)                                              SERVER (A)
   |-- TCP connect to 10.244.0.15:50051 ------------------->|
   |-- HTTP/2 connection preface + SETTINGS --------------->|
   |<-- SETTINGS --------------------------------------------|
   |-- HEADERS (stream 1)                                    |
   |     :method  POST                                      |
   |     :path    /products.v1.ProductService/GetProduct     |
   |     content-type: application/grpc                      |
   |     grpc-timeout: 3S       (your 3 second deadline)     |
   |-- DATA (stream 1)   00 | 00 00 00 02 | 08 01            |
   |<-- HEADERS  :status 200 --------------------------------|
   |<-- DATA     00 | length | <Product bytes> --------------|
   |<-- HEADERS (trailers)  grpc-status: 0  (OK) ------------|
```

The call path comes from your contract: `/` + package (`products.v1`) + `.` + service (`ProductService`) + `/` + method (`GetProduct`). For a string field, such as `ListProductsRequest{category: "furniture"}`, the bytes are `0a 09 66 75 72 6e 69 74 75 72 65`: the tag, the length 9, then the ASCII letters. Compare that with the JSON text a REST call would carry.

## 6. One connection, many calls

HTTP/2 lets many calls share one TCP connection, each on its own stream. Go's gRPC client keeps one connection to A and reuses it for every request. This explains three things you'll see:

- `conntrack` shows one long-lived connection to port 50051, not a new one per REST request.
- The Rust log shows the same caller address (B's pod IP and port) for every call.
- **Load balancing is by connection, not by call.** If you ran three copies of A behind the Service, B's single connection would stick to one of them. The fixes are a headless Service with client-side balancing, or an L7-aware layer such as a service mesh or Envoy gateway. With one replica this doesn't matter yet.

## 7. Errors and deadlines

Every gRPC call ends with a status code instead of an HTTP status:

| gRPC status | Meaning | What B returns to the REST client |
|---|---|---|
| `OK` | success | 200 |
| `NOT_FOUND` | A says no such product | 404 |
| `INVALID_ARGUMENT` | bad input | 400 |
| `DEADLINE_EXCEEDED` | A didn't answer within 3 seconds | 504 |
| `UNAVAILABLE` | can't reach A (pod down, network problem) | 503 |

B's code translates these in one function. The 3-second deadline travels with the call (`grpc-timeout`), so A knows how long the caller will wait and can abandon work when it passes.

## 8. Four kinds of calls

Your lab only uses the first kind, which is normal for most services.

| Kind | Shape | Example use |
|---|---|---|
| **Unary** | one request, one response | `GetProduct` (your lab) |
| **Server streaming** | one request, many responses | stream a large product list or live updates |
| **Client streaming** | many requests, one response | upload data in chunks |
| **Bidirectional** | both sides stream | chat, live sync |

In the contract, streaming is just a keyword: `rpc Watch(WatchRequest) returns (stream Event);`.

## 9. Why gRPC inside and REST outside

| | REST + JSON | gRPC + protobuf |
|---|---|---|
| Format | text, human-readable | binary, compact |
| Contract | optional (OpenAPI) | required, enforced by generated code |
| Speed and size | larger, slower to parse | smaller, faster |
| Streaming | awkward | built in |
| Browsers | work directly | need a proxy (grpc-web) |
| Debugging | `curl` is enough | needs `grpcurl` or Wireshark |

That's why your design has service B: browsers and clients speak REST to B, and B speaks gRPC to A.

## 10. See it yourself

**Call A directly, skipping B:**
```bash
sudo snap install grpcurl            # or download from the grpcurl GitHub releases
kubectl -n demo port-forward svc/data-service 50051:50051 &
cd grpc-cni-lab-rust-go
grpcurl -plaintext -import-path proto -proto products.proto \
  -d '{"id": 1}' localhost:50051 products.v1.ProductService/GetProduct
grpcurl -plaintext -import-path proto -proto products.proto \
  -d '{"category": "furniture"}' localhost:50051 products.v1.ProductService/ListProducts
```
Then check A's log with `kubectl -n demo logs deploy/data-service`. You'll see each call, with the caller address.

**Watch the bytes.** On the node running B (use the pod's veth name from earlier):
```bash
sudo tcpdump -ni <veth-or-ens33> -w grpc.pcap 'tcp port 50051'
```
Run `./scripts/test.sh`, then open `grpc.pcap` in Wireshark and use **Analyze → Decode As → HTTP2** on port 50051. You'll see the `:path`, the `grpc-status` trailer and the raw `00 00 00 00 02 08 01` body.

**Break it on purpose:**
```bash
kubectl -n demo scale deploy/data-service --replicas=0   # B now returns 503 (UNAVAILABLE)
kubectl -n demo scale deploy/data-service --replicas=1
```
Then add a delay on the node with `tc qdisc add dev <veth> root netem delay 4s` and watch B return 504 (DEADLINE_EXCEEDED). Remove it afterwards with `tc qdisc del dev <veth> root`.

**Change the contract.** Add a field such as `string supplier = 6;` to `Product`, rebuild only service A, and call it from the old B. It still works, because old code ignores field numbers it doesn't know. That's how gRPC keeps services compatible while you upgrade them one at a time.

## Common confusions

- **gRPC isn't REST over HTTP/2.** It uses HTTP/2 as a pipe, but the paths, the binary bodies and the status trailers are its own rules.
- **Field numbers matter, names don't.** Never reuse or renumber a field in a live contract.
- **Your gRPC traffic is plaintext.** The lab uses insecure credentials. In production you'd add TLS or mTLS (a service mesh or Cilium can do this for you).
- **The CNI doesn't know about gRPC.** It sees ordinary TCP packets to port 50051. Only an L7-aware layer (an Envoy proxy, or Cilium with L7 rules) understands the HTTP/2 and gRPC inside them.

If you'd like, I can add a server-streaming call to the lab (for example `WatchProducts`, which streams every new product B creates), so you can watch a stream stay open across the CNI with `tcpdump`. I can also write a Wireshark-ready capture walkthrough that goes frame by frame through one real call.

The document describes two stages of the setup:

1. **Initial setup:** Single-node Kubernetes with containerd and Flannel.
2. **Extended setup:** Two-node Kubernetes cluster with Cilium, eBPF, VXLAN, and kube-proxy replacement.

The diagram below represents the **extended two-node Cilium architecture**, which is the more complete architecture described in the document. [GitHub](https://raw.githubusercontent.com/sushink70/laniakea/refs/heads/main/docs/kube-containerd-cni/setup.md)

# 1. Overall architecture

```text
                              ADMIN / CLIENT
                   +----------------+----------------+
                   |                                 |
                kubectl                            curl
                   |                                 |
                   v                                 v
          Node A :6443 (API)                Node B :30080 (NodePort)
                   |                                 |
                   +----------------+----------------+
                                    |
+===============================================================================================+
|                                    KUBERNETES CLUSTER                                         |
|                                                                                               |
|  Cluster Pod CIDR : 10.244.0.0/16                                                             |
|  CNI              : Cilium (eBPF + VXLAN)                                                     |
|  Service Routing  : Cilium eBPF (kube-proxy replacement)                                      |
|                                                                                               |
|  Cluster Services:                                                                            |
|    CoreDNS        : 10.96.0.10  (DNS)                                                         |
|    data-service   : 10.96.77.12:50051 (ClusterIP - illustrative)                              |
|    api-service    : NodePort :30080                                                           |
|                                                                                               |
|  +-----------------------------------------+       +---------------------------------------+  |
|  | NODE A - CONTROL PLANE                  |       | NODE B - WORKER                       |  |
|  | VM IP: 192.168.17.135                   |       | VM IP: 192.168.17.136                 |  |
|  | Pod CIDR: 10.244.0.0/24                 |       | Pod CIDR: 10.244.1.0/24               |  |
|  |-----------------------------------------|       |---------------------------------------|  |
|  |                                         |       |                                       |  |
|  |  kube-apiserver :6443                   |       |  kubelet + containerd (CRI)           |  |
|  |  etcd :2379                             |       |  Cilium CNI plugin                    |  |
|  |  kube-scheduler                         |       |  Cilium agent (DaemonSet)             |  |
|  |  kube-controller-manager                |       |  eBPF hooks / maps on lxc*            |  |
|  |                                         |       |                                       |  |
|  |  kubelet + containerd (CRI)             |       |  +---------------------------------+  |  |
|  |  Cilium CNI plugin                      |       |  | api-service Pod (Go REST)       |  |  |
|  |  Cilium agent (DaemonSet)               |       |  |                                 |  |  |
|  |  eBPF hooks / maps on lxc*              |       |  | 10.244.1.23:8080                |  |  |
|  |                                         |       |  +---------------------------------+  |  |
|  |  +-----------------------------------+  |       |                                       |  |
|  |  | data-service Pod (Rust gRPC)      |  |       |                                       |  |
|  |  |                                   |  |       |                                       |  |
|  |  | 10.244.0.15:50051                 |  |       |                                       |  |
|  |  | db.json                           |  |       |                                       |  |
|  |  +------------------+----------------+  |       |                                       |  |
|  |                     | eth0              |       |                 | eth0                |  |
|  |                    veth                 |       |                veth                   |  |
|  |                    lxcA                 |       |                lxcB                   |  |
|  |                 (tc/eBPF)               |       |             (tc/eBPF)                 |  |
|  |                     |                   |       |                 |                     |  |
|  |               cilium_vxlan              |       |          cilium_vxlan                 |  |
|  |                     |                   |       |                 |                     |  |
|  |                   ens33                 |       |               ens33                   |  |
|  +---------------------+-------------------+       +-----------------+---------------------+  |
|                        |                                             |                        |
+========================+=============================================+========================+
                         |                                             |
                         +------------ VXLAN UDP 8472 -----------------+
                          VMware Underlay: 192.168.17.0/24

                     Node A                              Node B
                 192.168.17.135                      192.168.17.136
```

*Note: The IP addresses are examples taken from the document. Actual pod addresses may differ.*

# 2. Application communication architecture

The lab contains two microservices implemented in different programming languages.

| Component | Technology | Responsibility |
|---|---|---|
| api-service | Go | REST API gateway |
| data-service | Rust | gRPC server |
| db.json | JSON | Mock product database |
| CoreDNS | Kubernetes | Service name resolution |
| Cilium | eBPF + VXLAN | Pod networking and service routing |

Communication:

- External client communicates using HTTP/REST.
- Go API communicates with Rust service using gRPC.
- Rust service accesses `db.json`.
- Responses travel back through the same network path.

### Request flow

```text
       EXTERNAL CLIENT
              |
              | HTTP GET /products
              |
              v
     +----------------------+
     | Node B               |
     | 192.168.17.136       |
     |                      |
     | NodePort :30080      |
     +----------+-----------+
                |
                | Cilium eBPF
                | Service Load Balancing
                v
     +---------------------------+
     | API SERVICE (Go)          |
     |                           |
     | Pod IP: 10.244.1.23       |
     | Port :8080                |
     +-------------+-------------+
                   |
                   | DNS lookup
                   |
                   v
          +------------------+
          | CoreDNS          |
          |                  |
          | ClusterIP        |
          | 10.96.0.10       |
          +--------+---------+
                   |
                   | Resolves:
                   | data-service.demo.svc.cluster.local
                   |
                   v
          +--------------------------+
          | data-service ClusterIP   |
          | 10.96.77.12:50051        |
          +------------+-------------+
                       |
                       | Cilium eBPF
                       | ClusterIP -> Pod IP
                       v
                10.244.0.15:50051
                       |
                       v
          +--------------------------+
          | NODE B                   |
          |                          |
          | API Pod                  |
          |                          |
          | eth0                     |
          |  |                       |
          | veth                     |
          |  |                       |
          | lxcB (eBPF)              |
          |  |                       |
          | cilium_vxlan             |
          |  |                       |
          | ens33                    |
          +------------+-------------+
                       |
                       |
              VXLAN ENCAPSULATION
                 UDP PORT 8472
                       |
                       |
             VMware Network
           192.168.17.0/24
                       |
                       |
              VXLAN DECAPSULATION
                       |
          +------------+-------------+
          | NODE A                   |
          |                          |
          | ens33                    |
          |  |                       |
          | cilium_vxlan             |
          |  |                       |
          | lxcA (eBPF)              |
          |  |                       |
          | veth                     |
          |  |                       |
          | eth0                     |
          |                          |
          | DATA SERVICE (Rust)      |
          |                          |
          | 10.244.0.15:50051        |
          |                          |
          | db.json                  |
          +--------------------------+
                       |
                       |
                 gRPC RESPONSE
                       |
                       v
                 API SERVICE
                       |
                       |
                 HTTP RESPONSE
                       |
                       v
                 EXTERNAL CLIENT
```

This is the key networking experiment in the repository: observing how traffic crosses from one Kubernetes node to another through Cilium's VXLAN overlay. [GitHub](https://raw.githubusercontent.com/sushink70/laniakea/refs/heads/main/docs/kube-containerd-cni/setup.md)

# 3. Kubernetes pod creation architecture

This explains how containerd and CNI work together when Kubernetes creates a pod.

```text
               kubectl apply -f k8s/
                         |
                         v
                +------------------+
                | kube-apiserver   |
                +--------+---------+
                         |
                         v
                +------------------+
                | kube-scheduler   |
                |                  |
                | Selects Node B   |
                +--------+---------+
                         |
                         v
                +------------------+
                | kubelet (Node B) |
                +--------+---------+
                         |
                         | CRI (gRPC)
                         | Unix socket
                         v
                +------------------+
                | containerd       |
                +--------+---------+
                         |
                         | RunPodSandbox
                         |
                         v
                +------------------+
                | CNI invocation   |
                |                  |
                | Read config:     |
                | /etc/cni/net.d/  |
                |                  |
                | Execute plugin:  |
                | /opt/cni/bin/    |
                +--------+---------+
                         |
                         v
                +------------------+
                | Cilium CNI       |
                |                  |
                | Create network   |
                | namespace        |
                |                  |
                | Create veth pair |
                |                  |
                | Assign Pod IP    |
                +--------+---------+
                         |
                         v
                +------------------+
                | Cilium eBPF      |
                |                  |
                | Configure pod    |
                | endpoint         |
                |                  |
                | Policy and       |
                | forwarding maps  |
                +--------+---------+
                         |
                         v
                +------------------+
                | Application Pod  |
                |                  |
                | eth0             |
                | 10.244.1.x       |
                +------------------+
```

**Important distinction:**

| Component | Responsibility |
|---|---|
| kubelet | Manages pod lifecycle |
| containerd | Creates containers and invokes CNI |
| CNI plugin | Configures pod networking during creation/deletion |
| Cilium agent | Maintains eBPF programs, policies and networking state |
| eBPF | Handles packet processing, forwarding and service translation |
| VXLAN | Provides communication between nodes |

The CNI plugin is invoked during pod creation and deletion. The Cilium agent continues running as a DaemonSet on every node. [GitHub](https://raw.githubusercontent.com/sushink70/laniakea/refs/heads/main/docs/kube-containerd-cni/setup.md)

# 4. Important networking distinction

The setup originally uses Flannel and subsequently migrates to Cilium.

The networking architecture differs:

| Feature | Flannel | Cilium |
|---|---|---|
| Pod interface | veth | veth |
| Host interface | veth | `lxc*` |
| Linux bridge | `cni0` | Not used in this datapath |
| Tunnel | `flannel.1` | `cilium_vxlan` |
| Encapsulation | VXLAN | VXLAN |
| Service routing | kube-proxy / iptables | eBPF |
| NetworkPolicy | Not enforced | Enforced |
| Observability | tcpdump | Hubble + tcpdump |
| kube-proxy | Required for normal Service routing | Replaced by Cilium |

The later Cilium configuration specifically uses:

```bash
kubeadm init \
  --pod-network-cidr=10.244.0.0/16 \
  --skip-phases=addon/kube-proxy
```

And:

```bash
cilium install \
  --set kubeProxyReplacement=true \
  --set k8sServiceHost=192.168.17.135 \
  --set k8sServicePort=6443 \
  --set ipam.mode=kubernetes
```

This means Cilium takes responsibility for Kubernetes Service routing instead of kube-proxy. [GitHub](https://raw.githubusercontent.com/sushink70/laniakea/refs/heads/main/docs/kube-containerd-cni/setup.md)

---

## 5. Additional components surrounding the architecture

There are also supporting components worth understanding:

| Component | Purpose |
|---|---|
| Docker | Builds Go and Rust application images |
| containerd | Runs Kubernetes containers |
| kubeadm | Initializes and joins cluster nodes |
| kubectl | Kubernetes administration |
| Cilium Operator | Cilium cluster-level operations |
| Hubble | Network flow visibility |
| bpftool | Inspects loaded eBPF programs and maps |
| tcpdump | Captures actual network packets |
| VMware | Provides the underlying VM network |

**One important detail:** Docker is used for building application images, not as Kubernetes' container runtime. The images are imported into containerd on both nodes.

**My recommendation:** Start by understanding diagrams 1 and 2. Together, they explain the entire architecture: Kubernetes control plane, container runtime, CNI, eBPF datapath, VXLAN overlay, DNS, Service routing, and microservice communication.

Understood. You want a **three-node Kubernetes cluster**, where Node A is exclusively the Control Plane, and Nodes B and C are Worker Nodes.

The application placement will be:

- **Node A:** Kubernetes Control Plane — manages the entire cluster.
- **Node B:** Go REST API service.
- **Node C:** Rust gRPC data service.

This is a better separation of responsibilities. It also gives you a genuine cross-worker networking scenario: Go on Node B communicates with Rust on Node C through the Kubernetes networking layer.

# 1. Updated three-node architecture

```text
                         ADMINISTRATOR
                               |
                         kubectl commands
                               |
                               v
+------------------------------------------------------------------+
|                      KUBERNETES CLUSTER                          |
|                                                                  |
|  Cluster Pod CIDR : 10.244.0.0/16                                |
|  Container Runtime: containerd                                   |
|  CNI              : Cilium (eBPF + VXLAN)                        |
|  Service Routing  : Cilium eBPF (kube-proxy replacement)         |
|                                                                  |
|  +---------------------------+                                   |
|  | NODE A                    |                                   |
|  | CONTROL PLANE             |                                   |
|  |                           |                                   |
|  | kube-apiserver            |                                   |
|  | etcd                      |                                   |
|  | kube-scheduler            |                                   |
|  | kube-controller-manager   |                                   |
|  |                           |                                   |
|  | kubelet                   |                                   |
|  | containerd                |                                   |
|  | Cilium Agent              |                                   |
|  |                           |                                   |
|  | NO APPLICATION PODS       |                                   |
|  +-------------+-------------+                                   |
|                |                                                 |
|                | Kubernetes API :6443                            |
|                |                                                 |
|       +--------+-------------------------+                       |
|       |                                  |                       |
|       v                                  v                       |
|  +---------------------------+    +---------------------------+  |
|  | NODE B                    |    | NODE C                    |  |
|  | WORKER NODE               |    | WORKER NODE               |  |
|  |                           |    |                           |  |
|  | kubelet                   |    | kubelet                   |  |
|  | containerd                |    | containerd                |  |
|  | Cilium Agent              |    | Cilium Agent              |  |
|  |                           |    |                           |  |
|  | +-----------------------+ |    | +-----------------------+ |  |
|  | | Go REST API           | |    | | Rust gRPC Service     | |  |
|  | |                       | |    | |                       | |  |
|  | | Port: 8080            | |    | | Port: 50051           | |  |
|  | |                       | |    | |                       | |  |
|  | | Pod CIDR: 10.244.1.x  | |    | | Pod CIDR: 10.244.2.x  | |  |
|  | +-----------+-----------+ |    | +-----------+-----------+ |  |
|  |             |             |    |             |             |  |
|  |         veth/eBPF         |    |         veth/eBPF         |  |
|  |             |             |    |             |             |  |
|  |        cilium_vxlan       |    |        cilium_vxlan       |  |
|  +-------------+-------------+    +-------------+-------------+  |
|                |                                ^                |
|                +========= VXLAN ================+                |
|                         UDP 8472                                 |
|                                                                  |
+------------------------------------------------------------------+
```

# 2. Application communication flow

This is the important part of your project.

```text
                 EXTERNAL CLIENT
                        |
                        | HTTP :30080
                        v
              +----------------------+
              | NODE B               |
              | Go REST API          |
              | Pod :8080            |
              +----------+-----------+
                         |
                         | gRPC :50051
                         |
                         | DNS resolution:
                         | data-service.demo.svc.cluster.local
                         |
                         v
              +----------------------+
              | Kubernetes Service   |
              | data-service         |
              | ClusterIP :50051     |
              +----------+-----------+
                         |
                         | Endpoint resolution
                         v
              +----------------------+
              | CNI / eBPF           |
              |                      |
              | VXLAN encapsulation  |
              +----------+-----------+
                         |
                         | UDP :8472
                         |
                         | Node B --> Node C
                         |
                         v
              +----------------------+
              | NODE C               |
              | Rust gRPC Service    |
              | Pod :50051           |
              |                      |
              | db.json              |
              +----------------------+
                         |
                         |
                   gRPC Response
                         |
                         v
                    NODE B
                         |
                         v
                  HTTP Response
                         |
                         v
                 EXTERNAL CLIENT
```

Notice that **Node A is not involved in application data traffic**. It manages the cluster, while the CNI handles communication between B and C.

# 3. Changes required in your existing project

I inspected your uploaded ZIP and found that your current project has two assumptions that need changing.

### Change 1: Rust Deployment

Existing file:

`grpc-cni-lab-rust-go/k8s/10-data-service.yaml`

Currently:

```yaml
nodeSelector:
  lab-role: node-a
```

Change it to:

```yaml
nodeSelector:
  lab-role: node-c
```

### Change 2: Go Deployment

File:

`grpc-cni-lab-rust-go/k8s/20-api-service.yaml`

Keep this unchanged:

```yaml
nodeSelector:
  lab-role: node-b
```

### Change 3: Deployment script

Your existing `deploy.sh` accepts two nodes:

```bash
./scripts/deploy.sh <node-a> <node-b>
```

It needs three:

```bash
./scripts/deploy.sh <control-plane> <worker-b> <worker-c>
```

The updated script assigns:

| Kubernetes node | Label |
|---|---|
| Node A | No application label |
| Node B | `lab-role=node-b` |
| Node C | `lab-role=node-c` |

It also ensures Node A has the `NoSchedule` control-plane taint.

### Change 4: Container images

Your existing `build-and-load.sh` accepts only one worker.

Now it needs to transfer application images to both workers:

```bash
./scripts/build-and-load.sh user@NODE_B_IP user@NODE_C_IP
```

This is important because your manifests use:

```yaml
imagePullPolicy: Never
```

Containerd image storage is local to each node. Loading an image on Node A does not make it available on B or C.

---

# 4. Setting up the three nodes

Follow this sequence.

**Step 1: Prepare Node B**

```bash
sudo ./scripts/worker-prep.sh k8s-worker-b
```

**Step 2: Prepare Node C**

```bash
sudo ./scripts/worker-prep.sh k8s-worker-c
```

Run the same worker preparation script on both machines.

**Step 3: Join both workers**

On Node A:

```bash
sudo kubeadm token create --print-join-command
```

Copy the generated command.

Execute it with `sudo` on Node B and Node C.

On Node A, verify:

```bash
kubectl get nodes -o wide
```

You should see three nodes in `Ready` state.

**Step 4: Verify CNI**

For Cilium:

```bash
kubectl get pods -n kube-system -o wide
cilium status --wait
```

You should see a Cilium agent on each of the three nodes.

Do not install another CNI when adding Node C. The existing CNI DaemonSet should configure it automatically.

**Step 5: Build and distribute application images**

On Node A:

```bash
./scripts/build-and-load.sh \
  user@NODE_B_IP \
  user@NODE_C_IP
```

**Step 6: Deploy applications**

On Node A:

```bash
kubectl get nodes
```

Get the exact node names and execute:

```bash
./scripts/deploy.sh \
  <NODE_A_NAME> \
  <NODE_B_NAME> \
  <NODE_C_NAME>
```

**Step 7: Verify application placement**

```bash
kubectl get pods -n demo -o wide
```

Expected:

```text
NAME                             READY   STATUS    NODE
api-service-xxxxxxxx             1/1     Running   k8s-worker-b
data-service-xxxxxxxx            1/1     Running   k8s-worker-c
```

Test:

```bash
./scripts/test.sh http://NODE_B_IP:30080
```

Check `/whoami` to confirm both applications are running on different worker nodes.

---

# 5. How you will manage everything from Node A

You only need `kubectl` configured on Node A.

For example:

**View all nodes:**
```bash
kubectl get nodes -o wide
```

**View all pods across all nodes:**
```bash
kubectl get pods -A -o wide
```

**View application placement:**
```bash
kubectl get pods -n demo -o wide
```

**View Node C's Rust service logs:**
```bash
kubectl logs -n demo deployment/data-service
```

**View Node B's Go service logs:**
```bash
kubectl logs -n demo deployment/api-service
```

**Restart the Rust application:**
```bash
kubectl rollout restart deployment/data-service -n demo
```

**Restart the Go application:**
```bash
kubectl rollout restart deployment/api-service -n demo
```

You can also manage worker scheduling, deployments, services, networking and monitoring from Node A.

For operating-system administration, such as installing packages or checking system services, SSH is still used.

---

# 6. Network ports to consider

Since you are using VMware and VXLAN, make sure these paths are permitted:

| Source | Destination | Port | Purpose |
|---|---|---|---|
| Node B, C | Node A | TCP 6443 | Kubernetes API |
| Node A | Node B, C | TCP 10250 | Kubelet management |
| Node A, B, C | Each other | UDP 8472 | VXLAN overlay |
| Node A | Node B, C | TCP 22 | SSH/image transfer |
| External client | Node B | TCP 30080 | REST API |

The gRPC port 50051 is used inside the Kubernetes pod network; you do not need to expose it externally.

These port requirements assume the VXLAN datapath. Native-routing Cilium configurations have different networking requirements.

---

# 7. Updated project ZIP

I've modified your uploaded project to implement this three-node design.

**laniakea-three-node.zip[Download updated three-node Kubernetes project](sandbox:/mnt/data/laniakea-three-node.zip)**

Changes included:

- Rust Deployment pinned to Node C.
- Go Deployment remains pinned to Node B.
- Deployment script accepts three node names.
- Control-plane scheduling protection restored.
- Image distribution supports both workers.
- Worker preparation instructions updated for B and C.
- CNI tracing instructions updated for B-to-C traffic.
- README rewritten with the three-node architecture and setup procedure.

I validated the modified shell scripts and Kubernetes YAML syntax. I haven't executed the deployment against your actual VMware cluster.

**One architectural recommendation:** Keep Node A dedicated to the Kubernetes Control Plane. Don't remove its `NoSchedule` taint as the original two-node instructions suggested. This ensures your application workloads stay on Nodes B and C, while Node A centrally manages the entire cluster.

In your setup there are two meanings of "data plane". Here is how to find each one.

## 1. Which node is the control plane

```bash
kubectl get nodes -o wide
```
The control-plane node shows `control-plane` under ROLES. The worker nodes show `<none>`.

```bash
kubectl get nodes --show-labels | grep control-plane
kubectl describe node <node-name> | grep -E "Roles|Taints"
```

You can also check on the node itself:

```bash
ls /etc/kubernetes/manifests/
# kube-apiserver.yaml  etcd.yaml  kube-scheduler.yaml  kube-controller-manager.yaml
```
**Any node that has these four files is a control-plane node.** Workers don't have them.

```bash
kubectl get pods -n kube-system -o wide | grep -E "apiserver|etcd|scheduler|controller-manager"
```
The NODE column shows where the control-plane pods run.

## 2. Which node is the data plane

The data plane is the nodes that run your workloads (kubelet, containerd, pods), so these are your worker nodes:

```bash
kubectl get nodes --selector='!node-role.kubernetes.io/control-plane'
kubectl get pods -A -o wide     # see which node each pod runs on
```

## 3. Your setup

From the guide, you ran `kubeadm init` on the VM at `192.168.17.135` and removed the control-plane taint with:
```bash
kubectl taint nodes --all node-role.kubernetes.io/control-plane-
```
So **`192.168.17.135` is the control plane and also acts as a worker**. That is a single-node lab where both planes live on one machine.

If you later joined a second VM (e.g. `192.168.17.136`) using `kubeadm join`, that VM is your dedicated data-plane node.

To confirm the taint state:
```bash
kubectl describe node | grep -i taint
```
- `Taints: <none>` means workloads can run on the control plane.
- `NoSchedule` means it is control-plane only.

## 4. Networking meaning (CNI and Cilium)

Sometimes "data plane" means the components that actually move packets, as opposed to the components that decide the configuration:

| Control plane (decides) | Data plane (moves traffic) |
|---|---|
| kube-apiserver, etcd, scheduler | veth pairs, `cni0` bridge or `lxc*` |
| CNI agent logic (Flannel/Cilium agent) | VXLAN tunnel (`flannel.1` / `cilium_vxlan`) |
| Cilium operator | eBPF programs and maps, iptables rules |
| CoreDNS config, Service/Endpoints objects | kube-proxy rules, the kernel network stack |

You can see the data plane on any node:
```bash
ip -br link | grep -E "lxc|veth|cni0|flannel|cilium"
sudo bpftool net show          # Cilium eBPF hooks
sudo iptables -t nat -L -n     # kube-proxy rules
```

If you paste the output of `kubectl get nodes -o wide`, I can tell you exactly which of your nodes plays which role.

Flannel has no UI or CLI. It is a CNI plugin that runs as a DaemonSet pod, and you inspect it through that pod, its config files and the network interfaces it creates.

## What Flannel is used for

Flannel gives your pods a network. Its jobs are:

1. **Assign each node a pod subnet.** Your node got `10.244.0.0/24`, a slice of the `10.244.0.0/16` you passed to `kubeadm init`.
2. **Connect pods across nodes.** It builds a VXLAN tunnel (`flannel.1`) so a pod on one node can reach a pod on another using pod IPs. Your node annotations show `backend-type: vxlan`, `VNI: 1` and the tunnel's MAC address.
3. **Make the node `Ready`.** Without a CNI, the node stays `NotReady` and CoreDNS stays `Pending`. Your condition `NetworkUnavailable: FlannelIsUp` shows Flannel is running.

Flannel does **not** enforce NetworkPolicy, load-balance Services (kube-proxy does that), or encrypt traffic by default.

## How to access it

**1. The Flannel pod.** Yours is `kube-flannel-ds-bk5hw` in the `kube-flannel` namespace.
```bash
kubectl -n kube-flannel get pods -o wide
kubectl -n kube-flannel logs kube-flannel-ds-bk5hw
kubectl -n kube-flannel describe pod kube-flannel-ds-bk5hw
```

**2. Its configuration.**
```bash
kubectl -n kube-flannel get configmap kube-flannel-cfg -o yaml
```
The `net-conf.json` field holds the network CIDR (`10.244.0.0/16`) and the backend type (vxlan).

**3. Files on the node.** These need no `kubectl`:
```bash
cat /run/flannel/subnet.env          # subnet and MTU this node was given
cat /etc/cni/net.d/10-flannel.conflist   # what containerd calls when a pod starts
ls /opt/cni/bin/                     # the flannel binary lives here
```

**3. The interfaces and routes it creates.**
```bash
ip -d link show flannel.1            # VXLAN device: id 1, dstport 8472
ip addr show cni0                    # the bridge, usually 10.244.0.1
bridge link                          # pod veth pairs attached to cni0
ip route | grep 10.244               # routes to pod subnets
bridge fdb show dev flannel.1        # remote node entries (empty until you add a second node)
```

**4. What the node itself tells you.**
```bash
kubectl get node iamcloud-vmware-virtual-platform -o yaml | grep flannel
```

## What you will see on your cluster

With one node there is no cross-node VXLAN traffic yet. Flannel currently only hands out IPs and wires pods to `cni0`. The VXLAN tunnel does real work once you join a second node. You can then watch it with:
```bash
sudo tcpdump -ni ens33 udp port 8472
```

If you'd like, I can show you how to trace one pod's path through `cni0` and `flannel.1` on your cluster.

Flannel sits between your pods and the network. The coral boxes in the diagram are the Flannel parts, purple is the control plane, and teal is your pods.

## Reading the diagram

1. **The node agents ask Flannel for a network.** When a pod starts, kubelet tells containerd, and containerd calls the Flannel CNI plugin. That is the arrow from "Node agents" to "Flannel".
2. **Flannel sets up the pod.** It gives the pod an IP from `10.244.0.0/24` and creates a veth pair. That is the arrow from Flannel to "Pods".
3. **Pod traffic goes through the bridge.** The veth connects to the `cni0` bridge, which has the IP `10.244.0.1`.
4. **Cross-node traffic goes into the tunnel.** Traffic for pods on other nodes goes to `flannel.1`, the VXLAN device, which wraps it in UDP port 8472.
5. **The tunnel leaves through `ens33`.** The wrapped packets travel over your VMware network (`192.168.17.x`) to the other node.

## What exists on your cluster today

- **Flannel is running:** your node shows `FlannelIsUp`, and the pod `kube-flannel-ds-bk5hw` is running in the `kube-flannel` namespace.
- **The VXLAN part is idle:** the dashed arrow to "Other node" is empty because you have only one node. Pod-to-pod traffic stays on `cni0` and never enters `flannel.1`.
- **Flannel is not the control plane.** The control plane (purple) decides what runs where. Flannel only provides the pod network, and the node stays `NotReady` without it.

To see these parts on your node:
```bash
ip addr show cni0
ip -d link show flannel.1
bridge link
```

Build a layered setup, since no single CNCF tool covers everything. Roughly in this order:

1. **Baseline (built into Kubernetes):** RBAC with least privilege, Pod Security Admission (`restricted` profile), and etcd encryption. Do this first.
2. **Policy / admission:** Kyverno or OPA Gatekeeper to block bad workloads (privileged pods, `:latest` tags, unsigned images). Kyverno reached Graduated status on March 16, 2026. OPA graduated in February 2021. Start in audit mode, then switch to enforce.
3. **Network:** Cilium for default-deny NetworkPolicies, optionally with eBPF-based observability. It is on the graduated list.
4. **Identity and TLS:** cert-manager for certificate automation, and SPIFFE/SPIRE for workload identity and mTLS. cert-manager graduated in September 2024.
5. **Runtime detection:** Falco for alerts on suspicious syscalls, such as a shell spawned in a container. It graduated in February 2024.
6. **Supply chain:** Harbor as the registry (with scanning) and Notary for image signing. Trivy is a popular scanner, but it isn't a CNCF project.

Basic installs (use a test cluster first):

```bash
helm repo add kyverno https://kyverno.github.io/kyverno/
helm install kyverno kyverno/kyverno -n kyverno --create-namespace

helm repo add falcosecurity https://falcosecurity.github.io/charts
helm install falco falcosecurity/falco -n falco --create-namespace

helm repo add jetstack https://charts.jetstack.io
helm install cert-manager jetstack/cert-manager -n cert-manager \
  --create-namespace --set crds.enabled=true
```

A sensible rollout:
- Week 1: Pod Security Admission and Kyverno in audit mode.
- Week 2: default-deny network policies, one namespace at a time.
- Week 3: Falco, with alerts routed to your logging stack.
- After that: enforce policies and add image signing.

Maturity levels change, so check the CNCF landscape before committing to a tool.

I can go deeper on one layer, such as writing Kyverno policies or Cilium default-deny manifests, if you tell me which you want first.

Sources: [Kyverno graduation](https://lucaberton.com/blog/kyverno-cncf-graduated-kubernetes-policy-engine/), [Falco (CNCF)](https://presentations.cncf.io/projects/falco/), [CNCF overview](https://en.wikipedia.org/wiki/Cloud_Native_Computing_Foundation)

I've read your setup doc and I'm checking the last section, on custom Cilium builds, before I recommend tools.

For your lab (kubeadm v1.34, containerd, Cilium with kube-proxy replacement, Rust and Go gRPC services in `demo`), use Cilium itself first, then add Kyverno and Falco. I'm assuming Cilium is live now, since the doc moves from Flannel to Cilium.

**Order I'd go in:**
1. **Cilium (already installed):** default-deny in `demo`, then allow only api-service → data-service on 50051, plus DNS. Hubble shows the ALLOWED and DROPPED verdicts. Once the worker joins, Cilium's WireGuard encryption is a good next experiment, but it changes what `tcpdump` shows on the NIC.
2. **Kyverno:** start with Pod Security Admission `restricted` labels on `demo`, then Kyverno policies (no privileged pods, require resource limits, non-root). Your images are local (`lab/...`, `imagePullPolicy: Never`), so any registry or signature rule must allow `lab/*` or it will block your own deploys. Run it in Audit mode first.
3. **Falco:** runtime alerts using the modern eBPF driver. Kernel 7.0 is very new, so check Falco's driver compatibility notes first. A good test is exec'ing into the data-service pod and watching the alert fire.
4. **kube-bench:** not CNCF, but it's the standard CIS check for kubeadm clusters, and it fits how you already audit with `k8s-check.sh`.
5. **Later:** cert-manager if you add TLS to the NodePort or an ingress, and Trivy (not CNCF) to scan your images.

**Skip for now:**
- Harbor is heavy for one VM, and `ctr import` works fine.
- SPIFFE/SPIRE is overkill at this stage.
- OPA Gatekeeper is harder to write than Kyverno's YAML policies.

**Gaps in the setup doc itself:**
- You copy `admin.conf` as your kubeconfig, which is cluster-admin. Make a limited RBAC user for daily work.
- The control-plane taint is removed, so app pods share a node with etcd and the API server. Re-taint once the worker is stable.
- etcd encryption for Secrets isn't on by default in kubeadm.
- `usermod -aG docker` makes your user effectively root on the VM.

I only read the doc, not your live cluster, and I haven't tested any of this. Want me to write the default-deny CiliumNetworkPolicy for `demo`, with a Hubble check to confirm the drops?

Sources: [your setup doc](https://github.com/sushink70/laniakea/blob/main/docs/kube-containerd-cni/setup.md)

 "Everywhere" works best as layers, added one phase at a time. Default-deny, a host firewall, and admission policies can each lock you out of your own cluster if you apply them all at once. Here is the map for your setup:

**Layers**
1. **Host (Ubuntu VM):** SSH keys only, `unattended-upgrades`, AppArmor on, and a firewall that still allows 6443, 10250 and 8472/UDP between nodes. Lynis (not CNCF) can audit this layer.
2. **Control plane:** API audit logging, etcd encryption for Secrets, kubelet `seccompDefault: true`, and cert renewal. Use kube-bench to check it.
3. **Identity:** limited RBAC users instead of `admin.conf`, and `automountServiceAccountToken: false` on pods that never call the API.
4. **Admission:** Pod Security Admission `restricted` plus Kyverno.
5. **Network:** Cilium default-deny for ingress and egress with a DNS allow rule, host firewall, WireGuard encryption, and Hubble for visibility.
6. **Workloads:** non-root, read-only root filesystem, drop all capabilities, no privilege escalation, resource limits, and `RuntimeDefault` seccomp. Move your Rust and Go images to distroless.
7. **Supply chain:** `cargo audit` or `cargo deny` for Rust, `govulncheck` for Go, Trivy on images, base images pinned by digest, and signing with cosign (Sigstore) or Notary. Enforce later with Kyverno `verifyImages`.
8. **Runtime:** Falco for alerts, and Tetragon if you want eBPF enforcement.
9. **Secrets and TLS:** cert-manager, plus SOPS or External Secrets instead of plain env vars.
10. **Recovery:** etcd snapshots plus your VMware snapshots.

**Rollout order**
- **Phase 1 (low risk):** host hardening, API audit logging, etcd encryption, a kube-bench baseline, and workload `securityContext`.
- **Phase 2:** PSA and Kyverno in Audit mode, then Falco.
- **Phase 3:** Cilium default-deny on `demo` first, then cluster-wide, then WireGuard.
- **Phase 4:** image signing, then switch Kyverno to Enforce.

Snapshot the VM before each phase and watch audit results before enforcing anything.

Want me to write Phase 1 as files you can run: a kubeadm config for audit and etcd encryption, and `securityContext` patches for your two services? Paste your `k8s/` manifests so the patches match them. I can't test any of it on your cluster, so run it after a snapshot.

Here's the target architecture with the security layers added, in three views: where things run, how an image gets deployed, and how a request flows.

**1. Cluster view**

```text
 curl :30080
      |
      v
+-- WORKER VM -------------------------
| api-service (Go)
|   non-root, RO rootfs, caps dropped
| Cilium agent: egress policy, Hubble
| Falco (eBPF) + containerd (seccomp)
+------------------------------------
      ^
      | VXLAN tunnel
      | (WireGuard encryption optional)
      v
+-- CONTROL-PLANE VM ------------------
| data-service (Rust)
| Cilium agent: ingress policy
| Falco (eBPF) + containerd (seccomp)
| kube-apiserver
|   authn > RBAC > PSA > Kyverno
|   audit log on
| etcd (Secrets encrypted at rest)
+------------------------------------

+-- CLUSTER SERVICES (either node) ----
| Kyverno       admission policies
| cert-manager  TLS certificates
| Hubble        flow visibility
+------------------------------------

Both VMs: UFW, SSH keys only, AppArmor,
auditd, unattended-upgrades
```

**2. Build and deploy path**

```text
BUILD
 cargo audit / govulncheck
   > docker build
   > Trivy scan
   > cosign sign
   > ctr import (both nodes)

DEPLOY (kubectl apply)
 authn > RBAC (limited user)
   > PSA restricted (ns label)
   > Kyverno (audit, later enforce)
   > etcd > scheduler > kubelet
   > containerd (seccomp)
   > Cilium (identity + policy)
 every step lands in the API audit log
```

**3. Request path**

```text
curl
 1 host firewall: only :30080 open
 v
api-service
 2 Cilium egress: only data-service
   :50051 + DNS
 3 Hubble logs the verdict
 4 tunnel encrypted (optional)
 v
data-service
 5 Cilium ingress: only from
   app=api-service
 6 Falco watches syscalls on
   both pods
```

- **Placement:** it matches your lab, with the Rust data-service on the control plane and the Go api-service on the worker.
- **Not drawn:** kube-bench and Lynis, which you run on demand to audit.
- **Untested:** this is a target design, not a tested config. Before enabling WireGuard, check that your Cilium version supports it together with VXLAN tunnel mode.

Want this saved as `security-architecture.md` for your laniakea docs?

Same steps as section 4 of your doc, with a dedicated namespace added so it stays separate from your security policies:

```bash
helm repo add kubeshark https://helm.kubeshark.com
helm repo update
helm install kubeshark kubeshark/kubeshark \
  -n kubeshark --create-namespace

kubectl -n kubeshark get pods        # wait until all Running
kubectl -n kubeshark port-forward service/kubeshark-front 8899:80
```

Open `http://localhost:8899`, then run `./scripts/test.sh http://192.168.17.135:30080` and filter on the `demo` namespace or gRPC to see the api-service → data-service calls.

If you browse from your host machine instead of the VM, use an SSH tunnel rather than exposing the port: `ssh -L 8899:localhost:8899 <user>@192.168.17.135`.

Cleanup:
```bash
helm uninstall kubeshark -n kubeshark
kubectl delete ns kubeshark
```

**How it interacts with your security layers:**
- **Privileges:** the official install page doesn't list the privileges Kubeshark needs. My understanding is that its capture pods run with elevated privileges, so check `helm template` output to confirm. If so, a `restricted` Pod Security label or a Kyverno rule will block them. Label only the `kubeshark` namespace `pod-security.kubernetes.io/enforce=privileged` and exclude it from Kyverno.
- **Falco:** expect alerts from the capture pods. That's normal here.
- **Cilium default-deny:** don't apply it to the `kubeshark` namespace. The goal there is a short, observable capture session.
- **Sensitive data:** Kubeshark records request payloads, so anything in `demo` traffic is visible. Remove it when you're done.

To capture only `demo`, check the Capture Filters page in the docs, since I haven't confirmed the exact chart value names.

Sources: [Kubeshark: Install with Helm](https://docs.kubeshark.com/en/install_helm)

Scope the capture to `demo`, generate traffic, then narrow what you see with display filters.

**1. Capture only `demo`** (values file, then upgrade):

```yaml
# kubeshark-values.yaml
tap:
  namespaces:
    - demo
```
```bash
helm upgrade kubeshark kubeshark/kubeshark \
  -n kubeshark -f kubeshark-values.yaml
```
You can also change this in the dashboard under Settings → Capture Filters. Either way, the rules apply cluster-wide.

**2. Generate traffic and look**

Port-forward, open `http://localhost:8899`, and run `./scripts/test.sh http://192.168.17.135:30080`. Calls appear live in the traffic stream. Click one to see its headers, payload and response. The Service Map tab shows api-service → data-service as a graph.

**3. Display filters (KFL2)**

Type these in the search bar. They only change what you see, not what is captured.

```text
grpc
grpc && grpc_status != 0
src.service.name == "api-service" && dst.service.name == "data-service"
dst.pod.namespace == "demo"
http && status_code >= 500
dns && dns_request
!(src.pod.namespace == "kube-system")
```
Put the protocol flag first (`http && ...`), which the docs say is faster. `elapsed_time` is in microseconds, so 5 seconds is `5000000`.

**4. Experiments tied to your security work**
- **Failure case:** run `kubectl -n demo delete pod -l app=data-service`, then filter `grpc && grpc_status != 0` and `http && status_code >= 500` to see the 503s.
- **Policy case:** after applying a Cilium allow-list, use Hubble for the DROPPED verdicts and Kubeshark for the payload-level view of calls that get through.
- **Troubleshooting:** `kubectl -n kubeshark logs -l app.kubernetes.io/name=kubeshark-hub`.

**What I couldn't confirm:**
- The docs list Snapshots and a PCAP viewer, but I couldn't find the export steps.
- I don't know how capture behaves if you enable WireGuard, so test that.
- Your gRPC is plaintext, so you don't need TLS decryption yet. If you add mTLS later, the docs have separate TLS pages.

Sources: [KFL2 reference](https://docs.kubeshark.com/en/v2/kfl2), [Capture Filters](https://docs.kubeshark.com/en/pod_targeting), [Quick Start](https://docs.kubeshark.com/en/quick_start)


The project is a learning lab for Kubernetes networking (CNI) on a single Ubuntu VM. The tools fall into groups below. Versions in the first three groups come from your `kubectl describe node` output.

## What is actually running on your cluster

| Layer | Tool | Version / detail |
|---|---|---|
| Host | Ubuntu on VMware | 26.04.1 LTS, kernel 7.0.0-43, 8 CPUs, ~15 GB RAM |
| Container runtime | containerd | 2.4.2 (installed with Docker) |
| Kubernetes | kubeadm, kubelet, kubectl | v1.34.12 |
| Control plane | kube-apiserver, etcd, kube-scheduler, kube-controller-manager | static pods |
| CNI plugin | Flannel (VXLAN) | pod CIDR `10.244.0.0/16` |
| Service networking | kube-proxy | iptables-based |
| DNS | CoreDNS | 2 replicas |
| Test workload | nginx | `web` deployment, 2 replicas |

## Tools used in the setup guide

- **Docker** (`docker-ce`, buildx and compose plugins) for building and running containers.
- **crictl** (`cri-tools`) for inspecting containers and pods through containerd.
- **kubeadm** to initialize the cluster and join nodes.
- **swapoff, `modprobe`, `sysctl`** to prepare the kernel: the `overlay` and `br_netfilter` modules, and IP forwarding.
- **`ip`, `bridge`, `iptables`, `nsenter`** for inspecting what the CNI builds on the host.
- **busybox** (`kubectl run test`) for testing pod-to-pod connectivity.

## Alternatives the guide compares

- **Calico**, for network policies and BGP.
- **Cilium**, which is eBPF-based and can replace kube-proxy. It comes with the **Cilium CLI** and **Hubble** for flow visibility.
- **kind** (Kubernetes in Docker), as a lighter way to experiment.
- **cnitool**, for calling a CNI plugin by hand.

## Extra material later in the file

The file also covers more advanced topics beyond the base setup:

- **eBPF and XDP tooling:** `bpftool`, clang/llvm, libbpf, xdp-tools, bpftrace, perf, ftrace.
- **Packet analysis:** tcpdump, Wireshark, Kubeshark, pwru, Inspektor Gadget.
- **A two-service demo:** a Rust gRPC server (tonic) and a Go REST gateway, with protobuf and Helm.
- **Observability:** OpenTelemetry and Jaeger.

Frameworks in the web-development sense don't appear in the base setup. The only application code is the Rust and Go demo from the later sections.

I read the full file. It is not a single setup guide: the first ~7 sections are a clean guide, and everything after is a pasted chat transcript.

## What the file contains

1. **Sections 1 to 7 and "Lighter alternative":** the setup guide. It installs Docker and containerd, kubeadm v1.34, a Flannel/Calico/Cilium choice, and CNI exploration steps.
2. **The rest:** assistant replies pasted one after another, with no separators and no sign of your questions. Topics in order: troubleshooting the 6443 connection-refused error, disabling swap, an audit script, Cilium and XDP phases, a Python then Rust/Go gRPC lab, CNI/veth diagrams, packet tracing, Cilium source edits, kernel patching, a learning roadmap, and a protocol map.
3. **The ending is cut off** mid-sentence at "How a runtime gives a pod its n". This may be a size limit on how much I could read, or the file itself may stop there.

## Technical check of the guide

The core guide is sound:
- containerd with `SystemdCgroup = true`, swap off, `overlay` and `br_netfilter`, and the sysctl values are all correct.
- Pod CIDR `10.244.0.0/16` matches Flannel's default.
- The tip that the node stays `NotReady` until a CNI exists is correct.
- Your `kubectl describe node` output matches the guide: Ready, Flannel up, taint removed.

## Problems I found

- **Chat artifacts remain.** Lines like "Want me to go deeper?", "I've written k8s-check.sh" and "Download it to your VM" are left in. They refer to files that aren't in the repo (`k8s-check.sh`, `grpc-cni-lab.tar.gz`, `grpc-cni-lab-rust-go.tar.gz`, `kernel-net-lab.tar.gz`), so readers can't follow them.
- **Inconsistent commands.** Section 7's `kubectl run test --rm -it ...` lacks `--restart=Never`, which the later version includes.
- **Unverified claims.** The Cilium "1.19.x, patch published Aug 18, 2026" statement and the "vmxnet3 native XDP" behavior are stated from memory or hedged. Check them against Cilium's release page before relying on them.
- **Header is outdated.** It says Ubuntu 22.04 or 24.04, but your node runs Ubuntu 26.04 with kernel 7.0.
- **Unpinned install.** The Flannel manifest uses the `latest` URL. For a reproducible lab, pin a version.
- **Risky steps lack warnings in places.** The `iptables -F` block in the Cilium reset step would break rules you may still need, and the kernel-patching section needs a stronger "snapshot first" note at the top.
- **Mixed content.** Troubleshooting, a roadmap and a protocol glossary sit in the same file as setup instructions.

## What I'd suggest

Split it into separate files, for example `setup.md`, `troubleshooting.md`, `cilium-xdp.md`, `grpc-lab.md`, `tracing.md` and `learning-roadmap.md`, and drop the chat phrasing. The setup guide itself is usable as is.

I wasn't sure what you wanted me to check. If you meant something specific (a technical review of one section, a cleaned-up version, a summary, or a fix for an error you're hitting), tell me and I'll focus on that.

These are all pieces of one stack for running applications in containers. Each handles one job, from the bottom up.

## The stack, bottom to top

| Layer | Tool | What it is |
|---|---|---|
| **Operating system** | Linux (Ubuntu) | Provides the features containers rely on: namespaces (isolation) and cgroups (resource limits). |
| **Container runtime (low level)** | runc | Actually starts a container process using those Linux features. |
| **Container runtime (high level)** | containerd | Manages images and container lifecycles, and calls runc. Kubernetes talks to this. |
| **Container tool** | Docker | A friendly toolkit for building and running containers. It uses containerd underneath. |
| **Orchestrator** | Kubernetes | Runs containers across one or many machines, restarts them when they fail, and handles scaling and networking. |
| **Cluster installer** | kubeadm | Sets up a Kubernetes cluster for you. |
| **Node agent** | kubelet | Runs on every machine and makes sure the containers Kubernetes assigned to it are running. |
| **Command-line client** | kubectl | The tool you type to control the cluster. |
| **Networking** | CNI plugins (Flannel, Calico, Cilium) | Give each pod an IP address and connect pods to each other. |
| **Service routing** | kube-proxy | Sends traffic for a Service name to the right pod. |
| **DNS** | CoreDNS | Turns names like `data-service` into IP addresses inside the cluster. |
| **Storage** | etcd | Database where Kubernetes keeps all of its state. |

## How they fit together

```
you (kubectl) -> Kubernetes API -> scheduler picks a machine
   -> kubelet on that machine -> containerd -> runc -> your container
                                      |
                              CNI plugin gives it a network
```

## Simple analogy

Think of a restaurant:
- **Linux** is the building and kitchen.
- **runc and containerd** are the cooks who prepare each dish (container).
- **Docker** is the recipe book you use to design the dishes.
- **Kubernetes** is the manager who decides which cook makes what, replaces a cook who walks out, and adds more when it's busy.
- **CNI** is the system of waiters and doors that lets the kitchen stations talk to each other.

## Where each one shows up in your cluster

On your machine, `kubectl get pods -A` showed these running: etcd, kube-apiserver, kube-scheduler, kube-controller-manager (the Kubernetes brain), kube-proxy, Flannel (the CNI), CoreDNS, and your nginx pods. Underneath, containerd 2.4.2 is running them.

Which of these would you like me to explain in more detail? For beginners, a good first one is Kubernetes itself (pods, deployments, services).

You should replace Flannel with Cilium. Don't run both.

## Why not both

- A pod gets one network interface and one IP from one CNI plugin. Flannel and Cilium would both try to assign IPs, create the pod's veth, and set up routes and tunnels, so they conflict.
- containerd reads `/etc/cni/net.d/` and uses the first config file it finds (alphabetically). Two CNI configs there means it picks one, not both.
- Cilium does support "chaining" on top of another CNI, but only for specific setups (AWS VPC CNI, Azure, GKE). It is not meant for Flannel, and you would lose Cilium's main benefits.

Cilium also has its own VXLAN tunnel, so it doesn't need Flannel for anything.

## Your two options

| | A: Reset the cluster | B: Swap in place |
|---|---|---|
| Effort | Re-run `kubeadm init` | No re-init |
| Result | Cleanest. You can also remove kube-proxy and let Cilium's eBPF do its job. | Works, but leftover Flannel state can cause odd problems. kube-proxy stays. |
| Best for | Learning Cilium properly | Keeping your current cluster and pods |

For a single-node lab, I'd pick A. It is what the Cilium section in your guide describes (Phases 1 and 2).

## Option B: swap in place

Take a VMware snapshot first. Pods will lose networking during this.

```bash
# 1. Remove Flannel
kubectl delete -f https://github.com/flannel-io/flannel/releases/latest/download/kube-flannel.yml

# 2. Remove its leftovers on the node
sudo rm -f /etc/cni/net.d/10-flannel.conflist
sudo ip link del flannel.1 2>/dev/null
sudo ip link del cni0 2>/dev/null
sudo systemctl restart containerd
sudo systemctl restart kubelet

# 3. Install Cilium (keep your existing pod CIDR)
cilium install --set ipam.mode=kubernetes

cilium status --wait

# 4. Restart existing pods so they get Cilium networking
kubectl delete pods --all -A
```

Then verify:
```bash
kubectl get nodes
kubectl get pods -A -o wide
ls /etc/cni/net.d/              # should show only Cilium's config
ip -br link | grep -E "cilium|lxc|flannel|cni0"   # cilium_* and lxc*, no flannel.1 or cni0
cilium connectivity test
```

A reboot after step 2 is the safest way to clear leftover iptables rules and interfaces, so consider it if anything looks off.

## Option A: reset (cleaner)

This is in your guide as Phase 1 (reset, flush iptables, `kubeadm init --skip-phases=addon/kube-proxy`) and Phase 2 (install Cilium with `kubeProxyReplacement=true`). It deletes everything in the cluster, including the nginx test pods.

The pod CIDR you used for Flannel (`10.244.0.0/16`) works fine for Cilium with `ipam.mode=kubernetes`, so you don't need to change it either way.

I can write out Option A as one complete command sequence for your VM (`192.168.17.135`) if you'd like.

You are using **containerd**.

Your `kubectl describe node` output shows it:

```
Container Runtime Version:  containerd://2.4.2
```

CRI-O would appear as `cri-o://...` there. Your setup guide also installs Docker (`docker-ce`, `containerd.io`) and configures `/etc/containerd/config.toml`, which is the containerd path.

To confirm on the node:
```bash
sudo systemctl status containerd
ls /run/containerd/containerd.sock     # the socket kubelet uses
which crio                              # prints nothing if CRI-O isn't installed
```

Docker is also installed on your VM, but Kubernetes doesn't use it to run pods. Docker is only there for building and running containers by hand. Pods run through containerd directly.

CoreDNS runs as 2 pods in the `kube-system` namespace (yours were `coredns-66bc5c9577-8jm5w` and `coredns-66bc5c9577-xd6lf`).

## 1. Is it running?

```bash
kubectl -n kube-system get pods -l k8s-app=kube-dns -o wide
kubectl -n kube-system get deployment coredns
kubectl -n kube-system get svc kube-dns
```

You want both pods `Running` and `1/1` ready. The `kube-dns` Service (the name CoreDNS uses) shows the cluster DNS IP, usually `10.96.0.10`. The `ENDPOINTS` should list the two pod IPs:

```bash
kubectl -n kube-system get endpoints kube-dns
```

## 2. Check the logs

```bash
kubectl -n kube-system logs -l k8s-app=kube-dns
```

Look for errors such as `plugin/errors` lines, "i/o timeout" or "SERVFAIL". With Flannel or Cilium working, the logs are normally quiet, apart from startup lines like `CoreDNS-1.x.x`.

## 3. Test that DNS actually resolves

Run a temporary pod and do lookups:

```bash
kubectl run dnstest --rm -it --image=busybox:1.36 --restart=Never -- nslookup kubernetes.default
```

A good result shows the server `10.96.0.10` and an answer for `kubernetes.default.svc.cluster.local`.

More tests:
```bash
# A service you created (use your namespace)
kubectl run dnstest --rm -it --image=busybox:1.36 --restart=Never -- nslookup web.default.svc.cluster.local

# External names (checks forwarding to upstream DNS)
kubectl run dnstest --rm -it --image=busybox:1.36 --restart=Never -- nslookup google.com
```

For a richer tool, use `nicolaka/netshoot` instead of busybox and run `dig`.

## 4. Look at what the pods use for DNS

```bash
kubectl run dnstest --rm -it --image=busybox:1.36 --restart=Never -- cat /etc/resolv.conf
```

You should see `nameserver 10.96.0.10` and `search default.svc.cluster.local svc.cluster.local cluster.local`.

## 5. Check the CoreDNS config

```bash
kubectl -n kube-system get configmap coredns -o yaml
```

The `Corefile` shows the plugins. The important lines are `kubernetes cluster.local ...` (handles in-cluster names) and `forward . /etc/resolv.conf` (sends everything else to your VM's upstream DNS).

## 6. Common problems

| Symptom | Likely cause |
|---|---|
| CoreDNS pods `Pending` | No CNI installed yet. This is normal right after `kubeadm init`. |
| In-cluster names work, `google.com` fails | The VM's own `/etc/resolv.conf` (the forward target) is broken. Test with `resolvectl status` on the node. |
| `nslookup` times out | Pod networking is broken (CNI problem), or `10.96.0.10` isn't reachable. |
| CoreDNS in `CrashLoopBackOff` with a loop message | Ubuntu's `127.0.0.53` systemd-resolved address was passed upstream. Check `kubectl -n kube-system logs -l k8s-app=kube-dns`. |

If you switch to Cilium, restart CoreDNS afterwards so the pods get Cilium networking:
```bash
kubectl -n kube-system rollout restart deployment coredns
```

I'm assuming "the tool" means CoreDNS, since that was your last question. If you meant something else, tell me.

CoreDNS is a cluster add-on. It is not part of the control plane and not part of the CNI. It runs as ordinary pods that all other pods depend on for names.

```
 NODE iamcloud-vmware-virtual-platform  (192.168.17.135)

 +-- Control plane ----------------------------------------------+
 |  kube-apiserver   etcd   scheduler   controller-manager        |
 +----------------------^----------------------------------------+
                        | CoreDNS watches Services/Endpoints here
 +-- kube-system -------+----------------------------------------+
 |  [coredns pod] 10.244.0.2     [coredns pod] 10.244.0.3         |
 |        ^                              ^                        |
 |        +------ Service "kube-dns" ----+   ClusterIP 10.96.0.10 |
 +----------------------^----------------------------------------+
                        | UDP/TCP 53 over the pod network (Flannel/Cilium)
 +-- your pods ---------+----------------------------------------+
 |  web pods, api-service, data-service ...                       |
 |  /etc/resolv.conf:  nameserver 10.96.0.10                      |
 +----------------------------------------------------------------+
                        |
 names outside the cluster (google.com)
                        v
 node's /etc/resolv.conf --> VM's upstream DNS (VMware / your router)
```

## How it fits with the other pieces

- **kubeadm** installs CoreDNS as a Deployment (2 replicas) during `kubeadm init`, along with kube-proxy.
- **kubelet** writes `nameserver 10.96.0.10` into every pod's `/etc/resolv.conf`, taken from its `clusterDNS` setting.
- **kube-proxy** (or Cilium's eBPF) translates the Service address `10.96.0.10` to one of the two CoreDNS pod IPs.
- **The CNI** (Flannel now, Cilium later) carries the DNS packets between your pod and the CoreDNS pod. This is why CoreDNS stays `Pending` until a CNI exists.
- **The API server** is where CoreDNS gets its answers for `*.svc.cluster.local` names. It watches Services and Endpoints, so it needs no database of its own.

## A lookup, step by step

1. Your Go service dials `data-service.demo.svc.cluster.local`.
2. The pod asks `10.96.0.10`, port 53.
3. The packet goes over the CNI to a CoreDNS pod.
4. CoreDNS answers with the Service's ClusterIP if the name is in the cluster. Otherwise it forwards to the upstream DNS the node uses.

## Where to see it

```bash
kubectl -n kube-system get pods -l k8s-app=kube-dns -o wide     # node and pod IPs
kubectl -n kube-system get svc kube-dns                          # 10.96.0.10
kubectl -n kube-system get cm coredns -o yaml                    # Corefile
```

When you move to Cilium, CoreDNS is one of the first pods that needs a working CNI. Restart it afterwards with `kubectl -n kube-system rollout restart deployment coredns`.

A real cloud cluster is the same pieces as your lab, but spread across several machines and zones so no single failure takes it down. I'm assuming you mean a production-style cluster. Here is how it looks:

```
                          Internet
                             |
                  [Cloud load balancer / Gateway]        <- public entry, TLS
                             |
 +---------------------------+----------------------------------------------+
 | VPC  (private network, e.g. 10.0.0.0/16)                                 |
 |                                                                          |
 |   [Internal LB :6443] ---> kube-apiserver on all 3 control-plane nodes   |
 |                                                                          |
 |  ZONE 1                    ZONE 2                    ZONE 3              |
 |  +----------------+        +----------------+        +----------------+  |
 |  | control-plane 1|        | control-plane 2|        | control-plane 3|  |
 |  | apiserver,etcd |        | apiserver,etcd |        | apiserver,etcd |  |
 |  | scheduler, ccm |        | scheduler, ccm |        | scheduler, ccm |  |
 |  +----------------+        +----------------+        +----------------+  |
 |                                                                          |
 |  +----------------+        +----------------+        +----------------+  |
 |  | worker 1       |        | worker 2       |        | worker 3 ...   |  |
 |  | kubelet        |        | kubelet        |        | kubelet        |  |
 |  | containerd     |        | containerd     |        | containerd     |  |
 |  | CNI (Cilium)   |<=====> | CNI (Cilium)   |<=====> | CNI (Cilium)   |  |
 |  | app pods       |        | CoreDNS, app   |        | app pods       |  |
 |  +----------------+        +----------------+        +----------------+  |
 |                                                                          |
 |  [NAT gateway] outbound   [Managed DB / object storage] via private link |
 +--------------------------------------------------------------------------+
```

## How it differs from your lab

| Area | Your lab | Real cluster |
|---|---|---|
| **Control plane** | 1 node, also runs workloads | 3 nodes (odd number for etcd quorum), tainted so only system pods run there. On EKS, GKE or AKS the cloud runs it for you and you never see those nodes. |
| **API access** | Node IP `192.168.17.135` | A load balancer in front of the API servers, with a stable DNS name |
| **Workers** | None (control plane doubles as one) | 3 or more, in different availability zones, in node pools |
| **etcd** | One copy, one disk | 3 members, regular snapshots, encrypted disks |
| **CNI** | Flannel | Cilium, or the cloud's own (AWS VPC CNI, Azure CNI), with NetworkPolicy enforced |
| **CoreDNS** | 2 pods on one node | 2 or more spread across nodes and zones, often with NodeLocal DNSCache |
| **Ingress** | NodePort | Cloud load balancer plus an Ingress or Gateway API controller, with TLS certificates (cert-manager) |
| **Storage** | `emptyDir` | A CSI driver giving cloud disks and file shares, with backups |
| **Images** | Loaded by hand | A private registry, with image scanning and signing |
| **IP addresses** | DHCP, which broke your cluster risk | Static or reserved, planned in advance (VPC, subnet and pod CIDRs that don't overlap) |

## What a real cluster adds on top

- **Security:** RBAC with least privilege, Pod Security Standards, NetworkPolicy (default deny), secrets from a vault or KMS-encrypted, workload identity instead of stored keys, private API endpoint, audit logs.
- **Scaling and resilience:** HPA for pods, Cluster Autoscaler or Karpenter for nodes, PodDisruptionBudgets, resource requests and limits, readiness and liveness probes, pod anti-affinity or topology spread across zones.
- **Observability:** Prometheus and Grafana for metrics, a log pipeline (Loki or the cloud's service), OpenTelemetry tracing, Hubble if you use Cilium, alerts.
- **Operations:** infrastructure as code (Terraform), GitOps (Argo CD or Flux), backups (etcd snapshots, Velero), and planned upgrades one minor version at a time, node by node.
- **Cost and access control:** budget alerts, separate dev, staging and prod clusters or namespaces, and short-lived credentials for people.

## What this means for your learning

- Your lab already teaches the hard part (CNI, DNS, pod networking). Those work the same in the cloud.
- The step up is **multiple nodes**. A second VM as a worker is the most valuable next change, since VXLAN and cross-node traffic only appear then.
- To try a real cluster cheaply, use managed Kubernetes (EKS, GKE or AKS) and destroy it after each session. Set a budget alert first.
- To practice the HA control plane yourself, run 3 control-plane VMs plus a load balancer (HAProxy or kube-vip) with `kubeadm init --control-plane-endpoint`.

I can write out a 3-control-plane plus 2-worker kubeadm setup for VMware, or a Terraform sketch for a small managed cluster, if you'd like either.

Yes, you can build all of it on your current single VM now. The control plane schedules pods wherever it finds room, and your control-plane taint is already removed, so all pods will land on that one node. Later you move them to the workers by adding a label selector, without changing the app code.

## Target layout (later)

```
 CONTROL PLANE VM            WORKER 1 (data plane A)       WORKER 2 (data plane B)
 apiserver, etcd,            Go REST API pod               Rust service pod
 scheduler, CoreDNS          Service: go-api               Service: rust-svc
 (tainted: no app pods)      NodePort / Ingress            + Database (Postgres pod)
```

Flow: `client -> go-api (REST) -> rust-svc (gRPC or HTTP) -> Postgres`. The control plane doesn't carry this traffic. It only decides where pods run and stores their desired state, as you guessed.

## What changes between now and later

| | Now (1 VM) | Later (3 VMs) |
|---|---|---|
| Where pods run | All on the one node | Go on worker 1, Rust and DB on worker 2 |
| Go to Rust traffic path | pod, veth, `cni0` bridge, pod. Stays inside the node. | pod, veth, bridge, `flannel.1` VXLAN (or `cilium_vxlan`), `ens33`, VMware network, worker 2. This is the cross-node path. |
| What you learn | Deployments, Services, DNS, DB connection | VXLAN, tcpdump on UDP 8472, cross-node routing |

So the same YAML works in both setups. Only a placement rule differs.

## 1. Placement with labels (works now and later)

Label nodes by role. Now, you can label the one node with both roles:

```bash
kubectl label node iamcloud-vmware-virtual-platform lab-role=worker-a lab-role=worker-b --overwrite
```
A node can't hold two values for one key, so use separate keys instead:

```bash
kubectl label node iamcloud-vmware-virtual-platform role-a=true role-b=true
```

In the Deployments, select by those labels:

```yaml
# go-api Deployment, pod spec
nodeSelector:
  role-a: "true"
```
```yaml
# rust-svc and postgres, pod spec
nodeSelector:
  role-b: "true"
```

When the workers join:

```bash
kubectl label node <worker1> role-a=true
kubectl label node <worker2> role-b=true
kubectl label node iamcloud-vmware-virtual-platform role-a- role-b-     # remove labels from the control plane
kubectl delete pods -n demo --all                                        # they reschedule onto the workers
```

Also put the control-plane taint back so app pods stay off it:

```bash
kubectl taint nodes iamcloud-vmware-virtual-platform node-role.kubernetes.io/control-plane=:NoSchedule
```
Your system pods (CoreDNS, etcd, Cilium) tolerate that taint where needed.

## 2. The database

The simplest lab option is Postgres as a pod:

- A `StatefulSet` for Postgres, with a `PersistentVolumeClaim` so data survives pod restarts. On a bare kubeadm cluster there is **no storage provisioner by default**, so install one first. A common lab choice is Rancher's `local-path-provisioner`. Check its install steps on its GitHub page, since the manifest URL and version change.
- A `Service` named `postgres` (ClusterIP), so the Rust service connects to `postgres.demo.svc.cluster.local:5432`.
- Credentials in a `Secret`, read by both Postgres and the Rust service as environment variables.
- Because a local-path volume lives on one node, pin Postgres to worker 2 (`role-b`) so it always restarts where its data is.

Alternatively, run the database on a separate plain VM outside Kubernetes, which is closer to how many real systems use a managed database. The Rust pod would then connect to that VM's IP.

## 3. How the Go and Rust services talk

- **Go to Rust:** a `ClusterIP` Service `rust-svc` on port 50051 (gRPC) or 8080 (HTTP). Go dials `rust-svc.demo.svc.cluster.local`. CoreDNS resolves it, then the CNI carries the packets.
- **Rust to Postgres:** the Rust service connects by DNS name `postgres`, with a Rust Postgres client library (for example `sqlx` or `tokio-postgres`).
- **Outside to Go:** a `NodePort` Service on the Go pod now. Later, an Ingress or a cloud load balancer.

## 4. Order to build it

1. Create the namespace `demo` and the Postgres `Secret`.
2. Install a storage provisioner, then deploy Postgres (StatefulSet, PVC, Service).
3. Write the Rust service with a `/healthz` endpoint and a DB connection, build its image, and deploy with a Service.
4. Write the Go REST API that calls the Rust service, deploy it with a NodePort Service.
5. Test with `curl http://192.168.17.135:<nodeport>/...` and check `kubectl get pods -o wide`.
6. Later: add the workers, move the labels, re-add the taint, and watch the traffic cross VXLAN.

Since there is no container registry, build images with Docker and load them into containerd on every node, as in the earlier lab (`docker save`, then `ctr -n k8s.io images import`). Set `imagePullPolicy: Never` or `IfNotPresent` so Kubernetes doesn't try to pull them.

## One thing to decide

Do you want the Rust service to expose gRPC or plain REST to the Go service? gRPC is a better learning exercise and matches the earlier lab, while REST is simpler to debug with `curl`. Tell me which, and I can write the Dockerfiles, manifests and starter code for the Go service, the Rust service and Postgres.

No. In a real cluster the client never goes through the control plane. Your original thought was closer to correct than that flow suggests: the control plane manages the cluster, and the data plane carries the traffic.

## The real-world flow

```
 Client (browser, mobile app, curl)
    |  HTTPS  api.example.com
    v
 DNS  ->  Cloud load balancer (public IP, TLS)
    |
    v
 Ingress / Gateway controller   (a pod on a worker node: routing, TLS, auth, rate limits)
    |  HTTP
    v
 go-api  (REST)      <-- worker nodes, 2+ replicas, spread across zones
    |  gRPC (internal)
    v
 rust-svc            <-- worker nodes, 2+ replicas
    |  SQL over TLS
    v
 Database            <-- usually a managed service, outside the cluster

 CONTROL PLANE (apiserver, etcd, scheduler): not in this path at all.
 It only decides where pods run and watches them.
```

If the control plane went down, requests would keep working until something needed to change (a new pod, a scale-up, a deploy). That is why the two are kept separate.

## Where the control plane does come in

- `kubectl` and CI/CD deploys talk to the API server.
- The scheduler places your pods, and the controllers restart failed ones.
- Kubelet on each worker reports to it.
- CoreDNS reads Services from it (but DNS queries themselves go to the CoreDNS pods on workers).

## Best choices for each hop

| Hop | Common choice | Why |
|---|---|---|
| Client to cluster | HTTPS through a cloud LB and Ingress or Gateway API | TLS termination, routing, one public entry point |
| Go API to Rust service | **gRPC** | Typed contract (protobuf), faster, built-in deadlines and streaming. REST is also fine if you want simplicity. |
| Rust service to database | SQL over TLS, with a connection pool | Pooling avoids opening a connection per request |
| Database location | **Managed DB outside the cluster** (RDS, Cloud SQL) | Backups, failover and patching handled for you. Running Postgres in Kubernetes is possible but needs an operator and care. |

A usual rule: REST or JSON for external clients, gRPC for service-to-service calls inside the cluster.

## Two design points worth thinking about

1. **Should the client talk to the Rust service?** Normally no. Only go-api is exposed, and the Rust service has a ClusterIP Service (internal only). You then lock it down with NetworkPolicy so only go-api can reach it, and only the Rust service can reach the database.
2. **Who owns the database?** One service owning its data is the microservices ideal. If go-api needed the database too, a second service touching the same tables couples them.

## For your lab

Your lab can follow the same shape in miniature:
- `curl` to NodePort on go-api stands in for the load balancer and Ingress.
- Go to Rust via a ClusterIP Service using gRPC.
- Postgres as a pod now, or a separate VM to mimic a managed database.
- Later, add an Ingress controller (or Cilium's Gateway API) so you have a proper entry point.

Want me to write the manifests and starter code for this flow (go-api with gRPC client, rust-svc with Postgres, and the Services plus NetworkPolicy)?

Use **Cilium's built-in Gateway API**. Since you are already moving to Cilium, it gives you an ingress controller without installing another component.

## Why this fits your setup

- **ingress-nginx is retired.** Best-effort maintenance of the community ingress-nginx project ran only until March 2026, so don't start a new cluster on it. Many older tutorials still use it.
- **Gateway API is the successor to Ingress.** Conformant options include Envoy Gateway, Cilium Gateway API, Traefik, kgateway and NGINX Gateway Fabric.
- **Cilium covers more than one job.** Cilium can replace kube-proxy, MetalLB and ingress-nginx with its built-in features, so one component handles pod networking, Service routing, load-balancer IPs and the entry point.
- **You get the visibility tools you already want.** Gateway traffic goes through Cilium's Envoy, so Hubble and `cilium monitor` can show it.

## Your flow with it

```
 curl / client
    |
    v
 LoadBalancer IP (Cilium LB-IPAM + L2 announcement, e.g. 192.168.17.200)
    |
    v
 Cilium Gateway  (Envoy, managed by Cilium)   <- Gateway + HTTPRoute objects
    |
    v
 go-api Service -> pods -> rust-svc (gRPC) -> Postgres
```

## What you need to set up

1. **Install the Gateway API CRDs first.** They are not part of Kubernetes itself. Pin the CRD version to the one your Cilium release supports, and check the version table in Cilium's Gateway API docs.
2. **Install Cilium with kube-proxy replacement and Gateway API enabled.** Cilium's Gateway API requires kube-proxy replacement, which matches the plan in your guide:
```bash
cilium install \
  --set kubeProxyReplacement=true \
  --set k8sServiceHost=192.168.17.135 --set k8sServicePort=6443 \
  --set ipam.mode=kubernetes \
  --set gatewayAPI.enabled=true
```
3. **Give the Gateway an address.** On bare metal there is no cloud load balancer, so use Cilium's LB-IPAM with L2 announcements. They need a `CiliumLoadBalancerIPPool` for a free range on `192.168.17.x` (outside your DHCP range) and a `CiliumL2AnnouncementPolicy`, and the Helm option `l2announcements.enabled=true`. Check the exact field names in the current docs, as these CRDs have changed between releases.
4. **Create a Gateway and an HTTPRoute:**
```yaml
apiVersion: gateway.networking.k8s.io/v1
kind: Gateway
metadata: {name: lab-gateway, namespace: demo}
spec:
  gatewayClassName: cilium
  listeners:
  - name: http
    port: 80
    protocol: HTTP
---
apiVersion: gateway.networking.k8s.io/v1
kind: HTTPRoute
metadata: {name: go-api, namespace: demo}
spec:
  parentRefs: [{name: lab-gateway}]
  rules:
  - matches: [{path: {type: PathPrefix, value: /}}]
    backendRefs: [{name: go-api, port: 8080}]
```
5. **Test:** `kubectl -n demo get gateway` should show an address, then `curl http://<that-address>/`.

## Alternatives, and when to pick them

| Option | Choose it if |
|---|---|
| **Cilium Gateway API** | You're using Cilium (recommended here) |
| **Envoy Gateway** | You want to stay on Flannel for now, or want a standalone Gateway API controller. It is described as the highest-conformance implementation in 2026. |
| **Traefik** | You want a simple all-in-one with a dashboard |
| **NodePort only** | You just want to test the app quickly. It is what you use today. |

You would also need **MetalLB** for a LoadBalancer IP if you use Envoy Gateway or Traefik, because Flannel has no equivalent. That is one more reason to switch to Cilium first.

## Order of work

1. Replace Flannel with Cilium (kube-proxy replacement on).
2. Deploy go-api, rust-svc and Postgres with plain ClusterIP Services and test them with `kubectl port-forward`.
3. Add the Gateway CRDs, enable Gateway API, add the IP pool and the Gateway.
4. Add TLS later with cert-manager.

Since versions and field names move quickly, treat my snippets as a guide and check them against Cilium's current Gateway API page when you get to that step. I can write the full install sequence for steps 1 to 3 for your VM if you'd like.

Good, that makes things simpler. Cilium Gateway API is the right choice, and you can skip the Flannel and MetalLB parts of my last answer.

Your `kubectl describe node` output from earlier showed Flannel annotations and `kube-flannel-ds` pods, so I'm assuming you have switched since then. To confirm Cilium is what is running, and to see which features it has enabled:

```bash
cilium status --wait
kubectl -n kube-system get pods -l k8s-app=cilium -o wide
kubectl -n kube-system get ds                                  # no kube-flannel DaemonSet, and ideally no kube-proxy
ls /etc/cni/net.d/                                             # only Cilium's config file
ip -br link | grep -E "cilium|lxc|flannel|cni0"                # cilium_* and lxc*, no flannel.1 or cni0
kubectl -n kube-system exec ds/cilium -- cilium-dbg status | grep -iE "KubeProxyReplacement|Gateway|IPAM"
```

Two things decide what you need to change:

- **`KubeProxyReplacement`** must be `True` (or `Strict` on older releases) for Gateway API to work. If kube-proxy is still running and replacement is off, you need to re-install with it enabled.
- **Gateway API support** isn't on unless you enabled it. Check with:
```bash
kubectl get gatewayclass          # a "cilium" class should appear once it is enabled
kubectl get crd | grep gateway    # the Gateway API CRDs must already exist
```

## If Gateway API isn't enabled yet

1. Install the Gateway API CRDs, using the version your Cilium release supports. Check `cilium version` and the version table in Cilium's Gateway API docs.
2. Turn it on and add L2 announcements for the LoadBalancer IP:
```bash
cilium upgrade --reuse-values \
  --set gatewayAPI.enabled=true \
  --set l2announcements.enabled=true \
  --set externalIPs.enabled=true
kubectl -n kube-system rollout restart ds/cilium deploy/cilium-operator
```
3. Create the IP pool and announcement policy, then your Gateway and HTTPRoute (from my last answer). The pool needs a free range in `192.168.17.x`, outside your DHCP range.

I haven't checked the current field names for the L2 and IP pool resources against your Cilium version, so confirm them in Cilium's docs when you get to that step.

If you paste the output of the `cilium status` and `cilium-dbg status` commands above, I can tell you exactly which of these steps you still need.

For your Rust service, use **PostgreSQL managed by the CloudNativePG operator**. It is the CNCF-hosted choice that fits a normal relational app.

## Why CloudNativePG

- **CNCF status:** CNCF announced on 10 Nov 2026 that the Technical Oversight Committee voted to accept CloudNativePG as an incubating project, up from the Sandbox level it entered in January 2025. It is two days old as an incubating project, so it isn't graduated yet.
- **What it is:** An open source Kubernetes operator for Postgres. You declare a `Cluster` object, and it creates the pods, volumes, Services, backups and failover for you.
- **Fits your stack:** plain Postgres means the Rust service can use `sqlx` or `tokio-postgres`, and nothing in the app is tied to Kubernetes.

## Other CNCF databases and when to use them

| Project | Type | Maturity | Use it when |
|---|---|---|---|
| **CloudNativePG** | PostgreSQL operator | Incubating | A normal app database (your case) |
| **Vitess** | MySQL scaling layer | Graduated in November 2019 | You need MySQL at very large scale (sharding) |
| **TiKV** | Distributed key-value store | Listed in CNCF's 2025 report as a project the TOC approved for a level move. Check its current level on cncf.io. | You need a distributed transactional key-value store, not SQL tables |
| **Rook (Ceph)** | Storage, not a database | Graduated in October 2020 | You want shared block, file or object storage for the cluster |
| **etcd** | Key-value store | Graduated | Only for Kubernetes' own state. Don't use it as an application database. |

Vitess and TiKV solve scaling problems you won't have in a two-node lab, so Postgres with CloudNativePG is the sensible start.

## How it fits your flow

```
go-api (REST) --gRPC--> rust-svc --SQL--> Service "pg-rw" --> Postgres primary pod
                                          Service "pg-ro" --> replicas (optional)
```

CloudNativePG creates `<cluster>-rw` (the primary) and `<cluster>-ro` (replicas) Services. The Rust service connects to `<cluster>-rw` and reads its credentials from a Secret that the operator generates.

## What you need first

1. **A storage provisioner.** A bare kubeadm cluster has no default StorageClass, so database pods stay `Pending` without one. A common lab choice is Rancher's local-path-provisioner.
2. **Install the operator**, using the manifest or Helm chart from the CloudNativePG docs. Check the current version there, since I can't verify the exact release.
3. **Create a `Cluster`:**
```yaml
apiVersion: postgresql.cnpg.io/v1
kind: Cluster
metadata: {name: pg, namespace: demo}
spec:
  instances: 1          # use 2 or 3 once you have worker nodes
  storage: {size: 2Gi}
```
4. **Put it on a worker later.** With local-path storage the data lives on one node, so pin the database to worker B using a node selector or affinity. In CloudNativePG this goes in the `Cluster` spec under `affinity`. Confirm the field names in its docs.

## Two notes for the real world

- **Backups matter.** CloudNativePG can back up to object storage, and you'd configure that before using it for anything important.
- **One instance is not high availability.** With `instances: 3` across nodes you get a primary and replicas with automatic failover, which is what you'd run in production.

If you'd like, I can write the full set for this: the storage provisioner install, the `Cluster` manifest, a Secret-based connection for the Rust service, and a NetworkPolicy so only rust-svc can reach the database.

A service mesh would cover the **service-to-service (east-west) traffic** between your pods. In your setup that is mainly go-api to rust-svc, and optionally rust-svc to Postgres. For a first build you don't need one.

## Where it sits

```
 client --> Gateway (north-south, already covered by Cilium Gateway API)
                |
                v
            go-api  ===== mesh scope =====>  rust-svc  ---> Postgres
                     mTLS, retries, timeouts,            (mTLS possible,
                     traffic splitting, metrics           but see below)
```

The mesh does not replace the Gateway (client to cluster), the CNI (pod IPs and routing) or CoreDNS (names). It adds a layer on top of the calls between your own services.

## What a mesh adds

| Feature | What it gives you here |
|---|---|
| **mTLS** | Encrypted traffic and verified identity between go-api and rust-svc, with certificates handled for you |
| **Authorization** | Rules like "only go-api may call rust-svc" based on workload identity, not just IPs |
| **Retries, timeouts, circuit breaking** | Resilience without writing it into the Go or Rust code |
| **Traffic shifting** | Canary releases, such as 10% of requests to a new rust-svc version |
| **L7 metrics and tracing** | Request rate, errors and latency per service and per gRPC method, with no code changes |
| **gRPC load balancing** | Spreads individual gRPC calls across rust-svc pods (a plain Kubernetes Service balances per connection, so one long-lived gRPC connection can pin to one pod) |

That last point matters for you, because gRPC uses long-lived HTTP/2 connections. Without a mesh, you handle it in client code or with a headless Service.

## What you already get without a mesh

- **NetworkPolicy** (Cilium) already restricts which pods can talk to which.
- **Hubble** already shows flows and verdicts between services.
- **Cilium** can also do L7-aware policy and optional transparent encryption (WireGuard or IPsec) between nodes, without a separate mesh.

So the real extra value of a mesh is per-service mTLS identity, retries and traffic splitting.

## Options

| Option | CNCF level | Notes |
|---|---|---|
| **Cilium Service Mesh** | part of Cilium | No new component. Uses the Envoy and eBPF you already run. Smaller feature set than Istio. |
| **Istio** (sidecar or ambient mode) | Graduated | Richest features, heaviest to learn and run. Ambient mode avoids a sidecar in every pod. |
| **Linkerd** | Graduated | Lightweight and simple, focused on mTLS and metrics. |

Check each project's current docs for exact feature support and CNCF status before you commit, since these change.

## What a mesh does not cover

- **Pod networking and routing.** That is the CNI.
- **The edge.** That is the Gateway.
- **Your database traffic by default.** A mesh can encrypt TCP to Postgres, but the cleaner way is TLS in the database itself, which CloudNativePG supports.
- **Application-level problems,** such as bad queries or missing idempotency.

## My recommendation

Build it in this order:

1. Get the app working first: Gateway, go-api, rust-svc, Postgres.
2. Add NetworkPolicy to lock down who can talk to whom.
3. Use Hubble to watch the traffic.
4. Then add a mesh as a learning step. Since you already run Cilium, trying **Cilium's mesh features first** costs the least. Try Istio ambient or Linkerd later if you want to compare.

With only a few services, a mesh adds more moving parts than it removes problems. It becomes worthwhile once you have many services, a need for mTLS everywhere, or canary releases.

If you'd like, I can sketch how mTLS and a "only go-api may call rust-svc" rule would look with Cilium, so you can compare it with a full mesh.

I'll assume the names are: **A** is the Go REST API (`go-api`), **B** is the Rust service, and **C** is the new Go service that A calls. Tell me if you meant it differently.

## What microservices usually handle

A microservice owns one business capability, with its own code and (ideally) its own data. Common examples:

| Service | What it does | Typical caller |
|---|---|---|
| **Auth / identity** | Checks tokens, users, permissions | Every request, from the API |
| **Notification** | Sends emails, SMS, push messages | After an event (order placed) |
| **Orders / payments** | Business rules, transactions | API |
| **Inventory / catalog** | Stock levels, product data | API, orders |
| **Search / recommendations** | Queries, ranking | API |
| **Reporting / analytics** | Aggregates data, produces reports | Scheduled jobs, dashboards |

## My suggestion for C: a notification service

It is simple to write and it is a good fit for a mesh demo, because the caller should survive its failure:

```
 client --> Gateway --> go-api (A) --gRPC--> rust-svc (B) --SQL--> Postgres
                           |
                           +----gRPC----> notify-svc (C, Go)    "send a notice after something is saved"
```

If C is slow or down, A should still answer the client. That is exactly what timeouts, retries and circuit breaking are for, so you can see the mesh do real work. If you'd rather test mTLS and authorization, an **auth service** that A calls on every request is the other good choice.

## Where the mesh scope lands

The mesh covers all three east-west calls: A to B, A to C, and B to Postgres if you choose to include it.

| Mesh feature | What you'd try with C |
|---|---|
| **mTLS and identity** | A's and C's pods each get an identity. Traffic between them is encrypted and verified without code changes. |
| **Authorization** | "Only A may call C and B." C may not call B or the database. A test: run a `netshoot` pod and see its call to C get denied. |
| **Timeouts and retries** | Set a short timeout and a limited retry on A to C. Kill C's pod and watch A keep working. |
| **Circuit breaking** | After repeated failures, calls to C are cut off quickly instead of piling up. |
| **Canary** | Deploy `notify-svc` v2 and send 10% of A's calls to it. |
| **Metrics and tracing** | Per-method request rate, errors and latency for A to C, shown in Hubble or Grafana. Add OpenTelemetry to follow one request through A, B and C. |
| **gRPC load balancing** | Run 2 replicas of C and see calls spread across them, not pinned to one pod. |

## Design choices to make for C

1. **Sync or async.** A direct gRPC call is simplest. For notifications, a message queue (NATS, a CNCF project, or Kafka) is closer to real systems, since A publishes an event and C consumes it. The mesh handles the sync version far better, so start there.
2. **Data.** Keep C stateless at first, or give it its own table or schema. Avoid sharing B's tables, because that couples the services.
3. **Contract.** Put the API in a shared `.proto` file. C exposes something like `SendNotification(user_id, message)`.
4. **Placement.** The earlier lab pinned each service to its own node. To see traffic cross the VXLAN tunnel, put C on a different node than A. With only two workers, A on worker 1 and B and C on worker 2 works.

## Order to build it

1. Get A, B and Postgres working with the Gateway.
2. Add C, a Go gRPC server with one method that logs and returns OK, and have A call it.
3. Add NetworkPolicy so only A can reach C.
4. Turn on the mesh features (start with Cilium's, as discussed) and try the experiments above.

I can write C's `.proto`, the Go server, the A-side client code with a timeout and fallback, and the Deployment and Service manifests if you'd like. Do you want the notification service, or the auth service?

## Observability

It tells you **what your system is doing and why it broke**. It sits alongside everything, not in the request path. Every component sends out signals, and a separate stack collects them.

```
 Gateway, go-api (A), rust-svc (B), notify-svc (C), Postgres, Cilium, CoreDNS, kubelet
        |  metrics        |  logs               |  traces              |  flows
        v                 v                     v                      v
   Prometheus       Loki / Fluent Bit     OpenTelemetry Collector    Hubble
        |                 |                     |                      |
        +-----------------+------ Grafana <-----+----- Jaeger/Tempo ---+
                              (dashboards, alerts, search)
```

| Signal | Question it answers | Typical tool |
|---|---|---|
| **Metrics** | Is it healthy? How many requests, how many errors, how slow, how much CPU and memory? | Prometheus (CNCF graduated), Grafana |
| **Logs** | What happened in this pod at 10:42? | Fluent Bit or Loki |
| **Traces** | Where did this one request spend its time across A, then B, then C, then Postgres? | OpenTelemetry and Jaeger (both CNCF) |
| **Network flows** | Who talked to whom, and was it allowed or dropped? | Hubble (comes with Cilium) |

**What it is used for in your project:**
- Seeing that a request to A was slow because C timed out, not because of the database.
- Alerting when the error rate rises or Postgres storage fills up.
- Confirming that the mesh retries, timeouts and canary split behave as configured.
- Debugging a NetworkPolicy that blocks a call, using Hubble's drop verdicts.
- Capacity planning, such as when a node runs out of memory.

Without it, you only find out about problems when a user complains and you read logs one pod at a time.

**Where to start:** Hubble is already part of Cilium, so enable it first (`hubble.relay.enabled=true`, `hubble.ui.enabled=true`). Then add Prometheus and Grafana, then OpenTelemetry tracing in the Go and Rust code.

## Key management

It protects the **secrets and cryptographic keys** your system relies on. It touches almost every layer.

```
 Where keys and secrets live in your setup

 Cluster itself      etcd data (holds every Secret)         -> encryption at rest, KMS
                     API server / kubelet certificates      -> kubeadm rotates, you monitor
 Network             Cilium WireGuard/IPsec keys            -> handled by Cilium
                     Mesh mTLS certificates                 -> issued by the mesh CA
 Edge                TLS cert for api.example.com           -> cert-manager + Let's Encrypt
 Applications        Postgres password, API keys, tokens    -> Secrets, ideally external vault
 Supply chain        Image signing keys                     -> Sigstore / cosign
```

| Need | Common tool |
|---|---|
| Store app secrets safely | Kubernetes Secrets are only base64-encoded by default. Use an external manager (HashiCorp Vault, or a cloud one such as AWS Secrets Manager) together with the **External Secrets Operator** or the CSI Secrets Store driver. |
| Encrypt Secrets in etcd | The API server's `EncryptionConfiguration`, ideally with a KMS provider so the master key is not on disk. |
| Issue and renew TLS certificates | **cert-manager** (CNCF). |
| Give each workload an identity for mTLS | **SPIFFE/SPIRE** (CNCF graduated), or the mesh's built-in CA. |
| Sign container images | cosign (Sigstore). |

**What it is used for in your project:**
- The Postgres password that CloudNativePG creates and the Rust service reads should not be in Git or in plain manifests.
- HTTPS on your Gateway needs a certificate that renews automatically.
- mTLS between A, B and C needs certificates issued and rotated with no manual work.
- If someone gets a copy of etcd or a backup, encrypted Secrets stay unreadable.

**Where to start in the lab:**
1. Use Kubernetes Secrets for the DB credentials (CloudNativePG generates them) and keep them out of Git.
2. Add cert-manager when you add HTTPS to the Gateway.
3. Let the mesh issue the mTLS certificates for you.
4. Later, try Vault with External Secrets, and etcd encryption at rest.

## How they relate

Observability watches what the system does, and key management controls who is allowed to do it. They meet in places like audit logs (who read which Secret) and certificate expiry alerts (Prometheus warning before a cert runs out).

## Suggested order for your project

1. App working: Gateway, A, B, C, Postgres.
2. Hubble on, then Prometheus and Grafana (observability basics).
3. NetworkPolicy and the mesh (identity and mTLS).
4. cert-manager for HTTPS.
5. Tracing with OpenTelemetry, then external secrets and etcd encryption.

Do you want me to write the Helm values for Hubble, Prometheus and Grafana first, or the cert-manager and Gateway TLS setup?

Quick status: the SVG is built and checked, and I'm sending it now. After that comes the ASCII version, a table of which protocols run where, and the issues I found in this architecture.

The SVG is in `k8s-lab-architecture.svg`. I rendered it and checked that it has no overlapping text. The ASCII version follows, then the protocols and the issues I found.

I assumed A = go-api, B = rust-svc, C = notify-svc, and that Cilium has replaced Flannel.

## ASCII diagram

```
                            Client (browser / curl)
                                        |
                                        |  HTTPS :443 (TLS)
                                        v
                  +-------------------------------------------+
                  | Cilium Gateway API (Envoy)                |
                  | LB IP 192.168.17.200 (LB-IPAM + L2)       |
                  | TLS certs: cert-manager                   |
                  +-------------------------------------------+
                                        |  HTTP :8080
 ======= VMware network 192.168.17.0/24 | Cilium VXLAN UDP 8472 | pods 10.244.0.0/16 =======
+------------------------+  +------------------------+  +------------------------+
| CONTROL PLANE          |  | WORKER 1 (data A)      |  | WORKER 2 (data B)      |
| 192.168.17.135 tainted |  | go-api (A)             |  | notify-svc (C, Go)     |
| kube-apiserver :6443   |  |  REST HTTP :8080       |  |  gRPC :50052           |
| etcd :2379             |  | Prometheus, Grafana    |  | rust-svc (B)           |
| scheduler              |  | Loki, Jaeger, OTel     |  |  gRPC :50051           |
| controller-manager     |  | Hubble relay + UI      |  | Postgres (CNPG)        |
| CoreDNS :53            |  | cert-manager           |  |  SQL :5432 over TLS    |
| Cilium operator        |  | CNPG operator          |  | PV (local-path disk)   |
|                        |  | local-path provisioner |  |                        |
|                        |  |                        |  |                        |
| Cilium agent (eBPF)    |  | Cilium agent (eBPF)    |  | Cilium agent (eBPF)    |
| kubelet, containerd    |  | kubelet, containerd    |  | kubelet, containerd    |
+------------------------+  +------------------------+  +------------------------+

 request  : client -> Gateway -> A --gRPC--> B --SQL/TLS--> Postgres
                                   \--gRPC--> C
 control  : kubelet / cilium-agent -> apiserver :6443 -> etcd :2379
 dns      : pod -> CoreDNS 10.96.0.10:53
 telemetry: /metrics scrape -> Prometheus; OTLP :4317 -> Jaeger; flows -> Hubble :4245
 secrets  : cert-manager (TLS), Secrets + etcd encryption, mesh mTLS identity
 policy   : CiliumNetworkPolicy default deny; mesh: mTLS, retries, timeouts
```

## Protocols by hop

| Hop | Protocol | Port |
|---|---|---|
| Client to Gateway | HTTPS (TLS, HTTP/1.1 or HTTP/2) | 443 |
| Gateway to A | HTTP/1.1 (add TLS later) | 8080 |
| A to B, A to C | gRPC over HTTP/2 (mTLS from the mesh) | 50051, 50052 |
| B to Postgres | PostgreSQL wire protocol over TLS | 5432 |
| kubectl, kubelet, agents to API server | HTTPS | 6443 |
| API server to etcd | gRPC over TLS | 2379 (peers 2380) |
| API server to kubelet | HTTPS | 10250 |
| Pod to CoreDNS | DNS over UDP and TCP | 53 |
| Pod traffic between nodes | VXLAN | UDP 8472 |
| Cilium health, Hubble | TCP | 4240, 4244/4245 |
| Metrics and traces | HTTP `/metrics` scrape, OTLP gRPC or HTTP | 4317, 4318 |

## Issues with the current architecture

**Fix before building**

1. **Cilium state is unconfirmed.** Your last `kubectl describe node` output still showed Flannel annotations. Check that Flannel is gone, that kube-proxy replacement is on (Gateway API needs it), and that the Gateway API CRD version matches your Cilium release. Also check Cilium's compatibility notes for Kubernetes 1.34 and your kernel 7.0.
2. **VMware network mode.** The Gateway's L2-announced IP is only reachable by clients on the same L2 segment, so use bridged networking, not NAT. Give every VM a static or reserved IP, pick the LB IP outside the DHCP range, and allow UDP 8472, TCP 4240, 6443 and 10250 between the VMs.
3. **Control-plane taint.** It is removed today. Re-add it once the workers join, or app pods keep landing on the control plane.
4. **Worker 2 is a weak point.** B, C and Postgres, plus its local-disk volume, all sit on one node. If that node dies, you lose the database and two services. Set up CloudNativePG backups to S3-compatible storage, move C to worker 1, and later run 3 Postgres instances with replicated storage.
5. **One control-plane node, one etcd member.** This is fine for a lab, but take regular etcd snapshots.

**Should fix**

6. **The observability stack is heavy.** Prometheus, Grafana, Loki, Jaeger and OTel together need a lot of RAM on worker 1. Start with Hubble, Prometheus and Grafana, and add the rest later.
7. **Run one mesh only.** Check the maturity of Cilium's mTLS features for your version in its docs. If you want a fuller mesh, try Istio ambient instead of Cilium's, not alongside it.
8. **Parts of the path are plaintext.** Gateway to A is plain HTTP, and A to B and C stay plain gRPC until the mesh enables mTLS. Turn on database TLS too.
9. **A depends on C synchronously.** Give the call a short timeout and a fallback so a C outage doesn't fail A's requests, or switch to async messaging with NATS later.
10. **Long-lived gRPC connections stick to one replica.** Use mesh load balancing or client-side balancing, or you won't see traffic spread across pods.
11. **Secrets are not encrypted in etcd by default.** Enable encryption at rest and keep Secrets out of Git.
12. **There is no image registry.** You have to import images into each node's containerd by hand. A small in-cluster registry or GHCR removes that step.
13. **Resource requests, limits and health probes are missing.** Add them to every Deployment before the observability stack competes for RAM.
14. **MTU.** VXLAN adds about 50 bytes of overhead. Cilium usually detects this, but check path MTU if large requests stall.

A good order from here: confirm item 1, then 2 and 3, then build A, B and Postgres, and add C, observability and the mesh afterwards.

Trace one request hop by hop and capture at several points along its path. Compare what you see at each point to find where a packet disappears or changes. Cilium adds two helpers: **Hubble** (flow-level view, no root) and **eBPF-aware tools** (`cilium monitor`, `pwru`).

## The path to trace

Use cross-node A to B (gRPC :50051) as the example:

```
 A pod eth0 -> lxcAAAA (W1) -> [Cilium eBPF] -> cilium_vxlan -> ens33 (W1)
      ==== UDP 8472 over VMware network ====
 ens33 (W2) -> cilium_vxlan -> [Cilium eBPF] -> lxcBBBB (W2) -> B pod eth0
```

Two behaviours surprise people:
- **With kube-proxy replacement, you will not see the ClusterIP on the wire.** Cilium rewrites the Service address to a pod IP when the app connects, so `tcpdump` shows `10.244.x.x`, not `10.96.x.x`. Use `cilium-dbg service list` to see the mapping.
- **Gateway TLS ends at Envoy.** Before Envoy you see encrypted traffic, and after it plain HTTP. With node-to-node encryption enabled (WireGuard), `ens33` shows UDP 51871 instead of 8472, so capture inside the tunnel on `cilium_vxlan` instead.

## Step 1: Hubble, the first stop

Hubble records every flow with a verdict, so start here:

```bash
cilium hubble port-forward &            # once; needs Hubble Relay enabled
hubble status

hubble observe --pod demo/go-api --follow
hubble observe --from-pod demo/go-api --to-pod demo/rust-svc
hubble observe --verdict DROPPED --follow       # drops and the reason
hubble observe --protocol dns --pod demo/go-api # CoreDNS lookups
hubble observe --type trace:to-network          # packets leaving a node
```

Read the output as `source -> destination | type | verdict`. Verdicts `FORWARDED` and `DROPPED` (with a reason such as "Policy denied") tell you quickly whether policy or the network is at fault. HTTP and gRPC details need L7 visibility turned on, which comes with an L7 policy or the mesh features.

## Step 2: Cilium's own packet monitor

```bash
# pick the agent on the node you care about
kubectl -n kube-system get pods -l k8s-app=cilium -o wide
kubectl -n kube-system exec <cilium-pod> -- cilium-dbg monitor -t drop
kubectl -n kube-system exec <cilium-pod> -- cilium-dbg monitor --related-to <endpoint-id>
```

Get the endpoint ID of a pod with `cilium-dbg endpoint list`. In older Cilium versions the command is `cilium` instead of `cilium-dbg`.

## Step 3: tcpdump at each hop

Capture the same flow at every point and see where it stops:

| Where | Command | What you learn |
|---|---|---|
| Inside the pod | `kubectl debug -it <pod> --image=nicolaka/netshoot --target=<container>` then `tcpdump -ni eth0 port 50051` | What the app sends and receives |
| Pod's veth on the node | `sudo tcpdump -ni lxcXXXX port 50051` | Packets entering or leaving Cilium |
| VXLAN device | `sudo tcpdump -ni cilium_vxlan port 50051` | The inner packet with pod IPs, before or after encapsulation |
| Node NIC | `sudo tcpdump -ni ens33 udp port 8472` | The wrapped packet on the VMware network |
| Peer node, same points | repeat on worker 2 | Whether it arrived, and where it went missing |

Find a pod's `lxc` interface:
```bash
kubectl exec <pod> -- cat /sys/class/net/eth0/iflink     # prints N
ip -o link | grep "^N:"                                    # on that node
```
You can also run `tcpdump` in the pod's network namespace without a debug container: `sudo nsenter -t $(crictl inspect --output go-template --template '{{.info.pid}}' <container-id>) -n tcpdump -ni eth0`.

Save to a file with `-w trace.pcap` and open it in Wireshark. Wireshark expects VXLAN on port 4789, so use **Analyze, Decode As, UDP port 8472, VXLAN** to see the inner packets.

Match a packet across capture points by TCP sequence number, or use `-vv` and the source and destination ports.

## Step 4: Check the state Cilium keeps

When packets vanish, look at the tables the eBPF programs use:

```bash
kubectl -n kube-system exec <cilium-pod> -- cilium-dbg service list        # Service -> pod IPs
kubectl -n kube-system exec <cilium-pod> -- cilium-dbg bpf lb list
kubectl -n kube-system exec <cilium-pod> -- cilium-dbg bpf ct list global  # connection tracking
kubectl -n kube-system exec <cilium-pod> -- cilium-dbg bpf tunnel list     # VXLAN peers
kubectl -n kube-system exec <cilium-pod> -- cilium-dbg bpf ipcache list    # IP -> identity
kubectl -n kube-system exec <cilium-pod> -- cilium-dbg endpoint list       # policy enforcement per pod
cilium connectivity test                                                   # built-in end-to-end test
```

## Step 5: Find kernel-level drops with pwru

If Hubble and `tcpdump` disagree (the packet reaches `lxc` but never arrives), trace the kernel path:

```bash
sudo pwru 'host 10.244.1.15 and tcp port 50051'
```
It prints each kernel function the packet passes through, ending with the drop function. It needs a kernel with BTF and root access, and is a separate tool to install from its GitHub page.

## Where to look by symptom

| Symptom | Check first |
|---|---|
| Client cannot reach the Gateway IP | `arping` from the client, `kubectl get gateway`, `cilium-dbg status` for L2 announcements, VMware network mode |
| Gateway works, A is not reached | `hubble observe --to-pod demo/go-api`, HTTPRoute status, `cilium-envoy` logs |
| A to B fails only cross-node | `tcpdump` on `ens33` for UDP 8472 on both nodes, VMware firewall, MTU, `bpf tunnel list` |
| Verdict `DROPPED` with "Policy denied" | `kubectl get cnp -A`, `cilium-dbg endpoint list` |
| Name lookup fails | `hubble observe --protocol dns`, CoreDNS logs (add the `log` plugin to the Corefile) |
| Large requests hang, small ones work | MTU: compare `ip link` MTU on `cilium_vxlan` and `ens33` (VXLAN needs ~50 bytes spare) |

## A first exercise

1. Run `hubble observe --follow` in one terminal.
2. In another, `curl` the Gateway IP.
3. Watch the flows appear in order: Gateway, A, B, then Postgres.
4. Repeat with `tcpdump` on `lxc`, `cilium_vxlan` and `ens33`, once A and B are on different nodes.

You can only see the VXLAN step (the wrapped UDP 8472 packets on `ens33`) after you add the second worker. Until then, every flow stays on one node.

I can write a small script that finds a pod's `lxc` interface and starts `tcpdump` at all four points at once, if you want that.

Yes. Wireshark works well for this setup. You capture on the VMs with `tcpdump`, then analyze the `.pcap` files in Wireshark on your own machine, or stream the capture live.

## 1. Capture on the VMs

Capture at several hops, as in the earlier trace (use the exact pod IPs and `lxc` names from your cluster):

```bash
# Node NIC: the wrapped packets on the VMware network
sudo tcpdump -ni ens33 -s0 udp port 8472 -w /tmp/w1-ens33.pcap

# VXLAN device: the inner packets with pod IPs
sudo tcpdump -ni cilium_vxlan -s0 'host 10.244.1.15 and tcp port 50051' -w /tmp/w1-vxlan.pcap

# A pod's veth
sudo tcpdump -ni lxcXXXX -s0 -w /tmp/w1-lxc.pcap
```

Use specific interfaces, not `-i any`. With `any`, the same packet appears several times (once per interface) and the pcap becomes confusing.

Stop with Ctrl-C, then copy the files over:
```bash
scp iamcloud@192.168.17.135:/tmp/*.pcap .
```

### Live capture without copying files

```bash
ssh iamcloud@192.168.17.135 "sudo tcpdump -U -s0 -ni ens33 -w - udp port 8472" | wireshark -k -i -
```
This needs passwordless `sudo` for `tcpdump` on the VM. Wireshark also has a built-in SSH capture option (`sshdump`) that does the same from its interface list.

If your Ubuntu VM has a desktop, you can also run Wireshark directly on it. Add yourself to the `wireshark` group so you don't need root.

## 2. Teach Wireshark about the tunnel

Wireshark decodes VXLAN on UDP 4789 by default, but Cilium uses **UDP 8472**. In Wireshark: **Analyze, Decode As, UDP port 8472, VXLAN**. After that, a packet on `ens33` shows two layers:

- **Outer:** node IPs (`192.168.17.x`), the carrier.
- **Inner:** pod IPs (`10.244.x.x`), the real traffic between A and B.

Cilium also puts the sender's security identity into the VXLAN VNI field, so the `vxlan.vni` value tells you which Cilium identity sent the packet.

## 3. Useful display filters

| Goal | Filter |
|---|---|
| Only the tunnel traffic | `udp.port == 8472` or `vxlan` |
| One pod's traffic | `ip.addr == 10.244.1.15` |
| The A to B gRPC flow | `tcp.port == 50051` |
| DNS lookups | `dns` |
| Postgres traffic | `tcp.port == 5432` or `pgsql` |
| Retransmits and resets | `tcp.analysis.retransmission \|\| tcp.flags.reset == 1` |
| ICMP errors (fragmentation, unreachable) | `icmp.type == 3` |
| Slow handshakes | `tcp.flags.syn == 1 && tcp.flags.ack == 0` |

Handy views: **Statistics, Conversations** (who talks to whom), **Statistics, I/O Graphs** (spikes and gaps), **Analyze, Follow, TCP Stream**, and **Statistics, Flow Graph** for the packet sequence.

## 4. What Wireshark can and cannot read

- **Plain gRPC on port 50051:** Wireshark doesn't recognize it automatically. Use **Decode As, TCP port 50051, HTTP2** and you can see the gRPC calls and headers. This works only before mTLS is enabled.
- **TLS traffic** (Gateway HTTPS, Postgres with TLS, mesh mTLS): the contents are encrypted. Wireshark shows only handshake details such as the TLS version and certificate. To decrypt, the Go or Rust app has to write TLS session keys to a file (`KeyLogWriter` in Go's `tls.Config`, a key-log option in `rustls`), then point Wireshark at it in **Preferences, Protocols, TLS, (Pre)-Master-Secret log filename**. Do this only in the lab.
- **Node-to-node encryption:** if you turn on Cilium WireGuard, `ens33` shows UDP 51871 that Wireshark can't read. Capture on `cilium_vxlan` or `lxc` instead, where the packet is not yet encrypted.
- **Service IPs:** with kube-proxy replacement, you will not see `10.96.x.x` on the wire. You see the pod IP, because Cilium translates the address in the socket layer.

## 5. Comparing captures from several points

1. Make a request while all captures run.
2. Open the files side by side.
3. Match the same packet using the TCP sequence number or the source port.
4. Find the last hop where it appears. The next hop is where it was dropped or changed.

Keep VM clocks synced (`chrony`), because timestamps across VMs are otherwise unreliable.

## Wireshark or Hubble?

| Use | When |
|---|---|
| **Hubble** | First look: verdicts, policy drops, DNS, who talked to whom. No capture files. |
| **Wireshark** | Packet-level detail: retransmits, MTU problems, handshakes, protocol errors, exact bytes. |
| **Kubeshark** | A Wireshark-like view of API and gRPC traffic inside Kubernetes, without writing captures by hand. |

Use Hubble to find the failing hop, then capture that hop and open it in Wireshark.

Capturing across two nodes only becomes useful once worker 2 exists. Until then, practice with one node: capture on `lxc` and `cilium_vxlan` while A calls B and you'll see the inner gRPC flow.

If you'd like, I can write a script that finds the `lxc` interface for a given pod and captures on the pod, `cilium_vxlan` and `ens33` at once into three labeled pcap files.

Here are the protocols grouped by layer, with where each one shows up in your setup.

## Link and network layers (L2 and L3)

| Protocol | Where it appears |
|---|---|
| **Ethernet** | Between the VMs on the VMware network, and between a pod's veth and the node |
| **ARP** | Hosts find each other's MAC addresses on `192.168.17.0/24`. Cilium's L2 announcement answers ARP for the Gateway's LB IP (`192.168.17.200`). |
| **IPv4** | Node IPs (`192.168.17.x`), pod IPs (`10.244.x.x`), Service IPs (`10.96.x.x`) |
| **ICMP** | `ping`, plus "fragmentation needed" errors that matter for MTU problems with VXLAN |
| **DHCP** | How your VMs get IPs today. Replace it with static or reserved addresses for a cluster. |

## Tunnel and encryption (between nodes)

| Protocol | Where it appears |
|---|---|
| **VXLAN (UDP 8472)** | Cilium's default tunnel carrying pod traffic between nodes |
| **WireGuard (UDP 51871)** | Only if you enable Cilium's node-to-node encryption |

## Transport layer (L4)

| Protocol | Where it appears |
|---|---|
| **TCP** | Nearly everything: HTTPS, gRPC, Postgres, the API server, etcd |
| **UDP** | DNS lookups, VXLAN, WireGuard |

## Security layer

| Protocol | Where it appears |
|---|---|
| **TLS 1.2 / 1.3** | Client to Gateway (HTTPS), API server, etcd, Postgres connections |
| **mTLS** | Service-to-service identity between A, B and C once the mesh is on |

## Application layer (L7)

| Protocol | Where it appears |
|---|---|
| **HTTP/1.1 and HTTP/2** | Client to Gateway, Gateway to go-api (A) |
| **gRPC** (over HTTP/2) | A to B, A to C, API server to etcd, Hubble, OTLP traces |
| **REST over HTTP** | Your Go API's external interface, and the Kubernetes API itself |
| **PostgreSQL wire protocol** | Rust service (B) to Postgres, port 5432 |
| **DNS** | Pods asking CoreDNS (UDP and TCP 53) to resolve names like `rust-svc.demo.svc.cluster.local` |
| **Prometheus scrape** (HTTP `/metrics`) | Prometheus pulling metrics from pods and nodes |
| **OTLP** (gRPC or HTTP) | Apps sending traces and metrics to the OpenTelemetry Collector |
| **SSH** | You to the VMs, and remote `tcpdump` capture |
| **NTP** | Keeping VM clocks aligned (`chrony`), which matters for certificates and for comparing captures |

## How they stack for one request

```
 Client -> Gateway     Ethernet / IPv4 / TCP / TLS / HTTP(1.1 or 2)
 Gateway -> A          IPv4 / TCP / HTTP/1.1
 A -> B (other node)   gRPC / HTTP/2 / TCP / IPv4 (pod IPs)
                        wrapped in: VXLAN / UDP 8472 / IPv4 (node IPs) / Ethernet
 B -> Postgres         PostgreSQL protocol / TLS / TCP / IPv4
 any pod -> name       DNS / UDP 53
```

## Protocols that you do not use here

- **BGP.** Cilium can use it to advertise routes, but your lab uses L2 announcements. In real data centers BGP is common.
- **Geneve.** An alternative tunnel format to VXLAN. Cilium supports it, but VXLAN is the default.
- **IPv6.** Not enabled unless you turned on dual-stack.
- **HTTP/3 (QUIC).** Not used in this stack by default.

I can map these to the exact capture filters and Wireshark decoders for each one if you want to look at them one by one.

Measure each layer on its own first, then the whole request path. That way, when the numbers are bad, you know which layer caused it. Always take a baseline before you change anything (enable the mesh, WireGuard, NetworkPolicy).

## What to measure

| Metric | Meaning | Why it matters |
|---|---|---|
| **Latency** (p50, p95, p99) | How long a request takes | Averages hide slow outliers, so look at percentiles |
| **Throughput** | Requests per second, or Gbit/s | Capacity |
| **Error rate** | Failed or timed-out requests | Failures under load show up here first |
| **Saturation** | CPU, memory, disk, network use | Shows what runs out first |

## 1. VM and node health (VMware)

```bash
kubectl top nodes
kubectl top pods -A --sort-by=cpu
```
This needs metrics-server installed. On the VM:
```bash
htop              # CPU, memory
vmstat 1          # run queue, swap (should be 0)
iostat -x 1       # disk latency, matters for Postgres
```
Check the VMware settings too: CPU and RAM reservation, a paravirtual NIC (`vmxnet3`, not `e1000`), and avoid memory ballooning. Overcommitted VMs cause confusing latency spikes.

## 2. Raw network between pods

Compare same-node with cross-node, since the second path adds VXLAN:

```bash
kubectl create namespace perf
kubectl -n perf run iperf-server --image=networkstatic/iperf3 -- -s
kubectl -n perf get pod iperf-server -o wide                 # note its pod IP
kubectl -n perf run iperf-client --rm -it --restart=Never --image=networkstatic/iperf3 -- -c <server-pod-ip> -t 20 -P 4
```
To force the node, add `--overrides` with a `nodeName`, or use `nodeSelector` in a manifest. Use `-u` for UDP and `-R` for the reverse direction.

Latency between pods: `ping` and `qperf`, or `netperf` (`TCP_RR` measures request and response latency).

Cilium's CLI also has a built-in network performance test (`cilium connectivity perf`). Check `cilium connectivity perf --help` for your version.

On one machine, compare these numbers:
- Pod to pod, same node.
- Pod to pod, across nodes (VXLAN).
- VM to VM directly (the physical ceiling).
- With and without WireGuard or the mesh enabled.

A large gap between cross-node and VM-to-VM points at the tunnel, MTU, or CPU on the VM.

## 3. The Gateway and Go API (HTTP)

Run a load generator from inside the cluster (to measure the app) and from outside (to include the Gateway):

```bash
# simple and quick
hey -z 30s -c 50 http://192.168.17.200/api/health
# or
wrk -t4 -c100 -d30s --latency http://192.168.17.200/api/health
```
For realistic scenarios with ramp-up and pass/fail thresholds, use **k6** (a CNCF-adjacent Grafana project, scripts in JavaScript). **Fortio** (from the Istio project) works for both HTTP and gRPC.

Raise load step by step (10, 50, 100, 200 concurrent) and note where latency climbs. That knee in the curve is your capacity.

## 4. gRPC between A, B and C

```bash
ghz --insecure --proto service.proto --call svc.Service/Method \
    -d '{"id":1}' -c 50 -z 30s rust-svc.demo.svc.cluster.local:50051
```
Run it from a pod in the cluster. Check these things:
- Whether calls spread across all replicas of B (long-lived connections can pin to one pod).
- p99 latency with and without the mesh.
- Behavior when you kill one pod during the test.

## 5. Postgres

```bash
kubectl -n demo exec -it pg-1 -- pgbench -i -s 10 app          # initialise test data
kubectl -n demo exec -it pg-1 -- pgbench -c 20 -j 4 -T 60 app  # 20 clients, 60 seconds
```
Look at transactions per second and latency, and watch `iostat` on the node. With local-path storage, disk speed on that VM often limits Postgres more than CPU does. Compare with `fio` on the same disk. Also use `pg_stat_statements` to see slow queries.

## 6. See where the time goes during a test

| Tool | What it shows |
|---|---|
| **Grafana and Prometheus** | CPU, memory, request rates, error rates, per-pod use while the load runs. Useful dashboards: node-exporter, Kubernetes compute resources, Cilium, Hubble. |
| **Hubble metrics** | HTTP and gRPC rates and latencies per service pair, drops, DNS errors (needs the relevant metrics enabled) |
| **Jaeger or Tempo traces** | Which hop is slow for a single request: A, B, C or the database |
| **`cilium-dbg metrics list`** | Datapath counters, drops, map pressure |
| **Go `pprof` and Rust `flamegraph`** | Where CPU goes inside your own code |

The easiest way to find a bottleneck: run the load test, then open Grafana and see which resource hits its limit first.

## 7. Cluster-level checks

- **DNS:** `dnsperf` against CoreDNS, and watch CoreDNS CPU and latency. Poor DNS performance is a common hidden cause of slow requests.
- **Pod start time:** `kubectl rollout restart` and time how long pods take to become Ready.
- **API server:** `kubectl get --raw /metrics | grep apiserver_request_duration`. For stress tests, `kube-burner` exists, though your lab won't need it.
- **etcd:** `etcdctl check perf` (needs the etcd client and certs). Slow disks hurt etcd the most.

## 8. Method that works

1. Record the baseline: one node, no mesh, no encryption, no NetworkPolicy.
2. Change one thing at a time (add the second node, then NetworkPolicy, then mesh mTLS, then WireGuard) and rerun the same tests.
3. Keep the load generator off the node being tested, or you measure your own test tool.
4. Run each test long enough (30 to 60 seconds) and repeat it 3 times.
5. Put the results in a table: test, setting, throughput, p50, p95, p99, errors.

## Limits of a VMware lab

- The numbers show how your stack behaves and how settings compare. They are not production capacity numbers.
- Results depend on the host machine's CPU and disk, and on other VMs competing for them.
- Cross-node numbers mean little until worker 2 exists, since all traffic stays on one node today.

If you'd like, I can write a k6 script and a test plan for your Gateway to go-api to rust-svc to Postgres path, with a results table to fill in.

Use the second laptop as an **external load generator**. It plays the role of real clients, so the test includes the whole path: network, Gateway, go-api, rust-svc and Postgres. You watch the cluster side while the laptop sends the traffic.

## 1. Connect the laptop to the cluster

```
 Laptop (k6 / wrk / hey)  --->  192.168.17.200 (Gateway LB IP)  --->  your cluster
      [load generator]            same LAN as the VMs
```

- **Network:** the laptop must reach `192.168.17.x`. This works if VMware uses **bridged** networking and both machines are on the same router. In NAT mode the laptop cannot reach the VMs, so switch to bridged, or forward a port as a workaround.
- **Use Ethernet if you can.** Wi-Fi adds random latency that looks like a cluster problem.
- **Check reachability first:**
```bash
ping 192.168.17.135                      # the VM
curl -v http://192.168.17.200/healthz    # the Gateway (use your own path)
```
If the Gateway IP doesn't answer but the VM does, it's usually the L2 announcement, a firewall, or the VMware network mode, not the app.

## 2. Install a tool on the laptop

Pick **k6** to start, since it gives pass/fail thresholds and clear percentile output:

```bash
# Ubuntu/Debian: see k6.io docs for the current install steps
# macOS:   brew install k6
# Windows: winget install k6
```
Quick alternatives: `hey` or `wrk` (`hey -z 30s -c 50 http://192.168.17.200/api/health`).

## 3. A first k6 script

Save as `test.js`:

```javascript
import http from 'k6/http';
import { check, sleep } from 'k6';

export const options = {
  stages: [
    { duration: '30s', target: 10 },   // warm up
    { duration: '1m',  target: 50 },   // normal load
    { duration: '1m',  target: 100 },  // heavier
    { duration: '30s', target: 0 },    // ramp down
  ],
  thresholds: {
    http_req_failed:   ['rate<0.01'],   // under 1% errors
    http_req_duration: ['p(95)<500'],   // 95% under 500 ms
  },
};

const BASE = 'http://192.168.17.200';

export default function () {
  const res = http.get(`${BASE}/api/items`);     // use your real endpoint
  check(res, { 'status is 200': (r) => r.status === 200 });
  sleep(1);
}
```
Run it:
```bash
k6 run test.js
```
Read these lines in the output: `http_req_duration` (avg, p90, p95, max), `http_req_failed`, `http_reqs` (requests per second), and whether the thresholds passed.

## 4. Test each part of the path separately

Create endpoints that exercise one layer at a time, so you can see where latency is added:

| Test | Endpoint does | Shows the cost of |
|---|---|---|
| 1 | Returns a fixed string in go-api | Laptop, network, Gateway, go-api only |
| 2 | go-api calls rust-svc, which returns a constant | Plus the gRPC hop (and VXLAN once on separate nodes) |
| 3 | rust-svc reads from Postgres | Plus the database |
| 4 | Full flow including notify-svc (C) | The whole chain |

The difference in p95 between tests 1, 2, 3 and 4 is the cost of each added hop.

## 5. Types of test to run

| Type | What to do | What you learn |
|---|---|---|
| **Smoke** | 1 to 2 users for 30 s | The test script and the path work |
| **Load** | Normal expected load for 5 to 10 min | Typical latency and resource use |
| **Stress** | Keep raising users until errors appear | The breaking point and what fails first |
| **Spike** | Jump suddenly from 10 to 200 users | How it handles bursts and recovers |
| **Soak** | Moderate load for 1 to 2 hours | Memory leaks, slow degradation |

Start with smoke, then load, then stress. For the stress test, add stages that climb (100, 200, 400) until the thresholds fail.

## 6. Watch the cluster while the test runs

On the VM or through Grafana:

```bash
watch -n2 kubectl top pods -A --sort-by=cpu
kubectl top nodes
htop                                      # on the VM
hubble observe --verdict DROPPED --follow
kubectl get pods -A -w                    # restarts, OOMKills
```
In Grafana, watch CPU and memory per pod, request rate, error rate and Postgres connections. The component that reaches its limit first is your bottleneck. Typical culprits in a lab like this:

| What you see | Likely cause |
|---|---|
| CPU at 100% on one VM | Not enough vCPUs, or the observability stack competing |
| Latency climbs while CPU is low | Waiting on the database, a connection pool limit, or disk |
| Errors start at a steady request rate | A timeout, a pool limit, or pod resource limits |
| Only one B pod busy | gRPC connections pinned to one replica |
| Spikes at regular intervals | Garbage collection, scraping, or VMware host contention |

## 7. Keep the test valid

- **Check the laptop itself.** If its CPU is above ~70% during the test, the laptop is the bottleneck. Use a lighter tool, or lower the load.
- **Plug the laptop into power** and disable sleep.
- **Repeat each test 3 times** and compare. One run proves little.
- **Change one thing at a time.** Test the baseline first, then after adding the second node, then NetworkPolicy, then the mesh, then WireGuard.
- **Warm up first.** Caches and connection pools need time, so ignore the first 30 s.
- **Use realistic data.** An empty database makes everything look fast.
- **Keep the same VM size** between runs, and note the Cilium and app versions.
- **Close other heavy VMs and apps** on the host machine.

## 8. Record the results

| Date | Setup | Test | Users | Req/s | p50 | p95 | p99 | Errors | Bottleneck |
|---|---|---|---|---|---|---|---|---|---|
| | 1 node, no mesh | Gateway to go-api | 50 | | | | | | |
| | 1 node, no mesh | Full path | 50 | | | | | | |
| | 3 nodes, no mesh | Full path | 50 | | | | | | |
| | 3 nodes, mesh on | Full path | 50 | | | | | | |

Plotting p95 against users for each setup shows the effect of every change.

## Optional: send k6 results to Grafana

k6 can write its metrics into Prometheus (the `experimental-prometheus-rw` output), so test results appear next to your cluster metrics on one dashboard. It needs Prometheus configured to accept remote writes, so add it after the basic tests work. Check the k6 docs for the current flags.

## Order for you

1. Fix the network (bridged VMware) and confirm `curl` from the laptop works.
2. Run a smoke test against a trivial endpoint.
3. Build the baseline table with tests 1 to 4.
4. Run the stress test and find the first thing that breaks.
5. Add worker 2, then each new feature, and rerun.

I can write the k6 scripts for tests 1 to 4 (including a gRPC test with `k6/net/grpc`) and a matching Grafana dashboard checklist if you want.

Most real-world pain points are not about Kubernetes itself. They are about operating many moving parts for a long time with real users, real money and real attackers. Here are the common ones, grouped, with how they relate to your lab.

## 1. Cost

| Pain | What happens |
|---|---|
| **Over-provisioning** | Teams request far more CPU and memory than pods use, and pay for idle nodes. |
| **Surprise bills** | Cross-zone traffic, NAT gateway charges, load balancers, and logs and metrics storage grow quietly. |
| **Observability cost** | Metrics with many label values, and logs kept at full volume, can cost more than the app. |
| **Orphaned resources** | Old disks, load balancers, snapshots and test clusters that nobody deleted. |

What helps: resource requests tuned from real data, autoscaling, budget alerts, labels for cost ownership, log sampling and retention limits, and tools such as OpenCost.

## 2. Reliability and failure

- **Cascading failures.** One slow service (like C) causes timeouts and retries in A, which overloads B and the database. Retries without limits make outages worse.
- **Noisy neighbors.** One pod uses too much CPU, memory or disk and slows others on the node.
- **Single points of failure** that nobody noticed: one DNS setup, one database instance, one NAT gateway, one zone.
- **Stateful workloads.** Databases are hard in Kubernetes: storage that follows a pod, failover, backups, and restores that were never tested.
- **Bad deploys.** A faulty release is the most common cause of outages. Canary releases and quick rollbacks matter.
- **Limits and quotas.** Cloud account limits, IP address exhaustion in subnets, and API rate limits hit at the worst time.

What helps: timeouts, circuit breakers, PodDisruptionBudgets, multiple zones, tested restores, progressive delivery.

## 3. Security

- **Misconfiguration.** Open security groups, public buckets, overly broad RBAC, privileged containers and exposed dashboards are more common than clever attacks.
- **Secrets leaking** into Git, logs, images or environment dumps.
- **Supply chain.** Vulnerable or malicious base images and dependencies, unpinned versions, and unsigned images.
- **Flat networks.** Without NetworkPolicy, any compromised pod can reach everything.
- **Identity sprawl.** Long-lived credentials, shared accounts and forgotten service accounts.
- **Patching.** Nodes, kernels, Kubernetes versions and Cilium all need regular updates, and Kubernetes releases leave support quickly.

What helps: default-deny policy, least-privilege RBAC, workload identity, image scanning and signing, secrets managers, audit logs, regular patch cycles.

## 4. Complexity and skills

- **Too many tools.** A typical platform ends up with a CNI, mesh, Gateway, observability stack, GitOps, secrets, policy engine and more, each with its own upgrades and failure modes.
- **Hard debugging.** One request crosses many layers (Gateway, mesh, CNI, DNS, app, database), so finding the failing layer is slow without good tracing.
- **YAML sprawl and configuration drift** between environments.
- **Skills gap.** Few people understand networking, Linux, Kubernetes and the application together.
- **Version compatibility.** Kubernetes, Cilium, Gateway API CRDs, operators and kernels all have support matrices.

What helps: keep the platform small, prefer managed services, infrastructure as code, GitOps, runbooks and clear ownership.

## 5. Networking (relevant to your lab)

- **IP address planning.** Overlapping CIDRs between pods, services, VPCs and on-premises networks are painful to fix later.
- **DNS problems.** Slow or failing lookups are a frequent hidden cause of latency and errors.
- **MTU and tunnel overhead** causing stalled large requests.
- **Load balancer and ingress behaviour:** timeouts, idle connection limits, uneven gRPC balancing.
- **Cross-zone and egress traffic** that is both slow and expensive.
- **Debugging policy drops** when a mesh and NetworkPolicy both apply.

## 6. Data and state

- **Backups that were never restored** and fail when needed.
- **Schema migrations** during rolling deploys, when old and new versions run together.
- **Data gravity and latency.** Services far from their database are slow.
- **Compliance.** Rules about where data is stored, how long, and who can access it.

## 7. Operations and process

- **Alert fatigue.** Too many noisy alerts, so real ones get ignored.
- **Missing runbooks and unclear on-call ownership.**
- **Upgrades.** Postponed upgrades become risky jumps across many versions.
- **Multi-environment drift** between dev, staging and production.
- **Vendor lock-in** to cloud-specific services and APIs.

## How this maps to your lab

| Real-world pain | Where you can practice it |
|---|---|
| Cascading failure | Kill C's pod during a k6 test and watch whether A survives |
| Database fragility | Delete Postgres' node or pod and test a backup restore |
| Flat network | Try to call B from a random pod, then add default-deny |
| Observability gaps | Break something on purpose and try to find it using Hubble and traces |
| Upgrades | Upgrade Cilium or Kubernetes by one version on the lab |
| DNS | Scale CoreDNS to zero and see what breaks |
| Resource contention | Run a CPU hog next to the DB and watch latency |
| Cost and sizing | Use `kubectl top` against your requests and limits |

Breaking things on purpose (chaos testing) is a valuable exercise. Tools such as Chaos Mesh and LitmusChaos (both CNCF projects) automate it, but `kubectl delete pod` and `kubectl drain` are enough to start.

I can turn this into a failure-drill checklist for your lab, with the exact command for each experiment and what you should observe.

Treat it as a hunt with three steps: **confirm** packets are lost, **locate** the hop where they vanish, then **identify the reason** and fix it. Drops come from only a few places, so a checklist works well.

## Step 1: Confirm and measure the loss

```bash
# from inside a pod, to the target pod IP or Service
kubectl exec -it <pod> -- ping -c 200 -i 0.2 <target-ip>     # % loss
kubectl exec -it <pod> -- mtr -rwc 100 <target-ip>            # per-hop loss (netshoot image)
iperf3 -c <ip> -u -b 100M                                     # UDP loss under load
```
TCP hides loss as retransmits, so look at those:
```bash
ss -ti dst <ip>                       # retrans counts per connection
nstat -az | grep -iE "retrans|drop"   # TCP retransmits, listen drops
```
Also note the pattern: always, only large packets, only under load, only cross-node, or only for one pod pair. The pattern points to the cause.

## Step 2: Ask Cilium and Hubble first

Hubble records drops with a reason, so check it before anything else:

```bash
hubble observe --verdict DROPPED --follow
hubble observe --verdict DROPPED --from-pod demo/go-api
hubble observe --verdict DROPPED -o json | jq '.flow.drop_reason_desc'

kubectl -n kube-system exec <cilium-pod> -- cilium-dbg monitor -t drop
kubectl -n kube-system exec <cilium-pod> -- cilium-dbg metrics list | grep -i drop
```
The reason names a cause, for example "Policy denied", "Unsupported L3 protocol", "CT: Map insertion failed", "Invalid source mac" or "Stale or unroutable IP". Metrics are also available in Prometheus (`cilium_drop_count_total` by reason), so graph them to see when drops start.

## Step 3: Match the reason to a fix

| Drop reason or symptom | Likely cause | Fix |
|---|---|---|
| **Policy denied** | A NetworkPolicy blocks the flow (ingress on the target or egress on the source) | `kubectl get cnp,netpol -A`; check selectors and ports; remember DNS egress to CoreDNS must be allowed. `cilium-dbg endpoint list` shows enforcement per pod. |
| **Policy denied only for new pods** | Identity not yet allocated, or labels changed | Check pod labels, restart the pod, view `cilium-dbg identity list` |
| **Large packets fail, small work** | MTU mismatch with VXLAN overhead (~50 bytes) | Compare `ip link` MTU on `ens33`, `cilium_vxlan`, `lxc*`. Test with `ping -M do -s 1400 <ip>` and step up. Set Cilium's MTU explicitly (Helm `MTU` value) or raise the VM NIC MTU. Look for ICMP type 3 code 4 in captures. |
| **CT: Map insertion failed / map full** | Connection-tracking table exhausted under load | `cilium-dbg bpf ct list global \| wc -l`; raise `bpf-ct-global-tcp-max` and related map sizes via Helm; fix connection leaks in the app |
| **Cross-node only** | UDP 8472 blocked, VMware firewall, wrong routing, or tunnel peer missing | `tcpdump -ni ens33 udp port 8472` on both nodes; `cilium-dbg bpf tunnel list`; `cilium-dbg status` for node connectivity; `cilium connectivity test` |
| **Drops in the NIC or driver** | Ring buffer or queue overflow, VMware NIC settings | `ip -s link show ens33` (look at `dropped`, `overrun`), `ethtool -S ens33 \| grep -i drop`, `ethtool -g ens33`; use `vmxnet3`, raise ring size |
| **Kernel queue drops** | Softirq backlog full under load | `cat /proc/net/softnet_stat` (second column is drops), raise `net.core.netdev_max_backlog`, check CPU saturation |
| **Socket buffer or listen queue** | The app is too slow to accept or read | `ss -ltn` (Recv-Q on listeners), `nstat -az TcpExtListenDrops`; raise backlog, `net.core.somaxconn`; fix the slow app |
| **UDP drops (DNS)** | Receive buffer full, conntrack race | `nstat -az UdpInErrors UdpRcvbufErrors`; CoreDNS scaling, NodeLocal DNSCache, check `ndots` setting |
| **Random loss with high CPU** | CPU starvation on the VM, noisy neighbor, host overcommit | `top`, `mpstat -P ALL 1`, check VMware CPU ready time, add vCPUs |
| **Drops after enabling mesh or encryption** | Extra overhead, MTU shrink, proxy limits | Re-check MTU, Envoy limits and timeouts |
| **Service VIP unreachable, pod IP works** | Service translation problem or no ready endpoints | `kubectl get endpointslices`, `cilium-dbg service list`, `cilium-dbg bpf lb list` |
| **Asymmetric traffic or rp_filter** | Reverse-path filtering drops replies | Check `sysctl net.ipv4.conf.all.rp_filter` and Cilium docs for its required setting |

## Step 4: Narrow it by capturing at each hop

When the reason isn't clear, follow the packet with captures at the same hops as before and find the last place it appears:

```
 pod eth0 -> lxc (node) -> cilium_vxlan -> ens33 ==VMware== ens33 -> cilium_vxlan -> lxc -> pod
```
```bash
sudo tcpdump -ni lxcXXXX  host <ip>
sudo tcpdump -ni cilium_vxlan host <ip>
sudo tcpdump -ni ens33 udp port 8472
```
- **Seen at hop N but not N+1:** the drop is between them (policy, eBPF, tunnel, NIC).
- **Seen at the destination NIC but not in the pod:** local policy, rp_filter, or an app or socket drop.
- **Seen only as retransmits:** loss in the middle, or an overloaded receiver.

For drops inside the kernel where nothing logs a reason, use **pwru**:
```bash
sudo pwru 'host 10.244.1.15 and tcp port 50051'
```
The last kernel function it prints (often `kfree_skb_reason`) names the exact drop reason. Alternatively `perf trace -e skb:kfree_skb` or `bpftrace` on the `skb:kfree_skb` tracepoint show the drop location. Both need root and a recent kernel, which your 7.0 kernel is.

## Step 5: Fix, then prove it

1. Change one thing.
2. Repeat the exact test from Step 1.
3. Confirm in Hubble that the verdicts are `FORWARDED` and in Prometheus that `cilium_drop_count_total` is flat.
4. Add a regression guard so it doesn't return silently.

## Make drops visible before users complain

- **Alert on drop counters.** In Prometheus: `rate(cilium_drop_count_total[5m]) > 0` grouped by `reason`. Policy drops after a deploy are especially useful to catch.
- **Enable Hubble metrics** (drop, tcp, dns, http) and put them on a Grafana dashboard.
- **Node-level counters** with node-exporter: `node_network_receive_drop_total`, `node_network_transmit_drop_total`, `node_netstat_Tcp_RetransSegs`.
- **Synthetic checks.** A probe pod that calls each service every few seconds (blackbox-exporter) shows loss between specific pairs.
- **Run `cilium connectivity test`** after every Cilium, kernel or policy change.

## Common root causes in a lab like yours

1. NetworkPolicy missing a DNS or Gateway allow rule, so traffic is dropped as "Policy denied".
2. MTU too small after VXLAN, so large gRPC responses stall.
3. VMware firewall or NAT mode blocking UDP 8472 or ARP for the Gateway IP.
4. CPU or RAM starvation on a VM running the observability stack.
5. Stale or missing Gateway or Service endpoints after pod restarts.

A good habit: when something fails, run `hubble observe --verdict DROPPED` first. About half the time, the reason it prints is the answer.

If you tell me the symptom (the pods involved, whether it is cross-node, and what Hubble shows), I can walk through which row of the table fits and the exact next command.

That's fine. You can learn this in small steps, and your cluster is already the hard part. Here is how containers and microservices work, then a first service you can build and run today.

## The ideas in plain words

| Term | What it is |
|---|---|
| **Microservice** | A small program that does one job and talks to other programs over the network (HTTP or gRPC). Your go-api is one. |
| **Container** | That program running in an isolated box, with its own files and network. |
| **Image** | The packaged, read-only template a container starts from: your program plus what it needs. |
| **Dockerfile** | A recipe file that tells Docker how to build an image. |
| **Pod** | Kubernetes' wrapper around one or more containers. |
| **Deployment** | A Kubernetes object that says "keep 2 copies of this image running." |
| **Service** | A stable name and IP in front of those pods. |

The flow is: **code, then Dockerfile, then image, then Deployment and Service, then running pods**.

## Step 1: A tiny Go service

On your VM (install Go if needed, and check `go version`):

```bash
mkdir -p ~/go-api && cd ~/go-api
go mod init go-api
```

Create `main.go`:

```go
package main

import (
	"fmt"
	"log"
	"net/http"
	"os"
)

func main() {
	http.HandleFunc("/healthz", func(w http.ResponseWriter, r *http.Request) {
		fmt.Fprintln(w, "ok")
	})
	http.HandleFunc("/hello", func(w http.ResponseWriter, r *http.Request) {
		host, _ := os.Hostname()
		fmt.Fprintf(w, "hello from go-api, pod=%s\n", host)
	})
	log.Println("listening on :8080")
	log.Fatal(http.ListenAndServe(":8080", nil))
}
```

Try it without any container first:
```bash
go run .
# in another terminal
curl localhost:8080/hello
```

## Step 2: Turn it into an image

Create `Dockerfile` (replace `1.24` with the version from `go version`):

```dockerfile
# Stage 1: build the program
FROM golang:1.24 AS build
WORKDIR /src
COPY go.mod main.go ./
RUN CGO_ENABLED=0 go build -o /go-api .

# Stage 2: tiny final image with only the binary
FROM gcr.io/distroless/static-debian12
COPY --from=build /go-api /go-api
EXPOSE 8080
USER nonroot
ENTRYPOINT ["/go-api"]
```

Build and run it:
```bash
docker build -t go-api:0.1 .
docker run --rm -p 8080:8080 go-api:0.1
curl localhost:8080/hello          # from another terminal
docker images go-api               # the image should be small
```

The two `FROM` lines are a multi-stage build. The big Go toolchain is used only to compile, and the final image holds just your binary, so it is small and has fewer security problems.

## Step 3: Run it in your cluster

Your cluster has no registry, so load the image into containerd on the node:
```bash
docker save go-api:0.1 | sudo ctr -n k8s.io images import -
sudo crictl images | grep go-api
```

Create `go-api.yaml`:
```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: go-api
  namespace: demo
spec:
  replicas: 2
  selector:
    matchLabels: {app: go-api}
  template:
    metadata:
      labels: {app: go-api}
    spec:
      containers:
      - name: go-api
        image: go-api:0.1
        imagePullPolicy: IfNotPresent
        ports:
        - containerPort: 8080
        readinessProbe:
          httpGet: {path: /healthz, port: 8080}
---
apiVersion: v1
kind: Service
metadata:
  name: go-api
  namespace: demo
spec:
  selector: {app: go-api}
  ports:
  - port: 80
    targetPort: 8080
```

Apply and test:
```bash
kubectl create namespace demo
kubectl apply -f go-api.yaml
kubectl -n demo get pods -o wide
kubectl -n demo port-forward svc/go-api 8080:80
curl localhost:8080/hello          # run a few times and watch the pod name change
```

If a pod shows `ImagePullBackOff`, the image is not on that node. Re-run the import on the node where the pod is scheduled.

## What you just learned

You now have used every piece of the stack: code, image, containerd, Kubernetes scheduling, a Service, and CoreDNS (the name `go-api.demo.svc.cluster.local` works from other pods). Every other microservice is the same pattern with different code.

## A learning path from here

1. **Containers:** run, stop and inspect (`docker ps`, `docker logs`, `docker exec -it`). Break the Dockerfile on purpose and read the errors.
2. **Second service:** make a second Go service, and have go-api call it by Service name using plain HTTP. That is service-to-service communication.
3. **Configuration:** pass settings through environment variables and a ConfigMap, and passwords through a Secret.
4. **Database:** deploy Postgres with CloudNativePG and read and write from the Go code.
5. **gRPC and Rust:** after HTTP feels comfortable, switch the internal calls to gRPC and write the Rust service.
6. **Gateway, observability, mesh:** add them one at a time on top of working services.

## Tips for learning

- Get something simple working first, then add one piece at a time.
- Read error messages fully. `kubectl describe pod` and `kubectl logs` explain most problems.
- Don't worry about Rust, gRPC or the mesh yet. They add nothing to the basics you just built.
- Commit your files to Git as you go, so you can go back when you break something.

To start, run `go version` and `docker --version` on your VM and tell me what they show. If Go isn't installed yet, I'll give you the install steps and then build the second service (C) with you the same way.

Kubernetes has no plain "stop" or "start". You tell it the state you want (for example, "run 0 copies"), and it makes that true. Here are the commands by area.

## 1. Docker containers (your local builds)

| Goal | Command |
|---|---|
| Start a new one | `docker run -d --name api -p 8080:8080 go-api:0.1` |
| List running (and all) | `docker ps` / `docker ps -a` |
| Stop (graceful, sends SIGTERM) | `docker stop api` |
| Start a stopped one again | `docker start api` |
| Restart | `docker restart api` |
| Kill (immediate, SIGKILL) | `docker kill api` |
| Remove the container | `docker rm api` (`docker rm -f api` stops and removes) |
| Logs | `docker logs -f api` |
| Shell inside | `docker exec -it api sh` (distroless images have no shell, so use a debug image) |
| Remove an image | `docker rmi go-api:0.1` |
| Clean up unused data | `docker system prune` (asks first; add `-a` for unused images) |

For "rollback" in Docker, run the older image tag, which is why you tag versions (`0.1`, `0.2`) and avoid `latest`.

## 2. Kubernetes workloads (Deployments)

| Goal | Command |
|---|---|
| **Stop** (keep the config) | `kubectl -n demo scale deploy/go-api --replicas=0` |
| **Start** again | `kubectl -n demo scale deploy/go-api --replicas=2` |
| **Restart** all pods gradually | `kubectl -n demo rollout restart deploy/go-api` |
| **Kill** one pod (it gets recreated) | `kubectl -n demo delete pod <pod-name>` |
| Force-kill a stuck pod | `kubectl -n demo delete pod <pod-name> --grace-period=0 --force` |
| **Delete** it completely | `kubectl delete -f go-api.yaml` or `kubectl -n demo delete deploy/go-api` |
| Update to a new image | `kubectl -n demo set image deploy/go-api go-api=go-api:0.2` |
| Apply file changes | `kubectl apply -f go-api.yaml` |
| Watch the rollout | `kubectl -n demo rollout status deploy/go-api` |
| Pause or resume a rollout | `kubectl -n demo rollout pause deploy/go-api` / `resume` |

Two things to know:
- **Deleting a pod is not stopping the app.** The Deployment sees a missing pod and starts a new one. To really stop it, scale to 0.
- **Graceful stop.** Kubernetes sends SIGTERM, waits 30 s (`terminationGracePeriodSeconds`), then SIGKILL. Your Go and Rust code should catch SIGTERM and finish current requests.

## 3. Roll back a bad release

```bash
kubectl -n demo rollout history deploy/go-api                  # list revisions
kubectl -n demo rollout undo deploy/go-api                     # back to previous
kubectl -n demo rollout undo deploy/go-api --to-revision=2     # a specific one
kubectl -n demo rollout status deploy/go-api                   # confirm
```
To make history readable, add a note after each change:
```bash
kubectl -n demo annotate deploy/go-api kubernetes.io/change-cause="v0.2: add /hello" --overwrite
```
Rollback works on the Deployment's pod template (image, env, probes). It does **not** undo changes to ConfigMaps, Secrets, database schemas or data, so plan those separately. The number of kept revisions is set by `revisionHistoryLimit` (default 10).

For tools installed with Helm, such as Cilium, the CloudNativePG operator or Prometheus:
```bash
helm -n kube-system history cilium
helm -n kube-system rollback cilium <revision>
```
Check `helm list -A` first to confirm the release exists. Take a snapshot of the VM before upgrading network components, since a bad CNI can cut off your access to the cluster.

## 4. Inspect before and after any change

```bash
kubectl -n demo get pods -o wide
kubectl -n demo describe pod <pod>            # events show why it fails
kubectl -n demo logs <pod> [-f] [--previous]  # --previous = the crashed container
kubectl -n demo get events --sort-by=.lastTimestamp
kubectl -n demo exec -it <pod> -- sh
kubectl -n demo get deploy,rs,pod,svc
```
Common pod states: `ImagePullBackOff` (image not on the node), `CrashLoopBackOff` (the app exits; read `logs --previous`), `Pending` (no node fits, or no storage), `Terminating` stuck (finalizers or a hung node).

## 5. Nodes (when you have workers)

| Goal | Command |
|---|---|
| Stop new pods landing on a node | `kubectl cordon <node>` |
| Move pods off for maintenance | `kubectl drain <node> --ignore-daemonsets --delete-emptydir-data` |
| Allow scheduling again | `kubectl uncordon <node>` |
| Remove a node | `kubectl drain <node> ...` then `kubectl delete node <node>` |

A drain respects PodDisruptionBudgets. On a single-node cluster, a drain would evict everything, including your apps, so avoid it there.

## 6. System services on a VM

```bash
sudo systemctl status kubelet containerd
sudo systemctl restart containerd        # then restart kubelet
sudo systemctl restart kubelet
sudo journalctl -u kubelet -f            # kubelet logs
sudo journalctl -u containerd -f
```
Control-plane parts (apiserver, etcd, scheduler) are static pods. Kubelet starts them from `/etc/kubernetes/manifests/`. Moving a file out of that directory stops that component, and moving it back starts it. Do that only when you know why, because stopping the apiserver means `kubectl` stops working.

## 7. Shut down and start the whole lab safely

- **Workers first, then control plane.** For a single node, just shut the VM down.
- **Before shutdown:** `sudo shutdown -h now` after taking a VMware snapshot if you want a restore point.
- **After boot:** kubelet and containerd start automatically (they are enabled services). Wait a minute, then run `kubectl get nodes` and `kubectl get pods -A`.
- **Swap must stay off** across reboots (the `/etc/fstab` entry removed), or kubelet fails to start.
- **If the VM's IP changes after reboot,** the cluster breaks, which is why you reserve static IPs.
- **Databases:** give Postgres time to stop cleanly. With CloudNativePG, check its docs for hibernation (there is a `kubectl cnpg` plugin) rather than scaling the pods to zero yourself.

## 8. Jobs and one-off pods

```bash
kubectl -n demo run tmp --rm -it --restart=Never --image=busybox:1.36 -- sh   # temporary shell, auto-deleted
kubectl -n demo delete pod tmp
kubectl -n demo create job test --image=busybox:1.36 -- echo hi
kubectl -n demo delete job test
```

## 9. Safety rules

1. Take a VMware snapshot before risky changes (CNI, Kubernetes upgrade, kernel).
2. Put `-n demo` on every command, or set a default: `kubectl config set-context --current --namespace=demo`.
3. Double-check before `delete`, especially with `--all` or `-A`.
4. Tag images with versions, never `latest`, so rollback has something to go back to.
5. After any change, run `rollout status`, then test with `curl`.

## A practice exercise

1. Deploy go-api with 2 replicas, as in the last step.
2. Change `/hello` to print "v2", build `go-api:0.2`, import it, and run `set image`.
3. Watch `rollout status` and `curl` the Service.
4. Make `0.3` deliberately broken (exit immediately), deploy it, and see `CrashLoopBackOff`.
5. Run `rollout undo` and confirm traffic returns to `0.2`.
6. Scale to 0, check no pods remain, then scale back to 2.

That walks you through start, stop, update, failure and recovery in about 15 minutes. I can write the broken `0.3` version and the exact step-by-step commands for it if you'd like.

The tools fall into layers, and most of them connect to something you already run (Cilium, Kubernetes, containerd). Here they are by layer, with a suggested order.

## 1. Network and traffic (mostly Cilium itself)

| Tool | What it does here | Notes |
|---|---|---|
| **CiliumNetworkPolicy / NetworkPolicy** | Default-deny, and "only A may call B and C" | Start here. It is the highest-value step and costs nothing extra. |
| **Hubble** | Shows allowed and dropped flows, DNS, and L7 data | Doubles as an audit trail. |
| **Cilium transparent encryption** (WireGuard or IPsec) | Encrypts node-to-node traffic | Hides pod traffic on the VMware network. |
| **Cilium mesh mTLS or Istio ambient** | Workload identity and encrypted service-to-service calls | Use one mesh only. |
| **Gateway TLS with cert-manager** | HTTPS at the edge | Add a rate limit and WAF-style rules at the Gateway if your controller supports them. |

## 2. Admission control (blocks bad configurations before they run)

- **Pod Security Admission** is built into Kubernetes. Label your namespaces `baseline` or `restricted` to block privileged pods and host mounts.
- **ValidatingAdmissionPolicy** is also built in, using CEL rules, and needs no extra install.
- **Kyverno** is the policy engine to add if you need more, such as "images must come from my registry," "must have resource limits" or "add default labels." Its policies are Kubernetes YAML resources rather than Rego, and it can mutate and generate resources in addition to validating them. CNCF announced its graduation at KubeCon + CloudNativeCon Europe 2026. (One source I found gives an earlier graduation date, so check the CNCF page.)
- **OPA Gatekeeper** does the same job in the Rego language. Choose it only if you already know Rego.

## 3. Runtime threat detection (watches running containers)

| Tool | Notes |
|---|---|
| **Falco** | A CNCF-graduated project that watches kernel syscalls and Kubernetes audit logs for things like privilege escalation or a shell starting in a container. The default choice for detection and alerts. |
| **Tetragon** | The runtime security part of the Cilium ecosystem, built for Cilium clusters. It can also enforce (block) actions at the kernel level, not just alert, and it shares Hubble's data model. Natural fit for you. |

Start with one. Falco has the larger rule library, while Tetragon integrates with your Cilium install. Both use eBPF and add modest CPU overhead, but on small VMs, check usage with `kubectl top` after installing.

## 4. Images and supply chain

| Tool | What it does |
|---|---|
| **Trivy** | The most common open-source scanner and the usual entry point into Kubernetes security. Scans images, Dockerfiles, manifests and the running cluster. Run it in your build, and optionally as the Trivy Operator inside the cluster. |
| **Grype and Syft** | An alternative scanner, and an SBOM (software bill of materials) generator |
| **Cosign (Sigstore)** | Signs your images, and Kyverno can then require a valid signature before a pod starts |
| **distroless / scratch images** | Fewer packages, fewer vulnerabilities (the Go Dockerfile earlier does this) |
| **A private registry** (Harbor is CNCF-graduated) | Stores images, scans them on push, and controls who can push or pull |
| **Language tools** | `govulncheck` and `gosec` for Go; `cargo audit` and `cargo deny` for Rust, plus Dependabot or Renovate for updates |

Pin versions and check checksums for security tools you install too, since they run with high privileges.

## 5. Secrets and identity

| Need | Tool |
|---|---|
| TLS certificates, auto-renewed | **cert-manager** |
| Secrets from a vault into pods | **External Secrets Operator** with Vault or OpenBao (or a cloud secrets manager) |
| Encrypt Secrets in etcd | The API server's `EncryptionConfiguration` |
| Workload identity (who is this pod?) | **SPIFFE/SPIRE** (CNCF graduated), or your mesh's built-in identity |
| Human login to the cluster | **Dex** or **Keycloak** with OIDC, instead of shared admin kubeconfigs |
| Authorization | Kubernetes **RBAC** with least privilege (audit with `kubectl auth can-i --list`) |
| Postgres credentials and TLS | **CloudNativePG** generates them. Add `pgaudit` for query auditing. |

## 6. Posture and compliance scanning

- **kube-bench** checks nodes against the CIS Kubernetes Benchmark (run it as a Job on each node).
- **Kubescape** scans manifests and the live cluster against frameworks such as NSA and CIS, and reports misconfigurations.
- **kube-score** or **Polaris** give quick manifest checks in CI.
- **Lynis** hardens and audits the Ubuntu VMs themselves.

Run these monthly, and after big changes, then fix the high findings.

## 7. Logging and audit

- **Kubernetes audit logging**: configure an audit policy on the API server to record who did what. Falco can read these events too.
- **Central logs**: ship them to Loki (or another store) so logs survive a pod or node loss.
- **Alerting**: send Falco and Hubble alerts to Alertmanager, or a chat channel.

## 8. Host and VM level

- Keep Ubuntu patched (`unattended-upgrades`), and plan kernel and containerd updates.
- Firewall with `ufw` or `nftables`, allowing only the Kubernetes and Cilium ports between nodes.
- SSH keys only, no password login; `fail2ban` optional.
- AppArmor, which Ubuntu ships, and containerd's default seccomp profile (`seccompProfile: RuntimeDefault` in your pod spec).
- Disk encryption on the VMs if the data matters.

## How these fit with your architecture

```
 Dev:      govulncheck / cargo audit  ->  Trivy + Syft  ->  Cosign sign  ->  registry (Harbor)
 Deploy:   PSA + Kyverno (reject unsigned, privileged, no-limits)
 Network:  Gateway TLS -> CiliumNetworkPolicy default deny -> mesh mTLS -> WireGuard
 Runtime:  Falco or Tetragon -> alerts -> Alertmanager;  Hubble for flows
 Secrets:  cert-manager, External Secrets + Vault, etcd encryption, SPIRE identity
 Audit:    API audit log + Loki;  kube-bench / Kubescape monthly
```

## What to do first (lowest effort, highest value)

1. **NetworkPolicy default deny** plus explicit allows (A to B, A to C, B to Postgres, DNS, Gateway to A).
2. **Pod Security Admission** `restricted` on your `demo` namespace, and add `securityContext` to pods (non-root, read-only filesystem, drop capabilities, `seccompProfile: RuntimeDefault`).
3. **Trivy** on your images, and **kube-bench** on the nodes.
4. **etcd encryption** and keep secrets out of Git.
5. **Falco or Tetragon** for runtime alerts.
6. **Kyverno** policies (require limits, trusted registry, signed images).
7. **cert-manager** for Gateway HTTPS, then mesh mTLS and WireGuard.
8. Vault or External Secrets later.

## Cautions for a lab on small VMs

- Each tool uses RAM. Falco, Prometheus, Grafana, Loki, Jaeger and a mesh together can crowd out your apps, so add them one at a time and watch `kubectl top nodes`.
- Don't install overlapping tools for the same job (two policy engines, two meshes, two runtime detectors).
- Test policies in audit or warn mode first. A wrong default-deny policy or admission rule can lock you out of your own deployments, and Kyverno's webhook failing can block pod creation, so set its failure policy carefully.
- Take a VMware snapshot before security changes to the CNI or API server.

I can write the default-deny CiliumNetworkPolicy set for your A, B, C and Postgres flow, plus a hardened `securityContext` block for your Deployments, if you'd like to start with step 1 and 2.

Security is configured at different layers, and each layer has its own place to edit: a file on the VM, an API server flag, a Helm value, or a manifest. Knowing the layer tells you where to look and what to back up first.

## Where each tool is configured

| Layer | Where you configure it | Tools and settings |
|---|---|---|
| **0. Build** (your laptop or CI) | Dockerfile, CI scripts | `govulncheck`, `cargo audit`, Trivy image scan, Cosign signing, distroless images, non-root `USER` |
| **1. Host VM / OS** | Files under `/etc`, `ufw`, `sshd_config` | Firewall, SSH keys only, `unattended-upgrades`, Lynis, AppArmor, disk encryption |
| **2. Kubelet and container runtime** | `/var/lib/kubelet/config.yaml`, `/etc/containerd/config.toml` | Anonymous auth off, read-only port off, default seccomp, trusted registries |
| **3. Kubernetes control plane** | `/etc/kubernetes/manifests/kube-apiserver.yaml` (flags) | etcd encryption, audit logging, RBAC, admission plugins |
| **4. Admission** | Namespace labels, cluster-wide policy objects | Pod Security Admission, ValidatingAdmissionPolicy, Kyverno |
| **5. Network (CNI)** | Cilium Helm values, `NetworkPolicy` / `CiliumNetworkPolicy` objects | Default-deny, WireGuard, Hubble, Gateway TLS |
| **6. Workload** | Your Deployment YAML | `securityContext`, resource limits, service accounts, mounted secrets |
| **7. Identity and secrets** | Helm installs plus CRDs | cert-manager, External Secrets, SPIRE or the mesh CA |
| **8. Data** | CloudNativePG `Cluster` spec | TLS, credentials, `pgaudit` |
| **9. Detection and audit** | Helm installs, API audit policy | Falco or Tetragon, Hubble, Loki, Alertmanager, kube-bench, Kubescape |

Layers 1 to 3 need SSH to the VM. Layers 4 to 9 are `kubectl` or `helm`. Layer 0 is on your laptop.

## Setup steps, in a safe order

Take a VMware snapshot before steps 4 and 8.

### Step 1: Harden your workloads (layer 6)

In your Deployment's pod spec:
```yaml
spec:
  securityContext:
    runAsNonRoot: true
    seccompProfile: {type: RuntimeDefault}
  containers:
  - name: go-api
    image: go-api:0.1
    securityContext:
      allowPrivilegeEscalation: false
      readOnlyRootFilesystem: true
      capabilities: {drop: ["ALL"]}
    resources:
      requests: {cpu: 50m, memory: 32Mi}
      limits: {cpu: 500m, memory: 128Mi}
```
One fix to the Dockerfile from earlier: `runAsNonRoot` fails if the image's user is the name `nonroot` rather than a number. Change `USER nonroot` to `USER 65532:65532` and rebuild.

### Step 2: Pod Security Admission (layer 4)

It is built in, so there is nothing to install. Enforce the baseline, and warn and audit for the stricter level:
```bash
kubectl label namespace demo \
  pod-security.kubernetes.io/enforce=baseline \
  pod-security.kubernetes.io/warn=restricted \
  pod-security.kubernetes.io/audit=restricted
kubectl apply -f go-api.yaml      # warnings tell you what to fix
```
When the warnings are gone, change `enforce` to `restricted`.

### Step 3: Default-deny NetworkPolicy (layer 5)

Standard Kubernetes `NetworkPolicy` works with Cilium:
```yaml
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata: {name: default-deny, namespace: demo}
spec:
  podSelector: {}
  policyTypes: [Ingress, Egress]
---
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata: {name: allow-dns, namespace: demo}
spec:
  podSelector: {}
  policyTypes: [Egress]
  egress:
  - to:
    - namespaceSelector:
        matchLabels: {kubernetes.io/metadata.name: kube-system}
      podSelector:
        matchLabels: {k8s-app: kube-dns}
    ports:
    - {protocol: UDP, port: 53}
    - {protocol: TCP, port: 53}
```
Then allow each real flow, in both directions. For go-api (A) to rust-svc (B):
```yaml
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata: {name: a-to-b, namespace: demo}
spec:
  podSelector: {matchLabels: {app: rust-svc}}
  policyTypes: [Ingress]
  ingress:
  - from: [{podSelector: {matchLabels: {app: go-api}}}]
    ports: [{port: 50051}]
---
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata: {name: a-egress-to-b, namespace: demo}
spec:
  podSelector: {matchLabels: {app: go-api}}
  policyTypes: [Egress]
  egress:
  - to: [{podSelector: {matchLabels: {app: rust-svc}}}]
    ports: [{port: 50051}]
```
Repeat the pattern for A to C, B to Postgres (5432), and the Gateway to A. Traffic from the Cilium Gateway reaches your pods as a special Cilium identity, not a normal pod, so use a `CiliumNetworkPolicy` with the ingress entity for that rule. Check the Gateway API policy page of the Cilium docs for the exact field in your version.

Build the policies while Hubble runs: `hubble observe --verdict DROPPED --namespace demo --follow` shows exactly what a missing rule blocks.

### Step 4: Encrypt Secrets in etcd (layer 3)

This edits the API server's static pod, and a mistake stops `kubectl` working, so snapshot first and keep a copy of the manifest.
```bash
sudo mkdir -p /etc/kubernetes/enc
head -c 32 /dev/urandom | base64          # copy the output as the key
sudo tee /etc/kubernetes/enc/enc.yaml >/dev/null <<'EOF'
apiVersion: apiserver.config.k8s.io/v1
kind: EncryptionConfiguration
resources:
- resources: ["secrets"]
  providers:
  - aescbc:
      keys:
      - name: key1
        secret: <PASTE_BASE64_KEY>
  - identity: {}
EOF
sudo chmod 600 /etc/kubernetes/enc/enc.yaml
sudo cp /etc/kubernetes/manifests/kube-apiserver.yaml ~/kube-apiserver.yaml.bak
```
Edit `/etc/kubernetes/manifests/kube-apiserver.yaml`: add `--encryption-provider-config=/etc/kubernetes/enc/enc.yaml` to the command, plus a `volumeMount` and a `hostPath` volume for `/etc/kubernetes/enc`. The kubelet restarts the API server automatically. Then re-write the existing Secrets so they get encrypted:
```bash
kubectl get secrets -A -o json | kubectl replace -f -
```
Verify with `etcdctl get` on a secret's key: the stored value should start with `k8s:enc:aescbc:`. For real use, the key should come from a KMS, not a file on disk, and the file needs backup.

### Step 5: Scan images and the cluster (layers 0 and 9)

```bash
trivy image go-api:0.1                     # install steps: Trivy docs
trivy k8s --report summary cluster         # check `trivy k8s --help` for your version
```
Run `kube-bench` as a Job on the node, using the manifest from its GitHub repo, then `kubectl logs job/kube-bench`. It prints a CIS checklist with `[FAIL]` items and the fix for each. Also run `govulncheck ./...` in your Go project and `cargo audit` in the Rust one.

### Step 6: cert-manager for HTTPS (layer 7)

```bash
helm repo add jetstack https://charts.jetstack.io && helm repo update
helm install cert-manager jetstack/cert-manager -n cert-manager --create-namespace \
  --set crds.enabled=true
kubectl -n cert-manager get pods
```
Pin a chart version with `--version`. For the lab, create a self-signed `ClusterIssuer` and a `Certificate`, and reference the resulting Secret in your Gateway's HTTPS listener (`tls.certificateRefs`). For a real domain, use Let's Encrypt instead. Gateway API integration may need an extra cert-manager setting, so check its docs.

### Step 7: Runtime detection (layer 9)

Pick one. Falco:
```bash
helm repo add falcosecurity https://falcosecurity.github.io/charts && helm repo update
helm install falco falcosecurity/falco -n falco --create-namespace \
  --set driver.kind=modern_ebpf
kubectl -n falco logs -l app.kubernetes.io/name=falco -f
```
Test it: start a temporary busybox pod, run `cat /etc/shadow` inside it, and look for the alert in the Falco log. Or Tetragon (fits Cilium):
```bash
helm repo add cilium https://helm.cilium.io && helm repo update
helm install tetragon cilium/tetragon -n kube-system
kubectl -n kube-system exec ds/tetragon -c tetragon -- tetra getevents -o compact
```
Both are Helm values you can tune later. Check each chart's README for current options.

### Step 8: Node-to-node encryption (layer 5)

```bash
cilium upgrade --reuse-values --set encryption.enabled=true --set encryption.type=wireguard
kubectl -n kube-system rollout restart ds/cilium
kubectl -n kube-system exec ds/cilium -- cilium-dbg status | grep -i encryption
```
Allow UDP 51871 between the VMs. After it's on, capture on `cilium_vxlan` or `lxc*` for readable traffic, because `ens33` shows encrypted packets.

### Step 9: Policy engine (layer 4)

```bash
helm repo add kyverno https://kyverno.github.io/kyverno/ && helm repo update
helm install kyverno kyverno/kyverno -n kyverno --create-namespace
```
Write your first policies in **audit** mode (report only), for example "pods must have resource limits" and "images only from my registry." Read the policy reports with `kubectl get policyreport -A`, then switch to enforce. Field names for audit and enforce modes have changed across Kyverno versions, so use the examples from its docs for your installed version. A broken enforce policy can block all deployments, so keep a note of how to delete it (`kubectl delete cpol <name>`).

### Step 10: Host and kubelet (layers 1 and 2)

On each VM:
```bash
sudo ufw default deny incoming
sudo ufw allow from 192.168.17.0/24            # lab nodes; narrow it to the specific ports later
sudo ufw allow 22/tcp
sudo ufw enable
sudo apt install unattended-upgrades lynis
sudo lynis audit system
```
In `/var/lib/kubelet/config.yaml`, check that `authentication.anonymous.enabled` is `false`, `readOnlyPort` is `0`, and `protectKernelDefaults` is `true`, then `sudo systemctl restart kubelet`. Enable `ufw` carefully: lock-outs from the VMware console are the usual result of a missed rule for SSH or the Kubernetes ports.

## Verify each layer

| Check | Command |
|---|---|
| PSA works | Try to apply a privileged pod in `demo`; it should be rejected |
| Network policy works | `kubectl run test --rm -it --restart=Never --image=busybox -n demo -- wget -qO- --timeout=3 rust-svc:50051` should fail from a pod that isn't A |
| Secrets encrypted | `etcdctl get /registry/secrets/demo/<name>` shows `k8s:enc:` |
| Encryption on | `cilium-dbg status` shows WireGuard |
| Runtime alert | Run a shell and read `/etc/shadow` in a test pod, then check Falco or Tetragon output |
| Cluster scan | `kube-bench` and Trivy results, with a smaller fail count each time |

## Order and cautions

- Do steps 1 to 3 first. They are free and give the most protection.
- Add one tool at a time and run `kubectl top nodes` to watch memory. Your VMs are small.
- Test policies in audit or warn mode before enforcing.
- Keep backups of anything you edit under `/etc/kubernetes/`.
- After each step, run your normal request through the Gateway to make sure the app still works.

Tell me which step you'd like to do first and I'll write the complete manifests for your go-api, rust-svc, notify-svc and Postgres, including the Gateway rule.

The updated diagram is in `k8s-lab-architecture-v2.svg`. It keeps the earlier layout and adds the security layers: admission control, runtime detection, image scanning and signing, secrets handling, and the policy that restricts who can reach Postgres. The earlier `k8s-lab-architecture.svg` is unchanged if you want the version without security.

## ASCII diagram

```
 BUILD (laptop / CI): govulncheck, cargo audit -> Trivy scan -> Cosign sign
        |  images imported into containerd on each node (or pulled from a registry)
        v
                              Client (browser / curl)
                                        |
                                        |  HTTPS :443 (TLS)
                                        v
                  +-------------------------------------------+
                  | Cilium Gateway API (Envoy)                |
                  | LB IP 192.168.17.200 (LB-IPAM + L2)       |
                  | TLS certs: cert-manager                   |
                  +-------------------------------------------+
                                        |  HTTP :8080
 == VMware 192.168.17.0/24 | Cilium VXLAN UDP 8472 (or WireGuard 51871) | pods 10.244.0.0/16 ==
+------------------------+  +------------------------+  +------------------------+
| CONTROL PLANE          |  | WORKER 1 (data A)      |  | WORKER 2 (data B)      |
| 192.168.17.135 tainted |  | go-api (A)             |  | notify-svc (C, Go)     |
| kube-apiserver :6443   |  |  REST HTTP :8080       |  |  gRPC :50052           |
|  RBAC, audit, PSA      |  | Prometheus, Grafana    |  | rust-svc (B)           |
| etcd :2379 encrypted   |  | Loki, Jaeger, OTel     |  |  gRPC :50051           |
| scheduler              |  | Hubble relay + UI      |  | Postgres (CNPG)        |
| controller-manager     |  | cert-manager           |  |  SQL :5432 over TLS    |
| CoreDNS :53            |  | CNPG, local-path       |  |  only B may connect    |
| Cilium operator        |  | Kyverno, Trivy op.     |  | PV (local-path disk)   |
|                        |  | External Secrets       |  |                        |
| Falco or Tetragon      |  | Falco or Tetragon      |  | Falco or Tetragon      |
| Cilium agent (eBPF)    |  | Cilium agent (eBPF)    |  | Cilium agent (eBPF)    |
| kubelet, containerd    |  | kubelet, containerd    |  | kubelet, containerd    |
+------------------------+  +------------------------+  +------------------------+

 request  : client -> Gateway -> A --gRPC--> B --SQL/TLS--> Postgres
                                   \--gRPC--> C
 control  : kubelet / cilium-agent -> apiserver :6443 -> etcd :2379
 dns      : pod -> CoreDNS 10.96.0.10:53
 telemetry: /metrics scrape -> Prometheus; OTLP :4317 -> Jaeger; flows -> Hubble :4245

 SECURITY LAYERS (span every node)
  admission : Pod Security Admission, ValidatingAdmissionPolicy, Kyverno
  network   : NetworkPolicy default deny, mesh mTLS, WireGuard (optional)
  secrets   : cert-manager, etcd encryption, External Secrets
  runtime   : Falco or Tetragon -> alerts
  scanning  : Trivy, Cosign, kube-bench, Kubescape (periodic)
```

## What changed from the first version

| Area | Added |
|---|---|
| Top of diagram | A build and supply-chain box feeding images to the nodes |
| Control plane | Pod Security Admission and ValidatingAdmissionPolicy on the API server, plus etcd encryption of Secrets at rest |
| Worker 1 | A security tooling chip: Kyverno, Falco or Tetragon, Trivy Operator, External Secrets |
| Worker 2 | A `NetworkPolicy: only B may connect` rule on Postgres |
| Every node | A runtime detection agent (Falco or Tetragon) beside the Cilium agent |
| Network band | WireGuard (UDP 51871) as an optional replacement for plain VXLAN |
| Bottom strip | Four cross-cutting layers: observability, keys and secrets, policy and traffic, detection and scanning |

Two caveats about the diagram. It shows one runtime detector (Falco or Tetragon) on every node, but you only need to pick one. And Kyverno and the observability stack are drawn on worker 1 for the lab. On a real cluster they would run on a separate node pool.