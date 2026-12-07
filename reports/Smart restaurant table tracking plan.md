# Turn Your Existing CCTV Into a Live Floor Manager

You can build the system from the reel with free, open-source parts. Split the job across two machines. **A small AI computer at the restaurant** (an "edge box", about ₹30–35k) reads your existing CCTV, finds people, and decides each table's state. **Your DreamHost server** only stores those results, serves the dashboard, and passes on the already-annotated video. That split is necessary: **DreamHost's VPS and DreamCompute plans have no GPU** ([DreamHost VPS](https://www.dreamhost.com/hosting/vps/); [DreamCompute billing](https://help.dreamhost.com/hc/en-us/articles/217744568)), and renting a cloud GPU in India costs about ₹21,600 or more each month at ₹30/hour ([E2E GPU cloud](https://www.e2enetworks.com/gpu-cloud)). Every feature in the reel comes down to four ideas. You draw an outline (a "polygon") around each table in the camera image. A detector counts the people whose feet fall inside that outline. A timer runs for each table. A small rule engine, called a "state machine", moves each table from free to occupied to needs-cleaning and back. Recent hobby projects such as TableSense and TableVision use exactly this design ([TableSense](https://github.com/KaranRay1/tablesense); [TableVision](https://github.com/viwe-monai/TableVision)), and commercial tools sell the same thing for about **$35 per camera per month** ([FlowLinks](https://www.flowlinks.ai/restaurants-cafes/table-turnover)). One or two people can get a working single-restaurant pilot with dashboard and alerts in roughly **10–12 weeks** (my estimate, not a sourced benchmark). The hard parts are telling waiters apart from guests, recognising a dirty table, and handling privacy. Model choice matters much less. The "ServvOS" product from the reel has no public web presence, so this plan rebuilds its features from first principles and from published projects ([search result: unrelated ServOS Linux](https://linux.softpedia.com/get/Linux-Distributions/ServOS-Black-Stallion-103588.shtml)).

---

## One edge box sees, DreamHost shows: the architecture in one picture

Each part of the system has one job. The **cameras and DVR/NVR** you already own produce video. The **edge box** at the restaurant does all the "seeing": it detects people about 5 times per second, follows each person over time, decides each table's state, draws the green and red outlines, and sends two things to the cloud. The first is a stream of tiny text messages ("Table 4 became occupied, 3 guests, 14:02:11"). The second is the annotated video, sent only while someone is watching. The **DreamHost server** receives those messages, saves them in a database, pushes live updates to every open dashboard, runs the alert timers and weekly reports, and relays the video to browsers.

Edge-first is the right call for three reasons. First, **bandwidth and cost**: running AI in the cloud means uploading every raw camera feed all day, and cloud GPU time at ₹30/hour or more costs more each month than a one-time edge box ([E2E GPU cloud](https://www.e2enetworks.com/gpu-cloud)). Second, **reliability**: if the internet drops, the edge keeps tracking tables and stores events locally until the link returns. Third, **privacy**: raw video never has to leave the building, which fits India's data-minimisation rules ([PIB DPDP Rules](https://static.pib.gov.in/WriteReadData/specificdocs/documents/2025/nov/doc20251117695301.pdf)). Production builds also run locally by preference; SciForce's system for a ~1,200-location chain treats cloud processing as the option that "needs extra DevOps/MLOps" ([SciForce](https://dev.to/sciforce/optimizing-multi-zone-restaurant-service-with-computer-vision-for-hospitality-1ha8)).

```mermaid
flowchart LR
  subgraph R["Restaurant - local network"]
    CAM["Existing CCTV cameras"] --> DVR["DVR / NVR<br/>RTSP switched on"]
    DVR --> RS["go2rtc restreamer<br/>one link per camera"]
    subgraph EDGE["Edge AI box"]
      DET["Step 1: Person detector<br/>YOLO26 or RF-DETR at 5 FPS"] --> TRK["Step 2: Tracker<br/>ByteTrack gives each person an ID"]
      TRK --> ZONE["Step 3: Table zones<br/>one outline per table"]
      ZONE --> SM["Step 4: Table state machine<br/>timers, guest count, waiter visits"]
      SM --> BUF["Event outbox<br/>SQLite buffer if internet drops"]
      ZONE --> DRAW["Overlay painter<br/>green / red / amber outlines + timers"]
      DRAW --> ENC["H.264 video encoder"]
    end
    RS --> DET
  end
  BUF -- "events: a few KB per minute" --> TS(("Tailscale<br/>private tunnel"))
  ENC -- "annotated video, only while someone watches" --> TS
  subgraph DH["DreamHost VPS - no GPU"]
    MQ["Mosquitto<br/>message broker"] --> ING["Ingest worker"]
    ING --> DB[("Postgres + TimescaleDB")]
    ING --> VK["Valkey live bus"]
    VK --> API["FastAPI backend<br/>REST + live push"]
    DB --> API
    SCH["Scheduler<br/>alert escalation + weekly report"] --> DB
    MTX["MediaMTX<br/>video relay"]
    CADDY["Caddy<br/>HTTPS front door"]
  end
  TS --> MQ
  TS --> MTX
  API --> CADDY
  CADDY --> HOST["Host tablet<br/>floor plan + queue"]
  CADDY --> MGR["Manager phone / laptop<br/>analytics"]
  CADDY --> WAIT["Waiter phone app<br/>alerts"]
  MTX -- "WebRTC live video" --> MGR
  MTX -- "WebRTC live video" --> HOST
  SCH --> TG["Telegram bot<br/>manager escalation"]
```

### A plain-English glossary before going further

| Term | What it means here |
|---|---|
| **RTSP** | The video "link" your DVR/NVR provides, like `rtsp://user:pass@192.168.1.50:554/...`. Your AI program opens it like a file. |
| **Edge box** | A small computer in the restaurant that runs the AI, so video never has to go to the internet. |
| **Detector** (YOLO26, RF-DETR) | An AI model that draws a box around every person (and cup or plate) in a frame. |
| **Tracker** (ByteTrack) | Gives each person a stable ID number across frames, so "person 17" is the same person over time. |
| **Polygon zone** | The outline you click around each table once. A person "belongs" to a table if their feet fall inside it. |
| **State machine** | A small rule book: "if the table is FREE and a guest stays 30 s, it becomes OCCUPIED". |
| **MQTT** | A lightweight messaging system the edge box uses to send table updates to the cloud. |
| **SSE** | "Server-Sent Events": how the server pushes live updates to the dashboard in the browser. |
| **WebRTC** | The technology browsers use for live video with under one second of delay. |

---

## Every reel feature reduces to zones, timers and a state machine

Each feature from the reel uses the same core: people are detected, each person is matched to the table whose outline contains their feet, and a per-table timer and rule book turn those raw counts into steady states. The table below explains each feature; the next three subsections cover the three hard parts.

| Feature | What staff see | How it works, in plain English | Under the hood | Difficulty |
|---|---|---|---|---|
| **Table outline: green = free, red = occupied** | Coloured outline over each table in the video and on the floor plan | A table turns red only after at least one guest has stayed inside its outline for 20–30 s. It turns back only after the outline has been empty for 60–120 s, so a waiter walking past or a guest going to the washroom does not flip it. | `supervision.PolygonZone` with the BOTTOM_CENTER (feet) anchor and built-in debounce ([supervision docs](https://supervision.roboflow.com/latest/detection/tools/polygon_zone/)); temporal filtering against flicker ([IJRASET](https://www.ijraset.com/research-paper/real-time-restaurant-table-occupancy-monitoring-system)) | Easy |
| **Seated timer** | "T4 · 23 min" | When a table becomes OCCUPIED, the system saves `seated_at`. The browser counts up from it, so the server does not have to send an update every second. | `table_state.since` column; timer runs in the browser | Easy |
| **Guest count** | "3 guests" | The system counts non-staff people inside the outline every frame and takes the **median over 5–10 s**, so one blocked frame does not drop the count. | Sliding-window median of the per-frame count | Easy–medium |
| **5-minute "no waiter yet" alert** | Table flashes, tablet chimes, waiter's phone buzzes | A timer starts at seating. A "waiter visit" means a person classified as staff stands inside or next to the outline for 2–3 s. If no visit happens within 5 min, an alert fires. When a waiter arrives, the alert closes itself. | Staff-vs-guest classifier plus a dwell rule (see below); SciForce cut response times from over 5 min to under 2 with this kind of alert ([SciForce](https://dev.to/sciforce/optimizing-multi-zone-restaurant-service-with-computer-vision-for-hospitality-1ha8)) | **Hard** (needs the waiter-vs-guest classifier) |
| **"Vacated but not cleaned" alert** | Amber outline plus a busser alert | After guests leave, the system checks the tabletop for plates, cups or bottles, or compares it with a saved photo of the clean table. If it looks dirty, the table becomes NEEDS_CLEANING. It returns to FREE only after staff visit and the table looks clean. | COCO tableware classes or a custom clean/dirty classifier, plus a clean-reference image diff ([TableSense](https://github.com/KaranRay1/tablesense)) | **Hard** |
| **Host / queue view: "which table frees first"** | Occupied tables sorted by predicted free time, e.g. "T6 ~8 min" | For each table the system estimates remaining time from how long similar parties (same size, same lunch or dinner slot) usually stay. A cleaning-time buffer is added. Until you have history, it uses the typical 50–80 min dining time. | Conditional remaining time from past `table_sessions` ([OpenTable](https://opentable.ie/restaurant-solutions/resources/restaurant-table-turnover/)); party size and meal period drive duration ([UCF study](https://stars.library.ucf.edu/scopus2010/5520)) | Medium |
| **Live occupancy overlay** | "Tables 4/7 · Guests 11/28 · Capacity 39%" | Tables occupied ÷ total tables; guests seated ÷ total seats; capacity % = seated guests ÷ total seats | Simple sums over `table_state` and `dining_tables.seats` | Easy |
| **Live floor-plan dashboard** | Bird's-eye map of the restaurant with coloured tables, timers, counts and alerts | The manager drags table shapes onto a floor map once. The live view recolours them whenever an update arrives. | react-konva editor ([Konva](https://konvajs.org/docs/react/index.html)), SVG live view, FastAPI SSE push ([FastAPI SSE](https://fastapi.tiangolo.com/tutorial/server-sent-events/)) | Medium |
| **Weekly analytics: peak hours, footfall, staffing** | Day × hour heatmap, covers per day, turns per table, recommended waiters per shift | Every seating and leaving is logged. A Monday-morning job averages the last 4 weeks per weekday-hour and converts busy tables into waiter counts at about 1 waiter per 4–5 tables. | SQL over `table_sessions`, ECharts heatmap; staffing ratio from industry guides ([Oysterlink](https://oysterlink.com/spotlight/how-many-servers-should-a-restaurant-have)) | Medium |
| **Live annotated video in the cloud dashboard** | The reel-style video with outlines, viewable from anywhere | The edge box draws the overlays, compresses the video, and pushes it to MediaMTX on DreamHost. MediaMTX relays it to the browser over WebRTC. | MediaMTX WebRTC/WHEP ([MediaMTX](https://mediamtx.org/docs/usage/webrtc-specific-features)) | Medium |

### The table state machine is the heart of the system

The state machine is the most important piece of code you will write, and it involves no AI at all. It only reads the smoothed counts and staff visits that the vision layer produces. TableSense calls this layer "pure logic, no CV" and treats the resulting event log as "the core data product" ([TableSense](https://github.com/KaranRay1/tablesense)). That design lets you test the rules without any video. The thresholds below are suggested starting values to tune on your own footage; no public source gives the values commercial products use. Two rules matter most. **Measure time with the clock, not by counting frames**, because RTSP streams drop frames. And add an **UNKNOWN** state for when a camera freezes, so a dead feed does not fire false "vacated" or "waiting" alerts ([supervision docs](https://supervision.roboflow.com/latest/detection/tools/polygon_zone/)).

```mermaid
stateDiagram-v2
    [*] --> FREE
    FREE --> OCCUPIED: 1 or more guests in zone for 20-30 s
    OCCUPIED --> SERVED: waiter stands at table 2-3 s
    OCCUPIED --> WAITING_FOR_SERVICE: 5 min and no waiter visit
    WAITING_FOR_SERVICE --> SERVED: waiter visit, alert auto-closes
    SERVED --> WAITING_FOR_SERVICE: optional, no visit for 15 min
    OCCUPIED --> VACATED: zone empty for 60-120 s
    WAITING_FOR_SERVICE --> VACATED: zone empty for 60-120 s
    SERVED --> VACATED: zone empty for 60-120 s
    VACATED --> NEEDS_CLEANING: plates or cups seen, or table differs from clean photo
    VACATED --> FREE: tabletop looks clean
    NEEDS_CLEANING --> FREE: staff visit, then clean for 10-20 s
    FREE --> UNKNOWN: camera feed lost
    UNKNOWN --> FREE: feed back, re-evaluate
    note right of NEEDS_CLEANING
        Amber outline + busser alert.
        Escalates if still dirty after N min.
    end note
    note left of UNKNOWN
        Any state can enter UNKNOWN.
        Staff can manually override any state.
    end note
    classDef green fill:#2e7d32,color:#fff
    classDef red fill:#c62828,color:#fff
    classDef amber fill:#f9a825,color:#000
    classDef grey fill:#757575,color:#fff
    class FREE green
    class OCCUPIED, WAITING_FOR_SERVICE, SERVED red
    class VACATED, NEEDS_CLEANING amber
    class UNKNOWN grey
```

The **exit timer is deliberately longer than the enter timer**. A table should become occupied fairly quickly (20–30 s), but it should only become free after a longer quiet period (60–120 s). Otherwise a waiter standing between the camera and the guests would "empty" the table for a few seconds and reset the seated timer. For the same reason, **never tie a table's state to one tracker ID surviving**. Count the people in the outline each frame and smooth that count. An ID swap then changes nothing at the table level ([Roboflow trackers evaluation](https://trackers.roboflow.com/latest/evaluations/results/)).

### Telling waiters from guests is the hardest problem

The 5-minute alert depends on one question: was that person at the table a waiter? An off-the-shelf detector only outputs "person". A patent on staff detection notes that generic classifiers "often fail to separate staff from customers when the uniform isn't learned" ([USPTO 12548217](https://image-ppubs.uspto.gov/dirsearch-public/print/downloadPdf/12548217)). SciForce's production system solved this with **uniform recognition plus movement patterns**: staff walk from the kitchen to many tables, while guests sit still ([SciForce](https://dev.to/sciforce/optimizing-multi-zone-restaurant-service-with-computer-vision-for-hospitality-1ha8)). For your build, train a small custom detector with two classes (`staff` and `guest`) on 300–800 frames from your own cameras. This works especially well if your staff wear a consistent uniform, as most Indian chain and QSR outlets do. Add behaviour rules on top: a person who stands, moves between several tables in 10 minutes, or enters through the kitchen door is staff. Until that classifier exists, a cheap stand-in is to compare the colour of the torso area with the uniform colour. It breaks under warm restaurant lighting, so use it only to get started. Public Roboflow Universe datasets with guest, staff and table labels, such as RestoInsight-Detection, can seed the labelling ([RestoInsight](https://universe.roboflow.com/cctv-ql3ww/restoinsight-detection)).

### Detecting a dirty table needs a second check after guests leave

A person detector cannot tell a cleared table from a messy one. TableSense found that adding a **tabletop-versus-clean-reference check raised accuracy on quickly cleared tables from 53% to 85%** on stock footage ([TableSense](https://github.com/KaranRay1/tablesense)). The robust recipe has three parts, and the dirty check runs only after the guests have left, so diners' hands and arms do not cause false alarms. First, detect standard COCO tableware classes (cup, bowl, bottle, wine glass, cutlery) inside the tabletop outline. Second, compare the tabletop with a saved photo of the clean table. Third, over time, train a custom clean/dirty classifier on crops of your own tables. Indian thalis, steel tumblers and katoris are poorly covered by standard COCO classes, so your own labelled examples pay off here. Several public "dirty table" datasets exist on Roboflow Universe, but none publishes accuracy figures ([Table Status Tracking](https://universe.roboflow.com/jose-gabriel-islas/table-status-tracking); [table_cleanliness](https://universe.roboflow.com/acv-sxx8d/table_cleanliness-4plxd)).

### Alerts escalate on timers and close themselves when a waiter shows up

An alert nobody acknowledges is useless, and an alert that fires wrongly is worse. The recommended pattern sends alerts through cheap, fast channels first and escalates on timers. Computer vision has one advantage here: **the alert can close itself** when the camera sees a waiter arrive, so staff do not need to tap anything. Every alert gets a de-duplication key (one open alert per table, per visit, per alert type), so a table does not buzz the same waiter repeatedly.

```mermaid
flowchart TD
  A["Guests seated<br/>5-minute timer starts"] --> B{"Waiter visit<br/>within 5 min?"}
  B -- Yes --> OK["No alert<br/>log greet time for analytics"]
  B -- No --> L0["LEVEL 0<br/>Host tablet: chime + flashing table<br/>Assigned waiter: phone push"]
  L0 --> C{"Waiter visits or<br/>taps Ack within 2 min?"}
  C -- Yes --> RES["Alert closed<br/>log response time"]
  C -- No --> L1["LEVEL 1<br/>Repeat to waiter + alert host<br/>louder, different tone"]
  L1 --> D{"Resolved within<br/>3 more min?"}
  D -- Yes --> RES
  D -- No --> L2["LEVEL 2<br/>Telegram message to manager"]
  L2 --> E["Stays open until waiter visit<br/>or manager closes it"]
  F["Table vacated + looks dirty"] --> G["Cleaning alert to busser<br/>same Level 0-1-2 ladder"]
  G --> H{"Clean for 10-20 s<br/>after staff visit?"}
  H -- Yes --> RES
```

For delivery channels, **Telegram bots are free**, with a limit of about one message per second per chat ([Telegram Bots FAQ](https://core.telegram.org/bots/faq)). **Web Push** to an installed phone app works on iPhones only once the app is added to the Home Screen, on iOS 16.4 or later ([Apple developer docs](https://developer.apple.com/documentation/usernotifications/sending-web-push-notifications-in-web-apps-and-browsers.md)). **WhatsApp Business API** is paid per message in India, at about ₹0.115–0.145 per utility message ([Free Press Journal](https://www.freepressjournal.in/tech/how-much-does-india-have-to-pay-for-whatsapp-messages-from-october-1); [AiSensy](https://m.aisensy.com/blog/whatsapp-pricing-update-october-2026/)), plus 18% GST and the provider's fee ([MyOperator](https://myoperator.com/blog/whatsapp-business-api-pricing-india-2026)). From 1 October 2026, even utility messages inside the 24-hour customer-service window are charged ([Meta pricing docs](https://developers.facebook.com/documentation/business-messaging/whatsapp/pricing.md)). At 150 alerts a day, that works out to roughly ₹520–650 a month before tax. It is affordable, but it needs Meta business verification and template approval. Start with the tablet chime plus Telegram, and add WhatsApp later.

---

## A ₹32k mini PC and free software cover a typical restaurant

### Your existing cameras almost certainly work, if they can see the tables

Every mainstream Indian CCTV brand provides RTSP, usually on port 554. Hikvision uses `rtsp://user:pass@IP:554/Streaming/Channels/101` for channel 1's main stream and `.../102` for its sub-stream ([Hikvision support](https://supportusa.hikvision.com/support/solutions/articles/17000129024-do-you-have-an-example-showing-the-format-for-getting-a-rtsp-stream-from-a-nvr-dvr-)). Dahua and most CP Plus "Orange Line" recorders use `rtsp://user:pass@IP:554/cam/realmonitor?channel=1&subtype=0` ([Riel Dahua guide](https://riel.hu/en/support/knowledge/first-steps-2/dahua-rtsp-and-onvif-connect); [SmartRTSP CP Plus](https://www.smartrtsp.com/en-in/cameras/cp-plus-rtsp-onvif)). Other CP Plus models vary, so test them. **One CP Plus camera reportedly blocks your computer's IP after a single wrong password**, so check the credentials before scripting automatic retries ([TP-Link community](https://community.tp-link.com/en/home/forum/topic/847994)). If you have an older **analog DVR** (Turbo HD/HDCVI), its sub-stream is tiny, often 352×288 (CIF) or 960×576 (WD1) ([Hikvision DVR datasheet](https://us-legacy.hikvision.com/sites/default/files/data_sheet/thd_ds-72xxhqhi-kx_series_091020na.pdf)). That is too small for seated people at far tables, so use the **main stream** for AI and shrink it on the edge box.

The bigger risk is **camera angle**. Security cameras usually point at doors and cash counters, not at the dining floor. The proven layout is a high corner or ceiling camera looking down at about 30–60°. One public demo covered **7 tables from a single overhead camera** ([Contra project](https://contra.com/p/W37cNv6B-real-time-restaurant-table-monitoring-system-computer-vision)). As a rule of thumb, a seated person should be at least 40–60 pixels tall in the frame. Expect to re-aim one or two cameras, or add a camera over the dining area. Ask the DVR to stream **H.264** rather than H.265 where possible, because H.264 is far more compatible with browsers and tools ([Frigate docs](https://docs.frigate.video/frigate/camera_setup)).

### You only need 5 frames per second

Diners sit for 50–80 minutes, so analysing 25–30 frames per second wastes compute. Frigate, a widely used open-source CCTV AI system, defaults to **5 FPS for detection** and advises "keep the default unless you have a specific scene that fails" ([Frigate camera setup](https://docs.frigate.video/frigate/camera_setup)). Going from 25 FPS to 5 FPS cuts the AI load fivefold. That is what lets a modest mini PC handle a whole restaurant.

### Hardware options

| Option | Price in India (snapshot) | Speed evidence | Realistic cameras at 5 FPS (estimate, verify in pilot) | Verdict for you |
|---|---|---|---|---|
| **Your own laptop/PC** | ₹0 | — | Recorded clips only | **Use for Weeks 1–4.** Don't buy hardware until the prototype works. |
| **Intel N150/N100 mini PC, 16 GB**, OpenVINO | ~₹32–34k ([Smartprix](https://www.smartprix.com/computers/mini-type)) | YOLOv9-s at 320 px ≈ 24–30 ms per frame ([Frigate hardware](https://docs.frigate.video/frigate/hardware)) | ~4–8 | Budget pick for a small restaurant; built-in Intel graphics handle video decoding |
| **Small desktop/mini PC + NVIDIA RTX 3050/3060** | Not captured in research; check local market | YOLOv9-s at 320 px ≈ 10 ms on RTX 3050 ([Frigate hardware](https://docs.frigate.video/frigate/hardware)) | ~16–32 | **Easiest software path** (standard PC, CUDA, Ultralytics just works) and has a hardware video encoder for the annotated stream |
| **NVIDIA Jetson Orin Nano Super 8 GB** | $249 / ~₹30–33k ([IndiaMART](https://m.indiamart.com/proddetail/nvidia-jetson-orin-nano-super-ipc-2200-on-computers-2855704346562.html)) | YOLO26n ≈ 4.6 ms with TensorRT FP16 ([Ultralytics Jetson](https://docs.ultralytics.com/guides/nvidia-jetson/)) | ~8–16 | Fast and low power, but it has **no hardware video encoder** ([DeepStream FAQ](https://docs.nvidia.com/metropolis/deepstream/7.1/text/DS_FAQ.html)), so encoding the annotated cloud video falls to the CPU. Steeper learning curve. |
| **Raspberry Pi 5 + AI HAT+ 26 TOPS** | HAT ~₹11–12k ([The Engineer Store](https://www.theengineerstore.in/products/raspberry-pi-ai-hat-26-tops-high-performance-ai-accelerator.oembed)) | yolov6n ≈ 7 ms on Hailo-8 ([Frigate hardware](https://docs.frigate.video/frigate/hardware)) | ~2–4 | Hobby tier; video decoding is the weak point |

My recommendation: **prototype on your own computer, then buy an RTX-equipped small PC** if the budget allows. Choose the Intel N150 mini PC if you have 8 or fewer cameras and want the lowest cost. Avoid Google Coral, which Frigate no longer recommends for new installs ([Frigate hardware](https://docs.frigate.video/frigate/hardware)).

### Recommended tech stack

| Layer | Pick | Why | Alternative |
|---|---|---|---|
| Video in | **go2rtc** restreamer on the edge box | Opens one connection per DVR channel and shares it with the AI, preview and recorder ([go2rtc](https://github.com/AlexxIT/go2rtc)) | MediaMTX |
| Detector | **Ultralytics YOLO26s/m** for a learning prototype; **RF-DETR Small/Medium** for a product you will sell | YOLO26 is easiest, but it is **AGPL-3.0, including models you train with it**; closed-source commercial use needs a paid Enterprise licence ([Ultralytics licence](https://www.ultralytics.com/license)). RF-DETR Nano–Large is **Apache 2.0** and benchmarks as well as or better than YOLO in Roboflow's (vendor) tests ([RF-DETR benchmarks](https://rfdetr.roboflow.com/develop/learn/benchmarks/)) | YOLO11 |
| Tracker | **ByteTrack** | Roboflow's "default recommendation for most applications"; switch to BoT-SORT if IDs swap when waiters pass ([Roboflow trackers](https://trackers.roboflow.com/latest/evaluations/results/)) | BoT-SORT + ReID |
| Zones and drawing | **supervision** `PolygonZone` + `PolygonZoneAnnotator` | Per-table counts, dwell time and debounce built in ([supervision docs](https://supervision.roboflow.com/latest/detection/tools/polygon_zone/)) | Ultralytics `RegionCounter` ([Ultralytics](https://docs.ultralytics.com/guides/region-counting/)) |
| State machine | Plain Python class per table | Testable without video ([TableSense](https://github.com/KaranRay1/tablesense)) | — |
| Edge → cloud messages | **MQTT** via **Mosquitto** | Survives flaky broadband; "last will" messages flag a dead edge box. Mosquitto is light and open-source; EMQX moved to the BSL licence from v5.9 ([EMQX comparison](https://www.emqx.com/en/blog/emqx-vs-mosquitto-2023-mqtt-broker-comparison)) | HTTPS POST |
| Backend | **Python FastAPI** + **SSE** live push | Same language as the AI code; native SSE since v0.135.0 with automatic keep-alive pings ([FastAPI SSE](https://fastapi.tiangolo.com/tutorial/server-sent-events/)) | Node.js + Socket.IO |
| Live bus | **Valkey** pub/sub | BSD-licensed Redis fork ([Redis blog](https://redis.io/blog/what-is-valkey/)) | Redis 8 |
| Database | **PostgreSQL + TimescaleDB Community** | Free to self-host, with automatic hourly rollups for analytics ([Tiger Data editions](https://www.tigerdata.com/docs/about/latest/timescaledb-editions)) | Plain Postgres |
| Frontend | **Next.js/React** installable web app (PWA); **react-konva** floor editor; SVG live map; **ECharts** heatmaps | Konva gives drag, resize and rotate handles; it runs browser-only, so load it client-side ([Konva](https://konvajs.org/docs/react/index.html)) | Vite + React |
| Video to browser | **MediaMTX** on DreamHost, **WebRTC** playback | Sub-second delay, relays video without re-encoding ([MediaMTX](https://mediamtx.org/docs/features/read)) | LL-HLS (2–5 s delay) |
| Secure link | **Tailscale** | Free plan for up to 6 users; only outbound connections, so no router port-forwarding and no trouble with Jio/Airtel shared IPs ([Tailscale pricing](https://tailscale.com/pricing)) | Plain WireGuard |
| Alerts | Tablet chime → Web Push → **Telegram bot** → (optional) WhatsApp | Free first, paid last | — |

The core of the edge program is short enough for a beginner to read. This sketch runs on a recorded clip and prints a live people count per table:

```python
from ultralytics import YOLO          # pip install ultralytics supervision
import supervision as sv, numpy as np, json

model   = YOLO("yolo26s.pt")                      # pretrained; class 0 = person
tracker = sv.ByteTrack()
tables  = json.load(open("tables.json"))          # {"T1": [[x,y],[x,y],...], ...}
zones   = {t: sv.PolygonZone(np.array(p), triggering_anchors=(sv.Position.BOTTOM_CENTER,))
           for t, p in tables.items()}

# vid_stride=5 on a 25 FPS clip = 5 frames analysed per second
for result in model.predict("lunch.mp4", stream=True, classes=[0], vid_stride=5):
    det = tracker.update_with_detections(sv.Detections.from_ultralytics(result))
    counts = {t: int(z.trigger(det).sum()) for t, z in zones.items()}
    print(counts)          # feed these into your per-table state machine
```

---

## DreamHost has no GPU, so it hosts the dashboard and relays the video

### Check which DreamHost product you actually have

First, find out in your DreamHost panel exactly what your "cloud server" is, because the four products behave very differently. The current **VPS "Stack" plans** give full root access, AMD EPYC CPUs, NVMe storage, unmetered bandwidth, and a Docker variant with **Docker, Docker Compose, Portainer and automatic HTTPS through Caddy preinstalled** ([DreamHost Docker VPS](https://www.dreamhost.com/hosting/vps/docker/)). Older **DreamCompute** instances (OpenStack, $4.50–$96/month) can also do the job, but every port must also be opened in a "security group", which blocks unlisted traffic by default ([DreamHost security groups](https://help.dreamhost.com/hc/en-us/articles/215912838-Configuring-security-groups)). **Shared hosting and Managed VPS cannot do it.** DreamHost does not support WebSockets on shared plans, and the managed product disallows public WebSocket proxies ([DreamHost help](https://help.dreamhost.com/hc/en-us/articles/217141627)). If that is what you have, upgrade.

| DreamHost plan | Specs | Price (Nov 2026 promo → renewal) | Fit |
|---|---|---|---|
| VPS Stack 4 | 2 vCPU, 4 GB RAM, 75 GB NVMe | $3.99 → $10.99/mo | Minimum workable |
| **VPS Stack 8** | 2 vCPU, 8 GB RAM, 150 GB NVMe | **$6.99 → $14.99/mo** | **Recommended**: room for Postgres, MediaMTX, monitoring |
| VPS Stack 16 | 4 vCPU, 16 GB RAM, 250 GB NVMe | $11.99 → $23.49/mo | Several restaurants |
| DreamCompute gp1.lightspeed | 2 vCPU, 4 GB RAM | $24/mo cap | Works if you already have it |

Prices are from [DreamHost VPS](https://www.dreamhost.com/hosting/vps/) and [DreamCompute billing](https://help.dreamhost.com/hc/en-us/articles/217744568); DreamHost's own pages show slightly different promos, so confirm at checkout. DreamHost lists a **Singapore** data centre alongside US and Amsterdam sites ([DreamHost data centers](https://help.dreamhost.com/hc/en-us/articles/360003842672)). Ask support whether your VPS can live there, because it is much closer to India than Virginia.

### Deployment topology

```mermaid
flowchart TB
  subgraph Users["Anywhere on the internet"]
    U["Staff browsers and phones<br/>app.yourdomain.com"]
  end
  subgraph VPS["DreamHost VPS Stack 8 - Ubuntu 24.04 or Debian 13 + Docker Compose"]
    FW["ufw firewall: allow 22 from your IP only,<br/>80, 443, 8189 udp+tcp"]
    C["caddy - ports 80/443<br/>automatic Let's Encrypt HTTPS"]
    W["web - Next.js dashboard"]
    A["api - FastAPI :8000<br/>REST + SSE"]
    I["ingest-worker + scheduler"]
    P[("postgres + timescaledb<br/>bound to 127.0.0.1 only")]
    V["valkey - internal only"]
    M["mosquitto - tailnet only"]
    X["mediamtx<br/>publish :8554 tailnet only<br/>WHEP :8889 via caddy<br/>WebRTC media :8189 public"]
    K["uptime-kuma monitoring"]
  end
  subgraph Site["Restaurant"]
    E["Edge AI box<br/>+ Tailscale client"]
  end
  U -- "HTTPS" --> C
  U -- "WebRTC video, UDP 8189" --> X
  C --> W
  C --> A
  C --> X
  E -- "Tailscale: MQTT events" --> M
  E -- "Tailscale: annotated RTSP or SRT push" --> X
  M --> I
  I --> P
  I --> V
  V --> A
  A --> P
  K -.-> C
```

### Server setup, step by step

| Step | What to do | Why it matters |
|---|---|---|
| 1. Confirm product | Panel → check VPS Stack / DreamCompute / Managed / shared. Upgrade to self-managed **VPS Stack 8** (Docker variant) if needed. | Shared and Managed VPS block WebSockets and long-running servers ([DreamHost help](https://help.dreamhost.com/hc/en-us/articles/217141627)) |
| 2. Harden the OS | Ubuntu 24.04 or Debian 13; create a sudo user; SSH keys only; `unattended-upgrades` and fail2ban | Your server is on the public internet |
| 3. DNS | Panel → Manage Websites → DNS → add A records `app.` and `stream.` pointing to the VPS IP ([DreamHost DNS](https://help.dreamhost.com/hc/en-us/articles/360035516812)) | Caddy needs these to issue HTTPS certificates |
| 4. Firewall | `ufw default deny incoming`; allow 22 (your IP only), 80, 443, and 8189 UDP+TCP for WebRTC. On DreamCompute, mirror the rules in the security group. | **Docker-published ports bypass ufw**, so bind Postgres and other internal services to `127.0.0.1` or the Tailscale IP |
| 5. Tailscale | Install on the VPS and the edge box; publish MQTT and the video "push" port only on the Tailscale IP | The restaurant needs no open ports. Avoid Cloudflare Tunnel for video: its terms restrict serving video through its CDN on free plans ([Cloudflare policy](https://developers.cloudflare.com/fundamentals/reference/policies-compliances/delivering-videos-with-cloudflare/)) |
| 6. Docker Compose | Services: `caddy`, `web`, `api`, `ingest-worker`, `scheduler`, `postgres+timescaledb`, `valkey`, `mosquitto`, `mediamtx`, `uptime-kuma`, each with `restart: unless-stopped` | The whole stack restarts itself after a reboot |
| 7. MediaMTX | Set `webrtcAdditionalHosts` to your domain, publish `8189/udp`, enable publish and read passwords ([MediaMTX WebRTC](https://mediamtx.org/docs/usage/webrtc-specific-features)) | Without the public host setting, WebRTC fails inside Docker |
| 8. Edge video push | Edge encodes **H.264 with no B-frames** and pushes to `rtsp://<tailscale-ip>:8554/cam1` (or SRT over lossy links) | Browsers cannot play H.264 with B-frames over WebRTC, and H.265 support is poor ([MediaMTX WebRTC](https://mediamtx.org/docs/usage/webrtc-specific-features)) |
| 9. Login | Dashboard login with roles (owner, manager, host, waiter); stream read protected by the backend | Keeps your restaurant's video private |
| 10. Backups and monitoring | Nightly `pg_dump` copied off the server; Uptime Kuma checks with Telegram alerts | Analytics history is the long-term asset |

### Stream video on demand, not 24/7

DreamHost bandwidth is "unmetered", but "fair use applies", and DreamHost "may limit bandwidth at our discretion while we review the account" ([DreamHost VPS](https://www.dreamhost.com/hosting/vps/); [Resource Allocation Policy](https://www.dreamhost.com/legal/resource-allocation-policy/)). The arithmetic favours on-demand video. One camera at 1 Mbps around the clock is about 324 GB a month, so **four cameras at 1.5 Mbps streaming 24/7 add up to about 1.9 TB a month**. Streaming only while someone watches (say 4 hours a day) brings that down to **about 324 GB**. Table-state messages are tiny, under about 10 GB a month. Design the edge box to start pushing video only when the dashboard signals that a viewer is present, and never transcode on the DreamHost server, since 2 vCPUs are meant for relaying video, not re-encoding it. Video only needs 720p at 10–15 FPS for staff to read the overlays. If you would rather send zero processed video, the edge can send raw video plus box coordinates and let the browser draw the outlines. The trade-off is that unblurred footage then leaves the premises.

---

## Three phases reach a working pilot in about ten weeks

The roadmap below follows the phased path used by the most rigorous open-source project, TableSense. Each phase has a "done when" test you must pass before moving on, and **alerts must prove a low wrong-alert rate before they go live** ([TableSense](https://github.com/KaranRay1/tablesense)). Timelines are my estimates for one or two people working steadily. Dates are illustrative. Start logging table events in Phase 2, even before the dashboard exists, because the queue predictor and weekly analytics need weeks of history.

```mermaid
gantt
  title Build roadmap - illustrative dates for a 1-2 person team
  dateFormat YYYY-MM-DD
  axisFormat %d %b
  section Phase 0 Setup
  Week 1 checklist                       :p0, 2026-12-07, 7d
  section Phase 1 Offline prototype
  Record and label footage               :p1a, after p0, 7d
  Detector zones and state machine       :p1b, after p1a, 14d
  section Phase 2 Live on site
  Edge box with RTSP and reconnects      :p2a, after p1b, 14d
  Shadow mode vs manual log              :p2b, after p2a, 14d
  section Phase 3 DreamHost dashboard
  VPS Docker MediaMTX and database       :p3a, after p2a, 14d
  Floor plan queue and overlay UI        :p3b, after p3a, 14d
  Alerts and escalation                  :p3c, after p2b, 14d
  section Phase 4 Analytics
  Weekly heatmaps and staffing           :p4a, after p3c, 21d
  Which-table-frees-first predictor      :p4b, after p3c, 21d
  section Phase 5 Scale and polish
  All cameras waiter classifier and POS  :p5, after p4a, 42d
```

| Phase | Goal | Done when (exit test) | Skills you'll learn |
|---|---|---|---|
| **0 · Setup** (Week 1) | Camera access, footage, first detections | You can watch people boxes and per-table counts on a recorded clip | VLC/ffmpeg, Python basics |
| **1 · Offline prototype** (Weeks 2–4) | Full state machine running on recorded video | On a hand-labelled hour of footage, table state is right ≥95% of the time (my proposed target) | OpenCV, Ultralytics, supervision |
| **2 · Live on site** (Weeks 5–8) | Edge box runs 24/7 on live RTSP, survives drops, logs events locally | 1–2 weeks of shadow mode against a manual log; seat-down and leave detected within about 60–90 s (FlowLinks advertises 60 s vacancy-to-alert ([FlowLinks](https://www.flowlinks.ai/restaurants-cafes/table-turnover))) | Linux, Docker, video networking |
| **3 · Dashboard + alerts** (Weeks 7–12) | DreamHost dashboard, live annotated video, floor plan, occupancy bar, queue view, alerts | Staff rate alerts "Right/Wrong" for a week; **turn on phone alerts only once ≥90% are right** (my proposed target, following TableSense's staff-review gate) | FastAPI, React, Docker Compose, MediaMTX |
| **4 · Analytics** (Weeks 13–15) | Weekly heatmap, footfall, turns, greet time, staffing suggestion, free-first prediction | Monday report arrives automatically; predicted turn times within ±3–5 min of reality (my proposed target) | SQL, ECharts, basic statistics |
| **5 · Scale** (Week 16+) | Every camera, trained staff/guest and dirty-table models, POS link (Petpooja/Posist), more outlets | Accuracy holds separately at peak and off-peak, day and night, on every camera | MLOps, labelling, field installs |

For Phase 4, the staffing logic does not need AI. Average the last four weeks of the same weekday-hour, divide the predicted busy tables by about **4–5 tables per waiter** for casual or full service ([Oysterlink](https://oysterlink.com/spotlight/how-many-servers-should-a-restaurant-have); [Epos Now](https://www.eposnow.com/us/resources/how-many-members-of-staff-do-i-need-in-my-restaurant/)), and flag any slot where greet time missed the target last week. These ratios come from US and UK guides, so treat them as editable defaults for an Indian floor. If you later link bill totals from the POS, add **RevPASH** (revenue ÷ seats × hours open), the standard measure of how hard each seat-hour works ([7shifts](https://www.7shifts.com/blog/revpash-for-restaurants/)). The free-first predictor also starts simple. Academic work found plain regression "adequate" for turn-time prediction, with survival models adding only incremental gains ([Penn State](https://pure.psu.edu/en/publications/using-survival-modeling-for-turn-time-predictions-in-foodservice-/)), so begin with historical medians by party size and meal period.

---

## Week 1: how to start

Don't buy hardware this week. Prove you can get video out of the DVR and people-counts out of that video on your own computer.

**Day 1: Server and floor**
- [ ] Log in to the DreamHost panel and note exactly which product your "cloud server" is (VPS Stack, DreamCompute, Managed VPS or shared) and which data centre it is in. If it is shared or Managed, plan the move to **VPS Stack 8 (Docker)**.
- [ ] Ask DreamHost support two questions: can the VPS be in **Singapore**, and is on-demand live video (a few hundred GB per month) acceptable under fair use?
- [ ] Sketch the floor plan on paper: every table's label (T1, T2…), seat count, and which waiter section it belongs to. Note your staff uniform colours.

**Day 2: Cameras**
- [ ] Find the DVR/NVR brand and model, and whether it is **analog (DVR)** or **IP (NVR)**.
- [ ] In the recorder's web page, switch on RTSP (port 554) and ONVIF, give the recorder a **static IP**, and create a separate low-privilege "viewer" user for the AI.
- [ ] Test each channel in **VLC** (Media → Open Network Stream) with the Hikvision (`/Streaming/Channels/101`) or Dahua/CP Plus (`/cam/realmonitor?channel=1&subtype=0`) pattern. Type the password carefully: some CP Plus units block your IP after a single wrong try.
- [ ] Switch the AI channels to **H.264** if the recorder allows it.

**Day 3: Angles and privacy**
- [ ] Save one still image per camera. Mark which tables are fully visible, and check that a seated person is at least about 40–60 pixels tall. List the cameras that need re-aiming or the dining areas that need an extra camera.
- [ ] Put up clear signage ("CCTV in use for safety and to monitor table availability and service times. No facial recognition.") and tell staff in writing what is measured.

**Day 4: Footage**
- [ ] Record **2–4 hours per camera** covering lunch rush, dinner rush and an empty period. For example: `ffmpeg -rtsp_transport tcp -i "rtsp://..." -c copy -t 3600 lunch_cam1.mp4`.

**Day 5: First AI run**
- [ ] Install Python 3.10+, then `pip install ultralytics supervision`.
- [ ] Run `yolo predict model=yolo26s.pt source=lunch_cam1.mp4 classes=0 show=True` and watch the person boxes.

**Day 6: Table outlines**
- [ ] Open a still from each camera in the **PolygonZone** web tool (polygonzone.roboflow.com) and click an outline around each table **plus its chairs**, where seated people's feet land. Save them as `tables.json`.
- [ ] Run the short Python sketch from the stack section and confirm the per-table counts look right.

**Day 7: Rules, ground truth and decisions**
- [ ] Add a first state machine: FREE → OCCUPIED after 30 s of 1+ person, back to FREE after 90 s empty. Print seated timers.
- [ ] Hand-write a "truth log" for 1 hour on 3 tables (seated time, waiter's first visit, left time, cleaned time). This becomes your accuracy test.
- [ ] Install **Tailscale** on your laptop and the DreamHost VPS and confirm they can ping each other.
- [ ] Decide your licence path: **Ultralytics YOLO (AGPL)** if this stays a personal or open-source project, **RF-DETR (Apache 2.0)** if you might sell it.

---

## Privacy and false alerts sink these projects, not model choice

The most instructive failure in this space was not technical. In 2019 an Outback Steakhouse franchisee piloted cameras that tracked wait times, table cleanliness and how often servers checked on tables. The pilot was **suspended in October 2019** after a backlash over "nanny-cam" surveillance of staff, even though video was deleted after 30 days and was said to contain no personal data ([CNBC](https://www.cnbc.com/2019/10/16/outback-steakhouse-is-testing-ai-to-help-improve-customer-service.html); [CCW](https://customercontactweekdigital.com/tools-technologies/news/outback-steakhouse-nixes-employee-surveillance-program-following-customer-backlash)). India has since added legal weight. The **DPDP Rules were notified in November 2025, with the core obligations (notice, security, retention, breach reporting) applying from about May 2027** ([PIB DPDP Rules](https://static.pib.gov.in/WriteReadData/specificdocs/documents/2025/nov/doc20251117695301.pdf); [India Briefing](https://www.india-briefing.com/news/dpdp-rules-2025-india-data-protection-law-compliance-40769.html/)). CCTV footage of identifiable people is personal data under that regime ([Mondaq](https://webiis08.mondaq.com/india/privacy-protection/1743308/data-privacy-risks-for-real-estate-and-proptech-businesses-under-dpdp-regime-surveillance-kyc-and-customer-trust)). Using security cameras for business analytics is a new purpose, so update your signage. The safe design is the one this plan already follows: AI on the edge, **no face recognition**, only table-level numbers stored in the cloud, live video behind a login and sent only while watched, and waiter metrics presented as table service times rather than individual scorecards. Whether your use needs explicit consent or counts as a "legitimate use" is unsettled, so get a short legal opinion before a commercial launch.

The second risk is trust. **No vendor or open-source project publishes independent accuracy figures on real restaurant footage**. FlowLinks, Wobot and others publish none, and TableSense, the most careful open repo, is still waiting for real footage ([TableSense](https://github.com/KaranRay1/tablesense); [FlowLinks](https://www.flowlinks.ai/restaurants-cafes/table-turnover)). Known failure causes are consistent across projects: occlusion, camera angle, lighting, staff standing near tables, and people near a table who are not seated there ([TableVision](https://github.com/viwe-monai/TableVision); [TableSight](https://github.com/hossain0707/AI-Restaurant-Monitoring-System)). Give the host tablet a **manual override button** for every table ("mark free", "mark cleaned", "fix guest count"). Every override is a free, correctly labelled example for retraining your model. Measure false alerts per table per service hour, not just detector accuracy.

---

## Conclusion

The reel looks like advanced AI, but most of the work is ordinary software engineering around a well-solved problem. Person detection is a free download. What makes the system trustworthy is everything around it: timers that wait before switching, a staff/guest classifier trained on your own uniforms, a second look at the tabletop after guests leave, and alert rules that close themselves when a waiter arrives. That reframes how you should spend your time. Expect the first month to go on camera angles, labelled ground truth and threshold tuning, not on model selection, and treat the event log in your database as the product. The live video wall is what impresses visitors, but the weekly heatmap and greet-time trend are what change staffing decisions.

The DreamHost constraint also turns out to help. Because the server has no GPU, you are pushed into the edge-first design that commercial vendors and India's privacy rules both favour, with one small box per outlet, a cheap VPS as the shared front end, and video sent only on demand. The same layout grows from one restaurant to several without redesign. If you publish honest accuracy numbers from your pilot, you will have something no commercial vendor reviewed here offers.
