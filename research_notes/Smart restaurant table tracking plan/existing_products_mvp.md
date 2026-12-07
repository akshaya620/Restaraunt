# Existing Products, Open-Source Projects, and MVP Scope for AI/CV Restaurant Table Tracking (as of Nov 2026)

Research note: about 25 searches and fetches. Vendor pages are marketing material, and none of the vendors reviewed publishes independent accuracy figures. "Search snippet" means a figure appeared in a search-engine summary but could not be confirmed on the fetched page.

## Q1. Commercial products: features, how they claim to work, pricing, hardware

### Takeaway
Camera-based table tracking is a small, young product category. Most products are add-on analytics for existing CCTV, priced per camera or per location at roughly $35–40/month where prices are public. Most run on edge devices or in the cloud and use zones drawn per table, plus a timer or state machine. Mainstream reservation and floor tools (OpenTable, SevenRooms) still get table status from POS check events or staff taps, not cameras. "ServvOS" could not be found under any spelling.

### Cited Findings

**ServvOS (from the Instagram reel)**
- Searches for "ServvOS", "Servv" and "ServOS" with restaurant terms found no restaurant product. Results were unrelated Linux distros (SERVOS Professional, ServOS Black Stallion, SrvOS) — [Search: Softpedia ServOS](https://linux.softpedia.com/get/Linux-Distributions/ServOS-Black-Stallion-103588.shtml); [SourceForge SERVOS](https://sourceforge.net/projects/servospro/). A Capterra India listing exists for a "Serve OS", but its content was not verified and it may be unrelated restaurant POS/ops software — [Capterra India: Serve OS](https://www.capterra.in/software/1107703/Serve-OS).

**Dedicated CV table-turnover products**
- **FlowLinks.ai** (likely US-based; it lists a +1 phone number and Morris County Chamber membership): table vacancy detection starts a turnover clock, alerts staff if a vacated table is not cleared within the target time, checks the table is cleared and wiped before reseating, and provides shift/daily turnover reports and multi-outlet comparison. Setup: connect existing cameras ("0 new cameras required"), draw table zones, set target clearance times. Pricing: **"From $35 per camera / month."** Claims "60 seconds from table vacancy to staff alert." No accuracy figures published. — [FlowLinks table turnover](https://www.flowlinks.ai/restaurants-cafes/table-turnover)
- **TableWatch by DifiNative** (powered by SquirrelVision): real-time occupancy, service status and readiness; dashboards to seat, serve and reset; runs fully at the edge on Intel Core CPU + UHD Graphics using OpenVINO INT8 inference. Claims "5–10% revenue" uplift from faster turns, with no supporting data. No pricing, no named customers. The source is a sponsored article. — [Embedded Computing Design](https://embeddedcomputing.com/technology/iot/edge-computing/transforming-restaurant-operations-with-ai-tablewatch-from-difinative-powered-by-intel-edge-processing)
- **Vionvision** (Madrid office, "VIONVISION S.L."; the review section also names "Vionvision PTE Ltd."): restaurant modules for footfall, queue/wait time, table turnover (dwell plus clear/reset time), store-opening compliance, SOP compliance (chef hats, handwashing), heatmaps. Mentions "ReID technology". Sells smart sensors, edge terminals and a platform. No pricing. — [Vionvision restaurant](https://www.vionvision.com/industries/restaurant). A "28% turnover increase" claim appeared only in a search snippet and not on the fetched page.
- **Kibsi** turns existing security cameras into analytics and includes real-time table monitoring. Page blocked (403), so no details were verified — [Kibsi](https://www.kibsi.com/misc/computer-vision-for-restaurants/)
- **Go2future**: B2B CV that flags unoccupied or messy tables and notifies staff when a table opens; also does queue prediction and capacity forecasting (search snippet) — [Go2future blog](https://www.go2future.com/blog)
- **Table Touch** tracks when staff visit tables and shows it live, without manual logging (search snippet) — [G2 Table Touch](https://www.g2.com/products/table-touch/discuss). **LRS Table Tracker** is a non-CV wireless table-locator (fast-casual food runners), with an API to most POS — [LRS](https://www.lrsus.com/table-tracker/)

**Custom builds by consultancies (case studies)**
- **SciForce** for a chain of about 1,200 locations in 30+ countries, mostly with two dining areas. YOLO + DeepSORT + Pandas. Each table is mapped to a predefined zone with a Table ID linked to POS data. A rule engine sets table status and feeds a live staff dashboard and BI. It runs locally (preferred) or in the cloud (needs extra DevOps/MLOps). Staff are told apart from guests by uniform recognition and movement patterns (kitchen to multiple tables). Blind spots get extra cameras. Reported results: waiter response time dropped from over 5 minutes to under 2, table cleanup from about 15 minutes to under 5, and Google rating rose from 4.5 to 4.7 "within weeks". **No accuracy metrics reported.** — [SciForce on DEV](https://dev.to/sciforce/optimizing-multi-zone-restaurant-service-with-computer-vision-for-hospitality-1ha8)
- **Melonleaf Consulting** for a Malta restaurant group: overhead cameras, Python/OpenCV, YOLO classifying each seat as occupied or vacant, live dashboard and heatmaps. Claims a **45% improvement in seating utilization**. No accuracy figures, no timeline. — [Melonleaf case study](https://melonleaf.com/case-studies/customer-flow-restaurant-seat-occupancy-detection-via-ai-system-built-with-computer-vision/)

**India: Wobot.ai (Delhi), the main Indian restaurant/QSR video-analytics player**
- SaaS on existing CCTV, no hardware sold. Covers SOP/hygiene compliance (hairnets, mopping), queue length, safety, checklists and compliance scores. **Pricing: Free tier up to 10 cameras (2 checklists, 30 hrs/month of AI checks, 24 h cloud storage); Paid from $40/location/month, minimum 4 cameras/location.** Named customers: Whataburger, Kitopi, Apparel Group, IRCTC, cult.fit, Rebel Foods, Travel Food Services. Channel partners: OpenEye, Interface Systems. FY25 revenue ₹13.3 crore (about $1.4M), per MCA filings cited by the source. — [The Invincible India deep dive](https://theinvincibleindia.in/wobot-ai-deep-dive/)
- Conflicting figures: YesPress estimates about 110 staff and about $11.6M revenue — [YesPress](https://yespress.io/wobot-ai). This contradicts the ₹13.3 cr MCA figure above, and the deep-dive page itself has internal inconsistencies (founders, founding year, total funding). Another source cites "over 10,000 installations" (search snippet) — [indiaai.gov.in](https://indiaai.gov.in/article/trusting-the-third-eye). G2 lists onboarding under 10 minutes — [G2 Wobot](https://www.g2.com/products/wobot-intelligence/discuss)
- Wobot's dine-in page covers food safety, customer experience and loss prevention. No dedicated table-occupancy dashboard was found — [Wobot dine-in](https://wobot.ai/industry/dine-in)
- **Staqu (Gurugram)**: the JARVIS video and audio analytics engine runs on standard CCTV without new hardware. Clients include PVR and police departments. No restaurant-specific clients found — [ElectronicsForU](https://www.electronicsforu.com/electronics-startups/traditional-cctv-cameras-turning-into-intelligent-eyes); [Staqu](https://www.staqu.com/). **Uncanny Vision (Bengaluru)** focuses on industrial use and is reportedly now part of Eagle Eye Networks; **Agrex AI** appears in QSR comparisons — [Agrex top-10 India list](https://www.agrexai.com/ai-video-analytics-companies-india-2026/) (a vendor-authored list, so possibly biased)

**Kitchen/QSR vision (adjacent, not table tracking)**
- **Agot AI**: CV for order accuracy at QSR, about $12M seed (2021–22), backed by Yum! Brands — [PR Newswire](https://prnewswire.com/news-releases/agot-ai-raises-12-million-to-develop-and-build-computer-vision-tech-for-food-services-301480396.html); [TechCrunch](https://techcrunch.com/2022/02/11/agot-ai-gives-restaurants-computer-vision-to-see-where-food-orders-go-wrong). A reported April 2025 acquisition by HME is unconfirmed (aggregator only).
- **PreciTaste**: $24M Series A; claims "1,500+ food AI systems deployed" and 40+ patents — [PR Newswire](https://prnewswire.com/news-releases/precitaste-raises-24m-series-a-to-redefine-foodservice-operations-with-vision-ai-technology-301601973.html); [QSR Magazine](https://www.qsrmagazine.com/news/precitaste-raises-24m-grow-vision-ai-technology/)

**Camera OEM analytics**
- **Hanwha Vision Wisenet P-series AI cameras**: in-camera, edge occupancy monitoring (in/out counting), crowd counting up to 500 people per zone, described as license-free onboard analytics (pandemic-era sources, so confirm current licensing). Retail Insight adds people counting, heatmaps and queue management. Top-view mounting is not required for counting — [Hanwha Occupancy app](https://www.hanwhavision.com/global/products/product-details/Occupancy-Monitoring-Application); [Security Sales](https://www.securitysales.com/product-news/hanwha-occupancy-monitoring-mask-detection/); [Hanwha AI analytics](https://www.hanwhavision.com/en/technology/ai-based-analytics). Per-table occupancy is not a built-in OEM feature in the results found.
- **Verkada**: the restaurant page covers incident video, AI incident reports and after-hours security. No occupancy/queue/dwell table analytics found — [Verkada restaurants](https://www.verkada.com/ko-kr/solutions/restaurants/)

**Reservation/floor platforms (non-CV baseline)**
- OpenTable's integrations with NCR Aloha and Micros Simphony sync table status and check data in real time; when a check closes, table availability updates automatically. Square pushes course and paid status to OpenTable — [Square/OpenTable](https://squareup.com/us/en/the-bottom-line/operating-your-business/opentable-and-square-restaurant-efficiency); [OpenTable restaurant solutions](https://www.opentable.com/restaurant-solutions/?p=166126)
- SevenRooms claims automatic assignments, wait times and turns, and an AI seating algorithm. Status can be updated manually (staff double-click a table: seated / food served / paid / left) or via POS sync (e.g. Toast) — [SevenRooms table management](https://sevenrooms.com/platform/table-management/); [SevenRooms floor plan blog](https://sevenrooms.com/blog/restaurant-floor-plan/); [SevenRooms comparison guide](https://sevenrooms.com/blog/restaurant-reservation-system-comparison-guide/)

**Historic cautionary pilot**
- **Presto Vision at Outback Steakhouse (Portland franchisee, 2019)**: lobby and dining cameras tracked wait times, table cleanliness, walkouts, how often servers checked on tables, and food delivery time. Video was said to be deleted after 30 days with "no PII". The pilot was **suspended in October 2019** after backlash over privacy and employee "nanny-cam" stress — [CNBC](https://www.cnbc.com/2019/10/16/outback-steakhouse-is-testing-ai-to-help-improve-customer-service.html); [Yahoo update](https://news.yahoo.com/outback-start-using-constant-surveillance-194200535.html); [NRN](https://www.nrn.com/technology/tech-tracker-outback-franchisee-tests-nanny-cam-style-surveillance-system); [Customer Contact Week](https://customercontactweekdigital.com/tools-technologies/news/outback-steakhouse-nixes-employee-surveillance-program-following-customer-backlash)

### Inferences
- Common product shape: existing CCTV → edge box or cloud → per-table polygon zones → state machine (empty / seated / needs-clearing) → staff alerts plus turnover reports. Products compete on integrations (POS), alert usefulness and multi-outlet reporting, not on new models.
- Public price anchors of about $35/camera/month (FlowLinks) and $40/location/month with a 4-camera minimum (Wobot) suggest an Indian SaaS would need to price roughly ₹1,500–4,000 per camera or per outlet per month to compete. This is an inference; no Indian table-tracking price was found.
- POS-derived status (check opened / check closed) is a cheap, highly reliable signal that incumbents already use. A CV product should fuse with POS rather than replace it. SciForce did exactly this.
- No vendor reviewed publishes independent occupancy accuracy figures, so a builder who publishes a rigorous evaluation would stand out.

### Gaps
- ServvOS: no web presence found. Ask the user for the reel link or handle.
- Hostie and Hostme were not researched in depth (both are reservation/host tools; no CV table tracking found in passing).
- No independent accuracy benchmarks for any commercial product.
- No Indian vendor specifically selling dine-in table-occupancy tracking was found. Wobot's focus is SOP/compliance and queues.
- Verkada and Avigilon table-level analytics were not confirmed.
- The VuFindr 2026 restaurant video-analytics comparison returned 404.

## Q2. Open-source GitHub projects (YOLO + tracking + zones)

### Takeaway
There are several recent hobby/MVP repos, and they converge on the same design: Ultralytics YOLO (v8/11/26) + ByteTrack + hand-drawn table polygons + a debounced state machine. Roboflow `supervision` (PolygonZone) and Roboflow Workflows' "Time in Zone" block are the standard building blocks for dwell time. None of these repos has reported accuracy on real restaurant footage.

### Cited Findings
- **TableVision (viwe-monai)**: CCTV → YOLO26 Pose → ByteTrack → pose (sitting vs standing) + movement history + proximity to table polygon → confirmation and exit timers → states Available / Checking / Occupied. Stack: Python 3.10+, Ultralytics, OpenCV zone-drawing tool, lap. README limitations: occlusion, camera angle, lighting, staff/guest confusion, track IDs that change between runs; it is "experimental", and counts "may be inaccurate" — [GitHub TableVision](https://github.com/viwe-monai/TableVision)
- **TableSense (KaranRay1)**: edge pipeline with RTSP ingest → YOLO11s + ByteTrack → table polygons with point-in-zone logic → a per-table state machine that is "pure logic, no CV" (Green empty / Red seated with a "no service yet" timer / Yellow needs clearing; hidden AWAY hold) → event log as "the core data product" → analytics (visits, dwell, dirty time, weekly HTML report). Only derived data leaves the venue (no video). Alerts via ntfy, SMTP or Twilio. Docker, CPU-only PyTorch, 158 CI tests. **Evaluation harness**: hand-labeled CSVs; scores accuracy, transition delays, false transitions, and time wrongly marked yellow; staff mark alerts Right/Wrong before alerts go live. A tabletop-vs-clean-reference check raised fast-clear table accuracy on stock footage from 53% to 85%. Far or crowded rooms need tiled detection and lower FPS. Still Phase 1, awaiting real footage — [GitHub TableSense](https://github.com/KaranRay1/tablesense)
- **TableSight (hossain0707)**: browser app with TF.js COCO-SSD; rectangles per table; presence → occupied, absence → needs cleaning, and **staff must confirm** the table is available again. Stated limitations: a person near a table may not be seated, it cannot confirm eating or cleaning, and occlusion, lighting, overlapping zones and standing staff cause false transitions. Planned metrics: precision, recall, transition latency, per-table error rate, time-in-state — [GitHub TableSight](https://github.com/hossain0707/AI-Restaurant-Monitoring-System)
- **RestroMind (Chaman4211)**: YOLO + ByteTrack + manually drawn zones + ML regression to predict table availability; React/FastAPI/PostgreSQL/Docker; described as an MVP (search snippet) — [GitHub RestroMind](https://github.com/Chaman4211/RestroMind)
- **restaurant_ai (raj06872436)**: camera table monitoring + QR ordering; alerts when guests are seated but have not ordered (search snippet) — [GitHub restaurant_ai](https://github.com/raj06872436/restaurant_ai)
- **CaféVision** portfolio: YOLOv11x, bounding-box overlap with table zones; claims 91% accuracy on continuous video (search snippet, method unverified) — [CaféVision](https://aaryan-kamdar.github.io/projects/cafevision.html)
- **Anas Saleem (Contra)**: YOLO11 + ByteTrack + polygon table zones + per-table dwell timer; no code linked — [Contra](https://contra.com/p/W37cNv6B-real-time-restaurant-table-monitoring-system-computer-vision)
- **Roboflow tooling**: the "Dwell Time and Zone Analytics" tutorial uses RF-DETR person detection + ByteTrack + the Time in Zone block. Enable "Remove/Reset Out of Zone Detections" so timers clear when a person leaves — [Roboflow blog](https://blog.roboflow.com/dwell-time-and-zone-analytics/); [Time in Zone docs](https://inference.roboflow.com/workflows/blocks/timein_zone/). The retail queue tutorial uses `supervision` PolygonZone + tracking to log per-person wait times to CSV — [Roboflow retail queues](https://blog.roboflow.com/monitor-retail-queues/); [supervision README](https://raw.githubusercontent.com/roboflow/supervision/main/README.md)
- **Academic**: a YOLOv8 + Django paper sets occupancy from person-table box overlap, with temporal filtering against flicker — [IJRASET](https://www.ijraset.com/research-paper/real-time-restaurant-table-occupancy-monitoring-system). The JAIDA (DergiPark) 2025 paper trains YOLO on a custom table dataset and counts people around tables for time-series logging. The fetched page gives **no quantitative metrics**; a search snippet claimed a forecasting MAE of 1.23 that the page did not confirm — [DergiPark JAIDA](https://dergipark.org.tr/en/pub/jaida/article/1613993)
- **Ultralytics blog**: lists table occupancy (empty / occupied / reserved) as a restaurant use case and cites the Outback pilot. It flags privacy, bias and integration complexity — [Ultralytics blog](https://www.ultralytics.com/blog/streamlining-operations-using-vision-ai-in-restaurants)

### Inferences
- The reference architecture to copy is TableSense's: CV produces detections, a pure-logic state machine produces events, and analytics are built on the event log. This keeps the state logic unit-testable without video.
- Pose models (sitting vs standing), as in TableVision, and tabletop "clean reference" checks, as in TableSense, are the two cheapest upgrades beyond plain person-in-zone.

### Gaps
- No repo publishes accuracy on real, labeled restaurant footage. There is no public restaurant-table-occupancy benchmark dataset.

## Q3. Real-world failure modes and how vendors mitigate them

### Takeaway
The recurring failure modes are occlusion, camera angle, lighting, people standing near or passing tables (especially staff), ID switches, and far or crowded rooms. Teams mitigate them with zone calibration, overhead or extra cameras, pose and dwell timers, staff-vs-guest heuristics, staff confirmation, and POS fusion. Privacy is the biggest non-technical risk (the Outback pilot was suspended), and India's DPDP Rules (notified Nov 2025) add retention and consent duties.

### Cited Findings
- Occlusion, angle, lighting, image quality, staff/guest confusion and ID switches are all listed as limitations — [TableVision](https://github.com/viwe-monai/TableVision)
- "A person near a table may not be seated there"; standing staff and overlapping zones cause false transitions; the system cannot confirm cleaning, so a human confirms — [TableSight](https://github.com/hossain0707/AI-Restaurant-Monitoring-System)
- Far or crowded rooms need tiled detection. A plain person detector cannot tell a cleared table from a dirty one, so a tabletop-vs-clean-reference image check was added (53%→85% on one clip) — [TableSense](https://github.com/KaranRay1/tablesense)
- Staff-vs-guest separation by uniform recognition plus movement patterns; blind spots (corners, behind walls, booths) need dedicated cameras; POS order entry is fused to confirm service events — [SciForce](https://dev.to/sciforce/optimizing-multi-zone-restaurant-service-with-computer-vision-for-hospitality-1ha8)
- Overhead cameras are used for seat-level classification — [Melonleaf](https://melonleaf.com/case-studies/customer-flow-restaurant-seat-occupancy-detection-via-ai-system-built-with-computer-vision/)
- Temporal filtering stabilises occupancy and avoids flicker — [IJRASET](https://www.ijraset.com/research-paper/real-time-restaurant-table-occupancy-monitoring-system)
- Edge processing is pitched as a privacy and data-sovereignty measure — [TableWatch](https://embeddedcomputing.com/technology/iot/edge-computing/transforming-restaurant-operations-with-ai-tablewatch-from-difinative-powered-by-intel-edge-processing). Only derived events leave the venue, with no video — [TableSense](https://github.com/KaranRay1/tablesense)
- Privacy backlash: the Outback/Presto pilot (tracking server check-ins, wait times) was suspended in Oct 2019 despite 30-day deletion and "no PII" claims — [Yahoo](https://news.yahoo.com/outback-start-using-constant-surveillance-194200535.html); [CCW](https://customercontactweekdigital.com/tools-technologies/news/outback-steakhouse-nixes-employee-surveillance-program-following-customer-backlash). Ultralytics also flags surveillance discomfort and bias — [Ultralytics](https://www.ultralytics.com/blog/streamlining-operations-using-vision-ai-in-restaurants)
- **India DPDP**: DPDP Rules 2025 were notified in Nov 2025 (sources say the 13th or 14th) and are phased in, with core obligations reportedly fully effective by about May 2027. Consent must be specific, and bundled consent including analytics is not acceptable. Hospitality CCTV footage needs defined retention windows, automated deletion and audit trails — [PSA Legal](https://psalegal.com/issue-ii-when-the-welcome-desk-becomes-a-data-desk-dpdpa-knocks-on-hospitalitys-door/); [The Leaflet](https://theleaflet.in/explainer/indias-new-digital-personal-data-protection-rules-2025-a-detailed-reading); [PIB document](https://static.pib.gov.in/WriteReadData/specificdocs/documents/2025/nov/doc20251117695301.pdf); [EY India](https://www.ey.com/content/dam/ey-unified-site/ey-com/en-in/pdf/2025/11/ey-india-dpdp-act-2023-and-rules-2025-pov.pdf)

### Inferences
- Mitigation checklist for a builder:
  1. Draw table and seat polygons per camera, with a "seat region" separate from an "aisle region".
  2. Require N seconds of dwell plus a sitting pose before marking a table occupied, and an exit timer before marking it vacated.
  3. Treat a person with high movement across many zones, or matching a uniform-colour classifier, as staff.
  4. Add a tabletop-state check for "needs clearing".
  5. Let staff override on the dashboard.
  6. Fuse POS events (check open/close).
  7. Process on the edge, store only events, and blur or avoid stored frames.
- To reduce the Outback-style backlash risk, frame the product as table and service-flow metrics, not per-employee surveillance. Avoid face recognition and individual staff scoring in the MVP.

### Gaps
- No quantified failure rates by cause (for example, the share of false alerts caused by staff).
- No authoritative DPDP guidance specific to CCTV analytics or employee monitoring was found. Legal review is needed.

## Q4. Suggested phased MVP scope (timelines, skills)

### Takeaway
The products and repos above suggest a five-phase path. Phases 1–3 (offline prototype → one live camera → dashboard and alerts) are achievable by one or two engineers in about 2–4 months. Analytics and multi-site SaaS add several more months and need MLOps, backend and sales/install capability. The timelines are inferences, not sourced benchmarks.

### Cited Findings (design anchors)
- The pipeline and event-log-as-product design, a phased roadmap with advancement criteria, and "alerts must prove low wrong-rate before going live" — [TableSense](https://github.com/KaranRay1/tablesense)
- Local processing is preferred; a cloud option needs extra DevOps/MLOps for streaming, storage and latency; dashboard plus BI feed — [SciForce](https://dev.to/sciforce/optimizing-multi-zone-restaurant-service-with-computer-vision-for-hospitality-1ha8)
- Commercial feature set to aim for: vacancy detection, clear-time alerts (60 s), clean verification, turnover reports, multi-outlet comparison — [FlowLinks](https://www.flowlinks.ai/restaurants-cafes/table-turnover)
- Edge inference on Intel CPU/iGPU with OpenVINO INT8 is enough for a commercial product — [TableWatch](https://embeddedcomputing.com/technology/iot/edge-computing/transforming-restaurant-operations-with-ai-tablewatch-from-difinative-powered-by-intel-edge-processing). CPU-only PyTorch with YOLO11s is used in TableSense — [TableSense](https://github.com/KaranRay1/tablesense)
- Free and low-commitment onboarding (Wobot's free tier up to 10 cameras) is a go-to-market pattern in India — [Invincible India](https://theinvincibleindia.in/wobot-ai-deep-dive/)

### Inferences (proposed plan; the timelines are my estimates)
- **Phase 1: offline video prototype (2–4 weeks).** Record 5–10 hours of real footage from one partner restaurant with consent and signage, covering lunch and dinner peaks and lighting changes. Stack: YOLO11/26 (detect or pose) + ByteTrack via `supervision` + a polygon zone tool + a pure-Python state machine (EMPTY → SEATED → NEEDS_CLEARING → EMPTY). Hand-label table-state timelines and build the evaluation script before tuning. Skills: Python, OpenCV, Ultralytics/supervision.
- **Phase 2: single live camera (3–4 weeks).** RTSP ingest from an existing Hikvision/CP Plus/Dahua DVR/NVR (common in India), running on an edge box (Intel mini-PC with OpenVINO, or a Jetson Orin Nano). Handle reconnects, FPS throttling (2–5 FPS is enough for table states) and tiled inference for far tables. Run a 1–2 week shadow mode against a manual or POS log. Skills: video and networking, edge deployment, Docker.
- **Phase 3: dashboard and alerts (3–4 weeks).** Live floor map (FastAPI + WebSocket + React), staff override buttons, and alerts (WhatsApp Business API is likely more useful than SMS in India; ntfy or push also work). Alerts: table vacated and not cleared within X minutes; seated with no service within Y minutes. Gate alerts on the measured wrong-alert rate. Skills: full-stack web, product/UX with floor staff.
- **Phase 4: analytics (4–6 weeks).** Event-log warehouse (Postgres/Timescale) with turn time, dwell by party, dirty-table time, occupancy by hour, heatmaps and weekly reports. Fuse POS data (Petpooja, Posist and similar POS are common in India) to tie revenue to turns. Skills: data engineering, analytics.
- **Phase 5: multi-camera, multi-restaurant SaaS (3–6+ months).** Cross-camera table deduplication, a per-site calibration UI, fleet management and OTA updates for edge boxes, model monitoring and retraining on site-specific failures, tenant isolation, billing, a DPDP compliance pack (retention, deletion, audit logs, notices). Skills: MLOps, DevOps, security, plus field installation and sales.
- **Team**: Phases 1–3 need one strong CV/Python engineer and one part-time full-stack engineer. Phases 4–5 add a backend/data engineer, an MLOps/DevOps engineer, and a field-ops/installer for camera audits.

### Gaps
- No sourced industry benchmark for build timelines or team size.
- India-specific edge-hardware pricing and DVR/NVR RTSP compatibility were not researched here.

## Q5. Evaluation metrics to validate accuracy

### Takeaway
Measure at the level of table-state events over time, not just detector mAP. The key metrics are per-table state accuracy (time-weighted), transition precision/recall, transition latency, false-alert rate per table-hour, and alert precision as judged by staff. Validate against hand-labeled footage and POS timestamps.

### Cited Findings
- TableSense scores accuracy, transition delays, false transitions, and time wrongly marked "needs clearing" against hand-labeled CSVs, and staff rate each alert Right/Wrong before alerts go live — [TableSense](https://github.com/KaranRay1/tablesense)
- TableSight plans precision, recall, transition latency, per-table error rate and time-in-state against consented ground truth — [TableSight](https://github.com/hossain0707/AI-Restaurant-Monitoring-System)
- The JAIDA paper validated by comparing people counts to manual counts from recordings over one interval, with no numbers published, which illustrates weak validation — [DergiPark JAIDA](https://dergipark.org.tr/en/pub/jaida/article/1613993)
- Commercial latency anchor: about 60 s from vacancy to staff alert — [FlowLinks](https://www.flowlinks.ai/restaurants-cafes/table-turnover)
- Business-outcome metrics used in case studies: waiter response time, cleanup time, rating change — [SciForce](https://dev.to/sciforce/optimizing-multi-zone-restaurant-service-with-computer-vision-for-hospitality-1ha8); seating utilization — [Melonleaf](https://melonleaf.com/case-studies/customer-flow-restaurant-seat-occupancy-detection-via-ai-system-built-with-computer-vision/)

### Inferences (suggested metric set and targets; the targets are my proposals, not sourced)
- **Detection layer**: person recall and precision in table zones on frames sampled at peak hours.
- **State layer**: time-weighted per-table state accuracy (target ≥95% for occupied/empty); a confusion matrix across EMPTY / SEATED / NEEDS_CLEARING.
- **Event layer**: seat-down and leave event precision/recall within a ±60 s tolerance; median and p90 transition latency (target ≤60–90 s, matching the FlowLinks anchor).
- **Alert layer**: false alerts per table per service hour (target <0.1), and staff-judged alert precision (target ≥90% before enabling notifications).
- **Turn-time accuracy**: MAE of computed turn duration vs POS check open/close or manual log (target within ±3–5 min).
- **Robustness slices**: report the metrics separately for peak vs off-peak, day vs night lighting, and per camera, plus the share of errors caused by staff.
- **System**: end-to-end latency, edge FPS, uptime and stream-reconnect rate.

### Gaps
- No published industry targets for any of these metrics. Vendors don't disclose their numbers.
