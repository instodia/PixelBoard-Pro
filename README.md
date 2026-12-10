<div align="center">
  <img src="images/app_icon.png" alt="PixelBoard Pro Icon" width="128" height="128" />
  <h1>PixelBoard Pro</h1>
  <p><strong>Pixel-Exclusive Gboard AI Features, Rambler Dictation, In-Call Voice Typing &amp; Privacy Controls — Unlocked for Every Android Device</strong></p>

  <p>
    <a href="https://github.com/instodia/PixelBoard-Pro/releases/latest">
      <img src="images/download-apk.svg" alt="Download PixelBoard Pro APK" height="44" />
    </a>
    &nbsp;
    <a href="https://github.com/instodia/PixelBoard-Pro/releases/latest">
      <img src="images/download-mpp.svg" alt="Download Patch Bundle (.mpp)" height="44" />
    </a>
  </p>

  <p>
    <a href="LICENSE"><img src="https://img.shields.io/badge/License-GPLv3-blue.svg?style=flat-square" alt="License: GPLv3" /></a>
    <img src="https://img.shields.io/badge/Package-com.instodia.pixelboard-0F9D58?style=flat-square" alt="Package: com.instodia.pixelboard" />
    <img src="https://img.shields.io/badge/Maintainer-Instodia-black?style=flat-square" alt="Maintainer: Instodia" />
  </p>
</div>

---

## Highlight: Pixel-Exclusive **Rambler** Unlocked for Every Device

Google's **Rambler** (next-generation AI voice dictation with smart punctuation, cleanup, and context-aware formatting) is normally restricted to **Google Pixel devices**.  
**PixelBoard Pro** unlocks **Rambler** so it works for **every user on any Android device** (`arm64-v8a`), alongside classic Gboard Voice Typing whenever you want to switch.

---

## Key Features

