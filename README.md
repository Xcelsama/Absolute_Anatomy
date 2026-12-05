<p align="center">
  <img src="assets/icon.png" alt="Absolute Anatomy app icon" width="120">
</p>

<h1 align="center">Absolute Anatomy</h1>

<p align="center">
  A free 3D anatomy atlas for anatomy and medical students.<br>
  Explore the body in 3D, read plain-word articles, then test yourself.
</p>

<p align="center">
  <a href="https://github.com/Xcelsama/Absolute_Anatomy/releases/latest/download/absolute-anatomy.apk"><b>Download the Android app (APK)</b></a>
  &nbsp;·&nbsp;
  <a href="https://3datlas.online"><b>Use it on the web</b></a>
</p>

<p align="center">
  <img src="screenshots/01-home.png" alt="The app home screen" width="200">
  &nbsp;
  <img src="screenshots/02-atlas.png" alt="The 3D atlas with the skin hidden, showing muscles and bones" width="200">
  &nbsp;
  <img src="screenshots/03-practice.png" alt="The practice page with quizzes and flashcards" width="200">
</p>

---

## What is this repository?

This repository is the **download page for the Android app**. It holds the installable file (APK) in each
[release](https://github.com/Xcelsama/Absolute_Anatomy/releases) and the notes for each version.

The source code is **not** published here. It is kept private. Nothing is hidden from you in the app itself:
you can read how your data is handled on the [privacy page](PRIVACY.md), and every model, font and library
that is used is credited at <https://3datlas.online/credits>.

## What you get

| | |
|---|---|
| **3D atlas** | More than 2,300 named structures on a male and a female body. Tap a part to see its name, switch body systems on and off (skin, muscle, bone, organs, nerves, vessels), search any structure and cut cross-sections. |
| **Articles** | More than 180 short articles that explain how each part is built and why it works that way. Each one opens its structure in the atlas. |
| **Practice** | More than 1,700 quiz questions with a short explanation for every answer, more than 1,800 flashcards with spaced repetition, and a "find it in 3D" mode. |
| **Study tools** | A dictionary (our entry next to Wikipedia's when you are online), learning paths, clinical cases, and a study plan you build by typing a topic. |
| **Works offline** | Everything above is inside the app. A few extras, such as YouTube videos and the live Wikipedia entries, need a connection. |
| **Free, no account** | No sign-up, no ads, no tracking. Your progress stays on your phone. |

## Install on Android

1. On your phone, open the [latest release](https://github.com/Xcelsama/Absolute_Anatomy/releases/latest) and tap **absolute-anatomy.apk** to download it.
2. Open the downloaded file. Android asks once to allow installing apps from your browser (or your Files app). Allow it for that app.
3. Tap **Install**, then **Open**.

Good to know:

- **Android 7.0 or newer** is needed. The file is about 90 MB.
- Android may say the app is "not commonly downloaded" or ask to scan it. That is because it is installed from outside the Play Store. You can check the file is untouched by comparing its **SHA-256** with the one written in the release notes (see below).
- **iPhone, iPad and computers:** use the web version at <https://3datlas.online>. You can install it from the browser's menu as well.

### Check the file (optional)

Each release lists the SHA-256 of `absolute-anatomy.apk`. On a computer you can check your download with:

```
# Windows (PowerShell)
Get-FileHash .\absolute-anatomy.apk -Algorithm SHA256

# macOS or Linux
shasum -a 256 absolute-anatomy.apk
```

The result must match the release notes exactly.

## Updates

When you open the app with an internet connection, it asks GitHub whether a newer release exists (at most twice a day). If there is one, a small card says **"Version X is available"**. Tap **Update**, open the downloaded file and tap **Install**. Your progress is kept, because the update is installed over the old version.

If you installed an early test file (a "debug" build) you may have to uninstall it once before installing the release.

## Privacy in short

- No accounts, no analytics, no advertising, no tracking.
- Your progress, notes and scores are saved on your phone only. Uninstalling the app erases them.
- The app asks for **one permission: internet**. It does not use your camera, microphone, location, contacts or files.
- The only thing it does on its own is the update check above. GitHub sees a request from your internet address, like any website; nothing about you or your study is sent.

Full details: [PRIVACY.md](PRIVACY.md).

## Credits and licences

The 3D bodies are built from **BodyParts3D** (© The Database Center for Life Science, CC BY 4.0) and, for the female body, the **Human Reference Atlas 3D Reference Object Library** (HuBMAP, CC BY 4.0, created from the U.S. National Library of Medicine's Visible Human Project data). Fonts, code libraries and the optional on-device AI models each have their own licences.

The complete list, with authors, licences and what was changed, is at <https://3datlas.online/credits>.

The app itself is free to use under the terms in [LICENSE](LICENSE). Those terms do not change anyone's rights under the third-party licences above.

## Not medical advice

Absolute Anatomy is a study tool for education. It does not diagnose, treat or replace a doctor, a textbook or your lecturers. The 3D bodies show typical anatomy; real bodies vary.

## Report a problem or a mistake

- **A bug or something that does not work:** [open an issue](https://github.com/Xcelsama/Absolute_Anatomy/issues/new/choose). Please say your phone model and Android version.
- **A mistake in an article or a quiz:** use "Report a mistake" in the app, or write to <ms.excel.amadi@gmail.com>.
- **A security problem:** see [SECURITY.md](SECURITY.md).

---

Made by Excel (Xcelsama). To the glory of God.
