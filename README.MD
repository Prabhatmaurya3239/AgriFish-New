# AgriFish

**AI-powered crop care platform** that detects plant diseases instantly, guides farmers with voice-based advice, and connects them to nearby spray workers for fast on-field treatment. It offers unlimited free detection, multi-language support, and reliable, low-cost farm assistance.

---

## Table of Contents

* [Overview](#overview)
* [Key Features](#key-features)
* [Why AgriFish?](#why-agrifish)
* [Architecture](#architecture)
* [Technology Stack](#technology-stack)
* [Installation (Developer / Prototype)](#installation-developer--prototype)
* [Usage (Farmer & Worker flows)](#usage-farmer--worker-flows)
* [Model & Dataset](#model--dataset)
* [API Endpoints (example)](#api-endpoints-example)
* [Admin Dashboard & Analytics](#admin-dashboard--analytics)
* [Security & Privacy](#security--privacy)
* [Roadmap & Future Work](#roadmap--future-work)
* [Contributing](#contributing)
* [License & Contact](#license--contact)

---

## Overview

AgriFish is a mobile-first platform for small and marginal farmers to rapidly detect crop diseases using computer vision, receive voice and chat guidance in regional languages, and — when necessary — book a trained spray worker to treat the field. The platform focuses on sustainability by recommending eco-friendly remedies, minimizing unnecessary pesticide use, and creating local employment for spray operators.

**Short tagline:** *Empowering farmers, protecting crops — AI + Voice + On-field Service.*

---

## Key Features

* **Unlimited free disease detection** (image-based).
* **Multi-language voice assistant & chatbot** for low-literacy users.
* **Severity scoring** (mild / moderate / critical) and treatment recommendations.
* **On-demand spray booking** (GPS-based nearest-worker allocation).
* **Worker app** for registration, availability, live tracking and job updates.
* **Low-cost pesticide supply model** (optional integration to help workers source inputs).
* **Offline / low-bandwidth support**: voice + SMS fallback for basic workflows.
* **Admin analytics**: region-wise disease trends, worker performance, and treatment logs.

---

## Why AgriFish?

Many existing apps provide detection or advisory only. AgriFish closes the loop end-to-end: detect → guide → treat. The app is designed specifically for rural usability (voice-first UI, regional languages) and operational readiness (worker booking, tracking, and affordable inputs).

---

## Architecture

**High-level components:**

1. **Farmer App (Flutter / React Native)**

   * Image capture, voice chatbot, booking UI, local caching for offline.
2. **Worker App (Flutter / React Native)**

   * Registration, availability toggle, job accept/reject, live GPS tracking.
3. **Backend (Django / Node.js)**

   * REST/GraphQL APIs, job allocation logic, authentication, notification service.
4. **AI Engine**

   * CNN model (TensorFlow / PyTorch) trained on PlantVillage + custom labelled data for local crops.
   * Real-time inference service (TensorFlow Serving / TorchServe).
5. **Database**

   * Farmer profiles, disease history, worker data, job logs, analytics (Postgres / Firebase).
6. **3rd-party services**

   * Google Maps / OpenStreetMap for routing, SMS gateway for low-bandwidth support, cloud storage for images.

Diagram (for PPT): Farmer App → Backend/AI Engine → Worker App → Database → Admin Dashboard (closed loop).

---

## Technology Stack

* **Mobile:** Flutter or React Native (multi-language, offline support)
* **Backend:** Django (Python) or Node.js (Express)
* **AI/ML:** TensorFlow / PyTorch, TensorFlow Serving / TorchServe
* **Database:** PostgreSQL or Firebase (for realtime features)
* **Maps & Location:** Google Maps API / OpenStreetMap + Mapbox
* **Messaging/Notifications:** Firebase Cloud Messaging (FCM), SMS gateway for fallback
* **Infrastructure:** Docker, Kubernetes (optional), AWS/GCP/Azure or DigitalOcean

---

## Installation (Developer / Prototype)

> These are high-level steps to run a local prototype. Adjust cloud services for production.

1. Clone repository

```bash
git clone https://github.com/Prabhatmaurya3239/AgriFish-New
cd agrifish
```

2. Backend setup (Django example)

```bash
cd backend
python3 -m venv venv
source venv/bin/activate
pip install -r requirements.txt
cp .env.example .env   # add DB and API keys
python manage.py migrate
python manage.py runserver
```

3. AI model (local inference)

* Use pretrained model checkpoint (see `model/`) or train using instructions in **Model & Dataset** section.
* Start inference server (TensorFlow Serving) or use a lightweight Flask/TorchServe wrapper for prototype.

4. Mobile app

```bash
cd mobile
# Flutter example
flutter pub get
flutter run
```

5. Worker app

* Same as mobile app, with worker-only screens enabled by role-based login.

---

## Usage (Farmer & Worker flows)

**Farmer:**

1. Open app → choose language → capture/upload leaf image.
2. Immediate inference: disease name, severity, and recommended treatment displayed.
3. Voice assistant repeats and explains the steps.
4. If severity == critical → "Book Spray Worker" button appears.
5. Fill basic farm details (area, crop, phone) → request sent.

**Worker:**

1. Worker receives nearby job notifications with estimated travel time and tool requirements.
2. Accept job → navigate via map → mark visit started.
3. Perform treatment → update job status and optionally upload before/after images.
4. Receive payment or credit via integrated wallet or cash-on-service.

---

## Model & Dataset

* **Base dataset:** PlantVillage (public) + curated local leaf images (recommended).
* **Model:** Convolutional Neural Network (ResNet / EfficientNet base) fine-tuned for multi-crop, multi-class classification.
* **Outputs:** Disease class, confidence score, severity heuristic (based on lesion area and confidence).
* **Training tips:** balance classes, augment with random rotations/crops, add local domain images to reduce bias.
* **Evaluation metrics:** Accuracy, recall per disease class, F1, and confusion matrix. Use AUC where appropriate.

---

## API Endpoints (example)

* `POST /api/v1/detect` — image upload → returns `{disease, confidence, severity, recommendations}`
* `POST /api/v1/book` — farmer booking → returns `{job_id, assigned_worker_id, eta}`
* `GET /api/v1/workers/nearby?lat=&lng=` — returns available workers sorted by ETA
* `POST /api/v1/worker/job/update` — worker updates job status (accepted, arrived, completed)
* `GET /api/v1/history?farmer_id=` — fetch previous detections and visits

---

## Admin Dashboard & Analytics

* Region-wise disease heatmap
* Worker performance: avg. response time, successful jobs
* Treatment outcomes and reduction in pesticide usage (estimated)
* Alerts for outbreaks (spikes in detections for a disease in a geographic cluster)

---

## Security & Privacy

* Store minimal PII: phone number, location (with consent), and opt-in farmer ID.
* Images used for model training must be anonymized and uploaded with explicit consent.
* Use token-based authentication (JWT/OAuth) and HTTPS for all traffic.
* Role-based access for Farmer / Worker / Admin to minimize data leaks.

---

## Roadmap & Future Work

* Integrate weather-based disease prediction and zonal early warnings.
* Drone-based scouting and large-field disease mapping.
* Integrate marketplace for low-cost inputs & microloans.
* Add automatic subsidy and government reporting features.

---

## Contributing

We welcome contributions! Please follow these steps:

1. Fork repository.
2. Create feature branch `feature/your-feature`.
3. Write tests and update docs.
4. Create a pull request with clear description.

---

## License & Contact

* License: MIT (change as needed).
* Contact: `prabhatmaurya3239@gmail.com` .

---

*Generated by the AgriFish project team HashChain.*
