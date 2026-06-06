<div align="center">

<img src="images/zema_sync-newlogo.png" alt="ZemaSync logo" width="180" />

# ZemaSync

**Bridging dermatology and mental health through an integrated, AI-assisted clinical decision-support prototype.**

[![Live demo](https://img.shields.io/badge/demo-vercel-000?logo=vercel&logoColor=white)](https://zema-project-course.vercel.app)
[![License: MIT](https://img.shields.io/badge/license-MIT-blue.svg)](LICENSE)
[![Course](https://img.shields.io/badge/HTW%20Berlin-M11%20Project%202-7b3fe4)](#academic-context)
[![Status](https://img.shields.io/badge/status-prototype-orange)](#project-status)
[![Tailwind CSS](https://img.shields.io/badge/Tailwind%20CSS-3.x-38bdf8?logo=tailwindcss&logoColor=white)](https://tailwindcss.com/)
[![htmx](https://img.shields.io/badge/htmx-1.9-3366cc)](https://htmx.org/)
[![Chart.js](https://img.shields.io/badge/Chart.js-4.x-ff6384?logo=chartdotjs&logoColor=white)](https://www.chartjs.org/)

[Live demo](https://zema-project-course.vercel.app) · [Features](#features) · [Architecture](#architecture) · [Run locally](#getting-started) · [Roadmap](#roadmap) · [Team](#team)

</div>

---

## Overview

**ZemaSync** is a concept platform that explores the clinical overlap between **eczema (atopic dermatitis)** and **comorbid mental-health conditions** such as anxiety and depression. The prototype combines an AI-assisted diagnostic flow, validated digital patient-reported outcome measures (PROMs), and an integrated clinician dashboard into a single point of entry.

This repository contains the **MVP-0 web prototype** — a self-contained, dependency-free `index.html` that demonstrates the product narrative, the proposed system architecture, and the planned commercial model. It is built for academic presentation; it is **not** a medical device and is not intended for clinical use.

## Project status

| | |
|---|---|
| **Phase** | MVP-0 — concept prototype |
| **Maturity** | Demo-only; no backend, no real patient data |
| **Audience** | Academic reviewers, course faculty, prospective partners |
| **Live URL** | <https://zema-project-course.vercel.app> |

## Features

| | |
|---|---|
| 🤖 **AI-Powered Diagnosis** | Concept flow combining computer-vision skin-condition analysis with ML-based psychological indicators. |
| 🔬 **Clinical Decision Support** | Evidence-based recommendations that pair dermatological severity scores with validated psychological assessments. |
| 📊 **Integrated Dashboards** | Chart.js visualisations tracking skin condition and mental-health metrics in a single view. |
| 🔒 **GDPR-First Design** | Information architecture designed against GDPR, EU MDR, and the upcoming EU AI Act. |
| 🏥 **Healthcare Integration** | Architecture targets HL7 FHIR for interoperability with European EHR systems. |
| 📱 **Multi-Platform Access** | Responsive web demo, with a mobile-first roadmap (React Native / Flutter). |

## Tech stack

**Frontend (current MVP-0)**

- HTML5, semantic single-page layout
- [Tailwind CSS](https://tailwindcss.com/) via CDN — utility styling
- [htmx](https://htmx.org/) — declarative interactivity without a SPA framework
- [Chart.js](https://www.chartjs.org/) — dashboard visualisations
- Inter font family

**Planned (V1 production)**

`React.js` · `Node.js` · `PostgreSQL` · `TensorFlow` · `Docker` · `AWS/GCP`

**Planned (V2 enterprise)**

`Microservices` · `Kubernetes` · `GraphQL` · `PyTorch` · `Redis` · `EHR / HL7 FHIR integration`

## Architecture

The MVP-0 is a single static page; the diagram below shows the **target V1 architecture** that the demo illustrates.

```mermaid
flowchart TD
    A[Patient / Clinician<br/>Web client] -->|HTTPS| B[REST API<br/>Node.js]
    B --> C[Auth & RBAC<br/>GDPR audit log]
    B --> D[AI / ML microservice<br/>TensorFlow]
    D --> D1[Computer vision<br/>skin severity]
    D --> D2[PROM scoring<br/>psych indicators]
    B --> E[(PostgreSQL<br/>patient records)]
    B --> F[(Object storage<br/>images)]
    B --> G[HL7 FHIR adapter<br/>EHR interop]
```

A three-phase evolution — MVP-0 (static demo) → V1 (production web) → V2 (enterprise microservices) — is documented in the **System Architecture & Development Roadmap** section of the live demo.

## Getting started

### Option A — view the deployed demo

Open <https://zema-project-course.vercel.app> in any modern browser.

### Option B — run locally

The project has **zero build steps and zero dependencies**. Clone and open the file:

```bash
git clone https://github.com/ugrersoz/zema-project-course.git
cd zema-project-course
# Open in default browser
start index.html        # Windows
open  index.html        # macOS
xdg-open index.html     # Linux
```

For a proper local web server (recommended so that relative paths and `fetch` behave correctly):

```bash
# Python 3
python -m http.server 8080
# then visit http://localhost:8080
```

```bash
# Node
npx serve .
```

## Project structure

```
zema-project-course/
├── index.html          # Single-page demo (landing, science, architecture, app demo)
├── images/             # Logos and screenshots
│   ├── zema_sync-newlogo.png
│   ├── zemasync-alternative-logo.jpg
│   └── ...
├── README.md
├── CONTRIBUTING.md
├── LICENSE             # MIT
└── .gitignore
```

## Roadmap

| Phase | Timeline | Stack | Goal |
|---|---|---|---|
| **MVP-0** — Concept prototype *(this repo)* | Months 1–6 | HTML · Tailwind · htmx · Chart.js | Validate concept; demonstrate AI-driven correlation between skin condition and psychological state |
| **V1** — Production web app | Months 7–12 | React · Node.js · PostgreSQL · TensorFlow · Docker | Clinical deployment; ready for provider adoption and trials |
| **V2** — Enterprise platform | Months 13–18 | Microservices · Kubernetes · GraphQL · PyTorch · EHR integration | Industry-standard psychodermatology platform |
| **Future** | — | React Native / Flutter, on-device CV, push notifications | Mobile-first patient monitoring |

## Regulatory & compliance posture

The product concept is designed against:

- **GDPR** — EU General Data Protection Regulation
- **EU MDR** — Medical Device Regulation (Regulation (EU) 2017/745)
- **EU AI Act** — high-risk AI system obligations
- **ISO 13485** — quality management for medical devices
- **ISO 14971** — risk management
- **ISO/IEC 27001** — information security management

> **Disclaimer.** This repository is an academic prototype. It does not constitute medical advice, has not been clinically validated, and is not a CE-marked or FDA-cleared medical device. Do not use it for diagnosis or treatment.

## Academic context

| | |
|---|---|
| **Institution** | [HTW Berlin](https://www.htw-berlin.de/) — University of Applied Sciences |
| **Module** | M11 Project 2 — Advanced Topics in Life Sciences Engineering |
| **Instructor** | Dr.-Ing. Lena Tholen |
| **Submission** | 19 May 2025 |

## Team

| Role | Member |
|---|---|
| Head of Finance & Strategy | **Maiia Talashvili** — led a Series A round securing $5M; managed financial operations for a $30M business unit |
| Head of IT & AI Systems | **Ugur Ersöz** — AI diagnostic engine, data infrastructure, system reliability |
| Head of Regulatory Affairs & Compliance | **Kritika Gupta** — GDPR adherence; ISO 13485 / 14971 / 27001; EU AI Act readiness |
| Head of Marketing & Growth | **Natalia Inozemtseva** — digital campaigns, partnerships, user-feedback loops |

## Contributing

This is an academic project, but pull requests for typos, accessibility, performance, and documentation improvements are welcome. See [CONTRIBUTING.md](CONTRIBUTING.md).

## License

Distributed under the **MIT License**. See [LICENSE](LICENSE) for full text.

---

<div align="center">
<sub>Built at HTW Berlin · 2025</sub>
</div>
