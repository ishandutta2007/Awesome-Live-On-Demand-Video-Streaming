![Awesome Live & On-Demand Video Streaming](assets/banner.svg)

<p align="left">
  <a href="https://github.com/ishandutta2007/Awesome-Awesome-Awesome"><img src="https://img.shields.io/badge/Awesome-%E2%9C%94-blueviolet?style=flat-square&logo=github" alt="Awesome"/></a><a href="https://discord.gg/jc4xtF58Ve"><img src="https://img.shields.io/badge/Discord-5865F2?style=for-the-badge&logo=discord&logoColor=white" alt="Discord" /></a>
  <a href="https://github.com/ishandutta2007"><img alt="GitHub followers" src="https://img.shields.io/github/followers/ishandutta2007?label=Follow" /></a>
</p>

# 🎬 Awesome-Live-On-Demand-Video-Streaming

## 📡 Top Live & On-Demand Video Streaming Ecosystem



**Curated List of SaaS Products & Open-Source GitHub Projects**  

*Focused on Live Streaming Servers (RTMP/SRT/WebRTC/WHIP), Adaptive Bitrate Transcoding (HLS/DASH), Video-on-Demand (VOD) Hosting & HTML5 Video Players*  

**Last updated: December 2026**



This repository tracks notable **SaaS platforms** and **open-source projects** for **Live & On-Demand Video Streaming**. These platforms and engines handle real-time video ingest (RTMP, SRT, WebRTC/WHIP, RTSP), GPU/CPU adaptive bitrate (ABR) transcoding into HLS and MPEG-DASH, DRM content protection, global CDN delivery, self-hosted Video-on-Demand (VOD) portals, and customizable HTML5 video players.



**Examples** include Cloudflare Stream, Mux, Vimeo Enterprise, Wistia, Brightcove, JW Player, Kaltura, Bunny Stream, api.video, and Livepeer (the category leaders). 



**Open-source emphasis**: This section is heavily expanded with every major active project for ultra-low-latency live streaming servers (MediaMTX, SRS, OvenMediaEngine, Owncast, Ant Media, Restreamer), self-hosted VOD & video platforms (PeerTube, Kaltura CE, Jellyfin), transcoding & packaging pipelines (FFmpeg, Shaka Packager, GPAC, MistServer), and modern web video players (Video.js, HLS.js, Shaka Player, Vidstack, Plyr) — ideal for media engineers, broadcasters, EdTech builders, and open-source developers.



Contributions welcome! Open a PR to add/update entries. Keep descriptions factual and link to official sites.



## 📑 Table of Contents

