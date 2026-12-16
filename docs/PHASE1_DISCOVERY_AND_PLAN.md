# MeshCore Desk Dashboard (`meshDashboard`) — Phase 1 Discovery Brief & Implementation Plan

> **Status:** Phase 1 Revised (Post-Adversarial Review) — **Pending Phase 2a Sign-Off**  
> **Repository:** [`https://github.com/Dhovin/meshDashboard`](https://github.com/Dhovin/meshDashboard)  
> **Scope Note:** This document captures all Phase 1 research, architectural decisions, adversarial review revisions, hardware/OS tradeoffs, protocol mappings, and the phased Phase 2a / 2b / 3+ blueprint. **No Phase 2 application code has been written yet.**

---

## 1. Executive Summary & Locked-In Decisions

`meshDashboard` is a dedicated, always-on desk client for a **Raspberry Pi 3B** (64-bit ARMv8, 1 GB RAM, Wi-Fi & Ethernet) paired with a **7-inch 1024×600 IPS capacitive touchscreen (`MDS-7B02`)** and a LoRa radio running **standard MeshCore Companion firmware**.

| Decision Area | Locked-In Choice | Rationale |
| :--- | :--- | :--- |
| **Target Hardware** | Raspberry Pi 3B (64-bit, 1 GB RAM) + `MDS-7B02` (7" `1024×600` HDMI + USB touch + built-in dual speakers) | Designed around tight 1 GB RAM budget, landscape `1024×600` touch targets (`>= 48×48 px`), and Pi 3B's shared ~1.2 A USB budget (LAN9514, verified via `vcgencmd get_throttled`). EDID, touch points, and audio sink are validated in the Week-0 hardware spike. |
| **Firmware Target** | **Standard MeshCore Companion** firmware | Preserves radio-side message queuing, path learning, contacts, and official SDK compatibility without requiring a custom MCU fork. USB Serial vs. Wi-Fi/TCP require corresponding firmware builds (or a `ser2net` TCP bridge). |
| **Language & Core SDK** | **Python 3.11+** (Bookworm 3.11 / Trixie 3.13) + official [`meshcore_py`](https://github.com/meshcore-dev/meshcore_py) (minor-pinned in hashed lockfiles) + `qasync` + `sqlite3` + `qrcode` (rendered via `QPainter`, **no `Pillow`**) | Upstream-maintained MeshCore protocol support with single-thread `asyncio` ↔ Qt integration, reproducible hashed lockfiles, and minimal dependency RSS. |
| **UI Framework** | **Native Qt6 via `PySide6-Essentials` ONLY (`Widgets + QPainter`) — strictly NO `PySide6` meta-package, `PySide6-Addons`, `QtWebEngine`, or `QtMultimedia`** | Automated OS-aware pinning (`6.7.3` on Bookworm, `6.12.1` on Trixie). Target **`< 350 MB` steady-state total system RAM** (estimated ~260–320 MB including `vc4-kms` CMA), validated by a 72-hour Pi 3B soak test. |
| **OS & Kiosk Mode** | **64-bit Raspberry Pi OS Lite** (**Bookworm or Trixie `aarch64`**) + **`cage`** Wayland single-app compositor via `systemd` (`WatchdogSec` + `sd_notify` heartbeat) + `zram-tools` | Eliminates ~150–200 MB desktop environment overhead. Single `cage` Wayland kiosk path in Phase 2 (no `xinit`/`openbox` fallback) keeps the test matrix focused. |
| **Transports** | **Phase 2a:** **USB Serial** (`/dev/serial/by-id/*` + configurable DTR/RTS) & **TCP** (Wi-Fi companion builds / `ser2net`), plus `--mock` / recorded real-capture replay. **Phase 3+:** **Bluetooth LE (`bleak`)**. | Covers wired USB and Wi-Fi/TCP radios in Phase 2a while keeping the transport interface clean for later BLE without Phase 2 BT coexistence/pairing friction. |
| **Text Input** | Built-in docked `220 px` Qt QWERTY + Symbols touch keyboard (emoji tab in Phase 2b) + Quick Replies + **dynamic per-thread UTF-8 byte counter** + USB/BT hardware keyboard passthrough | `160 B` budget for DMs; `160 - len(f"{node_name}: ".encode("utf-8"))` for channels, clamped cleanly on UTF-8 character boundaries to prevent silent firmware truncation. |
| **RF Packet Analysis** | Consume **`meshcore_py`'s built-in `MeshcorePacketParser`** (`RX_LOG_DATA` headers, v1.14 paths, HMAC scope matching, `GroupText` HMAC + AES-128-ECB decryption, Adverts, `findLogChannelMsg`) + thin `packet_annotator.py` | Eliminates duplicate AES/decoder code and diverging implementations; thin byte-offset annotator (informed by MIT-licensed `michaelhart/meshcore-decoder`) powers the Packet Detail Drawer. |
| **Desk & Maintenance** | Dedicated-thread batched SQLite persistence (WAL mode, `synchronous=NORMAL`, row + byte caps, corrupt-DB recovery), **unified Home / Idle Desk Clock**, pre-generated WAV chimes via **`aplay`** + 1-tap mute, and SSH-driven `install.sh --upgrade` | Avoids SD `fsync` UI stalls, removes `QtMultimedia`/`PySide6-Addons` bloat, and replaces risky live self-updates with deterministic SSH upgrades using hashed OS lockfiles. |
| **Deployment & Lifecycle** | OS-aware one-stop `install.sh` (auto-detects Bookworm vs. Trixie `PySide6-Essentials` pin, `--upgrade`, apt, venv, udev, zram, display/audio, systemd watchdog, root-owned `/opt/meshdashboard`) + separate data-safe `uninstall.sh` | Clean repeatable setup, locked-down kiosk permissions, and safe teardown without orphaned services or accidental user-data loss. |
| **Phased Roadmap** | **Phase 2a (Core MVP):** USB Serial + TCP, unified Home/Idle Clock, Chats & Channels, Nodes & Repeaters (`Status`, `Telemetry`, `Neighbours`, QR), RF & Packet Logs, Dark theme, QWERTY + Symbols, `aplay` chimes, `cage`, `install.sh`/`uninstall.sh`.<br>**Phase 2b (Enhancements):** Cached slippy-tile Map, Repeater Remote CLI (`txt_type=1`), High-Contrast/Light themes, emoji tab.<br>**Phase 3+ (Deferred):** BLE (`bleak`), In-GUI Update Manager (with A/B venv rollback), KISS Modem RF Spectrum Waterfall/Sniffer. | Ships a stable, hardware-verified daily-driver dashboard in 2a before layering secondary conveniences and high-risk features. |

---

## 2. Reference Repository Analysis (`wadamesh`, `CAIRN`, `meshcore-decoder`)

- **`ALLFATHER-BV/wadamesh`** (C++/LVGL firmware, **GPL-3.0**): Inspires touch workflows and domain conventions. **Strict Licensing Guardrail:** `meshDashboard` must **not** copy or port `wadamesh` source code unless `meshDashboard` adopts GPL-3.0; add a project `LICENSE` file before Phase 2 code begins.
- **`cvhviz/CAIRN`**: Its public GitHub repository contains documentation, tools, and binary firmware releases only (no public C++ source code). UX adaptations are drawn from its published manual and docs.
- **`michaelhart/meshcore-decoder`** (**MIT**): Reference for byte-offset segment annotations in `packet_annotator.py`, complementing `meshcore_py`'s built-in packet parser.

> **Hardware Reality Note:** Neither the Raspberry Pi 3B nor the `MDS-7B02` screen has been bench-tested yet, and no authoritative `MDS-7B02` datasheet was located beyond retailer specs. All hardware/RAM assumptions are gated behind the **Week-0 Hardware Spike** (Section 9).

### UI, UX & Feature Extraction

| Feature Domain | `ALLFATHER-BV/wadamesh` (GPL-3.0) | `cvhviz/CAIRN` (Docs/Binaries) | `meshDashboard` Adaptation (`1024×600`) |
| :--- | :--- | :--- | :--- |
| **Chrome & Navigation** | 4 bottom tabs; full-screen `AppPage` overlays convert the top bar into a `< Title` back header. | **Left side icon rail** with unread/new-advert badges; color-coded top status bar; transient tap-to-open notice banners. | **Left icon rail (`72 px`)** + `44 px` top status bar + transient tap-to-open notice banners + large touch back headers in sub-drawers. |
| **Messaging & Channels** | Persisted messages; `160 B` LoRa text limit (`MAX_MSG_TEXT = 160`); per-DM delivery states (`DELIV_SENT`, `DELIV_DELIVERED`, `DELIV_FAILED`); RX Info sheet; quick replies; channel sender splitting. | Unified Chats list (channels, DMs, rooms), message bubbles, touch keyboard with emoji, quick replies, live byte counter. | **Phase 2a:** Split-pane Chats (`280 px` threads + `672 px` conversation), unified Channels/DMs/Rooms, DM-only `Delivered` state (channels use `Sent` / optional `Heard Repeated` via `RX_LOG_DATA`), RX Info sheet (RSSI populated via `RX_LOG_DATA` correlation where available, omitted/N/A if uncorrelated), Quick Replies, **dynamic per-thread UTF-8 byte counter** (`160 B` DM vs. `160 - prefix` channel), docked `220 px` QWERTY + Symbols keyboard (emoji tab in **Phase 2b**). |
| **Nodes & Repeaters** | Full 31-char names (`MAX_SENDER_NAME = 31`); `RepeaterAdminApp` (Login → Overview, Neighbours, Clients, Identity, Radio, Forward, Adverts + CLI). | List/Cards view; role icons; hops, last heard, distance, short ID; Node Detail (ping, trace, chat, map, QR code, block); Repeater Scan & Admin. | **Phase 2a:** Split-pane Nodes/Repeaters (`360 px` roster + `592 px` inspector), filter pills, List/Cards toggle, `QPainter` QR modal (no `Pillow`), `Ping / Trace Path`, CayenneLPP `Telemetry`, binary Repeater `Status` & `Neighbours`. **Phase 2b:** Repeater Remote CLI Console (using contact messages `txt_type == 1`, not `CLI_REPLY`). |
| **RF, Telemetry & Logs** | RF Monitor, Airtime, Discover, Spectrum overlays. | **Radios → LoRa** tab with meters and live signal graph; **Traffic** ring buffer (up to 2048 packets) + Packet Details. | **Phase 2a:** `STATS_RADIO` / `STATS_CORE` / `STATS_PACKETS` strip + `QPainter` Noise/RSSI/SNR sparkline + `Send Advert` + filterable `RX_LOG_DATA` stream + Packet Detail Drawer with byte-offset segment breakdown. |
| **Map & Desk Polish** | Offline XYZ PNG & PMTiles v3 maps; idle clock screensaver; WAV/MP3 alerts. | Offline/online maps with locate button, color themes, large Home dashboard clock & live cards. | **Phase 2a:** **Unified Home / Idle Desk Clock** + pre-generated WAV chimes via **`aplay`** with 1-tap mute + Dark theme.<br>**Phase 2b:** Pure-Qt `QPainter` cached slippy-tile **MapView** (compliant tile provider + `User-Agent` + LRU disk cap) + High-Contrast/Light themes. |

> **MCU-Only Features vs. Standard Companion Firmware Boundary:**  
> Full-band RF spectrum waterfall sweeps (`SX1262`/`LR1110` register scanning) and local MCU Wi-Fi/BT scanners require direct SPI/radio register access on the microcontroller. **Standard MeshCore Companion firmware** delivers host visibility via `PUSH_CODE_LOG_RX_DATA` (`RX_LOG_DATA`), `STATS_RADIO`, `STATS_CORE`, `STATS_PACKETS`, `TRACE_DATA`, `NEIGHBOURS_RESPONSE`, `STATUS_RESPONSE`, and `TELEMETRY_RESPONSE` (CayenneLPP).

### RF Packet Analysis via `meshcore_py` `MeshcorePacketParser` + Thin Segment Annotator

`meshcore_py` (`src/meshcore/meshcore_parser.py`, invoked automatically inside `reader.py` on every `PacketType.LOG_DATA` frame) already implements full MeshCore packet decoding and channel decryption. Porting `michaelhart/meshcore-decoder` in full would duplicate AES-128-ECB/HMAC work on every packet and risk diverging decoder behavior. Instead:

- **Consume `meshcore_py`'s parsed `RX_LOG_DATA` payload directly:**
  - Header & route type (`TC_FLOOD`, `FLOOD`, `DIRECT`, `TC_DIRECT`), payload type (`REQ`, `RESPONSE`, `TEXT_MSG`, `ACK`, `ADVERT`, `GRP_TXT`, `GRP_DATA`, `ANON_REQ`, `PATH`, `TRACE`, `MULTIPART`, `CONTROL`), and MeshCore v1.14 variable path encoding (`path_len` bits `7:6` hash-width selector + bits `5:0` hop count, resolved against the local SQLite/contact cache).
  - **Transport Codes:** `calc_transport_code` matches 2-byte transport codes via `HMAC-SHA256(scope_key, payload_type || pkt_payload)[:2]` against known scope keys (not plain unencrypted region/return-region integers).
  - **`GroupText (0x05)` Channel Decryption:** `MeshcorePacketParser` tracks synced channel secrets (seeded on `CMD_GET_CHANNEL`), validates channel hashes and 2-byte HMAC-SHA256 tags, decrypts via AES-128-ECB, and correlates logged packets via `findLogChannelMsg`.
  - **`Advert (0x04)` & Payload Decoding:** Extracts public key, timestamp, role, node name, and GPS coordinates.
- **Thin `src/meshdashboard/radio/packet_annotator.py`:** Informed by MIT-licensed `michaelhart/meshcore-decoder`, maps raw `RX_LOG_DATA` byte offsets into labeled segments (`header`, `transport_codes`, `path`, `payload_fields`) solely to render the **Packet Detail Drawer** table.

---

## 3. Standard MeshCore Integration, Transport & Concurrency Architecture

### Physical & Serial Wire Framing (USB Companion)

Standard MeshCore Companion firmware runs at **115200 baud, 8N1** over USB-CDC (`/dev/ttyACM*` on nRF52 / ESP32-S3) or USB-UART (`/dev/ttyUSB*` on CP210x / CH340 / CH9102):

- **Host → Radio (Inbound Frame):** `[0x3C ('<')] [len_lo] [len_hi] [payload...]` (2-byte little-endian length)
- **Radio → Host (Outbound Frame):** `[0x3E ('>')] [len_lo] [len_hi] [payload...]` (2-byte little-endian length)
- **Framing & DTR/RTS Caveats (`meshcore_py/serial_cx.py` & `meshcore.py`):**
  - `SerialConnection.handle_rx` resynchronizes on `0x3E` (discarding interleaved debug console text) and rejects frame lengths `> 300`, **with no frame CRC**. A stray `>` in debug output followed by two bytes reading `<= 300` can swallow subsequent bytes; `handle_rx` and packet parsing must be fuzz-tested.
  - `SerialConnection.MCSerialClientProtocol` applies `dtr`/`rts` in `connection_made` **after** `create_serial_connection` opens the port; Linux `pyserial` may still toggle DTR/RTS on open and reset ESP32 boards unless tested per board (and `-hupcl` evaluated in the Week-0 spike). Note also that `Auto` DTR probing in `MeshCore.create_serial` (`dtr=None`) can toggle DTR up to 3 times if a radio is slow to respond.
- **Stable Linux Addressing:** Always resolve and persist `/dev/serial/by-id/*` symlinks (falling back to `/dev/ttyACM*` and `/dev/ttyUSB*` only if absent) so USB replugs reconnect to the exact same path, paired with `/etc/udev/rules.d/99-meshcore.rules` (`303a`, `10c4`, `1a86`, `239a`, `2886`, `1915` → `GROUP="dialout", MODE="0660"`).

### Configurable Transports (`Phase 2a: USB Serial + TCP` | `Phase 3+: BLE`)

Using `meshcore_py`'s factory methods (`MeshCore.create_serial`, `MeshCore.create_tcp`, and later `MeshCore.create_ble`), **Settings → Connection** exposes a unified transport selector:

1. **USB Serial (Phase 2a):** Auto-detect toggle, detected port dropdown (`/dev/serial/by-id/*`) + `Refresh Ports`, baudrate (`115200`), DTR mode (`Auto` / `Deassert (False)` / `Assert (True)`).
2. **TCP (Phase 2a):** Configurable Host/IP and TCP Port (default `5000`) for radios/firmware builds that support Wi-Fi TCP companion mode (e.g., ESP32 Wi-Fi companion builds) or a `ser2net` serial-to-TCP bridge.
3. **Mock / Replay Mode (`--mock`):** CLI flag and transport option supporting **recorded real serial frame capture replay** (primary regression fixture) plus a minimal scripted stub for hardware-free UI development.
4. **Bluetooth LE (Phase 3+):** `bleak` Nordic UART scanner + PIN pairing, deferred behind the transport abstraction to avoid Phase 2a Pi 3B Wi-Fi/BT antenna coexistence and headless PIN pairing complexity.

### Reconnection Architecture (`meshcore_py` `ConnectionManager` Ownership)

To avoid two reconnect loops racing over the serial port or socket, **delegate active reconnection to `meshcore_py`'s built-in `ConnectionManager` (`auto_reconnect=True`)** and do **not** implement a competing reconnect state machine in `client.py`:

```mermaid
stateDiagram-v2
    [*] --> DISCONNECTED
    DISCONNECTED --> CONNECTING : Supervisor resolves USB / TCP target
    CONNECTING --> SYNCING : MeshCore.connect() OK -> EventType.CONNECTED
    CONNECTING --> DISCONNECTED : Open / AppStart failed
    SYNCING --> READY : DeviceQuery + NTP-gated Time + Contacts + Channels + Msg Drain
    READY --> READY : Push events + 30s Stats Poll (10s on RF view)
    READY --> CM_RECONNECTING : Link drop -> ConnectionManager (auto_reconnect=True)
    CM_RECONNECTING --> SYNCING : Retry OK -> _on_reconnect (send_appstart) -> CONNECTED(reconnected=True)
    CM_RECONNECTING --> DISCONNECTED : EventType.DISCONNECTED (max_attempts_exceeded=True)
```

1. **`ConnectionManager` Mechanics (`meshcore_py` v2.3.25):**
   - On unexpected disconnect, `ConnectionManager` retries up to `max_reconnect_attempts` (default `3`, configurable) with a flat 1-second delay (`asyncio.sleep(1)`), runs `_on_reconnect` (`commands.send_appstart(timeout=2)`), and emits `EventType.CONNECTED` (`{"connection_info": result, "reconnected": True}`).
   - `meshDashboard` subscribes to `EventType.CONNECTED` to run the post-connect sync sequence.
   - **Exhausted-Retry Supervisor:** Only when `EventType.DISCONNECTED` fires with `max_attempts_exceeded=True` (for example, USB unplugged longer than the retry window or device re-enumerated) does an outer supervisor tear down the exhausted `MeshCore` instance and enter slow port re-discovery / fresh `MeshCore.create_serial` or `create_tcp`. The outer supervisor must **never** run concurrently with `ConnectionManager`'s own retry loop.
   - **Silent Radio Reboot Detection:** Track `STATS_CORE.uptime` on every poll; if `uptime` decreases relative to the previous sample, treat it as a silent radio reboot and re-run the full post-connect sync sequence.

### Data Authority, NTP Time Sync & Command Concurrency Guardrails

1. **Contacts Source of Truth (Radio Database):**
   - The **radio's contact database is the authoritative source of truth**.
   - SQLite holds a local read-through cache/mirror populated via `CMD_GET_CONTACTS (4)` on every connect/reconnect and updated incrementally via `NEW_CONTACT`, `PATH_UPDATE`, and `CONTACT_DELETED` events.
   - Contact mutations (add contact, delete contact, reset path) execute against the radio first; SQLite updates only after radio confirmation.
   - Explicitly handle `CONTACTS_FULL`: surface a clear UI warning and provide a contact cleanup workflow to remove stale entries from the radio.
   - *(Open UX item for sign-off: decide whether overheard-advert nodes not saved on the radio appear under a `"Discovered (Unsaved)"` filter in `NodesView` or remain strictly in `RfLogsView`.)*
2. **NTP-Gated Time Synchronization (`CMD_SET_DEVICE_TIME (6)`):**
   - The Raspberry Pi uses NTP (`systemd-timesyncd`) as clock authority and updates the radio via `CMD_SET_DEVICE_TIME`.
   - **Safety Guardrail:** Push time **only when `timedatectl show -p NTPSynchronized --value` returns `yes`**. Never push an unsynced `fake-hwclock` boot time (the Pi 3B has no RTC) and never step the radio clock backwards past a safe threshold (prevents MeshCore advert and message replay-rejection corruption across peers).
   - Sync on connect/reconnect (when NTP-synced) and periodically (e.g., hourly); show a `"Clock unsynced"` badge in the top status bar when offline without NTP.
3. **Single `RadioCommandQueue` (Concurrency Fix):**
   - Because the MeshCore companion protocol has **no request IDs** (`_mesh_request_lock` in `meshcore_py` only serializes binary mesh requests, while plain commands wait via `wait_for_events` and share generic `OK`/`ERROR` responses), **every command** (post-connect sync, `CMD_SYNC_NEXT_MESSAGE` drain loop, `CMD_GET_CHANNEL` sweep, stats polling, user message sends, and repeater requests) must go through one serialized async `RadioCommandQueue`.
   - Pause background polling whenever user commands are queued.
4. **Initial Sync Sequence (on every `EventType.CONNECTED`):**
   - `SELF_INFO` (populated by `send_appstart` / `_on_reconnect`).
   - `CMD_DEVICE_QUERY (22)` → firmware version, model, dynamic `max_channels`.
   - `CMD_SET_DEVICE_TIME (6)` → **only if `NTPSynchronized == yes`**.
   - `CMD_GET_CONTACTS (4)` → refreshes SQLite read-through contact cache.
   - `CMD_GET_CHANNEL (31)` (`0 .. max_channels - 1`) → syncs channels and seeds `MeshcorePacketParser` secrets.
   - Loop `CMD_SYNC_NEXT_MESSAGE (10)` until `NO_MORE_MSGS` → drains queued offline DMs & channel messages.
5. **Steady-State Push & Polling Loop:**
   - **Async Push Subscriptions:** `MESSAGES_WAITING`, `CONTACT_MSG_RECV`, `CHANNEL_MSG_RECV`, `ACK`, `ADVERTISEMENT`, `NEW_CONTACT`, `PATH_UPDATE`, `CONTACT_DELETED`, `CONTACTS_FULL`, `RX_LOG_DATA`, `TRACE_DATA`, `STATUS_RESPONSE`, `TELEMETRY_RESPONSE`, `PUSHED_TELEMETRY`, `NEIGHBOURS_RESPONSE`, `LOGIN_SUCCESS`/`LOGIN_FAILED`. *(Note: `EventType.CLI_REPLY` code `29` is for the **local** radio's CLI; remote repeater CLI responses in Phase 2b arrive as contact messages with `txt_type == 1`.)*
   - **Periodic Telemetry Poll:** `CMD_GET_STATS (56)` (`STATS_TYPE_CORE`, `STATS_TYPE_RADIO`, `STATS_TYPE_PACKETS`) + `CMD_GET_BATT_AND_STORAGE (20)` every **30 s** by default (tightened to **10 s** only while `RfLogsView` is visible). *(Note: `raw_snr / 4.0` unscaling applies to `STATS_RADIO` / RX packet frames, not `CMD_GET_BATT_AND_STORAGE`.)*
   - **In-Flight DM Semantics:** If the link drops mid-send, mark pending unacknowledged DMs cleanly (either transition to `Failed` with 1-tap resend, or run bounded retry via `send_msg_with_retry` once reconnected, deduplicated by message timestamp/hash).

---

## 4. Raw SPI Registers & Official KISS Modem Firmware Evaluation

- **Raw SPI Registers on Standard Companion Firmware:** Confirmed in [`meshcore-dev/MeshCore` `examples/companion_radio/MyMesh.cpp`](https://github.com/meshcore-dev/MeshCore/blob/main/examples/companion_radio/MyMesh.cpp) that the 66 companion opcodes (`CMD_APP_START` through `CMD_RUN_CLI_COMMAND`) do **not** expose direct `SX1262`/`LR1110` SPI register reads or frequency-stepped RSSI sweeps.
- **Official MeshCore KISS Modem Firmware ([`docs/kiss_modem_protocol.md`](https://github.com/meshcore-dev/MeshCore/blob/main/docs/kiss_modem_protocol.md)):**
  - Uses standard KISS framing (`0xC0` FEND, `0xDB` FESC, `0xDC` TFEND, `0xDD` TFESC) at 115200 baud plus `SetHardware (0x06)` extensions including `SetRadio (0x09)`, `GetCurrentRssi (0x0D)`, `IsChannelBusy (0x0E)`, `GetNoiseFloor (0x10)`, `GetMCUTemp (0x14)`, `SetRxBoostedGain (0x20)`, `TxDone (0xF8)`, and `RxMeta (0xF9)`.
  - **Why Standard Companion stays primary in Phase 2:** KISS Modem is an L1/L2 raw TNC (`USB Serial` only) with no on-radio contact/channel storage, offline message queue, or MeshCore L3 routing—switching to KISS as primary would forfeit TCP/BLE support and require re-implementing the entire MeshCore L3 stack on the Pi.
  - **Future Roadmap Decision:** Keep a **KISS Modem RF Spectrum Scanner & Waterfall** module (using a secondary or switchable KISS-flashed USB dongle) deferred to **Phase 3+**.

---

## 5. Language, UI Stack & Threading Architecture for Pi 3B (64-bit, 1 GB RAM)

On a **1 GB RAM Raspberry Pi 3B** running 24/7 off microSD storage, keeping resident memory bounded and preventing event-loop stalls is critical.

| Stack Option | Est. App + UI RAM | Est. Total System RAM (64-bit Pi OS Lite) | MeshCore SDK Maturity | 24/7 Stability on 1 GB Pi 3B | Touch & Virtual Keyboard Effort | Verdict |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| **Python + `meshcore_py` + `PySide6-Essentials` (Widgets + `QPainter`, NO Addons/WebEngine)** | **~120–170 MB** | **~260–320 MB** est. (**`< 350 MB` pass threshold**, incl. `vc4-kms` CMA) | **Official upstream** (`meshcore_py`) | **Excellent** (validated via 72-hour soak test) | **Low–Medium** (QSS theme, `QScroller`, custom Qt QWERTY + `QPainter` sparklines) | **RECOMMENDED & SELECTED** |
| **Python (`meshcore_py` + FastAPI) + Chromium Kiosk** | ~380–520 MB | ~520–680 MB (tight) | Official upstream | Fair–Risky (Chromium cache/leak growth needs zram + periodic restarts) | Low (HTML/CSS/JS) | Rejected for 1 GB Pi 3B |
| **Python (`meshcore_py` + FastAPI) + WebKitGTK / Cog Kiosk** | ~200–280 MB | ~340–430 MB | Official upstream | Good (occasional Pi 3 VC4 WebKit quirks) | Low–Medium | Runner-up |
| **Python + GTK4 (`PyGObject`)** | ~80–130 MB | ~220–270 MB | Official upstream | Excellent | Medium–High (harder Windows dev loop & custom widgets) | Leanest Python native |
| **Go (`meshcore-go`) or Rust (`meshcore-rs`) + Native GUI** | **~40–90 MB** | **~180–230 MB** | Third-party | Excellent | High (ARM64 cross-compile + custom OSK polish) | Strong daemon; slower UI iteration |

> **Strict Packaging & Import Guardrail:** Depend strictly on **`PySide6-Essentials`** (`==6.7.3` on Bookworm; `==6.12.1` on Trixie)—**never** install the `PySide6` meta-package (which pulls in `PySide6_WebEngine`, `PySide6_Addons`, and `PySide6_Pdf`). Never import `QtWebEngineWidgets` or `QtMultimedia` (which requires `PySide6-Addons` + FFmpeg). Enforce this in CI and `install.sh` post-install checks.

### Threading Model, Event-Loop Safety & Storage Resilience

- **Single UI + Async Main Thread:** PySide6 Qt Widgets + `qasync` + `meshcore_py` asyncio run on the main thread.
- **Dedicated SQLite Writer Thread:** Offload all SQLite writes/pruning to a background writer thread with a bounded queue, batching commits every **1–2 seconds** (`PRAGMA journal_mode=WAL;`, `PRAGMA synchronous=NORMAL;`) so microSD `fsync` stalls never freeze touch input or serial RX parsing.
- **Worker ThreadPool (Phase 2b+):** Run tile PNG decoding and any heavy image/crypto work on `QThreadPool` rather than the `qasync` thread.
- **No Nested Event Loops:** Strictly forbid `QDialog.exec()` and `QMessageBox.exec()`; always use non-blocking `.open()` + signals to avoid `qasync` re-entrancy deadlocks.
- **Touch Kinetic Scrolling:** Configure `QScroller.grabGesture(..., QScroller.TouchGesture)` on all scrollable views (Qt Widgets do not provide kinetic touch scrolling by default).
- **SD Wear & Corrupt-DB Recovery:** Enforce retention caps by **both row count and DB file size** (e.g., 5,000 RF packets / max DB MB); on startup corruption (`sqlite3.DatabaseError`), rename the corrupt DB aside (`*.corrupt.<ts>`), recreate a clean schema, and resync contacts/channels/messages from the radio. Cap `systemd-journald` (`SystemMaxUse` or `Storage=volatile`) and recommend high-endurance microSD cards.

---

## 6. `1024×600` Screen Layout & UX Specification (`MDS-7B02`)

- **Touch Ergonomics:** Minimum `48×48 px` touch targets (`56–64 px` for rail & primary actions); Dark Desk Theme (`#0F1419` canvas, `#171F26` cards, `#23303C` borders) in Phase 2a, with High-Contrast Dark and Light themes deferred to Phase 2b.
- **Audio & Idle Behavior:** Pre-generated WAV chimes played via **`aplay`** subprocess with a 1-tap mute button in the top bar (avoiding `QtMultimedia` / `PySide6-Addons`). Because HDMI panels rarely expose software backlight dimming, idle timeout transitions `HomeView` into a unified dimmed/dark **Idle Desk Clock** presentation (plus optional DPMS output blanking via `wlopm`/`wlr-randr` if supported by `cage`), waking immediately on tap or incoming DM.
- **Docked Keyboard Viewport Math:** With the `44 px` top status bar and `220 px` docked keyboard open, `336 px` of vertical height remains (`600 - 44 - 220`), leaving `~184 px` (~2–3 message bubbles) once the thread header, composer, and quick-reply strip are subtracted. When open, the keyboard spans the full **`952 px`** workspace width (rather than squeezing into the `672 px` conversation pane) so keys maintain `>= 48 px` touch targets; usability is validated in the Week-0 spike.

```text
┌──────────────────────────────────────────────────────────────────────────────┐
│ [72px] │ [TOP STATUS BAR — 952px × 44px]                                     │
│  LEFT  │  View Title │ [● USB/TCP] │ Freq · NF -114dBm │ 🕒/🔊 │ 15:10       │
│  RAIL  ├─────────────────────────────────────────────────────────────────────┤
│        │                                                                     │
│  🏠    │                 MAIN WORKSPACE (952px × 556px)                      │
│  Home  │                                                                     │
│        │  • Home (2a): Unified Desk Clock + 4 Live Cards + Idle Clock Mode   │
│  💬 3  │  • Chats (2a): [280px Threads] │ [672px Bubbles + Replies + Dyn B]  │
│  Chats │  • Nodes (2a): [360px Roster]  │ [592px Detail / LPP / Status / QR] │
│        │  • RF/Logs (2a): [Meters & Sparkline] + [Decoded Stream + Drawer]   │
│  📡 2  │  • Map (2b): [Pure-Qt Cached Tile Map + Node Pins + Callout]        │
│  Nodes │  • Settings (2a): [USB/TCP, Radio, Replies, Audio/Idle, Storage]    │
│        │                                                                     │
│  📊    │  • Transient tap-to-open Notice Banner slides over Top Status Bar   │
│  RF    │    for 5s on incoming DM or new advert                              │
│        │  • Docked 220px Built-in Qt QWERTY + Symbols Keyboard (952px wide)  │
│  🗺️    │    (plus automatic USB/BT hardware keyboard passthrough; Emoji 2b)  │
│ Map(2b)│                                                                     │
│        │                                                                     │
│  ⚙️    │                                                                     │
│  Set   │                                                                     │
└────────┴─────────────────────────────────────────────────────────────────────┘
```

### View-by-View Functional Specification

1. **Home & Idle Desk Clock (`HomeView` — Phase 2a):** Unified screen combining the hero clock (`HH:MM`, date, local node name, short key, radio parameters), 2×2 tappable summary cards (**Messaging**, **Nodes & Repeaters**, **RF Health**, **Connection & Queue**), quick buttons (`Send Flood Advert`, `Sync Now`, `Open Chats`, `Sleep Clock`), and the full-screen dimmed Idle Clock mode.
2. **Messaging & Channels (`ChatsView` — Phase 2a):**
   - Left (`280 px`): `All` / `Channels` / `DMs` filter pills, thread list with unread badges, `+ Add Channel` dialog (name + 16-byte key generator/hex/base64 + warning against all-zero secrets).
   - Right (`672 px`): Thread header + path indicator; scrollable bubbles (`QScroller`) with delivery states (**DMs:** `Sent`, `Delivered` on `ACK`, `Failed` on drop/timeout with tap-to-resend; **Channels:** `Sent`, plus optional `Heard Repeated` if echoed in `RX_LOG_DATA`); tap bubble for **RX Info** sheet (SNR, RSSI via `RX_LOG_DATA` correlation where available or N/A, hops, flood/direct, timestamp); collapsible **Quick Replies** strip; composer with **dynamic per-thread UTF-8 byte counter** (`160 B` DM; `160 - len(f"{node_name}: ".encode("utf-8"))` channel, clamped at UTF-8 char boundaries) + `220 px` docked QWERTY + Symbols keyboard (emoji tab in Phase 2b).
3. **Nodes, Neighbors & Repeaters (`NodesView` — Phase 2a, Remote CLI in Phase 2b):**
   - Left (`360 px`): Filter pills (`All`, `Companions`, `Repeaters`, `Rooms`, `Recent`), sort selector, List/Cards toggle, `CONTACTS_FULL` warning banner & stale-contact removal action.
   - Right (`592 px`): Tabbed inspector:
     - **Overview (2a):** Full 31-char name, pubkey + scannable **`QPainter` QR Code** modal (no `Pillow`), role badge, path/hops + `Reset Path` (mutates radio first), distance/bearing, `Open Chat`, `Ping / Trace Path`, `Request Telemetry`. (`Show on Map` enabled in Phase 2b.)
     - **Telemetry & Neighbours (2a):** Decoded CayenneLPP sensor cards + `Fetch Neighbours` table.
     - **Repeater Admin (2a Status / 2b Remote CLI):** Guest/Password login bar and `Request Status` (uptime, battery, noise floor, airtime, queue/packet counts) in Phase 2a; interactive **Remote CLI Console** (correlating `txt_type == 1` contact messages, *not* `CLI_REPLY`) deferred to Phase 2b. *(Default policy: do not persist repeater passwords to disk unless explicitly opted in with `0600` file permissions.)*
4. **RF, Packet & Telemetry Logs (`RfLogsView` — Phase 2a):**
   - Top (`150 px`): Radio params, Noise Floor, Last RSSI/SNR, TX/RX Airtime, RX/TX/Flood/Direct/Error counts, large `Send Advert` button, and custom `QPainter` **Live Signal Sparkline**.
   - Bottom (`406 px`): Filter chips (`All`, `RF Raw`, `Adverts`, `Messages`, `Traces`, `Telemetry`, `System`), `Pause`, `Clear`, `Export CSV`, decoded live stream table (`MAX_LOG_ROWS = 1000`), and slide-over **Packet Detail Drawer** powered by `MeshcorePacketParser` + `packet_annotator.py`.
5. **Node Map (`MapView` — Phase 2b):** Pure-Qt `QPainter` slippy-tile canvas (`QThreadPool` decoding, LRU disk cache cap, offline `z/x/y.png` pack support, compliant online tile provider with explicit `User-Agent` and no bulk prefetching), color-coded node pins, touch pan + `+`/`-` zoom + `Locate Self`, and tap-pin callout card.
6. **Settings (`SettingsView` — Phase 2a):**
   - **Connection:** Transport selector (`USB Serial` / `TCP` in 2a; `BLE` in 3+), USB port dropdown (`/dev/serial/by-id/*`) + Refresh + DTR mode, TCP host/port, Connect/Reconnect.
   - **Radio & Node:** Local node name, desk lat/lon, radio summary, `Send Advert`, `Sync Clock` (shows NTP sync status).
   - **Messaging / Display / Audio / Storage:** Quick Replies editor, Idle Clock timeout, HDMI `aplay` chime toggle + test button, SQLite retention caps (and optional touch PIN lock for Settings/destructive actions if enabled).

---

## 7. Upgrades & Maintenance Strategy (Replacing In-GUI Update Manager)

- **Why In-GUI Self-Updating Is Deferred to Phase 3+:** Running unpinned `pip install --upgrade` or `git pull` inside a live kiosk process on microSD risks power-loss venv corruption, breaking API drift from `meshcore_py`, and crash-looping `systemd` into `StartLimitBurst`—leaving a headless appliance on a black screen with no GUI left to recover.
- **Phase 2a Upgrade Workflow (`install.sh --upgrade` over SSH):**
  - Keep `/opt/meshdashboard` **root-owned** (read-only to the kiosk service user).
  - Run `sudo /opt/meshdashboard/install.sh --upgrade` over SSH to pull verified tags/commits, install dependencies strictly from pinned, **hashed OS-specific lockfiles** (`requirements-bookworm.txt` or `requirements-trixie.txt`), verify `PySide6_WebEngine`/`PySide6_Addons` exclusion, and cleanly restart `meshdashboard.service`.
- **Phase 3+ Prerequisites for In-GUI Updates:** Atomic A/B virtual environments, post-boot health check with automatic rollback to the previous working venv, and release-pinned manifests.

---

## 8. Raspberry Pi 3B OS, Kiosk & Hardware Deployment Plan

Phase 2a packages turnkey lifecycle scripts and templates—root-level `install.sh` and `uninstall.sh`, unit/rule assets under `deploy/pi3b/`, and `docs/RASPBERRY_PI_SETUP.md`:

- **OS Baseline (Bookworm or Trixie `aarch64`):** 64-bit Raspberry Pi OS Lite to save ~150–200 MB RAM vs. Desktop.
- **Automated OS-Aware `PySide6-Essentials` Selection:** Because `PySide6-Essentials` ships `manylinux_2_31_aarch64` (`<3.13`, last release `6.7.3`) for Bookworm (glibc 2.36, Python 3.11) and `manylinux_2_39_aarch64` (`>=3.10`, `6.8+` / `6.12.1`) for Trixie (glibc 2.41, Python 3.13), `install.sh` automatically inspects `/etc/os-release` (`VERSION_CODENAME`), `ldd --version`, and Python version during pre-flight and installs the matching hashed lockfile (`requirements-bookworm.txt` or `requirements-trixie.txt`), failing loudly on unsupported OS/glibc/Python combinations.
- **Kiosk Compositor & `systemd` (`deploy/pi3b/meshdashboard.service`):**
  - Launches `cage -s -- /opt/meshdashboard/.venv/bin/meshdashboard --fullscreen` on `tty1` (**no X11/`openbox` fallback in Phase 2**).
  - Configures `WatchdogSec` with periodic `sd_notify` heartbeats from the main event loop so hung kiosk sessions restart automatically.
- **`MDS-7B02` Display, Touch, Audio & Power Budget:**
  - Explicit `1024×600@60Hz` KMS/cmdline fallback (`video=HDMI-A-1:1024x600M@60`) if EDID is missed; USB capacitive touch via `libinput`.
  - **Audio Verification:** `dtparam=audio=on` enables the Pi's **analog/PWM** audio (`bcm2835`), *not* KMS HDMI audio (`vc4-kms-v3d`). `install.sh` and the Week-0 spike will verify the active ALSA sink (`aplay -l`), confirm whether `MDS-7B02` speakers use HDMI or 3.5 mm input, and verify forced-mode HDMI audio infoframes.
  - **Power Budget:** Document the Pi 3B's shared ~1.2 A USB budget (LAN9514); power the `MDS-7B02` from an adequate supply and check `vcgencmd get_throttled` for brownout/under-voltage flags during setup and diagnostics.
- **Hardware Permissions, Storage & Stability:**
  - `deploy/pi3b/99-meshcore.rules`: `udev` rules for `303a`, `10c4`, `1a86`, `239a`/`2886`/`1915` granting `GROUP="dialout", MODE="0660"`.
  - `zram-tools` (512 MB compressed swap), SQLite WAL + row/byte pruning + corrupt-DB startup recovery, `journald` size cap (`SystemMaxUse` or `Storage=volatile`), and high-endurance microSD recommendation. *(BlueZ/`bluetooth` group setup deferred to Phase 3+.)*

### One-Stop Installer (`install.sh`) & Separate Clean Uninstaller (`uninstall.sh`)

- **`install.sh`** (`set -euo pipefail`, idempotent, flags `--kiosk wayland|none`, `--upgrade`, `--user <name>`, `--install-dir <path>`, `--no-zram`, `--no-display-cfg`, `--yes`):
  1. **Pre-Flight Checks:** Verifies `aarch64` Linux, detects Bookworm vs. Trixie (`/etc/os-release`, `ldd --version`, Python version), checks `sudo`/root, network reachability, and free disk space; aborts clearly if OS/glibc/Python is unsupported.
  2. **System Packages:** Installs `apt` deps (`python3-venv`, `python3-pip`, `git`, `cage`, Qt6/EGL/libinput runtime libs, `alsa-utils`, `zram-tools`).
  3. **Root-Owned App & Locked Venv:** Clones/syncs into `/opt/meshdashboard` (owned by `root`, readable by service user), creates `/opt/meshdashboard/.venv`, installs from `requirements-bookworm.txt` or `requirements-trixie.txt` (pinned `meshcore` + `PySide6-Essentials`), and asserts `PySide6_WebEngine`, `PySide6_Addons`, and `QtMultimedia` are **absent**.
  4. **Permissions & Config:** Adds service user to `dialout`, `video`, `input`, `render`, and `audio`; installs `99-meshcore.rules`; appends delimited `# BEGIN/END MESHDASHBOARD` blocks (with backups) for `MDS-7B02` display/audio, `zram-tools`, and `journald` caps.
  5. **Systemd & Manifest:** Installs `meshdashboard.service` (with `WatchdogSec`), starts it, writes `/etc/meshdashboard/install-manifest.env`, and prints status/log commands.
- **`uninstall.sh`** (flags `--purge-data`, `--remove-packages`, `--yes`): reads `/etc/meshdashboard/install-manifest.env`, stops/removes `meshdashboard.service` and `99-meshcore.rules`, strips only `# BEGIN/END MESHDASHBOARD` config blocks, deletes `/opt/meshdashboard` and `/etc/meshdashboard/`, and **preserves user data (`~/.config/meshdashboard`, `~/.local/share/meshdashboard`) by default** unless `--purge-data` is passed.

---

## 9. Proposed Phase 2 Project Layout, Week-0 Spike & Verification Plan

```text
meshDashboard/
├── LICENSE                              # Explicit project license (MIT/Apache-2.0; zero GPL wadamesh code)
├── pyproject.toml                       # Package metadata, pytest config, CLI entrypoint, repo URL
├── requirements-bookworm.txt            # Hashed lockfile: PySide6-Essentials==6.7.3 + pinned meshcore
├── requirements-trixie.txt              # Hashed lockfile: PySide6-Essentials==6.12.1 + pinned meshcore
├── README.md                            # Quickstart (dev + --mock + Pi 3B install)
├── install.sh                           # OS-aware one-stop idempotent installer & --upgrade runner
├── uninstall.sh                         # Separate data-safe clean uninstaller
├── docs/
│   ├── PHASE1_DISCOVERY_AND_PLAN.md     # This revised Phase 1 review document
│   └── RASPBERRY_PI_SETUP.md            # 64-bit Bookworm/Trixie Lite, MDS-7B02, cage, udev, zram guide
├── deploy/pi3b/
│   ├── meshdashboard.service            # systemd cage Wayland fullscreen kiosk service + WatchdogSec
│   └── 99-meshcore.rules                # udev permissions for ESP32/CP210x/CH340/nRF52 radios
├── src/meshdashboard/
│   ├── __init__.py
│   ├── main.py                          # CLI (--fullscreen, --mock, --replay, --port, --db) & qasync + sd_notify
│   ├── config.py                        # AppConfig dataclass + JSON settings persistence
│   ├── models.py                        # Domain models (Node, Channel, Message, RfPacket, RadioStats, Telemetry)
│   ├── audio.py                         # Pre-generated WAV chime player via aplay subprocess + mute
│   ├── storage/database.py              # Dedicated writer thread, SQLite WAL, corrupt-DB recovery, ring-buffer pruning
│   ├── radio/
│   │   ├── transport.py                 # TransportConfig (USB Serial, TCP; BLE in 3+), /dev/serial/by-id discovery
│   │   ├── command_queue.py             # Single serialized RadioCommandQueue (prevents OK/ERROR cross-talk)
│   │   ├── packet_annotator.py          # Thin byte-offset segment annotator over MeshcorePacketParser output
│   │   ├── client.py                    # MeshCore wrapper using ConnectionManager + NTP-gated time + reboot detection
│   │   ├── mock_client.py               # Recorded real serial capture replay + minimal dev stub
│   │   └── controller.py                # QObject signal/slot bridge between radio, DB writer thread, and UI
│   └── ui/
│       ├── theme.py                     # Dark Desk QSS theme (High-Contrast/Light in Phase 2b)
│       ├── main_window.py               # 1024x600 shell: left rail, status bar (NTP badge), notice banner
│       ├── widgets/
│       │   ├── touch_keyboard.py        # Docked 220px QWERTY/Symbols Qt touch keyboard (952px wide; Emoji 2b)
│       │   ├── sparkline.py             # QPainter Noise Floor / RSSI / SNR sparkline widget
│       │   ├── tile_map.py              # [Phase 2b] Pure-Qt QPainter slippy-tile map + QThreadPool + LRU cache
│       │   └── qr_dialog.py             # Scannable QR code modal drawn directly via QPainter (no Pillow)
│       └── views/
│           ├── home_view.py             # Unified Hero/Idle Desk Clock + 4 live metric cards + quick actions
│           ├── chats_view.py            # Split-pane threads, bubbles, RX info, quick replies, dynamic byte counter
│           ├── nodes_view.py            # Roster, detail, trace/LPP, Repeater Status/Neighbours (Remote CLI in 2b)
│           ├── rf_logs_view.py          # Radio meters, sparkline, decoded RF log + Packet Detail drawer
│           ├── map_view.py              # [Phase 2b] Tile map wrapper, node pin callouts, zoom/locate controls
│           └── settings_view.py         # USB/TCP connection, radio, replies, display/audio, storage
└── tests/
    ├── fixtures/captures/               # Recorded real serial companion captures for replay testing
    ├── test_database.py                 # SQLite WAL, batched writer, dedup, ring-buffer pruning, corrupt recovery
    ├── test_packet_annotator.py         # MeshcorePacketParser + byte-offset segment annotations + fuzzing
    ├── test_transport_and_queue.py      # /dev/serial/by-id discovery, TCP config, RadioCommandQueue, NTP gate
    ├── test_replay_controller.py        # Recorded-capture replay, ConnectionManager reconnect, reboot detection
    └── test_ui_smoke.py                 # Headless Qt (offscreen) 1024x600 smoke tests + no-WebEngine/Addons check
```

### Verification Plan (3 Required Gates)

1. **Gate 1 — Week-0 Hardware Spike (Real Pi 3B + `MDS-7B02` + Target Radios, Before UI Buildout):**
   - Measure idle RSS of `cage` + minimal `PySide6-Essentials` window on Bookworm/Trixie (`free -m` + `ps`).
   - Check `MDS-7B02` EDID, verify `video=HDMI-A-1:1024x600M@60` fallback, confirm touch point count/accuracy via `libinput debug-events`, and measure `QScroller` touch scroll smoothness.
   - Verify `aplay -l` / `speaker-test` to confirm whether `MDS-7B02` built-in speakers take HDMI KMS audio or require 3.5 mm analog audio, and confirm forced-mode HDMI audio works.
   - Check `vcgencmd get_throttled` under load with radio + display attached to validate power margin.
   - Test DTR/RTS open behavior (`dtr=False`, `dtr=None`, `-hupcl`) on each target radio board (nRF52 USB-CDC and ESP32 CP210x/CH340) to confirm no unintended resets on connect.
   - Prototype `ChatsView` at `1024×600` with the `220 px` docked keyboard open to validate bubble viewport readability (`~184 px`).
2. **Gate 2 — Automated & Failure-Mode Suite (`pytest`):**
   - SQLite WAL/batched-writer/byte-cap pruning and corrupt-DB startup recovery; `MeshcorePacketParser` + `packet_annotator.py` vectors; `RadioCommandQueue` serialization; dynamic per-thread UTF-8 byte counter + character-boundary clamping; NTP-gated `CMD_SET_DEVICE_TIME` suppression; fuzz testing of `SerialConnection.handle_rx` and packet parsing with random/truncated bytes and stray `0x3E` markers; recorded-capture replay; CI assertion that `PySide6_WebEngine`, `PySide6_Addons`, and `QtMultimedia` are absent; headless `QT_QPA_PLATFORM=offscreen` `1024×600` UI smoke tests.
3. **Gate 3 — Hardware, Soak & Lifecycle Verification:**
   - Pi 3B `MDS-7B02` checklist: USB hot-unplug/replug (`> 5 s` recovery after `ConnectionManager` exhausts retries), silent radio reboot (`uptime` reset detection), real USB + TCP messaging/ACK/telemetry/neighbours, `RX_LOG_DATA` decoding, `aplay` chimes, `cage` `WatchdogSec` recovery, and **72-hour continuous soak test** confirming `< 350 MB` steady-state RAM with bounded RSS growth.
   - Clean `install.sh` run on both Bookworm and Trixie 64-bit Lite (validating OS-aware `PySide6-Essentials` pinning), idempotent re-run + `--upgrade`, and clean `uninstall.sh` run (data-preserving default and `--purge-data`).

---

## Team Review Sign-Off Checklist

Reviewers, please confirm or resolve the remaining open items before Phase 2a implementation begins:
- [ ] **Stack & OS Automation:** Python + `meshcore_py` + `PySide6-Essentials` ONLY (`6.7.3` Bookworm / `6.12.1` Trixie auto-detected in `install.sh`, hashed lockfiles, no `WebEngine`/`Addons`/`QtMultimedia`/`Pillow`) + `cage` Wayland kiosk + `WatchdogSec`
- [ ] **Phased Scope:** Phase 2a (USB Serial + TCP, unified Home/Idle Clock, Chats, Nodes `Status`/`Telemetry`/`Neighbours`/QR, RF Logs, `install.sh`/`uninstall.sh`); Phase 2b (Tile Map, Repeater Remote CLI `txt_type=1`, extra themes/emoji); Phase 3+ (BLE, In-GUI Updater, KISS Spectrum Scanner)
- [ ] **Protocol & State Ownership:** `meshcore_py` `ConnectionManager` owns active reconnect, single `RadioCommandQueue` serializes commands, `MeshcorePacketParser` handles packet decoding, radio database is contact authority (`CONTACTS_FULL` handled), NTP-gated `CMD_SET_DEVICE_TIME`
- [ ] **Verification Gates:** Week-0 hardware spike on Pi 3B + `MDS-7B02` + target radios, failure-mode/fuzz suite, and 72-hour soak test (`< 350 MB` RSS)
- [ ] **Open Sign-Off Decisions (3 minor items):**
  1. Choose project **`LICENSE`** (e.g., MIT/Apache-2.0 with zero `wadamesh` code, or GPL-3.0).
  2. Decide whether overheard-advert nodes not saved on the radio appear under a `"Discovered (Unsaved)"` filter in `NodesView` or remain strictly in `RfLogsView`.
  3. Decide whether `SettingsView` and destructive radio actions need an optional touch PIN lock for shared desk environments.
