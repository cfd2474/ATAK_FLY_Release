# ATAK DJI FLY — releases

ATAK DJI FLY is an Android app that sends the live FPV video and position
from DJI goggles to TAK (ATAK, WinTAK, iTAK). This repository holds the
signed release APKs; the source code is kept elsewhere.

**Download:** see [Releases](../../releases). Each release has the APK and
what changed.

## What it does
- Takes the goggles' video over USB and streams it to a video server
  (RTSP, RTSPS, SRT or UDP, e.g. MediaMTX) as MPEG-TS, with the aircraft's
  position and heading embedded as MISB ST 0601 KLV.
- Puts the aircraft and your own position on the TAK map, with a view cone,
  and advertises the video feed to TAK users.
- Optional video quality presets (400 kbps to 4 Mbit/s) re-encode the video
  on the tablet for weak networks; "Original" sends the goggles' own video.
- Uses DTED terrain for the aircraft's altitude above sea level.

The app **only listens** to the goggles. It never sends flight commands and
cannot control the aircraft.

## Requirements
- Android 8.0 (API 26) or newer phone or tablet with USB-C.
- DJI Goggles N3 with a DJI Avata 360 (other DJI Fly goggles and aircraft
  are untested).
- A video server for the stream, and a TAK Server if you want the aircraft
  and video in TAK.

## Install
1. Download `AtakDjiFly-vX.Y.Z-release.apk` from the latest release.
2. Open it on the device and allow installing from that source when asked.
3. To update, install the newer APK over the old one; settings are kept.
   Do not uninstall first, which deletes your settings.

Check the download is genuine: every release is signed with the same key.

```
apksigner verify --print-certs AtakDjiFly-vX.Y.Z-release.apk
```

The certificate SHA-256 digest must be
`5a8c5d9d08f708979a0613f930ae3844654c1e17d9a30440e86544090e85fd27`.

## First use
1. **Video Stream:** enter your video server, stream name and login.
2. **TAK Setup:** add your TAK Server (TLS with a client certificate or
   enrollment) and set your call signs.
3. **Terrain (DTED):** import DTED for your area for accurate altitude.
4. Plug the goggles into the device, accept the USB prompt, and press
   **Start** on the flight screen.

## Status
Experimental. Features are marked in each release's notes when they have
not yet been tested on real hardware. Fly by the regulations that apply to
you; this app is not a flight instrument.

## Notice
Not affiliated with, endorsed by or supported by DJI or the TAK Product
Center. DJI, Avata and DJI Goggles are trademarks of SZ DJI Technology Co.,
Ltd. Provided as is, without warranty of any kind.
