# Ortho Clinical Platform — App Releases

Welcome to the central release repository for the Ortho Clinical Platform. This repository hosts all client-side applications, including Android mobile apps and the Lab Middleware desktop service.

## 📱 Mobile Applications (Android)

### [OrthoLink](https://github.com/Dr-Anonymous/OrthoLink)
The core clinical app for clinicians. View appointments, patient records, and consultation notes seamlessly on the go.
*   **Release Tag**: `OrthoLink-v*`
*   **Update Logic**: Automatic OTA check on startup.

### [WhatsAuto](https://github.com/Dr-Anonymous/WhatsAuto)
A specialized communication bridge that automates patient notifications and clinic messaging. Integrates with clinical workflows to send automated reminders and updates.
*   **Release Tag**: `WhatsAuto-v*`
*   **Update Logic**: Automatic OTA check on startup.

### [OrthoDirect](https://github.com/Dr-Anonymous/OrthoDirect)
Dedicated smart call-redirect app for reception/secondary phone number.
*   **Release Tag**: `OrthoDirect-v*`
*   **Update Logic**: Automatic OTA check on startup.

### [OrthoBell](https://github.com/Dr-Anonymous/OrthoBell)
Smart clinic calling bell / buzzer companion app for clinic secretaries and attendants. Receives real-time alerts with full-screen alarms when a doctor completes a consultation in OrthoLife.
*   **Release Tag**: `OrthoBell-v*`
*   **Update Logic**: Automatic OTA check on startup.

---

## 🔬 Desktop Tools (Windows)

### [Lab-Middleware (LIMS.life)](https://github.com/Dr-Anonymous/lab-middleware)
A universal instrument interface (Middleware) that connects laboratory equipment (via TCP/Serial) to the clinical cloud. 
*   **Latest Build**: [Download LIMS.life.zip](https://github.com/Dr-Anonymous/App-Releases/releases/download/Middleware-Latest/LIMS.life.zip)
*   **Key Features**: ASTM/HL7 protocol support, local SQLite buffering, and real-time dashboard.
*   **Update Logic**: In-app dashboard notification when a new version is released.


Diagnostic laboratories require two fundamentally distinct computing capabilities:
1. **Instrument Telemetry & Hard Real-Time Automation:** Interfacing with physical analyzers (Sysmex, Mindray, Roche, Beckman Coulter, Abbott, etc.) over RS232 Serial or TCP/IP networks via **ASTM 1381/1394** or **HL7 v2.x** protocols with sub-second handshake timing.
2. **Local-First Offline Clinical Database & Cloud Synchronization:** Enabling laboratory staff to register patients, order tests, generate daily visit tokens, invoice payments, and verify clinical results without interruption during internet outages, with seamless bidirectional delta synchronization when connectivity is available.

To guarantee zero crash propagation and zero event-loop contention, the legacy monolithic middleware (`lab-middleware`) has been **decoupled into two standalone, crash-isolated services**:
- **`supabase-local-edge` (Port :3000):** The Local Edge Hub running local PostgreSQL, atomic stored procedures, offline staff authentication, sub-20ms worklist APIs, and background topological delta synchronization with Supabase Cloud.
- **`lab-machine-interface` (Port :3001):** The dedicated physical instrument bridge running TCP/Serial listeners, protocol parsers, dedicated SQLite buffering, and circuit-breaker forwarders.

---

## 🛠 For Developers
This is a target-only repository. All releases are automatically generated and pushed from their respective private source repositories using GitHub Actions.

**Release Protocol:**
1.  Push to `main` in the source repository.
2.  GitHub Action builds the artifact (APK or Windows ZIP).
3.  Asset is pushed to this repository with a versioned tag.
