Your setup is kubeadm on VMware VMs with no cloud provider, so a `Service` of type `LoadBalancer` will sit at `EXTERNAL-IP <pending>` forever. You need something to hand out IPs and announce them on your network. For a lab like this, there are two good options, depending on which CNI you're running.

## Option 1: MetalLB (Flannel, or any CNI with kube-proxy)

**1. Check the kube-proxy mode.** The MetalLB docs say strict ARP is only needed if kube-proxy runs in IPVS mode. kubeadm defaults to iptables mode, so you can usually skip this step. Check with:
```bash
kubectl -n kube-system get cm kube-proxy -o yaml | grep -E "mode:|strictARP"
```
If `mode: "ipvs"`, set `strictARP: true` in the kube-proxy config and restart the kube-proxy DaemonSet.

**2. Install MetalLB.** The installation page currently shows v0.16.0 manifests, so check it for the latest version before you apply:
```bash
kubectl apply -f https://raw.githubusercontent.com/metallb/metallb/v0.16.0/config/manifests/metallb-native.yaml
kubectl -n metallb-system get pods -w
```
Wait until the controller and the speaker pods (one per node) are `Running`. Helm also works (`helm install metallb metallb/metallb`).

**3. Choose a free IP range.** Pick addresses on your VMs' subnet (`192.168.17.0/24`) that are **outside the VMware DHCP range** and not used by any VM. For example, `192.168.17.240-192.168.17.250`. In VMware's Virtual Network Editor you can see the DHCP range for your NAT network.

**4. Configure the pool and L2 announcement:**
```bash
kubectl apply -f - <<'EOF'
apiVersion: metallb.io/v1beta1
kind: IPAddressPool
metadata:
  name: lab-pool
  namespace: metallb-system
spec:
  addresses:
  - 192.168.17.240-192.168.17.250
---
apiVersion: metallb.io/v1beta1
kind: L2Advertisement
metadata:
  name: lab-l2
  namespace: metallb-system
spec:
  ipAddressPools:
  - lab-pool
EOF
```

**5. Expose your api-service.** In your lab it's a NodePort on 30080. Switch it to a LoadBalancer:
```bash
kubectl -n demo patch svc api-service -p '{"spec":{"type":"LoadBalancer"}}'
kubectl -n demo get svc api-service      # EXTERNAL-IP should show 192.168.17.240
curl http://192.168.17.240:<service-port>/products
```
Use the service's port, not 30080. The NodePort still exists, but the load balancer IP uses the Service's own `port`.

**How it works:** one speaker pod answers ARP for the LB IP, so the `192.168.17.240` address maps to that node's MAC. Traffic lands on that node, and kube-proxy forwards it to a pod over the CNI, the same path as before. L2 mode isn't true load balancing across nodes, because one node receives all traffic for an IP, and it fails over to another node if that node dies. You can see the current announcer with `kubectl -n metallb-system logs ds/speaker | grep -i announc`, or with `arping -I ens33 192.168.17.240` from another machine.

## Option 2: Cilium's built-in LB-IPAM + L2 announcements

If you've moved to Cilium with kube-proxy replacement, you don't need MetalLB. Cilium can do the same job, so don't run both. Enable L2 announcements:
```bash
cilium upgrade --reuse-values \
  --set l2announcements.enabled=true \
  --set externalIPs.enabled=true
kubectl -n kube-system rollout restart ds/cilium deploy/cilium-operator
```
Then create a pool and an announcement policy:
```bash
kubectl apply -f - <<'EOF'
apiVersion: cilium.io/v2alpha1
kind: CiliumLoadBalancerIPPool
metadata:
  name: lab-pool
spec:
  blocks:
  - start: 192.168.17.240
    stop: 192.168.17.250
---
apiVersion: cilium.io/v2alpha1
kind: CiliumL2AnnouncementPolicy
metadata:
  name: lab-l2
spec:
  interfaces:
  - ^ens[0-9]+
  externalIPs: true
  loadBalancerIPs: true
EOF
```
The CRD API versions (`v2alpha1` versus `v2`) and the exact Helm flags have changed between Cilium releases, so check them against the docs for the version `cilium version` reports. Then patch your service to `LoadBalancer` as in step 5 above.

## Things worth knowing

