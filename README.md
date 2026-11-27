<div align="center">

# 🤟 Sign Reader – All-in-One AI Sign Language & Gesture Translator

> **Real-time AI hand gesture, sign language, and positional multi-digit translator running 100% on-device in the browser using MediaPipe Tasks Vision. Detects two hands simultaneously, uses positional Tens & Ones to formulate 2-digit and 3-digit numbers (e.g. Left: 2, Right: 3 ➔ 23, hold to join ➔ 234), recognizes A–Z sign alphabet and everyday words, and recites spelled sentences & songs in multiple languages.**

[**Live Application**](https://Bhagyashreeg12.github.io/Sign_Reader/) · [Report an Issue](https://github.com/Bhagyashreeg12/Sign_Reader/issues) · [Suggest an Improvement](https://github.com/Bhagyashreeg12/Sign_Reader/issues)

![License](https://img.shields.io/badge/license-MIT-blue)
![Built with](https://img.shields.io/badge/built%20with-MediaPipe%20Vision-0E7C7B)
![Multi-Hand](https://img.shields.io/badge/hands-dual%20hand%20(Tens%20%26%20Ones)-teal)
![Multi-Lingual](https://img.shields.io/badge/speech-multi--lingual%20TTS-purple)
![Zero Modes](https://img.shields.io/badge/engine-unified%20zero--segregation-success)

</div>

---

## ✨ Features

- 👐 **Unified Dual-Hand Positional Numbers**:
  - Show two hands together: **Screen Left = TENS**, **Screen Right = ONES**.
  - Example: Show **2** on left hand and **3** on right hand ➔ Result is instantly recognized as **23**!
  - Wrist badges glow in real-time (`TENS: 2` in cyan and `ONES: 3` in saffron).
  - Supports 0–9 on each hand (both finger count and ASL numbers 6–9), enabling any number from **00 to 99**.
- 🔢 **3-Digit & Multi-Digit Builder**:
  - Built-in sequential number joiner: hold steady for ~1 second to append `23`, then show another digit (e.g., `4`) to automatically formulate **234**!
- 🔤 **Sign Language Alphabet (A–Z)**:
  - Instant geometric sign detection for letters (**A, B, C, D, E, F, I, L, O, R, U, V, W, Y**).
- 💬 **Everyday Sign Words & Gestures**:
  - Recognizes **👍 YES**, **👎 NO**, **🤟 I LOVE YOU**, **✌️ PEACE**, **✋ HELLO / HI**, **🤘 ROCK ON**, **👌 OK / F**, and **❤️ LOVE**.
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
  + Single-hand A–Z letters & common words (YES, NO, ILY, PEACE, HELLO)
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
