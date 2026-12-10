🌍 Languages: [🇺🇸 English](README.md) | [🇩🇪 Deutsch](README.de.md)

<div align="center">

# 💠 GLX Remote Windows

### Remote support that simply works.

*See and control Windows PCs, Android phones and Android TV devices, send files, chat and talk, in the same network or over the internet.* ⚡

![Platform](https://img.shields.io/badge/Platform-Windows-0078D6) ![License](https://img.shields.io/badge/License-Trial_14_days-success) ![Languages](https://img.shields.io/badge/Languages-DE_|_EN-blue) ![made by](https://img.shields.io/badge/made_by-Dreamdancer100-ff69b4)

</div>

---

## ⬇️ Download

👉 Latest version: [Releases](../../releases/latest)  
👉 Shop and licences: [glx-tools.de](https://glx-tools.de/product/glx-remote-windows/)

---

## 📖 About GLX Remote Windows

### Remote help that simply works

The printer does not work, a program hangs, your mother cannot find her photos, a colleague needs PC support? With GLX Remote you connect to the other PC, running either the Client or the Quick Support version, and see its screen as if you were sitting in front of it. You control it with your own mouse and keyboard and solve the problem yourself instead of explaining it on the phone.

The person you help only needs GLX Remote Client or GLX Remote Quick. Both are free. They tell you their GLX ID and password, confirm the connection, and you are in.

### The session window

Everything you need while helping is in a clear bar at the top of the session window.

Display: change image quality and frames per second, pick the monitor you want on multi-monitor PCs, fit the picture or show it at original size, full screen.

Keys: send key combinations such as Alt+Tab, the Windows key, Win+R, Win+E, Win+D or the Task Manager to the other PC with one click.

Files: browse folders on the other PC, download and upload files with a progress display.

Chat: as a sidebar next to the picture so you can write to each other along the way.

Talk: speak to each other via microphone and speakers, no phone needed.

Clipboard: copied text goes both ways if you like.

### Screenshot tool with pens and more

Want to capture an error? Just drag out an area, adjust it with the handles and mark what matters with arrows, frames, highlighter, free pen and coloured text. One click saves the picture straight to Documents\GLX Remote\Screenshots, under your own name, or sends it to the other side.

### Info window on the other side

On the PC you are helping, an info window shows your name, your PC, your GLX ID and how long the session has been running. There the other person can chat, switch on the microphone, send you files or a screenshot and end the connection at any time. So it is always clear who is connected.

### Your own devices and unattended access

Under My devices GLX Remote remembers every PC you have been connected to, with your own name such as "Mum's laptop" if you like. Store the password per device encrypted on your PC, and a single click connects.

For your own computers there is unattended access: with a fixed password you connect without anyone having to click Allow.

### Secure and under your control

Every connection needs the GLX ID and password of the other PC. After five wrong passwords GLX Remote blocks further attempts for a few minutes. Saved passwords are encrypted with Windows protection and stay on your PC only.

### In GLX design

GLX Remote comes in 12 colour designs from GLX Neon to High Contrast, in German and English. The settings are clearly laid out with a menu on the left. The program finds new versions by itself and installs them with a few clicks if you like.

### Licence

Free for 14 days, then a one-time 39.99 euros via GLX token. No subscription, no ads. Receiving help stays free after the trial.

---

## 📸 Overview & Screenshots

### 1️⃣ Main window

<p align="center"><img src="screenshots/01.png" alt="Main window" width="850"></p>

### 2️⃣ View 2

<p align="center"><img src="screenshots/02.png" alt="View 2" width="850"></p>

---

## ✨ Features

- 🚀 **See and control remote PCs:** Mouse and keyboard work as if you were sitting in front of the other PC, with multi-monitor support, fit or original size and full screen.
- 🧩 **Smooth video stream:** The screen is sent as H.264 video with up to 30 frames per second and adapts to the line by itself. Falls back to single pictures if needed.
- ⚙️ **Admin prompts and lock screen:** A small Windows service lets the helper click admin prompts, the lock screen and elevated programs, like with commercial tools.
- 🔒 **Android phones and Android TV:** Help on Android phones and TV boxes too. TV sessions show a remote control that looks like the real one, with keys for Netflix, YouTube and more.
- 📂 **Files, chat and voice:** Browse folders on the other PC, upload and download files, chat in a side bar and talk over microphone and speakers without a phone.
- ⚡ **Snip tool with pens:** Capture an area, mark it with arrows, frames, highlighter, free pen and text, and save it straight to Documents.
- 🎨 **Key combinations with one click:** Send Alt+Tab, Windows key, Win+R, Win+E, Task Manager and more to the other PC from the session bar.
- 🌍 **My devices and unattended access:** Every PC you connected to is remembered with your own name. Passwords are saved encrypted, and own computers connect without confirmation.
- 🛠️ **Secure connections:** GLX ID and password for every session, confirmation on the other side, lock after five wrong passwords, encrypted connection over the internet.
- 📊 **12 designs, two languages:** From GLX Neon to High contrast, German and English, settings export and import, one-click updates.

---

<!-- glx-inhalt:start -->
## 🔍 What's inside

### 🔗 Who controls, who receives

Control always comes from **GLX Remote Windows**. All other programs in the group are receivers: they show a GLX ID and a password, ask before every connection and can then be viewed and operated.

```mermaid
flowchart LR
    W["🖥️ GLX Remote Windows<br/>(helper)"]
    W -- controls --> W2["🖥️ GLX Remote Windows<br/>on another PC"]
    W -- controls --> C["💻 GLX Remote Client<br/>(installed)"]
    W -- controls --> Q["⚡ GLX Remote Quick<br/>(no installation)"]
    W -- controls --> A["📱 GLX Remote Android<br/>(phone, tablet)"]
    W -- controls --> T["📺 GLX Remote TV<br/>(Android TV, Google TV, Fire TV)"]
    G(["🌐 GLX server<br/>GLX Remote relay"]) -. relays over the internet .- W
```

| Program | Device | Role |
|---|---|---|
| **GLX Remote Windows** | Windows 10 and 11 | **Controls** other devices and can also receive help |
| **GLX Remote Client** | Windows | **Receives**, installed once, waits in the notification area |
| **GLX Remote Quick** | Windows, a single EXE | **Receives**, no installation, new password for every session |
| **GLX Remote Android** | Android phones and tablets from Android 6 | **Receives**, picture and chat, control via accessibility service |
| **GLX Remote Android TV** (app "GLX Remote TV") | Android TV, Google TV, Fire TV from Android 6 | **Receives**, with a remote control in the helper's session window |
| GLX server (GLX Remote relay) | Server | Brokers connections over the internet and only passes on the end-to-end encrypted data |

- On the same network devices connect **directly**, over the internet through the **GLX server**.
- GLX Remote Windows and GLX Remote Client can also be linked to a **GLX Cloud**. Cloud administrators then control the PC right in the web browser (for example in GLX Browser, Chrome, Edge or Firefox).
- The installed version and Quick share the same GLX ID on a PC. When the installed version starts, it closes a running Quick. When Quick starts while the installed version is running, it brings that window to the front and closes itself.

### 🖥️ Main window

| Area | What you find there |
|---|---|
| **Connect** | Left "Share this PC" with your GLX ID, your password, Copy, New password and the switch "Allow remote access to this PC". Right "Control a device" with GLX ID or IP address, password and "Remember password". Below that the last 9 devices. |
| **My devices** | All devices you have been connected to, as cards with preview picture, device icon, your own name, GLX ID, "Last", online/offline status and whether a password is stored. Buttons: Connect, Store password, Rename, Remove. One click fills in the ID, a double click connects. |
| **Settings** | Side menu with 9 pages (see below) |
| **Info** | Version and an overview of what GLX Remote can do |
| **Status bar** | Ready for connections, connected to the GLX server or home network only, own GLX ID and PC name, update check |

At start a small splash screen in the chosen design shows logo, name and the real loading progress. Then the window appears fully built.

### 🪟 Session window when controlling a PC

| Button | What it does |
|---|---|
| **Display** | Picture quality Fast, Balanced or High, frames per second 5, 10, 15, 20 or 30, choose the monitor (with resolution, main monitor marked), fit to window or original size |
| **Keys** | Send 14 key combinations to the other PC (list below) |
| **Files** | Browse folders on the other PC (overview with Desktop, Documents, Downloads, Pictures and drives), download and upload files, transfers with progress bar and cancel |
| **Snip** | Mark a part of the screen and save or send it (see below) |
| **Talk** | Microphone on or off, with level meter in the button |
| **Sound** | Choose microphone and speaker, volume 50, 100, 150 or 200 % |
| **Chat** | Chat as a side panel next to the picture, with a counter for new messages |
| **Options** | Control on or off (off = view only), sync clipboard, minimize or show the info window on the other side |
| **Reload (F5)** | Releases all keys, closes open windows and fetches a fresh picture |
| **Full screen (F11)** | Full screen on or off |
| **Disconnect** | End the session (with confirmation) |

When the window gets narrow, all buttons move into a single "Menu". On the right of the bar there is a display for picture and connection.

<details>
<summary><b>Show all 14 key combinations</b></summary>

Windows key (Start menu), Alt+Tab (switch windows), Ctrl+Shift+Esc (Task Manager), Win+D (show desktop), Win+E (File Explorer), Win+R (Run), Win+I (Settings), Win+X (quick menu), Win+Shift+S (Windows snip), Print Screen, Win+V (clipboard history), Win+. (emojis), Alt+F4 (close window), Win+L (lock PC, with confirmation)

</details>

### ✂️ Snip tool

- Drag an area with the mouse, move it or adjust it at the dots, or take the **whole screen**.
- **5 tools:** arrow, box, highlighter, pen, text.
- **7 colours:** red, yellow, green, blue, pink, white, black. **3 widths:** thin, medium, thick. **Undo.**
- **Save on my PC** (right away to Documents\GLX Remote\Screenshots), **Save as…** or **Send to other side**.
- The other side can in turn send you an annotated screenshot from their info window.

### 🎬 Picture, sound and files

- **Screen capture** via Windows Desktop Duplication: exactly the picture Windows shows, with all pop-ups and menus, without flicker on the other side.
- **H.264 video** with the Windows encoder (Media Foundation), up to 30 frames per second. If that fails, the session switches to JPEG frames. Only changes are sent.
- **Adapts to the connection:** 4 levels, throttled on slow lines and raised again on good ones.
- **Talk:** 16 kHz mono, automatic volume for quiet microphones, noise gate in speech pauses, echo protection, small buffer against delay.
- **Files** in both directions, received files go to Downloads\GLX Remote (folder can be changed). Cancelled half files are deleted.
- **Clipboard:** copied text goes both ways if you like.
- During the session the other PC and its screen stay awake.

### 📱 Controlling Android phones, tablets and TVs

| In the session window | Phone and tablet | TV |
|---|---|---|
| Back, Home | ✅ | ✅ |
| Apps (recent apps) | ✅ | – |
| Remote control next to the picture (can be shown and hidden) | – | ✅ |
| Keys (14 device keys, list below) | ✅ | ✅ |
| Write text into the selected input field | ✅ | – (type directly on the keyboard) |
| Display, snip, chat, options, reload, full screen, disconnect | ✅ | ✅ |

- **Mouse:** left click = tap, hold = long press, drag = swipe, right click = context menu, mouse back button = back, mouse wheel = scroll, Shift + mouse wheel = scroll sideways. Arrow keys and Enter work like the remote.
- **Remote control in 3 looks:** Homatics, Philips (Ambilight) or Android TV, chosen automatically by device. With power menu, settings, D-pad and OK, back, home, recent apps, volume up, volume down, mute, notifications, previous track, play/pause, next track and app keys (Netflix, YouTube, Prime Video, Disney+ or Google Play).
- **Device keys:** notifications, quick settings, power menu, screenshot on the device, volume up, volume down, mute on/off, play/pause, next track, previous track, stop, recent apps, back, home.
- The session window shows whether control is turned on on the device.

<details>
<summary><b>Setup guide for TVs: 12 brands and devices</b></summary>

Under Settings → Android and TV you choose the brand and the step-by-step guide adapts (paths for Android TV, Google TV and Fire TV):

Homatics (Box R, Box Q, Dongle) · Sony Bravia · Philips (Ambilight) · TCL · Hisense · Xiaomi (Mi TV, TV Box) · Sharp · Panasonic · Grundig · Telefunken / Metz · Amazon Fire TV (Stick, Cube) · Others: Chromecast, Google TV Streamer, Nvidia Shield

Not possible are TVs without Android: Samsung (Tizen), LG (webOS), Hisense with VIDAA and Philips with Titan OS. A Fire TV Stick or Google TV Streamer on the HDMI port makes them remote-controllable.

There is also a separate 7-step guide for phones and tablets.

</details>

### 🛡️ Admin prompts and your own devices

- **Service for admin prompts:** a small Windows service lets the helper operate security prompts (Yes/No with shield), the lock screen and elevated programs. Windows asks for admin rights once during setup, set up and remove with one click.
- **Unattended access:** fixed password with at least 8 characters, then no confirmation is needed. Only the info window appears.
- **Start with Windows:** starts hidden in the notification area, with the window if you like.
- **Passwords per device** are stored encrypted with Windows protection, then one click connects.

### 🔐 Connection and security

- **GLX ID** with 9 digits (e.g. 123 456 789), stays the same on the device.
- **Password** with 6 characters from letters and digits without look-alikes (no 0/O, 1/l/i).
- Every connection needs GLX ID and password, then **confirmation** on the device (the request expires after 60 seconds).
- After **5 wrong passwords** further attempts are blocked for **5 minutes**.
- **End-to-end encryption:** ECDH P-256 key exchange, a separate AES-GCM key for each direction. The password proof (HMAC-SHA256) is bound to the key exchange, so nobody can get in between, not even the GLX server.
- The connection to the GLX server additionally uses TLS.
- **Home network:** search for the GLX ID by broadcast (UDP port 47811), direct connection over TCP port 47810. Alternatively enter the IP address.

### ⚙️ Settings

| Page | Content |
|---|---|
| General | 12 designs, language German or English, your name for the info window on the other side, back up and restore everything as ZIP (settings, devices, favourites, preview pictures) |
| Session | Defaults for picture quality and frames per second, open session in full screen, chat side panel open, sync clipboard |
| Sound | Microphone and speaker |
| Files | Folder for received files, folder for screenshots |
| Unattended access | Fixed password, start with Windows, show window at start, service for admin prompts |
| GLX Cloud | Link with address and pairing code, or unlink |
| Android and TV | Setup guide for phones, tablets and 12 TV brands |
| Updates | Status, check for updates, check automatically: off, 10 min, 30 min, 1 h, 6 h or daily |
| Licence | Trial, activate or remove GLX token |

**12 designs:** GLX Neon, Dark, Light, Black, Ocean, Forest, Sunset, Ruby, Sand, Lavender, Silbermuschel, High contrast

### 🪪 Info window during the help session

While someone is connected, a separate window in the middle of the screen shows:

| Field | Content |
|---|---|
| Helper | Name the helper set in GLX Remote Windows |
| Windows account, PC name, GLX ID, address | who is connecting and from where |
| Since, duration | start time and running clock |
| Access | "Allowed by you" or "Unattended (fixed password)" |

Buttons at the top: **Chat** (with a counter for unread messages), **microphone on/off** (with level meter, glows when the helper is talking), **Send file**, **Send screenshot** (snip with arrows, boxes, highlighter, pen and text) and **Disconnect**. The X only sends the window to the taskbar, the session keeps running.

### ⚖️ The three Windows programs compared

| | GLX Remote Windows | GLX Remote Client | GLX Remote Quick |
|---|:---:|:---:|:---:|
| Control other devices | ✅ | – | – |
| Receive help (share this PC) | ✅ | ✅ | ✅ |
| Installation | Setup | Setup | none, one EXE |
| Password | stays until you click "New password" | stays until you click "New password" | new on every start and after every session |
| Access without confirmation (fixed password) | ✅ | ✅ | – |
| Start with Windows, wait in the notification area | ✅ | ✅ | – |
| Service for admin prompts and lock screen | ✅ | ✅ | – |
| Link with the GLX Cloud | ✅ | ✅ | – |
| Choose the folder for received files | ✅ | ✅ | – (Downloads\GLX Remote) |
| Info window with chat, microphone, send file and screenshot | ✅ | ✅ | ✅ |
| My devices, session window, snip tool | ✅ | – | – |
| Back up and restore settings (ZIP) | ✅ | ✅ | ✅ |
| Updates | download, verify and start setup | download, verify and start setup | opens the download page |
| Licence | 14-day trial, then GLX token | free | free |
<!-- glx-inhalt:end -->

---

## 🧩 Requirements

- Windows 10 or Windows 11 (64-bit)
- Microsoft Edge WebView2 (included in current Windows versions)

---

## 🧪 Trial & License

Free and fully usable for 14 days, then a one-time licence at [glx-tools.de](https://glx-tools.de), no subscription. The people you help use the free GLX Remote Client or GLX Remote Quick.

---

## 🔐 Privacy

Saved passwords are encrypted with Windows and stay on your PC. Connections over the internet are end-to-end encrypted.

---

## 🔗 More about this product

👉 [glx-tools.de](https://glx-tools.de/product/glx-remote-windows/)  
For support: **info@glx-tools.de**

---

<!-- glx-family:start -->
## 🧭 The GLX program family

GLX Remote Windows belongs to these GLX program groups:

**GLX Remote** · [show group](https://github.com/search?q=user%3ADreamdancer100+topic%3Aglx-remote&type=repositories)
- [GLX Remote Client](https://github.com/Dreamdancer100/GLX-Remote-Client) – free receiver for remote help on Windows
- [GLX Remote Quick](https://github.com/Dreamdancer100/GLX-Remote-Quick) – portable remote help for Windows, no installation
- [GLX macOS Remote Basis](https://github.com/Dreamdancer100/GLX-Remote-macOS) – remote support from your Mac
- [GLX Remote macOS Client](https://github.com/Dreamdancer100/GLX-Remote-macOS-Client) – free Mac app to receive remote help
- [GLX Remote Android](https://github.com/Dreamdancer100/GLX-Remote-Android) – free remote help for Android phones and tablets
- [GLX Remote Android TV](https://github.com/Dreamdancer100/GLX-Remote-Android-TV) – free remote help for Android TV and Google TV

🔎 [All GLX programs on GitHub](https://github.com/search?q=user%3ADreamdancer100+topic%3Aglx-tools&type=repositories)
<!-- glx-family:end -->

---

## 📄 License

Copyright © 2026 GLX Tools – Gordon Lehmann. All rights reserved.  
This is proprietary commercial software. No open-source license is granted. This repository contains release downloads and documentation only; the source code is not published.

---

<div align="center">Made with ❤️ by **Dreamdancer100**</div>
