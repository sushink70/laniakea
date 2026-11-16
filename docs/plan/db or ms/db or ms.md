---------
user profile - nativepg db. gps location as well access from here. 
real time gps location - go microservice will generate mock data and save to a nativepg db as well. 
---------

Here is a production-ready PostgreSQL schema for an AI Activity Tracker, using modern Postgres features like UUID, TIMESTAMPTZ, JSONB, and pgvector for semantic search.

1. Extensions & Setup

Enable uuid-ossp (or use built-in gen_random_uuid()) and vector if you plan to store embeddings for memory or search.
sql
CREATE EXTENSION IF NOT EXISTS "pgcrypto";
CREATE EXTENSION IF NOT EXISTS "vector";
Use code with caution.

2. Core Tables DDL

sql
-- 1. Users & Workspaces
CREATE TABLE users (
    user_id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    email VARCHAR(255) UNIQUE NOT NULL,
    role VARCHAR(50) DEFAULT 'member',
    department VARCHAR(100),
    created_at TIMESTAMPTZ NOT NULL DEFAULT NOW()
);

-- 2. AI Sessions / Workflows
CREATE TABLE sessions (
    session_id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    user_id UUID NOT NULL REFERENCES users(user_id) ON DELETE CASCADE,
    app_source VARCHAR(100) NOT NULL, -- e.g., 'web_app', 'vscode_ext', 'slack_bot'
    device_meta JSONB DEFAULT '{}'::jsonb, -- e.g., {"os": "macOS", "ip": "..."}
    started_at TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    ended_at TIMESTAMPTZ
);

-- 3. Core AI Activity & Prompt Logs
CREATE TABLE activity_logs (
    log_id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    session_id UUID NOT NULL REFERENCES sessions(session_id) ON DELETE CASCADE,
    user_id UUID NOT NULL REFERENCES users(user_id) ON DELETE CASCADE,
    
    -- Model & Configuration
    model_provider VARCHAR(50) NOT NULL, -- e.g., 'google', 'openai', 'anthropic'
    model_name VARCHAR(100) NOT NULL,    -- e.g., 'gemini-2.5-pro'
    model_params JSONB DEFAULT '{}'::jsonb, -- e.g., {"temperature": 0.7, "max_tokens": 2048}
    
    -- Content & Semantic Search
    prompt_text TEXT NOT NULL,
    response_text TEXT,
    prompt_embedding VECTOR(1536), -- Adjust dimension to match your embedding model
    
    -- Usage & Performance Metrics
    prompt_tokens INT DEFAULT 0,
    completion_tokens INT DEFAULT 0,
    cached_tokens INT DEFAULT 0,
    estimated_cost_usd NUMERIC(10, 6) DEFAULT 0.0,
    latency_ms INT,
    status VARCHAR(20) DEFAULT 'success', -- 'success', 'error', 'timeout', 'blocked'
    
    -- Feedback
    user_rating SMALLINT CHECK (user_rating IN (-1, 0, 1)), -- -1 down, 0 neutral, 1 up
    created_at TIMESTAMPTZ NOT NULL DEFAULT NOW()
);

-- 4. Agent Tool Calls & Data Lineage
CREATE TABLE tool_executions (
    exec_id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    log_id UUID NOT NULL REFERENCES activity_logs(log_id) ON DELETE CASCADE,
    tool_name VARCHAR(100) NOT NULL, -- e.g., 'sql_query', 'web_search', 'jira_create'
    input_payload JSONB NOT NULL,
    output_payload JSONB,
    accessed_resources TEXT[], -- Array of file paths, table names, or URLs touched
    duration_ms INT,
    status VARCHAR(20) NOT NULL, -- 'success', 'failed', 'denied'
    executed_at TIMESTAMPTZ NOT NULL DEFAULT NOW()
);

-- 5. Security & Guardrail Audit Events
CREATE TABLE security_audits (
    audit_id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    log_id UUID REFERENCES activity_logs(log_id) ON DELETE SET NULL,
    user_id UUID NOT NULL REFERENCES users(user_id),
    event_type VARCHAR(50) NOT NULL, -- e.g., 'pii_redacted', 'prompt_injection', 'policy_block'
    severity VARCHAR(20) NOT NULL,   -- 'low', 'medium', 'high', 'critical'
    details JSONB NOT NULL,
    created_at TIMESTAMPTZ NOT NULL DEFAULT NOW()
);

