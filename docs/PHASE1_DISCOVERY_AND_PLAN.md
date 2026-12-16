# MeshCore Desk Dashboard (`meshDashboard`) — Phase 1 Discovery Brief & Implementation Plan

> **Status:** Phase 1 Complete — **Pending Team Review & Sign-Off**  
> **Repository:** [`https://github.com/Dhovin/meshDashboard`](https://github.com/Dhovin/meshDashboard)  
> **Scope Note:** This document captures all Phase 1 research, architectural decisions, hardware/OS tradeoffs, protocol mappings, and the Phase 2 blueprint. **No Phase 2 application code has been written yet.**

---

## 1. Executive Summary & Locked-In Decisions

`meshDashboard` is a dedicated, always-on desk client for a **Raspberry Pi 3B** (64-bit ARMv8, 1 GB RAM, Wi-Fi & Ethernet) paired with a **7-inch 1024×600 IPS capacitive touchscreen (`MDS-7B02`)** and a LoRa radio running **standard MeshCore Companion firmware**.

| Decision Area | Locked-In Choice | Rationale |
| :--- | :--- | :--- |
| **Target Hardware** | Raspberry Pi 3B (64-bit, 1 GB RAM) + `MDS-7B02` (7" `1024×600` HDMI + USB touch + built-in dual speakers) | Designed around tight 1 GB RAM budget, landscape `1024×600` touch targets (`>= 48×48 px`), and HDMI audio alerts. |
| **Firmware Target** | **Standard MeshCore Companion** firmware | Preserves full radio-side message queuing, path learning, contacts, and official SDK compatibility without requiring a custom MCU fork. |
| **Language & Core SDK** | **Python 3.11+** + official [`meshcore_py`](https://github.com/meshcore-dev/meshcore_py) + `qasync` + `sqlite3` | Upstream-maintained MeshCore protocol support (Serial, BLE, TCP, binary stats, CayenneLPP, repeater CLI) with single-thread `asyncio` ↔ Qt integration. |
| **UI Framework** | **Native Qt6 (`PySide6` Widgets + `QPainter`) — strictly NO `QtWebEngine`** | Keeps total system + app RAM at **~260–320 MB** on 64-bit Pi OS Lite, avoiding browser memory leaks and 1 GB OOM crashes. |
| **OS & Kiosk Mode** | **64-bit Raspberry Pi OS Lite** + **`cage`** Wayland single-app compositor via `systemd` (`xinit` + `openbox` fallback) + `zram-tools` | Eliminates ~150–200 MB desktop environment overhead while keeping Wayland/libinput touch and HDMI audio straightforward. |
| **Transports** | **USB Serial** (auto-detect `/dev/serial/by-id/*` + configurable DTR/RTS), **Bluetooth LE** (`bleak` scanner + PIN), **TCP** (host/port), plus `--mock` mode | All three `meshcore_py` transports configurable in **Settings → Connection**, plus a hardware-free simulator for dev/CI. |
| **Text Input** | Built-in docked `220px` Qt QWERTY touch keyboard + Quick Replies + `160B` UTF-8 counter + hardware USB/BT keyboard passthrough | Consistent look, zero Wayland/X11 OSK sizing conflicts, works identically in dev and on Pi. |
| **RF Packet Analysis** | Pure-Python port of [`michaelhart/meshcore-decoder`](https://github.com/michaelhart/meshcore-decoder) using `pycryptodome` + stdlib `hashlib`/`hmac` | Zero Node.js/WASM runtime cost; decodes `RX_LOG_DATA` headers, v1.14 multi-byte paths, region transport codes, `Advert`/`Trace`/`Ack`, and `GroupText` decryption. |
| **Desk & Maintenance** | SQLite persistence, pure-Qt cached Tile Map, Idle Desk Clock screensaver, HDMI speaker chimes + mute, In-GUI Update Manager (`Dhovin/meshDashboard` + PyPI) | Turnkey desk appliance UX with self-updating `meshcore_py` and repository checks. |
| **Deployment & Lifecycle** | Robust one-stop `install.sh` (idempotent apt, venv, udev, BlueZ, zram, HDMI/touch, systemd setup) + separate data-safe `uninstall.sh` | Clean repeatable setup and safe teardown on 64-bit Raspberry Pi OS without orphaned services or accidental user-data loss. |
| **Deferred (Phase 3+)** | Official MeshCore **KISS Modem** RF Spectrum Waterfall/Sniffer | Tracked as an optional secondary/switchable backend for future hardware/band-sweep expansion. |

---

## 2. Reference Repository Analysis (`wadamesh`, `CAIRN`, `meshcore-decoder`)

Both `ALLFATHER-BV/wadamesh` and `cvhviz/CAIRN` are C++/LVGL firmwares running directly on ESP32-S3/nRF52 microcontrollers. Adapting them to a Raspberry Pi 3B desk client means adopting their best touch workflows while respecting what standard Companion USB/BLE/TCP firmware exposes over the wire. `michaelhart/meshcore-decoder` provides a clean TypeScript/WASM reference for decoding raw over-the-air MeshCore packets.

### UI, UX & Feature Extraction

| Feature Domain | `ALLFATHER-BV/wadamesh` | `cvhviz/CAIRN` | `meshDashboard` Adaptation (`1024×600`) |
| :--- | :--- | :--- | :--- |
| **Chrome & Navigation** | 4 bottom tabs (`Home`, `ChatInbox`, `Contacts`, `Settings`); full-screen `AppPage` overlays convert the top bar into a `< Title` back header. | **Left side icon rail** (`Home`, `Chats`, `Nodes`, `Radios`, `GPS`, `Settings`) with unread and new-advert badges; color-coded top status bar; transient tap-to-open notice banners. | **Left icon rail (`72px`)** (optimal for landscape `1024×600` aspect ratio) + `44px` top status bar + transient tap-to-open notice banners + large touch back headers in sub-drawers. |
| **Messaging & Channels** | Up to 500–5,000 persisted messages; `160B` LoRa text limit (`MAX_MSG_TEXT = 160`); per-DM delivery states (`DELIV_SENT`, `DELIV_DELIVERED`, `DELIV_FAILED`); long-press **RX Info** sheet (`SNR`, `RSSI`, hop count, flood/direct, region scope); quick replies; reply quotes; channel sender splitting. | Unified Chats list (channels, DMs, rooms), message bubbles, built-in touch keyboard with emoji, quick replies, live byte counter. | **Split-pane Chats (`280px` threads + `672px` conversation):** unified Channels/DMs/Rooms, delivery status icons, tap-bubble RX Info sheet, editable one-tap Quick Replies, `0/160 B` UTF-8 counter (amber >135B, red >160B), docked `220px` Qt QWERTY touch keyboard. |
| **Nodes & Repeaters** | Full 31-char names (`MAX_SENDER_NAME = 31`); **RepeaterAdminApp** (`Login` guest/password → `Overview`, `Neighbours`, `Clients`, `Identity`, `Radio`, `Forward`, `Adverts` + correlated `XX\|get`/`XX\|set` CLI FIFO). | Toggleable List/Cards view; role icons (companion walkie-talkie, repeater mast, room server); hops, last heard, distance, short ID; Node Detail (ping, trace, chat, map, contact **QR code**, block node); Repeater Scan & Admin. | **Split-pane Nodes/Repeaters (`360px` roster + `592px` inspector):** filter pills (`All`, `Companions`, `Repeaters`, `Rooms`, `Recent`), List/Cards toggle, hops/SNR/RSSI/last-heard, scannable contact **QR code**, `Ping/Trace Path`, CayenneLPP `Telemetry`, `Neighbours`, and **Repeater Admin** (Guest/Password login + `Status` + interactive remote CLI console). |
| **RF, Telemetry & Logs** | RF Monitor, Airtime, Discover, Spectrum overlays. | **Radios → LoRa** tab with frequency/settings, Now/Floor/Peak/Margin meters, live signal graph, large `Advert` button; **Traffic** ring buffer (up to 2048 packets) + stats strip + tap-to-inspect Packet Details (sender, RSSI/SNR/margin, relay, size, airtime, `Open Node`). | **RF & Packet Logs:** `STATS_RADIO` / `STATS_CORE` / `STATS_PACKETS` strip + custom `QPainter` Noise/RSSI/SNR sparkline + large `Send Advert` button + filterable `RX_LOG_DATA` stream + tap-to-inspect **Packet Detail Drawer** with byte-level segment breakdown. |
| **Map & Desk Polish** | Offline XYZ PNG (`z/x/y.png`) & PMTiles v3 maps; idle clock screensaver; WAV/MP3 alerts. | Offline/online maps with locate button, bearing/distance, color themes, large Home dashboard clock & live cards. | Pure-Qt `QPainter` slippy-tile **Map View** (disk-cached XYZ + offline folder support, zero browser bloat), **Idle Desk Clock** screensaver (wakes on tap or DM), and **HDMI speaker chimes** with 1-tap mute. |

> **MCU-Only Features vs. Standard Companion Firmware Boundary:**  
> Full-band RF spectrum waterfall sweeps (`SX1262`/`LR1110` register scanning) and local MCU Wi-Fi/BT scanners in `CAIRN`/`wadamesh` require direct SPI/radio register access on the microcontroller. **Standard MeshCore Companion firmware** does not expose raw radio registers; instead, it delivers real-time host visibility via `PUSH_CODE_LOG_RX_DATA` (every heard LoRa packet with RSSI, SNR, and raw bytes), `STATS_RADIO` (noise floor, last RSSI/SNR, TX/RX airtime), `STATS_CORE` (battery mV, uptime, errors, queue), `STATS_PACKETS` (RX/TX flood/direct/error counters), `TRACE_DATA`, `NEIGHBOURS_RESPONSE`, `STATUS_RESPONSE`, and `TELEMETRY_RESPONSE` (CayenneLPP).

### Pure-Python `meshcore-decoder` Integration (Zero Node.js/WASM Overhead)

Running Node.js + WASM on a 1 GB Pi 3B solely to parse packets would waste RAM. Instead, Phase 2 ports the MIT-licensed decoding algorithms from [`michaelhart/meshcore-decoder`](https://github.com/michaelhart/meshcore-decoder) into `src/meshdashboard/radio/packet_decoder.py` using Python stdlib (`hashlib`, `hmac`) and `pycryptodome` (already pulled in by `meshcore_py`—**0 MB extra dependency footprint**):

- **Header & Route Parsing:** Decodes `routeType` (`TransportFlood 0x00`, `Flood 0x01`, `Direct 0x02`, `TransportDirect 0x03`), `payloadType` (`0x00`–`0x0F`), and `payloadVersion`, plus `TransportCodes` (2 × uint16 LE: `code[0]` region scope, `code[1]` return region) when route type is `TransportFlood` or `TransportDirect`.
- **MeshCore v1.14 Variable Path Parsing:** Decodes `path_len` where `bits 7:6` select hop-hash width (`(path_len >> 6) + 1` → 1, 2, or 3 bytes per hop; `4` reserved) and `bits 5:0` give hop count (`0–63`). Resolves hop hashes against the local SQLite node table to display named relay paths.
- **`GroupText (0x05)` Channel Decryption:** Maintains a key store seeded with synced radio channels (including the built-in `Public` channel key `8b3387e9c5cdea6ac9e5edbaa115cd72`). Computes `SHA256(key)[0]` to match channel hash, verifies the 2-byte `HMAC-SHA256` (using the 32-byte zero-padded key), and decrypts via `AES-128-ECB` to extract `timestamp` + `flags` + `sender: message`.
- **Payload & Segment Breakdown:** Decodes `Advert (0x04)` (pubkey, timestamp, device role, node name, GPS lat/lon), `Trace (0x09)` (trace tag, auth code, flags, v1.11+ path hash sizes `1 << (flags & 0x03)`), `Ack (0x03)`, `Path (0x08)`, `TextMessage (0x02)`, `Request`/`Response`/`AnonRequest`, and `Control (0x0B)` (`NodeDiscoverReq 0x80` / `NodeDiscoverResp 0x90`), generating byte-offset segment breakdowns (`messageHash`, header bits, transport codes, path, payload fields) for the **Packet Detail Drawer**.

---

## 3. Standard MeshCore Integration & Multi-Transport Architecture

### Physical & Serial Wire Framing (USB Companion)

Standard MeshCore Companion firmware runs at **115200 baud, 8N1** over USB-CDC (`/dev/ttyACM*` on nRF52 / ESP32-S3) or USB-UART (`/dev/ttyUSB*` on CP210x / CH340 / CH9102):

- **Host → Radio (Inbound Frame):** `[0x3C ('<')] [len_lo] [len_hi] [payload...]` (2-byte little-endian length)
- **Radio → Host (Outbound Frame):** `[0x3E ('>')] [len_lo] [len_hi] [payload...]` (2-byte little-endian length)
- **Framing Resilience (`meshcore_py/serial_cx.py`):**
  - Resynchronizes on `0x3E` and discards any interleaved firmware debug/console text before the frame header.
  - Rejects corrupt frame lengths (`> 300` bytes) and resets state cleanly.
  - Supports configurable **DTR/RTS** (`Auto` fallback retry, explicit `False` to prevent Heltec/ESP32 serial-open resets, or `True`).
- **Stable Linux Addressing:** Auto-detect prioritizes `/dev/serial/by-id/*` (falling back to `/dev/ttyACM*` and `/dev/ttyUSB*`), paired with `udev` rules (`/etc/udev/rules.d/99-meshcore.rules`) covering Espressif (`303a`), Silicon Labs CP210x (`10c4`), WCH CH340/CH9102 (`1a86`), and Nordic/Adafruit/Seeed (`239a`, `2886`, `1915`) for `dialout` group access.

### Configurable Multi-Transport Menu (`USB Serial` + `Bluetooth LE` + `TCP` + `--mock`)

Using `meshcore_py`'s built-in factory methods (`MeshCore.create_serial`, `MeshCore.create_ble`, `MeshCore.create_tcp`), **Settings → Connection** exposes a unified transport switcher (also reachable in 1 tap from the top status bar connection pill):

1. **USB Serial:** Auto-detect toggle, detected port dropdown (`/dev/serial/by-id/*`) + `Refresh Ports`, baudrate (`115200`), DTR mode (`Auto` / `Deassert (False)` / `Assert (True)`).
2. **Bluetooth LE (BLE):** `Scan BLE Radios` button (`bleak` discovery filtering Nordic UART Service UUID `6E400001-B5A3-F393-E0A9-E50E24DCCA9E` and `MeshCore*` names), selectable MAC address list, and optional pairing PIN field.
3. **TCP (Wi-Fi / `ser2net`):** Configurable Host/IP and TCP Port (default `5000`).
4. **Mock Radio (`--mock`):** CLI flag and transport option running a live simulated mesh (periodic adverts, DMs, channel chatter, `RX_LOG_DATA`, and mock repeater CLI) for development and automated testing without hardware.

### Handshake, Sync & Reconnect State Machine

```mermaid
stateDiagram-v2
    [*] --> DISCONNECTED
    DISCONNECTED --> SCANNING : start / reconnect timer (backoff 1s..15s)
    SCANNING --> CONNECTING : Transport target resolved (USB / BLE / TCP)
    CONNECTING --> SYNCING : Link open OK
    CONNECTING --> DISCONNECTED : Open or handshake timeout
    SYNCING --> READY : AppStart + DeviceQuery + Time + Contacts + Channels + Queued Msgs
    READY --> READY : Push events (MSG, ADVERT, ACK, RX_LOG_DATA) + 10s Stats Poll
    READY --> DISCONNECTED : Unplug / BLE drop / TCP EOF
```

1. **Initial Sync Sequence (executed on every connect & reconnect):**
   - `CMD_APP_START (1)` → retrieves `SELF_INFO` (node name, public key, freq/BW/SF/CR, TX power, lat/lon).
   - `CMD_DEVICE_QUERY (22)` → retrieves `DEVICE_INFO` (firmware version, model, dynamic `max_channels` — never hardcoded to 8).
   - `CMD_SET_DEVICE_TIME (6)` → syncs Pi system UTC epoch to the radio clock.
   - `CMD_GET_CONTACTS (4)` → syncs saved contacts (Companions, Repeaters, Room Servers, Sensors).
   - `CMD_GET_CHANNEL (31)` (`0 .. max_channels - 1`) → fetches configured channels (index `0` is Public by default; preserves 16-byte secrets for `packet_decoder.py`).
   - Loop `CMD_SYNC_NEXT_MESSAGE (10)` until `RESP_CODE_NO_MORE_MESSAGES (10)` → drains queued offline DMs & channel messages into SQLite.
2. **Steady-State Push & Polling Loop:**
   - **Async Push Subscriptions:** `MESSAGES_WAITING` (triggers `CMD_SYNC_NEXT_MESSAGE`), `CONTACT_MSG_RECV`, `CHANNEL_MSG_RECV`, `ACK`, `ADVERTISEMENT`, `NEW_CONTACT`, `PATH_UPDATE`, `RX_LOG_DATA`, `TRACE_DATA`, `STATUS_RESPONSE`, `TELEMETRY_RESPONSE`, `PUSHED_TELEMETRY`, `NEIGHBOURS_RESPONSE`, `LOGIN_SUCCESS`/`LOGIN_FAILED`, `CLI_REPLY`.
   - **Periodic Telemetry Poll (every 10s when `READY`):** `CMD_GET_STATS (56)` for `STATS_TYPE_CORE (0)`, `STATS_TYPE_RADIO (1)`, and `STATS_TYPE_PACKETS (2)` + `CMD_GET_BATT_AND_STORAGE (20)` (SNR unscaled via `raw_snr / 4.0`).

---

## 4. Raw SPI Registers & Official KISS Modem Firmware Evaluation

- **Raw SPI Registers on Standard Companion Firmware:** Confirmed in [`meshcore-dev/MeshCore` `examples/companion_radio/MyMesh.cpp`](https://github.com/meshcore-dev/MeshCore/blob/main/examples/companion_radio/MyMesh.cpp) that the 66 companion opcodes (`CMD_APP_START` through `CMD_RUN_CLI_COMMAND`) do **not** expose direct `SX1262`/`LR1110` SPI register reads or frequency-stepped RSSI sweeps.
- **Official MeshCore KISS Modem Firmware ([`docs/kiss_modem_protocol.md`](https://github.com/meshcore-dev/MeshCore/blob/main/docs/kiss_modem_protocol.md)):**
  - Uses standard KISS framing (`0xC0` FEND, `0xDB` FESC, `0xDC` TFEND, `0xDD` TFESC) at 115200 baud plus `SetHardware (0x06)` extensions including `SetRadio (0x09)`, `GetCurrentRssi (0x0D)`, `IsChannelBusy (0x0E)`, `GetNoiseFloor (0x10)`, `GetMCUTemp (0x14)`, `SetRxBoostedGain (0x20)`, `TxDone (0xF8)`, and `RxMeta (0xF9)`.
  - **Why Standard Companion stays primary in Phase 2:** KISS Modem is an L1/L2 raw TNC (`USB Serial` only) with no on-radio contact/channel storage, offline message queue, or MeshCore L3 routing—switching to KISS as primary would forfeit BLE/TCP support and require re-implementing the entire MeshCore L3 stack on the Pi.
  - **Future Roadmap Decision:** Hold off on KISS Modem for Phase 2 and mark a **KISS Modem RF Spectrum Scanner & Waterfall** module (using a secondary or switchable KISS-flashed USB dongle) as a clean Phase 3 enhancement.

---

## 5. Language & UI Stack Evaluation for Pi 3B (64-bit, 1 GB RAM)

On a **1 GB RAM Raspberry Pi 3B** running 24/7 off microSD storage, keeping resident memory low and predictable prevents swap thrashing and OOM crashes.

| Stack Option | Est. App + UI RAM | Est. Total System RAM (64-bit Pi OS Lite) | MeshCore SDK Maturity | 24/7 Stability on 1 GB Pi 3B | Touch & Virtual Keyboard Effort | Verdict |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| **Python + `meshcore_py` + Native Qt6 (`PySide6` Widgets, NO WebEngine)** | **~120–170 MB** | **~260–320 MB** (~680 MB headroom) | **Official upstream** (`meshcore_py`) | **Excellent** (no browser cache creep) | **Low–Medium** (QSS themes, touch scroll, custom Qt QWERTY + `QPainter` sparklines/map) | **RECOMMENDED & SELECTED** |
| **Python (`meshcore_py` + FastAPI) + Chromium Kiosk** | ~380–520 MB | ~520–680 MB (tight) | Official upstream | Fair–Risky (Chromium cache/leak growth needs zram + periodic cron restart) | Low (HTML/CSS/JS) + bonus LAN web access | Runner-up if remote LAN web UI were primary |
| **Python (`meshcore_py` + FastAPI) + WebKitGTK / Cog Kiosk** | ~200–280 MB | ~340–430 MB | Official upstream | Good (occasional Pi 3 VC4 WebKit quirks) | Low–Medium | Lighter web kiosk option |
| **Python + GTK4 (`PyGObject`)** | ~80–130 MB | ~220–270 MB | Official upstream | Excellent | Medium–High (harder Windows dev loop & custom widgets) | Leanest Python native |
| **Go (`meshcore-go`) or Rust (`meshcore-rs`) + Native GUI** | **~40–90 MB** | **~180–230 MB** | Third-party (lags upstream slightly) | Excellent | High (ARM64 cross-compile + custom OSK/emoji/scroll polish) | Strong headless daemon; slower UI iteration |

> **Strict Guardrail:** `PySide6` must be used strictly with Qt Widgets + `QPainter`—**never import `QtWebEngineWidgets`**, which embeds Chromium and pulls memory back up to ~400+ MB.

---

## 6. `1024×600` Screen Layout & UX Specification (`MDS-7B02`)

- **Touch Ergonomics:** Minimum `48×48 px` touch targets (`56–64 px` for rail & primary actions); Dark Desk Theme default (`#0F1419` canvas, `#171F26` cards, `#23303C` borders) with High-Contrast Dark and Light themes in Settings.
- **Audio & Idle Behavior:** Pure-Python generated chime WAVs played via HDMI to the `MDS-7B02` built-in dual speakers with a 1-tap mute button in the top bar; configurable Idle Desk Clock screensaver that dims and wakes immediately on touch or incoming DM.

```text
┌──────────────────────────────────────────────────────────────────────────────┐
│ [72px] │ [TOP STATUS BAR — 952px × 44px]                                     │
│  LEFT  │  View Title │ [● USB/BLE/TCP] │ Freq · NF -114dBm │ 🔊 │ 15:10      │
│  RAIL  ├─────────────────────────────────────────────────────────────────────┤
│        │                                                                     │
│  🏠    │                 MAIN WORKSPACE (952px × 556px)                      │
│  Home  │                                                                     │
│        │  • Home: Big Desk Clock + 4 Live Cards + Quick Advert / Sync        │
│  💬 3  │  • Chats: [280px Threads] │ [672px Bubbles + Replies + 160B + OSK]  │
│  Chats │  • Nodes: [360px Roster]  │ [592px Detail / LPP / Neighbours / CLI] │
│        │  • RF/Logs: [Top Meters & Sparkline] + [Decoded Stream + Drawer]    │
│  📡 2  │  • Map: [Pure-Qt Cached Tile Map + Node Pins + Pan/Zoom + Callout]  │
│  Nodes │  • Settings: [USB/BLE/TCP, Radio, Replies, Theme/Audio, Updater]    │
│        │                                                                     │
│  📊    │  • Transient tap-to-open Notice Banner slides over Top Status Bar   │
│  RF    │    for 5s on incoming DM or new advert (CAIRN pattern)              │
│        │  • Fullscreen Idle Desk Clock overlay (1024×600) wakes on tap / DM  │
│  🗺️    │  • Docked 220px Built-in Qt QWERTY Touch Keyboard at bottom         │
│  Map   │    (plus automatic USB/BT hardware keyboard passthrough)            │
│        │                                                                     │
│  ⚙️    │                                                                     │
│  Set   │                                                                     │
└────────┴─────────────────────────────────────────────────────────────────────┘
```

### View-by-View Functional Specification

1. **Home (`HomeView`):** Hero clock (`HH:MM`, date, local node name, short key, radio parameters) + 2×2 tappable live summary cards (**Messaging**, **Nodes & Repeaters**, **RF Health**, **Connection & Queue**) + quick buttons (`Send Flood Advert`, `Sync Now`, `Open Chats`, `Sleep Clock`).
2. **Messaging & Channels (`ChatsView`):**
   - Left (`280px`): `All` / `Channels` / `DMs` filter pills, thread list with unread badges, `+ Add Channel` dialog (name + 16-byte key generator/hex/base64 + warning against all-zero secrets).
   - Right (`672px`): Thread header + path indicator; scrollable bubbles with delivery state (`Sent`, `Delivered`, `Failed`); tap bubble for **RX Info** sheet (SNR, RSSI, hops, flood/direct, timestamp); collapsible **Quick Replies** strip; composer with live `0/160 B` UTF-8 byte counter + `220px` docked Qt QWERTY touch keyboard.
3. **Nodes, Neighbors & Repeaters (`NodesView`):**
   - Left (`360px`): Filter pills (`All`, `Companions`, `Repeaters`, `Rooms`, `Recent`), sort selector, List/Cards toggle.
   - Right (`592px`): Tabbed inspector:
     - **Overview:** Full 31-char name, pubkey + scannable **QR Code** modal, role badge, path/hops + `Reset Path`, distance/bearing, `Open Chat`, `Ping / Trace Path`, `Request Telemetry`, `Show on Map`.
     - **Telemetry & Neighbours:** Decoded CayenneLPP sensor cards + `Fetch Neighbours` table.
     - **Repeater Admin:** Guest/Password login bar, `Request Status` (uptime, battery, noise floor, airtime, queue/packet counts), and interactive **Remote CLI Console** (preset buttons + custom command input).
4. **RF, Packet & Telemetry Logs (`RfLogsView`):**
   - Top (`150px`): Radio params, Noise Floor, Last RSSI/SNR, TX/RX Airtime, RX/TX/Flood/Direct/Error counts, large `Send Advert` button, and custom `QPainter` **Live Signal Sparkline**.
   - Bottom (`406px`): Filter chips (`All`, `RF Raw`, `Adverts`, `Messages`, `Traces`, `Telemetry`, `System`), `Pause`, `Clear`, `Export CSV`, decoded live stream table, and slide-over **Packet Detail Drawer** (sender, RSSI/SNR/margin, route/relay chain, decoded `GroupText`/`Advert`/`Trace`/`Control` payload, byte-segment structure table, `Open Node`).
5. **Node Map (`MapView`):** Pure-Qt `QPainter` slippy-tile canvas with disk tile cache (`~/.local/share/meshdashboard/tiles/{z}/{x}/{y}.png`), offline `z/x/y.png` pack compatibility, optional online tile fetch toggle, color-coded node pins, touch pan + `+`/`-` zoom + `Locate Self`, and tap-pin callout card.
6. **Settings & Updates (`SettingsView`):**
   - **Connection:** Transport selector (`USB Serial` / `Bluetooth LE` / `TCP`), USB port dropdown + Refresh + DTR mode, BLE `Scan` + PIN, TCP host/port, Connect/Reconnect.
   - **Radio & Node:** Local node name, desk lat/lon, radio summary, `Send Advert`, `Sync Clock`.
   - **Messaging / Display / Audio / Storage:** Quick Replies editor, Theme (`Dark` / `High-Contrast` / `Light`), Idle Clock timeout, HDMI audio chime toggle + test button, map cache & SQLite retention settings.
   - **Updates:** In-GUI Update Manager (details below).

---

## 7. In-GUI Update Manager Design

Implemented in `src/meshdashboard/updater.py` and surfaced in **Settings → Updates** (with a subtle badge on Settings when updates are detected):

- **Non-Blocking Version Checks (safe when offline):**
  - **Repository Check:** Checks `https://github.com/Dhovin/meshDashboard` (`git fetch` / GitHub API) comparing local branch/commit/version against `origin/main`.
  - **Python Dependencies Check:** Compares installed `importlib.metadata` versions against PyPI (`meshcore`, `bleak`, `pyserial-asyncio-fast`, `pycryptodome`, `qasync`, `PySide6`).
- **One-Tap Upgrade Controls + Live Output Console:**
  - `Check for Updates`
  - `Update meshcore_py` (`pip install --upgrade meshcore` in active venv)
  - `Update Core Deps` (upgrades non-Qt deps without risking an unintended large `PySide6` wheel download on microSD)
  - `Update PySide6` (explicit opt-in button)
  - `Update Dashboard` (verifies clean working tree, runs `git pull --ff-only && pip install -e . --no-deps`)
  - `Restart Dashboard` (exits cleanly so `systemd` immediately relaunches the kiosk, or re-execs in dev mode).

---

## 8. Raspberry Pi 3B OS, Kiosk & Hardware Deployment Plan

Phase 2 will package turnkey lifecycle scripts and templates—root-level `install.sh` and `uninstall.sh`, unit/rule assets under `deploy/pi3b/`, and `docs/RASPBERRY_PI_SETUP.md`:

- **OS Baseline:** **64-bit Raspberry Pi OS Lite** (Bookworm/Trixie `aarch64`) to save ~150–200 MB RAM vs. Desktop.
- **Kiosk Compositor & `systemd` (`deploy/pi3b/meshdashboard.service`):**
  - Launches `cage -s -- /opt/meshdashboard/.venv/bin/meshdashboard --fullscreen` on `tty1`.
  - Includes an optional `meshdashboard-x11.service` (`xinit` + `openbox`) fallback.
- **`MDS-7B02` Display, Touch & Audio:**
  - Explicit `1024×600@60Hz` KMS/cmdline fallback (`video=HDMI-A-1:1024x600M@60`) if EDID is missed; USB capacitive touch works natively via `libinput`; HDMI audio enabled (`dtparam=audio=on`) for built-in speakers.
- **Hardware Permissions & Stability:**
  - `deploy/pi3b/99-meshcore.rules`: `udev` rules for `303a` (Espressif), `10c4` (CP210x), `1a86` (CH340/CH9102), `239a`/`2886`/`1915` (nRF52/Seeed) granting `GROUP="dialout", MODE="0660"`.
  - BlueZ + `bluetooth` group membership for BLE transport.
  - `zram-tools` (512 MB compressed swap) + strict SQLite pruning (default 5,000 RF packets) and in-memory UI caps (`MAX_LOG_ROWS = 1000`, `MAX_SPARKLINE_POINTS = 180`).

### One-Stop Installer (`install.sh`)

A single, idempotent Bash script (`set -euo pipefail`) safe to re-run for repairs or upgrades, supporting both interactive prompts and non-interactive automation flags (`--kiosk wayland|x11|none`, `--user <name>`, `--install-dir <path>`, `--no-zram`, `--no-display-cfg`, `--yes`):

1. **Pre-Flight Checks:** Verifies 64-bit Linux/Debian host (`aarch64` check with override flag for dev testing), Python 3.11+, `sudo`/root privileges, network reachability, and free disk space before making changes.
2. **System Packages:** Installs `apt` dependencies (`python3-venv`, `python3-pip`, `git`, `cage` or `xinit`+`openbox`, Qt6/EGL/libinput runtime shared libs, `bluez`, `alsa-utils`, `zram-tools`).
3. **App & Virtualenv Setup:** Clones/syncs the repo into `/opt/meshdashboard` (or uses the local checkout), creates `/opt/meshdashboard/.venv`, and installs `meshDashboard` + `meshcore` + `PySide6` cleanly inside the isolated venv.
4. **Device & Service Permissions:** Adds the target service user to `dialout`, `bluetooth`, `video`, `input`, `render`, and `audio`; installs `deploy/pi3b/99-meshcore.rules` to `/etc/udev/rules.d/` and reloads `udevadm`.
5. **Marked Hardware/OS Config (with Backups):** Backs up boot/config files before appending clearly delimited `# BEGIN/END MESHDASHBOARD` blocks for `MDS-7B02` `1024×600` HDMI/audio and `zram-tools` (512 MB).
6. **Systemd & Manifest:** Renders and enables `meshdashboard.service` (or `meshdashboard-x11.service`), starts the service, writes `/etc/meshdashboard/install-manifest.env` recording exact installed paths/options, and prints post-install status/log commands (`systemctl status meshdashboard`, `journalctl -u meshdashboard -f`).

### Separate Clean Uninstaller (`uninstall.sh`)

A standalone, idempotent teardown script that cleanly reverses what `install.sh` provisioned without risking unrelated system config or user data:

1. **Manifest-Driven Detection:** Reads `/etc/meshdashboard/install-manifest.env` (falling back safely to default `/opt/meshdashboard` and standard service names if missing).
2. **Service & Udev Teardown:** Stops, disables, and removes `meshdashboard.service` / `meshdashboard-x11.service`, reloads `systemd` (`daemon-reload`), removes `/etc/udev/rules.d/99-meshcore.rules`, and triggers `udevadm` reload.
3. **Clean Config Reversal:** Removes only the delimited `# BEGIN/END MESHDASHBOARD` blocks (or restores pre-install backups) from boot/display/`zram` files without disturbing unrelated user customizations.
4. **Application Removal & Data Safety:** Deletes `/opt/meshdashboard` (including `.venv`) and `/etc/meshdashboard/`. **User data (`~/.config/meshdashboard` settings and `~/.local/share/meshdashboard` SQLite chat/RF logs & cached map tiles) is preserved by default** unless `--purge-data` is explicitly passed or confirmed interactively.
5. **Optional Package Cleanup:** Leaves shared `apt` packages intact by default, with an opt-in `--remove-packages` flag and `--yes` for non-interactive runs.

---

## 9. Proposed Phase 2 Project Layout & Verification Plan

```text
meshDashboard/
├── pyproject.toml                       # Package metadata, deps, pytest config, CLI entrypoint, repo URL
├── README.md                            # Quickstart (dev + --mock + Pi 3B install)
├── install.sh                           # Robust one-stop idempotent installer (apt, venv, udev, zram, systemd)
├── uninstall.sh                         # Separate clean uninstaller (service/udev/venv removal, data-safe default)
├── docs/
│   ├── PHASE1_DISCOVERY_AND_PLAN.md     # This Phase 1 team review document
│   └── RASPBERRY_PI_SETUP.md            # 64-bit Pi OS Lite, MDS-7B02, cage/xinit, udev, BlueZ, zram guide
├── deploy/pi3b/
│   ├── meshdashboard.service            # systemd cage Wayland fullscreen kiosk service template
│   ├── meshdashboard-x11.service        # Optional X11/xinit fallback service template
│   └── 99-meshcore.rules                # udev permissions for ESP32/CP210x/CH340/nRF52 radios
├── src/meshdashboard/
│   ├── __init__.py
│   ├── main.py                          # CLI (--fullscreen, --mock, --port, --db) & qasync bootstrap
│   ├── config.py                        # AppConfig dataclass + JSON settings persistence
│   ├── models.py                        # Domain models (Node, Channel, Message, RfPacket, RadioStats, Telemetry)
│   ├── audio.py                         # Pure-Python WAV chime generator + Qt audio / aplay fallback + mute
│   ├── updater.py                       # GitHub repo & PyPI version checker + venv pip/git runner
│   ├── storage/database.py              # SQLite schema, CRUD, unread counts, RF packet ring-buffer pruning
│   ├── radio/
│   │   ├── transport.py                 # TransportConfig (USB Serial, BLE, TCP), port & BLE device discovery
│   │   ├── packet_decoder.py            # Pure-Python meshcore-decoder port (headers, v1.14 paths, GroupText crypto)
│   │   ├── client.py                    # MeshCoreClient wrapping meshcore_py + reconnect state machine + stats poll
│   │   ├── mock_client.py               # Realistic --mock simulator
│   │   └── controller.py                # QObject signal/slot bridge between radio, decoder, SQLite, and UI
│   └── ui/
│       ├── theme.py                     # Dark / High-Contrast / Light QSS themes
│       ├── main_window.py               # 1024x600 shell: left rail, status bar, notice banner, idle clock
│       ├── widgets/
│       │   ├── touch_keyboard.py        # Docked 220px QWERTY/Symbols/Emoji Qt touch keyboard
│       │   ├── sparkline.py             # QPainter Noise Floor / RSSI / SNR sparkline widget
│       │   ├── tile_map.py              # Pure-Qt QPainter slippy-tile map + disk cache + node pins
│       │   ├── qr_dialog.py             # Scannable QR code modal for contact sharing
│       │   └── idle_clock.py            # Fullscreen 1024x600 dimmed desk clock screensaver
│       └── views/
│           ├── home_view.py             # Hero clock + 4 live metric cards + quick actions
│           ├── chats_view.py            # Split-pane threads, bubbles, RX info, quick replies, 160B counter
│           ├── nodes_view.py            # Roster, filters, detail, trace/LPP/neighbours, Repeater Admin CLI
│           ├── rf_logs_view.py          # Radio meters, sparkline, decoded RF log + Packet Detail drawer
│           ├── map_view.py              # Tile map wrapper, node pin callouts, zoom/locate controls
│           └── settings_view.py         # USB/BLE/TCP connection, radio, replies, display/audio, updater
└── tests/
    ├── test_database.py                 # SQLite persistence, dedup, ring-buffer pruning
    ├── test_packet_decoder.py           # Header, v1.14 paths, Advert, Trace, Ack, GroupText decryption
    ├── test_transport.py                # USB port auto-detect, BLE/TCP config, reconnect backoff
    ├── test_mock_controller.py          # Async handshake, messaging/ACK, repeater CLI, RX_LOG_DATA
    └── test_ui_smoke.py                 # Headless Qt (offscreen) 1024x600 smoke tests across all 6 views
```

### Verification Plan (When Phase 2 Is Approved)
- **Automated Tests:** `pytest` covering SQLite storage, `packet_decoder.py` crypto/packet vectors, transport discovery/reconnect, async mock controller flows, and headless `QT_QPA_PLATFORM=offscreen` UI smoke tests at `1024×600`.
- **Hardware & Kiosk Verification:** Local `--mock` `1024×600` desktop run + Pi 3B `MDS-7B02` checklist confirming `< 350 MB` steady-state RAM (`free -m`), USB hot-unplug/replug recovery, BLE scan/connect, TCP connect, real channel/DM/ACK messaging, Repeater Status/CLI, decoded `RX_LOG_DATA`, HDMI speaker chimes, and In-GUI update checks.
- **Install / Uninstall Lifecycle Verification:** Validate a clean `install.sh` run on 64-bit Raspberry Pi OS Lite, an idempotent re-run of `install.sh`, and a clean `uninstall.sh` run (both default data-preserving mode and `--purge-data`).

---

## Team Review Sign-Off Checklist

Reviewers, please confirm or leave comments on:
- [ ] **Stack Choice:** Python + `meshcore_py` + Native `PySide6` Widgets (no `QtWebEngine`) on 64-bit Raspberry Pi OS Lite + `cage`
- [ ] **Transports:** USB Serial (auto-detect + DTR/RTS), Bluetooth LE (scanner + PIN), and TCP configurable in Settings
- [ ] **Screen Layout (`1024×600`):** Left icon rail + 6 views + docked built-in Qt QWERTY touch keyboard + Idle Desk Clock
- [ ] **RF & Packet Diagnostics:** Standard Companion `STATS_*` + pure-Python `meshcore-decoder` packet/GroupText analysis (KISS Modem spectrum scanner deferred to Phase 3+)
- [ ] **Operations & Maintenance:** SQLite ring buffers, `zram`, `udev` rules, and In-GUI Update Manager targeting `Dhovin/meshDashboard`
- [ ] **Install / Uninstall Lifecycle:** One-stop idempotent `install.sh` + separate data-safe `uninstall.sh` at repository root

Once approved, Phase 2 implementation can begin!
