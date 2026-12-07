# Backend, Real-Time Dashboard, Alerting and Analytics Layer (AI Restaurant Table Management, 2026)

Scope: the software that sits between the CV/edge layer (which emits table events: occupied / free / needs-cleaning, guest counts, waiter visits) and the restaurant staff. Target: a small or student team, open-source first, a single Linux cloud server, Indian deployment context. Research date: 2026-11-24.

Recommended stack at a glance (synthesis; details and sources per section below):
- Edge to cloud: MQTT over TLS, **Eclipse Mosquitto** broker (EPL/EDL, light, single node), with an edge-side store-and-forward queue.
- Backend: **Python FastAPI** (same language as the CV pipeline). An MQTT consumer worker writes events, runs the table state machine, and publishes state changes on **Redis/Valkey pub/sub**. API processes push to browsers via **SSE** (native in FastAPI since 0.135.0) for dashboards. Use WebSockets only if you need two-way, low-latency messaging.
- Database: **PostgreSQL 16/17 + TimescaleDB Community Edition** (free self-hosted) with an `events` hypertable and continuous aggregates for hourly and daily rollups. Plain Postgres is an acceptable start. Avoid SQLite on the server.
- Frontend: **Next.js / React** PWA. Use **react-konva** for the floor-plan editor and live canvas (client-only component), or plain SVG for the read-only live view. Build the mobile staff view as an installable PWA.
- Alerts: in-app sound and visual alerts on the host tablet, then **Web Push (VAPID)** for the PWA, then a **Telegram bot** (free) as a fallback or for managers. WhatsApp Business API is optional and paid per message in India, more so after 1 Oct 2026. Escalate by timers with explicit acknowledgement.
- Prediction: start with an empirical conditional-remaining-time model (historical durations by party size, daypart and meal stage). Move to gradient boosting or survival models once a few thousand sessions are logged.
- Analytics: SQL over continuous aggregates, with **Apache ECharts** (heatmap) or Recharts in the app. Optionally use **Metabase** (AGPL OSS) or Grafana for internal BI. Staffing comes from covers-per-server ratios, with an optional Erlang-C check.

---

## 1. Backend framework and real-time transport (FastAPI/Node, WebSockets vs SSE, MQTT broker, Redis pub/sub)

### Takeaway
Use MQTT with Mosquitto for edge-to-cloud ingestion, a FastAPI service (Python, the same as the CV stack) as both the MQTT consumer and the HTTP API, Redis/Valkey pub/sub as the internal fan-out bus, and Server-Sent Events to push live floor state to browsers. FastAPI has supported SSE natively since 0.135.0, with keep-alive pings and `Last-Event-ID` resumption. A one-way "server pushes table state" dashboard needs nothing more complex than that.