-- 6. Productivity & Work Context (Optional - for Desktop/Work Trackers)
CREATE TABLE work_context_logs (
    context_id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    user_id UUID NOT NULL REFERENCES users(user_id) ON DELETE CASCADE,
    session_id UUID REFERENCES sessions(session_id) ON DELETE SET NULL,
    active_app VARCHAR(150),
    window_title TEXT,
    project_tag VARCHAR(100),
    ai_summary TEXT, -- Condensed digest of activity block
    duration_seconds INT NOT NULL,
    recorded_at TIMESTAMPTZ NOT NULL DEFAULT NOW()
);
Use code with caution.

3. Essential Indexes for Performance

Because activity logs grow rapidly, add indexes for dashboard queries, JSON filtering, and vector lookups.
sql
-- Standard B-Tree indexes for filtering & joins
CREATE INDEX idx_sessions_user_id ON sessions(user_id);
CREATE INDEX idx_activity_logs_session_id ON activity_logs(session_id);
CREATE INDEX idx_activity_logs_user_created ON activity_logs(user_id, created_at DESC);
CREATE INDEX idx_tool_executions_log_id ON tool_executions(log_id);

-- GIN index for querying inside JSONB tool payloads
CREATE INDEX idx_tool_input_gin ON tool_executions USING GIN (input_payload);

-- HNSW index for fast vector similarity search (pgvector)
CREATE INDEX idx_activity_embedding ON activity_logs 
USING hnsw (prompt_embedding vector_cosine_ops);
Use code with caution.

4. PostgreSQL Scaling Tips for Activity Trackers

• Table Partitioning. Partition activity_logs by RANGE (created_at) (e.g., monthly partitions). This makes querying recent analytics fast and allows you to drop old partitions instantly for data retention compliance.
• Separate Large Payloads. If prompt_text and response_text contain massive documents, store them in object storage (like AWS S3 or GCS) and save only the object URI in Postgres to keep database backups lightweight.
• Materialized Views. Create a daily materialized view (daily_ai_usage_summary) to pre-aggregate token counts, costs, and error rates per user or department for fast dashboard loading.
If you'd like, I can help you expand this setup with:
Monthly table partitioning SQL scripts for high-volume loggingMaterialized views for cost and token usage dashboardsRow-Level Security (RLS) policies for multi-tenant isolation
Let me know which one would be most useful for your build!


For a Live Fleet Tracker, a single database is usually split into two storage layers because GPS pings arrive every few seconds:
1. Hot Storage (Redis): Holds only the current live coordinates for instant map rendering and proximity queries.
2. Warm/Cold Storage (PostgreSQL + PostGIS + TimescaleDB): Stores permanent fleet metadata, trip history, geofences, and time-series GPS bread-crumbs.
Here is how the PostgreSQL (PostGIS) schema and Redis data structures look in production.

1. PostgreSQL Schema (Metadata, Trips & GPS History)

Enable postgis for spatial geometry/geography queries (distance, geofencing) and timescaledb (optional) for fast time-series compression of GPS pings.
sql
CREATE EXTENSION IF NOT EXISTS "pgcrypto";
CREATE EXTENSION IF NOT EXISTS "postgis";
-- Optional: CREATE EXTENSION IF NOT EXISTS "timescaledb";

-- 1. Vehicles / Fleet Assets
CREATE TABLE vehicles (
    vehicle_id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    license_plate VARCHAR(20) UNIQUE NOT NULL,
    vehicle_type VARCHAR(50) NOT NULL, -- e.g., 'van', 'truck', 'bike'
    status VARCHAR(30) DEFAULT 'offline', -- 'available', 'en_route', 'maintenance', 'offline'
    metadata JSONB DEFAULT '{}'::jsonb, -- e.g., {"capacity_kg": 1500, "fuel_type": "EV"}
    created_at TIMESTAMPTZ NOT NULL DEFAULT NOW()
);

-- 2. Drivers
CREATE TABLE drivers (
    driver_id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    full_name VARCHAR(150) NOT NULL,
    phone VARCHAR(30) UNIQUE NOT NULL,
    assigned_vehicle_id UUID REFERENCES vehicles(vehicle_id) ON DELETE SET NULL,
    is_active BOOLEAN DEFAULT TRUE,
    created_at TIMESTAMPTZ NOT NULL DEFAULT NOW()
);

-- 3. Active & Historical Trips / Deliveries
CREATE TABLE trips (
    trip_id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    vehicle_id UUID NOT NULL REFERENCES vehicles(vehicle_id),
    driver_id UUID NOT NULL REFERENCES drivers(driver_id),
    status VARCHAR(30) NOT NULL DEFAULT 'assigned', -- 'assigned', 'in_progress', 'completed', 'cancelled'
    
    -- Spatial coordinates (Longitude, Latitude in WGS84 / SRID 4326)
    origin_point GEOGRAPHY(POINT, 4326) NOT NULL,
    destination_point GEOGRAPHY(POINT, 4326) NOT NULL,
    planned_route GEOGRAPHY(LINESTRING, 4326),
    
    estimated_arrival TIMESTAMPTZ,
    started_at TIMESTAMPTZ,
    completed_at TIMESTAMPTZ,
    created_at TIMESTAMPTZ NOT NULL DEFAULT NOW()
);

