# 🦈 Tanked Shark – Startup Hype vs Substance Detector

Tanked Shark is an interactive web app that analyzes startup pitches and scores them on **Hype vs Substance**.

Instead of blindly trusting buzzwords like *“AI-powered”, “blockchain-enabled”, “disrupting a $50B market”*, this app throws your pitch into the tank — where a sarcastic animated shark judges it in real time.

---

## 🚀 What It Does

Tanked Shark evaluates startup pitches in two layers:

### 1️⃣ Live Local Analysis (Frontend NLP Heuristics)

As you type, the system:

- Detects **buzzwords** (AI, blockchain, disruption, synergy, etc.)
- Detects **strong business signals** (revenue, ARR, customers, retention, unit economics, etc.)
- Calculates:
  - **Hype Score (0–100)**
  - **Substance Score (0–100)**
- Updates animated visual meters in real time
- Changes the shark’s mood dynamically (angry, happy, excited, idle)
- Spawns floating tags for detected keywords

This layer runs entirely in-browser using JavaScript.

---

### 2️⃣ AI Verdict Engine (LLM-Based Analysis)

When the user clicks **“Throw Me in the Tank”**, the app:

- Sends the pitch to an AI model
- Requests a strict JSON response
- Returns structured analysis like:

```json
{
  "hype": 75,
  "substance": 42,
  "buzzwords": ["AI", "disruption"],
  "flags": ["No revenue", "TAM unclear"],
  "signals": ["Named paying customer"],
  "verdict": "Smells like pivot bait."
}
