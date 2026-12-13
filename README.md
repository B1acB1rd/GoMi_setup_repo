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
