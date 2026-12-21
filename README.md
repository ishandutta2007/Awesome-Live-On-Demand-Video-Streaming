# Awesome-Live-On-Demand-Video-Streaming

# Top Live & On-Demand Video Streaming Ecosystem

**Curated List of SaaS Products & Open-Source GitHub Projects**  
*Focused on Live Streaming Servers (RTMP/SRT/WebRTC/WHIP), Adaptive Bitrate Transcoding (HLS/DASH), Video-on-Demand (VOD) Hosting & HTML5 Video Players*  
**Last updated: December 2026**

This repository tracks notable **SaaS platforms** and **open-source projects** for **Live & On-Demand Video Streaming**. These platforms and engines handle real-time video ingest (RTMP, SRT, WebRTC/WHIP, RTSP), GPU/CPU adaptive bitrate (ABR) transcoding into HLS and MPEG-DASH, DRM content protection, global CDN delivery, self-hosted Video-on-Demand (VOD) portals, and customizable HTML5 video players.

**Examples** include Cloudflare Stream, Mux, Vimeo Enterprise, Wistia, Brightcove, JW Player, Kaltura, Bunny Stream, api.video, and Livepeer (the category leaders). 

**Open-source emphasis**: This section is heavily expanded with every major active project for ultra-low-latency live streaming servers (MediaMTX, SRS, OvenMediaEngine, Owncast, Ant Media, Restreamer), self-hosted VOD & video platforms (PeerTube, Kaltura CE, Jellyfin), transcoding & packaging pipelines (FFmpeg, Shaka Packager, GPAC, MistServer), and modern web video players (Video.js, HLS.js, Shaka Player, Vidstack, Plyr) — ideal for media engineers, broadcasters, EdTech builders, and open-source developers.

Contributions welcome! Open a PR to add/update entries. Keep descriptions factual and link to official sites.

