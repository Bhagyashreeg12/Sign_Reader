<div align="center">

# 🤟 Sign Reader – All-in-One AI Sign Language Interpreter

> **Real-time AI hand gesture, sign language, and positional multi-digit interpreter running 100% on-device in the browser using MediaPipe Tasks Vision. Features a live webcam + white-on-black hand silhouette mask (`thresh` view), a blackboard live interpreter, positional 2-digit & 3-digit numbers (`Left = Tens`, `Right = Ones`, e.g. `23`, `234`), full A–Z visual symbol charts ("What Says What"), and multi-lingual voice output.**

[**Live Application**](https://Bhagyashreeg12.github.io/Sign_Reader/) · [Symbol Reference Table](#-visual-symbol-reference-what-says-what) · [Report an Issue](https://github.com/Bhagyashreeg12/Sign_Reader/issues)

![License](https://img.shields.io/badge/license-MIT-blue)
![Built with](https://img.shields.io/badge/built%20with-MediaPipe%20Vision-0E7C7B)
![Multi-Hand](https://img.shields.io/badge/hands-dual%20hand%20(Tens%20%26%20Ones)-teal)
![Multi-Lingual](https://img.shields.io/badge/speech-multi--lingual%20TTS-purple)
![Zero Modes](https://img.shields.io/badge/engine-unified%20zero--segregation-success)
![Visual Charts](https://img.shields.io/badge/charts-silhouette%20symbol%20guide-orange)

</div>

---

## ✨ Key Capabilities

- 🖤 **Live Hand Silhouette Mask (`Thresh` View) + Webcam Stage**:
  - Displays your webcam feed with bounding boxes & `TENS`/`ONES` badges alongside a real-time **white-on-black hand silhouette canvas** so you can visually match your hand posture directly against the chart silhouettes.
- 🧾 **Blackboard Live Interpreter**:
  - Clean high-contrast readout showing **Predicted Symbol / Meaning**, confidence meter, hold-to-append bar, and continuous **Sentence, Number & Song Builder**.
- 📖 **Clear Symbol Chart — "What Says What"**:
  - Every gesture is displayed on a high-contrast white-on-black silhouette tile with its **exact symbol, spoken meaning, and finger anatomy**.
  - Includes a **Beginner Message-to-Sign Translator** (*"How Do I Sign This?"*): type any word, name, or number (e.g. `HELLO 23`, `I LOVE YOU`, `234`) to generate a step-by-step silhouette guide.
- 👐 **Positional 2-Digit & 3-Digit Numbers (Zero Mode Switching)**:
  - **2 Hands**: Screen-Left = **TENS**, Screen-Right = **ONES** (e.g., `2` on Left & `3` on Right ➔ **23**). Supports `0–9` on each hand for **00 to 99**.
  - **3+ Digits**: Hold steady ~1s to append `23`, then show another digit (e.g., `4` spread fingers) ➔ automatically joins to form **234**.
- 🗣️ **Multi-Lingual Speech & Songs**:
  - Reads sentences, numbers, and multi-line song verses aloud in **English (US/UK)**, **Hindi (भारत)**, **Spanish (Español)**, **French (Français)**, **German (Deutsch)**, and **Japanese (日本語)**.

---

## 📖 Visual Symbol Reference ("What Says What")

| Symbol | Category | Exact Hand Pose | What It Conveys | Live Camera AI |
|---|---|---|---|---|
| **23** | Positional 2-Digit | Left hand = `2` up, Right hand = `3` up | Number **23** (`Tens × 10 + Ones`) | ✅ Auto |
| **234** | Positional 3-Digit | Show `23`, hold ~1s, then show `4` spread | Number **234** (`23` + `4`) | ✅ Auto |
| **0** | Digit / Letter S | Closed fist, thumb folded across front | Digit **0** / Letter **S** | ✅ Auto |
| **1–5** | Single Digits | `1`–`5` extended fingers (`4` spread apart) | Digits **1, 2, 3, 4, 5** | ✅ Auto |
| **6–9** | ASL Digits | Thumb tip touches Pinky (`6`), Ring (`7`), Middle (`8`), Index (`9`) | Digits **6, 7, 8, 9** | ✅ Auto |
| **A, B, C, D, F, H, I, L, O, R, S, U, V, W, Y** | Alphabet | Standard ASL single-hand shapes (`B` = 4 fingers pressed together) | Letters **A–Z** (live core + full A–Z silhouette chart) | ✅ Auto / 📖 Chart |
| **👍 YES** | Word | Closed fist with thumb pointing straight up | **YES / Agree** | ✅ Auto |
| **👎 NO** | Word | Closed fist with thumb pointing straight down | **NO / Disagree** | ✅ Auto |
| **🤟 ILY** | Phrase | Thumb + Index + Pinky extended (`I + L + Y`) | **I LOVE YOU** | ✅ Auto |
| **❤️ LOVE** | 2-Hand Word | Hold `🤟` ILY on both hands together | **LOVE** | ✅ Auto |
| **✋ HELLO** | Greeting | Open palm with all 5 fingers spread | **HELLO / HI** | ✅ Auto |
| **✌️ PEACE** | Word | Index + Middle spread in a `V` | **PEACE / Victory** | ✅ Auto |
| **🤘 ROCK** | Word | Index + Pinky up, Middle & Ring folded | **ROCK ON** | ✅ Auto |
| **👌 OK** | Word | Thumb + Index ring, other 3 fingers up | **OK / Letter F** | ✅ Auto |

---

## 🚀 Live Application

Open directly in Chrome, Edge, or any modern WebRTC browser:
👉 **[https://Bhagyashreeg12.github.io/Sign_Reader/](https://Bhagyashreeg12.github.io/Sign_Reader/)**

---

## 🛠️ Architecture

```
Dual-Hand Webcam Stream
        │
        ▼
MediaPipe HandLandmarker (numHands: 2, 21 3D Landmarks per hand)
        │
        ├──► Live Webcam Overlay (Bounding Box + TENS / ONES Wrist Tags)
        ├──► Live B&W Silhouette Mask ("Thresh" Canvas)
        │
        ▼
Unified Single-Loop Classifier (Zero Mode Segregation)
  ├── 2 Hands: Screen-Left (TENS 0–9) × 10 + Screen-Right (ONES 0–9)  [e.g. 23]
  ├── 2 Hands: Word Combos (Double Thumbs-Up = YES!, Double 🤟 = LOVE)
  └── 1 Hand : Digits (0–9), Alphabet (A–Z), Words (YES, NO, ILY, HELLO, PEACE, ROCK, OK)
        │
        ▼
Temporal Smoothing (7 frames) ──► Hold-to-Type (950ms) + Sequential Digit Join (23 + 4 ➔ 234)
        │
        ▼
Blackboard Text & Song Verse Builder ──► Web Speech Synthesis (7 Languages)
```

---

## 💻 Local Development

```bash
git clone https://github.com/Bhagyashreeg12/Sign_Reader.git
cd Sign_Reader
python -m http.server 8000
```

Open `http://localhost:8000` and click **Start camera**.

---

## 📄 License

Released under the [MIT License](LICENSE).

## 👩‍💻 Author

**Bhagyashree Ghosh**
- GitHub: [@Bhagyashreeg12](https://github.com/Bhagyashreeg12)
- LinkedIn: [Bhagyashree Ghosh](https://www.linkedin.com/in/bhagyashreeg4/)
