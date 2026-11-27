<div align="center">

# 🤟 Sign Reader

> **Real-time hand sign & gesture recognition in the browser using MediaPipe and k-NN. Teach custom signs, count fingers, and spell words using your webcam — 100% on-device & privacy-friendly.**

[**Live Demo**](https://Bhagyashreeg12.github.io/Sign_Reader/) · [Report a Bug](https://github.com/Bhagyashreeg12/Sign_Reader/issues) · [Request a Feature](https://github.com/Bhagyashreeg12/Sign_Reader/issues)

![License](https://img.shields.io/badge/license-MIT-blue)
![Built with](https://img.shields.io/badge/built%20with-MediaPipe-0E7C7B)
![No backend](https://img.shields.io/badge/backend-none-lightgrey)
![Privacy](https://img.shields.io/badge/video-stays%20on%20device-success)

</div>

---

## Why this project?

Most sign recognition tutorials are locked to American Sign Language and need Python, a GPU, or a server. **Sign Reader** runs fully in the browser and lets **you** define the signs, which makes it usable for **Indian Sign Language (ISL)**, regional gestures, or any custom hand shapes.

## Features

- **Live hand tracking** with 21 landmarks drawn in real-time over the webcam feed
- **Finger counter** (0 to 5) that works instantly, for any hand orientation or rotation
- **Train your own signs** by recording ~150 samples per sign in seconds
- **Word builder**: hold a sign steady for ~1 second to append it to the text
- **Text-to-speech** (Web Speech API) to read the spelled text aloud
- **Export / import** your taught signs as JSON to transfer them between devices
- **Privacy first**: all inference runs client-side in WebAssembly/GPU; no video stream ever leaves your device
- **Cross-platform**: works seamlessly on desktop and mobile browsers, with responsive light and dark themes

## How it works

```
Webcam frame
    │
    ▼
MediaPipe Hand Landmarker ──► 21 (x, y, z) landmarks
    │
    ▼
Normalise: subtract wrist, divide by hand size, mirror left hand
    │
    ▼
k-Nearest-Neighbour (k = 5, distance-weighted) ──► label + confidence
    │
    ▼
Majority vote over last 10 frames ──► stable prediction ──► text builder
```

Because coordinates are normalized relative to the wrist and scaled by hand size, predictions remain robust regardless of hand position or distance from the camera. The distance-weighted k-NN classifier requires **no training delay**—new gestures take effect immediately upon recording.

## Quick start

The camera API requires `https://` or `localhost`.

```bash
git clone https://github.com/Bhagyashreeg12/Sign_Reader.git
cd Sign_Reader
python -m http.server 8000
```

Open <http://localhost:8000>, click **Start camera**, and grant webcam access.

## Usage

1. **Finger count**: show your hand and the number of raised fingers appears.
2. Switch to **My signs**.
3. Type a name (e.g. `A`), make the sign, press **Record 150 samples**, and move your hand slightly while it records.
4. Repeat for at least two signs.
5. Make a sign and hold it steady. The progress bar fills and the character is added to the text.
6. Lower your hand to repeat the same letter, and click **Speak** to read the text aloud.

**Tips for better accuracy:**
- Ensure even lighting and a plain background.
- Record each sign from slightly varying angles and distances.
- Visually similar hand shapes (e.g. M, N, S) benefit from additional recorded samples.
- Train the gestures with the hand you plan to use during inference.

## Deploy your own copy

### GitHub Pages (1-Click)
1. Push this repository to GitHub.
2. Navigate to **Settings → Pages**.
3. Under **Build and deployment → Branch**, choose `main` and `/ (root)`, then click **Save**.
4. Your application will be live at `https://Bhagyashreeg12.github.io/Sign_Reader/`!

### Netlify / Vercel
- **Netlify:** Drag and drop this folder onto [app.netlify.com/drop](https://app.netlify.com/drop).
- **Vercel:** Import the repository, leave the build command empty, and deploy.

## Tech stack

| Component | Technology |
|---|---|
| Hand Tracking & Landmarks | [MediaPipe Tasks Vision](https://developers.google.com/mediapipe/solutions/vision/hand_landmarker) |
| Classification Engine | Custom Distance-Weighted k-NN in Vanilla JavaScript |
| Interface & Styling | Semantic HTML5, CSS3 Custom Properties & ES Modules |
| Gesture Storage | Client-side `localStorage` with JSON Import/Export |
| Speech Synthesis | Browser Web Speech API |

## Project structure

```
Sign_Reader/
├── index.html    # Full application: UI, MediaPipe pipeline, and k-NN classifier
├── LICENSE       # MIT License
└── README.md     # Documentation and setup instructions
```

## Limitations & Roadmap

- **Current scope:** Recognizes static hand shapes. Multi-frame dynamic gestures (e.g. waving) are planned for future iterations.
- **Tracking:** Currently optimized for single-hand gestures.
- **Roadmap:**
  - [ ] Pre-packaged Indian Sign Language (ISL) baseline gesture dictionary
  - [ ] Sequence modeling (LSTM / Transformer) for dynamic continuous gestures
  - [ ] Dual-hand landmark tracking support
  - [ ] Interactive learning mode with gesture accuracy feedback
  - [ ] Progressive Web App (PWA) offline installation

## License

Released under the [MIT License](LICENSE).

## Author

**Bhagyashree Ghosh**
- 🐙 GitHub: [@Bhagyashreeg12](https://github.com/Bhagyashreeg12)
- 💼 LinkedIn: [Bhagyashree Ghosh](https://www.linkedin.com/in/bhagyashreeg4/)
