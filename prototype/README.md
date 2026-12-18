# Tomato Disease Detection — Working Web App

A proper single-page website for Mohammed Arif's 2024 academic project,
now with **real in-browser diagnosis**: upload or photograph a tomato
leaf and a TensorFlow.js model classifies it on your device — the photo
is never uploaded. Includes an interactive Three.js 3D tomato plant as
a visual guide.

> **Model attribution & limits:** browser inference uses the
> open-source **DHARTI tomato classifier** (Apache-2.0, MobileNet
> transfer learning, PlantVillage-derived) loaded from Hugging Face.
> Mohammed Arif's original project architecture is MobileNetV2 /
> TensorFlow behind a Flask API, with a React + Node/Express web app
> and Twilio SMS alerts. Clear close-up photos of a single leaf work
> best; field accuracy is lower, low-confidence results (<55%) are
> flagged as uncertain, and the output is guidance only — not a
> substitute for a local agronomist. No accuracy figure is claimed,
> because the project README reports none.

## What's on the page

- **Diagnosis studio** — drag-and-drop / file upload or camera capture
  (getUserMedia with fallback), crop guidance, lazy model loading with
  status + retry, real top-3 probabilities for 10 classes (Early
  Blight, Late Blight, Bacterial Spot, Leaf Mold, Septoria Leaf Spot,
  Spider Mites, Target Spot, Yellow Leaf Curl Virus, Mosaic Virus,
  Healthy), severity, treatment/prevention guidance, English/ಕನ್ನಡ
  result toggle, low-confidence warning.
- **Explore in 3D** — Three.js tomato plant; pick a sample condition
  to see affected leaves highlighted. Clearly separate from the real
  diagnosis.
- **Live weather & disease risk** — Open-Meteo (no key), geolocation
  with Bengaluru fallback; risk is a labelled humidity/rain heuristic.
- **Mandi price** — clearly labelled sample card with a link to
  Agmarknet for official prices (no fake live feed).
- **Share alert** — SMS (`sms:` URI), WhatsApp, copy report and
  download report with the diagnosis text. Server-sent Twilio SMS from
  the original design needs backend credentials, so browser sharing is
  used here.
- **History** — past diagnoses (thumbnail, result, date) in
  localStorage only, with delete/clear.
- **How it works** — leaf photo → TensorFlow.js MobileNet inference in
  browser → result + weather risk → share alert, plus original
  architecture background.
- **Favicon** — `favicon.svg` tomato/leaf logo, also used in the nav.

Typography: Inter (body/UI), Sora (headings), JetBrains Mono (small
data labels), Noto Sans Kannada. Light, clean, professional layout;
responsive; `prefers-reduced-motion` respected; 3D rendering pauses
off-screen and falls back gracefully without WebGL.

Live app: https://tomato-disease-detection-roan.vercel.app

Real project: https://github.com/Arifcodes11/Tomato-Plant-Leaf-Disease-Detection-using-Machine-learning

## Running it

Serve the folder over HTTP (model, Three.js and weather load from CDNs):

```bash
python3 -m http.server 8000
# open http://localhost:8000
```

---

© 2024 Mohammed Arif. All rights reserved.
