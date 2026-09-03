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

---

## 🛠 For Developers
This is a target-only repository. All releases are automatically generated and pushed from their respective private source repositories using GitHub Actions.

**Release Protocol:**
1.  Push to `main` in the source repository.
2.  GitHub Action builds the artifact (APK or Windows ZIP).
3.  Asset is pushed to this repository with a versioned tag.
