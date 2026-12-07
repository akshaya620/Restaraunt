# Computer-Vision Pipeline for Real-Time Restaurant Table Occupancy (as of Nov 2026)

Scope: how each feature works (detect people, track them, assign them to table polygons, run a per-table state machine with timers and alerts, tell waiters from guests, detect uncleaned tables) and which open-source models and libraries to use. Written for a small team or student developer in India building a prototype.

Reference pipeline (inferred from the sources below):
RTSP CCTV stream -> frame sampler (5-10 FPS is enough for this task) -> person detector (+ tableware detector) -> multi-object tracker (persistent IDs) -> per-table PolygonZone membership (foot-point anchor) -> per-track dwell and role (staff/guest) -> per-table state machine (debounced) -> events/alerts (WebSocket/MQTT/DB) -> dashboard overlay (green/red polygons, timers, guest counts).

## 1. Which person/object detector to use for overhead/angled CCTV, and what the licenses mean

### Takeaway
There are two strong families. Ultralytics YOLO26/YOLO11 is the easiest to use, but it is AGPL-3.0, and that extends to models you train with it. Roboflow RF-DETR (Nano to Large) is Apache 2.0 and matches or beats YOLO on COCO at similar T4 latency. For a startup that will not open-source its code, RF-DETR (or another Apache/MIT detector) avoids buying an Ultralytics Enterprise license. For a student or open-source prototype, Ultralytics is the fastest way to get running.

