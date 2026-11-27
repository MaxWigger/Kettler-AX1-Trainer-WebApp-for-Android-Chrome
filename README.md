AI generated code, readme. private project, no guarantee for nothing - in my case it adds training programs to an old bike changing the watts according to training plans via my old android phone which I find really cool. Have fun, copy, extend :)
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

## Manual
# 📖 Kettler AX1 WebUSB Trainer Pro – User Manual

Welcome to the **Kettler AX1 WebUSB Trainer Pro** user guide. This manual explains how to connect your Android smartphone to your Kettler AX1 ergometer, run structured workouts, and export your training sessions.

---

## 1. Hardware Setup & Connection

### What You Need
* **Kettler AX1 Ergometer** (powered on)
* **9-Pin RS232 Serial Cable** (connected to the port on the back/bottom of the AX1 console)
* **USB-to-RS232 Adapter** (FTDI, CH340, CP2102, or PL2303 chipset)
* **USB-OTG Adapter / Cable** (USB-C or Micro-USB to USB-A, depending on your phone)
* **Android Smartphone** with **Google Chrome**

### Step-by-Step Connection
1. **Enable OTG (if required):** On some Android devices (e.g., Xiaomi, Oppo, OnePlus), open **Settings → Additional Settings** and toggle **OTG Connection** ON.
2. **Plug in Hardware:** Connect the RS232 cable to the AX1, attach the USB-RS232 adapter, and plug it into your phone via the OTG adapter.
3. **Open the App:** Open your Android **Files** app, locate `index.html`, and open it with **Google Chrome** (`content://...`).
4. **Select Mode:** On the startup screen, tap **📱 Fahrrad verbinden (WebUSB)** and select your USB adapter from the Chrome permission popup.

<img width="506" height="289" alt="image" src="https://github.com/user-attachments/assets/7e613a23-eae2-4c80-93c2-6a9936ea291d" />


```text
+---------------------------------------------------+

|             🚴 Kettler AX1 Verbinden              |
|                                                   |
|   Bitte wähle aus, wie du trainieren möchtest:    |
|                                                   |
|   [ 📱 Fahrrad verbinden (WebUSB)            ]    |
|   [ 🧪 Test-Simulation starten               ]    |
+---------------------------------------------------+
```

> **Note:** Once connected, the app automatically enters **Manual Mode** at **50 Watts** so you can start pedaling right away.

---

## 2. Dashboard Overview

Once connected, the main training dashboard is divided into five clear sections:

```text
+-------------------------------------------------------------------+

| 🚴 Kettler AX1 • WebUSB Pro       [📱 USB] [🧪 Sim] [🔊 Ton]      |
+-------------------------------------------------------------------+

| [Ist/Soll]  [Frequenz]  [Puls]  [Tempo/Dist] [NP/Energie] [Zeit]  |
|  50 / 50W     82 RPM    124 BPM   29.5 km/h     50 W       01:15  |
| Z1 Regen.   ✅ Optimal             0.62 km     18 kcal   20:00  |
+-------------------------------------------------------------------+

| [          ➖ 5 Watt          ] [          ➕ 5 Watt          ]   |
+-------------------------------------------------------------------+

| Aktuell: 145W • Noch 02:14               Danach: 110W (01:00)     |
+-------------------------------------------------------------------+

| [🎛️ Manuell] [🌅 Warm-up] [❄️ Cool-down] [❤️ Puls-Ziel] ...       |
+-------------------------------------------------------------------+

| ⏱️ Min: [ 20 ]   ⚡ FTP (W): [ 160 ]                              |
+-------------------------------------------------------------------+

| [ ▶ Start ]  [ ⏸ Pause ]  [ ⏹ Stopp ]  [📥 .tcx]  [📊 .csv]      |
+-------------------------------------------------------------------+

|                                                                   |
|        [ Live Power Profile & Actual Wattage Graph ]              |
|                                                                   |
+-------------------------------------------------------------------+
```
<img width="1018" height="777" alt="image" src="https://github.com/user-attachments/assets/70741187-55f6-4893-8e8c-1f8767591211" />