-- 4. High-Frequency GPS Telemetry (Append-Only Breadcrumbs)
CREATE TABLE gps_telemetry (
    recorded_at TIMESTAMPTZ NOT NULL,
    vehicle_id UUID NOT NULL REFERENCES vehicles(vehicle_id) ON DELETE CASCADE,
    trip_id UUID REFERENCES trips(trip_id) ON DELETE SET NULL,
    location GEOGRAPHY(POINT, 4326) NOT NULL,
    speed_kmh NUMERIC(5, 2),
    heading_deg SMALLINT CHECK (heading_deg BETWEEN 0 AND 360),
    battery_pct SMALLINT,
    PRIMARY KEY (vehicle_id, recorded_at)
);

-- Convert gps_telemetry to a TimescaleDB hypertable (if extension is enabled)
-- SELECT create_hypertable('gps_telemetry', 'recorded_at');

-- 5. Geofences (Warehouses, Restricted Zones, Customer Drop-offs)
CREATE TABLE geofences (
    geofence_id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    name VARCHAR(100) NOT NULL,
    zone_type VARCHAR(50) NOT NULL, -- 'warehouse', 'delivery_zone', 'no_entry'
    boundary GEOGRAPHY(POLYGON, 4326) NOT NULL,
    created_at TIMESTAMPTZ NOT NULL DEFAULT NOW()
);

-- 6. Geofence Entry/Exit Alerts
CREATE TABLE geofence_events (
    event_id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    vehicle_id UUID NOT NULL REFERENCES vehicles(vehicle_id),
    geofence_id UUID NOT NULL REFERENCES geofences(geofence_id),
    trip_id UUID REFERENCES trips(trip_id),
    event_type VARCHAR(20) NOT NULL, -- 'ENTER', 'EXIT'
    occurred_at TIMESTAMPTZ NOT NULL DEFAULT NOW()
);
Use code with caution.

2. Essential Spatial & Time-Series Indexes

Standard B-Tree indexes do not work efficiently on map coordinates. Use GIST indexes for PostGIS shapes.
sql
-- Spatial GIST indexes for fast proximity and polygon checks
CREATE INDEX idx_gps_telemetry_location ON gps_telemetry USING GIST (location);
CREATE INDEX idx_geofences_boundary ON geofences USING GIST (boundary);

-- Composite index for replaying a specific trip's route on a map
CREATE INDEX idx_gps_trip_time ON gps_telemetry (trip_id, recorded_at ASC);
CREATE INDEX idx_trips_status ON trips (status) WHERE status IN ('assigned', 'in_progress');
Use code with caution.

3. Hot Storage Layer: Redis Structure (For WebSockets)

Writing every 3-second GPS ping directly to PostgreSQL will bottleneck your database at scale. Instead, your Ingestion Microservice writes to Redis first, publishes to a Pub/Sub channel for live WebSocket clients, and batches writes to PostgreSQL every 15–30 seconds.

Redis Key Pattern	Data Type	Example / Purpose
fleet:live_locations	Geo Set (GEOADD)	Stores (longitude, latitude, vehicle_id) to query "Find all available vans within 5 km" in under 1ms (GEOSEARCH).
vehicle:state:{vehicle_id}	Hash (HSET)	Stores live metadata: {"lat": 12.91, "lng": 77.68, "speed": 42, "heading": 180, "trip_id": "...", "updated_at": 1731750000}.
channel:trip:{trip_id}	Pub/Sub Channel	WebSocket Gateway subscribes to this channel so customers watching a specific delivery receive instant coordinate pushes.
channel:fleet:admin	Pub/Sub Channel	Broadcasts throttled updates (e.g., every 2 seconds) to the central dispatch dashboard map.


4. Example PostGIS Query (Check Geofence Breach)

When a vehicle sends coordinates (77.6812, 12.9145), your service can check if it entered any defined zone:
sql
SELECT geofence_id, name, zone_type
FROM geofences
WHERE ST_Intersects(
    boundary,
    ST_SetSRID(ST_MakePoint(77.6812, 12.9145), 4326)::geography
);
Use code with caution.
If you'd like to build out the next piece of this tracker, I can provide:
• Microservice data-flow code (Go or Node.js) showing how the Ingestion Service updates Redis, publishes to WebSockets, and batch-inserts into Postgres
• Docker Compose file pre-configured with PostgreSQL + PostGIS, Redis, and Kafka
Which one would help you start coding fastest?
