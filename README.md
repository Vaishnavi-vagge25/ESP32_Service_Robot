# ⬡ Service Robot Control Panel (ESP32-CAM + Firebase + Voice/Joystick)

A cloud-synchronized, Wi-Fi-controlled rover powered by an **ESP32-CAM (AI-Thinker OV2640)**, **Firebase Realtime Database**, and a responsive **GitHub Pages HTTPS web dashboard**. Designed for plug-and-play operation across devices with live MJPEG video streaming, Web Speech API voice control, a fallback touch command pad, and an analog-style virtual joystick.

---

## ✨ Key Features

- **Authenticated Control Gate:** Secured with Firebase Email/Password Authentication (`Identity Toolkit REST API`). Controls remain locked until a valid session token (`idToken`) is obtained.
- **Hybrid Voice & Touch Control:** 
  - Uses the browser's built-in **Web Speech API** over GitHub Pages (`https://`) to bypass insecure `http://` microphone blocks.
  - Includes an on-screen **Voice Command Pad** as an instant fallback for browsers or devices where speech recognition is unavailable.
- **Smart "Pulse-Turn" Navigation:** Issuing a `Left` or `Right` command triggers a non-blocking timed turn (`450 ms`) and automatically resumes the rover's previous state (`Forward`, `Backward`, or `Stop`).
- **Dedicated High-Speed Video Stream:** Runs an MJPEG stream server on port `:81/stream` pinned to a separate FreeRTOS core (`Core 0`) so HTTPS Firebase polling never stalls live video frames.
- **Zero-Config Local Discovery (mDNS):** Advertises `http://rover-car.local` on supporting local networks so you don't need to hunt for dynamic DHCP IP addresses.

---

## 🛠️ Hardware & Pinout (AI-Thinker ESP32-CAM)

> **Note:** 1-bit SD card mode is intentionally omitted to keep GPIOs `12`, `13`, `14`, and `15` free and stable for motor control.

| ESP32-CAM Pin | Motor Driver (`L298N` / `L9110S`) | Function |
| :--- | :--- | :--- |
| **GPIO 12** | `IN1` | Left Motor Forward |
| **GPIO 13** | `IN2` | Left Motor Backward |
| **GPIO 14** | `IN3` | Right Motor Forward |
| **GPIO 15** | `IN4` | Right Motor Backward |
| **GPIO 4** | Onboard Flash LED | Auxiliary Illumination |
| **5V / GND** | External 5V Buck / Battery | Logic Power *(Do not power motors from ESP32 3.3V)* |

---

## 🚀 Setup & Deployment Guide

### 1. Firebase Configuration
1. Create a project in the [Firebase Console](https://console.firebase.google.com/).
2. Enable **Authentication → Sign-in method → Email/Password** and create an authorized user account (e.g., `rover@yourdomain.com`).
3. Create a **Realtime Database** and apply the following security rules under **Realtime Database → Rules**:

```json
{
  "rules": {
    ".read": false,
    ".write": false,
    "rover": {
      ".read": "auth != null",
      ".write": "auth != null",
      "command": {
        ".validate": "newData.isString() && (newData.val() === 'forward' || newData.val() === 'backward' || newData.val() === 'left' || newData.val() === 'right' || newData.val() === 'stop')"
      },
      "flash": {
        ".validate": "newData.isBoolean()"
      },
      "seq": {
        ".validate": "newData.isNumber()"
      }
    }
  }
}
```

### 2. Web Dashboard (`index.html` on GitHub Pages)
1. Open `index.html` and update the `FIREBASE_CONFIG` object with your project's `apiKey`, `authDomain`, `databaseURL`, and `projectId`.
2. Push `index.html` to a GitHub repository and enable **GitHub Pages** (**Settings → Pages → Deploy from branch**).
3. Open the generated `https://<username>.github.io/<repo>/` URL on your phone or laptop.

### 3. ESP32-CAM Firmware (`ESP32_CAM_Robot.ino`)
1. Open `ESP32_CAM_Robot.ino` in the **Arduino IDE**.
2. Select Board: **`AI Thinker ESP32-CAM`** (Partition Scheme: `Huge APP (3MB No OTA/1MB SPIFFS)`).
3. Fill in your Wi-Fi credentials (`WIFI_SSID`, `WIFI_PASS`) and Firebase credentials (`FIREBASE_API_KEY`, `FIREBASE_DB_URL`, `FIREBASE_USER_EMAIL`, `FIREBASE_USER_PASS`).
4. Connect `GPIO 0` to `GND` to enter flashing mode, upload the sketch, disconnect `GPIO 0`, and press **Reset**.

---

## 🎮 Controls & Voice Commands

Once signed into the **Service Robot Control Panel**, you can control the rover using either the virtual joystick, the quick-tap command buttons, or by tapping **🎙️ Mic** and speaking:

- **`"Forward"`** / `"Front"` / `"Ahead"` — Drive forward continuously.
- **`"Backward"`** / `"Back"` / `"Reverse"` — Drive backward continuously.
- **`"Left"`** — Turn left for `450 ms`, then resume previous drive state.
- **`"Right"`** — Turn right for `450 ms`, then resume previous drive state.
- **`"Stop"`** / `"Halt"` / `"Brake"` — Stop all motors immediately.
- **`"Flash"`** / `"Light"` — Toggle the onboard high-power LED.

---

## 💡 Troubleshooting Tips

- **Video feed blank on GitHub Pages (`https://`):** Modern browsers block plain `http://rover-car.local:81/stream` video inside `https://` pages (*Mixed Content*). Click the lock/tune icon next to the browser address bar → **Site settings** → set **Insecure content** to **Allow**, and reload.
- **`.local` hostname not resolving:** Some Android devices or isolated guest networks block mDNS. Check the Arduino Serial Monitor (`115200` baud) on boot for the fallback direct IP URL (`http://<ESP32-IP>:81/stream`).
- **Image appears blurry:** Gently rotate the OV2640 lens barrel to adjust focus, or tune `config.frame_size` (`FRAMESIZE_VGA`) and `config.jpeg_quality` (`10`–`12`) inside `initCamera()`.