### Cited Findings
- FastAPI added native SSE in **version 0.135.0**: `from fastapi.sse import EventSourceResponse`; you `yield` items from a path operation with `response_class=EventSourceResponse`. FastAPI automatically sends a "keep alive" `ping` comment every 15 seconds when idle "to prevent some proxies from closing the connection", and sets `Cache-Control: no-cache` and `X-Accel-Buffering: no` (helps behind Nginx) — [FastAPI SSE tutorial](https://fastapi.tiangolo.com/tutorial/server-sent-events/)
- On reconnect, the browser sends the last received `id` in the `Last-Event-ID` header, which the endpoint can read to resume. `ServerSentEvent` objects allow setting `event`, `id`, `retry`, `comment`. FastAPI docs list "live notifications, logs and observability" as typical SSE uses — [FastAPI SSE tutorial](https://fastapi.tiangolo.com/tutorial/server-sent-events/); [FastAPI SSE reference](https://fastapi.tiangolo.com/reference/sse/)
- Mosquitto is "more prevalent in deployment than EMQX with its lightweight single-thread architecture" (this comes from EMQX's own comparison) — [EMQX blog, Mosquitto vs EMQX 2023](https://www.emqx.com/en/blog/emqx-vs-mosquitto-2023-mqtt-broker-comparison)
- Licensing: EMQX was Apache 2.0 up to v5.8 and moved to **BSL 1.1 from v5.9**. Mosquitto is EPL/EDL. EMQX supports MQTT 5.0 enhanced authentication and claims millions of connections per node — [EMQX comparison](https://www.emqx.com/en/blog/emqx-vs-mosquitto-2023-mqtt-broker-comparison); [Fabrico EMQX vs Mosquitto](https://www.fabrico.io/blog/emqx-vs-mosquitto/)
- Latest versions noted in a 2025 roundup: EMQX v5.10.0 (Jun 2025), Mosquitto 2.0.22 (Jul 2025). No independent 2025 single-server benchmark was found. The EMQX benchmarks are vendor-authored — [EMQX broker comparison guide](https://www.emqx.com/en/blog/the-ultimate-guide-to-mqtt-broker-comparison); [Cedalo Mosquitto vs EMQX](https://cedalo.com/blog/mosquitto-vs-emqx-an-honest-comparison-for-iot-teams)
- Redis 8 (May 2025) added **AGPLv3** as a license option (tri-license RSALv2 / SSPLv1 / AGPLv3). **Valkey**, the Linux Foundation fork, is BSD 3-Clause — [InfoQ](https://www.infoq.com/news/2025/05/redis-agpl-license); [The Register](https://www.theregister.com/2025/05/01/redis_returns_to_open_source/); [Redis blog: what is Valkey](https://redis.io/blog/what-is-valkey/)

### Inferences
- **Why MQTT for edge to cloud:** restaurant edge boxes sit behind NAT on flaky Indian broadband. MQTT gives persistent outbound connections, QoS 1 delivery, retained messages (the last known table state per table), and Last-Will messages so the edge box going offline becomes a visible "camera offline" alert. Mosquitto is enough for tens of restaurants with a handful of cameras each. EMQX only pays off with clustering, a rule engine or dashboard needs, and its BSL license on ≥5.9 makes it less "open-source preferred". A managed alternative is HiveMQ/EMQX Cloud free tiers, but this setup is already one server.
- **Suggested topic design:** `rt/{restaurant_id}/edge/{device_id}/status` (LWT, retained), `rt/{restaurant_id}/table/{table_id}/state` (retained, QoS 1), `rt/{restaurant_id}/events` (QoS 1, non-retained event stream: `table_occupied`, `party_count_changed`, `waiter_visit`, `table_vacated`, `needs_cleaning`, `cleaned`), `rt/{restaurant_id}/cmd/{device_id}` (cloud to edge config: zone polygons, thresholds). Payload: JSON with `event_id` (UUIDv7 for idempotency), `ts` (edge clock, NTP-synced), `table_id`, `type`, `confidence`, `payload`.
- **Process layout on one server (Docker Compose):** `mosquitto`, `postgres+timescaledb`, `valkey` (or Redis 8), `api` (FastAPI/Uvicorn, 2–4 workers), `ingest-worker` (Python asyncio with `aiomqtt`, which consumes MQTT, dedupes by `event_id`, runs the table-session state machine, writes to Postgres, publishes `floor:{restaurant_id}` on Valkey), `scheduler` (APScheduler or arq for alert escalation timers and nightly analytics), `web` (Next.js), `caddy` or `nginx` (TLS, reverse proxy). This fits a 2 vCPU / 4 GB VPS.
- **SSE vs WebSockets:** the floor dashboard is mostly server-to-client, and the few client actions ("acknowledge alert", "mark cleaned", "seat walk-in") work fine as normal REST POSTs. SSE has automatic browser reconnect, works through HTTP proxies, and FastAPI now handles keep-alive. With multiple Uvicorn workers, each SSE handler subscribes to Valkey pub/sub so every worker sees every event. Send a full snapshot on connect, then deltas, and use `Last-Event-ID` or a snapshot re-fetch on reconnect. Choose WebSockets (FastAPI `WebSocket`, or Socket.IO with Node) only for a chatty bidirectional UI such as collaborative floor-plan editing.
- **Why not Node:** Node/NestJS with Socket.IO is equally viable. But the CV team already writes Python, and FastAPI and Pydantic models can be shared with the edge code, so a single-language stack reduces load on a student team.
- Redis Streams (or Postgres `LISTEN/NOTIFY`) can replace plain pub/sub if durable fan-out is needed. Pub/sub is fire-and-forget, so clients must re-sync from the snapshot endpoint after a reconnect (inference, standard pattern).

### Gaps
- No independent, recent (2025–26) benchmark of Mosquitto vs EMQX on a single small VPS. Vendor benchmarks only.
- No official FastAPI statement comparing SSE vs WebSockets. The recommendation is architectural reasoning.

---

## 2. Database and event schema (Postgres + TimescaleDB vs plain Postgres vs SQLite)

### Takeaway
Use PostgreSQL with the TimescaleDB Community Edition extension. Store the raw event stream in a hypertable, keep relational entities (restaurants, cameras, tables, sessions, alerts, staff) in normal tables, and build hourly and daily continuous aggregates for analytics. Community Edition is free to self-host, including compression and continuous aggregates. The one restriction is that you cannot resell TimescaleDB itself as a DBaaS. Plain Postgres also works at this data volume. SQLite is fine on the edge box as a store-and-forward buffer, not as the multi-user server DB.

### Cited Findings
- TimescaleDB Community Edition can be self-hosted "for free"; the restriction is you "cannot sell TimescaleDB Community Edition as a service". It is under the Timescale/Tiger Data License (TSL). The separate Apache-2 build lacks TSL features — [Tiger Data editions](https://www.tigerdata.com/docs/about/latest/timescaledb-editions); [Tiger Data licenses](https://www.tigerdata.com/legal/licenses)
- Compression and continuous aggregates are TSL (Community) features. On an Apache-only build, `add_continuous_aggregate_policy` fails with "not supported under the current 'apache' license". Check with `SHOW timescaledb.license;` — [Timescale forum](https://www.timescale.com/forum/t/upgrade-your-license-to-timescale-to-use-this-free-community-feature/677); [Tiger Data feature comparison](https://www.tigerdata.com/docs/get-started/feature-comparison)
- This matters for hosting choices: managed Postgres offerings often ship only the Apache build (a DigitalOcean user request for Community Edition exists) — [DigitalOcean ideas](https://ideas.digitalocean.com/managed-database/p/timescale-community-edition). Self-hosting on your own VPS avoids this.
- Continuous aggregates require `time_bucket` on the hypertable's time column. `time_bucket_gapfill` is not allowed inside a CAgg and must be applied at query time. Real-time aggregates are **disabled by default since v2.13**. CAggs can be stacked (hourly → daily) and can JOIN regular Postgres tables (version-dependent) — [Tiger Data: create a continuous aggregate](https://www.tigerdata.com/docs/build/continuous-aggregates/create-a-continuous-aggregate); [About continuous aggregates](https://www.tigerdata.com/docs/use-timescale/latest/continuous-aggregates/about-continuous-aggregates)

### Inferences
- **Volume check:** 6–30 tables, perhaps 20–100 events per table per service, gives well under 100k rows per day per restaurant. Plain Postgres with a `(restaurant_id, ts)` index handles this easily. TimescaleDB adds convenience (`time_bucket`, CAggs, compression, retention policies) more than raw necessity. Recommendation: use the `timescale/timescaledb-ha` or `timescale/timescaledb` Docker image from day one. It is still "just Postgres", and you can drop the extension later.
- **SQLite:** good for the **edge device's** outbound buffer (events persisted locally until MQTT PUBACK) and for offline unit tests. Not recommended for the server because of concurrent writers, no LISTEN/NOTIFY, and weak time-series tooling.
- **Design principle:** keep an append-only `events` log (the source of truth from CV) plus a derived `table_sessions` table (one row per party occupancy, which analytics needs) and a `table_state` current-state table (what the dashboard reads). The ingest worker updates all three in one transaction.

**Example schema (PostgreSQL + TimescaleDB):**

```sql
CREATE EXTENSION IF NOT EXISTS timescaledb;

CREATE TABLE restaurants (
  id            uuid PRIMARY KEY DEFAULT gen_random_uuid(),
  name          text NOT NULL,
  timezone      text NOT NULL DEFAULT 'Asia/Kolkata',
  total_seats   int  NOT NULL,
  opening_hours jsonb,          -- {"mon":[["11:00","15:30"],["19:00","23:30"]],...}
  created_at    timestamptz NOT NULL DEFAULT now()
);

CREATE TABLE floors (             -- a restaurant can have multiple floor plans/areas
  id            uuid PRIMARY KEY DEFAULT gen_random_uuid(),
  restaurant_id uuid NOT NULL REFERENCES restaurants(id),
  name          text NOT NULL,
  width_px int, height_px int, background_url text
);

CREATE TABLE cameras (
  id            uuid PRIMARY KEY DEFAULT gen_random_uuid(),
  restaurant_id uuid NOT NULL REFERENCES restaurants(id),
  edge_device_id text NOT NULL,
  name          text,
  rtsp_url_enc  text,             -- encrypted; never sent to browser
  status        text NOT NULL DEFAULT 'unknown',   -- online/offline
  last_seen_at  timestamptz
);

CREATE TABLE dining_tables (
  id            uuid PRIMARY KEY DEFAULT gen_random_uuid(),
  restaurant_id uuid NOT NULL REFERENCES restaurants(id),
  floor_id      uuid REFERENCES floors(id),
  label         text NOT NULL,                 -- "T1"
  seats         int  NOT NULL,
  shape         text NOT NULL DEFAULT 'rect',  -- rect/circle
  x real, y real, w real, h real, rotation real,  -- floor-plan geometry (react-konva)
  section       text,                          -- waiter section / zone name
  active        boolean NOT NULL DEFAULT true
);

CREATE TABLE camera_table_zones (   -- polygon of the table in each camera's image
  camera_id uuid REFERENCES cameras(id),
  table_id  uuid REFERENCES dining_tables(id),
  polygon   jsonb NOT NULL,          -- [[x,y],...] normalised 0..1
  PRIMARY KEY (camera_id, table_id)
);

CREATE TABLE staff (
  id            uuid PRIMARY KEY DEFAULT gen_random_uuid(),
  restaurant_id uuid NOT NULL REFERENCES restaurants(id),
  name          text NOT NULL,
  role          text NOT NULL CHECK (role IN ('owner','manager','host','waiter','busser')),
  phone_e164    text,
  telegram_chat_id bigint,
  password_hash text,               -- or external auth id
  active        boolean NOT NULL DEFAULT true
);

CREATE TABLE staff_section_assignments (   -- who covers which tables this shift
  staff_id uuid REFERENCES staff(id),
  table_id uuid REFERENCES dining_tables(id),
  shift_date date NOT NULL,
  shift_name text NOT NULL,                -- lunch/dinner
  PRIMARY KEY (staff_id, table_id, shift_date, shift_name)
);

-- Current state (one row per table) -> what the live dashboard reads
CREATE TABLE table_state (
  table_id      uuid PRIMARY KEY REFERENCES dining_tables(id),
  state         text NOT NULL CHECK (state IN ('free','occupied','needs_cleaning','reserved','unknown')),
  since         timestamptz NOT NULL,
  guest_count   int,
  session_id    uuid,
  last_waiter_visit_at timestamptz,
  meal_stage    text,                 -- seated/ordered/eating/bill (if inferred)
  updated_at    timestamptz NOT NULL DEFAULT now()
);

-- One row per party occupying a table
CREATE TABLE table_sessions (
  id              uuid PRIMARY KEY DEFAULT gen_random_uuid(),
  restaurant_id   uuid NOT NULL,
  table_id        uuid NOT NULL REFERENCES dining_tables(id),
  seated_at       timestamptz NOT NULL,
  first_waiter_at timestamptz,         -- service response time = first_waiter_at - seated_at
  vacated_at      timestamptz,
  cleaned_at      timestamptz,         -- cleaning time = cleaned_at - vacated_at
  max_guests      int,
  avg_guests      real,
  waiter_visits   int DEFAULT 0,
  bill_amount     numeric(10,2),       -- optional POS join -> RevPASH
  source          text DEFAULT 'cv',   -- cv / manual correction
  dining_minutes  real GENERATED ALWAYS AS
                   (EXTRACT(EPOCH FROM (vacated_at - seated_at))/60) STORED
);
CREATE INDEX ON table_sessions (restaurant_id, seated_at);

-- Raw append-only CV event log (hypertable)
CREATE TABLE events (
  ts            timestamptz NOT NULL,
  event_id      uuid NOT NULL,                -- idempotency key from edge
  restaurant_id uuid NOT NULL,
  camera_id     uuid,
  table_id      uuid,
  type          text NOT NULL,   -- table_occupied, table_vacated, guest_count, waiter_visit,
                                 -- needs_cleaning, cleaned, camera_offline, hand_raise...
  confidence    real,
  payload       jsonb,
  PRIMARY KEY (event_id, ts)
);
SELECT create_hypertable('events', by_range('ts', INTERVAL '7 days'));
-- compression + retention (Community/TSL features)
ALTER TABLE events SET (timescaledb.compress, timescaledb.compress_segmentby = 'restaurant_id');
SELECT add_compression_policy('events', INTERVAL '30 days');
SELECT add_retention_policy('events', INTERVAL '365 days');

CREATE TABLE alerts (
  id            uuid PRIMARY KEY DEFAULT gen_random_uuid(),
  restaurant_id uuid NOT NULL,
  table_id      uuid,
  type          text NOT NULL,   -- unattended_table, needs_cleaning_too_long, long_wait_for_bill, camera_offline
  severity      smallint NOT NULL DEFAULT 1,
  level         smallint NOT NULL DEFAULT 0,  -- escalation level reached
  status        text NOT NULL DEFAULT 'open' CHECK (status IN ('open','acked','resolved','auto_resolved')),
  created_at    timestamptz NOT NULL DEFAULT now(),
  acked_by      uuid REFERENCES staff(id),
  acked_at      timestamptz,
  resolved_at   timestamptz,
  dedupe_key    text,            -- e.g. 'unattended:'||table_id||':'||session_id
  UNIQUE (dedupe_key)
);
CREATE TABLE alert_deliveries (  -- audit of every push/telegram/whatsapp send
  alert_id uuid REFERENCES alerts(id), channel text, staff_id uuid,
  sent_at timestamptz, delivered boolean, error text
);
CREATE TABLE push_subscriptions (staff_id uuid REFERENCES staff(id), endpoint text PRIMARY KEY,
  p256dh text, auth text, user_agent text, created_at timestamptz DEFAULT now());

-- Hourly occupancy rollup (continuous aggregate over events, or a scheduled job over sessions)
CREATE MATERIALIZED VIEW hourly_arrivals
WITH (timescaledb.continuous) AS
SELECT restaurant_id,
       time_bucket('1 hour', ts) AS bucket,
       count(*) FILTER (WHERE type = 'table_occupied')             AS parties_seated,
       sum((payload->>'guests')::int) FILTER (WHERE type='table_occupied') AS covers,
       count(*) FILTER (WHERE type = 'waiter_visit')               AS waiter_visits
FROM events GROUP BY restaurant_id, bucket;
SELECT add_continuous_aggregate_policy('hourly_arrivals',
  start_offset => INTERVAL '3 days', end_offset => INTERVAL '1 hour', schedule_interval => INTERVAL '15 minutes');
```

- Note: `table_sessions` is a normal table, not a hypertable, so its aggregates can be plain materialized views refreshed nightly, or simple SQL at query time (small data). For time-zone-correct "day x hour" heatmaps, bucket in the restaurant's local time (`time_bucket('1 hour', ts, 'Asia/Kolkata')` is supported in recent TimescaleDB versions; verify for the installed version).
- Keep a `source` column and allow **manual overrides** from the host UI ("mark free", "fix guest count"). These corrections are valuable labeled data for improving the CV model.

### Gaps
- I did not verify the exact TimescaleDB version in which `time_bucket` with a timezone argument plus CAgg support became stable. Check the docs for the installed version.
- No published benchmark on "TimescaleDB vs plain Postgres at restaurant-scale volumes". The inference about volume is back-of-envelope.

---

## 3. Frontend for floor plan (React/Next.js, SVG vs Konva/react-konva, live state, mobile staff view)

### Takeaway
Use a Next.js (App Router) or Vite+React app shipped as a PWA. Use react-konva for the manager's drag/resize/rotate floor-plan editor. For the live view, either reuse Konva in read-only mode or render plain SVG from the same table geometry. Plain SVG is simpler for colouring, timers and accessibility. Konva is browser-only, so in Next.js it must be loaded as a client-only dynamic component.

### Cited Findings
- "`react-konva` is a React canvas library for drawing complex 2D graphics"; every Konva shape (Rect, Circle, Text...) is a React component "with full event support"; supports `draggable` + `onDragEnd` to persist positions; it "works in the browser only" and is not supported in React Native — [Konva React docs](https://konvajs.org/docs/react/index.html)
- "The `react-konva` major version must match the React major version" (React 19 → latest react-konva; React 18 → `react-konva@18`) — [Konva React docs](https://konvajs.org/docs/react/index.html)
- Konva provides a `Transformer` component (resize/rotate handles) and Performance/Shape-caching guides — [Konva docs index](https://konvajs.org/docs/react/index.html) (linked sections, not read in detail)

### Inferences
- **Editor (manager, desktop/tablet):** react-konva `Stage` > `Layer` > table `Group` (Rect/Circle + Text label + seat dots) with `draggable` and a `Transformer`. Snap to a grid and save `x,y,w,h,rotation,shape,seats,section` to `dining_tables`. Load it with `next/dynamic(() => import('./FloorEditor'), { ssr: false })` because Konva needs `window`. An optional background image is a scanned floor plan or a CCTV still.
- **Live floor view (host tablet / wall TV):** colour by state, e.g. free = green, occupied = amber/red by elapsed time, needs-cleaning = purple/grey, unknown or camera offline = hatched. Each table shows the label, guest count / seats ("3/4"), elapsed timer (computed client-side from `since`, so the server doesn't push every second), "last waiter visit X min ago", and predicted "frees in ~12 min". A top occupancy bar shows "Tables 2/6 · Seated guests 6/24 · Capacity 25%". Capacity % = seated guests / total seats (or occupied tables / total tables; show both). Use a colour-blind-safe palette plus icons, not colour alone.
- **Staff (waiter) mobile view:** a list or cards of *my section's* tables sorted by urgency (open alerts first), with large "Ack" / "Done" buttons. Installable PWA so Web Push works on iOS (see section 4). A full-screen "kiosk" mode for the host tablet keeps the screen awake (Wake Lock API) and plays alert sounds. Browsers need one user gesture first to unlock audio autoplay.
- **State management:** TanStack Query for REST snapshots plus a small store (Zustand) updated by the SSE `EventSource`. UI: Tailwind + shadcn/ui is a common 2026 student-friendly choice (not sourced; preference).
- SVG vs canvas: under about 100 tables SVG performance is not a concern. Canvas (Konva) mainly helps the editor's hit-testing and transform handles.

### Gaps
- Did not read the Konva Transformer, touch-event and performance pages in full. Touch/pinch-zoom behaviour on tablets should be prototyped.
- No source compared Konva vs Fabric.js vs plain SVG for this use case.

---

## 4. Alert delivery (browser push, Telegram, WhatsApp India costs, smartwatch/pager, tablet sound) and escalation/acknowledgement

### Takeaway
Layer the channels, cheapest and fastest first: (1) on-screen plus sound on the host tablet via SSE; (2) Web Push to the assigned waiter's installed PWA, which requires Home-Screen install on iOS 16.4+; (3) a Telegram bot, free with about 1 msg/s per chat, as a fallback and for manager escalations; (4) WhatsApp Business API only if the owner insists. It is paid per delivered template message in India (utility about ₹0.115–0.145, marketing about ₹0.86–1.09), and from 1 Oct 2026 even utility and service messages inside the 24-hour window are charged beyond the free tier. Smartwatches get notifications for free by mirroring the phone's Telegram or Web Push notifications. Dedicated restaurant pagers are a hardware add-on.

### Cited Findings
- **Web Push on iOS:** supported for **Home Screen web apps on iOS/iPadOS 16.4+**. Not supported inside the Safari tab. A site cannot request push permission until it's added to the Home Screen. A "Don't Allow" denial is sticky — [Apple developer docs](https://developer.apple.com/documentation/usernotifications/sending-web-push-notifications-in-web-apps-and-browsers.md); [MoEngage iOS web push](https://moengage.com/docs/developer-guide/web-sdk/web-push/safari-web-push-for-i-os-and-i-pad-os); [Pushpad iOS requirements](https://pushpad.xyz/blog/ios-special-requirements-for-web-push-notifications)
- One vendor guide claims PWA push doesn't work in the EU after iOS 17.4. This is unverified and irrelevant for India — [MagicBell](https://www.magicbell.com/blog/pwa-ios-limitations-safari-support-complete-guide)
- **Telegram Bot API limits** (official FAQ): about **1 message/second per chat** (short bursts allowed, then HTTP 429); **20 messages/minute in a group**; about **30 messages/second** for bulk notifications. The Bot API has no usage fee. Paid broadcasts (beyond 30/s, up to 1000/s) cost 0.1 Stars per message — [Telegram Bots FAQ](https://core.telegram.org/bots/faq); [SleekFlow Telegram API 2026](https://sleekflow.io/blog/telegram-api)
- **WhatsApp pricing model:** per-message pricing since **1 July 2025**, charged on delivery by category (marketing, utility, authentication, service) and recipient country. User-to-business messages are free. Non-template messages are allowed only inside the 24-hour customer service window (CSW) — [Meta WhatsApp pricing docs](https://developers.facebook.com/documentation/business-messaging/whatsapp/pricing.md)
- **1 Oct 2026 change:** "Service messages beyond the free tier and utility messages sent in an open CSW become charged". The free tier is **1,000 delivered service messages per month per business phone number** (no rollover). Businesses without a payment method on file by 30 Sep 2026 may have service messages stop. INR billing for India launched 1 Jan 2026, and eligible accounts must migrate to INR "by December 31, 2026" — [Meta WhatsApp pricing docs](https://developers.facebook.com/documentation/business-messaging/whatsapp/pricing.md)
- **India rates (conflicting sources):** utility **₹0.115**/message per Free Press Journal and Montymobile, vs **₹0.145** (utility, authentication and service) per AiSensy. Marketing **₹0.8631** per one source vs **₹1.09** per AiSensy. The gap may be BSP markup, GST or a rate-card revision. Verify against Meta's official India rate card — [Free Press Journal](https://www.freepressjournal.in/tech/how-much-does-india-have-to-pay-for-whatsapp-messages-from-october-1); [Montymobile](https://montymobile.com/blogs/whatsapp-business-api-pricing-in-india-inr-rates-gst-and-the-2026-currency-migration-deadline); [AiSensy Oct 2026 update](https://m.aisensy.com/blog/whatsapp-pricing-update-october-2026/)
- Total WhatsApp API cost = Meta charges + BSP (Business Solution Provider) fees + 18% GST — [MyOperator India 2026](https://myoperator.com/blog/whatsapp-business-api-pricing-india-2026)

### Inferences
- **Rough WhatsApp cost for staff alerts:** staff alerts are business-initiated, so they need **utility templates**. A busy restaurant with about 150 alerts/day × 30 days = 4,500 messages × ₹0.115–0.145 ≈ **₹520–650/month** plus 18% GST plus BSP markup. That is affordable but non-zero, and needs Meta business verification, template approval and a dedicated number. Telegram does the same for ₹0 with a simpler setup, so it is the better student-project default. WhatsApp can be a paid add-on later.
- **Escalation policy (stored per restaurant, evaluated by the scheduler every ~15 s):**
  - Level 0 (t=0): alert created, shown on the host tablet with a chime, and pushed to the assigned waiter (Web Push, with Telegram as fallback if no push subscription).
  - Level 1 (t+2 min un-acked): repeat to the waiter plus notify the host, with a louder or different sound.
  - Level 2 (t+5 min): notify the manager via Telegram (optionally WhatsApp).
  - Auto-resolve when the underlying condition clears (e.g. a CV `waiter_visit` event at that table closes "unattended table"). This is the main advantage of CV: acknowledgement can be *implicit*.
  - **Ack** via a button in the PWA notification (Notification `actions`), an inline keyboard button in Telegram (`callback_query`), or a tap on the tablet. Store `acked_by` and `acked_at` for service-response KPIs.
  - De-duplicate with `dedupe_key` (one open alert per table/session/type), add cooldowns, and use quiet hours outside opening times.
- **Example alert rules (configurable thresholds):** party seated and no waiter visit for 3 min ("greet"), no waiter visit for 12 min during the meal, table `needs_cleaning` for more than 4 min while the queue is non-empty, guests seated more than P90 dining time ("check on bill"), camera or edge offline for more than 60 s.
- **Smartwatch/pager:** Wear OS and Apple Watch mirror phone notifications from Telegram or an installed PWA, so no separate integration is needed. Long-range restaurant staff pagers (e.g., LRS, Retekess) usually take serial/HTTP triggers. Treat them as an optional hardware integration. I did not research APIs.
- **Tablet sound:** use the Web Audio API with distinct tones per severity. A user gesture is required once per session to unlock audio (browser autoplay policies). The Wake Lock API keeps the screen on.

### Gaps
- Meta's official India rate card numbers could not be retrieved directly. Figures come from secondary (BSP/press) sources and conflict.
- Did not verify current Android Chrome Web Push delivery reliability under Doze / battery optimisation on budget Android phones common among Indian waitstaff. This should be field-tested.
- Restaurant pager APIs not researched.

---

## 5. Queue / "which table frees first" prediction

### Takeaway
Start with an empirical, conditional "expected remaining time" estimate: E[T − t | T > t], computed from historical dining durations bucketed by party size and daypart (and meal stage if CV or POS can infer it). Rank occupied tables by it. Academic work found linear regression adequate for turn-time prediction, with survival (proportional-hazards) models giving only incremental gains. Gradient boosting or survival models (Cox PH, or LightGBM/XGBoost with AFT loss) are a phase-2 upgrade once a few thousand sessions are logged.

### Cited Findings
- A Penn State study (Legg, Tang, Hancer, Slevitch) compared linear regression with five proportional-hazards survival models for dine-in turn-time prediction on simulated data. Linear regression performed adequately, and some survival models gave **incremental** improvements. The authors recommend survival models for operators with established revenue-management systems seeking incremental gains. The stated rationale is that survival analysis handles time-processes and time-varying variables — [Penn State publication](https://pure.psu.edu/en/publications/using-survival-modeling-for-turn-time-predictions-in-foodservice-/); [Journal of Foodservice Business Research](https://informahealthcare.com/doi/abs/10.1080/15378020.2018.1534529)
- A UCF study on a casual full-service chain found **meal period and party size had a statistically significant impact on meal duration**, and built a regression model to help managers manage turnovers — [UCF STARS](https://stars.library.ucf.edu/scopus2010/5520)
- OpenTable reports guests typically spend **about 50–80 minutes** dining, with an average turnover rate "around three" per service, varying by restaurant — [OpenTable IE: table turnover](https://opentable.ie/restaurant-solutions/resources/restaurant-table-turnover/)
- A USPTO patent filing describes predicting table availability from the profiles/habits of currently seated diners — [USPTO 10990909](https://image-ppubs.uspto.gov/dirsearch-public/print/downloadPdf/10990909)

### Inferences
- **Phase 1 (no ML, works from week 2):** for each (party_size_bucket {1–2, 3–4, 5+}, daypart {lunch, dinner, weekend}) keep the empirical distribution of completed `dining_minutes` (Kaplan–Meier if you also include still-open sessions as censored). For a table seated `t` minutes ago, remaining = median(T | T > t) − t, which is easy in SQL or pandas. Cold start: use the OpenTable 50–80 min prior, or a manager-entered "typical dining time", blended with observed data (Bayesian shrinkage by sample count).
- **Meal-stage signals boost accuracy:** CV-detectable cues (plates present or cleared, bill folder or card machine visible, guests standing or putting on jackets, waiter visit count) or POS events (order fired, bill printed, payment) act as strong time-varying covariates. "Bill requested" usually means the table frees within minutes, so it overrides the statistical estimate.
- **Phase 2 (ML):** one row per (session, snapshot every 5 min) with features elapsed_min, party_size, daypart, weekday, table_seats, waiter_visits_so_far, minutes_since_last_visit, stage flags and current occupancy %. Target: remaining minutes. Train LightGBM or XGBoost (regression, or `survival:aft` objective), or `lifelines` CoxPH / `scikit-survival` gradient-boosted survival. Evaluate with MAE on remaining time and with ranking accuracy ("did the table we predicted first actually free first?"). Retrain weekly in the scheduler.
- **Host queue view:** list of occupied tables sorted by predicted free time, with a confidence band (P25–P75). Waiting parties are matched by party size to suitable table capacity (do not seat 2 at a 6-top if a 2-top frees in 5 min). Quoted wait for walk-ins = predicted free time of the k-th suitable table + cleaning time (median `cleaned_at − vacated_at`).

### Gaps
- No large real-world (non-simulated) public dataset or study of dining-duration prediction was found. The Penn State comparison used simulated data.
- No India-specific dining-duration benchmarks were found.

---

## 6. Analytics (peak heatmap, footfall, turnover, RevPASH, service KPIs) and staffing recommendations; charting/BI tools

### Takeaway
Derive all weekly KPIs from `table_sessions` and `events` with SQL: day x hour heatmap of covers and occupancy, footfall (covers), turns per table, average/P90 dining time, time-to-first-waiter-visit, cleaning time, and alert ack time. Add RevPASH if bill amounts are available from the POS. Turn demand into staffing with a covers- or tables-per-server ratio (about 1 server per 4–5 tables full service, 3–4 casual, about 3 fine dining), and optionally validate with an Erlang-C (M/M/c) model per 15–60 minute slot. Chart with Apache ECharts (native heatmap) or Recharts in-app. Metabase OSS (AGPL) or Grafana is a zero-code internal alternative.

### Cited Findings
- **RevPASH** = Total Revenue ÷ (Seats × Hours Open), equivalently Seat Occupancy × Average Check. Example: a 50-seat restaurant with a 4-hour dinner and $4,000 revenue → 200 seat-hours → **$20 RevPASH**. Track it by daypart and weekday "for at least a month before making staffing changes". High-RevPASH shifts can support more labour — [7shifts RevPASH](https://www.7shifts.com/blog/revpash-for-restaurants/)
- RevPASH is credited to Sherri Kimes (late 1990s). An academic critique argues that folding seats and hours together makes it hard to see which revenue driver changed — [SiteMinder](https://www.siteminder.com/r/revpash/); [Hospitality Net critique](https://www.hospitalitynet.org/opinion/4117170.html); [J. Revenue & Pricing Mgmt paper](https://doi.org/10.1057/s41272-023-00446-6)
- Table turns = how many times a table is used in a service period (a 4-top seated three times at dinner = 3 turns) — [7shifts](https://www.7shifts.com/blog/revpash-for-restaurants/). Average turnover is around 3 with 50–80 min dining — [OpenTable IE](https://opentable.ie/restaurant-solutions/resources/restaurant-table-turnover/)
- **Server ratios:** about 1 server per 4–5 tables (full service); 3–4 tables "pretty standard" in casual dining per one source vs 5–6 per another; about 3 (or 2–3) tables in fine dining; about 12 tables per server for self-service; one guide uses 15–16 customers per server at a point in time for lunch. Lower ratios apply for complex menus or tableside service, and higher ones when bussers or runners help — [Oysterlink: how many servers](https://oysterlink.com/spotlight/how-many-servers-should-a-restaurant-have); [Qwick staffing guide](https://qwick.com/blog/restaurant-staffing-guide); [Epos Now](https://www.eposnow.com/us/resources/how-many-members-of-staff-do-i-need-in-my-restaurant/); [Pizza Today](https://pizzatoday.com/news/2009-november-crunching-numbers/130016/)
- **Erlang C (M/M/c):** gives the probability an arrival waits and the mean wait given arrival rate λ, service rate μ and c servers. Stability requires ρ = λ/(cμ) < 1. Square-root staffing approximates c ≈ R + β√R. Erlang C assumes no abandonment (Erlang A adds it) — [Wikipedia M/M/c](https://en.wikipedia.org/wiki/M/M/c_queue); [Rossetti queueing appendix](https://rossetti.github.io/RossettiArenaBook/app-qts1sb2.html); [Technion QED lecture](https://serveng.technion.ac.il/files/Lectures/QED_lecture_Erlang_B_C.pdf)
- A 2025 canteen study used Erlang C per 15-minute slot (34 slots) to find the minimum servers keeping the mean wait ≤ 3 min, cross-checked with discrete-event simulation, and noted steady-state Erlang C can miss short bursts — [IEOM 2025 proceedings](https://ieomsociety.org/proceedings/bangladesh2025/81.pdf). Open-source "TableFlow" models a restaurant floor as M/M/c with a cost model and SimPy validation — [GitHub tableflow](https://github.com/shamsadr/tableflow)
- **Charting:** ECharts offers heatmap and calendar heatmap with Canvas/WebGL rendering and suits 100k+ points. Recharts is SVG-based, the "practical default" for simple React dashboards, and better under about 10k points. No Recharts heatmap component was confirmed. Sources are low-rigor comparison blogs — [wpDataTables React chart comparison](https://wpdatatables.com/react-chart-libraries/); [LogRocket React chart libraries](https://blog.logrocket.com/top-8-react-chart-libraries); [npm-compare](https://npm-compare.com/echarts-for-react,react-chartjs-2,recharts)
- **Metabase:** Open Source Edition is AGPL, free, unlimited users, and self-hostable. Static embedding requires keeping the "Powered by Metabase" logo. Interactive embedding, sandboxing and SSO (SAML/JWT) are paid. Third-party sources disagree on embedding terms — [Metabase license](https://metabase.com/license); [Metabase: open source or cloud](https://www.metabase.com/articles/start-free-open-source-or-cloud)

### Inferences
- **KPI definitions (from `table_sessions`):**
  - Footfall/covers per hour = Σ guests of sessions seated in that hour. Parties = count of sessions.
  - Occupancy % (time-weighted) = Σ occupied seat-minutes ÷ (seats × minutes open) per hour. Occupied *table*-minutes can be shown alongside. This is the CV-native analogue of RevPASH when revenue is missing ("seat-hour utilisation").
  - Table turns per service = sessions ÷ active tables in that service period.
  - Avg/median/P90 dining time = `vacated_at − seated_at`. Medians resist CV glitches.
  - Service response time = `first_waiter_at − seated_at` (greet time). Also median gap between waiter visits, and alert ack time = `acked_at − created_at`.
  - Table reset time = `cleaned_at − vacated_at`. Idle-while-queue minutes = free-but-dirty time while guests were waiting.
  - Seat utilisation per party = guests ÷ table seats (detects 2 people at 6-tops and informs table-mix decisions).
  - RevPASH = revenue ÷ (seats × hours), only if POS bill totals are linked to sessions. Otherwise show "covers per seat-hour".
- **Heatmap SQL sketch:**
  ```sql
  SELECT extract(isodow FROM seated_at AT TIME ZONE 'Asia/Kolkata') AS dow,
         extract(hour   FROM seated_at AT TIME ZONE 'Asia/Kolkata') AS hr,
         count(*) / count(DISTINCT date_trunc('day', seated_at AT TIME ZONE 'Asia/Kolkata'))::float AS avg_parties,
         sum(max_guests)::float / count(DISTINCT date_trunc('day', seated_at AT TIME ZONE 'Asia/Kolkata')) AS avg_covers
  FROM table_sessions
  WHERE restaurant_id = $1 AND seated_at >= now() - interval '28 days'
  GROUP BY 1,2;
  ```
  (Averaging per weekday over 4+ weeks smooths noise. The denominator should count days the restaurant was open in that dow/hour; this sketch is simplified.)
- **Staffing recommendation (simple, explainable, the default):**
  1. Forecast covers or occupied tables per hour for next week = trailing 4-week average for the same weekday-hour (optionally weighted toward recent weeks, plus manual adjustments for festivals or holidays).
  2. Servers needed per hour = ceil(forecast occupied tables ÷ tables-per-server target), using 4–5 for casual or full service as the editable default, with a floor of 1 per open section.
  3. Merge hourly needs into shift blocks (e.g., lunch 12–15, dinner 19–23, plus a peak "mid-shift" 20–22). Output: "Sat dinner: 4 waiters (peak 20:00–21:30 needs 5 → add 1 split shift)".
  4. Feedback loop: if median greet time or alert ack time exceeded target in a slot last week, flag that slot as understaffed regardless of ratio.
- **Erlang-C option (advanced/academic flavour):** treat "service requests" (greets, order taking, bill requests, i.e. waiter-visit-worthy events) as arrivals λ per slot, mean handling time 1/μ from observed waiter-visit dwell, and target, e.g., P(wait > 2 min) < 20%. Solve for the minimum c per 15–60 min slot (e.g., `pyworkforce` or a 20-line Python Erlang-C function). Caveat: table service is not a pure M/M/c queue because waiters are tied to sections and service is non-preemptive with bursty arrivals, so present it as a sanity check next to the ratio method. Simulation (SimPy) is the more faithful check, per the canteen study.
- **Tooling choice:** build the 4–6 core charts in-app with ECharts (`echarts-for-react`): day x hour heatmap, covers per day bar, dining-time histogram/box, greet-time trend, turns per table bar, and the staffing table. This keeps one UI and role-based access. Add Metabase OSS or Grafana OSS on the same server, internal only, for the team's ad-hoc SQL exploration rather than as the customer UI. Embedding Metabase in a commercial product brings logo and licensing caveats.
- **Weekly report:** a scheduler job each Monday 06:00 IST builds a summary (top peak slots, turns, median dining/greet times, staffing suggestion) and sends it to managers via Telegram, email, or a PDF/HTML page.

### Gaps
- No primary source for "covers per waiter" norms specific to Indian restaurants. The ratios cited are US/UK-oriented blog guidance, so treat them as editable defaults.
- Grafana's licence (believed AGPLv3 since 2021) and Grafana-vs-Metabase fit were not verified in this session.
- No independent benchmark of Recharts vs ECharts heatmaps. Recharts heatmap support was not confirmed.

---

## 7. Auth and multi-user roles (manager, host, waiter)

### Takeaway
Use simple self-hosted auth with role-based access control in the FastAPI backend: JWT access tokens (short-lived) plus a refresh token in an httpOnly cookie, or a self-hosted IdP if SSO is wanted. Use roles owner/manager/host/waiter/busser scoped per restaurant, with waiter data filtered to their assigned section. I gathered no new 2026 sources specifically for this item; recommendations below are design inferences.

### Cited Findings
- Metabase OSS lacks SSO via SAML/JWT and data sandboxing (paid features), which matters if Metabase is exposed to restaurant users rather than kept internal — [Metabase license](https://metabase.com/license)

### Inferences
- **Role matrix (suggested):**
  - Owner/Manager: everything in their restaurant(s): floor editor, camera/zone setup, thresholds, staff management, analytics, staffing suggestions, alert escalation target.
  - Host: live floor view, queue/waitlist, seat/mark-free/mark-cleaned overrides, ack alerts. No analytics settings or camera config.
  - Waiter/Busser: own section's tables and alerts, ack/resolve, mark cleaned. Mobile PWA only.
  - Edge device: separate machine credential (MQTT username/password or client certificate per device, with Mosquitto ACLs restricting it to `rt/{its_restaurant_id}/#`). Never a user JWT.
- **Implementation options for a small team:** (a) FastAPI's OAuth2 password flow with `pwdlib`/argon2 hashing plus PyJWT, with a `restaurant_id` and `role` claim and a FastAPI dependency `require_role("manager")` (simplest); (b) a library such as `fastapi-users`; (c) a self-hosted IdP (Keycloak, Authentik, Zitadel) only if SSO or multi-tenant SaaS becomes a goal. Waiters on shared tablets can use a 4–6 digit PIN login bound to a device that the manager registered, which is common in POS systems.
- **Multi-tenancy:** every table carries `restaurant_id`. Enforce it in every query (or Postgres Row-Level Security with `SET app.restaurant_id`). SSE channels are per restaurant and the server filters per role, so waiters only receive events for their section.
- **Privacy (India DPDP Act 2023):** the dashboard should never stream raw CCTV to the cloud. Only events, plus optionally blurred snapshots on demand for managers. Keep RTSP credentials encrypted, and keep staff phone numbers or Telegram IDs as personal data with consent. (Legal specifics out of scope; flagged for the privacy researcher.)

### Gaps
- No sources were gathered this session on FastAPI auth libraries' 2026 maintenance status (e.g., `fastapi-users` maintenance mode) or on PIN-login patterns. Verify before choosing.
- DPDP Act obligations for staff-monitoring analytics (waiter response times are effectively employee performance data) were not researched here.
