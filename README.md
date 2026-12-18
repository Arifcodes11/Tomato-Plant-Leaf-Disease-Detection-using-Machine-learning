# 🍅 Tomato Disease Detection

<p align="center"><a href="https://tomato-disease-detection-roan.vercel.app"><b>🟢 Live app — tomato-disease-detection-roan.vercel.app</b></a></p>

<p align="center"><img src="docs/screenshots/tomato-preview.jpg" alt="Tomato Disease Detection preview" width="680"></p>

Upload or photograph a tomato leaf and get a disease diagnosis **in your browser** — a TensorFlow.js MobileNet model classifies the leaf on your device across 10 classes, with treatment guidance in English and Kannada, live weather-based disease risk, and shareable alerts. The photo is never uploaded.

*Academic mini project (2024) by Mohammed Arif.*

> **Model attribution & limits:** browser inference uses the open-source **DHARTI tomato classifier** (Apache-2.0, MobileNet transfer learning, PlantVillage-derived) loaded from Hugging Face. Clear close-up photos of a single leaf work best; field accuracy is lower, low-confidence results (<55%) are flagged as uncertain, and the output is guidance only — not a substitute for a local agronomist. No accuracy figure is claimed, because none is reported for this project.

## 🚀 Live app features

- 🖼 **Real in-browser diagnosis** — drag-and-drop / upload or camera capture, top-3 probabilities for 10 classes (Early Blight, Late Blight, Bacterial Spot, Leaf Mold, Septoria Leaf Spot, Spider Mites, Target Spot, Yellow Leaf Curl Virus, Mosaic Virus, Healthy), severity and treatment/prevention guidance.
- 🌐 **English / ಕನ್ನಡ** result toggle, with a low-confidence warning.
- 🌤 **Live weather & disease risk** — Open-Meteo (no key), geolocation with Bengaluru fallback; risk is a labelled humidity/rain heuristic.
- 📩 **Share alert** — SMS (`sms:` URI), WhatsApp, copy or download the diagnosis report.
- 🕘 **History** — past diagnoses kept in `localStorage` only.
- 🌿 **Explore in 3D** — interactive Three.js tomato plant visual guide, clearly separate from the real diagnosis.
- 📈 **Mandi price** — clearly labelled sample card linking to Agmarknet for official prices (no fake live feed).

Live app code: [`prototype/`](prototype/) (single-page site, deployed on Vercel) — see [`prototype/README.md`](prototype/README.md).

## 🛠 Tech stack

| Layer | Choice |
|---|---|
| Live app | Vanilla HTML/CSS/JS single-page site (`prototype/index.html`), Inter/Sora typography |
| In-browser ML | TensorFlow.js + DHARTI MobileNet classifier (Apache-2.0, via Hugging Face) |
| 3D | Three.js tomato plant |
| Weather | Open-Meteo API (no key) |
| Original project (2024) | MobileNetV2 / TensorFlow behind a Flask API, React + Node.js/Express (`backend/`), Twilio SMS alerts, Kannada localization |

## 📦 Run the live app locally

```bash
git clone https://github.com/Arifcodes11/Tomato-Plant-Leaf-Disease-Detection-using-Machine-learning.git
cd Tomato-Plant-Leaf-Disease-Detection-using-Machine-learning/prototype
python3 -m http.server 8000
# open http://localhost:8000
```

The model, Three.js and weather load from CDNs, so an internet connection is needed for those; diagnosis itself runs on-device.

## 🔮 Future enhancements

- 📊 Detailed disease reports with treatment suggestions
- 📍 AI-powered farming recommendations based on weather and soil data
- 📱 Mobile app version for Android and iOS

## Author

**Mohammed Arif** — [@Arifcodes11](https://github.com/Arifcodes11)

Happy Farming! 🚜🌿

---

© 2024 Mohammed Arif. All rights reserved.
