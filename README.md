# EVM Reality Check

> An interactive educational web experience that explains Electronic Voting Machine (EVM) concepts through modern animations, simulations, and visual storytelling.

[![React](https://img.shields.io/badge/React-18-blue?logo=react)](https://react.dev)
[![Vite](https://img.shields.io/badge/Vite-5-purple?logo=vite)](https://vitejs.dev)
[![TailwindCSS](https://img.shields.io/badge/TailwindCSS-3-38BDF8?logo=tailwindcss)](https://tailwindcss.com)
[![Framer Motion](https://img.shields.io/badge/Framer_Motion-12-black?logo=framer)](https://www.framer.com/motion)
[![License](https://img.shields.io/badge/License-MIT-green)](LICENSE)

---

## Live Demo

[https://evm-reality-check.vercel.app](https://evm-reality-check.vercel.app)

---

## Demo

<video src="Screen Recording.mp4" controls width="100%"></video>

---

## About

EVM Reality Check is an interactive educational website built to explain how an Electronic Voting Machine (EVM) works through visual simulations and engaging animations — no lengthy articles, no debates. Just explore, interact, and understand.

Built purely for educational purposes.

---

## Features

### Hero Section — Live EVM Simulation

A dual-panel EVM simulation that auto-plays through the full voting cycle:

- **Control Unit** — animated display cycling through STANDBY → ENABLED → LOCKED → PRINTING phases
- **Ballot Unit** — 4 candidate buttons with vote-lock animation and phase-aware styling
- **VVPAT slip** — printed verification slip appears after voting, no page layout shift

### What Is EVM

- Plain-language explanation of EVM architecture
- Control Unit vs Ballot Unit breakdown
- How votes are stored and counted

### Inside The Machine

Interactive visualization of internal EVM components:

- Ballot Unit anatomy
- Control Unit circuitry
- VVPAT paper trail mechanism

### Voting Demo

Step-by-step simulation of the complete voting workflow:

- Voter verification
- Ballot activation
- Vote selection and recording
- VVPAT verification

### Myth vs Reality

Side-by-side debunking of common EVM misconceptions with sourced technical context.

### Hacker Mode

A fun interactive parody of the viral claim that *"3 syntax errors are enough to hack an EVM."* Shows why real voting systems involve far more than fixing code syntax. Earn a downloadable completion certificate.

### Verdict Section

Summary of key takeaways with visual impact metrics.

### About / Author

Author card with GitHub link and downloadable certificate for completing Hacker Mode.

---

## Tech Stack

| Layer | Technology |
|---|---|
| UI Framework | React 18 |
| Build Tool | Vite 5 |
| Styling | Tailwind CSS 3 |
| Animations | Framer Motion 12 |
| Icons | Lucide React |
| Screenshot | html2canvas |
| Deployment | Vercel |

---

## Project Structure

```
src/
├── components/
│   ├── common/
│   │   ├── PremiumFooter.jsx
│   │   └── ScrollProgress.jsx
│   └── hacker/
│       ├── CodeBlock.jsx
│       ├── RealityCheckCard.jsx
│       └── TerminalWindow.jsx
├── sections/
│   ├── HeroSection.jsx          ← dual-panel EVM simulation
│   ├── WhatIsEvmSection.jsx
│   ├── InsideTheMachine.jsx
│   ├── VotingDemoSection.jsx
│   ├── MythRealitySection.jsx
│   ├── HackerModeSection.jsx
│   ├── VerdictSection.jsx
│   └── AuthorSection.jsx
├── App.jsx
├── main.jsx
└── index.css
```

---

## Getting Started

```bash
# Clone
git clone https://github.com/Lagadnakul/evm-reality-check.git
cd evm-reality-check

# Install
npm install

# Dev server
npm run dev

# Production build
npm run build

# Preview build locally
npm run preview
```

---

## Deployment

Deployed on **Vercel** with SPA rewrite rules, immutable asset caching, and security headers configured in `vercel.json`.

---

## Purpose

- Encourage curiosity about civic tech
- Explain complex technical concepts visually
- Promote critical thinking over misinformation
- Demonstrate interactive frontend development

---

## Disclaimer

This is an educational and conceptual project. It does not represent, replicate, or analyze any real election infrastructure, nor does it make claims about real-world election systems.

The Hacker Mode section is a humorous educational parody inspired by a viral internet joke and should not be interpreted as a technical demonstration of any real system.

---

## Author

**Nakul Lagad**  
M.Tech — AI & Data Science  
Full Stack + AI Developer

- GitHub: [github.com/Lagadnakul](https://github.com/Lagadnakul)
- LinkedIn: [linkedin.com/in/nakul-lagad](https://www.linkedin.com/in/nakul-lagad)