### Voice & AI
- **Gemini Rambler (with In-Draft Voice Edit) — All Devices:** Pixel-exclusive AI dictation unlocked for non-Pixel phones and tablets (`arm64-v8a`), supporting in-draft voice editing, smart punctuation, and a quick toggle between **Rambler** and classic **Gboard Voice Typing**.
- **Cloud Inference (Gboard Server) & Manual Backend Switcher:** Enables Gboard server cloud inference so Rambler AI works smoothly on non-Pixel devices, while also offering a **Manual Backend Switcher** (`GBOARD_SERVER`, `AICORE`, `ASTREA`) for Pixel owners.
- **Verbatim Dictation Mode Toggle:** Dedicated **Verbatim Dictation Mode** toggle in **Advanced settings → Rambler & Voice** to transcribe your exact spoken words, repetitions, and sentence structure without summarizing or rephrasing.
- **Advanced Voice Typing & AI Writing Tools:** Automatic punctuation, offline speech support, improved dictation handling (preserving existing text and diacritics), and **AI Writing Tools** enabled across all languages and keyboards.
- **Enable Mic During Call (Rambler & Standard Voice Typing):**
  - Keep voice typing working during **internet/VoIP calls** (WhatsApp, Meet, Discord, etc.) and phone calls.
  - **Live Call Transcription:** While on an active call, turning on the keyboard mic lets you transcribe what is being spoken (including the other caller's voice when audible on speaker/call audio) directly into Notepad or any text field.
  - Accessible directly below **Use voice typing** in **Settings → Voice typing** (with `>` arrow) and from **Advanced settings → Rambler & Voice → Enable voice typing during call**.
  - Uses a lightweight, zero-telemetry `AccessibilityService` (**PixelBoard Pro Mic During Call**) with a live status checkmark and guided setup.
  - Shows a helpful prompt (*"Please Enable Mic During Call feature in your PixelBoard Pro setting"*) if you try dictating during a call before turning it on.

### Launcher, UI & Productivity Tools
- **Material 3 Expressive Rounded Keys:** Rounded keycaps, rounded top corners, sunburst toolbar styling, and a green (`#0F9D58`) Material You icon.
- **Camera OCR Text Scan:** Scan printed or on-screen text directly with your camera and insert it straight into any text field.
- **One-Tap Unpinned Clipboard Cleanup:** Clear all unpinned clipboard history items in a single tap while keeping pinned clips intact, alongside configurable clipboard retention.
- **Removed Character Limits on Translation:** No character cap in Gboard's built-in Google Translate bar, plus unlimited undo history and restored frequently used emojis.
- **Hide Icon in Launcher:**
  - Dedicated **Hide icon in launcher** screen (at the top of Gboard Settings and inside **Advanced settings**).
  - Works directly on Android 9 and below, system apps, or Android 10+ via a one-time ADB command (`adb shell settings put global show_hidden_icon_apps_enabled 0`) with a built-in step-by-step checklist.
  - Removes Gboard's redundant native *"Show in app list"* toggle from **Preferences**.
- **Clean Defaults:** **Emoji fast-access row** turned **OFF** by default in *Emoji, Stickers, and GIFs*.

### Coexistence, Updates & Sharing
- **Side-by-Side Installation (`com.instodia.pixelboard`):** Installs cleanly alongside official Gboard without replacing it.
- **In-App Updates (`PixelBoard Pro updates`):** Checks [`instodia/PixelBoard-Pro` Releases](https://github.com/instodia/PixelBoard-Pro/releases) on GitHub and lets you download and install new APK releases directly.
- **Share PixelBoard Pro:** One-tap button in Settings to share `https://github.com/instodia/PixelBoard-Pro`.

---

## Screenshots

<table>
  <tr>
    <td align="center"><img src="images/screenshots/ss4.jpeg" alt="PixelBoard Pro Settings - Advanced Voice Typing" width="210" /><br /><sub><b>Advanced Voice Typing</b></sub></td>
    <td align="center"><img src="images/screenshots/ss1.jpeg" alt="Voice Typing - Enable Mic During Call & Rambler" width="210" /><br /><sub><b>Mic During Call &amp; Rambler</b></sub></td>
    <td align="center"><img src="images/screenshots/ss2.jpeg" alt="PixelBoard Pro Settings - Hide Icon, Updates & Share" width="210" /><br /><sub><b>Launcher, Updates &amp; Share</b></sub></td>
    <td align="center"><img src="images/screenshots/ss3.jpeg" alt="Advanced Settings - Rambler & Expressive Look" width="210" /><br /><sub><b>Advanced Settings</b></sub></td>
  </tr>
</table>

---

## Supported Stock Gboard Versions

Built for `com.google.android.inputmethod.latin` (`arm64-v8a` APK):
- `18.0.3.954559732-release-arm64-v8a`
- `18.3.1.977415014-beta-arm64-v8a` / `release-arm64-v8a`
- `18.4.1.985164140-release-arm64-v8a`
- `18.5.3.993608717-release-arm64-v8a`
- `18.6.3.1002251336-release-arm64-v8a`
- `18.6.10.1002251336-release-arm64-v8a`
- `18.8.3.1022711984-release-arm64-v8a`

---

## Quick Setup Tips

### 1. Enable Mic During Call
1. Open **PixelBoard Pro Settings → Advanced voice typing → Enable mic during call** (or **Advanced settings → Enable voice typing during call**).
2. **Android 13+ (Required for browser-installed APKs):** Tap **Step 1 (Android 13+): Allow restricted settings** → **Open App Info** → tap **⋮ (top-right)** → **Allow restricted settings**. *(PixelBoard Pro is 100% open source on GitHub and safe & secure; Android requires this for apps downloaded outside the Play Store.)*
3. Enable **PixelBoard Pro Mic During Call** in **System Settings → Accessibility**.
4. Return to PixelBoard Pro and switch **Enable mic during call** **ON**.

### 2. Hide App Icon in Launcher (Android 10+)
1. Open **PixelBoard Pro Settings → Hide icon in launcher**.
2. Follow the on-screen checklist to enable USB debugging and run:
   ```bash
   adb shell settings put global show_hidden_icon_apps_enabled 0
   ```
3. Return to **Hide icon in launcher** and toggle it **ON**.

---

## File Structure

```text
PixelBoard-Pro/
├── LICENSE                       # GNU General Public License v3.0 (GPLv3)
├── README.md                     # Project overview, features & setup guide
├── .gitignore                    # Ignores Gradle caches, APKs & keystores
├── build.sh                      # End-to-end build & APK patching script
├── options.json                  # Patch enablement & app_display_name config
├── patches-bundle.json           # Morphe Manager bundle metadata (v1.0.0)
├── patches-list.json             # Generated list of published patches
├── images/                       # App icon & README download badges
├── patches/                      # Compiled .mpp patch bundles (patch-1.0.0.mpp)
├── output/                       # Patched APK output directory (gitignored)
├── pixelboard-patches/           # Gradle Kotlin/Java project (.mpp + .rve)
│   ├── gradlew / gradlew.bat     # Gradle 9.6.1 wrapper
│   ├── gradle.properties         # Version config (1.0.0)
│   ├── settings.gradle.kts       # Applies app.morphe.patches 1.3.3
│   ├── gradle/libs.versions.toml # Dependency versions (morphe-patcher, smali, gson)
│   ├── patches/                  # Kotlin bytecode & resource patches
│   └── extensions/extension/     # Java/Android runtime extension (.rve DEX)
└── tools/
    ├── patcher.jar               # Morphe Patcher CLI
    ├── sanitize_apk_resources.py # Post-patch APK resource sanitizer & signer
    └── morphe-data/              # Morphe data directory
```

---

## Technologies Used

- **Morphe Patcher (`1.8.0`) & `app.morphe.patches` (`1.3.3`):** Dual-target `.mpp` patch packaging (`classes.dex` + JVM `.class` + `.rve`) and APK bytecode/resource patching (`tools/patcher.jar`).
- **Smali (`d92701d947`):** Dalvik bytecode inspection and hook injection (e.g., `AudioFocusHandler`, `AudioSilenceMonitor`, `MicrophoneInputStream`, Rambler, and AI Writing Tools).
- **Gradle (`9.6.1`) & Kotlin (`2.3.21`) / Java (`21+`):** Multi-module build system, custom version-binding compiler, and runtime ABI verification (`verifyGboardCapabilityWiring`).
- **Android SDK (D8/R8, `aapt2`, `apksigner`):** Compiles the Java/Android runtime extension (`extensions/extension`) into `extensions/pixelboard-patches.rve`.
- **Android AccessibilityService & Audio APIs:** Minimal `PixelBoardAccessibilityService` for concurrent in-call microphone capture (`AudioRecord`) without interrupting VoIP/phone call audio.
- **Gson (`2.14.0`) & Python 3:** Version-binding/catalog JSON parsing, `patches-list.json` generation, and post-patch APK XML restoration (`tools/sanitize_apk_resources.py`).

---

## About Author

- **Author:** Instodia ([@instodia](https://github.com/instodia))
- **GitHub Profile:** [https://github.com/instodia](https://github.com/instodia)
- **Project Repository:** [https://github.com/instodia/PixelBoard-Pro](https://github.com/instodia/PixelBoard-Pro)

---

## License

This project is licensed under the **GNU General Public License v3.0 (GPLv3)** — see the [LICENSE](LICENSE) file for full details.

- You are free to use, study, modify, and redistribute this software under the terms of **GPLv3**.
- Any redistributed or modified binaries must remain licensed under **GPLv3** with source code availability and original copyright/license notices preserved.

---

## Support the Project

If you find **PixelBoard Pro** helpful, please consider giving this repository a ⭐ on GitHub — it helps more Android users discover the project and motivates future updates!

---

<div align="center">
  Maintained by <strong>Instodia</strong> • <a href="https://github.com/instodia/PixelBoard-Pro">github.com/instodia/PixelBoard-Pro</a>
</div>