- **VMware networking:** on a NAT network (vmnet8), the LB IP is reachable from the host and the VMs but not from other machines on your LAN. For that, use a bridged adapter, and choose a range from your real LAN.
- **Client IP:** set `externalTrafficPolicy: Local` on the Service if you want pods to see the real client IP. Traffic then only goes to pods on the announcing node.
- **HTTP routing:** a LoadBalancer gives you one IP per Service. For host and path routing behind a single IP, add an ingress or Gateway API controller (Cilium's Gateway API support, Traefik, or similar) and expose that controller with a LoadBalancer Service. The ingress-nginx project has announced it's winding down, so check its current status before choosing it for new work.
- **Control-plane HA:** this is a different load balancer. It only matters once you have several control-plane nodes. You'd put kube-vip or HAProxy plus keepalived in front of the API servers and use that address as `--control-plane-endpoint` in `kubeadm init`. With a single control plane, you don't need it.

If you tell me which CNI you're on now (Flannel or Cilium) and whether your VMware network is NAT or bridged, I can give you the exact IP range and a ready-to-apply manifest for your `api-service`.

NAT mode works well for a lab. Only the host and the VMs can reach the LB IP, which is fine for testing.

## 1. Pick an IP range

Your VM is at `192.168.17.135`. VMware's NAT DHCP range usually starts at .128, so don't use .200-.250. I'd use a low range that DHCP doesn't touch:

```
192.168.17.50 - 192.168.17.60
```

In **Virtual Network Editor → VMnet8 → DHCP Settings**, confirm the DHCP range doesn't overlap, and that no VM has a static IP in .50-.60. (.1 is the host adapter and .2 is the NAT gateway, so avoid those.)

## 2. Enable L2 announcements in Cilium

Find your NIC name first, since it may be `ens33` or `ens160`:
```bash
ip -br link
```

Then enable the feature:
```bash
cilium upgrade --reuse-values \
  --set l2announcements.enabled=true \
  --set k8sClientRateLimit.qps=10 \
  --set k8sClientRateLimit.burst=20

kubectl -n kube-system rollout restart ds/cilium deploy/cilium-operator
cilium status --wait
```
The rate-limit settings are there because L2 announcements use Kubernetes leases for leader election, and Cilium's docs recommend raising the client limits when you enable them. L2 announcements also require kube-proxy replacement, which you already have.

## 3. Create the IP pool and announcement policy

```bash
kubectl apply -f - <<'EOF'
apiVersion: cilium.io/v2alpha1
kind: CiliumLoadBalancerIPPool
metadata:
  name: lab-pool
spec:
  blocks:
  - start: 192.168.17.50
    stop: 192.168.17.60
---
apiVersion: cilium.io/v2alpha1
kind: CiliumL2AnnouncementPolicy
metadata:
  name: lab-l2
spec:
  loadBalancerIPs: true
  interfaces:
  - ^ens[0-9]+
EOF

kubectl get ciliumloadbalancerippool
```
Change the `interfaces` regex if your NIC name is different. If `kubectl apply` complains about the API version, run `kubectl api-resources | grep -i cilium` to see which version your Cilium release uses.

## 4. Expose api-service

```bash
kubectl -n demo patch svc api-service -p '{"spec":{"type":"LoadBalancer"}}'
kubectl -n demo get svc api-service
```
`EXTERNAL-IP` should become `192.168.17.50`. Then test from your host or from either VM, using the Service's own port from the `PORT(S)` column (the part before the colon), not 30080:
```bash
curl http://192.168.17.50:<port>/products
curl http://192.168.17.50:<port>/whoami
```

## 5. Verify and troubleshoot

```bash
# which node currently announces the IP (leader lease)
kubectl -n kube-system get lease | grep l2announce

# from a VM, confirm ARP resolves to a node's MAC
arping -I ens33 -c3 192.168.17.50
ip neigh | grep 192.168.17.50

# watch the traffic reach the pod
hubble observe -n demo --follow
```

If `EXTERNAL-IP` stays `<pending>`:
- Run `kubectl get ciliumloadbalancerippool -o yaml` and check the pool isn't marked conflicting or disabled.
- Run `kubectl -n kube-system logs deploy/cilium-operator | grep -i -E "ipam|pool"`.
- Make sure no other LB controller, such as MetalLB, is installed.

If an IP is assigned but curl times out:
- Check that the policy's `interfaces` regex matches your NIC (`kubectl -n kube-system logs ds/cilium | grep -i l2`).
- Check that the lease exists.
- On a Windows or Mac host, the IP must be on the same VMnet8 subnet, so run `arp -a | findstr 192.168.17.50` to see if it resolved.

## Behavior to expect

- **One node announces each IP.** Cilium picks a leader through a lease, and all traffic for that IP enters through that node. From there, Cilium's eBPF load balancing sends it to a pod on either node, across the VXLAN tunnel if needed. If the announcing node goes down, another takes over after the lease expires, which takes a few seconds.
- **Client IP:** set `externalTrafficPolicy: Local` on the Service to keep the real client IP. Traffic is then only delivered to pods on the announcing node.
- **Tracing:** the pool IP is a virtual address handled in eBPF, so `cilium-dbg service list` on the agent shows the LoadBalancer frontend alongside the ClusterIP.

For several services behind one IP with host and path routing, Cilium can also act as a Gateway API controller (it needs the Gateway API CRDs installed and `gatewayAPI.enabled=true`). Its Gateway gets a LoadBalancer IP from this same pool. I can write that setup next if you want routes like `/products` going to one service and `/admin` to another.