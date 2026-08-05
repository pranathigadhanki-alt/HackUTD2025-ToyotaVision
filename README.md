# Toyota Vision

> **HackUTD 2025** · Toyota Challenge · *Drive Your Future, Virtually*

[![React](https://img.shields.io/badge/React-19-61DAFB?logo=react&logoColor=white)](https://react.dev/)
[![Python](https://img.shields.io/badge/Python-3.11+-3776AB?logo=python&logoColor=white)](https://python.org/)
[![Flask](https://img.shields.io/badge/Flask-API-000000?logo=flask&logoColor=white)](https://flask.palletsprojects.com/)
[![Tailwind CSS](https://img.shields.io/badge/Tailwind-CSS-06B6D4?logo=tailwindcss&logoColor=white)](https://tailwindcss.com/)
[![Gemini](https://img.shields.io/badge/Google-Gemini-4285F4?logo=google&logoColor=white)](https://ai.google.dev/)
[![HackUTD](https://img.shields.io/badge/Hackathon-HackUTD%202025-E2231A?logo=devpost&logoColor=white)](https://hackutd.co/)

**Toyota Vision** is an AI-powered virtual car shopping platform built for the Toyota challenge at **HackUTD 2025**. It combines personalized vehicle recommendations with an interactive driving simulator — helping users explore Toyota models tailored to their location, budget, and lifestyle before ever visiting a dealership.

---

## The Problem

Buying a car is a high-stakes decision, but most shoppers can't truly *experience* a vehicle before committing. Test drives are limited by dealership access, inventory, and geography. Shoppers often lack personalized guidance on which model fits their climate, roads, and budget.

## Our Solution

Toyota Vision bridges that gap with three integrated experiences:

1. **Yota** — an AI assistant powered by Google Gemini that recommends Toyota models based on ZIP code and budget
2. **Finance & Compare** — side-by-side vehicle comparison with live monthly payment calculations
3. **Virtual Drive Simulator** — an immersive driving experience with seasonal weather, day/night modes, engine audio, and real-world map integration

---

## Features

| Feature | Description |
|---------|-------------|
| **AI Car Matching** | Enter your ZIP code and budget — Yota analyzes regional context and recommends the best Toyota models |
| **10-Model Database** | Camry, RAV4, Supra, Corolla, Highlander, Prius, Tacoma, Sienna, 4Runner, and Venza with full specs |
| **Finance Calculator** | Adjustable down payment (5–50%), 60-month financing at 6.5% APR, pros/cons comparison |
| **Drive Simulator** | Keyboard-controlled acceleration/braking with car-specific physics, speed limits, and engine sound |
| **Environmental Modes** | Spring, summer, fall, and winter themes with day/night toggle |
| **Live Map Overlay** | Google Maps satellite view by ZIP code during simulation |
| **Sales Dashboard** | Featured model carousel, inventory stats, and activity feed |

---

## Architecture

```mermaid
flowchart TB
    subgraph Frontend["React Frontend (Port 3000)"]
        UI[Sales Dashboard]
        Yota[Yota Chat Widget]
        Finance[Finance & Compare]
        Drive[Drive Simulator]
    end

    subgraph Backend["Flask Backend (Port 5000)"]
        API["/api/chat"]
        DB[(Car Database)]
        Rec[Recommendation Engine]
    end

    subgraph External["External Services"]
        Gemini[Google Gemini 2.0 Flash]
        Maps[Google Maps Embed API]
        OSM[OpenStreetMap]
    end

    Yota -->|POST messages| API
    API --> Rec
    Rec --> DB
    API --> Gemini
    Drive --> Maps
    Drive --> OSM
    UI --> Finance
    UI --> Drive
```

**Data flow:** The user interacts with Yota through the React chat widget. Messages are sent to the Flask `/api/chat` endpoint, which enriches prompts with ZIP-based recommendations from the local car database before calling Gemini for a natural-language response.

---

## Tech Stack

### Frontend
- **React 19** with Create React App
- **Tailwind CSS** for styling
- **Lucide React** for icons
- **Web Audio API** for engine sound synthesis

### Backend
- **Python / Flask** REST API
- **Google Gemini 2.0 Flash** for conversational AI
- **Flask-CORS** for cross-origin requests

### APIs & Services
- Google Maps Embed API (satellite view by ZIP)
- OpenStreetMap (fallback map tiles)
- Google Gemini API (Yota assistant)

---

## Getting Started

### Prerequisites

- **Node.js** 18+ and npm
- **Python** 3.11+
- API keys for [Google Gemini](https://aistudio.google.com/apikey) and [Google Maps](https://console.cloud.google.com/)

### 1. Clone the repository

```bash
git clone https://github.com/pranathigadhanki-alt/HackUTD2025-ToyotaVision.git
cd HackUTD2025-ToyotaVision
```

### 2. Backend setup

```bash
cd backend
python3 -m venv venv
source venv/bin/activate        # Windows: venv\Scripts\activate
pip install -r requirements.txt
cp .env.example .env            # Add your GEMINI_API_KEY
python app.py
```

The Flask API runs at **http://localhost:5000**.

### 3. Frontend setup

In a new terminal, from the project root:

```bash
cp .env.example .env            # Add your REACT_APP_GOOGLE_MAPS_API_KEY
npm install
npm start
```

The React app opens at **http://localhost:3000**.

### 4. Try it out

1. Click the **Yota** chatbot (bottom-right) and enter a ZIP code + budget
2. Browse featured models and click **Drive Now** for the simulator
3. Use **W/↑** to accelerate and **S/↓** to brake
4. Open **Finance** to compare models side-by-side

---

## Project Structure

```
HackUTD2025-ToyotaVision/
├── backend/
│   ├── app.py              # Flask API + Gemini integration
│   ├── requirements.txt
│   └── .env.example
├── public/
│   └── index.html
├── src/
│   ├── App.js              # Main app (dashboard, chat, finance, simulator)
│   ├── images/             # Vehicle assets
│   └── index.js
├── package.json
├── tailwind.config.js
└── README.md
```

---

## Demo

### Sales Dashboard & Yota AI Assistant
The dashboard features a model carousel, sales metrics, and the Yota chatbot for personalized recommendations.

### Virtual Drive Simulator
Experience realistic driving with seasonal weather, dynamic speed physics, engine audio, and an optional satellite map overlay.

<p align="center">
  <img src="src/images/kisspng-2-19-toyota-camry-le-car-latest-2-18-toyota-camry-invoice-price-best-new-cars-for-5be578b176b219.6032044315417652974862.jpg" alt="Toyota Camry" width="400" />
</p>

---

## Team

Built at **HackUTD 2025** for the Toyota challenge.

| Name | Role |
|------|------|
| **Pranathi Gadhanki** | Full-Stack Developer |

---

## What's Next

- Full VR compatibility with motion controls
- Real-time weather and traffic data integration
- Hardware feedback for steering wheel and pedals
- Expanded vehicle inventory and dealer integration

---

## License

This project was created for **HackUTD 2025**. All Toyota trademarks belong to Toyota Motor Corporation.

---

<p align="center">
  <em>"Cars connect people. Toyota Vision makes that connection smarter, more personal, and accessible to everyone."</em>
</p>