## Table of Contents
- [SaaS/Hosted Platforms](#saashosted-platforms)
- [Open-Source GitHub Projects](#open-source-github-projects)
- [How to Contribute](#how-to-contribute)
- [Disclaimer](#disclaimer)

## SaaS/Hosted Platforms

- **[Cloudflare Stream](https://cloudflare.com)**  
  Serverless live and on-demand video streaming platform uniting RTMP/SRT/WebRTC ingest, automatic multi-bitrate encoding, signed URLs, and global CDN delivery.

- **[Mux](https://mux.com)**  
  API-first video infrastructure platform for developers offering instant live streaming, just-in-time VOD transcoding, AI captions, and real-time QoE video analytics.

- **[Vimeo Enterprise](https://vimeo.com)**  
  Enterprise video hosting, live town-hall broadcasting, and internal video portal platform with SSO security, interactive chapters, and engagement analytics.

- **[Wistia](https://wistia.com)**  
  B2B video marketing and hosting platform featuring customizable brandable players, interactive lead-capture CTAs, webinar hosting, and granular viewer heatmaps.

- **[Brightcove](https://brightcove.com)**  
  Enterprise cloud video platform delivering broadcast-grade live streaming, VOD management, server-side ad insertion (SSAI), and multi-DRM protection.

- **[JW Player (JWP)](https://jwplayer.com)**  
  End-to-end video delivery and monetization platform combining a high-speed HTML5 player, live event streaming, cloud transcoding, and programmatic ad insertion.

- **[Kaltura](https://kaltura.com)**  
  Video experience cloud powering enterprise virtual events, webinars, university LMS video portals, and OTT media workflows.

- **[Bunny Stream (`bunny.net`)](https://bunny.net)**  
  Cost-effective developer video delivery platform bundling automated transcoding, storage, customizable player, and global edge CDN replication.

- **[api.video](https://api.video)**  
  Developer-centric video-as-a-service API simplifying live stream creation, chunked large-file VOD uploads, adaptive encoding, and instant playback embeds.

- **[Livepeer (Livepeer Studio)](https://livepeer.org)**  
  Decentralized open video infrastructure network and studio API providing low-cost live transcoding, AI video processing, and global playback.

## Open-Source GitHub Projects

- **[MediaMTX (`bluenviron/mediamtx`)](https://github.com)**  
  MIT-licensed zero-dependency real-time media server and proxy in Go converting seamlessly between SRT, WebRTC (WHIP/WHEP), RTSP, RTMP, LL-HLS, and MPEG-TS.

- **[SRS - Simple Realtime Server (`ossrs/srs`)](https://github.com)**  
  MIT-licensed high-concurrency C++ live streaming server supporting RTMP, WebRTC, SRT, HLS, HTTP-FLV, and GB28181 for ultra-low-latency live broadcasting.

- **[OvenMediaEngine (`AirenSoft/OvenMediaEngine`)](https://github.com)**  
  AGPL-3.0 sub-second latency live streaming engine ingesting RTMP, SRT, and WHIP and delivering scalable WebRTC and Low-Latency HLS (LL-HLS) streams.

- **[Owncast (`owncast/owncast`)](https://github.com)**  
  MIT-licensed self-hosted live video streaming and real-time chat server in Go built as an open, single-binary alternative to Twitch and Vimeo Live.

- **[PeerTube (`Chocobozzz/PeerTube`)](https://github.com)**  
  AGPL-3.0 decentralized, federated Video-on-Demand and live streaming platform powered by ActivityPub and WebTorrent P2P delivery to offload bandwidth spikes.

- **[FFmpeg (`FFmpeg/FFmpeg`)](https://github.com)**  
  Foundational open-source multimedia framework handling hardware-accelerated (NVENC, VAAPI, QuickSync) live/VOD transcoding, muxing, filtering, and HLS/DASH segmentation.

- **[Livepeer Go-Livepeer (`livepeer/go-livepeer`)](https://github.com)**  
  MIT-licensed official Go implementation of the Livepeer decentralized GPU video transcoding and AI inference network protocol.

- **[MistServer (`DDVTECH/mistserver`)](https://github.com)**  
  Unlicense/public-domain full-featured OTT media server delivering dynamic multi-protocol streaming (HLS, DASH, WebRTC, SRT, RTMP, RTSP) with minimal CPU overhead.

- **[Datarhei Restreamer (`datarhei/restreamer`)](https://github.com)**  
  Apache-2.0 self-hosted live video server with a browser GUI for ingesting IP cameras/OBS streams, transcoding via FFmpeg, and simulcasting to websites and social platforms.

- **[Shaka Packager (`shaka-project/shaka-packager`)](https://github.com)**  
  BSD-3-Clause media packaging SDK and CLI by Google converting VOD and live streams into adaptive HLS and MPEG-DASH formats with Widevine, PlayReady, and FairPlay DRM.

- **[HLS.js (`video-dev/hls.js`)](https://github.com)**  
  Apache-2.0 JavaScript library implementing HTTP Live Streaming (HLS) and Low-Latency HLS clients in standard HTML5 browsers via Media Source Extensions (MSE).

- **[Video.js (`videojs/video.js`)](https://github.com)**  
  Apache-2.0 industry-standard open-source HTML5 and streaming video player supporting HLS, MPEG-DASH, live DVR, captions, and hundreds of UI/analytics plugins.

- **[Shaka Player (`shaka-project/shaka-player`)](https://github.com)**  
  Apache-2.0 JavaScript adaptive media player by Google supporting MPEG-DASH, HLS, offline storage (IndexedDB), and multi-DRM playback without plugins.

- **[Vidstack Player (`vidstack/player`)](https://github.com)**  
  MIT-licensed modern, accessible web video and audio player built with Web Components, React, and Tailwind CSS supporting HLS, DASH, and customizable layouts.

- **[MediaCMS (`mediacms-io/mediacms`)](https://github.com)**  
  AGPL-3.0 modern, self-hosted Video-on-Demand CMS and media portal built on Django and React with automated multi-resolution FFmpeg transcoding and Video.js playback.

- **[NGINX RTMP / HTTP-FLV Module (`winshining/nginx-http-flv-module`)](https://github.com)**  
  BSD-2-Clause NGINX media streaming module providing lightweight RTMP ingest, HTTP-FLV, and HLS live broadcast delivery.

- **[OBS Studio (`obsproject/obs-studio`)](https://github.com)**  
  GPL-2.0 open-source live streaming and screen-recording production suite encoding multi-source video feeds to RTMP, SRT, and WebRTC/WHIP servers.

### Additional Strong Open-Source Options

- **[dash.js (`Dash-Industry-Forum/dash.js`)](https://github.com)** for the official reference MPEG-DASH adaptive bitrate player implementation by the DASH Industry Forum.
- **[GPAC / MP4Box (`gpac/gpac`)](https://github.com)** for an LGPL-2.1 modular multimedia framework specializing in CMAF, MPEG-DASH, and HLS packaging and inspection.
- **[LiveKit (`livekit/livekit`)](https://github.com)** for an Apache-2.0 scalable WebRTC SFU server powering ultra-low-latency interactive live streams and AI multimodal voice/video rooms.
- **[Jellyfin (`jellyfin/jellyfin`)](https://github.com)** for a GPL-2.0 self-hosted media server streaming on-demand video libraries with real-time hardware transcoding to mobile and TV apps.
- **[Plyr (`sampotts/plyr`)](https://github.com)** for a lightweight, accessible MIT-licensed HTML5, YouTube, and Vimeo media player wrapper.

**Frameworks for building custom systems**: Combine **MediaMTX / OvenMediaEngine / SRS** (for live RTMP/SRT/WebRTC ingest) with **FFmpeg + Shaka Packager** (for GPU HLS/DASH transcoding & DRM), **S3 / MinIO + CDN** (for VOD segment storage), and **HLS.js / Video.js / Vidstack** for a complete, self-hosted live and on-demand streaming platform.

## How to Contribute

1. Fork the repo.
2. Add/edit entries in `README.md` (follow existing format).
3. Include: name, link, 1–2 sentence description, and whether it's SaaS or open-source.
4. Submit PR with a short explanation.

Star the repo if you find it useful!

## Disclaimer

- This is a **community-curated** list — not exhaustive and not an endorsement.
- Live and on-demand video streaming platforms distributing copyrighted media, user-generated content, or private enterprise broadcasts must comply with DMCA/copyright laws, DRM licensing requirements, GDPR/privacy rules, and local broadcasting regulations.
