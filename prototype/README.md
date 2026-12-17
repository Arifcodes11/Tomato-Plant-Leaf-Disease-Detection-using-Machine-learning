# Tomato Disease Detection — Animated Prototype

A single-file, animated **prototype demo** of Mohammed Arif's 2024 academic
project, built so anyone can see how the product works without running the
model or the backend.

> **Disclaimer:** This page is a simulation. The diagnosis flow, confidence
> scores, weather, mandi prices and SMS are animated sample data — no image
> is analysed and nothing leaves the browser. It exists to show how the real
> system behaves, because the real output needs the trained model (and, in
> the field, the farmer's leaf photo) to be meaningful.

## What you can try

- Pick one of four sample leaves — Healthy, Early Blight, Late Blight,
  Leaf Mold — and watch the scanning / inference animation produce a
  diagnosis with confidence, severity, treatment and prevention steps.
- Upload your own leaf photo for a local preview (result still simulated,
  and labelled as such).
- Toggle the result between English and Kannada (ಕನ್ನಡ).
- Simulated field weather with a disease-risk indicator, a mandi
  (market) price chart with price-alert note, and a phone mockup showing
  the Twilio SMS alert arriving in Kannada + English.

## How the real system works

1. **Leaf photo** — the farmer uploads a tomato leaf image in the
   React + Tailwind frontend.
2. **Flask API** — the image is sent to the Python inference service.
3. **MobileNetV2 / TensorFlow** — the trained model classifies the disease
   and returns a confidence score.
4. **Weather + market** — the Node.js / Express backend adds live weather
   updates and tomato market-price alerts.
5. **SMS alert** — Twilio texts the diagnosis and advice to the farmer,
   with Kannada language support.

Real project: https://github.com/Arifcodes11/Tomato-Plant-Leaf-Disease-Detection-using-Machine-learning

## Running this prototype

Open `index.html` in any browser — it is fully self-contained
(vanilla HTML/CSS/JS, inline SVG, Google Fonts only).