- [📊 Sector Overview & Market Dynamics](#-sector-overview--market-dynamics)
- [☁️ SaaS/Hosted Platforms](#️-saashosted-platforms)
- [🛠️ Open-Source GitHub Projects](#️-open-source-github-projects)
- [🤝 How to Contribute](#-how-to-contribute)
- [📈 Star History](#-star-history)
- [☕ Support](#-support)
- [⚠️ Disclaimer](#️-disclaimer)

## 📊 Sector Overview & Market Dynamics

The global live and on-demand video streaming market is valued at approximately **$160B–$212B** (2025–2026), growing at a strong double-digit CAGR. While consumer OTT viewing is **concentrated** among a handful of mega-platforms, the underlying B2B, developer infrastructure, and regional/vertical streaming market remains **moderately fragmented**, with specialized SaaS providers and open-source engines competing across latency, transcoding cost, and edge delivery.

## ☁️ SaaS/Hosted Platforms

Sorted by company size (market cap / valuation / revenue, descending).

| Platform | Description | Pricing (Starting Tier) | Free Tier / Trial Limit | Company Size (Valuation / Revenue) |
| :--- | :--- | :--- | :--- | :--- |
| **[Cloudflare Stream](https://cloudflare.com)** | Serverless live and on-demand video streaming platform uniting RTMP/SRT/WebRTC ingest, automatic multi-bitrate encoding, signed URLs, and global CDN delivery. | `$5.00` per 1,000 min stored/mo; `$1.00` per 1,000 min delivered (encoding free) | `100` min stored/mo & `10,000` min delivered/mo (included on Pro/Business plans) | `~$110B–$134B` market cap (`~$2.73B` TTM revenue) |
| **[Vimeo Enterprise](https://vimeo.com)** | Enterprise video hosting, live town-hall broadcasting, and internal video portal platform with SSO security, interactive chapters, and engagement analytics. | Enterprise custom quote (Vimeo paid plans start at `$12/mo` billed annually) | No self-serve Enterprise trial; sales-scoped time-bound PoC/demo | `~$1.38B` acquisition valuation (`~$417M` annual revenue) |
| **[Mux](https://mux.com)** | API-first video infrastructure platform for developers offering instant live streaming, just-in-time VOD transcoding, AI captions, and real-time QoE video analytics. | `$0.0024–$0.003`/min stored/mo; `$0.0008–$0.001`/min delivered (Launch plan `$20/mo` w/ `$100` credits) | Free plan: `10` on-demand assets, `100,000` delivered min/mo, `100,000` Mux Robots units/mo | `~$1B` valuation (`~$46.1M` est. annual revenue) |
| **[JW Player (JWP)](https://jwplayer.com)** | End-to-end video delivery and monetization platform combining a high-speed HTML5 player, live event streaming, cloud transcoding, and programmatic ad insertion. | Starts at `$10/mo` (self-serve legacy) / volume-quoted enterprise | Free tier: `~5,000` plays & `5 GB` storage (or sales-scoped enterprise trial) | `~$400M+` historical valuation (pre-2024 Connatix merger; private) |
| **[Brightcove](https://brightcove.com)** | Enterprise cloud video platform delivering broadcast-grade live streaming, VOD management, server-side ad insertion (SSAI), and multi-DRM protection. | Est. `~$78,000+/yr` (annual enterprise contracts) | No self-serve free trial; sales-led custom demo / time-bound PoC only | `~$233M` acquisition valuation (`~$190M–$200M` annual revenue) |
| **[Wistia](https://wistia.com)** | B2B video marketing and hosting platform featuring customizable brandable players, interactive lead-capture CTAs, webinar hosting, and granular viewer heatmaps. | `$79/mo` billed annually (`$99/mo` monthly) for Business | Free plan: `25 GB` total storage, `200 GB/mo` bandwidth, `1` user, Wistia branding | `~$150M–$300M+` implied valuation (`~$65M–$75M+` est. ARR) |
| **[Kaltura](https://kaltura.com)** | Video experience cloud powering enterprise virtual events, webinars, university LMS video portals, and OTT media workflows. | `$19`/organizer/mo (Virtual Classroom); `$20/mo` billed annually (Media Services API) | `14-day` free trial (Meetings/Virtual Classroom) or `30-day` trial w/ `$100` credits (Media Services) | `~$185M–$193M` market cap (`~$184M` TTM revenue) |
| **[Livepeer (Livepeer Studio)](https://livepeer.org)** | Decentralized open video infrastructure network and studio API providing low-cost live transcoding, AI video processing, and global playback. | `~$0.0055/min` transcoding; `~$0.0015/min` storage; `~$0.0005/min` delivery | Free sandbox: `1,000` transcoding minutes/mo | `~$45M–$50M` token market cap (`~$500K–$600K` annualized network fees) |
| **[Bunny Stream (`bunny.net`)](https://bunny.net)** | Cost-effective developer video delivery platform bundling automated transcoding, storage, customizable player, and global edge CDN replication. | `$0.01/GB/mo` storage; `$0.01–$0.06/GB` delivery (`$1/mo` minimum) | `14-day` free trial (`~$20` trial credits, no card required); no permanent free tier | `~$8M–$13M` est. annual revenue (`$6M` Series A) |
| **[api.video](https://api.video)** | Developer-centric video-as-a-service API simplifying live stream creation, chunked large-file VOD uploads, adaptive encoding, and instant playback embeds. | `$0.00285/min` stored/mo; `$0.0017/min` delivered (encoding free) | Free sandbox: `30-sec` max video/stream length, watermarked, auto-deleted after `24 hours` | `~$18.3M` total funding (`$12M` Series A; private revenue) |



## 🛠️ Open-Source GitHub Projects

Sorted by GitHub_Stars (descending).

- **[OBS Studio (`obsproject/obs-studio`)](https://github.com/obsproject/obs-studio)** [![GitHub_Stars](https://img.shields.io/github/stars/obsproject/obs-studio?style=social&color=white)](https://github.com/obsproject/obs-studio/stargazers)  
  GPL-2.0 open-source live streaming and screen-recording production suite encoding multi-source video feeds to RTMP, SRT, and WebRTC/WHIP servers.

- **[FFmpeg (`FFmpeg/FFmpeg`)](https://github.com/FFmpeg/FFmpeg)** [![GitHub_Stars](https://img.shields.io/github/stars/FFmpeg/FFmpeg?style=social&color=white)](https://github.com/FFmpeg/FFmpeg/stargazers)  
  Foundational open-source multimedia framework handling hardware-accelerated (NVENC, VAAPI, QuickSync) live/VOD transcoding, muxing, filtering, and HLS/DASH segmentation.

- **[Jellyfin (`jellyfin/jellyfin`)](https://github.com/jellyfin/jellyfin)** [![GitHub_Stars](https://img.shields.io/github/stars/jellyfin/jellyfin?style=social&color=white)](https://github.com/jellyfin/jellyfin/stargazers)  
  GPL-2.0 self-hosted media server streaming on-demand video libraries with real-time hardware transcoding to mobile and TV apps.

- **[Video.js (`videojs/video.js`)](https://github.com/videojs/video.js)** [![GitHub_Stars](https://img.shields.io/github/stars/videojs/video.js?style=social&color=white)](https://github.com/videojs/video.js/stargazers)  
  Apache-2.0 industry-standard open-source HTML5 and streaming video player supporting HLS, MPEG-DASH, live DVR, captions, and hundreds of UI/analytics plugins.

- **[Plyr (`sampotts/plyr`)](https://github.com/sampotts/plyr)** [![GitHub_Stars](https://img.shields.io/github/stars/sampotts/plyr?style=social&color=white)](https://github.com/sampotts/plyr/stargazers)  
  Lightweight, accessible MIT-licensed HTML5, YouTube, and Vimeo media player wrapper.

- **[SRS - Simple Realtime Server (`ossrs/srs`)](https://github.com/ossrs/srs)** [![GitHub_Stars](https://img.shields.io/github/stars/ossrs/srs?style=social&color=white)](https://github.com/ossrs/srs/stargazers)  
  MIT-licensed high-concurrency C++ live streaming server supporting RTMP, WebRTC, SRT, HLS, HTTP-FLV, and GB28181 for ultra-low-latency live broadcasting.

- **[LiveKit (`livekit/livekit`)](https://github.com/livekit/livekit)** [![GitHub_Stars](https://img.shields.io/github/stars/livekit/livekit?style=social&color=white)](https://github.com/livekit/livekit/stargazers)  
  Apache-2.0 scalable WebRTC SFU server powering ultra-low-latency interactive live streams and AI multimodal voice/video rooms.

- **[MediaMTX (`bluenviron/mediamtx`)](https://github.com/bluenviron/mediamtx)** [![GitHub_Stars](https://img.shields.io/github/stars/bluenviron/mediamtx?style=social&color=white)](https://github.com/bluenviron/mediamtx/stargazers)  
  MIT-licensed zero-dependency real-time media server and proxy in Go converting seamlessly between SRT, WebRTC (WHIP/WHEP), RTSP, RTMP, LL-HLS, and MPEG-TS.

- **[HLS.js (`video-dev/hls.js`)](https://github.com/video-dev/hls.js)** [![GitHub_Stars](https://img.shields.io/github/stars/video-dev/hls.js?style=social&color=white)](https://github.com/video-dev/hls.js/stargazers)  
  Apache-2.0 JavaScript library implementing HTTP Live Streaming (HLS) and Low-Latency HLS clients in standard HTML5 browsers via Media Source Extensions (MSE).

- **[PeerTube (`Chocobozzz/PeerTube`)](https://github.com/Chocobozzz/PeerTube)** [![GitHub_Stars](https://img.shields.io/github/stars/Chocobozzz/PeerTube?style=social&color=white)](https://github.com/Chocobozzz/PeerTube/stargazers)  
  AGPL-3.0 decentralized, federated Video-on-Demand and live streaming platform powered by ActivityPub and WebTorrent P2P delivery to offload bandwidth spikes.

- **[NGINX RTMP Module (`arut/nginx-rtmp-module`)](https://github.com/arut/nginx-rtmp-module)** [![GitHub_Stars](https://img.shields.io/github/stars/arut/nginx-rtmp-module?style=social&color=white)](https://github.com/arut/nginx-rtmp-module/stargazers)  
  BSD-2-Clause NGINX-based media streaming server module for RTMP live ingest, HLS/MPEG-DASH segmentation, and stream relaying.

- **[Owncast (`owncast/owncast`)](https://github.com/owncast/owncast)** [![GitHub_Stars](https://img.shields.io/github/stars/owncast/owncast?style=social&color=white)](https://github.com/owncast/owncast/stargazers)  
  MIT-licensed self-hosted live video streaming and real-time chat server in Go built as an open, single-binary alternative to Twitch and Vimeo Live.

- **[Shaka Player (`shaka-project/shaka-player`)](https://github.com/shaka-project/shaka-player)** [![GitHub_Stars](https://img.shields.io/github/stars/shaka-project/shaka-player?style=social&color=white)](https://github.com/shaka-project/shaka-player/stargazers)  
  Apache-2.0 JavaScript adaptive media player by Google supporting MPEG-DASH, HLS, offline storage (IndexedDB), and multi-DRM playback without plugins.

- **[Clappr (`clappr/clappr`)](https://github.com/clappr/clappr)** [![GitHub_Stars](https://img.shields.io/github/stars/clappr/clappr?style=social&color=white)](https://github.com/clappr/clappr/stargazers)  
  BSD-3-Clause extensible HTML5 media player for the web with built-in HLS/DASH plugin support and modular playback architecture.

- **[dash.js (`Dash-Industry-Forum/dash.js`)](https://github.com/Dash-Industry-Forum/dash.js)** [![GitHub_Stars](https://img.shields.io/github/stars/Dash-Industry-Forum/dash.js?style=social&color=white)](https://github.com/Dash-Industry-Forum/dash.js/stargazers)  
  Official reference MPEG-DASH adaptive bitrate player implementation by the DASH Industry Forum.

- **[Datarhei Restreamer (`datarhei/restreamer`)](https://github.com/datarhei/restreamer)** [![GitHub_Stars](https://img.shields.io/github/stars/datarhei/restreamer?style=social&color=white)](https://github.com/datarhei/restreamer/stargazers)  
  Apache-2.0 self-hosted live video server with a browser GUI for ingesting IP cameras/OBS streams, transcoding via FFmpeg, and simulcasting to websites and social platforms.

- **[MediaCMS (`mediacms-io/mediacms`)](https://github.com/mediacms-io/mediacms)** [![GitHub_Stars](https://img.shields.io/github/stars/mediacms-io/mediacms?style=social&color=white)](https://github.com/mediacms-io/mediacms/stargazers)  
  AGPL-3.0 modern, self-hosted Video-on-Demand CMS and media portal built on Django and React with automated multi-resolution FFmpeg transcoding and Video.js playback.

- **[Ant Media Server (`ant-media/Ant-Media-Server`)](https://github.com/ant-media/Ant-Media-Server)** [![GitHub_Stars](https://img.shields.io/github/stars/ant-media/Ant-Media-Server?style=social&color=white)](https://github.com/ant-media/Ant-Media-Server/stargazers)  
  Apache-2.0 real-time streaming engine supporting ultra-low-latency WebRTC, RTMP, SRT, CMAF, and HLS adaptive streaming.

- **[Vidstack Player (`vidstack/player`)](https://github.com/vidstack/player)** [![GitHub_Stars](https://img.shields.io/github/stars/vidstack/player?style=social&color=white)](https://github.com/vidstack/player/stargazers)  
  MIT-licensed modern, accessible web video and audio player built with Web Components, React, and Tailwind CSS supporting HLS, DASH, and customizable layouts.

- **[GPAC / MP4Box (`gpac/gpac`)](https://github.com/gpac/gpac)** [![GitHub_Stars](https://img.shields.io/github/stars/gpac/gpac?style=social&color=white)](https://github.com/gpac/gpac/stargazers)  
  LGPL-2.1 modular multimedia framework specializing in CMAF, MPEG-DASH, and HLS packaging and inspection.

- **[OvenMediaEngine (`AirenSoft/OvenMediaEngine`)](https://github.com/AirenSoft/OvenMediaEngine)** [![GitHub_Stars](https://img.shields.io/github/stars/AirenSoft/OvenMediaEngine?style=social&color=white)](https://github.com/AirenSoft/OvenMediaEngine/stargazers)  
  AGPL-3.0 sub-second latency live streaming engine ingesting RTMP, SRT, and WHIP and delivering scalable WebRTC and Low-Latency HLS (LL-HLS) streams.

- **[NGINX HTTP-FLV Module (`winshining/nginx-http-flv-module`)](https://github.com/winshining/nginx-http-flv-module)** [![GitHub_Stars](https://img.shields.io/github/stars/winshining/nginx-http-flv-module?style=social&color=white)](https://github.com/winshining/nginx-http-flv-module/stargazers)  
  BSD-2-Clause NGINX media streaming module providing lightweight RTMP ingest, HTTP-FLV, and HLS live broadcast delivery.

- **[Shaka Packager (`shaka-project/shaka-packager`)](https://github.com/shaka-project/shaka-packager)** [![GitHub_Stars](https://img.shields.io/github/stars/shaka-project/shaka-packager?style=social&color=white)](https://github.com/shaka-project/shaka-packager/stargazers)  
  BSD-3-Clause media packaging SDK and CLI by Google converting VOD and live streams into adaptive HLS and MPEG-DASH formats with Widevine, PlayReady, and FairPlay DRM.

- **[Livepeer Go-Livepeer (`livepeer/go-livepeer`)](https://github.com/livepeer/go-livepeer)** [![GitHub_Stars](https://img.shields.io/github/stars/livepeer/go-livepeer?style=social&color=white)](https://github.com/livepeer/go-livepeer/stargazers)  
  MIT-licensed official Go implementation of the Livepeer decentralized GPU video transcoding and AI inference network protocol.

- **[MistServer (`DDVTECH/mistserver`)](https://github.com/DDVTECH/mistserver)** [![GitHub_Stars](https://img.shields.io/github/stars/DDVTECH/mistserver?style=social&color=white)](https://github.com/DDVTECH/mistserver/stargazers)  
  Unlicense/public-domain full-featured OTT media server delivering dynamic multi-protocol streaming (HLS, DASH, WebRTC, SRT, RTMP, RTSP) with minimal CPU overhead.

**Frameworks for building custom systems**: Combine **MediaMTX / OvenMediaEngine / SRS** (for live RTMP/SRT/WebRTC ingest) with **FFmpeg + Shaka Packager** (for GPU HLS/DASH transcoding & DRM), **S3 / MinIO + CDN** (for VOD segment storage), and **HLS.js / Video.js / Vidstack** for a complete, self-hosted live and on-demand streaming platform.

## 🤝 How to Contribute

1. Fork the repo.
2. Add/edit entries in `README.md` (follow existing format).
3. Include: name, link, 1–2 sentence description, and whether it's SaaS or open-source.
4. Submit PR with a short explanation.

Star the repo if you find it useful!

## 📈 Star History

[![Star History Chart](https://www.star-history.com/svg?repos=ishandutta2007/Awesome-Live-On-Demand-Video-Streaming&type=date&legend=top-left)](https://www.star-history.com/#ishandutta2007/Awesome-Live-On-Demand-Video-Streaming&type=date&legend=top-left)

## ☕ Support

Thank you for exploring **Awesome-Live-On-Demand-Video-Streaming**! If you found this curated list helpful, please consider **starring ⭐, forking 🍴, or sharing** this repository with others in the media engineering community.

You can also support ongoing maintenance and curation:
- [![Buy Me a Coffee / Sponsor](https://img.shields.io/badge/Sponsor-Buy%20Me%20a%20Coffee-ea4aaa?style=for-the-badge&logo=githubsponsors&logoColor=white)](https://github.com/sponsors/ishandutta2007)

## ⚠️ Disclaimer



- This is a **community-curated** list — not exhaustive and not an endorsement.

- Live and on-demand video streaming platforms distributing copyrighted media, user-generated content, or private enterprise broadcasts must comply with DMCA/copyright laws, DRM licensing requirements, GDPR/privacy rules, and local broadcasting regulations.
