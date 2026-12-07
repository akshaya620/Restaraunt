# CCTV Ingestion & Compute Hardware for Real-Time AI Table Tracking (India, 2026)

Scope: pulling live video from a restaurant's existing CCTV (DVR/NVR) and sizing edge, cloud or hybrid compute for person detection and tracking across multiple cameras. Research date: Nov 2026. Prices are from snapshots of reseller and aggregator listings, so check current prices before buying.

---

## 1. Pulling live streams from common Indian CCTV brands (Hikvision, Dahua, CP Plus, Godrej): RTSP/ONVIF, main vs sub-stream, codecs, DVR vs NVR

### Takeaway
Every mainstream Indian CCTV brand exposes RTSP, usually on port 554. Hikvision and Dahua use fixed, well-documented URL patterns. CP Plus "Orange Line" usually follows the Dahua pattern, but other CP Plus lines vary by model and need testing. With an existing analog (DVR) system you can only pull streams through the DVR, and DVR sub-streams are tiny (CIF/WD1). Plan to use the DVR **main** stream for AI. IP (NVR) systems give 720p-class sub-streams that suit detection.

### Cited Findings
- **Hikvision RTSP format:** `rtsp://user:pass@IP:554/Streaming/Channels/101` gives channel 1 main stream; `/Streaming/Channels/102` gives channel 1 sub-stream. The pattern is channel number followed by stream number (01 = main, 02 = sub), so channel 17 main is `/Streaming/channels/1701`. — [Hikvision tech bulletin (PDF)](https://us-legacy.hikvision.com/sites/default/files/tb/tb_rtsp_and_http_urls_120915us.pdf); [Hikvision USA support: RTSP from NVR/DVR](https://supportusa.hikvision.com/support/solutions/articles/17000129024-do-you-have-an-example-showing-the-format-for-getting-a-rtsp-stream-from-a-nvr-dvr-); [securitycamcenter](https://securitycamcenter.com/rtsp-url-address-format-hikvision/)
- **Dahua RTSP format:** `rtsp://user:pass@IP:554/cam/realmonitor?channel=1&subtype=0` gives the main stream. `subtype=1` gives the sub-stream, which is lower resolution but faster. — [Riel: Dahua RTSP & ONVIF](https://riel.hu/en/support/knowledge/first-steps-2/dahua-rtsp-and-onvif-connect); [getscw RTSP URL list](https://www.getscw.com/decoding/rtsp)
- **CP Plus:** One guide says the Dahua-style format covers CP Plus (Orange Line) and many Dahua OEM brands. Another warns: "use the model manual first; do not assume one universal CP Plus RTSP URL". Some models expose RTSP directly, while others are easier through ONVIF discovery or NVR channel setup. ONVIF support varies by model. — [SmartRTSP CP Plus guide (India)](https://www.smartrtsp.com/en-in/cameras/cp-plus-rtsp-onvif); [SmartRTSP RTSP URL list](https://www.smartrtsp.com/guides/rtsp-url-list)
- **CP Plus consumer/Wi-Fi cameras** (e.g., E41A, E-35A) use a different format: `rtsp://[camera-ip]:5543/live/channel1`. A TP-Link community user confirmed it plays in VLC. — [iSpyConnect CP Plus](https://www.ispyconnect.com/man.aspx?n=cp+plus&page=0); [TP-Link community thread](https://community.tp-link.com/en/home/forum/topic/847994)
- **CP Plus DVR in practice:** One Home Assistant user hit ONVIF errors on a CP Plus DVR and got it working with the generic RTSP integration, noting "make sure you have RTSP enabled on your DVR". — [Home Assistant community](https://community.home-assistant.io/t/cp-plus-integration/431192)
- **Lockout risk:** One report says a CP Plus camera that receives a wrong password on the first URL pull blocks the requesting client's IP straight away. Check credentials before scripting retries. — [TP-Link community thread](https://community.tp-link.com/en/home/forum/topic/847994)
- **Security:** Do not expose RTSP or ONVIF ports directly to the internet. Use a VPN for remote access. — [SmartRTSP CP Plus guide](https://www.smartrtsp.com/en-in/cameras/cp-plus-rtsp-onvif)
- **Analog DVR sub-stream limits (Hikvision Turbo HD):** On DS-72xx Turbo HD DVRs the sub-stream is specified as WD1, 4CIF or CIF. Some models run WD1/4CIF at only 12 fps, with CIF at 25/30 fps. The main stream reaches 1080p. "1080p Lite" mode changes the available resolutions and frame rates. — [Hikvision DS-72xxHQHI-K datasheet](https://us-legacy.hikvision.com/sites/default/files/data_sheet/thd_ds-72xxhqhi-kx_series_091020na.pdf); [DS-7204HQHI-K1-B manual](https://manualmachine.com/hikvision/ds7204hqhik1b/8122548-user-manual); [Hikvision DVR manual (manualslib)](https://www.manualslib.com/manual/851883/Hikvision-Dvr.html?page=7); [DS-7204HQHI-K1 manual](https://manualmachine.com/hikvision/ds7204hqhik1/8122455-user-manual)
- **Anecdote:** One user pulling RTSP from a Turbo HD DVR (DS-7208HGHI-SH) into Blue Iris could not get above 960H. — [IPCamTalk post](https://www.ipcamtalk.com/goto/post?id=518144)
- **Codec:** H.264 has the widest compatibility. "H.265 has better compression, but less compatibility," and only some browsers play H.265. — [Frigate camera setup docs](https://docs.frigate.video/frigate/camera_setup)
- **Multiple streams per camera:** Cameras with several substreams let you use different resolutions for detection, live view and recording without re-encoding. — [Frigate hardware docs](https://docs.frigate.video/frigate/hardware)

### Inferences
- **Practical setup checklist (synthesised from the sources above):**
  1. Log in to the DVR/NVR web UI.
  2. Under Network, confirm that RTSP is enabled (port 554) and, if needed, enable ONVIF and create an ONVIF user (Hikvision: Network > Advanced > Integration Protocol).
  3. Create a dedicated low-privilege "viewer" user for the AI box.
  4. Test each channel's main and sub URLs in VLC or ffprobe.
  5. Give the DVR/NVR a static IP address.
- Pull streams **from the DVR/NVR** rather than from each camera. This is the only option for analog cameras, and with IP cameras it avoids reconfiguring every camera. The cost is that the recorder's streaming capacity, which is often capped at a few concurrent RTSP sessions, becomes a constraint. A local restreamer such as go2rtc or MediaMTX (see Section 6) means the DVR serves each stream only once.
- **Analog DVR:** the sub-stream (CIF 352x240/288 or WD1 960x480/576) is likely too low-resolution to detect seated people at distant tables. Use the main stream (1080p or 1080p-Lite) for AI and downscale it on the edge box. The cost is more decode work per stream.
- **Godrej:** no source on Godrej RTSP formats turned up. Godrej Security Solutions recorders are widely reported to be OEM/rebadged units, so try the Hikvision and Dahua patterns first and confirm via ONVIF Device Manager (unverified, see Gaps).
- If the main stream is H.265, use hardware decode (NVDEC on Jetson/RTX, QuickSync on Intel). Many DVRs let you switch encoding to H.264 per channel, which makes OpenCV/FFmpeg pipelines simpler.

### Gaps
- I found no official CP Plus or Godrej RTSP/ONVIF documentation. Formats need on-site testing.
- I found no source on the maximum number of concurrent RTSP sessions on typical Indian 4/8/16-channel DVRs.
- Dahua XVR and CP Plus DVR sub-stream resolution limits were not verified. They are likely similar to Hikvision's (CIF/D1).

---

## 2. Camera placement, angle and resolution for reliable table occupancy detection; tables per camera

### Takeaway
The proven pattern is one elevated or overhead camera with a polygon zone drawn per table. A detected person (or their bounding-box overlap) inside a zone marks the table occupied, and a tracker (ByteTrack/DeepSORT) supplies dwell time. Public demos cover about 7 tables per camera. I found no hard maximum; it depends on resolution, mounting height and occlusion.

### Cited Findings
- A YOLO11 + ByteTrack project on a single overhead feed maps person detections to polygon zones drawn per table and tracks occupancy duration. Its demo covers 7 tables from one camera "with no sensors or hardware changes". — [Contra: Real-time restaurant table monitoring](https://contra.com/p/W37cNv6B-real-time-restaurant-table-monitoring-system-computer-vision)
- CaféVision runs YOLOv11x on a ceiling-mounted feed. It infers occupancy from how much each person's box overlaps a predefined table zone and reports about 91% accuracy on continuous video (self-reported). — [CaféVision project](https://aaryan-kamdar.github.io/projects/cafevision.html)
- A 2025 peer-reviewed paper (JAIDA) trains YOLO on a custom table dataset and counts people around each detected table. Validation was a small-scale manual review of recordings. — [JAIDA article](https://dergipark.org.tr/en/pub/jaida/article/1613993)
- A write-up on a chain of about 1,200 locations maps each table to a predefined zone and uses YOLO + DeepSORT. — [DEV Community / SciForce](https://dev.to/sciforce/optimizing-multi-zone-restaurant-service-with-computer-vision-for-hospitality-1ha8)
- A patent application notes that seat detection zones drift when chairs or tables move, and that far tables look smaller, which hurts accuracy. It proposes periodic re-detection of tables and distance-based zone scaling. — [USPTO 11212487](https://image-ppubs.uspto.gov/dirsearch-public/print/downloadPdf/11212487)
- Ultralytics describes restaurant vision-AI uses including occupancy/queue monitoring. — [Ultralytics blog](https://www.ultralytics.com/blog/streamlining-operations-using-vision-ai-in-restaurants)
- **Resolution vs model input:** Detection models run at about 320x320. Higher input resolution does not improve accuracy in general, but "Larger resolutions do improve performance if the objects are very small in the frame". Frigate's example uses 1280x720 for detection. — [Frigate camera setup docs](https://docs.frigate.video/frigate/camera_setup)
- Frigate suggests 5 MP or lower; some 4K+ cameras (Reolink) have caused problems. — [Frigate hardware docs](https://docs.frigate.video/frigate/hardware)

### Inferences
- **Mounting:** a high corner or ceiling mount looking down at roughly 30-60 degrees minimises occlusion between diners. Typical existing security cameras face entrances or tills, so some cameras may need re-aiming, or one or two added cameras over the dining floor.
- **Tables per camera:** at 1080p, a 2-4 MP camera covering a small dining zone can probably handle about 6-12 tables when they are within roughly 8-10 m. Treat about 7 as a validated baseline from the demo above and verify on site.
- **Practical sizing rule:** a seated person should span at least about 40-60 px tall in the frame fed to the detector. If far tables fall below this, use tiling/cropping per zone or higher-resolution input (640 rather than 320).
- Use "person in zone for more than N seconds" plus hysteresis (for example, unoccupied only after 60-120 s with no person) to avoid flicker from waiters passing through. Waiters cause false positives, so consider zone-dwell thresholds or a staff-uniform classifier.

### Gaps
- I found no rigorous published study on maximum tables per camera, or on accuracy as a function of camera height or angle.
- I found no data on how well 1080p-Lite analog feeds work for seated-person detection specifically.

---

## 3. Edge compute options: streams per device at 5-15 FPS with YOLO-class models, and prices

### Takeaway
Inference is rarely the bottleneck. A Jetson Orin Nano Super runs a nano YOLO at about 4-5 ms per frame (TensorRT FP16), roughly 200 inferences/s. At 5 FPS per camera that leaves headroom for 16+ cameras on paper; video **decode** and pre/post-processing set the real limit. An Intel N100/N150 mini PC with OpenVINO (about 15-30 ms per inference) suits a small 4-8 camera restaurant. A mini PC with an RTX 3050-class GPU handles 16-32 cameras comfortably. Frigate no longer recommends Google Coral for new installs.

### Cited Findings

**NVIDIA Jetson**
- **Ultralytics benchmark (YOLO26n, 640 input), Jetson Orin Nano Super Developer Kit:**
  - PyTorch: 15.60 ms/im
  - TensorRT FP32: 7.53 ms
  - TensorRT FP16: 4.57 ms
  - TensorRT INT8: 3.80 ms
  - Inference only; excludes pre/post-processing.

  — [Ultralytics Jetson guide](https://docs.ultralytics.com/guides/nvidia-jetson/)
- **Same benchmark on Jetson Orin NX 16 GB:**
  - PyTorch: 13.90 ms
  - TensorRT FP32: 7.01 ms
  - TensorRT FP16: 4.13 ms
  - TensorRT INT8: 3.49 ms

  — [Ultralytics Jetson guide](https://docs.ultralytics.com/guides/nvidia-jetson/)
- **Specs:** Orin Nano Super is 67 TOPS with 8 GB LPDDR5 (102 GB/s). Orin NX 16 GB is 100 TOPS. — [Ultralytics Jetson guide](https://docs.ultralytics.com/guides/nvidia-jetson/)
- **Frigate on Jetson:** inference is "typically 20-40 ms for most models". The DLA uses less power but adds some latency. — [Frigate hardware docs](https://docs.frigate.video/frigate/hardware)
- **DeepStream multi-stream example:** 4x 720p RTSP at 30 fps (120 fps aggregate) ran at about 66% GPU utilisation using RF-DETR Nano on an Orin NX 16 GB. — [Roboflow: RF-DETR + DeepStream](https://roboflow.com/blog/rf-detr-nvidia-deepstream)
- An unverified vendor-neutral overview says one Orin Nano pipeline can process 4-8 simultaneous 1080p streams at reduced FPS, or 1-2 at full frame rate. — [applied-ee Jetson Orin Nano notes](https://applied-ee.github.io/embedded/docs/edge-ai/hardware-accelerators/jetson-orin-nano/)
- NVIDIA's DeepStream FAQ says Orin (Nano) "does not have HW encoder", so re-encoding an annotated output must use a software encoder. — [DeepStream FAQ](https://docs.nvidia.com/metropolis/deepstream/7.1/text/DS_FAQ.html)
- NVIDIA publishes official multi-stream numbers in its DeepStream performance pages. — [DeepStream performance](https://docs.nvidia.com/metropolis/deepstream/dev-guide/text/DS_Performance.html); see also the [Ultralytics DeepStream on Jetson guide](https://docs.ultralytics.com/guides/deepstream-nvidia-jetson)
- **Price, Orin Nano Super Developer Kit:**
  - USD list price is $249 ([SparkFun](https://www.sparkfun.com/nvidia-jetson-orin-nano-developer-kit.html); [DFRobot](https://www.dfrobot.com/product-2900.html); [NVIDIA marketplace](https://marketplace.nvidia.com/en-us/enterprise/robotics-edge/jetson-orin-nano-super-developer-kit)). SparkFun warns of possible price adjustments due to component costs and tariffs.
  - India: IndiaMART listings show about Rs 30,000-33,000 ([IndiaMART](https://m.indiamart.com/proddetail/nvidia-jetson-orin-nano-super-ipc-2200-on-computers-2855704346562.html)).
  - A "Made in India" deployment kit (not the official dev kit) from ThinkRobotics sells for about Rs 65,550 ([ThinkRobotics](https://thinkrobotics.com/products/nvidia-jetson-orin-super-nano-deployment-kit-made-in-india)).

**Intel mini PC + OpenVINO (Frigate benchmarks)**

| Hardware | MobileNetV2 | YOLOv9 | YOLO-NAS | Notes |
|---|---|---|---|---|
| N100 | ~15 ms | s-320: 30 ms | 320: ~25 ms | One detector instance only |
| N150 | ~15 ms | t-320: 16 ms; s-320: 24 ms | — | |
| UHD 730 | ~10 ms | t-320: 14 ms | — | |
| Iris Xe | ~10 ms | t-320: 6 ms; s-320: 8 ms; s-640: 16 ms | — | |
| Intel NPU | ~6 ms | s-320: 11 ms | — | |

— [Frigate hardware docs](https://docs.frigate.video/frigate/hardware)
- Frigate notes that the Beelink EQ13 (N200-class) handles "several 1080p cameras with low-medium activity", while Core Ultra 125H-class machines handle "a significant number". — [Frigate hardware docs](https://docs.frigate.video/frigate/hardware)
- **Price (India):**
  - Smartprix lists Skullsaints Rudra (N150, 16 GB, 128 GB SSD) at about Rs 31,999 and Agni at Rs 33,999 (snapshot, 2026) ([Smartprix mini PCs](https://www.smartprix.com/computers/mini-type)).
  - Ubuy lists an imported Beelink N150 16 GB at about Rs 50,093 ([Ubuy](https://www.ubuy.co.in/productde/IEUUENZ5M-beelink-eq12-business-mini-pc-intel-4-core-n100-processor-16gb-ddr5-500g-ssd-4k-dual-hdmi2-0-2-4g-5g-wifi-usb-3-0-type-c-dual-gigabit-ethernet)).
  - A forum notes that Chinese mini-PC brands are often 2-3x their US price in India ([DesiDime](https://www.desidime.com/discussions/intel-n100-n150-pc-efficient-from-asus-now-available-in-india)).

**NVIDIA desktop GPU (Frigate ONNX benchmarks)**

| GPU | YOLOv9 | RF-DETR |
|---|---|---|
| RTX 3050 | t-320: 8 ms; s-320: 10 ms; s-640: 28 ms | Nano-320: ~12 ms |
| RTX 3070 | t-320: 6 ms; s-320: 8 ms | — |
| RTX 5060 Ti | t-320: 5 ms; s-320: 7 ms; s-640: 22 ms | — |
| GTX 1070 | s-320: 16 ms | — |

— [Frigate hardware docs](https://docs.frigate.video/frigate/hardware)

**Hailo-8 / Raspberry Pi 5**
- **Frigate benchmarks:**

| Model | Hailo-8 | Hailo-8L |
|---|---|---|
| yolov6n | ~7 ms | ~11 ms |
| SSD MobileNet v1 | ~6 ms | ~10 ms |
| yolov9-tiny-320 | 18 ms | — |

  — [Frigate hardware docs](https://docs.frigate.video/frigate/hardware)
- MemryX MX3 reaches about 378 FPS total with YOLO-NAS-S-320. — [Frigate hardware docs](https://docs.frigate.video/frigate/hardware)
- **Raspberry Pi AI HAT+:** the 26 TOPS (Hailo-8) version is $110 ([Tom's Hardware](https://tomshardware.com/raspberry-pi/raspberry-pi-release-higher-performance-ai-hat-13-and-26-tops-variants); [Raspberry Pi product page](https://www.raspberrypi.com/products/ai-hat/)).
  - India: Robocraze lists about Rs 11,199 (MRP Rs 15,554), but the listing confusingly mentions "dual Hailo-8L", so verify before buying ([Robocraze](https://robocraze.com/products/official-raspberry-pi-ai-hat-26-tops)).
  - The Engineer Store (Bengaluru) lists about Rs 12,131 ([The Engineer Store](https://www.theengineerstore.in/products/raspberry-pi-ai-hat-26-tops-high-performance-ai-accelerator.oembed)).

**Google Coral**
- Frigate's docs say Coral is no longer recommended for new installs except low-power deployments. Their example uses about 10 ms per inference (about 100 fps max). Coral does not help with video decoding. — [Frigate hardware docs](https://docs.frigate.video/frigate/hardware)

### Inferences
- **Indicative capacity at 5 FPS detection per camera** (my estimates from the per-inference latencies above plus decode limits; validate with a pilot):

| Option | Approx. price | Realistic cameras @ 5 FPS (1080p source) | Notes |
|---|---|---|---|
| Raspberry Pi 5 (8 GB) + AI HAT+ 26 TOPS | Rs 11-12k (HAT) + Pi 5 board, PSU, NVMe (unpriced) | ~2-4 | Hailo inference is fine (~7 ms). The Pi 5's video decode is the weak point; I believe it has HEVC-only hardware decode, so H.264 streams use the CPU (unverified). Best for 1-4 cameras using sub-streams. |
| Intel N100/N150 mini PC, 16 GB, OpenVINO | ~Rs 30-35k (Indian brands) / ~$150-250 | ~4-8 | QuickSync decodes H.264/H.265 in hardware. 15-30 ms per inference gives about 33-60 inferences/s, i.e. about 6-12 cameras at 5 FPS before tracking/overhead. |
| Jetson Orin Nano Super 8 GB | $249 / ~Rs 30-33k (IndiaMART) | ~8-16 | About 4.6 ms FP16 YOLO-n, about 200 inferences/s. NVDEC decode limits at 1080p matter; no NVENC for re-encoding previews. |
| Jetson Orin NX 16 GB | price not found | ~16-24 | Same class of inference speed, more memory and decode headroom. |
| Mini PC / small desktop + RTX 3050/3060/5060 | price not found (Indian pricing not captured) | ~16-32+ | 5-10 ms YOLOv9-t/s-320 per inference, NVDEC for many streams, and the easiest software stack (x86 + CUDA). |

- **Recommendation for a typical Indian restaurant with 4-16 cameras:** an Intel N150/N100 mini PC with OpenVINO for 4-8 cameras, or a Jetson Orin Nano Super / RTX mini-PC for 8-16+ cameras or if heavier models (ReID, pose) are planned.
- Tracking (ByteTrack) is CPU-light and adds little load. Re-ID-based multi-camera tracking (DeepSORT with an appearance model) roughly doubles the GPU load per person crop.

### Gaps
- I found no published benchmark of YOLO11/26 multi-RTSP throughput (N simultaneous 1080p streams) specifically on the Orin Nano Super.
- I found no verified Indian prices for Jetson Orin NX, RTX mini PCs, Google Coral USB, or a Raspberry Pi 5 bundle.
- I found no verified source on Raspberry Pi 5 H.264 hardware decode for multi-stream use.

---

## 4. Frame-sampling strategies to reduce compute

### Takeaway
Table occupancy changes over minutes, not milliseconds. Detecting at 1-5 FPS on a 720p or lower stream is enough. Frigate's well-tested default is 5 FPS for detection, while recording happens separately at higher quality.

### Cited Findings
- Frigate: keep `detect.fps` at the default of 5 "unless you have a specific scene that fails". Its rule of thumb is detect.fps ≈ 10 ÷ (seconds the object is in view), with 10 as the recommended maximum. If you need more than 10, reposition the camera instead. — [Frigate camera setup docs](https://docs.frigate.video/frigate/camera_setup)
- Frigate: for recording, use the highest resolution and set about 15 fps in camera firmware. Example I-frame intervals are 30 for the main stream and 5 for the sub-stream. — [Frigate camera setup docs](https://docs.frigate.video/frigate/camera_setup)
- Higher resolution and frame rate increase decode work, so set them on the camera or recorder where possible. — [Frigate hardware docs](https://docs.frigate.video/frigate/hardware)

### Inferences
- **Recommended strategies:**
  1. Set the DVR/NVR stream used for AI to 5-8 fps at source, which reduces decode as well as inference.
  2. Decode everything but run detection on every Nth frame (1-5 FPS). Diners sit for 20-90 minutes, so even 1 FPS gives plenty of samples.
  3. Use motion gating: only run the detector when frame differencing or the recorder's motion events show activity in table zones. Frigate uses this approach.
  4. Crop per-zone regions of interest and batch them, instead of running the full frame at high resolution.
  5. Apply temporal smoothing (occupied/vacant only after a state persists for 30-120 s).
  6. Use adaptive rates: raise the FPS briefly when a table changes state (for example, to detect "guest left" or "bussing"), and lower it during steady states.
- **Effect on load:** going from 25 FPS to 2 FPS cuts detector load about 12x. That moves a 16-camera restaurant from "needs an RTX GPU" to "an N100 or Orin Nano is enough".
- With H.264/H.265 a long GOP still forces decoding of most frames. A short I-frame interval (for example, 5) on the AI stream allows cheaper keyframe-only decoding (FFmpeg `-skip_frame nokey`) at about 1 FPS, at the cost of a higher bitrate.

### Gaps
- I found no published restaurant-specific accuracy-versus-FPS study.

---

## 5. Edge vs cloud: bandwidth, latency, GPU cloud cost, privacy; the hybrid pattern

### Takeaway
Sending raw multi-camera video to the cloud needs about 2-4 Mbps of sustained upload per 1080p camera (estimated). Indian FTTH can often provide this, but it is unreliable, costly in GPU-hours, and riskier for privacy. The recommended pattern is on-site inference, with only events/metadata (table state, timestamps, counts) and optionally a low-bitrate, face-blurred snapshot or preview sent to the cloud.

### Cited Findings
- **Indian bandwidth (Ookla):**
  - India's median fixed broadband download speed was 59.07 Mbps (98th globally) in Aug 2025 ([Lokmat Times / Ookla](https://www.lokmattimes.com/technology/india-dips-1-spot-in-median-fixed-broadband-speeds/amp); [DTNext](https://www.dtnext.in/amp/story/lifestyle/technology/india-drops-7-spots-in-fixed-broadband-speeds-in-aug-globally)).
  - Ookla's H2 2024 report put Excitel's median **upload** at 110.96 Mbps ([TelecomLead](https://telecomlead.com/broadband/excitel-leads-as-indias-top-isp-with-fastest-speed-and-highest-connectivity-120567)).
  - India's 5G median upload was 15.75 Mbps ([FoneArena / Ookla](https://www.fonearena.com/blog/450121/jio-leads-5g-download-upload-speeds-h2-2024-ookla.html)).
- **Cloud GPU pricing in India (E2E Networks):**
  - E2E's GPU cloud page says "from Rs 30/hr" for T4 ([E2E GPU cloud](https://www.e2enetworks.com/gpu-cloud)).
  - E2E's pricing page lists L4 at about $0.57/GPU-hr and T4 at about $0.45/GPU-hr, excluding taxes ([E2E pricing](https://www.e2enetworks.com/pricing)).
  - Third-party estimates are about Rs 50-70/hr for L4, and the sources conflict ([getdeploying](https://getdeploying.com/e2e-networks); [E2E cloud-terms page](https://www.e2enetworks.com/cloud-terms/gpu/ai-startup-infra-india)).
  - An older listing shows a dedicated T4 at Rs 11,067/month ([WHTop](https://www.whtop.com/plans/e2enetworks.com/91721)).
  - GST of 18% is extra.
- **Restreaming:** go2rtc outputs WebRTC, MSE and HLS for low-latency remote preview, and transcodes via FFmpeg "only if necessary" (with hardware acceleration). — [go2rtc GitHub](https://github.com/AlexxIT/go2rtc)

### Inferences
- **Bandwidth arithmetic (my estimate):** a 1080p H.264 stream at 15 fps is typically about 2-4 Mbps, and H.265 about 1-2 Mbps. Eight cameras need about 16-32 Mbps of sustained upload, 24x7 during service hours. That is feasible on symmetric FTTH (Jio/Airtel/ACT/Excitel), but it competes with POS and online-ordering traffic and breaks during ISP outages. 4G/5G backup cannot carry it reliably given the 15.75 Mbps 5G median upload.
- **Cloud GPU cost (my estimate):** at about Rs 30-60/hr for a T4/L4, 24x7 operation costs about Rs 22,000-43,000 per month, plus GST and egress. That exceeds the one-time cost of an Orin Nano Super or N150 mini PC (about Rs 30-35k) within 1-2 months. Edge pays back very fast.
- **Latency:** with edge inference, table-state updates reach the dashboard in seconds, and the system keeps working (with local queueing) if the internet drops. Cloud inference adds an RTSP-over-WAN path that is brittle and needs VPN/tunnels, since RTSP should not be exposed publicly.
- **Privacy:** edge processing means no raw video leaves the premises. Only anonymised metadata (table_id, state, people_count, timestamps) is sent. This supports DPDP data-minimisation (Section 7).
- **Recommended hybrid architecture:**
  1. **On site:** DVR/NVR, then go2rtc/MediaMTX restream, then a detector + tracker service (Frigate-style or a custom Python/DeepStream service), then a table-state engine, then a local message queue (MQTT).
  2. **To cloud:** HTTPS/MQTT events (a few KB per minute) plus an optional low-bitrate preview (for example, 360p at 1 fps or periodic JPEG snapshots with faces blurred), delivered on demand via WebRTC through a tunnel (Tailscale/Cloudflare Tunnel/WireGuard).
  3. **Cloud:** dashboard, analytics and model management, with OTA model updates pushed to the edge.

### Gaps
- I found no 2025-26 Ookla national median for Indian fixed-broadband **upload** speed.
- I found no authoritative current INR rate card for E2E T4/L4, and AWS/GCP Mumbai GPU prices were not captured.
- Typical DVR/NVR bitrates came from general knowledge, not a cited source.

---

## 6. Tools to read and re-stream RTSP reliably

### Takeaway
Put a restreamer (go2rtc or MediaMTX) between the DVR/NVR and your AI code. It holds one connection per camera to the recorder and serves many consumers (AI workers, live preview, recorder). Use FFmpeg or GStreamer with hardware decode for ingestion, rather than plain OpenCV `VideoCapture` for many streams. Frigate is a good open-source reference architecture that combines all of these.

### Cited Findings
- **go2rtc:**
  - Inputs include RTSP and ONVIF, among many others.
  - Outputs include RTSP, WebRTC, MSE/MP4, HLS, MJPEG and RTMP.
  - It claims "zero-delay for many supported protocols".
  - It uses FFmpeg for on-the-fly transcoding only if necessary, with hardware acceleration.
  - Frigate (0.12+) uses it internally.
  - The README does not detail reconnect logic.

  — [go2rtc GitHub](https://github.com/AlexxIT/go2rtc)
- **Frigate:**
  - Detection runs on a sub-stream at about 5 FPS while recording uses the main stream (Section 4).
  - It supports multiple detector backends: OpenVINO, ONNX/NVIDIA, Hailo, Coral, MemryX and Jetson (community).
  - It recommends hardware-accelerated decoding because detectors like Coral don't help with decode.

  — [Frigate hardware docs](https://docs.frigate.video/frigate/hardware); [Frigate camera setup docs](https://docs.frigate.video/frigate/camera_setup)
- **DeepStream/GStreamer:** NVIDIA's DeepStream (GStreamer-based) is the high-throughput option on Jetson/RTX for multi-RTSP batch inference, with Ultralytics YOLO11 integration documented. — [Ultralytics DeepStream guide](https://docs.ultralytics.com/guides/deepstream-nvidia-jetson); [DeepStream performance](https://docs.nvidia.com/metropolis/deepstream/dev-guide/text/DS_Performance.html)
- **DeepStream latency:** one forum thread reports 20-25 s latency with an Orin NX + DeepStream 7.1 + YOLO11 on RTSP feeds. RTSP buffering and latency settings need tuning. — [NVIDIA forum](https://forums.developer.nvidia.com/t/jetson-orin-nx-16gb-deepstream-7-1-ultralytics-yolo11-20-25-second-latency-between-the-source-rtsp-feeds-and-the-processed-output/352357)

### Inferences
- **Suggested stack:**
  1. go2rtc or MediaMTX (either is fine; go2rtc is the one Frigate bundles) pulls from the DVR/NVR once per channel.
  2. AI workers read from `rtsp://localhost:8554/<cam>` using FFmpeg/PyAV with hardware decode (`-hwaccel qsv` / `cuda` / `vaapi`), or GStreamer `rtspsrc` + `nvv4l2decoder` on Jetson. Use TCP transport (`rtsp_transport tcp`) to avoid UDP packet loss on Wi-Fi/LAN.
  3. Add a watchdog that reconnects on stalls, for example no frame for 5-10 s triggers a reopen with exponential backoff.
  4. Keep a "latest frame only" buffer so the processing loop never lags behind live (avoids OpenCV buffer build-up).
- **Simplest path:** Frigate itself can serve as a rapid prototype, using its zones plus MQTT events to derive table occupancy. Graduate to a custom service when you need table-level logic, dwell time and POS integration.
- MediaMTX was not fetched in this research. It is a widely used RTSP/RTMP/HLS/WebRTC server (formerly rtsp-simple-server) and an alternative to go2rtc.

### Gaps
- MediaMTX documentation was not fetched or cited.
- I found no head-to-head reliability comparison of go2rtc and MediaMTX.

---

## 7. Privacy and legal considerations in India (DPDP Act 2023 & DPDP Rules 2025)

### Takeaway
CCTV footage of identifiable people is personal data under the DPDP Act. The DPDP Rules were notified in November 2025, and the core obligations (notice, security, retention/erasure, breach reporting) apply from about **May 2027**, 18 months after notification. Until then the IT Act and SPDI Rules govern. Design now for compliance:
- clear signage/notice stating the purpose
- purpose limitation (operations analytics, not identification)
- no face recognition
- edge processing with face blurring of any stored or transmitted imagery
- short retention with automatic deletion
- access controls and logs

### Cited Findings
- **Timeline:** the DPDP Rules 2025 were notified via a Gazette notification dated 13 Nov 2025 (news reports say 14 Nov). Rules 3 and 5-16, 22 and 23 commence 18 months after publication, about May 13, 2027. — [PIB DPDP Rules PDF](https://static.pib.gov.in/WriteReadData/specificdocs/documents/2025/nov/doc20251117695301.pdf); [Khaitan & Co ERGO](https://www.khaitanco.com/sites/default/files/2025-11/ERGO%20-%20Digital%20Personal%20%20Data%20Protection%20Rules%20-%2015%20November%202025.pdf); [India Briefing](https://www.india-briefing.com/news/dpdp-rules-2025-india-data-protection-law-compliance-40769.html/); [Bar & Bench](https://www.barandbench.com/view-point/meity-notifies-final-digital-personal-data-protection-rules-2025)
- **Interim regime:** until the core DPDP provisions take full effect in May 2027, the IT Act and the Privacy (SPDI) Rules continue to govern. — [Mondaq](https://www.mondaq.com/india/privacy-protection/1759134/)
- **Notice (Rule 3):** the notice must be clear and understandable, presented separately from other information, and must state the specific purpose of collection and use. — [Cyril Amarchand/Shroff client alert](https://www.cyrilshroff.com/wp-content/uploads/2025/11/Client-Alert-DPDP-Rules-Nov-2025.pdf); [Mondaq highlights](https://www.mondaq.com/india/privacy-protection/1707558/digital-personal-data-protection-rules-2025-highlights)
- **Retention (Rule 8):** data must be erased once the purpose is served unless other law requires retention. Rule 8(3) is described as requiring personal data, traffic data and logs from processing to be kept for a minimum of one year. Whether that covers CCTV footage is unclear. — [India Briefing](https://www.india-briefing.com/news/dpdp-rules-2025-india-data-protection-law-compliance-40769.html/); [SCC Online](https://www.scconline.com/blog/?p=371058)
- **CCTV as personal data:** CCTV footage is personal data where individuals are identifiable. Surveillance should be purpose-limited, proportionate and transparent. Commentary flags common gaps: missing notice, overbroad coverage, long retention and unrestricted access. — [Mondaq: Real estate/proptech under DPDP](https://webiis08.mondaq.com/india/privacy-protection/1743308/data-privacy-risks-for-real-estate-and-proptech-businesses-under-dpdp-regime-surveillance-kyc-and-customer-trust); [KS&K](https://ksandk.com/md/data-protection-and-data-privacy/data-privacy-risks-real-estate-proptech/)
- **Consent vs legitimate use:** the Act allows certain "legitimate uses" without consent. Where consent is the basis, the data fiduciary must prove that notice was given and consent obtained. — [Ahlawat & Associates via Legal500](https://www.legal500.com/firms/230467-ahlawat-associates/c-india/news-and-developments/data-protection-laws-in-india-tackling-compliance-challenges-under-the-dpdpa-2023-draft-dpdpr-2025); [DPDP Act text](https://www.indiacode.nic.in/bitstream/123456789/22037/2/a2023-22.pdf)

### Inferences
- **Using existing security CCTV for business analytics is a new purpose** beyond security. Update the signage to state both purposes, for example: "CCTV in operation for safety/security and to monitor table availability and service times; no facial recognition; footage retained X days." Have a lawyer confirm whether this can rely on deemed/legitimate use or needs notice-plus-implied consent.
- **Privacy-by-design measures:**
  - run inference on the edge
  - never run face recognition or identity re-identification across visits
  - store only table-state metadata
  - if storing frames or previews, blur faces (a face-detector + Gaussian blur on the edge box) or use low-resolution or silhouette previews
  - cover POS/cash-counter screens with privacy masks
  - set the DVR's existing retention (typically 15-30 days) and do not create a second long-term copy
  - restrict dashboard access with role-based access control and audit logs
  - document a breach response plan
- The analytics metadata (counts, dwell times) is likely non-personal when no image or identity is stored. That simplifies compliance and is a strong argument for the hybrid edge pattern in Section 5.
- **Staff monitoring:** if the system also measures waiter response times, employees are data principals too. Inform staff in writing.

### Gaps
- No source specifically addresses CCTV signage content, format or retention periods under the final DPDP Rules 2025.
- Whether routine business CCTV analytics qualifies as a "legitimate use" under Section 7 without consent was not confirmed. A legal opinion is recommended.
- I did not research state-level police or municipal CCTV mandates (for example, some cities require CCTV in eateries with a minimum retention period).
