---
title: "A predictive wildfire prevention system"
description: "Our CS capstone: IoT sensors, live camera feeds, image classification, and an LLM assistant in one dashboard."
kind: Project
project_url: "https://github.com/muaazwahid/wildfire-prevention-system"
---

Our 2025 capstone at San Francisco Bay University started from a simple observation: wildfire response looked useful but reactive. We wanted a system that gave firefighters, rangers, and environmental agencies a birds-eye view of dangerous spots *before* a fire took hold.

## Who it was for

Different users needed different things from the same data:

- **Firefighters** wanted a map of risky areas to plan resource distribution.
- **Environmental agencies** wanted to measure whether mitigation efforts were working.
- **Rangers** wanted alerts they could carry into the field.
- **The public** was at risk of losing life and property.

## What we built

The system combined four sources of signal:

- **IoT sensors** — ESP32 microcontrollers with DHT22 (temperature/humidity) and MQ2 (gas) sensors, reporting over Wi-Fi
- **Cameras** — live CALFire/FRAP feeds and AlertCalifornia cameras from UC San Diego, with camera data over LTE
- **Image classification** — scikit-learn to recognize visual signs of smoke and fire
- **Generative AI** — Hugging Face Transformers / IBM Granite for data insights, prevention tips, and drafting communications

The frontend was HTML/CSS/JS with Leaflet and OpenStreetMap; the backend was PHP and MySQL with a CORS proxy to bridge the external feeds. The map was the point: a single view where sensor readings, camera detections, and alerts could be read together.

## What I took away

The interesting engineering problem was joining signals with very different cadences and failure modes — a sensor reading every few seconds, a camera frame over LTE, a live feed that may go down. A classifier that flags smoke is only useful if the alert reaches the right person with enough context to act.

> [FILL IN] Which layer I owned (IoT, ML, backend, or frontend), any accuracy/latency numbers, and what happened at the capstone demo.