### Top Metric Cards (KPIs)
* **Ist / Soll:** Shows your actual pedaling wattage vs. the target resistance set on the AX1. The bottom border color indicates your current **FTP Power Zone (Z1–Z6)**.
* **Frequenz (RPM):** Displays your cadence with live coaching hints:
  * **Green (`75–95 RPM`):** Optimal pedaling cadence.
  * **Red (`< 65 RPM`):** Too slow—pedal faster to prevent high magnetic brake resistance.
  * **Orange (`> 95 RPM`):** High cadence.
* **Puls (BPM):** Displays your heart rate (requires a Kettler ear-clip or compatible chest strap receiver on the AX1).
* **Tempo / Dist:** Virtual speed (`km/h`) and total distance (`km`).
* **NP / Energie:** **Normalized Power (NP)** in Watts and estimated burned calories (`kcal`).
* **Zeit / Ziel:** Elapsed workout time vs. total target duration.

---

## 3. Adjusting Resistance (`-5 W` / `+5 W`)

The Kettler AX1 adjusts resistance strictly in **5-Watt steps** between **50 W and 400 W**.
* **On-Screen:** Tap the large **➖ 5 Watt** or **➕ 5 Watt** buttons right below the metric cards.
* **On the Bike Cockpit:** Pressing the physical `+` or `-` keys on your AX1 console automatically syncs the change into the app.
* **During Structured Workouts:** Adjusting wattage applies a **Watt Offset** (e.g., `+10W`) to the current interval and all upcoming intervals without losing your place in the workout.

---

## 4. Workout Programs & Settings

### Available Modes

| Button | Default | Description |
| :--- | :--- | :--- |
| **🎛️ Manuell** | 20 min | Free ride starting at 50 W. Control wattage manually at any time. |
| **🌅 Warm-up** | 10 min | Gradual ramp-up (`40% → 80% FTP`) with a short activation effort. |
| **❄️ Cool-down** | 10 min | Gentle step-down (`65% → 35% FTP`) to lower heart rate after hard rides. |
| **❤️ Puls-Ziel** | 30 min | **Heart Rate Control (HRC):** Automatically adjusts wattage by `±5 W` every 5 seconds to keep you at your **Ziel-BPM**. |
| **🔺 Pyramide** | 20 min | Classic pyramid build-up up to `108% FTP` and back down. |
| **🏔️ Alpe d'Huez** | 30 min | Long climbing intervals (`80% → 118% FTP`) with short recovery valleys. |
| **🌊 Fahrtspiel** | 25 min | Varied speed-play surges between `55%` and `98% FTP`. |
| **⚡ HIIT** | 15 min | Six high-intensity 1-minute sprints at `118% FTP`. |
| **🎯 Sweet-Spot** | 30 min | Three sustained blocks at `90–94% FTP` for aerobic threshold gains. |
| **🔥 GA1 Fett** | 40 min | Steady endurance ride in Zone 2 (`62–68% FTP`). |

### Personalizing FTP & Duration
* **⏱️ Min:** Change total workout length (`1–240 min`) before starting; all interval bars scale proportionally.
* **⚡ FTP (W):** Enter your Functional Threshold Power (`60–450 W`). All workouts and color zones recalculate automatically in 5 W steps and are saved on your device.
* **Switching Mid-Workout:** Tapping another workout while one is running opens a confirmation dialog (**"Ja, wechseln"**) so you never accidentally lose progress.

## 5. Pause, Summary & Strava Export

1. **⏸ Pause / ▶ Weiter:** Drops resistance to **50 W** and freezes the workout timer while you take a break.
2. **⏹ Stopp:** Ends the session, resets the bike to **50 W**, and displays your **Post-Workout Summary** (Average Watts, Max Watts, Normalized Power, Average RPM, Average Heart Rate, Distance, and Calories).
3. **Exporting Data:**
   * **📥 Strava (.tcx):** Downloads a Garmin/Strava-compatible Training Center XML file containing second-by-second power, cadence, heart rate, and distance data.
   * **📊 CSV:** Downloads a semicolon-separated spreadsheet for Excel or Google Sheets.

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
