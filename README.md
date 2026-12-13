# GoMi Setup


# GoMi — Adaptive AI-Powered Learning Platform

<p align="center">
  <strong>A digital school that adapts to how you think — combining Socratic AI tutoring, structured learning plans, interactive STEM simulations, and a smart document reader across Desktop and Mobile PWA.</strong>
</p>

---

## Overview

**GoMi** is a local-first desktop learning environment (Electron + React + TypeScript) paired with a cloud backend (FastAPI + PostgreSQL) and a **Mobile/Web PWA** ([gomi-pwa-chi.vercel.app](https://gomi-pwa-chi.vercel.app/)). Instead of acting as an answer vending machine, GoMi guides learners to genuine mastery:

- **Socratic Pedagogy (`Guided` & `Explorer` modes)**: Diagnoses understanding, gives hints, and lets you switch between step-by-step Guided inquiry and open Explorer mode.
- **Dynamic Learning Plans**: Turns any goal into a prerequisite-gated curriculum with AI Critic mastery verification and distraction-free **Text Guide Mode**.
- **Interactive Tool Marketplace**: Dynamically installs hot-swappable STEM visualizers (**Logic Circuit Builder**, **3D Robotic Arm** with URDF/kinematics/physics) from the Marketplace API. No tools are pre-bundled until installed.
- **Smart Content Reader**: Open PDFs, Word (`.docx`), Markdown, and text files, highlight any passage for an instant AI explanation, or send it straight to **Session** chat with **Ask GoMi**.
- **Knowledge Graph & Adaptation**: Tracks concept mastery with evidence links back to exact chat turns and runs a background *Dream Cycle* ("Adapt to My Style").
- **Local RAG & Notes**: Ingests study PDFs and Markdown notes locally for grounded tutoring.
- **Scientific Calculator**: Built-in `DEG`/`RAD` calculator that can send any calculation directly to GoMi for step-by-step explanation.
- **Flexible AI Providers**: Sign in with Google/email for **GoMi Cloud AI** (free tier), bring your own API key (**OpenAI**, **Anthropic Claude**, **Google Gemini**, **Groq**, **OpenRouter**), or run **100% offline with Ollama** on desktop.

---

## Repository Structure

```
GOMI/
│
├── .github/workflows/
│   └── tool-publish.yml        # Auto-validates & publishes tools/ changes to Marketplace
│
├── apps/
│   ├── desktop/                # Electron desktop client (React 19 + TypeScript + Vite)
│   └── website/                # Marketing landing page (links to Windows installer & Web PWA)
│
├── services/
│   ├── api/                    # Cloud backend (FastAPI + PostgreSQL on Render)
│   └── pdf-processor/          # Specialized PDF extraction microservice (PyMuPDF)
│
├── packages/
│   └── shared-types/           # Monorepo-wide shared TypeScript interfaces
│
├── tools/                      # Modular tool packages (published independently to Marketplace)
│   ├── _template/              # Starter template for new tools
│   ├── logic-circuit-builder/  # Digital logic simulator package
│   ├── robotic-arm/            # 3D robotics & forward kinematics visualizer package
│   └── sync-mobile.mjs         # Mirrors shared instruments, types & tokens to gomi-mobile
│
├── infrastructure/
│   └── scripts/                # Cross-platform tool publisher (publish-tool.py / .sh)
│
└── docs/                       # User guides, interface specs, architecture & API reference
```

*(The standalone Mobile/Web PWA lives in the sibling repository [`B1acB1rd/gomi-pwa`](https://github.com/B1acB1rd/gomi-pwa).)*

---

## Quick Start

### 1. Desktop Application (`apps/desktop`)

#### Prerequisites
- **Node.js**: v22.12 or newer (v22/v24 recommended)
- **npm**: v10 or newer
- **Git**

```powershell
cd apps/desktop
npm install
cp .env.example .env
npm run dev
```

In `apps/desktop/.env`:
```ini
GOMI_API_URL=https://gomi-duplicate-7cdd.onrender.com
VITE_PRIVY_APP_ID=cmvjpqfr001mo0gl3ace9r5p7
GH_OWNER=B1acB1rd
GH_REPO=GoMi
```

### 2. Cloud Backend (`services/api`)

```powershell
cd services/api
pip install -r requirements.txt
uvicorn main:app --reload --host 0.0.0.0 --port 8000
```

### 3. Publishing Marketplace Tools

```powershell
$env:GOMI_ADMIN_KEY = "<your-admin-api-key>"
python infrastructure/scripts/publish-tool.py --all
```

Pushing changes under `tools/` to `main` also triggers `.github/workflows/tool-publish.yml` (or a GitHub Push Webhook on `/api/marketplace/webhook/github`).

---

## Documentation

Start at **[docs/README.md](docs/README.md)** for all User Guides, Developer Manuals, Interface Specs, and REST API documentation.
