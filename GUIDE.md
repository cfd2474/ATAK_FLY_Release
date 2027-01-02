# ATAK DJI FLY — pilot guide (v0.21.0)

ATAK DJI FLY sends the live FPV video and the aircraft's position from DJI
goggles to TAK. You plug the goggles into an Android phone or tablet with a
USB-C cable. The app reads the video and telemetry the goggles already have
and passes them on. It **only listens**: it never sends flight commands and
cannot control the aircraft.

> **Status: experimental.** Tested with DJI Goggles N3 and a DJI Avata 360.
> The DJI Avata 2's position has been checked from one flight log.
> The original DJI Avata's and the DJI Neo's positions are sent but
> **unconfirmed**: don't rely on them.
> Release notes say which features haven't been tried on real hardware yet.
> Fly by the rules that apply to you. This app is not a flight instrument.

## Contents
1. [What you need](#1-what-you-need)
2. [Install and update](#2-install-and-update)
3. [The home screen](#3-the-home-screen)
4. [Set up the video](#4-set-up-the-video)
5. [Set up TAK](#5-set-up-tak)
6. [Terrain (DTED)](#6-terrain-dted)
7. [Who's Flying?](#7-whos-flying)
8. [Fly](#8-fly)
9. [Flight logs](#9-flight-logs)
10. [Stream Log and troubleshooting](#10-stream-log-and-troubleshooting)
11. [Privacy and security](#11-privacy-and-security)

## 1. What you need
- An Android phone or tablet with USB-C, Android 8.0 or newer.
- DJI Goggles N3 with a DJI Avata 360, or a DJI Avata 2 (position checked from
  one flight). Other DJI goggles and aircraft may work but are untested. The original DJI Avata with
  DJI Goggles 2 has shown video on the ground. Its position is sent but
  **unconfirmed**, and TAK may show its battery as 0% because the app can't
  read it. The DJI Neo (flown with goggles) hasn't been tried at all: its
  position is also sent **unconfirmed**, and its battery level may be wrong.
- A USB-C cable from the goggles to the phone or tablet.
- Where the video goes. Pick one:
  - **ATAK on the same tablet:** nothing else needed, because the app has a
    built-in video server.
  - **Other TAK users:** a video server such as MediaMTX that both you and
    they can reach, or UDP straight to a viewer on your network.
- For the aircraft on the TAK map: a TAK Server (TLS with a certificate, or
  sign-in enrollment).

## 2. Install and update
1. Download `AtakDjiFly-vX.Y.Z-release.apk` from the latest
   [release](../../releases).
2. Open it on the device and allow installs from that source when asked.
3. To update, install the newer APK over the old one, or use **About This App
   › Check for Updates** (section 3). Your settings are kept.
   **Don't uninstall first:** that deletes your settings, saved servers,
   pilot list and flight logs.

Check that the download is genuine. Every release is signed with the same
key, and the certificate's SHA-256 digest must be
`5a8c5d9d08f708979a0613f930ae3844654c1e17d9a30440e86544090e85fd27`:

```
apksigner verify --print-certs AtakDjiFly-vX.Y.Z-release.apk
```

**The ATAK DJI Fly plugin** is a second, optional download with its own
release. You only need it for **Import from ATAK** and **Let ATAK share my
position** (section 5).
1. Pick the APK for your ATAK version, for example
   `ATAK-Plugin-ATAKDJIFly-0.15.1--5.8.0-civ-release.apk` for ATAK 5.8.
   ATAK's version is in ATAK › Settings › About.
2. Install it, then load it in **ATAK › Plugins**.
3. The plugin carries this app. If the app isn't installed, or is older than
   the plugin's copy, the plugin offers to install or update it.

The plugin is built and signed by the TAK Product Center's third-party
pipeline. It loads in the ATAK from the Play Store or tak.gov, not in a
developer build of ATAK.

## 3. The home screen
On the left you see the TAK status, **About This App**, **Quit**, and six
tiles:

| Tile | What it's for |
|---|---|
| **Video Stream** | Where the video goes and at what quality (section 4) |
| **TAK Setup** | TAK Servers, call signs, the view cone (section 5) |
| **Terrain (DTED)** | Ground height data for the aircraft's altitude (section 6) |
| **Stream Log** | What the stream is doing, for troubleshooting (section 10) |
| **Who's Flying?** | The pilot flying now (section 7) |
| **Flight Logs** | The app's own log of each flight (section 9) |

On the right, the **Enter Flight** card shows the goggles, the connected
aircraft's model ("Not connected" when there is none), battery, satellites, height
and whether the position (KLV) is being sent. Tap **ENTER FLIGHT** to open the flight screen.

When a newer version is out, the **About This App** button turns amber and says
**Update Available**. Tap it to see what's new and install it, or choose
**Later**.

**About This App › Check for Updates** looks for a newer release right away. It shows
what's new and downloads only when you say so. Before Android's installer
asks you to confirm, the app checks the download's checksum, that it is the
same app, and that it is signed with the same key. Updating isn't allowed
while the stream is running, because installing closes the app. Stop the
stream after landing, then update.

**Quit** stops the stream and the TAK connection and closes the app.

## 4. Set up the video
Open **Video Stream**. The stream is a copy of the goggles' screen, so the
on-screen flight data and any goggles menu you open are sent too.

**Destination.** Choose the protocol, then the server, the port and a stream
name, for example your call sign. The app shows the resulting **Stream URL**.

| Protocol | Use it for |
|---|---|
| RTSP | Push to a video server such as MediaMTX (default port 8554). Tick **RTSP over TCP** if UDP is blocked |
| RTSPS | RTSP encrypted with TLS (default port 8322) |
| SRT | Push to MediaMTX over a lossy link (default port 8890); an optional passphrase encrypts it |
| UDP | Straight to a viewer's address, unicast or multicast (default port 49000). No server, no encryption |

**Login.** Enter the user name and password your video server expects for
publishing. The password is stored encrypted on the tablet and is never sent
to TAK. **Forget password** removes it.

**Video quality.**
- **Original** sends the goggles' own video, about 9 Mbit/s on the ground and
  17–20 Mbit/s in the air. That's fine on Wi-Fi or a LAN.
- A bitrate from 400 to 4000 kbps re-encodes the video on the tablet for weak
  or mobile networks. If the tablet can't encode, the app falls back to
  Original and says so in the Stream Log.

**Aircraft call sign** names the aircraft in the KLV and in TAK. TAK Setup
uses the same name.

**Video on my marker (indoors / weak GPS)** (off by default). For flying
indoors, or where the aircraft's GPS can't be trusted. While it's on:
- No KLV and no aircraft marker are sent. Your flight log still records.
- Your own marker carries the video link while you stream. In ATAK, tap your
  marker and then the video button. The link is removed when you stop.
- With no new GPS fix, your marker stays at your last known position, and its
  remarks say how old that position is. Go outside for a fix first if the
  tablet has none.
- You need a stream URL, a TAK connection, and location access for this app.
  The built-in video server isn't enough, because other people can't open it.
- If **Let ATAK share my position** is on, you appear twice while streaming.
  The video is on the marker this app sends.

Turn it off again before you fly outdoors.

**On this tablet.**
- **Built-in video server** (on by default). While you stream, ATAK on this
  tablet can play `rtsp://127.0.0.1:8554/live`, with the KLV. Only apps on
  this tablet can connect. Leave the server host empty to stream to this
  tablet only.
- **ATAK UAS Tool video** (off by default). Shows the video in ATAK's UAS Tool
  on this tablet when UAS Tool asks for it. While it's on, any app on the
  tablet could ask for the video.

Press **Save**.

## 5. Set up TAK
Open **TAK Setup**.

**Add a server** in one of four ways:
- **Sign in (enroll for a certificate):** the server's address and your TAK
  user name and password. The app gets a client certificate from the
  server's enrollment port.
- **Import data package (.zip):** a connection package from your TAK admin.
- **Certificate files (.p12):** choose the client certificate and trust store
  by hand.
- **Import from ATAK:** use the server and certificate that ATAK on this
  device is already enrolled with. Android doesn't let one app read another
  app's certificates, so this needs the **ATAK DJI Fly plugin** loaded in
  ATAK. It is a separate download (section 2).
  1. In the plugin, pick the server and tap **Send**.
  2. This app opens a check screen. It shows the server, the certificate's
     name and expiry date, and which ATAK sent it.
  3. Tap **Save server**. Nothing is saved until you do.

  Approving that ATAK lets later certificate updates for the same server save
  without asking. A new server always asks.
  **TAK Setup › Import from ATAK › Forget approved ATAK** withdraws the approval.

**"Server certificate does not name …".** Your trust store accepts the server,
but its certificate doesn't list the address you connect to. Many TAK Servers
only list `takserver`. The app sends nothing and waits for you:
1. On the server's card, tap **Check certificate**.
2. Compare the SHA-256 with the one your TAK administrator gives you.
3. Tap **Trust this certificate** only if they match.

The approval is for that exact certificate, server and address. The app asks
again when the certificate changes, for example when it is renewed. To take it
back, tap **Approved certificate › Stop trusting** on the card.

**Call signs.** *Operator callsign* is you; your own position is sent if you
allow location access. *Aircraft callsign* is the drone on the map.

**Let ATAK share my position** (off by default). If ATAK on this tablet
already puts you on the map, turn this on so you don't appear twice. It needs
the ATAK DJI Fly plugin 0.15.0 or newer loaded in ATAK. While ATAK is sharing
its location on every server this app is connected to, this app stops sending
your position and links the aircraft to your ATAK marker. The line under the
switch says who is sending your position now. If ATAK closes, stops sharing
its location, or isn't on one of this app's servers, this app sends your
position again, within about a minute at most.

**View cone.** *Cone width (°)* and *Cone length (m)* draw the camera's view
on the map from the aircraft's heading. The default is 30° by 50 m. When the
app knows the aircraft model, a button offers that camera's field of view.
Press it, then **Save**.

**Video link for ATAK (optional).** The app tells TAK users where to watch,
using the stream URL **without** your publishing login. To send a different
link, type it here. Everyone on your TAK channels can see it, so only put in a
login you are happy for all of them to see. **Viewer login for ATAK
(optional)** adds a read-only login to that link.

Changes apply from the next **Start**.

## 6. Terrain (DTED)
The aircraft reports its height above the takeoff point. To give TAK and the
KLV a height above sea level, the app adds the ground height at the home
point, which it takes from DTED terrain data.
- A basic terrain set for the United States is built in.
- Open **Terrain (DTED)** to import DTED for your area. You can also let the
  app download DTED level 0 from tak.gov for places with no terrain, when
  you're online, as ATAK does.
- Without terrain, the app sends the height above takeoff and marks it as
  such.

## 7. Who's Flying?
Open **Who's Flying?** to set the pilot flying now: agency, name and pilot ID
(certificate, badge or call number). The pilot is written into each flight
log.
- **Set pilot** saves the pilot and adds them to the pilot list. **Clear**
  sets nobody.
- Tap a pilot in the list to set them flying. Press and hold to edit or
  remove one.
- **Import CSV…** adds pilots from a file with one pilot a line. The columns
  are Name, Pilot ID and Agency; a first line naming the columns may put them
  in any order. **More… › Export CSV…** saves the list.

The pilot list stays on this tablet. It isn't sent to TAK.

## 8. Fly
1. Turn on the goggles and the aircraft as usual.
2. Plug the goggles' USB-C into the tablet. Android asks which app should open
   the accessory: choose ATAK DJI FLY and allow it.
3. On the flight screen (**ENTER FLIGHT**), press **Start**. The video appears
   full screen. The top bar shows the aircraft, TAK, the stream state, and
   **Stop** and **Quit**.
4. The aircraft and its view cone appear in TAK once the aircraft has a GPS
   fix. Until then the app sends video only.
5. After landing, press **Stop**, or just unplug the goggles.

Good to know:
- The goggles change video mode around takeoff, from about 30 fps on the
  ground to about 50 fps in the air. The stream carries on through it; viewers
  may see a short pause.
- If the video freezes, the flight screen greys it out and says so. Video
  resumes at the next keyframe, within a second or two.
- Only one app at a time can use the goggles' USB link, so DJI Fly can't run
  alongside.
- The app keeps streaming with the screen off (it shows a notification).

## 9. Flight logs
The app keeps its own log of each flight on the tablet.
- A log **starts by itself** when the stream starts and **ends 5 s after** the
  goggles disconnect. **Record now (manual)** records by hand.
- Each log records, 10 times a second by default (5 or 50 if you prefer):
  - the aircraft's position, height (above takeoff and above sea level),
    attitude, heading, speed, course, climb rate, flight state, GPS, home
    point and distance, battery and video link rate;
  - what the stream did: connects, video gaps, mode switches, position to
    TAK on/off, TAK connection changes, pilot changes.
- Logs are plain-text JSON Lines files (one JSON object per line), readable
  by most tools and scripts.

Open **Flight Logs** to:
- turn logging on or off and choose the rate;
- choose **Tablet storage** or **SD card** for new logs;
- see free space and roughly how many hours of logging fit;
- set **Storage rules…**: the most space logs may use (default 4 GB), the
  free space to keep (default 1 GB), an optional age limit, and whether to
  overwrite the oldest logs or stop logging when full;
- **Lock** a log so the storage rules never delete it, **Share** a log (for
  example by email or to a file app), or **Delete** it. Tick several logs for
  bulk actions.

Logs contain the aircraft's exact positions. They stay on the tablet unless
you share them, and uninstalling the app deletes them.

## 10. Stream Log and troubleshooting
**Stream Log** shows the stream's status on the left and what happened,
newest first, on the right. **Copy** and **Share** send both for support.
Passwords are never written to it.

| You see | Try |
|---|---|
| "No goggles found" | Check the cable and that the goggles are on, then unplug and replug. Android must ask to open ATAK DJI FLY |
| "No USB permission" | Press Start again and allow it. If the prompt doesn't come back, force-stop the app and replug |
| "Waiting for goggles video…" | Make sure the goggles show the camera view. Some goggles show a placeholder card for a few minutes before camera video |
| "Streaming, but the goggles send a placeholder card" | As above: wait for the camera view in the goggles |
| Server: connecting / failed | Check the server address, port, stream name and login. The Stream Log has the server's reply |
| KLV off: "aircraft reports no valid GPS position" or "only N satellites" | Wait for a GPS fix. Video still flows |
| "this aircraft's telemetry is not verified" | Your aircraft's telemetry hasn't been checked yet, so its position isn't sent. Video still flows |
| "Server certificate does not name …" | Tap **Check certificate** on the server's card (section 5) |
| KLV off: "video on my marker", and no aircraft in TAK | Turn off **Video on my marker** in Video Stream, then Stop and Start |
| "Video on my marker: …" on Home | It names what is missing: the stream URL, TAK, location access or a position |
| No aircraft in TAK | Check TAK status on Home, the call signs, and that the KLV is sending |

## 11. Privacy and security
- The app only listens to the goggles: the only things it sends them are the
  two fixed messages that start the video and telemetry.
- Video passwords and TAK certificates are stored encrypted on the tablet.
- Your publishing login is never put into the link sent to TAK.
- The built-in video server only accepts apps on the same tablet.
- Flight logs and the pilot list stay on the tablet unless you share or
  export them.
- The app asks GitHub for its latest version when you open it, then every 6
  hours while Home is showing, and when you press Check for Updates. It sends
  only the app's name and version, and downloads nothing until you say so.
- Import from ATAK accepts servers only from ATAK itself (ATAK-CIV, MIL or
  GOV), and saves nothing new without your approval. A server waiting for
  approval is held in memory only and is discarded after 10 minutes.

---
Not affiliated with, endorsed by or supported by DJI or the TAK Product
Center. DJI, Avata and DJI Goggles are trademarks of SZ DJI Technology Co.,
Ltd. Provided as is, without warranty of any kind.
