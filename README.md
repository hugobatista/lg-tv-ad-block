# LG TV Ad Block List 📺

A curated hosts list to block advertisements and tracking domains on LG Smart TVs.
This was tested on webOS version 03.53.45 but should work on other versions as well.

Let me know if you suggest any additional entries through submission of pull requests.


## Overview

This project contains domain lists that disable ads, tracking, recommendations, and unwanted services on LG Smart TVs by redirecting them to `0.0.0.0`.

The lists use the hosts file format (`0.0.0.0 <domain>`), so each line works in any hosts-compatible ad blocker (Pi-hole, AdGuard Home, hosts file, etc.).


## Layers

The blocklists are split into 2 layers. Each layer covers a different risk/reward trade-off:

| Layer | File | What it blocks | Risk |
|---|---|---|---|
| Base | `list` | Ads, tracking, telemetry, recommendations | None |
| Aggressive | `list-store` | Content Store and app update services | May break the LG Content Store |

### Base layer (`list`)

Blocks ad networks, tracking services, and home screen content recommendations. Safe to use on every TV without side effects.

Includes:
- `lgsmartad.com` variants for every country
- `xlgsmartad.com` AWS endpoints for every country
- LG ad servers (`lgads.tv`, `alphonso.tv`, `ads.lgtvcommon.com`)
- LG telemetry (`cdpbeacon`, `rdl`, `wiseconfig`, `lgtviot`, `lgthinq`, ...)
- Content recommendation services with all regional variants (`eic.`, `kic.`, `ruc.`, `aic.`): `homeprv`, `nudge`, `rdl`, `recommend`, `wiseconfig`, `sports`
- Games promotions (Blacknut, NVIDIA GeForce NOW, Utomik)
- Removes rows such as "Popular games" and recommended content on the home screen

### Aggressive layer (`list-store`)

Blocks the Content Store and app update endpoints.

This layer can break:
- The LG Content Store app
- App installs and updates
- App icons and metadata

Enable this layer only if you accept those trade-offs.


## Usage

Add the contents of one or more layer files to your hosts file or ad-blocking solution (Pi-hole, AdGuard, etc.).

If you want maximum blocking, add both files. If you want to keep the Content Store, use only `list`.


### With Pi-hole:

1. Go to **Adlists** in the Pi-hole dashboard
2. Add each layer as a separate blocklist:
   - **URL**: Paste the raw URL to one of the layer files from this repository
   - Or upload the file directly if you're hosting it locally
3. Click **Add** to import the list
4. Scope the list to the TV. Pi-hole applies adlists to every client by default, so create a client group that contains only your TV and assign this adlist to that group. In AdGuard Home, attach the lists to the TV client instead.
5. The changes apply after the list updates

Each layer is an independent adlist, so you can enable or disable them separately from the Pi-hole dashboard.


## Contents

The lists include:
- **General domains** - Common ad networks and tracking services
- **US specific section** - US-region specific ad servers and analytics
- **PT specific section** - Portugal-region specific services
- **Country-specific sections** - `lgsmartad` ad servers for every country

## Note

Always backup your hosts file before making changes. Some entries may affect functionality depending on your TV model and usage. The aggressive layer (`list-store`) intentionally breaks the Content Store.