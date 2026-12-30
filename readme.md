# Aarnik — App Releases

Central public release repository for **[Aarnik](https://aarnik.org)** client applications, companion tools, and edge services.

Browse and download all builds from the unified portal at **[releases.aarnik.org](https://releases.aarnik.org)** or directly from the [GitHub Releases](https://github.com/Dr-Anonymous/App-Releases/releases) page.

---

## 📱 Mobile Applications (Android)

### OrthoLink — [ortho.life](https://ortho.life)
Core clinical app for clinicians. View appointments, patient records, and consultation notes on the go.
*   **Release Tag**: `OrthoLink-v*`
*   **Latest Manifest**: [`OrthoLink-Latest`](https://github.com/Dr-Anonymous/App-Releases/releases/tag/OrthoLink-Latest) (`latest.json`)
*   **Update Logic**: Automatic OTA check on startup.

### WhatsAuto — [ortho.life](https://ortho.life)
Communication bridge automating patient notifications, reminders, and clinic messaging workflows.
*   **Release Tag**: `WhatsAuto-v*`
*   **Latest Manifest**: [`WhatsAuto-Latest`](https://github.com/Dr-Anonymous/App-Releases/releases/tag/WhatsAuto-Latest) (`latest.json`)
*   **Update Logic**: Automatic OTA check on startup.

### OrthoDirect — [ortho.life](https://ortho.life)
Smart SMS-triggered call-redirect app for reception and secondary phone routing.
*   **Release Tag**: `OrthoDirect-v*`
*   **Latest Manifest**: [`OrthoDirect-Latest`](https://github.com/Dr-Anonymous/App-Releases/releases/tag/OrthoDirect-Latest) (`latest.json`)
*   **Update Logic**: Automatic OTA check on startup.

### OrthoBell — [ortho.life](https://ortho.life)
Smart clinic calling bell and full-screen buzzer companion for secretaries and attendants. Receives real-time alerts when a consultation completes in OrthoLife.
*   **Release Tag**: `OrthoBell-v*`
*   **Latest Manifest**: [`OrthoBell-Latest`](https://github.com/Dr-Anonymous/App-Releases/releases/tag/OrthoBell-Latest) (`latest.json`)
*   **Update Logic**: Automatic OTA check on startup.

### LogicRemote — [logicremote.aarnik.org](https://logicremote.aarnik.org)
Landscape multi-touch Mackie Control Universal (MCU) volume fader controller for Logic Pro and MainStage over local Wi-Fi. Auto-discovers the Mac bridge via mDNS/Bonjour (`_logicbridge._tcp`) with manual IP fallback.
*   **Release Tag**: `LogicRemote-v*`
*   **Latest Manifest**: [`LogicRemote-Latest`](https://github.com/Dr-Anonymous/App-Releases/releases/tag/LogicRemote-Latest) (`latest.json`)
*   **Companion App**: Pairs with **LogicBridge** on macOS.

---

## 💻 Desktop Tools (macOS)

### OrthoLife OP (macOS) — [ortho.life](https://ortho.life)
Native universal macOS (`arm64` + `x86_64`) desktop client for OrthoLife OP with menu/dock badge support and background launch monitoring.
*   **Latest Build**: [Download OrthoLifeOP.zip](https://github.com/Dr-Anonymous/App-Releases/releases/download/OrthoLifeOP-Latest/OrthoLifeOP.zip)
*   **Release Tag**: `OrthoLifeOP-v*`
*   **Latest Manifest**: [`OrthoLifeOP-Latest`](https://github.com/Dr-Anonymous/App-Releases/releases/tag/OrthoLifeOP-Latest) (`latest-op-release.json`)

### LogicBridge (macOS) — [logicremote.aarnik.org](https://logicremote.aarnik.org)
Lightweight universal macOS (`arm64` + `x86_64`) menu-bar bridge daemon translating CoreMIDI MCU ports (`LogicRemoteAndroid In` / `LogicRemoteAndroid Out`) to a local WebSocket server (`_logicbridge._tcp`, port `8765`) for **LogicRemote** on Android.
*   **Latest Build**: [Download LogicBridge.zip](https://github.com/Dr-Anonymous/App-Releases/releases/download/LogicBridge-Latest/LogicBridge.zip)
*   **Release Tag**: `LogicBridge-v*`
*   **Latest Manifest**: [`LogicBridge-Latest`](https://github.com/Dr-Anonymous/App-Releases/releases/tag/LogicBridge-Latest) (`latest-bridge-release.json`)

### FirstThoughtUploader (macOS) — [firstthought.aarnik.org](https://firstthought.aarnik.org)
Native SwiftUI macOS uploader companion for extracting and uploading compact sermon audio for First Thought.
*   **Release Tag**: `FirstThoughtUploader-v*`
*   **Latest Manifest**: `FirstThoughtUploader-Latest` (`latest-firstthought-release.json`, `FirstThoughtUploader.zip`)
*   **Note**: Prior builds are still available under [`MorningTableUploader-Latest`](https://github.com/Dr-Anonymous/App-Releases/releases/tag/MorningTableUploader-Latest) until the first `FirstThoughtUploader-*` release is published.

---

## 🖥 Desktop & Edge Services (Windows)

### OrthoLife OP (Windows) — [ortho.life](https://ortho.life)
Standalone Windows desktop client for OrthoLife outpatient workflows.
*   **Latest Build**: [Download OrthoLifeOP-Win.zip](https://github.com/Dr-Anonymous/App-Releases/releases/download/OrthoLifeOP-Win-Latest/OrthoLifeOP-Win.zip)
*   **Release Tag**: `OrthoLifeOP-Win-v*`
*   **Latest Manifest**: [`OrthoLifeOP-Win-Latest`](https://github.com/Dr-Anonymous/App-Releases/releases/tag/OrthoLifeOP-Win-Latest) (`latest-op-win-release.json`)

### Supabase Local Edge — [lims.life](https://lims.life)
Local-first PostgreSQL replica, offline staff authentication, low-latency worklist API, and bidirectional delta sync with the cloud (`:3000`).
*   **Latest Build**: [Download SupabaseLocalEdge.zip](https://github.com/Dr-Anonymous/App-Releases/releases/download/SupabaseLocalEdge-Latest/SupabaseLocalEdge.zip)
*   **Release Tag**: `SupabaseLocalEdge-v*`
*   **Latest Release**: [`SupabaseLocalEdge-Latest`](https://github.com/Dr-Anonymous/App-Releases/releases/tag/SupabaseLocalEdge-Latest)

### Lab Machine Interface — [lims.life](https://lims.life)
Dedicated RS-232/TCP analyzer hardware gateway for ASTM 1381/1394 and HL7 v2.x with local SQLite buffering and circuit-breaker forwarding (`:3001`).
*   **Latest Build**: [Download LabMachineInterface.zip](https://github.com/Dr-Anonymous/App-Releases/releases/download/MachineInterface-Latest/LabMachineInterface.zip)
*   **Release Tag**: `LabMachineInterface-v*`
*   **Latest Release**: [`MachineInterface-Latest`](https://github.com/Dr-Anonymous/App-Releases/releases/tag/MachineInterface-Latest)

### ~~Lab Middleware (Legacy)~~ — Deprecated
> **Deprecated:** Retained only for existing installations. For new deployments, use the two decoupled, crash-isolated services above: **Supabase Local Edge** (`:3000`) and **Lab Machine Interface** (`:3001`).

*   **Latest Legacy Build**: [Download LIMS.life.zip](https://github.com/Dr-Anonymous/App-Releases/releases/download/Middleware-Latest/LIMS.life.zip)
*   **Release Tag**: `LabMiddleware-v*`
*   **Latest Release**: [`Middleware-Latest`](https://github.com/Dr-Anonymous/App-Releases/releases/tag/Middleware-Latest)

---

## 🛠 Release Protocol

This is a **target-only** public release repository. Releases are built and published automatically from private source repositories via GitHub Actions:

1. Changes are pushed to the source repository's release branch/tag trigger.
2. CI builds the platform artifact (Android `.apk`, macOS `.zip`, or Windows `.zip`).
3. The versioned release and corresponding `*-Latest` tag/manifest are published here and surfaced automatically on [releases.aarnik.org](https://releases.aarnik.org).
