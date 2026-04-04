# 🚨 Silent SOS — Complete Android App

## Overview
Silent SOS is a multi-mode offline emergency communication system that works without internet.
It disguises itself as a Calculator app for safety.

---

## 📂 Project Structure

```
SilentSOS/
├── app/
│   ├── build.gradle
│   └── src/main/
│       ├── AndroidManifest.xml
│       ├── java/com/silentsos/
│       │   ├── CalculatorActivity.java     ← Fake launcher (disguise)
│       │   ├── MainActivity.java           ← Real SOS screen
│       │   ├── SetupActivity.java          ← First-time setup wizard
│       │   ├── SettingsActivity.java       ← Settings & contacts
│       │   ├── DashboardActivity.java      ← Authority alert dashboard
│       │   ├── SOSManager.java             ← Central SOS coordinator
│       │   ├── SOSPacket.java              ← Data packet format
│       │   ├── BLEManager.java             ← Bluetooth Low Energy mesh
│       │   ├── UltrasonicManager.java      ← Inaudible sound SOS
│       │   ├── SMSManager.java             ← SMS fallback
│       │   ├── LocationHelper.java         ← GPS + fallback location
│       │   ├── SOSPreferences.java         ← SharedPreferences wrapper
│       │   ├── SOSService.java             ← Foreground SOS service
│       │   ├── BLERelayService.java        ← Background BLE relay
│       │   ├── UltrasonicService.java      ← Background mic listener
│       │   ├── BootReceiver.java           ← Auto-start after reboot
│       │   └── SOSBroadcastReceiver.java   ← SOS intent receiver
│       └── res/
│           ├── layout/
│           │   ├── activity_calculator.xml
│           │   ├── activity_main.xml
│           │   ├── activity_setup.xml
│           │   ├── activity_settings.xml
│           │   └── activity_dashboard.xml
│           ├── drawable/
│           │   ├── sos_button_bg.xml
│           │   ├── ic_sos_default.xml
│           │   ├── ic_sos_active.xml
│           │   ├── card_bg.xml
│           │   ├── input_bg.xml
│           │   ├── indicator_circle.xml
│           │   └── type_btn_bg.xml
│           └── values/
│               ├── colors.xml
│               ├── strings.xml
│               ├── styles.xml
│               └── themes.xml
├── build.gradle
├── settings.gradle
└── gradle.properties
```

---

## 🚀 How to Import Into Android Studio

1. Open **Android Studio**
2. Click **File → Open**
3. Select the `SilentSOS` folder
4. Wait for Gradle sync to complete
5. Connect your Android device (USB Debugging ON) or use an emulator
6. Click **▶ Run**

> **Minimum Android Version:** Android 6.0 (API 23)

---

## ⚙️ Firebase Setup (Optional — for cloud relay)

If you want the cloud backup relay:
1. Go to https://console.firebase.google.com
2. Create a new project named `SilentSOS`
3. Add an Android app with package `com.silentsos`
4. Download `google-services.json`
5. Place it in `app/` folder
6. Sync Gradle

If you skip Firebase, everything still works offline via BLE + Ultrasonic + SMS.

---

## 📱 How to Use the App

### For Victims (Regular Users)
1. App appears as "Calculator" on home screen
2. Type the **secret code** (default: `9119`) to open Silent SOS
3. On first launch, complete the setup:
   - Enter your name
   - Add emergency contact numbers
   - Choose a personal secret code
4. In an emergency:
   - Select emergency type (Medical / Fire / Violence / Disaster)
   - **Hold the red SOS button for 3 seconds**
   - App automatically broadcasts via BLE + Ultrasonic + SMS

### For Rescue Teams / Authorities
1. Open Settings → Enable **Authority Mode**
2. Go to **📡 Authority Dashboard**
3. All nearby SOS signals appear in real-time
4. Tap any alert to see details + open Maps

---

## 🔑 Secret Code System

- Default code: **9119**
- Enter it digit-by-digit in the calculator
- The calculator functions normally — it won't visually react
- After typing the last digit, the SOS app silently opens

---

## 📡 Signal Modes Explained

| Mode | Works When | Range |
|------|-----------|-------|
| BLE Mesh | Bluetooth ON (no internet) | ~10–50m per hop, unlimited via relay |
| Ultrasonic | Mic permission granted | ~2–5m |
| SMS | Basic cell network available | Nationwide |

### BLE Mesh Relay
Every phone with Silent SOS installed and **Relay Mode ON** will automatically:
- Scan for SOS signals in background
- Re-broadcast them to extend range
- Each packet can hop up to **10 devices**

---

## 🔋 Battery Optimization

- BLE uses **Low Energy** advertising mode
- Ultrasonic listener uses minimal buffer reads
- Relay service uses `PRIORITY_MIN` notification (lowest system impact)
- At 5% battery, Android may kill background services — foreground notification keeps SOS alive

---

## 🧪 Testing the App

1. Go to **Settings → Send Test SMS** — sends a test message to all contacts
2. For BLE testing: install on **two devices**, trigger SOS on one, check the other receives it
3. For ultrasonic: hold two phones ~1–3 meters apart, trigger SOS, check logs in Logcat

---

## 🛡 Privacy & Security

- No data leaves the device (except SMS and optional Firebase)
- No account or login required
- All emergency contacts stored in encrypted SharedPreferences on device
- App name shown as "Calculator" in recent apps and launcher

---

## 🔧 Customization

| What | Where |
|------|-------|
| Change app icon | Replace `res/mipmap/ic_launcher` |
| Change secret code | Settings → Secret Code field |
| Change app name (disguise) | `res/values/strings.xml` → `app_name` |
| Add more emergency types | `SOSManager.java` → add TYPE constants |
| Change BLE UUID | `BLEManager.java` → `SOS_SERVICE_UUID` |
| Change ultrasonic frequencies | `UltrasonicManager.java` → FREQ constants |

---

## 📋 Permissions Required

| Permission | Reason |
|-----------|--------|
| BLUETOOTH / BLUETOOTH_SCAN / ADVERTISE | BLE mesh broadcast |
| ACCESS_FINE_LOCATION | GPS location + BLE scan (Android 12+) |
| SEND_SMS | SMS fallback to contacts |
| RECORD_AUDIO | Ultrasonic signal detection |
| FOREGROUND_SERVICE | Keep SOS alive when screen is off |
| RECEIVE_BOOT_COMPLETED | Auto-restart relay after reboot |
| VIBRATE | Haptic feedback on SOS trigger |

---

## 📌 Known Limitations

- **BLE advertising** requires Bluetooth to be enabled by user
- **Ultrasonic** range is short (~2–5m); works best in enclosed spaces
- **iOS devices** cannot receive BLE advertisements in this format (Android-only mesh)
- Background services may be killed on aggressive battery-saver ROMs (MIUI, ColorOS) — advise users to whitelist the app

---

## 🏆 Hackathon Highlights

- ✅ Works completely **offline** (BLE + Ultrasonic + SMS)
- ✅ **Disguised** as a calculator for high-risk situations
- ✅ **Mesh relay** — signal hops device to device
- ✅ **Ultrasonic** — genuinely inaudible SOS signal (rare innovation)
- ✅ **Foreground service** ensures SOS stays alive even with screen off
- ✅ **Authority dashboard** for rescue teams
- ✅ Auto-restarts relay after device reboot

---

*Built with ❤️ for emergency preparedness. Stay safe.*
