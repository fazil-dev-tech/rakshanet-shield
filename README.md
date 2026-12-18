<div align="center">

<img src="docs/assets/hero-banner.svg" alt="RakshaNet Shield — AI-Powered Cyber Fraud Defense Platform" width="100%" />

<br />

# 🛡️ RakshaNet Shield

### AI-Powered Cyber Fraud Defense Platform & Browser Shield for Digital India

[![Next.js](https://img.shields.io/badge/Next.js-15-000000?style=for-the-badge&logo=next.js&logoColor=white)](https://nextjs.org/)
[![TypeScript](https://img.shields.io/badge/TypeScript-5.7-3178C6?style=for-the-badge&logo=typescript&logoColor=white)](https://www.typescriptlang.org/)
[![React](https://img.shields.io/badge/React-19-61DAFB?style=for-the-badge&logo=react&logoColor=black)](https://react.dev/)
[![Supabase](https://img.shields.io/badge/Supabase-PostgreSQL_RLS-3ECF8E?style=for-the-badge&logo=supabase&logoColor=white)](https://supabase.com/)
[![Chrome MV3](https://img.shields.io/badge/Chrome_Extension-Manifest_V3-EC4899?style=for-the-badge&logo=googlechrome&logoColor=white)](extension/)
[![License: MIT](https://img.shields.io/badge/License-MIT-F59E0B?style=for-the-badge)](LICENSE)

<p>
  <a href="#-capabilities"><strong>Capabilities</strong></a> •
  <a href="#-architecture"><strong>Architecture</strong></a> •
  <a href="#-project-structure"><strong>Structure</strong></a> •
  <a href="#-getting-started"><strong>Getting Started</strong></a> •
  <a href="#-security"><strong>Security</strong></a>
</p>

</div>

---

**RakshaNet Shield** is a multi-agent AI cyber fraud defense platform engineered to protect users in real time against financial scams, UPI/payment phishing links, spoofed domains, and social-engineering threats across India, featuring a frosted cyber-rose Crystal Glass dashboard and a companion Chrome Manifest V3 extension.

---

## 🌟 Capabilities

- 🔍 **Real-Time Link & Domain Analyzer** — Inspects suspicious URLs, typosquatted domains, and phishing clones with multi-signal threat scoring.
- 🤖 **Multi-Agent Fraud Intelligence** — Coordinates specialized analysis agents to produce explainable threat breakdowns and risk verdicts.
- 📜 **FIR-Ready Cybercrime Report Generator** — Generates structured incident reports ready for submission to cybercrime portals and law enforcement.
- 🧩 **Chrome MV3 Browser Shield (`extension/`)** — Frosted cyber-rose glass popup providing instant page risk gauges, domain checks, and live protection toggles.
- 📊 **Threat Telemetry & Community Feed** — Dashboard analytics, community scam feed, and AI safety assistant inside a multi-layer glassmorphic workspace.

---

## 🧭 Architecture

```mermaid
flowchart LR
  User["Browser / Dashboard User"] --> Ext["Chrome Extension (MV3)"]
  User --> Web["Next.js 15 Glass UI (src/app)"]
  Ext --> API["Next.js API Routes"]
  Web --> API
  API --> Agents["Multi-Agent Risk & Explainability Engine"]
  API --> Intel["Threat Intel & Domain Heuristics"]
  API --> DB["Supabase PostgreSQL + RLS"]
  Agents --> FIR["FIR-Ready Incident Report Builder"]
```

---

## 📁 Project Structure

```text
rakshanet-shield/
├── src/
│   ├── app/
│   │   ├── (dashboard)/     # Analytics, Assistant, Community, Dashboard, FIR Reports, Threats
│   │   ├── api/             # Threat analysis & backend API endpoints
│   │   ├── globals.css      # Cyber-Rose multi-layer glassmorphism design system
│   │   └── page.tsx         # Landing & interactive security showcase
├── extension/               # Chrome Manifest V3 popup & content guard
├── docs/assets/             # Hero SVG artwork
├── .env.example             # Environment variable template (Supabase + Threat Intel)
└── package.json
```

---

## 🚀 Getting Started

### Prerequisites
- **Node.js 18+** & **npm**
- **Supabase** project credentials (see `.env.example`)

### Local Setup

```bash
# 1. Clone the repository
git clone https://github.com/fazil-dev-tech/rakshanet-shield.git
cd rakshanet-shield

# 2. Configure environment variables
cp .env.example .env.local
# Populate NEXT_PUBLIC_SUPABASE_URL, NEXT_PUBLIC_SUPABASE_ANON_KEY, and Threat Intel keys

# 3. Install dependencies & launch dev server
npm install
npm run dev
```

### Chrome Extension Setup
1. Open `chrome://extensions` in Google Chrome and enable **Developer mode**.
2. Click **Load unpacked** and select the `extension/` folder.

---

## 🔐 Security

- Never commit `.env.local` or live API keys. All credentials belong in environment variables modeled after [`.env.example`](.env.example).
- See [`SECURITY.md`](SECURITY.md) for vulnerability reporting guidelines and [`CONTRIBUTING.md`](CONTRIBUTING.md) for contribution workflows.

---

<div align="center">
  <sub>Built with ❤️ by <a href="https://github.com/fazil-dev-tech">Mohamed Fazil (@fazil-dev-tech)</a> · Distributed under the <a href="LICENSE">MIT License</a>.</sub>
</div>
