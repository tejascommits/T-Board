# T-Board

Frosted glass keyboard mod based on Gboard (`18.8.3.1022711984-release-arm64-v8a`) with luminous contour styling, spring press-pop motion, inline calculator, custom fonts/emoji packs, and **AI Write** (proofread & rewrite).

> **Compatibility Warning:** **Only works on ColorOS-based devices** — **OnePlus** (OxygenOS / ColorOS), **Realme** (Realme UI), and **OPPO** (ColorOS). It is **not** guaranteed or intended to work properly on non-ColorOS devices (such as Pixel, Samsung, Xiaomi, etc.).

## Download

Grab the latest signed APK from the **[Releases](../../releases/latest)** page.

| Field | Value |
| --- | --- |
| File | `T-Board.apk` |
| App Name | `T-Board` |
| Package | `com.tboard.gboard` |
| Version | `18.8.3.1022711984-release-arm64-v8a` (`176125038`) |
| Architecture | `arm64-v8a` |
| Minimum Android | Android 12 (API 32+) |
| SHA-256 | `448F3B60F51BDF5DFA4D8D03BFB84B924353007225F9CA595F897EAC6F21389F` |

## Features

- **Frosted Glass UI & Contour Glow:** Glass keycaps, toolbar pills, rounded corners, and dynamic dark/light theming with luminous contour rims.
- **120fps Spring Motion & Haptics:** Damped-spring press-pop animation, fingertip spotlight, neighbor proximity glow, and O-Haptics tap feedback.
- **AI Write (Proofread & Rewrite):**
  - Actions: **Proofread**, **Professional**, **Casual**, **Polite**, and **Concise** (always previews before replacing text).
  - **Offline mode:** Import a local Gemma 3 1B (`gemma3-1b-it-int4.task`) model in **T-Board Tweaks** — no network requests are made in offline mode.
  - **Cloud mode:** Bring your own Google AI Studio Gemini API key (stored encrypted locally using Android Keystore).
  - Accessible from the **Toolbox** menu (`AI Write`) and optional toolbar toggle in **T-Board Tweaks → Writing tools**.
- **Inline Calculator:** Evaluates trailing math expressions right in the suggestion strip (disabled on password/PIN fields).
- **Custom Fonts & Emoji Packs:** Import `.ttf`/`.otf` fonts and emoji packs via **T-Board Tweaks**.

## Installation

1. Download `T-Board.apk` from [Releases](../../releases/latest).
2. Install the APK on your **OnePlus**, **Realme**, or **OPPO** (`arm64-v8a`) device (allow installing unknown apps if prompted).
3. Open **T-Board** and enable it in **Settings → System → Languages & input**, then set it as your default keyboard.
4. Open **T-Board Tweaks** to configure visuals, motion, and **Writing tools**.

## Privacy & Disclaimer

- No API keys are bundled in the APK. If you use Gemini cloud mode, your own API key is encrypted on-device with Android Keystore.
- Offline mode runs strictly on-device and makes zero network requests.
- Password, email, URI, and incognito (`NO_PERSONALIZED_LEARNING`) fields are excluded from AI Write.
- This is an unofficial personal modification and is not affiliated with Google, OnePlus, Realme, or OPPO.

## Contributors

- **[@tejascommits](https://github.com/tejascommits)** — Author & maintainer
- **Antigravity** (AI coding assistant) — UI/icon refinements, packaging, and release automation
