# OmniSpark
**The Hands-Free, Multimodal Hardware Engineering Co-Pilot**

[![Google Gemini Live Agent Challenge](https://img.shields.io/badge/Google-Gemini_Live_Agent_Challenge-4081ec?style=for-the-badge&logo=google)]()
[![Next.js](https://img.shields.io/badge/Next.js-000000?style=for-the-badge&logo=nextdotjs&logoColor=white)]()
[![Node.js](https://img.shields.io/badge/Node.js-339933?style=for-the-badge&logo=nodedotjs&logoColor=white)]()
[![WebSockets](https://img.shields.io/badge/WebSockets-010101?style=for-the-badge&logo=socketdotio&logoColor=white)]()

OmniSpark is a real-time AI agent built on the Gemini Multimodal Live API that watches your workbench via webcam, reads analog multimeters, traces physical wires, and provides low-latency voice guidance—allowing engineers to troubleshoot hardware without dropping their tools.

---

## Architecture

OmniSpark is designed for low-latency multimodal interaction with a decoupled proxy backend and web HUD:

### 1. Real-Time Proxy (`backend/`)
Browsers cannot safely expose `GEMINI_API_KEY`. The `Node.js / Express` server establishes a persistent, bi-directional connection to the Gemini Live API using the `@google/genai` SDK and Socket.IO.
- **Function Calling (Tools):** Intercepts tool calls from Gemini (such as `search_datasheet()`) to retrieve component pinouts and voltages from `services/tools.js` and injects the response back into the live session.

### 2. Hardware Co-Pilot HUD (Frontend)
Designed for a Next.js client acting as a live workbench HUD:
- **Vision Ingestion:** WebRTC (`getUserMedia`) stream sampled as base64 JPEG frames.
- **Real-Time Audio:** Custom 16kHz PCM `AudioContext` playback for streaming voice responses.

---

## Running Locally

### Prerequisites
- Node.js (v18+)
- A Google AI Studio API Key (`GEMINI_API_KEY`)

### Start the WebSocket Proxy
```bash
cd backend
npm install
cp .env.example .env
# Add your GEMINI_API_KEY in .env
npm run dev
```
The proxy server runs on `http://localhost:8080`.

---

## Project Structure
```text
OmniSpark/
├── backend/
│   ├── server.js              # Express & Socket.IO server
│   ├── services/
│   │   ├── gemini.js          # Gemini Live API WebSocket integration
│   │   └── tools.js           # Component datasheet tool calling
│   ├── .env.example           # Environment variable template
│   ├── package.json
│   └── package-lock.json
├── .gitignore
└── README.md
```
