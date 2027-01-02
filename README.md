# Silo Server Plugin Catalog

> A curated list of third-party plugins, metadata scrapers, and integrations for the [Silo Server](https://siloserver.org/) ecosystem.

Silo Server is an open-source, high-performance, self-hosted media streaming server with a Go backend and a React-based web user interface. It features a modern, gRPC-based plugin system utilizing the [silo-plugin-sdk](https://github.com/Silo-Server/silo-plugin-sdk) with protobuf contracts.

## Table of Contents

- [📂 Metadata Providers](#metadata-providers)
- [⭐ Ratings & Critic Scores](#ratings-critic-scores)
- [🔄 Media Requests & Integrations](#media-requests-integrations)
- [📺 Live TV & IPTV](#live-tv-iptv)
- [🔒 Authentication & Security](#authentication-security)
- [🔔 Notifications & Webhooks](#notifications-webhooks)
- [🔖 Markers & Skip Providers](#markers-skip-providers)
- [🛠️ Utility & UI Integrations](#utility-ui-integrations)
- [📱 Third-Party Client Compatibility](#-third-party-client-compatibility)
- [⚙️ How to Install Plugins](#-how-to-install-plugins)
- [🤝 Contributing](#-contributing)

---

## 📂 Metadata Providers

| Plugin / Name | Developer | Description | Status | Compatibility | Verified |
| :--- | :--- | :--- | :--- | :--- | :---: |
| [silo-plugin-aiometadata](https://github.com/drondeseries/silo-plugin-aiometadata) | drondeseries | Standalone Silo metadata provider backed by AIOMetadata | ⚪ *Unverified* | `Silo SDK (gRPC)` | ❓ No |
| [silo-plugin-local-metadata](https://github.com/theramindex/silo-plugin-local-metadata) | theramindex | Community local metadata parser for reading local NFO files, poster assets, and sidecar media information. | 🟢 **Active** | `Silo SDK (gRPC)` | ✅ Yes |
| [silo-plugin-manga-metadata](https://github.com/RXWatcher/silo-plugin-manga-metadata) | RXWatcher | Community metadata provider plugin for scraping manga titles, chapters, cover images, and descriptions. | 🟢 **Active** | `Silo SDK / Continuum` | ⚠️ Downstream |
| [silo-plugin-metadata-anime](https://github.com/bulderi/silo-plugin-metadata-anime) | bulderi | Enrichment-only Silo metadata plugin for anime: AniList & optional MAL ratings, ranked tags, animation studios, Romaji aliases, trailers, and artwork. | ⚪ *Unverified* | `Silo SDK (gRPC)` | ❓ No |
| [silo-plugin-metadata-apple](https://github.com/Artic0din/silo-plugin-metadata-apple) | Artic0din | Community Silo metadata provider plugin backed by Apple TV. | ⚪ *Unverified* | `Silo SDK (gRPC)` | ❓ No |
| [silo-plugin-metadata-audiobook](https://github.com/Silo-Server/silo-plugin-metadata-audiobook) | Silo-Server | First-party silo metadata provider for audiobook items (Audnexus / AudiMeta / iTunes / Audible / Storytel). | ⚪ *Unverified* | `Silo SDK (gRPC)` | ❓ No |
| [silo-plugin-metadata-aura](https://github.com/Artic0din/silo-plugin-metadata-aura) | Artic0din | Community Silo metadata provider plugin backed by AURA. | ⚪ *Unverified* | `Silo SDK (gRPC)` | ❓ No |
| [silo-plugin-metadata-betterposters](https://github.com/Luc1100/silo-plugin-metadata-betterposters) | Luc1100 | BetterPosters (btttr.cc) poster provider plugin for Silo | ⚪ *Unverified* | `Silo SDK (gRPC)` | ❓ No |
| [silo-plugin-metadata-ebook](https://github.com/Silo-Server/silo-plugin-metadata-ebook) | Silo-Server | First-party plugin intended for ebook metadata scraper integration within the Silo ecosystem. | 🟡 **In Development** | `Silo SDK (gRPC)` | ✅ Yes |
| [silo-plugin-metadata-fanarttv](https://github.com/blurbery/silo-plugin-metadata-fanarttv) | blurbery | No description provided. | ⚪ *Unverified* | `Silo SDK (gRPC)` | ❓ No |
| [silo-plugin-metadata-gracenote](https://github.com/theramindex/silo-plugin-metadata-gracenote) | theramindex | Planned Gracenote metadata provider for Silo; parked pending expanded API access. | ⚪ *Unverified* | `Silo SDK (gRPC)` | ❓ No |
| [silo-plugin-metadata-hardcover](https://github.com/totza2010/silo-plugin-metadata-hardcover) | totza2010 | No description provided. | ⚪ *Unverified* | `Silo SDK (gRPC)` | ❓ No |
| [silo-plugin-metadata-javbeacon](https://github.com/Net005/silo-plugin-metadata-javbeacon) | Net005 | No description provided. | ⚪ *Unverified* | `Silo SDK (gRPC)` | ❓ No |
| [silo-plugin-metadata-manga](https://github.com/Silo-Server/silo-plugin-metadata-manga) | Silo-Server | No description provided. | ⚪ *Unverified* | `Silo SDK (gRPC)` | ❓ No |
| [silo-plugin-metadata-mdblist](https://github.com/Silo-Server/silo-plugin-metadata-mdblist) | Silo-Server | MDBList metadata enrichment provider for Silo: aggregated ratings, Common Sense age rating, and release certification. | ⚪ *Unverified* | `Silo SDK (gRPC)` | ❓ No |
| [silo-plugin-metadata-omdb](https://github.com/neilmc78/silo-plugin-metadata-omdb) | neilmc78 | No description provided. | ⚪ *Unverified* | `Silo SDK (gRPC)` | ❓ No |
| [silo-plugin-metadata-pornhub](https://github.com/gamingeek999/silo-plugin-metadata-pornhub) | gamingeek999 | Pornhub metadata plugin for the Silo media server | ⚪ *Unverified* | `Silo SDK (gRPC)` | ❓ No |
| [silo-plugin-metadata-redgifs](https://github.com/gamingeek999/silo-plugin-metadata-redgifs) | gamingeek999 | RedGifs metadata plugin for Silo | ⚪ *Unverified* | `Silo SDK (gRPC)` | ❓ No |
| [silo-plugin-metadata-shoko](https://github.com/RickDB/silo-plugin-metadata-shoko) | RickDB | Silo Shoko Metadata Plugin | ⚪ *Unverified* | `Silo SDK (gRPC)` | ❓ No |
| [silo-plugin-metadata-soundgasm](https://github.com/gamingeek999/silo-plugin-metadata-soundgasm) | gamingeek999 | Soundgasm metadata plugin for Silo | ⚪ *Unverified* | `Silo SDK (gRPC)` | ❓ No |
| [silo-plugin-metadata-sportarr](https://github.com/Silo-Server/silo-plugin-metadata-sportarr) | Silo-Server (originally brettpetch) | Official fork of the community-developed sports metadata provider. Fetches sports league data via the Sportarr API, mapping leagues to TV series, seasons to seasons, and events to episodes. | 🟢 **Active** | `Silo SDK (gRPC)` | ✅ Yes |
| [silo-plugin-metadata-stash](https://github.com/Net005/silo-plugin-metadata-stash) | Net005 | No description provided. | ⚪ *Unverified* | `Silo SDK (gRPC)` | ❓ No |
| [silo-plugin-metadata-thesportsdb](https://github.com/bulderi/silo-plugin-metadata-thesportsdb) | bulderi | Silo metadata and artwork plugin for TheSportsDB: standalone sporting events as Movies (primary or below TMDB) and optional league Series mode. | ⚪ *Unverified* | `Silo SDK (gRPC)` | ❓ No |
| [silo-plugin-metadata-tmdb](https://github.com/Silo-Server/silo-plugin-metadata-tmdb) | Silo-Server | First-party Silo metadata provider plugin backed by The Movie Database (TMDB). Fetches movie and TV show titles, seasons, episodes, and poster artwork. | 🟢 **Active** | `Silo SDK (gRPC)` | ✅ Yes |
| [silo-plugin-metadata-tvdb](https://github.com/Silo-Server/silo-plugin-metadata-tvdb) | Silo-Server | First-party Silo metadata provider plugin backed by TheTVDB. Fetches TV series, seasons, episodes, and related artwork details. | 🟢 **Active** | `Silo SDK (gRPC)` | ✅ Yes |
| [silo-plugin-metadata-youtube](https://github.com/Collisionc/silo-plugin-metadata-youtube) | Collisionc | Silo metadata provider: YouTube channels and playlists as TV series | ⚪ *Unverified* | `Silo SDK (gRPC)` | ❓ No |

---

## ⭐ Ratings & Critic Scores

| Plugin / Name | Developer | Description | Status | Compatibility | Verified |
| :--- | :--- | :--- | :--- | :--- | :---: |
| [silo-plugin-mdblist](https://github.com/zerodayz1/silo-plugin-mdblist) | zerodayz1 | Silo metadata-provider plugin that fetches IMDb, Rotten Tomatoes, and Metacritic ratings/scores via the MDBList API. Serves as the modern successor to silo-plugin-omdb. | 🟢 **Active** | `Silo SDK (gRPC)` | ✅ Yes |
| [silo-plugin-omdb](https://github.com/zerodayz1/silo-plugin-omdb) | zerodayz1 | Legacy Silo plugin that fetches IMDb ratings and Rotten Tomatoes critic scores via the OMDb API. Succeeded by silo-plugin-mdblist. | 🔴 *Deprecated* | `Silo SDK (gRPC)` | ✅ Yes |

---

## 🔄 Media Requests & Integrations

| Plugin / Name | Developer | Description | Status | Compatibility | Verified |
| :--- | :--- | :--- | :--- | :--- | :---: |
| [holyarrs-plugin](https://github.com/roormonger/holyarrs-plugin) | roormonger | Silo plugin to connect with Holyarrs | ⚪ *Unverified* | `Silo SDK (gRPC)` | ❓ No |
| [holyarrs-requests](https://github.com/roormonger/holyarrs-requests) | roormonger | Plugin to use Holyarrs as request provider in Silo | ⚪ *Unverified* | `Silo SDK (gRPC)` | ❓ No |
| [klos-plugin-autoscan-arr](https://github.com/Joloxx9/klos-plugin-autoscan-arr) | Joloxx9 | Kłos: Kłos plugin for arr-autoscan (fork of Silo-Server/silo-plugin-autoscan-arr) | ⚪ *Unverified* | `Silo SDK (gRPC)` | ❓ No |
| [silo-plugin-arrmada](https://github.com/zorcerer/silo-plugin-arrmada) | zorcerer | Silo plugin for Arrmada: sends Silo's requests to Arrmada and scans what Arrmada imports, renames or deletes | ⚪ *Unverified* | `Silo SDK (gRPC)` | ❓ No |
| [silo-plugin-audiobook-requests](https://github.com/13shaneo/silo-plugin-audiobook-requests) | 13shaneo | No description provided. | ⚪ *Unverified* | `Silo SDK (gRPC)` | ❓ No |
| [silo-plugin-autoscan-arr](https://github.com/Silo-Server/silo-plugin-autoscan-arr) | Silo-Server | Silo plugin for arr-autoscan | ⚪ *Unverified* | `Silo SDK (gRPC)` | ❓ No |
| [silo-plugin-dispatcharr](https://github.com/theramindex/silo-plugin-dispatcharr) | theramindex | Silo request plugin that dispatches user movie/TV requests to downstream Radarr and Sonarr media stacks. | 🟢 **Active** | `Silo SDK (gRPC)` | ✅ Yes |
| [silo-plugin-my-requests](https://github.com/ccoggle-ui/silo-plugin-my-requests) | ccoggle-ui | Silo plugin: a My Requests page where each profile sees the movies and TV shows it requested, and (optionally) who requested and followed each title. | ⚪ *Unverified* | `Silo SDK (gRPC)` | ❓ No |
| [silo-plugin-request-lidarr](https://github.com/neilmc78/silo-plugin-request-lidarr) | neilmc78 | No description provided. | ⚪ *Unverified* | `Silo SDK (gRPC)` | ❓ No |
| [silo-plugin-request-scryer](https://github.com/neilmc78/silo-plugin-request-scryer) | neilmc78 | No description provided. | ⚪ *Unverified* | `Silo SDK (gRPC)` | ❓ No |
| [silo-plugin-sonarr-prefetch](https://github.com/CManson38/silo-plugin-sonarr-prefetch) | CManson38 | No description provided. | ⚪ *Unverified* | `Silo SDK (gRPC)` | ❓ No |
| [silo-plugin-sportarr](https://github.com/brettpetch/silo-plugin-sportarr) | brettpetch | No description provided. | ⚪ *Unverified* | `Silo SDK (gRPC)` | ❓ No |
| [silo-plugin-sync-watcharr](https://github.com/mildman1848/silo-plugin-sync-watcharr) | mildman1848 | Silo watch sync provider for two-way watched movie and episode sync with Watcharr | ⚪ *Unverified* | `Silo SDK (gRPC)` | ❓ No |
| [silo-plugins-request-riven](https://github.com/olivertgwalton/silo-plugins-request-riven) | olivertgwalton | Silo request router plugin that integrates content requests with Riven, a Debrid-based media download orchestrator. | 🟢 **Active** | `Silo SDK (gRPC)` | ✅ Yes |
| [silo-plugins-requests-arr](https://github.com/Silo-Community/silo-plugins-requests-arr) | Silo-Community | Approved Silo community request plugin that routes movie and series request calls from the Silo UI directly to Sonarr and Radarr queues. | 🟢 **Active** | `Silo SDK (gRPC)` | ✅ Yes |
| [silo-plugins-requests-every-arr](https://github.com/grtn91/silo-plugins-requests-every-arr) | grtn91 | One Silo request plugin for Seerr, Radarr, Sonarr and HolyArrs. | ⚪ *Unverified* | `Silo SDK (gRPC)` | ❓ No |
| [silo-plugins-requests-holyarrs](https://github.com/grtn91/silo-plugins-requests-holyarrs) | grtn91 | Native HolyArrs request router plugin for Silo Server | ⚪ *Unverified* | `Silo SDK (gRPC)` | ❓ No |
| [silo-plugins-requests-scryer](https://github.com/Fabvero/silo-plugins-requests-scryer) | Fabvero | Silo request router plugin for the Scryer media manager | ⚪ *Unverified* | `Silo SDK (gRPC)` | ❓ No |
| [silo-plugins-requests-seerr](https://github.com/Silo-Community/silo-plugins-requests-seerr) | Silo-Community | Approved Silo community request plugin that routes content requests through a Seerr or Jellyseerr API manager. | 🟢 **Active** | `Silo SDK (gRPC)` | ✅ Yes |
| [silo-tracearr](https://github.com/outragedpeanut/silo-tracearr) | outragedpeanut | Plugin for Silo that allows Tracearr to connect via the Jellyfin option | ⚪ *Unverified* | `Silo SDK (gRPC)` | ❓ No |
| [silo-tracearr-bridge](https://github.com/neilsb/silo-tracearr-bridge) | neilsb | Native Silo plugin for Tracearr monitoring, library sync, artwork and stream termination | ⚪ *Unverified* | `Silo SDK (gRPC)` | ❓ No |

---

## 📺 Live TV & IPTV

| Plugin / Name | Developer | Description | Status | Compatibility | Verified |
| :--- | :--- | :--- | :--- | :--- | :---: |
| [silo-plugin-livetv](https://github.com/drondeseries/silo-plugin-livetv) | drondeseries | IPTV / M3U live TV portal for Continuum, with XMLTV EPG, channel guide, search, favorites, and auth-gated stream proxy. | ⚪ *Unverified* | `Silo SDK (gRPC)` | ❓ No |
| [silo-plugin-livetv](https://github.com/RXWatcher/silo-plugin-livetv) | RXWatcher | IPTV / M3U live TV portal for Continuum/Silo, featuring XMLTV EPG guides, channel lists, search tools, favorites, and auth-gated streaming proxying. | 🟢 **Active** | `Silo / Continuum` | ⚠️ Downstream |
| [silo-plugin-xtream-library](https://github.com/theramindex/silo-plugin-xtream-library) | theramindex | IPTV library integration that maps Xtream Codes API stream structures directly into Silo Server media catalogs. | 🟢 **Active** | `Silo SDK (gRPC)` | ✅ Yes |

---

## 🔒 Authentication & Security

| Plugin / Name | Developer | Description | Status | Compatibility | Verified |
| :--- | :--- | :--- | :--- | :--- | :---: |
| [silo-plugin-auth-ldap](https://github.com/Pfuenzle/silo-plugin-auth-ldap) | Pfuenzle | No description provided. | ⚪ *Unverified* | `Silo SDK (gRPC)` | ❓ No |
| [silo-plugin-auth-oidc](https://github.com/Pfuenzle/silo-plugin-auth-oidc) | Pfuenzle | No description provided. | ⚪ *Unverified* | `Silo SDK (gRPC)` | ❓ No |
| [silo-plugin-auth-plex](https://github.com/neilmc78/silo-plugin-auth-plex) | neilmc78 | OIDC auth plugin for Silo-server to allow Plex account sign in | ⚪ *Unverified* | `Silo SDK (gRPC)` | ❓ No |
| [silo-plugin-guest-pass](https://github.com/RXWatcher/silo-plugin-guest-pass) | RXWatcher | Generates secure guest-access tokens for sharing temporary media playback sessions without creating full accounts. | 🟢 **Active** | `Silo / Continuum` | ⚠️ Downstream |
| [silo-plugin-oidc-login](https://github.com/mandave98/silo-plugin-oidc-login) | mandave98 | Continuum plugin: oidc-login | ⚪ *Unverified* | `Silo SDK (gRPC)` | ❓ No |
| [silo-plugin-oidc-login](https://github.com/RXWatcher/silo-plugin-oidc-login) | RXWatcher | Authentication plugin enabling Single Sign-On (SSO) via OpenID Connect (OIDC) identity providers (e.g., Authelia, Keycloak, Authentik). | 🟢 **Active** | `Silo / Continuum` | ⚠️ Downstream |
| [silo-plugin-whmcs-login](https://github.com/RXWatcher/silo-plugin-whmcs-login) | RXWatcher | WHMCS login integration to authenticate server clients directly against billing records and subscriptions in WHMCS. | 🟢 **Active** | `Silo / Continuum` | ⚠️ Downstream |

---

## 🔔 Notifications & Webhooks

| Plugin / Name | Developer | Description | Status | Compatibility | Verified |
| :--- | :--- | :--- | :--- | :--- | :---: |
| [silo-plugin-discord](https://github.com/thezak48/silo-plugin-discord) | thezak48 | Dispatches webhook notifications to Discord channels for server events like new library content additions or stream activity. | 🟢 **Active** | `Silo SDK (gRPC)` | ✅ Yes |
| [silo-plugin-notify](https://github.com/liquidmonks/silo-plugin-notify) | liquidmonks | Notification channel plugin (ntfy, Discord, Pushover, Webhook) for Silo Server (notification_channel.v1) | ⚪ *Unverified* | `Silo SDK (gRPC)` | ❓ No |
| [silo-plugin-tracker-webhook](https://github.com/dancoto/silo-plugin-tracker-webhook) | dancoto | No description provided. | ⚪ *Unverified* | `Silo SDK (gRPC)` | ❓ No |
| [silo-plugin-transcode-notify](https://github.com/Pedrod86/silo-plugin-transcode-notify) | Pedrod86 | Check for transcoding streams and stop them  | ⚪ *Unverified* | `Silo SDK (gRPC)` | ❓ No |

---

## 🔖 Markers & Skip Providers

| Plugin / Name | Developer | Description | Status | Compatibility | Verified |
| :--- | :--- | :--- | :--- | :--- | :---: |
| [silo-plugin-markers-introdb](https://github.com/RXWatcher/silo-plugin-markers-introdb) | RXWatcher | Community marker provider integration supporting skip markers from TheIntroDB, optimized for Continuum instances. | 🟢 **Active** | `Silo / Continuum` | ⚠️ Downstream |
| [silo-plugin-markers-introdb-app](https://github.com/blurbery/silo-plugin-markers-introdb-app) | blurbery | A Silo-managed marker provider for IntroDB.app | ⚪ *Unverified* | `Silo SDK (gRPC)` | ❓ No |
| [silo-plugin-markers-theintrodb](https://github.com/Silo-Server/silo-plugin-markers-theintrodb) | Silo-Server | First-party Silo marker provider plugin that fetches TV show intro and outro skip markers from TheIntroDB. | 🟢 **Active** | `Silo SDK (gRPC)` | ✅ Yes |
| [silo-plugins-markers-introdb](https://github.com/Silo-Community/silo-plugins-markers-introdb) | Silo-Community | No description provided. | ⚪ *Unverified* | `Silo SDK (gRPC)` | ❓ No |

---

## 🛠️ Utility & UI Integrations

| Plugin / Name | Developer | Description | Status | Compatibility | Verified |
| :--- | :--- | :--- | :--- | :--- | :---: |
| [AI-Native-eCommerce-for-B2B-B2C-Marketplaces-What-It-Actually-Means-for-Your-Business](https://github.com/Diginyze/AI-Native-eCommerce-for-B2B-B2C-Marketplaces-What-It-Actually-Means-for-Your-Business) | Diginyze | There's a real difference between a platform that has AI features and one that's built on AI. A traditional eCommerce platform with AI plugins treats intelligence as an afterthought  a recommendation engine here, a chatbot there, each running in its own silo.  | ⚪ *Unverified* | `Silo SDK (gRPC)` | ❓ No |
| [KevlarSilos](https://github.com/KevlarProps/KevlarSilos) | KevlarProps | item silos mc plugin | ⚪ *Unverified* | `Silo SDK (gRPC)` | ❓ No |
| [Pedrod86-silo-plugin-debrid](https://github.com/Pedrod86/Pedrod86-silo-plugin-debrid) | Pedrod86 | Torbox alldebrid  | ⚪ *Unverified* | `Silo SDK (gRPC)` | ❓ No |
| [PluginSilo](https://github.com/chinask5/PluginSilo) | chinask5 | No description provided. | ⚪ *Unverified* | `Silo SDK (gRPC)` | ❓ No |
| [Q-in-the-Wild](https://github.com/cloudstreet-dev/Q-in-the-Wild) | cloudstreet-dev | kdb+/q is powerful but lives in a silo. This book tears down the walls — integrating Q with Rust, Python, and R, finding the IDE plugins that actually work, and connecting kdb+/q to web frameworks and mainstream tooling. For the Q developer who refuses to be an island. | ⚪ *Unverified* | `Silo SDK (gRPC)` | ❓ No |
| [SR_BiggerSilo](https://github.com/wledfor2/SR_BiggerSilo) | wledfor2 | Slime Rancher Mod for Unity Plugin Manager that increases silo storage size. Adjusts the maximum number of items any in game entity that uses Silo storage components. | ⚪ *Unverified* | `Silo SDK (gRPC)` | ❓ No |
| [Semantic-Silo-Pro-Plugin-Development](https://github.com/bluesky0427/Semantic-Silo-Pro-Plugin-Development) | bluesky0427 | No description provided. | ⚪ *Unverified* | `Silo SDK (gRPC)` | ❓ No |
| [Silo-plugin](https://github.com/BhanuRathore21/Silo-plugin) | BhanuRathore21 | No description provided. | ⚪ *Unverified* | `Silo SDK (gRPC)` | ❓ No |
| [Silo.Plugin.TopPosters](https://github.com/TOP-Posters/Silo.Plugin.TopPosters) | TOP-Posters | TOP Posters artwork provider for Silo media server (prototype) | ⚪ *Unverified* | `Silo SDK (gRPC)` | ❓ No |
| [SubsDump-Silo-Plugin](https://github.com/abidals/SubsDump-Silo-Plugin) | abidals | No description provided. | ⚪ *Unverified* | `Silo SDK (gRPC)` | ❓ No |
| [TSDB-Open-Plugin](https://github.com/quercusweb/TSDB-Open-Plugin) | quercusweb | TSDB plugin for Jellyfin & Silo | ⚪ *Unverified* | `Silo SDK (gRPC)` | ❓ No |
| [apos-silo-plugins](https://github.com/apoapostolov/apos-silo-plugins) | apoapostolov | Apo's Silo plugins monorepo: Trakt watch provider and ComicInfo metadata provider | ⚪ *Unverified* | `Silo SDK (gRPC)` | ❓ No |
| [aura-silo-plugin](https://github.com/xmoosex/aura-silo-plugin) | xmoosex | No description provided. | ⚪ *Unverified* | `Silo SDK (gRPC)` | ❓ No |
| [bea-silo](https://github.com/BeAPI/bea-silo) | BeAPI | Dev oriented plugin to add silo feature (IN DEVELOPMENT) | ⚪ *Unverified* | `Silo SDK (gRPC)` | ❓ No |
| [bloem-community-artifaxx-yamtrack](https://github.com/Bloem-Studios/bloem-community-artifaxx-yamtrack) | Bloem-Studios | Silo watch provider plugin: scrobble playback to a self-hosted Yamtrack instance via its Jellyfin webhook. | ⚪ *Unverified* | `Silo SDK (gRPC)` | ❓ No |
| [bloem-community-ironicbadger-tailscale](https://github.com/Bloem-Studios/bloem-community-ironicbadger-tailscale) | Bloem-Studios | Tailscale plugin for Silo Media Server | ⚪ *Unverified* | `Silo SDK (gRPC)` | ❓ No |
| [book-silo-plugin](https://github.com/izzseezzs/book-silo-plugin) | izzseezzs | No description provided. | ⚪ *Unverified* | `Silo SDK (gRPC)` | ❓ No |
| [clawcor](https://github.com/Synxneuos/clawcor) | Synxneuos | We built clawcor 100% open-source because we believe the future of AI engineering belongs to the open developer community, not closed silos.  We are looking for developers, contributors, and builders to take clawcor to the next level (adding multi-modal terminal vision, local LLM optimizations, and custom agent plugins). | ⚪ *Unverified* | `Silo SDK (gRPC)` | ❓ No |
| [cortex](https://github.com/codexbt/cortex) | codexbt | We built Cortex 100% open-source because we believe the future of AI engineering belongs to the open developer community, not closed silos.  We are looking for developers, contributors, and builders to take Cortex to the next level (adding multi-modal terminal vision, local LLM optimizations, and custom agent plugins). | ⚪ *Unverified* | `Silo SDK (gRPC)` | ❓ No |
| [crowquillx-silo-plugins](https://github.com/crowquillx/crowquillx-silo-plugins) | crowquillx | Unofficial Silo plugin catalog maintained by crowquillx | ⚪ *Unverified* | `Silo SDK (gRPC)` | ❓ No |
| [cumulocity-silo-capacity-widget-plugin](https://github.com/Cumulocity-IoT/cumulocity-silo-capacity-widget-plugin) | Cumulocity-IoT | The Silo Capacity Widget displays a configurable silo capacity graphic with fill levels, foreground image, background image and thresholds. Created by Global Presales. | ⚪ *Unverified* | `Silo SDK (gRPC)` | ❓ No |
| [dtg-claude-plugins](https://github.com/daikitigogo/dtg-claude-plugins) | daikitigogo | Claude Code plugin marketplace: runnel (task orchestrator) and silo (atomic knowledge skills) | ⚪ *Unverified* | `Silo SDK (gRPC)` | ❓ No |
| [flickrsilo](https://github.com/habari/flickrsilo) | habari | Core Plugin Flickr Silo | ⚪ *Unverified* | `Silo SDK (gRPC)` | ❓ No |
| [habaribox](https://github.com/habari-extras/habaribox) | habari-extras | PLUGIN: This plugin allows posts to be synced with Dropbox, providing an easy way to edit them anywhere. It also creates a media silo for Dropbox. | ⚪ *Unverified* | `Silo SDK (gRPC)` | ❓ No |
| [klos-plugin-tailscale](https://github.com/Joloxx9/klos-plugin-tailscale) | Joloxx9 | Kłos: Tailscale plugin for Kłos Media Server (fork of Silo-Community/silo-plugin-tailscale) | ⚪ *Unverified* | `Silo SDK (gRPC)` | ❓ No |
| [klos-plugin-watchprovider-floppy](https://github.com/Joloxx9/klos-plugin-watchprovider-floppy) | Joloxx9 | Kłos: Floppy watch-provider plugin for Kłos (fork of Silo-Server/silo-plugin-watchprovider-floppy) | ⚪ *Unverified* | `Silo SDK (gRPC)` | ❓ No |
| [klos-plugin-watchprovider-mdblist](https://github.com/Joloxx9/klos-plugin-watchprovider-mdblist) | Joloxx9 | Kłos: MDBList watch-provider plugin for Kłos (fork of Silo-Server/silo-plugin-watchprovider-mdblist) | ⚪ *Unverified* | `Silo SDK (gRPC)` | ❓ No |
| [klos-plugin-watchprovider-scrob](https://github.com/Joloxx9/klos-plugin-watchprovider-scrob) | Joloxx9 | Kłos: Scrob watch-provider plugin for Kłos (fork of Silo-Community/silo-plugin-watchprovider-scrob) | ⚪ *Unverified* | `Silo SDK (gRPC)` | ❓ No |
| [klos-plugin-watchprovider-simkl](https://github.com/Joloxx9/klos-plugin-watchprovider-simkl) | Joloxx9 | Kłos: Simkl watch-provider plugin for Kłos (fork of Silo-Server/silo-plugin-watchprovider-simkl) | ⚪ *Unverified* | `Silo SDK (gRPC)` | ❓ No |
| [memberra-silo-plugin](https://github.com/MrSynthetic/memberra-silo-plugin) | MrSynthetic | Official Memberra integration plugin for Silo | ⚪ *Unverified* | `Silo SDK (gRPC)` | ❓ No |
| [nexus-silo-plugin](https://github.com/spaceabovethetrees/nexus-silo-plugin) | spaceabovethetrees | Nexus - Silo Plugin - Sync & Automate for Silo Server - A community plugin for Silo Server that synchronizes your private, unlisted, and public MDBList lists directly into dedicated Silo collections — automatically, accurately, and without ever touching unrelated collections. | ⚪ *Unverified* | `Silo SDK (gRPC)` | ❓ No |
| [peertube-plugin-siloytube-navigation](https://github.com/TRIALTA/peertube-plugin-siloytube-navigation) | TRIALTA | PeerTube plugin to hide the navigation for several usergroups | ⚪ *Unverified* | `Silo SDK (gRPC)` | ❓ No |
| [photozousilo](https://github.com/habari-extras/photozousilo) | habari-extras | PLUGIN: Photozou silo (<a href="http://photozou.jp/">http://photozou.jp</a>) | ⚪ *Unverified* | `Silo SDK (gRPC)` | ❓ No |
| [picasasilo](https://github.com/habari-extras/picasasilo) | habari-extras | PLUGIN: Picasa Silo plugin | ⚪ *Unverified* | `Silo SDK (gRPC)` | ❓ No |
| [plugins](https://github.com/silo-systems/plugins) | silo-systems | Plugins that connect Claude Code and Codex to Silo Systems apps for Mac, starting with document search in Silo Vault. | ⚪ *Unverified* | `Silo SDK (gRPC)` | ❓ No |
| [scholion](https://github.com/CrossRead/scholion) | CrossRead | Your genome, labs, prescriptions and wearables sit in silos that never compare notes, so contradictions go unnoticed. This reads them against each other, with the source behind every answer — one local engine behind a web UI, a CLI, a Claude skill, and an Ouroboros plugin. | ⚪ *Unverified* | `Silo SDK (gRPC)` | ❓ No |
| [shokolo](https://github.com/Ari-03-inc/shokolo) | Ari-03-inc | Silo Shoko Plugin | ⚪ *Unverified* | `Silo SDK (gRPC)` | ❓ No |
| [silo-anilist-sync](https://github.com/crowquillx/silo-anilist-sync) | crowquillx | Silo Server plugin that syncs watched anime progress to AniList | ⚪ *Unverified* | `Silo SDK (gRPC)` | ❓ No |
| [silo-aura-plugin](https://github.com/Artic0din/silo-aura-plugin) | Artic0din | Aura artwork for the Silo image picker | ⚪ *Unverified* | `Silo SDK (gRPC)` | ❓ No |
| [silo-auto-translate](https://github.com/randrini/silo-auto-translate) | randrini | Silo plugin: auto extract+translate subtitles (FR) from rating webhooks via SubExtractor | ⚪ *Unverified* | `Silo SDK (gRPC)` | ❓ No |
| [silo-comic-pages](https://github.com/crowquillx/silo-comic-pages) | crowquillx | Silo plugin that extracts and caches CBR/CBZ comic pages for Aidoku | ⚪ *Unverified* | `Silo SDK (gRPC)` | ❓ No |
| [silo-curator-plugin](https://github.com/josepilar/silo-curator-plugin) | josepilar | WIP · Silo plugin for AI-assisted movie collections. Untested with real libraries and live AI providers. | ⚪ *Unverified* | `Silo SDK (gRPC)` | ❓ No |
| [silo-kometa-sync](https://github.com/BEisem/silo-kometa-sync) | BEisem | Silo plugin that mirrors Kometa posters and Plex collections into Silo | ⚪ *Unverified* | `Silo SDK (gRPC)` | ❓ No |
| [silo-plex-artwork-sync](https://github.com/BEisem/silo-plex-artwork-sync) | BEisem | Silo plugin that keeps Silo’s posters and collections matching Plex (works great with Kometa) | ⚪ *Unverified* | `Silo SDK (gRPC)` | ❓ No |
| [silo-plex-sign-in](https://github.com/buzzromain/silo-plex-sign-in) | buzzromain | Community Plex Sign-In plugin for Silo | ⚪ *Unverified* | `Silo SDK (gRPC)` | ❓ No |
| [silo-plugin-adult](https://github.com/RXWatcher/silo-plugin-adult) | RXWatcher | Continuum metadata plugin for adult content (ThePornDB, Stash) | ⚪ *Unverified* | `Silo SDK (gRPC)` | ❓ No |
| [silo-plugin-ai](https://github.com/Pedrod86/silo-plugin-ai) | Pedrod86 | Silo Claude ai  | ⚪ *Unverified* | `Silo SDK (gRPC)` | ❓ No |
| [silo-plugin-aiostreams](https://github.com/drondeseries/silo-plugin-aiostreams) | drondeseries | AIOStreams provider for Silo with stable .strm playback-time resolution, caching, and stream failover | ⚪ *Unverified* | `Silo SDK (gRPC)` | ❓ No |
| [silo-plugin-app-links](https://github.com/theramindex/silo-plugin-app-links) | theramindex | Generates native deep links and launcher shortcuts for external clients from the Silo dashboard. | 🟢 **Active** | `Silo SDK (gRPC)` | ✅ Yes |
| [silo-plugin-audio-musicbrainz](https://github.com/neilmc78/silo-plugin-audio-musicbrainz) | neilmc78 | No description provided. | ⚪ *Unverified* | `Silo SDK (gRPC)` | ❓ No |
| [silo-plugin-betterposters](https://github.com/Panda260/silo-plugin-betterposters) | Panda260 | Styled btttr.cc posters for Silo | ⚪ *Unverified* | `Silo SDK (gRPC)` | ❓ No |
| [silo-plugin-booklookup](https://github.com/Pedrod86/silo-plugin-booklookup) | Pedrod86 | silo-plugin-booklookup | ⚪ *Unverified* | `Silo SDK (gRPC)` | ❓ No |
| [silo-plugin-boxset-collections](https://github.com/neilmc78/silo-plugin-boxset-collections) | neilmc78 | Automatically creates box sets as collections | ⚪ *Unverified* | `Silo SDK (gRPC)` | ❓ No |
| [silo-plugin-cast-lens](https://github.com/theskillwithin/silo-plugin-cast-lens) | theskillwithin | Silo media server plugin: pause in the web player to see which actors are on screen, with bios and their other titles. | ⚪ *Unverified* | `Silo SDK (gRPC)` | ❓ No |
| [silo-plugin-common](https://github.com/poweredbyporkers/silo-plugin-common) | poweredbyporkers | No description provided. | ⚪ *Unverified* | `Silo SDK (gRPC)` | ❓ No |
| [silo-plugin-duplicata-versions](https://github.com/deejayexe/silo-plugin-duplicata-versions) | deejayexe | No description provided. | ⚪ *Unverified* | `Silo SDK (gRPC)` | ❓ No |
| [silo-plugin-duplicate-review](https://github.com/deejayexe/silo-plugin-duplicate-review) | deejayexe | No description provided. | ⚪ *Unverified* | `Silo SDK (gRPC)` | ❓ No |
| [silo-plugin-fanart](https://github.com/Joloxx9/silo-plugin-fanart) | Joloxx9 | No description provided. | ⚪ *Unverified* | `Silo SDK (gRPC)` | ❓ No |
| [silo-plugin-fankai](https://github.com/Brainwasher06/silo-plugin-fankai) | Brainwasher06 | Métadonnées FanKai pour Silo · FanKai metadata for Silo | ⚪ *Unverified* | `Silo SDK (gRPC)` | ❓ No |
| [silo-plugin-hdhomerun](https://github.com/theramindex/silo-plugin-hdhomerun) | theramindex | Multi-endpoint HDHomeRun Live TV plugin for the Ramindex Silo fork. | ⚪ *Unverified* | `Silo SDK (gRPC)` | ❓ No |
| [silo-plugin-legendasdivx](https://github.com/SomeoneLis/silo-plugin-legendasdivx) | SomeoneLis | No description provided. | ⚪ *Unverified* | `Silo SDK (gRPC)` | ❓ No |
| [silo-plugin-letterboxd](https://github.com/bulderi/silo-plugin-letterboxd) | bulderi | Silo watch sync plugin: sync a Letterboxd watchlist with Silo (movies only) | ⚪ *Unverified* | `Silo SDK (gRPC)` | ❓ No |
| [silo-plugin-link-previews](https://github.com/Pasithea0/silo-plugin-link-previews) | Pasithea0 | Rich link previews for Silo items shared outside Silo | ⚪ *Unverified* | `Silo SDK (gRPC)` | ❓ No |
| [silo-plugin-local-artwork](https://github.com/theramindex/silo-plugin-local-artwork) | theramindex | No description provided. | ⚪ *Unverified* | `Silo SDK (gRPC)` | ❓ No |
| [silo-plugin-mdblist-nexus](https://github.com/spaceabovethetrees/silo-plugin-mdblist-nexus) | spaceabovethetrees | A community plugin for Silo Server that synchronizes your private, unlisted, and public MDBList lists directly into dedicated Silo collections — automatically, accurately, and without ever touching unrelated collections. | ⚪ *Unverified* | `Silo SDK (gRPC)` | ❓ No |
| [silo-plugin-mdblist-sync](https://github.com/spaceabovethetrees/silo-plugin-mdblist-sync) | spaceabovethetrees | No description provided. | ⚪ *Unverified* | `Silo SDK (gRPC)` | ❓ No |
| [silo-plugin-mediux](https://github.com/Pukabyte/silo-plugin-mediux) | Pukabyte | Native Mediux artwork provider for Silo with ordered creator priorities and independent season and title-card consistency | ⚪ *Unverified* | `Silo SDK (gRPC)` | ❓ No |
| [silo-plugin-metadb](https://github.com/RXWatcher/silo-plugin-metadb) | RXWatcher | First-party Silo metadata provider plugin backed by MetaDB. | ⚪ *Unverified* | `Silo SDK (gRPC)` | ❓ No |
| [silo-plugin-miru](https://github.com/hononeko/silo-plugin-miru) | hononeko | Optional Silo companion plugin for Miru: bidirectional issue tracking and real-time event push | ⚪ *Unverified* | `Silo SDK (gRPC)` | ❓ No |
| [silo-plugin-netbird](https://github.com/Panda260/silo-plugin-netbird) | Panda260 | NetBird network access for Silo: reach your server over NetBird without exposing it to the internet | ⚪ *Unverified* | `Silo SDK (gRPC)` | ❓ No |
| [silo-plugin-nuvio-badges](https://github.com/LukeSkywalker68/silo-plugin-nuvio-badges) | LukeSkywalker68 | No description provided. | ⚪ *Unverified* | `Silo SDK (gRPC)` | ❓ No |
| [silo-plugin-playback-reporting](https://github.com/Brady3035/silo-plugin-playback-reporting) | Brady3035 | No description provided. | ⚪ *Unverified* | `Silo SDK (gRPC)` | ❓ No |
| [silo-plugin-public-catalog](https://github.com/RXWatcher/silo-plugin-public-catalog) | RXWatcher | No description provided. | ⚪ *Unverified* | `Silo SDK (gRPC)` | ❓ No |
| [silo-plugin-punchplay](https://github.com/PunchPlay/silo-plugin-punchplay) | PunchPlay | PunchPlay sync plugin for Silo: two-way watch history, ratings, Watchlist, favourites and dropped shows, plus live scrobbling. | ⚪ *Unverified* | `Silo SDK (gRPC)` | ❓ No |
| [silo-plugin-romm](https://github.com/theramindex/silo-plugin-romm) | theramindex | No description provided. | ⚪ *Unverified* | `Silo SDK (gRPC)` | ❓ No |
| [silo-plugin-sdk](https://github.com/Silo-Server/silo-plugin-sdk) | Silo-Server | Public Go SDK and protobuf contracts for building Silo plugins. | ⚪ *Unverified* | `Silo SDK (gRPC)` | ❓ No |
| [silo-plugin-shoko](https://github.com/Baine/silo-plugin-shoko) | Baine | Silo plugin that syncs watched state, progress and playback with a Shoko Server library | ⚪ *Unverified* | `Silo SDK (gRPC)` | ❓ No |
| [silo-plugin-siloignore-manager](https://github.com/NightBreedLabs/silo-plugin-siloignore-manager) | NightBreedLabs | Silo plugin that maintains .siloignore files for unsupported folders on shared Emby, Jellyfin, and Plex libraries. | ⚪ *Unverified* | `Silo SDK (gRPC)` | ❓ No |
| [silo-plugin-snug](https://github.com/mathieuletyrant/silo-plugin-snug) | mathieuletyrant | No description provided. | ⚪ *Unverified* | `Silo SDK (gRPC)` | ❓ No |
| [silo-plugin-support](https://github.com/RXWatcher/silo-plugin-support) | RXWatcher | Ticketing and utility integration shell providing speedtests, knowledgebase access, and support tickets in-app. | 🟢 **Active** | `Silo / Continuum` | ⚠️ Downstream |
| [silo-plugin-suricata](https://github.com/deejayexe/silo-plugin-suricata) | deejayexe | No description provided. | ⚪ *Unverified* | `Silo SDK (gRPC)` | ❓ No |
| [silo-plugin-tailscale](https://github.com/ironicbadger/silo-plugin-tailscale) | ironicbadger | Tailscale plugin for Silo Media Server | ⚪ *Unverified* | `Silo SDK (gRPC)` | ❓ No |
| [silo-plugin-thememaker](https://github.com/Oratorian/silo-plugin-thememaker) | Oratorian | Silo plugin that creates theme music from existing episode intro markers. | ⚪ *Unverified* | `Silo SDK (gRPC)` | ❓ No |
| [silo-plugin-tiny-subtitles](https://github.com/Pasithea0/silo-plugin-tiny-subtitles) | Pasithea0 | Silo plugin that generates subtitles on your own hardware: on-device speech recognition, then Desert Ant Align for word-accurate timings. | ⚪ *Unverified* | `Silo SDK (gRPC)` | ❓ No |
| [silo-plugin-upgrade-guard](https://github.com/Panda260/silo-plugin-upgrade-guard) | Panda260 | Silo plugin that holds back Radarr and Sonarr upgrades while someone is watching the file they would replace | ⚪ *Unverified* | `Silo SDK (gRPC)` | ❓ No |
| [silo-plugin-watchprovider-bingers](https://github.com/TOomaAh/silo-plugin-watchprovider-bingers) | TOomaAh | No description provided. | ⚪ *Unverified* | `Silo SDK (gRPC)` | ❓ No |
| [silo-plugin-watchprovider-floppy](https://github.com/Silo-Server/silo-plugin-watchprovider-floppy) | Silo-Server | Floppy watch-provider plugin for Silo | ⚪ *Unverified* | `Silo SDK (gRPC)` | ❓ No |
| [silo-plugin-watchprovider-mdblist](https://github.com/Silo-Server/silo-plugin-watchprovider-mdblist) | Silo-Server | MDBList watch-provider plugin for Silo | ⚪ *Unverified* | `Silo SDK (gRPC)` | ❓ No |
| [silo-plugin-watchprovider-medialore](https://github.com/xinput/silo-plugin-watchprovider-medialore) | xinput | Silo watch-provider plugin that scrobbles playback to a self-hosted Medialore instance. | ⚪ *Unverified* | `Silo SDK (gRPC)` | ❓ No |
| [silo-plugin-watchprovider-scrob](https://github.com/foux/silo-plugin-watchprovider-scrob) | foux | Silo watch-provider plugin that syncs watch history, progress, ratings and live playback with a self-hosted Scrob instance. | ⚪ *Unverified* | `Silo SDK (gRPC)` | ❓ No |
| [silo-plugin-watchprovider-scrob-local](https://github.com/Joloxx9/silo-plugin-watchprovider-scrob-local) | Joloxx9 | Local build of the Scrob watch provider, tracking stock upstream Silo (plugin SDK v0.24.0) | ⚪ *Unverified* | `Silo SDK (gRPC)` | ❓ No |
| [silo-plugin-watchprovider-simkl](https://github.com/Silo-Server/silo-plugin-watchprovider-simkl) | Silo-Server | Simkl watch-provider plugin for Silo | ⚪ *Unverified* | `Silo SDK (gRPC)` | ❓ No |
| [silo-plugin-watchprovider-trakt](https://github.com/Silo-Server/silo-plugin-watchprovider-trakt) | Silo-Server | Trakt watch-provider plugin for Silo | ⚪ *Unverified* | `Silo SDK (gRPC)` | ❓ No |
| [silo-plugin-watchprovider-watchlo](https://github.com/sahara101/silo-plugin-watchprovider-watchlo) | sahara101 | Silo watch-provider plugin for Watchlo: two-way watch history, watchlist, ratings and resume progress | ⚪ *Unverified* | `Silo SDK (gRPC)` | ❓ No |
| [silo-plugin-wisp](https://github.com/dreulavelle/silo-plugin-wisp) | dreulavelle | Thin Silo request_router.v1 plugin that delegates fulfillment to a Wisp server | ⚪ *Unverified* | `Silo SDK (gRPC)` | ❓ No |
| [silo-plugin-xtream](https://github.com/Pedrod86/silo-plugin-xtream) | Pedrod86 | Xtream or m3u for silo  | ⚪ *Unverified* | `Silo SDK (gRPC)` | ❓ No |
| [silo-plugin-yamtrack](https://github.com/artifaxx/silo-plugin-yamtrack) | artifaxx | Silo watch provider plugin: scrobble playback to a self-hosted Yamtrack instance via its Jellyfin webhook. | ⚪ *Unverified* | `Silo SDK (gRPC)` | ❓ No |
| [silo-plugins](https://github.com/theramindex/silo-plugins) | theramindex | No description provided. | ⚪ *Unverified* | `Silo SDK (gRPC)` | ❓ No |
| [silo-plugins-catalog](https://github.com/Neoo-Blue/silo-plugins-catalog) | Neoo-Blue | No description provided. | ⚪ *Unverified* | `Silo SDK (gRPC)` | ❓ No |
| [silo-plugins-freebsd](https://github.com/mvanbaak/silo-plugins-freebsd) | mvanbaak | No description provided. | ⚪ *Unverified* | `Silo SDK (gRPC)` | ❓ No |
| [silo-prerolls](https://github.com/apoapostolov/silo-prerolls) | apoapostolov | Silo plugin: cinema-mode pre-roll videos before movies and TV episodes | ⚪ *Unverified* | `Silo SDK (gRPC)` | ❓ No |
| [silo-seasonal-lists](https://github.com/outragedpeanut/silo-seasonal-lists) | outragedpeanut | Seasonal episode lists for use with the Silo Seasonal Episodes plugin | ⚪ *Unverified* | `Silo SDK (gRPC)` | ❓ No |
| [silo-shoko-plugin](https://github.com/crowquillx/silo-shoko-plugin) | crowquillx | Shoko-backed virtual filesystem and metadata plugin for Silo Server | ⚪ *Unverified* | `Silo SDK (gRPC)` | ❓ No |
| [silo-sonar-plugin](https://github.com/christian-willman/silo-sonar-plugin) | christian-willman | Silo identifies and helps remediate knowledge siloing in codebases shared across small- and medium-sized teams. | ⚪ *Unverified* | `Silo SDK (gRPC)` | ❓ No |
| [silo-whmcs-module](https://github.com/RXWatcher/silo-whmcs-module) | RXWatcher | WHMCS billing provisioner module to automate creating and managing Silo Server user accounts and server instances. | 🟢 **Active** | `WHMCS Integration` | ✅ Yes |
| [silogica-claude-plugin](https://github.com/silogica-ai/silogica-claude-plugin) | silogica-ai | Plugin do Silógica para o Claude: conecta o ERP pelo MCP | ⚪ *Unverified* | `Silo SDK (gRPC)` | ❓ No |
| [silon-plugins](https://github.com/KUWAITNET/silon-plugins) | KUWAITNET | Silon Install agent plugin for Codex, ChatGPT, and Claude | ⚪ *Unverified* | `Silo SDK (gRPC)` | ❓ No |
| [silopdf-plugin](https://github.com/SiloTools/silopdf-plugin) | SiloTools | 100% offline local PDF toolkit for Google Antigravity — inspect, strip hidden metadata, merge, split, rotate, watermark, and optimize PDFs locally. | ⚪ *Unverified* | `Silo SDK (gRPC)` | ❓ No |
| [silotek-plugin-marketplace](https://github.com/JOCOIN94/silotek-plugin-marketplace) | JOCOIN94 | Internal Claude Code plugin marketplace for Silotek workflows. | ⚪ *Unverified* | `Silo SDK (gRPC)` | ❓ No |
| [smugmug-silo](https://github.com/lildude/smugmug-silo) | lildude | The SmugMug Media Silo plugin implements a Habari silo to access your SmugMug photos making it easy to include images in posts and pages and also upload images directly to SmugMug. | ⚪ *Unverified* | `Silo SDK (gRPC)` | ❓ No |
| [spark-plugins](https://github.com/Joloxx9/spark-plugins) | Joloxx9 | Spark plugin catalog: Silo's maintained plugins plus Spark's own | ⚪ *Unverified* | `Silo SDK (gRPC)` | ❓ No |
| [spiritual-calculators](https://github.com/fahimafrit/spiritual-calculators) | fahimafrit | WordPress-based platform for Destiny Matrix, Numerology, and Astrology calculators — custom PHP plugin architecture, SEO content silos, and AI-powered interpretation engine. | ⚪ *Unverified* | `Silo SDK (gRPC)` | ❓ No |
| [twittersilo](https://github.com/habari-extras/twittersilo) | habari-extras | PLUGIN: Simple Twitter Silo | ⚪ *Unverified* | `Silo SDK (gRPC)` | ❓ No |
| [unfiltered-audio-silo](https://github.com/mooncommitsky/unfiltered-audio-silo) | mooncommitsky | For sound designers and musicians, Unfiltered Audio Silo is the Windows plugin that turns audio into granular textures and spatialized atmospheres for scoring and sound work. | ⚪ *Unverified* | `Silo SDK (gRPC)` | ❓ No |
| [unraid-streamviewer](https://github.com/Lazaros-Chalkidis/unraid-streamviewer) | Lazaros-Chalkidis | Media stream monitor plugin for Unraid. Dashboard widget for Plex, Jellyfin, Emby, Tofa and Silo servers. | ⚪ *Unverified* | `Silo SDK (gRPC)` | ❓ No |
| [vio-plugins](https://github.com/gurgles-1/vio-plugins) | gurgles-1 | Evan's personal Vio/Silo plugin collection — one catalog for all his plugins | ⚪ *Unverified* | `Silo SDK (gRPC)` | ❓ No |
| [wetrakr-silo](https://github.com/wetrakr/wetrakr-silo) | wetrakr | WeTrakr plugin for the Silo media server: two-way sync and scrobbling | ⚪ *Unverified* | `Silo SDK (gRPC)` | ❓ No |
| [wp-silo](https://github.com/sharmashivanand/wp-silo) | sharmashivanand | This plugin helps you to establish a well-structured SILO architecture on your WordPress website | ⚪ *Unverified* | `Silo SDK (gRPC)` | ❓ No |

---

## 📱 Third-Party Client Compatibility

Silo Server implements a **Jellyfin-compatible API**, enabling immediate out-of-the-box compatibility with existing Jellyfin ecosystem players. This eliminates the need to wait for custom native clients on some platforms.

| Client Name | Platform | Type | Notes |
| :--- | :--- | :--- | :--- |
| [Findroid](https://github.com/jellyfin/findroid) | Android / Android TV | Open Source | Highly responsive native player for Android. Works natively with Silo API. |
| [Infuse](https://firecore.com/infuse) | iOS / tvOS / macOS | Proprietary | High-performance premium media player. Excellent support for direct playing all formats. |
| [Swiftfin](https://github.com/jellyfin/swiftfin) | iOS / tvOS | Open Source | Native Swift client for Apple devices. |
| [Jellyfin Media Player](https://github.com/jellyfin/jellyfin-media-player) | Windows / macOS / Linux | Open Source | Native desktop client supporting direct play and hardware decoding. |
| [Kodi (via JellyCon)](https://github.com/jellyfin/jellycon) | Cross-platform | Addon | Lightweight bridge to stream Silo libraries into Kodi media centers. |

---

## ⚙️ How to Install Plugins

Silo plugins are compiled as standalone Go/gRPC executable binaries. To install a plugin on your Silo Server instance:

1. **Download/Build the Binary:** Obtain the compiled plugin executable matching your server operating system and architecture, or clone the repository and build it locally:
   ```bash
   go build -o my-plugin
   ```
2. **Place in Plugins Directory:** Move the plugin binary to the designated plugin directory on your host (e.g. `./plugins/`).
3. **Update Silo Config:** Register the plugin in your `silo.yaml` (or environment variables) by specifying the path to the executable binary and its configuration parameters:
   ```yaml
   plugins:
     - name: silo-plugin-metadata-sportarr
       path: /usr/local/bin/silo-plugin-metadata-sportarr
       config:
         api_key: "your_sportarr_api_key"
   ```
4. **Restart Silo Server:** Restart the Silo container or system service to spawn the plugin daemon process. Silo will handshake with the plugin over a secure local gRPC channel.

---

## 🤝 Contributing

We welcome submissions of new community plugins! To submit a plugin to this catalog:
1. Read the submission guidelines in [CONTRIBUTING.md](CONTRIBUTING.md).
2. Add a new JSON file to the `data/` directory with the metadata of your plugin.
3. Run the generator script to compile the README:
   ```bash
   python scripts/generate_readme.py
   ```
4. Open a Pull Request.
