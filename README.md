# meshDashboard — Raspberry Pi 3B MeshCore Touch Desk Dashboard

> **Project Status: Phase 1 Complete (Under Team Review)**
>
> Phase 1 research, architecture, hardware/OS evaluation, and UI/UX specification are complete and ready for team review. **Phase 2 application code has not started yet.**
>
> **Full Team Review Document:** [`docs/PHASE1_DISCOVERY_AND_PLAN.md`](docs/PHASE1_DISCOVERY_AND_PLAN.md)

---

## Overview

`meshDashboard` is a touch-first **MeshCore Companion** desk dashboard built for a **Raspberry Pi 3B** (64-bit ARMv8, 1 GB RAM, Wi-Fi & Ethernet) paired with a **7-inch 1024×600 IPS capacitive touchscreen** (`MDS-7B02`) and a radio running **standard MeshCore Companion firmware**.

Its UX and domain workflows draw from three community references:
- [`ALLFATHER-BV/wadamesh`](https://github.com/ALLFATHER-BV/wadamesh) — 160-byte LoRa composer limits, delivery states, message RX info sheets, quick replies, correlated repeater remote admin (`Login`, `Overview`, `Neighbours`, `CLI`), and idle clock screensaver.
- [`cvhviz/CAIRN`](https://github.com/cvhviz/CAIRN) — left-side icon rail navigation with unread/advert badges, color-coded status bar, transient tap-to-open notice banners, node role cards & QR sharing, live RF signal/traffic inspection, and desk dashboard clock.
- [`michaelhart/meshcore-decoder`](https://github.com/michaelhart/meshcore-decoder) — pure-Python port (using `pycryptodome` + stdlib `hashlib`/`hmac`) for decoding overheard `RX_LOG_DATA` RF packets, MeshCore v1.14 multi-byte path hashes, region transport codes, `GroupText` channel decryption, and byte-level segment inspection.

---

## Locked-In Architecture & Stack

| Component | Decision |
| :--- | :--- |
| **Target Hardware** | Raspberry Pi 3B (64-bit, 1 GB RAM) + `MDS-7B02` 7" `1024×600` capacitive touchscreen |
| **Firmware Target** | Standard MeshCore Companion firmware |
| **Language & Core SDK** | Python 3.11+, official [`meshcore_py`](https://github.com/meshcore-dev/meshcore_py), `qasync`, `sqlite3`, `pycryptodome`, `qrcode` + `Pillow` |
| **UI Framework** | Native Qt6 (`PySide6` Widgets + custom `QPainter` sparklines & slippy-tile map — **no `QtWebEngine`**) |
| **OS & Kiosk Stack** | 64-bit Raspberry Pi OS Lite + `cage` single-app Wayland compositor at `1024×600` via `systemd` (`xinit` + `openbox` fallback) + `zram-tools` |
| **Transports (Configurable in Settings)** | **USB Serial** (auto-detect `/dev/serial/by-id/*` + configurable DTR/RTS), **Bluetooth LE** (`bleak` Nordic UART scanner + PIN), **TCP** (Wi-Fi / `ser2net`), plus `--mock` hardware-free simulator |
| **Repository & Updater Target** | [`https://github.com/Dhovin/meshDashboard`](https://github.com/Dhovin/meshDashboard) |
| **Deployment & Lifecycle** | Robust one-stop `install.sh` (idempotent apt/venv/udev/BlueZ/zram/systemd/HDMI setup) and separate data-safe `uninstall.sh` |

---

## Planned Phase 2 Capabilities

1. **Messaging & Channels:** Split-pane unified Channels, DMs, and Room Servers; delivery state tracking (`Sent`, `Delivered`, `Failed`); tap-to-open RX metadata (SNR, RSSI, hops, flood/direct); one-tap Quick Replies; `0/160 B` UTF-8 byte counter; docked `220px` built-in Qt QWERTY touch keyboard (plus USB/BT keyboard passthrough).
2. **Nodes, Neighbors & Repeaters:** Filterable node/repeater/room roster with role badges, hop counts, SNR/RSSI, last heard, distance/bearing, scannable contact QR codes, `Ping / Trace Path`, decoded CayenneLPP telemetry, Neighbours table, and **Repeater Admin** (Guest/Password login, `Status`, and interactive remote CLI console).
3. **RF, Packet & Telemetry Logs:** Real-time `STATS_CORE` / `STATS_RADIO` / `STATS_PACKETS` meters, `QPainter` Noise Floor / RSSI / SNR sparkline, large `Send Advert` action, filterable `RX_LOG_DATA` stream with decoded `Advert`/`GroupText`/`Trace`/`Ack`/`Control` payloads, and a byte-segment **Packet Detail Drawer**.
4. **Pure-Qt Cached Tile Map:** `QPainter` slippy-tile map with disk caching and offline tile folder support (zero browser overhead), plotting local and GPS-reporting nodes with touch pan/zoom and callout cards.
5. **Desk & Maintenance Polish:** Fullscreen dimmed **Idle Desk Clock** screensaver (wakes on touch or incoming DM), subtle **HDMI speaker chimes** with one-tap mute, SQLite persistence with bounded ring-buffer pruning, an **In-GUI Update Manager** (`meshcore_py`, core dependencies, and `Dhovin/meshDashboard` repo check/pull/restart), and turnkey **one-stop `install.sh` / separate `uninstall.sh`** lifecycle scripts.

---

## Future Roadmap (Phase 3+)

- **Official MeshCore KISS Modem Firmware RF Spectrum Scanner:** Optional secondary/switchable backend using [`docs/kiss_modem_protocol.md`](https://github.com/meshcore-dev/MeshCore/blob/main/docs/kiss_modem_protocol.md) (`SetHardware 0x06` extensions: `SetRadio`, `GetCurrentRssi`, `IsChannelBusy`, `GetNoiseFloor`) to provide a live frequency-sweep waterfall and channel-busy meter via a dedicated KISS-flashed USB radio.
