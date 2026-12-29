# 🍅 Tomato Disease Detection

<p align="center">
  <a href="https://tomato-disease-detection-roan.vercel.app"><b>🟢 Live app — tomato-disease-detection-roan.vercel.app</b></a>
</p>

<p align="center">
  <img src="docs/screenshots/tomato-preview.jpg" alt="Tomato Disease Detection preview" width="680">
</p>

> **Point a camera at a leaf. Get a diagnosis before the disease spreads.**
> The model runs **in your browser** — the photo is never uploaded.

An academic mini project (2024) by **Mohammed Arif**, rebuilt as a live,
on-device diagnosis studio with guidance in **English and ಕನ್ನಡ (Kannada)**.

## 🌿 How a diagnosis flows

```text
leaf photo ──▶ TensorFlow.js MobileNet ──▶ top-3 probabilities
     │                    (on-device)              │
     └── camera / upload            severity + treatment guidance
                                            │
                     live weather risk ─────┴──▶ SMS / WhatsApp alert
```

## ✨ What's inside

- 🖼 **Real in-browser diagnosis** — upload or photograph one leaf; top-3
  probabilities across **10 classes**: Early Blight, Late Blight, Bacterial
  Spot, Leaf Mold, Septoria Leaf Spot, Spider Mites, Target Spot, Yellow
  Leaf Curl Virus, Mosaic Virus, and Healthy.
- 🌐 **English / ಕನ್ನಡ toggle**, with results under 55% confidence flagged
  as uncertain instead of presented as fact.
- 🌤 **Live weather & disease risk** via Open-Meteo (no API key), with a
  clearly labelled humidity/rain heuristic.
- 📩 **Shareable alerts** — SMS, WhatsApp, copy, or download the report.
- 🕘 **Private history** — past diagnoses stay in `localStorage` only.
- 🌿 **3D plant guide** (Three.js) showing what each condition does —
  kept visually separate from the real diagnosis.
- 📈 **Mandi price card** — labelled sample data, linked to Agmarknet
  for official prices. No fake live feed.

## 🔍 Honest model notes

Browser inference uses the open-source **DHARTI tomato classifier**
(Apache-2.0, MobileNet transfer learning, PlantVillage-derived) loaded
from Hugging Face. Clear close-ups of a single leaf work best; field
accuracy is lower, and the output is guidance only — not a substitute
for a local agronomist. No accuracy figure is claimed, because none is
reported for this project.

## 🛠 Stack

| Layer | Choice |
|---|---|
| Live app | Vanilla HTML/CSS/JS single page in [`prototype/`](prototype/) |
| In-browser ML | TensorFlow.js + DHARTI MobileNet classifier |
| 3D / weather | Three.js · Open-Meteo API |
| Original 2024 system | MobileNetV2/TensorFlow behind a Flask API ([`disease/`](disease/)), React + Node/Express ([`frontend/`](frontend/), [`backend/`](backend/)), Twilio SMS |

## ▶️ Run it locally

```bash
git clone https://github.com/Arifcodes11/Tomato-Plant-Leaf-Disease-Detection-using-Machine-learning.git
cd Tomato-Plant-Leaf-Disease-Detection-using-Machine-learning/prototype
python3 -m http.server 8000   # open http://localhost:8000
```

The model, Three.js, and weather load from CDNs, so first load needs
internet; the diagnosis itself runs on your device.

## 🗂 Repository structure

| Path | What it is |
|---|---|
| [`prototype/`](prototype/) | The live single-page app deployed on Vercel (in-browser TensorFlow.js diagnosis) |
| [`disease/`](disease/) | Original 2024 Flask service; `model.h5` is kept because `disease/main.py` loads it |
| [`frontend/public/`](frontend/public/) | Original React (Vite) app — note it is nested inside `frontend/public/`; left as-is so nothing breaks |
| [`backend/`](backend/) | Original Node/Express + Twilio SMS service (see `backend/.env.example`) |
| [`docs/`](docs/) | Screenshots |

## 👤 Author

**Mohammed Arif** — Software Engineer · [@Arifcodes11](https://github.com/Arifcodes11)

Happy farming! 🚜
