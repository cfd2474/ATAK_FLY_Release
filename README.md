# ATAK DJI FLY — releases

ATAK DJI FLY is an Android app that sends the live FPV video and position
from DJI goggles to TAK (ATAK, WinTAK, iTAK). This repository holds the
signed release APKs; the source code is kept elsewhere.

**Download:** see [Releases](../../releases). There are two kinds:
- **The app** (`vX.Y.Z`, e.g. v0.20.1): `AtakDjiFly-vX.Y.Z-release.apk`.
  This is all most pilots need.
- **The ATAK plugin** (`plugin-vX.Y.Z`): optional. One APK per ATAK
  version. Lets the app use the TAK Server certificate that ATAK is already
  enrolled with (**Import from ATAK**), and carries a copy of the app.

**How to use it:** see the [pilot guide](GUIDE.md).

## What it does
- Takes the goggles' video over USB and sends it as MPEG-TS, with the
  aircraft's position and heading embedded as MISB ST 0601 KLV:
  - to **ATAK on the same tablet** through a built-in video server
    (`rtsp://127.0.0.1:8554/live`), no extra software needed;
  - to a **video server** (RTSP, RTSPS or SRT, e.g. MediaMTX) for other TAK
    users, or by **UDP** straight to a viewer;
  - optionally into **ATAK's UAS Tool** on the same tablet.
- Puts the aircraft and your own position on the TAK map, with a view cone,
  and tells TAK users where to watch the video.
- Optional video quality presets (400 kbps to 4 Mbit/s) re-encode the video
  on the tablet for weak networks; "Original" sends the goggles' own video.
- Uses DTED terrain for the aircraft's altitude above sea level.
- Keeps its own **flight log** of each flight on the tablet (position,
  height, speed, battery, flight state and stream events), and records
  **who's flying** in it.
- **Check for Updates** in About This App installs new releases from here
  after checking the checksum and signature.

The app **only listens** to the goggles. It never sends flight commands and
cannot control the aircraft.

## Requirements
- Android 8.0 (API 26) or newer phone or tablet with USB-C.
- DJI Goggles N3 with a DJI Avata 360, or a DJI Avata 2 (position checked from
  one flight). The original DJI Avata's and the DJI Neo's positions
  are sent but **unconfirmed**: don't rely on them. Other DJI goggles and aircraft may work but are untested.
- To share the video beyond your own tablet: a video server such as MediaMTX
  (or UDP to a viewer on your network).
- For the aircraft on the TAK map: a TAK Server.

## Install
1. Download `AtakDjiFly-vX.Y.Z-release.apk` from the latest release.
2. Open it on the device and allow installing from that source when asked.
3. To update, use **About This App › Check for Updates**, or install the newer
   APK over the old one. Settings are kept. Do not uninstall first: that
   deletes your settings, pilot list and flight logs.

Check the download is genuine: every release is signed with the same key.

```
apksigner verify --print-certs AtakDjiFly-vX.Y.Z-release.apk
```

The certificate SHA-256 digest must be
`5a8c5d9d08f708979a0613f930ae3844654c1e17d9a30440e86544090e85fd27`.

## The ATAK plugin (optional)
1. Download the plugin APK for your ATAK version from the latest
   `plugin-vX.Y.Z` release, e.g.
   `ATAK-Plugin-ATAKDJIFly-0.15.1--5.8.0-civ-release.apk` for ATAK 5.8.
2. Install it and load it in **ATAK › Plugins**.
3. In the plugin, install or update the app if it offers to, then pick a
   server and tap **Send**. The app shows what it received and saves nothing
   until you tap **Save server**.

The plugin is built and signed by the TAK Product Center's third-party
pipeline (certificate "TAK Product Center ATAK Untrusted Plugin Release",
SHA-256 digest
`f24a38057275fcecf67be975ab803d12f75dc23581bef69cba9eb03a15bb8c17`). It
loads in the ATAK from the Play Store or tak.gov, not in a developer build
of ATAK. The app's **Check for Updates** updates only the app.

## First use
1. **Video Stream:** the built-in server is on, so ATAK on this tablet can
   play the video straight away. To share it further, enter your video
   server, stream name and login.
2. **TAK Setup:** add your TAK Server (sign in, data package or certificate
   files) and set your call signs.
3. **Terrain (DTED):** import DTED for your area for accurate altitude.
4. **Who's Flying?:** set the pilot.
5. Plug the goggles into the device, accept the USB prompt, tap
   **ENTER FLIGHT** and press **Start**.

The [pilot guide](GUIDE.md) covers each screen, flight logs and
troubleshooting.

## Status
Experimental. Features are marked in each release's notes when they have
not yet been tested on real hardware. Fly by the regulations that apply to
you; this app is not a flight instrument.

## Notice
Not affiliated with, endorsed by or supported by DJI or the TAK Product
Center. DJI, Avata and DJI Goggles are trademarks of SZ DJI Technology Co.,
Ltd. Provided as is, without warranty of any kind.
