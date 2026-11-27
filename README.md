<div align="center">

# 🤟 Sign Reader v2.0

> **Real-time AI sign language, gesture & multi-hand speech translator in the browser using MediaPipe and k-NN. Detects both hands (up to 10 fingers), recognizes A–Z sign alphabet, and spells spoken sentences in multiple languages — 100% on-device & privacy-friendly.**

[**Live Demo**](https://Bhagyashreeg12.github.io/Sign_Reader/) · [Report a Bug](https://github.com/Bhagyashreeg12/Sign_Reader/issues) · [Request a Feature](https://github.com/Bhagyashreeg12/Sign_Reader/issues)

![License](https://img.shields.io/badge/license-MIT-blue)
![Built with](https://img.shields.io/badge/built%20with-MediaPipe-0E7C7B)
![Multi-Hand](https://img.shields.io/badge/hands-dual%20hand%20(up%20to%2010)-teal)
![Multi-Lingual](https://img.shields.io/badge/speech-multi--lingual-purple)
![Privacy](https://img.shields.io/badge/video-stays%20on%20device-success)

</div>

---

## What's New in v2.0?

- 👐 **Dual-Hand Tracking (0–10 Fingers)**: Detects and draws both hands simultaneously with distinct color paths. Count up to 10 fingers in real time (`Left + Right = Total`).
- 🔤 **Built-in Sign Language Alphabet & Gestures**: Instant, zero-training recognition for common letters (**A, B, C, D, E, F, I, L, O, U, V, W, Y**) and essential signs (**👍 YES, 👎 NO, 🤟 ILY, ✌️ PEACE, ✋ HELLO, ✊ FIST**).
- 🗣️ **Multi-Language Spoken Sentences**: Converts spelled words and sentences into spoken audio in English (US/UK), Hindi (भारत), Spanish, French, and German via the Web Speech API.
- 🎓 **Custom Gesture Studio**: Teach and save any regional sign (Indian Sign Language, ASL, or custom hand codes) with distance-weighted k-NN and JSON export/import.

---

## 3 Flexible Operating Modes

| Mode | Capability | Ideal For |
|---|---|---|
| **1. Sign Language (A–Z & Words)** | Instant alphabet letter recognition + common signs | Finger spelling words, lyrics, and phrases |
| **2. 10 Fingers (0–10)** | Simultaneous dual-hand finger counting | Math, counting, and numerical communication |
| **3. My Custom Signs** | Train your own gestures with ~150 webcam frames | Specialized regional signs, custom codes, emojis |

---

## How It Works

```
Dual-Hand Webcam Stream
         │
         ▼
MediaPipe Hand Landmarker (numHands: 2) ──► 2 × 21 3D Landmarks
         │
         ▼
Scale & Wrist Normalization + Geometric Feature Extraction
         │
         ▼
Multi-Branch Classifier:
  ├── Dual-Hand Finger Counter (0 to 10)
  ├── Pre-calibrated A–Z Sign Alphabet Engine
  └── Distance-Weighted k-NN Classifier (Custom Signs)
         │
         ▼
Temporal Majority Smoothing (Window: 8 frames)
         │
         ▼
Continuous Sentence Builder ──► Web Speech API (English / Hindi / Spanish / French)
```

---

## Quick Start (Run Locally)

The webcam API requires `https://` or `localhost`.

```bash
git clone https://github.com/Bhagyashreeg12/Sign_Reader.git
cd Sign_Reader
python -m http.server 8000
```

Open <http://localhost:8000>, click **Start camera**, and bring your hands into view!

---

## Live Deployment (GitHub Pages)

This project is deployed and live at:
👉 **`https://Bhagyashreeg12.github.io/Sign_Reader/`**

---

## License

Released under the [MIT License](LICENSE).

## Author

**Bhagyashree Ghosh**
- 🐙 GitHub: [@Bhagyashreeg12](https://github.com/Bhagyashreeg12)
- 💼 LinkedIn: [Bhagyashree Ghosh](https://www.linkedin.com/in/bhagyashreeg4/)
