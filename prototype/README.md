# Tomato Disease Detection — Animated 3D Prototype (v2)

A proper single-page website recreating Mohammed Arif's 2024 academic
project, with an interactive **Three.js 3D tomato plant** at its centre.

> **Why a prototype:** the real system needs its trained MobileNetV2
> (TensorFlow) model running behind a Flask API, connected to live
> weather, market-price and Twilio SMS services. That setup is not hosted
> here, so a real leaf photo cannot be diagnosed on this page. Instead,
> the site animates the full flow in 3D and shows what the output looks
> like. **All diagnoses, confidence values, weather figures and prices
> are illustrative sample data — not real model predictions.** No
> accuracy figure is claimed, because the project README reports none.

## What's on the page

- **Overview** — what the product does, with a system snapshot
  (MobileNetV2/TensorFlow, Flask, React + Tailwind, Node/Express, Twilio).
- **Prototype notice** — why there is no live demo here, stated plainly.
- **3D demo** — a stylised Three.js tomato plant (pot, stem, branches,
  leaves, tomatoes, soft shadows, gentle sway). Drag to rotate, scroll
  to zoom; it slowly auto-orbits when idle. Pick a sample condition
  (Healthy / Early Blight / Late Blight / Leaf Mold) and run the
  diagnosis: a scan ring sweeps up the plant, affected leaves show
  disease spots and pulse, then the sample output appears.
- **Sample output** — diagnosis result panel (condition, severity,
  sample class probabilities, treatment/prevention guidance) with an
  English/ಕನ್ನಡ toggle, plus sample weather + disease-risk, mandi
  price and Twilio SMS cards.
- **How the real system works** — leaf photo → Flask API →
  MobileNetV2/TensorFlow → result with weather & market price → SMS
  alert, with the tech stack from the project README.

Typography: Inter (body/UI), Sora (headings), JetBrains Mono (small
data labels), Noto Sans Kannada. Light, clean, professional layout;
responsive; `prefers-reduced-motion` respected; 3D rendering pauses
off-screen and falls back gracefully without WebGL.

Real project: https://github.com/Arifcodes11/Tomato-Plant-Leaf-Disease-Detection-using-Machine-learning

## Running it

Serve the folder over HTTP (the Three.js module loads from CDN):

```bash
python3 -m http.server 8000
# open http://localhost:8000
```
