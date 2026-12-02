<div align="center">

# 🤟 Sign Reader – All-in-One AI Sign Language & Gesture Translator

> **Real-time AI hand gesture, sign language, and positional multi-digit translator running 100% on-device in the browser using MediaPipe Tasks Vision. Detects two hands simultaneously, uses positional Tens & Ones to formulate 2-digit and 3-digit numbers (e.g. Left: 2, Right: 3 ➔ 23, hold to join ➔ 234), recognizes A–Z sign alphabet and everyday words, and recites spelled sentences & songs in multiple languages — complete with SVG visual sign charts and a beginner Message-to-Sign translator.**

[**Live Application**](https://Bhagyashreeg12.github.io/Sign_Reader/) · [Report an Issue](https://github.com/Bhagyashreeg12/Sign_Reader/issues) · [Suggest an Improvement](https://github.com/Bhagyashreeg12/Sign_Reader/issues)

![License](https://img.shields.io/badge/license-MIT-blue)
![Built with](https://img.shields.io/badge/built%20with-MediaPipe%20Vision-0E7C7B)
![Multi-Hand](https://img.shields.io/badge/hands-dual%20hand%20(Tens%20%26%20Ones)-teal)
![Multi-Lingual](https://img.shields.io/badge/speech-multi--lingual%20TTS-purple)
![Zero Modes](https://img.shields.io/badge/engine-unified%20zero--segregation-success)
![Visual Charts](https://img.shields.io/badge/charts-SVG%20hand%20guide-orange)

</div>

---

## ✨ Features

- 💬 **Beginner Message-to-Sign Translator ("How Do I Sign This?")**:
  - Don't know sign language yet, but want to convey something to someone? Type any word, name, sentence, or multi-digit number (e.g. `HELLO 23`, `I LOVE YOU`, `234`) and instantly get a step-by-step **visual SVG hand-pose sequence** showing which fingers to raise or fold!
- 📖 **Interactive Visual Sign Chart (Full A–Z, 0–99, Words & Songs)**:
  - Complete visual reference cards with custom SVG finger diagrams, instant search, category filters, and detailed step-by-step modal breakdowns.
  - One-click `➕ Insert` and `🔊 Listen to Pronunciation` for every sign.
- 👐 **Unified Dual-Hand Positional Numbers**:
  - Show two hands together: **Screen Left = TENS**, **Screen Right = ONES**.
  - Example: Show **2** on left hand and **3** on right hand ➔ Result is instantly recognized as **23**!
  - Wrist badges glow in real-time (`TENS: 2` in cyan and `ONES: 3` in saffron).
  - Supports 0–9 on each hand (finger count 0–5 and ASL numbers 6–9), enabling any number from **00 to 99**.
- 🔢 **3-Digit & Multi-Digit Builder**:
  - Built-in sequential number joiner: hold steady for ~1 second to append `23`, then show another digit (e.g., `4` spread fingers) to automatically formulate **234**!
- 🔤 **Sign Language Alphabet (A–Z)**:
  - Complete A–Z visual chart with live camera AI detection for core geometric letters (**A, B, C, D, F, H, I, L, O, R, S, U, V, W, Y**) and full fingerspelling diagrams for all 26 letters.
- 💬 **Everyday Sign Words & Gestures**:
  - Recognizes **👍 YES**, **👎 NO**, **🤟 I LOVE YOU**, **❤️ LOVE** (both hands ILY), **✌️ PEACE**, **✋ HELLO / HI**, **🤘 ROCK ON**, and **👌 OK / F**.
- 🎶 **Song Lyrics & Verses**:
  - Write multi-line lyrics and poetry using the dedicated `↵ New Line (Verse)` and `␣ Space` buttons.
  - One-click sample inspirations for popular songs (*Twinkle Twinkle Little Star*, *We Will Rock You*, *I Love You*).
- 🗣️ **Multi-Lingual Text-to-Speech**:
  - Reads out spelled sentences, multi-digit numbers, and songs aloud in **English (US/UK)**, **Hindi (भारत)**, **Spanish (Español)**, **French (Français)**, **German (Deutsch)**, and **Japanese (日本語)**.
- ⚡ **Zero Mode Segregation**:
  - Numbers, letters, words, sentences, and songs all operate concurrently inside one unified AI loop. No mode toggles needed!
- 🔒 **100% Private & On-Device**:
  - All video processing occurs strictly on your local device via WebAssembly/WebGL. Zero frames are ever transmitted to any external server.

---

## 🚀 Live Demo

The application is deployed directly via GitHub Pages:
👉 **[https://Bhagyashreeg12.github.io/Sign_Reader/](https://Bhagyashreeg12.github.io/Sign_Reader/)**

---

## 🛠️ How It Works

```
Dual-Hand Video Feed (Mirrored)
              │
              ▼
MediaPipe HandLandmarker (numHands: 2, 21 Landmarks per hand)
              │
              ▼
Screen Visual X Sorting (1 - rawX)
  ├── Visual Left Hand  ──► TENS (0–9)
  └── Visual Right Hand ──► ONES (0–9)
              │
              ▼
Positional Calculation (Tens × 10 + Ones ➔ e.g. 23)
  + Single-hand A–Z letters & common words (YES, NO, ILY, LOVE, PEACE, HELLO)
              │
              ▼
Temporal Majority Smoothing (Window: 7 frames)
              │
              ▼
Hold-to-Type (950ms) with Multi-Digit Append (e.g. 23 + 4 ➔ 234)
              │
              ▼
Continuous Sentence / Song Builder ──► Web Speech Synthesis
```

---

## 💻 Local Development

Run locally using any static web server:

```bash
git clone https://github.com/Bhagyashreeg12/Sign_Reader.git
cd Sign_Reader
python -m http.server 8000
```

Open `http://localhost:8000` in Google Chrome or any modern browser supporting WebRTC and WebGL.

---

## 📄 License

Licensed under the [MIT License](LICENSE).

## 👩‍💻 Author

**Bhagyashree Ghosh**
- GitHub: [@Bhagyashreeg12](https://github.com/Bhagyashreeg12)
- LinkedIn: [Bhagyashree Ghosh](https://www.linkedin.com/in/bhagyashreeg4/)