### Cited Findings
- YOLO26 was released by Ultralytics on Jan 14, 2026 in five sizes and is licensed AGPL-3.0 — [Roboflow YOLO26 licensing](https://roboflow.com/model-licenses/yolo26); [BusinessWire release](https://www.businesswire.com/news/home/20260114168538/en)
- AGPL-3.0 also covers models trained with Ultralytics code on your own data. An Enterprise License is required to use Ultralytics YOLO without open-sourcing your whole project, including for internal business tools and commercial products. No public price is listed; you request a quote — [Ultralytics licensing](https://www.ultralytics.com/license); [Roboflow YOLO26 licensing](https://roboflow.com/model-licenses/yolo26)
- Every Roboflow plan includes a commercial YOLO26 license for models trained and deployed with Roboflow cloud. Self-hosting on your own hardware needs an Enterprise add-on — [Roboflow YOLO26 licensing](https://roboflow.com/model-licenses/yolo26)
- RF-DETR Nano to Large detection, all RF-DETR-Seg sizes and RF-DETR Keypoint are Apache 2.0. XL and 2XL use the Roboflow Platform Model License (PML 1.0), and commercial self-hosting of those needs the Enterprise add-on. The YOLOv8, YOLO11 and YOLO26 baselines are AGPL-3.0 — [RF-DETR benchmarks page](https://rfdetr.roboflow.com/develop/learn/benchmarks/); [RF-DETR README](https://raw.githubusercontent.com/roboflow/rf-detr/HEAD/README.md)
- COCO numbers (T4, TensorRT FP16, from Roboflow, so vendor-reported): RF-DETR-L 56.5 AP50:95 at 6.8 ms; YOLO11-X 50.9 AP at 10.5 ms; YOLO11-N 37.4 AP at 2.5 ms; YOLO26-X 56.9 AP at 9.6 ms; RF-DETR-2XL 60.1 AP at 17.2 ms; RF-DETR Nano 48.4 mAP at 2.3 ms. At the Nano tier YOLO26-N is reported as faster than RF-DETR-N — [RF-DETR benchmarks](https://rfdetr.roboflow.com/develop/learn/benchmarks/); [Roboflow RF-DETR vs YOLO blog](https://blog.roboflow.com/rf-detr-vs-yolo/)
- Caveat: Roboflow's own pages give slightly different YOLO26/YOLO11 figures, and the RF-DETR paper notes that reported latency evaluation "varies significantly between papers" — [RF-DETR paper arXiv 2511.09554](https://arxiv.org/html/2511.09554v1); [RF-DETR vs YOLO26 comparison](https://playground.roboflow.com/models/compare/rf-detr-vs-yolo26)
- Ultralytics docs examples now use YOLO26 (`yolo26n.pt`) by default. YOLO11/YOLOv8 examples still work but are older — [Ultralytics Region Counting guide](https://docs.ultralytics.com/guides/region-counting/)
- Roboflow's own dwell-time tutorial (Aug 2026) fine-tuned RF-DETR Small on 5,917 pedestrian images at 512x512 for up to 100 epochs with early stopping, using confidence 0.5, IoU 0.3 and max 300 detections — [Roboflow dwell time blog](https://roboflow.com/blog/dwell-time-and-zone-analytics)
- Existing restaurant projects use YOLO-family models: CafeVision uses YOLOv11x to detect people and empty tables (reports 91% accuracy on continuous video, with no measurement method given); an IJRASET paper uses YOLOv8 with a Django dashboard; a 2025 paper by Güler and Musa uses YOLO with a dynamic area-of-interest per table — [CafeVision](https://aaryan-kamdar.github.io/projects/cafevision.html); [IJRASET](https://www.ijraset.com/research-paper/real-time-restaurant-table-occupancy-monitoring-system); [Güler & Musa, JAIDA](https://dergipark.org.tr/en/pub/jaida/article/1613993)

### Inferences
- Recommended choices:
  - Open-source or student prototype: `yolo26s` or `yolo26m` (or `yolo11s/m`) through Ultralytics. You get detection, tracking, pose and the zone solutions in one package.
  - Closed-source commercial product: RF-DETR Small or Medium (Apache 2.0), with `supervision` + `trackers` for zones and tracking. This avoids AGPL entirely. If you still want YOLO commercially, the alternatives are an Ultralytics Enterprise license or Roboflow-hosted deployment.
- Pretrained COCO "person" works out of the box on angled CCTV. Very steep overhead fisheye views reduce accuracy, so fine-tune on 300-1,000 frames from the actual cameras (see Q7).
- Compute budget: a single mid-range NVIDIA GPU (RTX 3060 or a Jetson Orin-class device) running a small or medium model on TensorRT FP16 at 5-10 FPS per camera can handle several cameras. Occupancy logic does not need 30 FPS. This is inferred from the latency figures above, not benchmarked here.
- Use input sizes of 640-960. Seated people at far tables are small, so larger `imgsz` helps more than a larger model.

### Gaps
- I found no independent (non-vendor) benchmark of YOLO26 vs RF-DETR specifically on overhead restaurant CCTV.
- No published Ultralytics Enterprise license pricing; it is quote-based.
- YOLO-NAS (Deci) was not evaluated in this pass. Its pretrained-weights license historically restricted commercial use; verify before using.

## 2. Multi-object tracking: which tracker and how to handle occlusion

### Takeaway
On Roboflow's common-protocol re-evaluation, BoT-SORT (optionally with ReID) beats ByteTrack and OC-SORT on MOT17 identity metrics. ByteTrack is the simple, robust default. Restaurant cameras are static and guests sit still, so the main tracking problem is brief occlusion by passing waiters. In practice, a long lost-track buffer and table-level (not track-level) state logic matter more than which tracker you pick.

### Cited Findings
- MOT17 (Roboflow `trackers` v2.6/2.7, HOTA/IDF1/MOTA at default settings): SORT 58.4/69.9/67.2; ByteTrack 60.1/73.2/74.1; OC-SORT 61.9/76.4/76.0; C-BIoU 63.0/79.1/77.4; BoT-SORT 63.7/78.7/79.2; BoT-SORT+ReID 63.9/78.9/79.2 (64.6 HOTA tuned); McByte 64.1/79.7/79.1 — [Roboflow trackers evaluation results](https://trackers.roboflow.com/latest/evaluations/results/)
- Roboflow's guidance from the same page:
  - ByteTrack is "the default recommendation for most applications," especially with noisy confidence or crowded retail footage.
  - BoT-SORT suits camera motion and stable identities.
  - BoT-SORT + ReID helps most when the appearance encoder is trained on footage like yours.
  - McByte suits cases where identity consistency matters more than throughput (it needs SAM/Cutie dependencies).
  — [Roboflow trackers evaluation results](https://trackers.roboflow.com/latest/evaluations/results/)
- Original papers: BoT-SORT-ReID reports 80.5 MOTA / 80.2 IDF1 / 65.0 HOTA on MOT17 test. OC-SORT reports 63.2 HOTA on MOT17 and state-of-the-art 62.1 HOTA on MOT20 (heavy occlusion), against ByteTrack's 61.3 — [BoT-SORT arXiv 2206.14651](https://arxiv.org/pdf/2206.14651); [OC-SORT arXiv 2203.14360](https://arxiv.org/pdf/2203.14360)
- BoT-SORT's own paper says appearance cues fall short in crowded scenes because of partial occlusions. OccluTrack (a paper promoting its own method) reports BoT-SORT losing IDs under partial occlusion — [BoT-SORT](https://arxiv.org/pdf/2206.14651); [OccluTrack arXiv 2309.10360](https://arxiv.org/pdf/2309.10360)
- Roboflow `trackers` is Apache 2.0 and installs with `pip install trackers`. It plugs into any detector via `supervision` Detections — [trackers about](https://trackers.roboflow.com/latest/learn/about/); [PyPI trackers](https://pypi.org/project/trackers/2.2.0/)
- Ultralytics' tracker options listed in the current Region Counting docs: `botsort.yaml`, `bytetrack.yaml`, `ocsort.yaml`, `deepocsort.yaml`, `fasttrack.yaml`, with the default given as `tracktrack.yaml` — [Ultralytics Region Counting](https://docs.ultralytics.com/guides/region-counting/) (note: older Ultralytics versions only shipped botsort/bytetrack; check your installed version)
- Roboflow's dwell-time tutorial ByteTrack settings: min IoU 0.4, min consecutive frames 2, lost track buffer 60, track activation threshold 0.3. The lost buffer and consecutive-frame settings are the main levers for keeping IDs stable through brief misses — [Roboflow dwell time blog](https://roboflow.com/blog/dwell-time-and-zone-analytics)

### Inferences
- Recommendation: start with ByteTrack (simple, fast, no ReID weights). Switch to BoT-SORT (Ultralytics `botsort.yaml` with `with_reid`, or `trackers` BoT-SORT + ReID) if IDs swap when waiters walk between camera and guests.
- Set `lost_track_buffer` to roughly 2-5 s of frames (e.g. 30-50 at 10 FPS). A seated guest hidden for 3 s by a waiter should keep their ID.
- Do not make table state depend on a single track ID surviving. Count "people currently in polygon" per frame and smooth it over a window (Q4). A track ID switch then has no effect on occupancy, only on per-person dwell.
- DeepSORT and StrongSORT are older and heavier. The newer motion+IoU trackers with optional ReID have superseded them for this use case.

### Gaps
- No public benchmark exists for trackers on restaurant or dining footage. All numbers above are pedestrian, sports or dance datasets.

## 3. Defining tables as polygon zones, assigning people to tables, and counting guests

### Takeaway
Draw one polygon per table (table plus chairs footprint) once per camera. Assign each person to a table with an anchor-point test: BOTTOM_CENTER (feet or chair base) for angled views, CENTER for near-overhead views. Count guests as the debounced number of non-staff tracks inside the polygon. Both `supervision.PolygonZone` and Ultralytics `RegionCounter` implement this directly.

### Cited Findings
- `supervision.PolygonZone(polygon, triggering_anchors=(Position.BOTTOM_CENTER,), require_all_anchors=True, minimum_crossing_threshold=1, max_absent_frames=None)`. Key behaviour:
  - `trigger(detections, timestamp=None)` returns a boolean mask per detection.
  - `current_count` and `current_count_per_class` work without tracker IDs. `in_count`/`out_count` need a `tracker_id`.
  - `time_in_zone(detections)` returns dwell time per tracked detection (NaN if not confirmed inside).
  - `minimum_crossing_threshold` requires N consecutive observations before an entry or exit counts. This is built-in hysteresis.
  - `max_absent_frames` (default max(30, threshold+1)) is how long a track can vanish before its state is dropped.
  - `reset()` clears state.
  - The docs warn that membership is anchor-point based, not true box/polygon overlap; use mask/IoU methods if full overlap matters.
  — [supervision PolygonZone docs](https://supervision.roboflow.com/latest/detection/tools/polygon_zone/)
- `timestamp` must be passed on every call or never, must be finite and must be non-decreasing. Counts and dwell are otherwise measured in `trigger` calls (frames) — [supervision PolygonZone docs](https://supervision.roboflow.com/latest/detection/tools/polygon_zone/)
- Ultralytics `solutions.RegionCounter(region={"T1":[(x,y),...], "T2":[...]}, model="yolo26n.pt", classes=[0], tracker=...)` returns `results.region_counts` per frame and `results.plot_im`. It tests the bbox center against each polygon, and counts are per-frame (current occupancy, not cumulative). Related solutions: `ObjectCounter`, `TrackZone`, Heatmaps, Queue Management — [Ultralytics Region Counting](https://docs.ultralytics.com/guides/region-counting/)
- Roboflow's dwell tutorial uses the BOTTOM_CENTER anchor, so "a person's feet, not their box center, determine whether they are inside". It enables "Remove/Reset Out of Zone Detections" so timers clear when someone leaves, and uses a set of tracker IDs per video source for unique-visitor counts — [Roboflow dwell time blog](https://roboflow.com/blog/dwell-time-and-zone-analytics)
- The Roboflow Workflows "Time in Zone" block attaches `time_in_zone` (seconds) to each detection and works across multiple zones. It is a no-code option — [Roboflow docs: Time in Zone block](https://docs.roboflow.com/workflows/blocks/blocks/video-processing/timein-zone)
- Prior restaurant systems:
  - Polygon zones per table + YOLO11 + ByteTrack on a single overhead camera, with dwell per table — [Anas Saleem project, Contra](https://contra.com/p/W37cNv6B-real-time-restaurant-table-monitoring-system-computer-vision)
  - Bbox overlap with predefined table zones — [CafeVision](https://aaryan-kamdar.github.io/projects/cafevision.html)
  - Person/table box overlap plus temporal filtering to stop flicker — [IJRASET](https://www.ijraset.com/research-paper/real-time-restaurant-table-occupancy-monitoring-system)
  - Dynamic area-of-interest isolating each table to count people — [Güler & Musa 2025](https://dergipark.org.tr/en/pub/jaida/article/1613993)

### Inferences
- Polygon authoring: grab one frame per camera, click polygon vertices with Roboflow's PolygonZone web tool (polygonzone.roboflow.com), CVAT or a simple OpenCV mouse-callback script, and save as JSON `{camera_id: {table_id: [[x,y],...]}}`. Draw the polygon to cover the table plus the seating area where a seated person's lower-body or chair anchor lands, not just the tabletop.
- Anchor choice:
  - Angled CCTV (typical 30-60 degrees): BOTTOM_CENTER. A seated person's box bottom lands at the chair or under the table.
  - Near-overhead or fisheye: CENTER.
  - Adjacent tables where people sit back-to-back: combine anchor-in-polygon with an IoU(person box, table polygon) > ~0.2 tie-break, and assign each track to only one table (highest overlap).
- Seated filter: count a person as a guest at the table only if they have been in-zone for at least 10-20 s and their position has low velocity. This stops passers-by and waiters from counting. Optionally confirm "sitting" with YOLO-pose (hip-knee angle) or a box aspect-ratio heuristic (Q5).
- Guest count = median (or mode) of per-frame non-staff in-zone count over a sliding window of about 5-10 s. Using a median avoids momentary occlusion drops.
- Code skeleton (supervision + trackers, Apache/MIT stack; framework-agnostic):
  ```python
  import supervision as sv, numpy as np
  from rfdetr import RFDETRSmall            # Apache-2.0
  from trackers import ByteTrackTracker     # Apache-2.0 (check exact class name in your version)
  model = RFDETRSmall(); tracker = ByteTrackTracker()
  zones = {tid: sv.PolygonZone(np.array(poly), triggering_anchors=(sv.Position.BOTTOM_CENTER,))
           for tid, poly in tables.items()}
  for frame, ts in stream():                # ts = wall-clock seconds
      det = model.predict(frame, threshold=0.4)
      det = det[det.class_id == PERSON_ID]
      det = tracker.update(det)
      for tid, z in zones.items():
          inside = z.trigger(det, timestamp=ts)
          table_sm[tid].update(people=det[inside], ts=ts)   # state machine, Q4
  ```

### Gaps
- No published study quantifies accuracy of BOTTOM_CENTER vs CENTER vs IoU assignment for seated diners.
- I did not verify the exact class names in the `trackers` v2.x Python API. Check the docs at install time.

## 4. Table state machine: FREE -> OCCUPIED -> WAITING_FOR_SERVICE -> SERVED -> NEEDS_CLEANING -> FREE

### Takeaway
None of the sources publish a full restaurant state machine. Only hysteresis and temporal filtering are documented (IJRASET temporal filtering; supervision `minimum_crossing_threshold`; tracker lost buffers). The design below is engineering inference built on those primitives. Use wall-clock timestamps, asymmetric enter and exit thresholds, and evaluate table-level signals (smoothed counts) rather than individual track IDs.

### Cited Findings
- Temporal filtering is used to stabilise occupancy status and avoid rapid flicker — [IJRASET](https://www.ijraset.com/research-paper/real-time-restaurant-table-occupancy-monitoring-system)
- supervision provides `minimum_crossing_threshold` (N consecutive observations before entry/exit) and `max_absent_frames` as built-in debounce, plus `timestamp` for wall-clock dwell — [supervision PolygonZone](https://supervision.roboflow.com/latest/detection/tools/polygon_zone/)
- Roboflow's tutorial resets a person's timer when they leave the zone (Remove/Reset Out of Zone Detections) — [Roboflow dwell time blog](https://roboflow.com/blog/dwell-time-and-zone-analytics)
- A commercial-style case study maps each table to a camera zone, detects seating events, and distinguishes staff via uniform and movement patterns — [SciForce on DEV](https://dev.to/sciforce/optimizing-multi-zone-restaurant-service-with-computer-vision-for-hospitality-1ha8)

### Inferences (recommended design)
- Per-table signals, computed each processed frame:
  - `g` = smoothed guest count (median over 5-10 s)
  - `staff_near` = any staff track inside the table polygon or a buffered polygon (polygon dilated ~0.5-1 m), sustained for at least 2-3 s
  - `items` = tableware count or dirty score (Q6)
- States and transitions (thresholds are suggested defaults to tune):
  1. FREE (green): goes to OCCUPIED when `g >= 1` continuously for T_enter = 20-30 s. This filters people walking past or briefly standing.
  2. OCCUPIED (red): set `seated_at = ts`, show a timer and guest count = `max`/mode of `g` during the first minutes. If there is no staff visit since `seated_at` for 5 min, go to WAITING_FOR_SERVICE.
  3. WAITING_FOR_SERVICE (red + alert): raise the alert once (deduplicate) and go to SERVED on the first valid `staff_near` event.
  4. SERVED (red): record `last_staff_visit`. Optionally go back to WAITING if no visit for a configurable gap, e.g. 15 min, for "need attention".
  5. Any occupied state goes to VACATED when `g == 0` continuously for T_exit = 60-120 s. The exit timer is longer than the enter timer (asymmetric hysteresis), so a guest going to the washroom or a waiter blocking the view does not reset the table.
  6. VACATED goes to NEEDS_CLEANING (amber + alert) if `items > 0` or the dirty score is above threshold; otherwise it goes to FREE.
  7. NEEDS_CLEANING goes to FREE when a staff visit is followed by the dirty score dropping below threshold for at least 10-20 s. Escalate the alert if the table is still dirty after N minutes.
- Implementation tips:
  - Use wall-clock time (`time.monotonic()` or stream PTS), never frame counts, because RTSP frame rates fluctuate and drop.
  - Keep state in a small class per table and persist events (table_id, state, ts, guest_count) to SQLite/Postgres for analytics such as turn time and average wait.
  - Publish state changes over WebSocket/MQTT to the dashboard. The overlay draws polygons green/red/amber (`sv.PolygonZoneAnnotator` or `cv2.polylines`) with a timer label.
  - Handle camera dropout with an UNKNOWN state, so a frozen stream does not trigger false "vacated" or "waiting" alerts.
  - Provide a manual override in the UI (staff can mark a table free or cleaned). Real deployments need this.

### Gaps
- No public source specifies the thresholds commercial products use (e.g. the 5-minute service rule is a business rule from the brief, not from a CV paper).
- No public evaluation of false-alert rates for "waiting for service" alerts.

## 5. Waiter vs customer classification

### Takeaway
No restaurant-specific benchmark exists. Practical systems combine uniform/appearance recognition with movement and zone cues. For a prototype, the most reliable approach is a custom 2-class detector (`staff`, `guest`), fine-tuned on frames from the actual restaurant where staff wear a consistent uniform. Add motion and pose heuristics on top: staff stand and move between tables, guests sit and stay.

### Cited Findings
- SciForce's restaurant system identifies waitstaff by clothing ("uniform recognition") plus movement patterns — [SciForce on DEV](https://dev.to/sciforce/optimizing-multi-zone-restaurant-service-with-computer-vision-for-hospitality-1ha8)
- A patent describes learning a virtual model of each workplace's uniform variations, so staff can be detected without capturing personally identifiable information. It notes generic classifiers often fail to separate staff from customers when the uniform isn't learned — [USPTO 12548217](https://image-ppubs.uspto.gov/dirsearch-public/print/downloadPdf/12548217)
- A supermarket tracking paper notes it is hard to tell customers and staff apart without uniforms, and proposes movement-pattern recognition — [arXiv 2005.08009](https://ar5iv.labs.arxiv.org/html/2005.08009)
- A CCTV shop study separated customers and employees by floor region (customer area vs staff area), because the detector only outputs "person" — [arXiv 2411.03724](https://arxiv.org/pdf/2411.03724)
- A YOLOv8 study identifies authorized personnel by attire in CCTV — [arXiv 2404.00645](https://arxiv.org/abs/2404.00645v2)
- Roboflow Universe has public restaurant datasets and models with guest/staff/table classes, e.g. RestoInsight-Detection (YOLOv11; guests, staff, tables) and RCDTv1 — [RestoInsight](https://universe.roboflow.com/cctv-ql3ww/restoinsight-detection); [RCDTv1](https://universe.roboflow.com/dineflowmonitor/rcdtv1-zbaht); [restaurant dataset](https://universe.roboflow.com/test-mlher/restaurant-xdxm2)

### Inferences
- Options ranked by practicality:
  1. Custom 2-class detector (`staff`, `guest`, plus `person_unknown` if helpful). Label 300-800 frames from the target cameras across shifts and lighting. This works best when the restaurant has a uniform, which is common in Indian chain and QSR outlets.
  2. Two-stage approach: person detector, then a crop classifier (YOLO26-cls or a small CNN/CLIP-embedding + logistic regression) on each track. Take a majority vote over the track's lifetime, so one bad frame does not flip the role. This is easy to retrain per restaurant.
  3. Uniform colour heuristic: HSV histogram of the torso crop (middle third of the bbox) compared to a reference uniform colour. Cheap, with zero training, but brittle under warm restaurant lighting and when guests wear similar colours. Use only as a bootstrap or tie-breaker.
  4. Behaviour cues: staff tracks are standing (YOLO-pose or box aspect ratio height/width > ~2), move between multiple table polygons, enter from the kitchen or service door zone, and rarely sit for more than 2-3 min. Track-level features, such as the number of distinct tables visited in the last 10 min, are strong signals.
  5. ReID gallery: enrol staff appearance embeddings at shift start (OSNet-style ReID used by BoT-SORT/trackers). Useful for multi-camera, but there are privacy concerns. It is not needed for a prototype.
- "Staff visit" event = a staff-classified track standing within the table's buffered polygon for at least 2-3 s. This avoids counting a waiter merely walking past.
- Pose for sitting vs standing: Ultralytics YOLO26/YOLO11-pose (AGPL) or RF-DETR Keypoint (Apache 2.0) give 17 COCO keypoints. A hip-knee-ankle angle of about 90-120 degrees, or knees near hip height, indicates sitting. This is inference; tables often occlude legs, so fall back to bbox aspect ratio and low velocity.
- Privacy: avoid face recognition. Under India's DPDP Act 2023, using appearance and uniform only (no biometric identity) reduces compliance burden. Signage about CCTV analytics is advisable. (This is an inference; legal detail was not researched here.)

### Gaps
- No public benchmark of staff-vs-customer accuracy for restaurants. The Universe datasets lack documented size, quality and licence.
- I did not find a published YOLO-pose sitting-classification accuracy for cluttered dining scenes.

## 6. Detecting a "dirty/uncleaned" table

### Takeaway
There is no peer-reviewed benchmark. The practical approaches are:
- (a) COCO tableware classes ("cup", "bowl", "wine glass", "fork", "knife", "spoon", "bottle", "dining table") detected inside the table polygon after guests leave
- (b) a custom-trained detector or classifier ("table_clean"/"table_dirty", or plate/cup/tissue/food-waste classes) using Roboflow Universe datasets as a seed
- (c) image difference against a clean reference image of each table

Combining (b) and (c), run only in the VACATED state, is the most robust.

### Cited Findings
- Public Roboflow Universe datasets for table status:
  - "Table Status Tracking": table/occupied/dirty
  - "restraunt_zal": table_busy/table_clean/table_dirty
  - "table": dirty/clean
  - "Table Detection": 2,132 images, "dirty-tables" annotations
  - "Table Cleanliness Detection" and "table_cleanliness"
  - "restuarant_item_detection": spoon, plate, cup, table
  Most pages lack documented class counts and licences — [Table Status Tracking](https://universe.roboflow.com/jose-gabriel-islas/table-status-tracking); [restraunt_zal](https://universe.roboflow.com/mtregubenko/restraunt_zal); [table (esw)](https://universe.roboflow.com/esw-eiuoz/table-wsvlw); [Table Detection](https://universe.roboflow.com/varun-qlsfy/table-detection-gomjy); [Table Cleanliness Detection](https://universe.roboflow.com/parth-more/table-cleanliness-detection); [table_cleanliness](https://universe.roboflow.com/acv-sxx8d/table_cleanliness-4plxd); [restuarant_item_detection](https://universe.roboflow.com/dineflowmonitor/restuarant_item_detection-nzq7x)
- CafeVision detects "empty table regions" together with people using YOLOv11x — [CafeVision](https://aaryan-kamdar.github.io/projects/cafevision.html)

### Inferences
- Approach A (zero-shot, quick): run a COCO detector and filter cup/bowl/wine glass/bottle/fork/knife/spoon (plus "pizza", "sandwich" and other food classes) whose box centre lies inside the tabletop polygon. Small cutlery seen from ceiling height is often missed, so use `imgsz` 1280 or crop each table ROI and run detection on the crop (tiling/SAHI-style).
- Approach B (custom): crop each table ROI and train an image classifier (clean/dirty) or detector (plate, glass, cup, tissue, food_waste, bill_folder). Indian restaurants use thalis, steel tumblers and katoris that COCO does not cover well, so custom labels are worth it. Roughly 200-500 table crops per class from your own cameras gives a usable prototype classifier (inference; see Q7 for Ultralytics' production-scale guidance).
- Approach C (reference diff): store a clean reference crop per table (refreshed whenever the table is confirmed clean and empty). When VACATED, compute SSIM or absolute diff on a blurred, illumination-normalised tabletop crop. If the changed-pixel fraction exceeds a threshold, mark it dirty. Cheap and needs no training, but sensitive to lighting changes, moved chairs and people's shadows. Mask out chair regions and only use the tabletop polygon.
- Gate dirty detection on state: run it only after guests leave (no person in the polygon). This removes hands and arms as false positives and saves compute.
- "Cleaned" confirmation = staff visit + dirty score below threshold for at least 10-20 s. Update the clean reference image at that moment.

### Gaps
- No public, well-documented restaurant tableware dataset with Indian dishware was found.
- No accuracy numbers exist for any of the dirty-table datasets listed above.

## 7. Datasets, annotation tools, and how many images to fine-tune

### Takeaway
Bootstrap with COCO-pretrained weights plus Roboflow Universe restaurant datasets. Then label a few hundred to a couple of thousand frames from your own cameras (CVAT, Label Studio or Roboflow Annotate) and iterate with active learning on low-confidence frames. Ultralytics' production guidance (1,500+ images and 10,000+ instances per class) is the high bar. Prototypes fine-tuning from COCO typically need far fewer.

### Cited Findings
- Ultralytics training tips:
  - At least 1,500 images per class and 10,000 labelled instances per class for best results
  - 0-10% background (no-object) images to reduce false positives
  - Label every instance in every image (partial labelling breaks training)
  - Use tight boxes
  — [Ultralytics tips for best training results](https://docs.ultralytics.com/yolov5/tutorials/tips_for_best_training_results/)
- Roboflow's dwell tutorial trained RF-DETR Small on a 5,917-image pedestrian dataset (4,142/1,183/592 split). It recommends periodically reviewing low-confidence live detections and adding them to the dataset for retraining — [Roboflow dwell time blog](https://roboflow.com/blog/dwell-time-and-zone-analytics)
- Public restaurant-oriented datasets on Roboflow Universe: RestoInsight-Detection (guests, staff, tables), RCDTv1, the restaurant dataset, foh-table-detection, dining_table, Dinner_Table_Detection, plus the table cleanliness sets in Q6 — [RestoInsight](https://universe.roboflow.com/cctv-ql3ww/restoinsight-detection); [foh-table-detection](https://universe.roboflow.com/yerramsetti-laahir/foh-table-detection); [dining_table](https://universe.roboflow.com/neurorestroai/dining_table-wzwso); [Dinner_Table_Detection](https://universe.roboflow.com/rizal-ai/dinner_table_detection)
- CafeVision used augmentation for occlusion, lighting variation and viewing angle — [CafeVision](https://aaryan-kamdar.github.io/projects/cafevision.html)

### Inferences
- Practical plan:
  1. Record 2-4 h of footage per camera across lunch, dinner and empty periods.
  2. Sample 1 frame every 5-10 s to avoid near-duplicates.
  3. Pre-label with a COCO model (model-assisted labelling in CVAT, Label Studio with an ML backend, or Roboflow Label Assist), then correct.
  4. Start with about 500 frames (staff/guest boxes), train, deploy, mine failures, and grow to 1,500-3,000.
- Tool choice:
  - CVAT: open-source (MIT), self-hostable, has video interpolation. Good for tracking-style labels.
  - Label Studio: Apache 2.0 Community edition, flexible.
  - Roboflow: hosted, fastest workflow, free tier makes datasets public. Mind data privacy for restaurant CCTV.
- Use a camera-level split (train on some cameras or days, validate on others) to measure real generalisation.
- (Tool licences are from general knowledge and were not verified in this research pass.)

### Gaps
- I found no large public restaurant CCTV dataset with person-role and table-state labels (beyond small, undocumented Universe projects).
- No published study gives the minimum images needed for staff/guest fine-tuning.

## 8. Open-source repos and code patterns for table occupancy and dwell time

### Takeaway
There are few polished end-to-end OSS restaurant repos. The best building blocks are Roboflow's `supervision` examples (time-in-zone, dwell time), Ultralytics Solutions (RegionCounter, TrackZone, QueueManagement, Heatmaps), and small student projects like CafeVision to use as reference.

### Cited Findings
- CafeVision (YOLOv11x + OpenCV, zone-overlap occupancy): https://github.com/aaryan-kamdar/CafeVision-RealTimeTableOccupancy — [CafeVision page](https://aaryan-kamdar.github.io/projects/cafevision.html)
- Ultralytics Solutions: RegionCounter (multi-zone current counts), ObjectCounter, TrackZone, Heatmaps, Queue Management — [Ultralytics Region Counting](https://docs.ultralytics.com/guides/region-counting/)
- supervision README links a "Dwell Time Analysis with Computer Vision | Real-Time Stream Processing" tutorial (time-in-zone example) — [supervision README](https://raw.githubusercontent.com/roboflow/supervision/main/README.md)
- Roboflow retail-queue tutorial uses Inference + Supervision to log per-person wait times to CSV. This is a close analogue to "guest waiting time" — [Roboflow retail queues blog](https://roboflow.com/blog/monitor-retail-queues)
- Roboflow Workflows offers a no-code pipeline: video input, detector, ByteTrack, Time in Zone, visualisation — [Roboflow video processing workflows](https://blog.roboflow.com/video-processing-roboflow-workflows/); [Time in Zone block](https://docs.roboflow.com/workflows/blocks/blocks/video-processing/timein-zone)
- Other reference implementations (write-ups, not necessarily open code):
  - YOLO11 + ByteTrack + per-table polygons — [Contra project](https://contra.com/p/W37cNv6B-real-time-restaurant-table-monitoring-system-computer-vision)
  - YOLOv8 + Django dashboard — [IJRASET](https://www.ijraset.com/research-paper/real-time-restaurant-table-occupancy-monitoring-system)
  - Ultralytics restaurant blog — [Ultralytics blog](https://www.ultralytics.com/blog/streamlining-operations-using-vision-ai-in-restaurants)
  - Patent on "staying state display" (seat/stay status display) — [USPTO 11212487](https://image-ppubs.uspto.gov/dirsearch-public/print/downloadPdf/11212487)

### Inferences
- Suggested stack for an Indian student/startup prototype:
  - Video ingest: OpenCV/FFmpeg RTSP from existing Hikvision/CP Plus/Dahua NVRs (sub-stream 720p is enough). Use the `supervision` `InferencePipeline` or a threaded reader that always takes the latest frame.
  - Detection: RF-DETR-S (Apache) or YOLO26s (AGPL), exported to ONNX/TensorRT.
  - Tracking: `trackers` ByteTrack/BoT-SORT (Apache) or the Ultralytics built-in trackers.
  - Zones and annotation: `supervision` PolygonZone + PolygonZoneAnnotator. Table polygons are kept in JSON and edited through a small web UI.
  - Logic: a Python state-machine class per table; events go to SQLite/Postgres and a FastAPI WebSocket to a React or Streamlit dashboard; alerts go to the Telegram/WhatsApp Business API or a staff tablet.
  - Scaling to many cameras/sites: NVIDIA DeepStream (nvinfer + nvtracker NvDCF/NvSORT + nvdsanalytics ROI filtering) on Jetson. More complex; use it after the prototype. (DeepStream specifics were not fetched in this pass.)
- Hardware: an RTX 3060/4060 desktop or Jetson Orin Nano can likely process 4-8 cameras at 5 FPS with small models. This is inferred from the T4 latency figures in Q1 and is unverified.

### Gaps
- NVIDIA DeepStream nvdsanalytics ROI/overcrowding examples were not fetched. Verify the current DeepStream version and licence (NVIDIA proprietary SDK, free to use).
- The `supervision` licence (believed MIT) was not confirmed by a fetched source in this pass. Check the GitHub repo.
- I found no actively maintained, well-starred GitHub repo that implements the full waiter-alert and dirty-table workflow end to end.
