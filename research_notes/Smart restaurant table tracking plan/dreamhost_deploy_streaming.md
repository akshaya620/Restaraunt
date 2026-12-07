# Deploying the Table-Tracking Dashboard + Live Annotated CCTV Feed on DreamHost (as of Nov 2026)

Research date: 2026-11-24. The user is in India and already has a DreamHost "cloud server". It is not stated whether that server is a legacy DreamCompute (OpenStack) instance or the newer DreamHost VPS "Stack" plans, so these notes cover both.

## Q1. What DreamHost offers in 2026 (DreamCompute vs VPS vs shared): specs, pricing, bandwidth, GPU, Docker/ports

### Takeaway
DreamHost now leads with self-managed VPS "Stack" plans: AMD EPYC, NVMe, full root, Docker/Compose/Portainer preinstalled, unmetered bandwidth. The legacy DreamCompute (OpenStack) flavors still appear in DreamHost's help center at $4.50–$96/mo. Neither product has any GPU. Both can run Docker, Python, WebSockets and long-running processes, and both can open custom TCP/UDP ports. Shared hosting cannot do this job.

### Cited Findings
**VPS "Stack" plans (current marketing, Black Friday pricing shown Nov 2026)**
- Stack 4: 2 AMD EPYC vCPU, 4 GB RAM, 75 GB NVMe, $3.99/mo intro (first 2 years), renews at $10.99/mo. Stack 8: 2 vCPU, 8 GB, 150 GB, $6.99 → $14.99. Stack 16: 4 vCPU, 16 GB, 250 GB, $11.99 → $23.49. Stack 32: 8 vCPU, 32 GB, 450 GB, $23.99 → $39.99 — [DreamHost VPS](https://www.dreamhost.com/hosting/vps/)
- Bandwidth is "Unmetered" on all plans: "No transfer caps and no per-GB overage fees on any plan, subject to terms." The page also says "fair use applies." — [DreamHost VPS](https://www.dreamhost.com/hosting/vps/)
- Every plan includes "Full root access" ("Install anything, configure everything, no restrictions"), Docker and KVM support, DDoS protection, IPv4 and IPv6, and SSH/SFTP. OS choices are Ubuntu, Debian and AlmaLinux — [DreamHost VPS](https://www.dreamhost.com/hosting/vps/); [Self-managed VPS](https://www.dreamhost.com/hosting/self-managed-vps)
- The Docker VPS variant comes with Docker, Docker Compose and Portainer CE installed and configured, with "automatic HTTPS through Caddy". Its signup link references a Debian 13 Docker template — [DreamHost Docker VPS](https://www.dreamhost.com/hosting/vps/docker/)
- Prices differ between DreamHost pages: the self-managed page showed Stack 4 at $5.99/mo for 2 years, and a promo page showed $8.99/mo for the first 3 months. Check at checkout — [WebSearch summary of dreamhost.com pages](https://www.dreamhost.com/hosting/self-managed-vps)
- DreamHost advertises "Always-on game servers", "Always-on private AI" and "Your server stays online" as VPS use cases. The page does not explicitly state process or runtime limits — [DreamHost VPS](https://www.dreamhost.com/hosting/vps/)
- Under the Resource Allocation Policy, VPS plans get "your own dedicated allocation of resources", and CPU/RAM/IO throttling applies only to Web Hosting and Shared Starter. Network transfer is unmetered, but DreamHost watches for unusual bandwidth patterns and "we may limit bandwidth at our discretion while we review the account." The policy says nothing specific about video streaming — [DreamHost Resource Allocation Policy](https://www.dreamhost.com/legal/resource-allocation-policy/)
- The Node.js VPS page advertises always-on Socket.io/WebSocket servers — [DreamHost Node.js VPS](https://www.dreamhost.com/hosting/vps/nodejs/)

**DreamCompute (OpenStack, legacy and still documented)**
- Flavors (hourly rate, monthly cap): gp1.semisonic 512 MB/1 vCPU $0.0075/h, $4.50. gp1.subsonic 1 GB/1 vCPU $0.01/h, $6.00. gp1.supersonic 2 GB/1 vCPU $0.02/h, $12.00. gp1.lightspeed 4 GB/2 vCPU $0.04/h, $24.00. gp1.warpspeed 8 GB/4 vCPU $0.08/h, $48.00. gp1.hyperspeed 16 GB/8 vCPU $0.16/h, $96.00. Billing caps at 600 hours (25 days) per month, per instance — [DreamCompute billing](https://help.dreamhost.com/hc/en-us/articles/217744568)
- "All bandwidth is currently free but may change at DreamHost's discretion." — [DreamCompute billing](https://help.dreamhost.com/hc/en-us/articles/217744568)
- Each account gets 100 GB of block storage free. Extra storage is $10/mo per additional 100 GB (US-East 2). In US-East 2, instances get public IPv4 and IPv6 by default at no extra charge. Private networking there is "still under development". GPUs are not mentioned — [DreamCompute billing](https://help.dreamhost.com/hc/en-us/articles/217744568)
- Security groups: "Any incoming traffic that is not matched by a rule is denied access by default." You add rules under Project → Network → Security Groups → Manage Rules → Add Rule (e.g. Custom TCP Rule, Ingress, port 8080, CIDR 0.0.0.0/0). Restricting the CIDR limits which source IPs can connect — [Configuring security groups](https://help.dreamhost.com/hc/en-us/articles/215912838-Configuring-security-groups)
- UDP rules work the same way as TCP rules via the OpenStack CLI: "swap out --proto tcp with --proto udp" — [Managing Security Groups using the OpenStack CLI](https://help.dreamhost.com/hc/en-us/articles/360000717692-Managing-Security-Groups-using-the-OpenStack-CLI)
- DreamHost's troubleshooting guide for an unreachable instance says to check that the instance's security groups have the ports open — [How to fix an unreachable DreamCompute Instance](https://help.dreamhost.com/hc/en-us/articles/115004511548)
- Observation during research (Nov 2026): fetching dreamhost.com/cloud/computing and dreamhost.com/cloud/dreamcompute/ returned the VPS "Stack" marketing page with no DreamCompute content. That suggests DreamCompute is no longer actively marketed. No discontinuation notice was found — [dreamhost.com/cloud/dreamcompute](https://www.dreamhost.com/cloud/dreamcompute/)

**Data centers**
- DreamHost lists US East (Ashburn, Virginia), US West (Hillsboro, Oregon), EU (Amsterdam) and AP Southeast (Singapore). Your service's location is shown on the panel's Data Centers page, and support can move services — [Data center FAQs](https://help.dreamhost.com/hc/en-us/articles/360003842672)
- A third-party review benchmarked a DreamHost VPS in Ashburn (about 800 Mbps network throughput) and noted there is no second US site for failover. The methodology is not explained — [bestusavps.com review](https://bestusavps.com/reviews/dreamhost/)

**Shared hosting**
- DreamHost: WebSockets (Socket.io) are not supported on shared plans. On Managed VPS or Dedicated they can run as a local app on a non-privileged port, but "running websockets using a Proxy Server that is available to the public is not supported." This applies to the *managed* product; a self-managed/root VPS is not limited this way — [DreamHost help 217141627](https://help.dreamhost.com/hc/en-us/articles/217141627)
- Persistent processes are not allowed on shared hosting. This is secondhand, from a third-party wiki citing DreamHost support — [Diaspora wiki](https://github-wiki-see.page/m/Pistos/diaspora/wiki/Installing-on-dreamhost)

### Inferences
- If the user's "cloud server" is a root-access VPS Stack plan or a DreamCompute instance, it can host Docker Compose, a Python/FastAPI backend, WebSockets, Postgres, and a MediaMTX relay with UDP ports. If it is shared hosting or Managed VPS, it is unsuitable for the video relay and should be upgraded to a self-managed VPS.
- Recommended size: at least 4 GB RAM / 2 vCPU (VPS Stack 4 or 8, or gp1.lightspeed). A relay that only repackages video (no transcoding) plus a small dashboard and DB fits comfortably. Stack 8 (8 GB) leaves room for Postgres, Grafana/Uptime Kuma and growth.
- On a VPS Stack plan, the firewall is presumably host-level (ufw/nftables), because OpenStack security groups are a DreamCompute concept. On DreamCompute, both the security group and ufw must allow a port.
- Latency matters for a user in India. Ashburn is far away, so if DreamHost can place the VPS in Singapore, ask support. Signalling/WebRTC still works over long RTT, but every hop adds delay.

### Gaps
- No official DreamHost statement on GPU availability was found. Neither product page mentions GPUs, so "no GPU" is inferred from their absence.
- Not confirmed: whether VPS Stack plans can be provisioned in Singapore. The data-center FAQ lists Singapore but not which products run there.
- Not confirmed: whether the VPS Stack product has any provider-level firewall in front of the host, or exposes all ports by default.
- The default rules of the DreamCompute "default" security group (e.g. whether SSH 22 is pre-opened) are not stated in the article.
- No official DreamCompute end-of-life notice was found, only the redirect behavior observed.
- No DreamHost AUP text was found that addresses live video streaming specifically. The fair-use / "limit bandwidth while we review" clause is the relevant risk.

## Q2. Where AI inference should run (edge vs cloud)

### Takeaway
DreamHost offers no GPU instances (CPU-only AMD EPYC). Run YOLO-style detection and tracking on an edge box at the restaurant (e.g. a Jetson, or a mini-PC with an NVIDIA/Intel iGPU). Send only (a) table-state events and metadata and (b) an already-annotated, already-encoded H.264 stream to the cloud. The cloud server handles the dashboard, database, auth and stream relay.

### Cited Findings
- VPS plans are specified purely as "AMD EPYC" vCPUs with no GPU option listed — [DreamHost VPS](https://www.dreamhost.com/hosting/vps/)
- DreamCompute flavors are gp1 (general purpose) CPU/RAM only, with no GPU flavor listed — [DreamCompute billing](https://help.dreamhost.com/hc/en-us/articles/217744568)
- go2rtc does "on-the-fly transcoding only if necessary via FFmpeg". The project states "There are no plans to embed complex transcoding algorithms inside go2rtc", so relays are built to pass encoded video through rather than re-encode it — [go2rtc GitHub](https://github.com/AlexxIT/go2rtc)
- Browsers don't support H.264 with B-frames over WebRTC, and H.265 is poorly supported. MediaMTX recommends "H264 Baseline profile (no B-frames) with Opus audio" for compatibility — [MediaMTX WebRTC-specific features](https://mediamtx.org/docs/usage/webrtc-specific-features)

### Inferences
- Edge pipeline: camera RTSP → edge inference (detect people/tables, track occupancy) → draw overlays → encode with H.264 baseline/main, no B-frames, using a hardware encoder (NVENC/QuickSync/Jetson) → push to the cloud. Sending raw camera feeds to the cloud for CPU inference would be expensive in both bandwidth and CPU on a 2–4 vCPU VM.
- Alternative that saves bandwidth and edge encoding: send only the raw camera stream (passthrough) plus JSON bounding boxes over WebSocket/MQTT, and draw overlays in the browser on a `<canvas>` over the `<video>`. This keeps overlays crisp, lets users toggle them, and avoids re-encoding at the edge. The trade-off is keeping boxes in sync with frames. Use timestamps, or accept roughly 100–300 ms of drift.
- Do not transcode on the DreamHost VM. Software x264 for even one 720p stream would use a large share of a 2-vCPU VM; this is not measured in a cited source, so treat it as an inference.

### Gaps
- No cited benchmark was found for CPU cost of x264 720p transcoding on DreamHost EPYC vCPUs.

## Q3. Live video options to show the annotated feed in the dashboard

### Takeaway
Use MediaMTX (or go2rtc) on the cloud VM as a relay. The edge pushes once (RTSP over TCP, SRT, or WebRTC/WHIP), and browsers play via WebRTC/WHEP for sub-second latency. Fall back to LL-HLS/HLS through the HTTPS reverse proxy when UDP is blocked. MJPEG is simple but bandwidth-heavy. LiveKit or Janus are overkill unless you need multi-party rooms.

### Cited Findings
- MediaMTX read protocols: Media-over-QUIC, WebRTC, RTSP, RTMP, SRT, HLS. Publish protocols: RTSP (8554/TCP), RTMP (1935/TCP), SRT (8890/UDP), WebRTC (8889/TCP plus 8189/UDP). HLS is served on 8888/TCP, and MoQ uses 8892/TCP and 8893/UDP — [MediaMTX read docs](https://mediamtx.org/docs/features/read)
- MediaMTX says HLS is "based on files (segments) served through an HTTP server, suitable for reading streams on websites" and "If you need to serve a large number of readers, you might want to consider HLS." — [MediaMTX read docs](https://mediamtx.org/docs/features/read)
- MediaMTX WebRTC connectivity, in order of efficiency: a static UDP port (`webrtcLocalUDPAddress`, default :8189), a static TCP port (`webrtcLocalTCPAddress`, off by default), UDP hole punching via STUN in `webrtcICEServers2`, and TURN relay — [MediaMTX WebRTC-specific features](https://mediamtx.org/docs/usage/webrtc-specific-features)
- Behind NAT or in a container, set `webrtcAdditionalHosts` to the public IP or DNS name, forward UDP 8189 (Docker: `-p 8189:8189/udp`), and enable the TCP port if UDP is blocked — [MediaMTX WebRTC-specific features](https://mediamtx.org/docs/usage/webrtc-specific-features)
- TURN config: `url: turn:host:port` (the port is required) with username/password. For Coturn with a shared secret, use `AUTH_SECRET` as the username and MediaMTX generates credentials. `clientOnly: true` means only browsers use TURN. MediaMTX's Coturn tips are to use TCP only, set a min-port/max-port range, use secret auth, and append `?transport=tcp` — [MediaMTX WebRTC-specific features](https://mediamtx.org/docs/usage/webrtc-specific-features)
- go2rtc outputs WebRTC, MSE/MP4, HLS, MJPEG and RTSP. It rates WebRTC "best" for latency, MSE "medium", HTTP/HLS "bad", and calls HLS "the worst technology for live streaming". WebRTC uses port 8555 TCP/UDP. go2rtc supports "streaming ingest", where it "expects to receive an incoming stream from an external application" via RTSP, RTMP, WebRTC, MPEG-TS, FLV or MJPEG — [go2rtc GitHub](https://github.com/AlexxIT/go2rtc)

### Inferences
- **Recommended:** MediaMTX in Docker on the VM. The edge publishes `rtsp://` over TCP (or `srt://` for lossy Indian broadband uplinks) to `mediamtx:8554/cam1`. The dashboard embeds the MediaMTX WebRTC reader (WHEP at `https://stream.example.com/cam1/whep`) behind Caddy/Nginx, with UDP 8189 open to the world. Add `webrtcLocalTCPAddress :8189` as a fallback for corporate or mobile networks. Run coturn (TCP/TLS 443 or 5349) only if users report connection failures, for example on restrictive mobile carriers.
- **Comparison:**
  - WebRTC: about 0.2–0.5 s, minimal CPU (passthrough), needs UDP/TCP 8189 open.
  - LL-HLS: about 2–5 s, plain HTTPS through the proxy, CDN-friendly, minimal CPU (remux only).
  - Standard HLS: 6–30 s.
  - MJPEG: easy (`<img src>`), but roughly 5–10× the bitrate of H.264 at the same quality, and it burns edge CPU on JPEG encoding.

  These latency and bitrate ranges are typical industry figures; none of the sources above quantify them.
- Overlay approach: since only staff watch (1–5 viewers), WebRTC per viewer straight from MediaMTX is fine. No SFU (LiveKit/Janus) is needed.
- Bandwidth saving: use MediaMTX `runOnDemand` at the edge, or start the edge push only when a dashboard viewer is present (signalled over MQTT/WebSocket). Then video crosses the internet only while someone is watching, and table-state events stream continuously.

### Gaps
- No primary-source latency figures for LL-HLS vs WebRTC in MediaMTX were found (the docs pages fetched give none).
- The WHIP/WHEP-specific MediaMTX pages were not fetched. The endpoint path convention (`/<path>/whip`, `/<path>/whep`) comes from general knowledge and should be verified in the MediaMTX "publish/read WebRTC" docs.

## Q4. Securely connecting the edge (restaurant LAN) to the cloud

### Takeaway
Make all connections outbound from the restaurant, with no port forwarding on the restaurant router. Options: the edge pushes video directly to MediaMTX on the VM (with auth and TLS where possible), or the edge joins a WireGuard/Tailscale overlay with the VM and pushes over the private tunnel. Metadata goes over MQTT-over-TLS or an authenticated HTTPS/WebSocket API. Avoid carrying video through Cloudflare Tunnel because of Cloudflare's video ToS.

### Cited Findings
- Tailscale's free Personal plan costs $0, covers up to 6 users with unlimited user devices, includes 50 tagged resources (extra $1/mo each) and 1,000 ephemeral minutes per month, and has "Secure peer-to-peer connections". Paid plans: Standard $8/user/mo, Premium $18/user/mo — [Tailscale pricing](https://tailscale.com/pricing)
- Cloudflare: on Free/Pro/Business plans, if an application "appears to be serving videos or a disproportionate amount of large files without using the appropriate paid service... Cloudflare may redirect your content or take other actions". Cloudflare recommends Stream for video. The page says the restriction does not apply to private network routes — [Cloudflare: Delivering videos with Cloudflare](https://developers.cloudflare.com/fundamentals/reference/policies-compliances/delivering-videos-with-cloudflare/)
- Cloudflare's 2023 terms update: the restriction "only applies to use of our CDN"; video hosted outside Cloudflare "will still be restricted on our CDN" — [Cloudflare blog: updated ToS](https://blog.cloudflare.com/updated-tos/)
- Third-party guides report that tunnel traffic goes through the CDN layer and cite anecdotal 2025 account warnings for video over tunnels. This is unverified and secondary — [LumaDock tutorial](https://lumadock.com/tutorials/cloudflare-tunnel-jellyfin); [Localtonet blog](https://localtonet.com/blog/cloudflare-tunnel-alternative)

### Inferences
- **Simplest secure pattern:** run Tailscale (or plain WireGuard, UDP 51820 open on the VM) on the edge box and the VM. MediaMTX on the VM listens for publish only on the tailnet IP (or the publish port is firewalled to the WireGuard interface). The browser-facing WebRTC/HLS stays public behind auth. The edge needs no inbound ports, and CGNAT on Indian broadband (common with Jio/Airtel fiber) is not a problem because all connections are outbound.
- Without a VPN: publish with MediaMTX per-path auth (`authInternalUsers` with a publish user/pass), use RTSPS or SRT with a passphrase, and restrict the publish port by source IP if the restaurant has a static IP.
- Metadata channel: MQTT over TLS (Mosquitto on 8883 with username/password or client certs), or the edge POSTs and holds a WebSocket to the FastAPI backend over HTTPS. Either way it is an outbound connection from the edge.
- Use Cloudflare Tunnel for the dashboard HTML/API only, if at all, not for the video. Since DreamHost VPS includes a public IP and DDoS protection, it isn't needed.

### Gaps
- No explicit Cloudflare statement on whether Tunnel traffic carrying video counts as CDN use was found in primary sources.
- Not researched: whether Indian ISPs commonly block UDP (relevant to WebRTC/WireGuard). Tailscale falls back to DERP relays over HTTPS (general knowledge, not cited here).

## Q5. Production setup on the server (step-by-step)

### Takeaway
Use Ubuntu/Debian with Docker Compose running Caddy (auto Let's Encrypt), the dashboard backend (Python/FastAPI + WebSockets), Postgres, MediaMTX, optionally Mosquitto and coturn, and Uptime Kuma or Grafana. Point an A record at the VM from the DreamHost panel. Lock down ports with ufw (and security groups on DreamCompute), and back up the DB to off-box storage.

### Cited Findings
- DreamHost Docker VPS ships Docker, Compose and Portainer CE with "automatic HTTPS through Caddy" — [DreamHost Docker VPS](https://www.dreamhost.com/hosting/vps/docker/)
- DreamHost DNS: open the panel's Manage Websites → DNS Settings → Add Record. An A record points a (sub)domain to an IP. Existing custom records are edited via the pencil icon under Custom Records — [Adding custom DNS records](https://help.dreamhost.com/hc/en-us/articles/360035516812); [Editing custom DNS records](https://help.dreamhost.com/hc/en-us/articles/360056012291)
- A third-party guide says you may need to switch a fully hosted domain to "DNS Only" before adding custom records. Unverified — [Wedsites guide](https://help.wedsites.com/en/articles/14498175-setting-up-dns-on-dreamhost)
- DreamCompute security groups deny unmatched ingress by default. Add TCP/UDP ingress rules per port with CIDR — [Configuring security groups](https://help.dreamhost.com/hc/en-us/articles/215912838-Configuring-security-groups); [OpenStack CLI SG](https://help.dreamhost.com/hc/en-us/articles/360000717692-Managing-Security-Groups-using-the-OpenStack-CLI)
- MediaMTX in Docker needs `-p 8189:8189/udp` and `webrtcAdditionalHosts` set to the public IP or domain — [MediaMTX WebRTC-specific features](https://mediamtx.org/docs/usage/webrtc-specific-features)

### Inferences (proposed step-by-step guide; synthesized from the cited docs and standard practice)
1. **Confirm the server type.** In the DreamHost panel, check whether it is a VPS Stack (self-managed, root), a DreamCompute instance, a Managed VPS, or shared hosting. Shared hosting or Managed VPS means upgrading to a self-managed VPS (Stack 8 recommended). Check the data center and ask support whether Singapore is available for lower latency from India.
2. **OS baseline.** Ubuntu 24.04 LTS or Debian 13. Create a sudo user, use SSH key auth only (`PasswordAuthentication no`), run `apt upgrade`, install `unattended-upgrades` and fail2ban, set the timezone.
3. **Docker.** Use the preinstalled Docker/Compose, or install from Docker's apt repo. Enable `systemctl enable docker`, and use `restart: unless-stopped` on every service so the stack survives reboots (Compose plus the Docker systemd unit replaces custom systemd units). Optionally add one systemd unit running `docker compose up -d` at boot.
4. **DNS.** In the DreamHost panel, add A (and AAAA) records: `app.example.com` and `stream.example.com` → VM public IP.
5. **Firewall.**
   - ufw: `default deny incoming`; allow 22/tcp (ideally limited to your IP or the tailnet), 80/tcp, 443/tcp (and 443/udp for HTTP/3), 8189/udp plus 8189/tcp (MediaMTX WebRTC), 51820/udp (if self-hosted WireGuard), and 3478/5349 (if coturn).
   - Note: Docker-published ports bypass ufw rules (a known Docker/iptables interaction). Bind internal services to 127.0.0.1 or the tailnet IP, e.g. `127.0.0.1:5432:5432`, and publish only what must be public.
   - On DreamCompute, mirror the same rules in the OpenStack security group.
6. **docker-compose.yml services:**
   - `caddy`: ports 80/443, Caddyfile with `app.example.com { reverse_proxy api:8000 }` and `stream.example.com { reverse_proxy mediamtx:8889 }` (WebRTC/WHEP signalling over HTTPS). LL-HLS can go through `mediamtx:8888`. Caddy proxies WebSockets transparently and gets Let's Encrypt certificates automatically.
   - `api`: FastAPI/uvicorn (REST + WebSocket push of table states), with an env file for secrets.
   - `db`: Postgres 16 with a named volume (or TimescaleDB for occupancy time series).
   - `mediamtx`: `bluenviron/mediamtx`. Publish ports only for 8189/udp+tcp, plus 8554/8890 bound to the tailnet IP. Configure auth for publish/read, `webrtcAdditionalHosts: [stream.example.com]`.
   - `mosquitto` (optional): 8883 with TLS certs from Caddy's storage or a certbot sidecar.
   - `coturn` (optional): only if clients fail behind strict NAT.
   - `uptime-kuma` or Prometheus/Grafana/node-exporter, with Loki for logs (optional).
7. **Edge side.**
   - Inference service (Python plus a YOLO model on GPU or NPU).
   - Overlay plus hardware H.264 encode (no B-frames), pushed with ffmpeg/GStreamer to `rtsp://<tailnet-ip>:8554/cam1` or `srt://stream.example.com:8890?streamid=publish:cam1`.
   - The event publisher sends table states to the API or MQTT.
   - All of it runs under Docker or systemd with auto-restart, and Tailscale is installed on the edge.
8. **Dashboard auth.** Put login on the dashboard, and use MediaMTX read auth (or JWT auth via the backend) so the stream URL is not public.
9. **Backups.** Nightly `pg_dump`, plus an off-site copy with restic/rclone to S3-compatible storage (DreamHost sells DreamObjects, an S3-compatible object store, which was listed in search results but not researched here) or Backblaze B2. Keep the compose files and configs in git.
10. **Monitoring.** Uptime Kuma HTTP checks for the dashboard and stream endpoint, alerts to Telegram/email, `docker stats` / node-exporter for CPU and bandwidth, and log rotation (`json-file` max-size).

### Gaps
- No official DreamHost doc on the VPS Stack product's networking or firewall specifics was found (e.g. whether a panel-level firewall exists).
- The DreamObjects pricing and region were not researched.

## Q6. Bandwidth estimates (2–4 cameras, 720p, 1–2 Mbps each)

### Takeaway
Continuous 24/7 upload of 1 Mbps uses about 324 GB/month per camera. Four cameras at 2 Mbps continuous come to about 2.6 TB/month into the VM, plus egress per viewer. DreamHost's bandwidth is "unmetered" but subject to fair use and review. Restaurant uplink capacity and fair-use risk both point to streaming video on demand, only while a dashboard viewer is watching.

### Cited Findings
- DreamHost VPS bandwidth: unmetered, no overage fees, "fair use applies" — [DreamHost VPS](https://www.dreamhost.com/hosting/vps/)
- DreamHost "may limit bandwidth at our discretion while we review the account" if usage is unusual — [Resource Allocation Policy](https://www.dreamhost.com/legal/resource-allocation-policy/)
- DreamCompute: "All bandwidth is currently free but may change at DreamHost's discretion." — [DreamCompute billing](https://help.dreamhost.com/hc/en-us/articles/217744568)

### Inferences (arithmetic: 1 Mbps = 0.125 MB/s × 86,400 s = 10.8 GB/day, about 324 GB per 30-day month)

| Scenario | Edge upload rate | Monthly ingress to VM (24/7) |
|---|---|---|
| 2 cams × 1 Mbps | 2 Mbps | ~648 GB |
| 2 cams × 2 Mbps | 4 Mbps | ~1.3 TB |
| 4 cams × 1 Mbps | 4 Mbps | ~1.3 TB |
| 4 cams × 1.5 Mbps | 6 Mbps | ~1.9 TB |
| 4 cams × 2 Mbps | 8 Mbps | ~2.6 TB |

- **Egress to viewers:** each viewer watching one 1.5 Mbps camera uses about 0.675 GB/hour. Example: 2 managers × 4 cams × 1.5 Mbps × 4 h/day × 30 days ≈ 648 GB/month.
- **On-demand mode:** with streaming only while watched (e.g. 4 h/day), 4 cams × 1.5 Mbps comes to about 324 GB/month ingress instead of about 1.9 TB.
- **Metadata:** JSON table events of a few KB/s, under about 10 GB/month. This is negligible.
- **Restaurant uplink:** 4 × 2 Mbps = 8 Mbps sustained upload, plus headroom of roughly 1.5×, which means a 15–20 Mbps uplink is needed. Many Indian FTTH plans are symmetric (e.g. 100/100 Mbps), but this should be verified per site. Consider a substream at 720p/10–15 fps, about 0.5–1 Mbps per camera, for the dashboard. Table-tracking overlays do not need 25–30 fps.
- **VM CPU:** relaying 4 × 2 Mbps (8 Mbps in, at most about 40 Mbps out) without transcoding is light for 2 vCPUs. Gigabit-class networking (about 800 Mbps measured in the third-party benchmark) is far above need.

### Gaps
- No DreamHost-published numeric fair-use threshold was found, so whether multiple TB/month of continuous video would trigger a review is unknown. Ask DreamHost support before relying on 24/7 streaming.
- No sourced data on typical upload speeds or CGNAT prevalence for Indian restaurant broadband.
