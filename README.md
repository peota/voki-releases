<div align="center">

<picture>
  <source media="(prefers-color-scheme: dark)" srcset=".github/assets/voki-lockup-light.svg">
  <img src=".github/assets/voki-lockup-dark.svg" alt="Voki" width="300">
</picture>

**Type with your voice.**

Hold a key, say it, and the text lands wherever you were typing.<br>
Free speech-to-text that runs on your own computer.

<a href="https://github.com/peota/voki-releases/releases/latest"><img src="https://img.shields.io/badge/Download_Voki-6e86ff?style=for-the-badge&logo=github&logoColor=white" alt="Download Voki" height="36"></a>

Windows · macOS &nbsp;|&nbsp; [Features](#features) · [Themes](#six-themes-for-the-overlay) · [Download](#download) · [Getting started](#getting-started) · [Feedback](#feedback)

[![Latest release](https://img.shields.io/github/v/release/peota/voki-releases?label=release&color=6e86ff)](https://github.com/peota/voki-releases/releases/latest)
[![Downloads](https://img.shields.io/github/downloads/peota/voki-releases/total?color=6e86ff)](https://github.com/peota/voki-releases/releases)
[![Built with Tauri](https://img.shields.io/badge/built_with-Tauri_2-24c8db)](https://tauri.app)

<br>

<img src=".github/assets/tour.gif" alt="A Windows desktop with chat, mail, an assistant and notes open. The camera pushes in on the chat box while F2 is held and Voki's recording pill listens; the spoken message is pasted and sent. It pans to mail and to the assistant, where a reply and a prompt are dictated the same way. Then Wi-Fi is switched off in Quick Settings and a note is still dictated: no internet, still works. Ends on Voki: Type with your voice. Free, no account, runs on your computer so your audio never leaves it." width="100%">

</div>

---

You know what you want to say long before your fingers catch up. Hold your hotkey, talk, and let go. Voki turns your speech into text on your own GPU, copies it, and pastes it into the app you were in: an email, a chat, a document, or a prompt for your AI assistant.

There's no account and no subscription. Your voice stays on your computer unless you choose the cloud engine.

## Features

<table>
<tr>
<td width="50%" valign="top">
<img src=".github/assets/recording.png" alt="Voki's Recording settings: the push-to-talk hotkey, hold or toggle mode, microphone and focus mode">
<h3>Hold a key, talk, done</h3>
Push-to-talk with any hotkey, held down or toggled. Voki copies the text and can paste it straight into the app you're in. Toggle auto-paste anytime with <kbd>Alt</kbd>+<kbd>Shift</kbd>+<kbd>V</kbd>.
</td>
<td width="50%" valign="top">
<img src=".github/assets/speech.png" alt="Voki's Speech settings: on-device or cloud transcription and the Whisper models, including Hebrew Turbo">
<h3>Private, and fast on your GPU</h3>
Whisper runs on your own machine, accelerated by your graphics card (Vulkan on Windows, Metal on macOS). Pick a model from Base to Medium, or Hebrew Turbo by ivrit.ai. Prefer the cloud? Deepgram Nova-3 is one switch away.
</td>
</tr>
<tr>
<td width="50%" valign="top">
<img src=".github/assets/translation.png" alt="Voki's Translation settings: target language, writing style and OpenAI API key">
<h3>Translate as you speak</h3>
Speak in one language and paste in another. Choose from 20 target languages and a writing style, from casual to formal. Translation uses your own OpenAI key.
</td>
<td width="50%" valign="top">
<img src=".github/assets/appearance.png" alt="Voki's Appearance settings: six overlay themes and a row of two-tone color swatches">
<h3>Make it yours</h3>
Choose how the recording overlay looks and give it one of seven two-tone colors, from Sakura Dusk to Royal Gold. Drag the overlay anywhere on screen.
</td>
</tr>
</table>

## Six themes for the overlay

<img src=".github/assets/themes.png" alt="The six overlay themes while someone talks: Equalizer, Live Wire, Awakened (glowing anime eyes), Manga Eye (a torn manga panel), Particle Globe and Ki Charge (an anime energy ball)" width="100%">

Every theme follows your voice as you talk. Equalizer is a live spectrum, Live Wire is a crackling bolt, and Awakened is a pair of glowing anime eyes. The last three replace the pill altogether: Manga Eye tears open a manga panel, Particle Globe is a sphere of light, and Ki Charge is an anime energy ball. They also show translating and copying in their own style.

### And the rest

- **Many languages.** Dictate in English, Hebrew, Spanish, French and many more.
- **Ready when you are.** The model warms up in the background, so even the first dictation is quick.
- **Focus mode.** Lowers your other audio while you record.
- **Light on your computer.** A small native app that lives in the tray and stays out of the way.
- **Updates itself.** Voki tells you when a new version is out and installs it for you.

## Download

Get the latest version from the [releases page](https://github.com/peota/voki-releases/releases/latest).

| Platform              | File                         |
| --------------------- | ---------------------------- |
| Windows               | `Voki_x.y.z_x64-setup.exe`   |
| macOS (Apple Silicon) | `Voki_x.y.z_aarch64.dmg`     |
| macOS (Intel)         | `Voki_x.y.z_x64.dmg`         |

<details>
<summary><b>First launch: the builds aren't code-signed yet</b></summary>
<br>

- **Windows:** SmartScreen may warn about an unknown publisher. Click **More info → Run anyway**.
- **macOS:** right-click Voki and choose **Open**. On macOS 15 and later, try to open it once, then go to **System Settings → Privacy & Security** and click **Open Anyway**. Or run:
  ```sh
  xattr -dr com.apple.quarantine /Applications/Voki.app
  ```

</details>

## Getting started

1. Install Voki and open it from the tray.
2. Pick your speech engine: on this device (free, offline) or cloud (Deepgram, needs an API key). For on-device, Voki downloads a model for you.
3. Hold your hotkey and talk.
4. Let go. The text is on your clipboard, or already typed into the app you're in.

## Feedback

Found a bug or have an idea? [Open an issue](https://github.com/peota/voki-releases/issues/new).

If Voki saves you some typing, a ⭐ helps other people find it. To hear about new versions, choose **Watch → Custom → Releases**.
