AI generated code, readme. private project, no guarantee for nothing
# 🚴 Kettler AX1 • WebUSB Smart-Trainer Pro

A lightweight, zero-dependency, single-file web application that turns a classic **Kettler AX1** ergometer into an interactive Smart-Trainer on **Android smartphones** (and desktop browsers) using **WebUSB**.

No native app installation, no cloud account, and no backend server required.

---

## ✨ Features

### 🔌 Direct Hardware Control (WebUSB)
* **Android-First USB Connectivity:** Communicates directly with USB-to-RS232 adapters via the browser's `WebUSB` API—bypassing Android Chrome's `Web Serial` USB restrictions.
* **Multi-Chipset Support:** Built-in vendor control transfers (9600 Baud, 8N1) for **FTDI**, and more...
* **Bi-Directional Sync:** Adjust resistance in **5 W increments** (`50 W – 400 W`) either on-screen or directly via the physical `+` / `-` buttons on the AX1 cockpit.
* **Test Simulation Mode:** Built-in physics/heart-rate simulator for testing workouts without connected hardware.

### 🏋️ Structured Workouts & Coaching
* **10 Built-in Training Modes:**
  * 🎛️ **Manual** (Free Ride)
  * 🌅 **Warm-up** & ❄️ **Cool-down**
  * ❤️ **HRC (Heart Rate Control)** – Automatically adjusts wattage every 5 seconds to keep you at your target BPM
  * 🔺 **Pyramid**
  * 🏔️ **Alpe d'Huez**
  * 🌊 **Fartlek**
  * ⚡ **HIIT Sprints**
  * 🎯 **Sweet-Spot**
  * 🔥 **GA1 Fat Burn**
* **Live Watt Offset:** Nudge the target power (`-5 W` / `+5 W`) mid-workout without breaking the structured interval profile.
* **FTP Power Zones (Z1–Z6):** Automatic color-coded zone calculation based on your personal FTP.
* **Audio & Voice Coach:** German Web Speech announcements for interval changes and 3-second countdown beeps.
* **Cadence Coach:** Visual feedback for optimal pedaling cadence (`75–95 RPM`).

### 📊 Analytics, UX & Export
* **Screen Wake Lock:** Keeps your smartphone display awake during workouts so Android does not suspend the USB connection.
* **Pause / Resume:** Drops resistance to 50 W during breaks without losing workout progress.
* **Post-Workout Summary:** Displays average power, max power, Normalized Power (NP), average cadence, average heart rate, distance, and calories.
* **Strava & Excel Export:** One-click export to **Garmin/Strava `.tcx`** and **`.csv`**.

---

## 🛠️ Hardware Requirements

1. **Ergometer:** Kettler AX1 (or compatible Kettler ergometer with 9-pin RS232 port).
2. **RS232 Cable & USB Adapter:** Null-modem / serial cable + USB-to-RS232 adapter (FTDI or CH340 recommended) + USB-OTG adapter for your phone.
3. **Browser:** Google Chrome on Android (or Chromium-based desktop browser).
   > **Note for Android users:** Make sure **OTG Connection** is enabled in your Android system settings if your phone does not power USB devices automatically.
   
## 🚀 Getting Started
1) Download the index.html to a folder of your choice on your phone
2) Connect the USB cable with the RS232 Adapter to the phone and bike
3) Start the website by navigating to the location you stored the file and "open in google chrome"
4) Select the bike when prompted for the adapter selection
5) done

## ⚠️ Disclaimer & Limitation of Liability

### No Warranty ("As-Is")
This software is provided **"AS IS"**, without warranty of any kind, express or implied, including but not limited to the warranties of merchantability, fitness for a particular purpose, and non-infringement. The author makes no guarantees regarding the reliability, accuracy, availability, or uninterrupted operation of this application.

### Hardware & Equipment Risk
This application communicates directly with third-party fitness hardware (Kettler AX1) and USB-to-RS232 adapters via unofficial serial commands. You use this software **entirely at your own risk**. The author shall not be held liable for any damage, malfunction, data loss, or voided warranties affecting your ergometer, mobile device, USB adapters, or cables.

### Health & Physical Safety
Indoor cycling and high-intensity interval training involve inherent physical risks.
* Consult a physician before starting any new exercise program, especially if you have pre-existing cardiovascular, respiratory, or orthopedic conditions.
* Do not rely solely on the heart rate, power (wattage), or calorie metrics displayed by this app for medical or safety-critical decisions.
* Stop exercising immediately if you feel dizzy, faint, short of breath, or experience chest pain.

### Limitation of Liability
In no event shall the author or copyright holders be liable for any claim, direct or indirect damages, personal injury, or other liability—whether in an action of contract, tort, or otherwise—arising from, out of, or in connection with the software or the use or other dealings in the software.
