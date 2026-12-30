# 👋 Hi, I'm Derek Donkor

Full-stack and mobile engineer in Ghana. I build fintech, payments and customer-engagement products end to end: the mobile app, the web dashboards, the API, the database, the infrastructure and the monitoring behind it. I started out in biology and still work on health and bioinformatics projects, such as an AI disease-outbreak tracker.

In 2026 I was the lead developer on several products at **Prymo Ltd**: a gift-voucher app on the App Store and Google Play, a payment platform, a WhatsApp customer-support CRM and an internal governance tool. On the side I built a voting platform, an ML trading-signal system, a hospital management system and the website for my friend's media studio.

![Commits in 2026: about 1,000](https://img.shields.io/badge/Commits%20in%202026-~1%2C000-2ea44f) ![Repositories: 20+](https://img.shields.io/badge/Repositories-20%2B-blue) ![Live products: 5](https://img.shields.io/badge/Live%20products-5-orange)

---

## 🚀 What I built in 2026

| Project | What it is | Stack | Status |
| --- | --- | --- | --- |
| [**UGift**](#-ugift-digital-gift-vouchers-prymo) | Gift-voucher mobile app and its admin platform | React Native, Expo, Express, Prisma, PostgreSQL | Live on [App Store](https://apps.apple.com/gh/app/ugift-ghana/id6771365662) and [Google Play](https://play.google.com/store/apps/details?id=com.prymo.gh.ugift) · private repos |
| [**Prymo Pay**](#-prymo-pay-payment-platform-prymo) | Payment platform with a double-entry ledger: merchant, customer and operations apps | Node, TypeScript, Prisma, PostgreSQL, Redis, React, Expo | Staging · private repos |
| [**Prymo CRM**](#-prymo-crm-whatsapp-customer-support-prymo) | Multi-tenant WhatsApp support inbox and ticketing | Express 5, React, PostgreSQL, Redis, Socket.IO | In production · private repo |
| [**Prymo Governance Register**](#-prymo-governance-register-isms-prymo) | Project registry and ISMS governance workflows | React 19, Express 5, Drizzle, PostgreSQL | Internal tool · private repo |
| [**FlexyVotes**](#-flexyvotes-voting-and-elections-platform) | Paid public voting and verifiable secret-ballot elections | Django, PostgreSQL, Celery, Redis | Live at [flexyvotes.com](https://flexyvotes.com) · [public repo](https://github.com/deOpty/flexyvotes) |
| [**TradingBot-FX**](#-tradingbot-fx-ml-trading-signal-research) | Forex signal research system with an ML pipeline, web console and mobile app | Python, LightGBM, FastAPI, Fastify, Expo | Solo project · private repos |
| [**A New Dawn Studios**](#-a-new-dawn-studios-studio-website-and-cms) | My friend's photography and videography studio's website plus an admin CMS | React 19, Express 5, MongoDB, Docker | Live at [anewdawn.flexyvotes.com](https://anewdawn.flexyvotes.com) |
| [**BernieHMS**](#-berniehms-hospital-management-system) | Multi-hospital management system: 7 role dashboards and 2 mobile apps | NestJS, Next.js, Prisma, Expo | In development · private repo |

> Most of this work is in private repositories, so I can't link the code. Each section below has screenshots instead. The Prymo Pay and Governance Register screenshots use local demo data, and production figures are blurred.

---

### 🎁 UGift: digital gift vouchers (Prymo)

UGift is a digital gift-voucher platform for Ghana. People buy vouchers from partner merchants with mobile money or card, then hold, share, transfer, merge and redeem them. A voucher can also be turned into airtime, data or MoMo cash. I was the lead developer of the **mobile app** (about 83% of commits) and of the **admin platform** the operations team uses to run it (about 93% of commits).

- **Mobile app:** sign-in with an OTP over WhatsApp or SMS, a PIN or biometrics. Wallet with redeem, merge, transfer and share. QR redemption at merchants. Referrals, deep links, push notifications, and an "Offline Arcade" of 8 original mini-games.
- **Release engineering:** EAS Build for iOS and Android, plus over-the-air updates on dev, staging and production channels. A custom publish and rollback script, forced store updates, and critical security updates that install behind a blocking screen.
- **Admin platform:** admin sign-in with an authenticator app or emailed code on every login, plus custom roles. Push campaigns with scheduling and targeting. App version gating, home-slider management, support tickets synced with a CRM through signed webhooks, secrets encrypted at rest, and audit and request logs.
- **API quality:** 74 endpoints documented as OpenAPI, Swagger and Postman, all generated from Zod schemas. Tests check that the docs match the real responses.

`React Native 0.88` `Expo SDK 58` `expo-router` `TypeScript` `Express` `Prisma` `PostgreSQL` `React 18` `Vite` `Tailwind` `TanStack Query` `AWS S3` `Docker` `GitHub Actions → GHCR` `Vitest`

| ![UGift mobile app: sign-in, home, Offline Arcade and Gift Match screens](assets/screenshots/ugift-showcase.jpg) |
| :---: |
| *Mobile app: sign-in and home, then the Offline Arcade, 8 original games the admins can switch on per game or per user* |

| ![UGift admin platform](assets/screenshots/ugift-admin.jpg) |
| :---: |
| *Admin platform: push audience, app version gate and notification feed (production figures blurred)* |

---

### 💳 Prymo Pay: payment platform (Prymo)

Prymo Pay is a payment platform for businesses in Ghana. Merchants pass KYC/KYB checks, then accept card, mobile money (MTN, Telecel, AirtelTigo), bank transfer, wallet, payment-link and QR payments. They also get refunds, disputes, subscriptions, single and bulk payouts, and scheduled settlements. I designed and built the platform: **10 repositories**, from the core API to the mobile apps and the monitoring stack.

- **Core API, the only service that moves money:** an append-only double-entry ledger, held balances, and a state machine for payments. Two-step refunds, plus fraud rules (velocity, limits, blacklists, location) that allow, review or block every payment.
- **Processor routing:** pluggable adapters for mobile money and bank processors. A routing engine prefers the processor with the best recent success rate and stops using one that keeps failing.
- **Security:** MFA with an authenticator app, email or SMS codes, plus recovery codes. httpOnly refresh cookies with CSRF protection, API keys stored as SHA-256 hashes, idempotency keys, Redis rate limits, HMAC-signed webhooks with automatic retries, separate staff and merchant permission systems, and a full audit log.
- **Apps:** an operations console, merchant and customer web dashboards, Expo apps for customers and merchants, a backend for the mobile apps (push, OTA, feature flags), a marketing site, and a TypeScript SDK.
- **Operations:** settlements, payouts, reconciliation and scheduled reports. Prometheus metrics, OpenTelemetry traces, and a monitoring stack with Grafana, Loki, Alertmanager and the Blackbox exporter. About 525 test files. CI with CodeQL and Dependabot, and over-the-air releases through Expo EAS.

`Node.js` `TypeScript` `Express` `Prisma` `PostgreSQL` `Redis` `Socket.IO` `React 19` `Vite` `Tailwind` `Expo` `React Native` `Docker` `nginx` `GHCR` `Grafana` `Prometheus` `Loki` `OpenTelemetry` `Vitest` `Playwright`

| ![Prymo Pay marketing site](assets/screenshots/psp-landing.jpg) | ![Prymo Pay operations console analytics](assets/screenshots/psp-admin-analytics.jpg) |
| :---: | :---: |
| *Marketing site* | *Operations console: traffic analytics, channel mix and health snapshot* |

| ![Prymo Pay transaction monitoring](assets/screenshots/psp-admin-transactions.jpg) | ![Prymo Pay merchant KYB onboarding](assets/screenshots/psp-merchant-kyb.jpg) |
| :---: | :---: |
| *Transaction monitoring with saved views* | *Merchant dashboard: KYB document onboarding* |

---

### 💬 Prymo CRM: WhatsApp customer support (Prymo)

Prymo CRM is a multi-tenant support platform built on the WhatsApp Business Cloud API. Each organization connects its WhatsApp numbers, and its agents work from a shared live inbox with ticketing, customer records, ratings and audit trails. I joined in March 2026 and have been the only active developer since August 2026. By git blame, I wrote about **80% of the current codebase**.

- **Tickets and dashboards:** departments, assignment, a working-hours SLA clock, merging and linking tickets, call-outcome fields, region and city, analytics and bulk export.
- **Security hardening:** I closed a 26-finding security assessment. Work included sign-in codes by email or WhatsApp, authenticator apps, one active session per user, password rotation, IP allowlists, lockouts and CSRF protection.
- **File safety:** every upload is scanned by ClamAV. Card numbers are detected and masked in PDFs, Excel files, images (with OCR) and iPhone HEIC photos.
- **Integrations:** an External API for partner platforms, with HMAC-signed webhooks, duplicate-safe creates, an events feed, mTLS and rate limits per API key.
- **Platform admin portal:** request logs, a system log viewer, data-retention settings, and restore or purge of deleted items. OpenAPI, Swagger and Postman docs cover 221 endpoints.
- **Quality:** 3,244 tests in 282 suites with 82% statement coverage. CI builds multi-arch Docker images and scans with SonarQube, Gitleaks and Trivy.

`Node.js` `TypeScript` `Express 5` `React 18` `Vite` `Tailwind 4` `PostgreSQL` `Sequelize` `Redis` `Socket.IO` `WhatsApp Cloud API` `AWS S3` `ClamAV` `Tesseract OCR` `Jest` `Docker` `SonarQube`

*Screenshots aren't shown because the production inbox holds real customer conversations. Here is how it fits together:*

```mermaid
flowchart LR
  WA[WhatsApp Cloud API] -- signed webhooks --> API
  P[Partner platforms] -- External API + HMAC webhooks --> API
  subgraph APP[Express 5 + React 18, one process]
    API[REST API · 221 endpoints] --> RT[Socket.IO live inbox]
  end
  API --> PG[(PostgreSQL)]
  API --> RD[(Redis)]
  API --> S3[(S3 media)]
  API --> AV[ClamAV + OCR card masking]
  RT --> AG[Agents: inbox, tickets, dashboards]
  API --> ADM[Platform admin portal]
```

---

### 📋 Prymo Governance Register (ISMS, Prymo)

The Governance Register is a multi-organization app for Prymo's Information Security Management System. Teams register projects and track their progress, and route **Change Requests, Incidents, Access Requests and DPIA assessments** through configurable, versioned approval chains. I built it alone, from the requirement documents to a working app.

- Project registry with list and board task views, milestones, risks and issues, and progress calculated on the server.
- Branded project charters exported to DOCX and PDF on each organization's letterhead. Append-only audit trail and global search (⌘K).
- Up to 5 custom roles per organization, MFA by emailed code, and a background job queue built on PostgreSQL.
- 119 API tests and 18 end-to-end Playwright tests.

`React 19` `Vite 7` `TanStack Query` `React Hook Form` `Zod` `Tailwind 4` `Express 5` `Drizzle ORM` `PostgreSQL` `Microsoft Graph` `Vitest` `Playwright`

| ![Governance Register portfolio dashboard](assets/screenshots/isms-dashboard.jpg) | ![Governance Register project task board](assets/screenshots/isms-board.jpg) |
| :---: | :---: |
| *Portfolio dashboard: approvals, overdue milestones, blocked tasks* | *Project lifecycle and task board* |

---

### ✅ FlexyVotes: voting and elections platform

FlexyVotes runs two products on one engine: **paid public voting** for shows, pageants and awards, and **verifiable secret-ballot elections** for universities, associations, companies and unions. I co-built it with [deOpty](https://github.com/deOpty), who wrote the original paid-voting app. I built the institutional elections engine and most of the platform around it, about 84% of the code.

- An 11-state election lifecycle with separation of duties. Ballot types: first past the post (FPTP), approval, ranked choice (IRV and STV), score and referendum.
- Ballots sealed with per-election X25519 keys, optionally split k-of-n between trustees. A Merkle-tree bulletin board with inclusion proofs, Ed25519-signed results, and an offline verifier.
- A vote counts only after Paystack confirms the payment server to server. A weighted fraud score on every payment, and a hash-chained audit log enforced by PostgreSQL triggers.
- Argon2 passwords, TOTP and passkeys (WebAuthn), and 43 permissions across 12 roles. SaaS billing, notifications by email, SMS, WhatsApp and in-app, and English and French.
- CI runs tests on Postgres, including race-condition tests, plus Bandit, pip-audit, Trivy and an OWASP ZAP scan. Encrypted nightly backups with restore.

`Python 3.12` `Django 6` `django-ninja` `PostgreSQL` `Redis` `Celery` `Paystack` `Africa's Talking` `WhatsApp Cloud API` `Docker` `nginx` `Prometheus` `Sentry`

| [![FlexyVotes home page](assets/screenshots/flexyvotes-home.jpg)](https://flexyvotes.com) |
| :---: |
| *Home page at [flexyvotes.com](https://flexyvotes.com)* |

---

### 📈 TradingBot-FX: ML trading-signal research

TradingBot-FX is a solo research project: an asyncio Python system that generates CALL/PUT signals on forex pairs and grades each one against real outcomes. A companion platform adds a role-based web console and a mobile app. It is for research and education only; signals run in paper or demo mode.

- Market data from a WebSocket feed with a REST fallback, about 50 indicators, and market-regime detection.
- Two-pass LightGBM inference with a bias from higher timeframes. Daily retraining with Optuna tuning and walk-forward validation, plus automatic model promotion and rollback.
- A "proven edge" gate: a currency pair stays research-only until its paper win rate beats break-even. Exposure limits and blackouts around economic-calendar events.
- A separate pipeline for paper trading only, with an ensemble model, an online learner, drift detection and MLflow.
- Infrastructure: Grafana, Prometheus, Loki and Alertmanager on AWS EC2. pytest with a 60% coverage gate, Playwright end-to-end tests and EAS mobile releases.

`Python` `asyncio` `SQLAlchemy` `TimescaleDB` `LightGBM` `Optuna` `scikit-learn` `River` `MLflow` `FastAPI` `Fastify 5` `Prisma` `Redis` `Socket.IO` `Expo` `React 19` `Recharts` `Docker` `Caddy` `AWS EC2` `Grafana`

| ![TradingBot-FX signal history](assets/screenshots/tradingbot-signals.jpg) | ![TradingBot-FX candle replay](assets/screenshots/tradingbot-replay.jpg) |
| :---: | :---: |
| *Signal history: live versus research signals, with the gate that blocked each one* | *Candle replay with indicators and past signals* |

| ![TradingBot-FX Grafana dashboard](assets/screenshots/tradingbot-grafana.jpg) |
| :---: |
| *Grafana: stored candles next to evaluated signals* |

---

### 📸 A New Dawn Studios: studio website and CMS

This is the website I built for my friend's photography and videography studio, with a private admin console. From the console the studio manages every page, project, image, video, enquiry and setting without touching code.

- Content types with drafts, preview links, publish and archive. A media library with direct uploads to Cloudinary, an enquiries inbox, cookieless analytics, SEO tags and a sitemap.
- Team members with per-area privileges (none, view, edit or publish) across 16 areas. Server-side sessions, CSRF protection and an audit log.
- Shared Zod schemas validate both the API and the admin forms. The colour scheme is themeable, with light and dark modes.
- Runs in Docker Compose behind Caddy, with nightly MongoDB backups. Tested with Vitest, Supertest and Playwright.

`React 19` `TypeScript` `Vite 8` `Tailwind 4` `TanStack Query` `Tiptap` `Express 5` `MongoDB` `Cloudinary` `Docker` `Caddy` `Playwright`

| [![A New Dawn Studios home page](assets/screenshots/anewdawn-home.jpg)](https://anewdawn.flexyvotes.com) | [![A New Dawn Studios portfolio page](assets/screenshots/anewdawn-portfolio.jpg)](https://anewdawn.flexyvotes.com) |
| :---: | :---: |
| *Home page* | *Portfolio* |

---

### 🏥 BernieHMS: hospital management system

BernieHMS is a solo hospital and patient management system for groups of hospitals, still in development. A NestJS modular monolith serves seven role-based Next.js dashboards (admin, doctor, nurse, lab, pharmacist, hospital worker and patient portal) and two Expo apps.

- 20 API modules: appointments, electronic medical records (EMR) with immunizations and care programs, prescriptions, pharmacy, laboratory, wards, billing with insurance eligibility checks and claims, telemedicine, analytics and audit.
- OAuth2, MFA and fine-grained permissions, plus biometric login on trusted mobile devices.
- WebRTC video consultations signalled over Socket.IO, with transcripts. Real-time notifications through BullMQ and Expo push.
- A shared typed SDK and UI library. 234 Jest tests and Playwright. CI with CodeQL and a deploy to GHCR for each app.

`TypeScript` `NestJS 11` `Prisma` `PostgreSQL` `Redis` `BullMQ` `Socket.IO` `WebRTC` `Next.js 15` `React 19` `Expo` `NativeWind` `Turborepo` `Docker` `Prometheus` `Grafana`

```mermaid
flowchart LR
  subgraph Clients
    D[7 role dashboards · Next.js 15]
    M[2 mobile apps · Expo]
  end
  D & M --> GW[NestJS API · 20 modules]
  GW --> PG[(PostgreSQL · Prisma)]
  GW --> Q[BullMQ + Redis]
  GW --> WS[Socket.IO · WebRTC signalling]
  GW --> OBS[Prometheus · Grafana · Loki · Sentry]
```

---

## 🛠️ Tech Stack

**Languages**

![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?logo=typescript&logoColor=white) ![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?logo=javascript&logoColor=black) ![Python](https://img.shields.io/badge/Python-3776AB?logo=python&logoColor=white) ![Kotlin](https://img.shields.io/badge/Kotlin-0095D5?logo=kotlin&logoColor=white) ![Dart](https://img.shields.io/badge/Dart-0175C2?logo=dart&logoColor=white) ![PHP](https://img.shields.io/badge/PHP-777BB4?logo=php&logoColor=white) ![SQL](https://img.shields.io/badge/SQL-4479A1?logo=postgresql&logoColor=white)

**Frontend and mobile**

![React](https://img.shields.io/badge/React-61DAFB?logo=react&logoColor=black) ![Next.js](https://img.shields.io/badge/Next.js-000000?logo=nextdotjs&logoColor=white) ![Vite](https://img.shields.io/badge/Vite-646CFF?logo=vite&logoColor=white) ![TailwindCSS](https://img.shields.io/badge/TailwindCSS-38B2AC?logo=tailwind-css&logoColor=white) ![TanStack Query](https://img.shields.io/badge/TanStack%20Query-FF4154?logo=reactquery&logoColor=white) ![React Native](https://img.shields.io/badge/React%20Native-20232A?logo=react&logoColor=61DAFB) ![Expo / EAS](https://img.shields.io/badge/Expo%20%2F%20EAS-000020?logo=expo&logoColor=white) ![Flutter](https://img.shields.io/badge/Flutter-02569B?logo=flutter&logoColor=white)

**Backend**

![Node.js](https://img.shields.io/badge/Node.js-339933?logo=node.js&logoColor=white) ![Express](https://img.shields.io/badge/Express-000000?logo=express&logoColor=white) ![NestJS](https://img.shields.io/badge/NestJS-E0234E?logo=nestjs&logoColor=white) ![Fastify](https://img.shields.io/badge/Fastify-000000?logo=fastify&logoColor=white) ![Django](https://img.shields.io/badge/Django-092E20?logo=django&logoColor=white) ![FastAPI](https://img.shields.io/badge/FastAPI-009688?logo=fastapi&logoColor=white) ![Prisma](https://img.shields.io/badge/Prisma-2D3748?logo=prisma&logoColor=white) ![Socket.IO](https://img.shields.io/badge/Socket.IO-010101?logo=socketdotio&logoColor=white) ![Zod](https://img.shields.io/badge/Zod-3E67B1?logo=zod&logoColor=white)

**Data**

![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?logo=postgresql&logoColor=white) ![Redis](https://img.shields.io/badge/Redis-DC382D?logo=redis&logoColor=white) ![MongoDB](https://img.shields.io/badge/MongoDB-47A248?logo=mongodb&logoColor=white) ![MySQL](https://img.shields.io/badge/MySQL-4479A1?logo=mysql&logoColor=white) ![TimescaleDB](https://img.shields.io/badge/TimescaleDB-FDB515?logo=timescale&logoColor=black) ![Firebase](https://img.shields.io/badge/Firebase-FFCA28?logo=firebase&logoColor=black)

**DevOps, cloud and observability**

![Docker](https://img.shields.io/badge/Docker-2496ED?logo=docker&logoColor=white) ![GitHub Actions](https://img.shields.io/badge/GitHub%20Actions-2088FF?logo=github-actions&logoColor=white) ![nginx](https://img.shields.io/badge/nginx-009639?logo=nginx&logoColor=white) ![Caddy](https://img.shields.io/badge/Caddy-1F88C0?logo=caddy&logoColor=white) ![AWS (EC2, S3)](https://img.shields.io/badge/AWS%20(EC2%2C%20S3)-232F3E?logo=amazonaws&logoColor=white) ![Vercel](https://img.shields.io/badge/Vercel-000000?logo=vercel&logoColor=white) ![Grafana](https://img.shields.io/badge/Grafana-F46800?logo=grafana&logoColor=white) ![Prometheus](https://img.shields.io/badge/Prometheus-E6522C?logo=prometheus&logoColor=white) ![OpenTelemetry](https://img.shields.io/badge/OpenTelemetry-000000?logo=opentelemetry&logoColor=white) ![Sentry](https://img.shields.io/badge/Sentry-362D59?logo=sentry&logoColor=white)

**Testing and security**

![Vitest](https://img.shields.io/badge/Vitest-6E9F18?logo=vitest&logoColor=white) ![Jest](https://img.shields.io/badge/Jest-C21325?logo=jest&logoColor=white) ![Playwright](https://img.shields.io/badge/Playwright-2EAD33?logo=playwright&logoColor=white) ![pytest](https://img.shields.io/badge/pytest-0A9EDC?logo=pytest&logoColor=white) ![SonarQube](https://img.shields.io/badge/SonarQube-4E9BCD?logo=sonarqube&logoColor=white) ![Trivy](https://img.shields.io/badge/Trivy-1904DA?logo=aqua&logoColor=white) ![CodeQL](https://img.shields.io/badge/CodeQL-2F4F4F?logo=github&logoColor=white)

**AI / ML**

![LightGBM](https://img.shields.io/badge/LightGBM-02569B) ![scikit-learn](https://img.shields.io/badge/scikit--learn-F7931E?logo=scikit-learn&logoColor=white) ![TensorFlow](https://img.shields.io/badge/TensorFlow-FF6F00?logo=tensorflow&logoColor=white) ![Optuna](https://img.shields.io/badge/Optuna-0B4F8C) ![MLflow](https://img.shields.io/badge/MLflow-0194E2?logo=mlflow&logoColor=white) ![Claude Code](https://img.shields.io/badge/Claude%20Code-D97757?logo=anthropic&logoColor=white)

**Integrations**

![Mobile Money](https://img.shields.io/badge/Mobile%20Money-FFCC00) ![Paystack](https://img.shields.io/badge/Paystack-00C3F7?logo=paystack&logoColor=white) ![WhatsApp Cloud API](https://img.shields.io/badge/WhatsApp%20Cloud%20API-25D366?logo=whatsapp&logoColor=white) ![Microsoft Graph](https://img.shields.io/badge/Microsoft%20Graph-0078D4?logo=microsoft&logoColor=white) ![Expo Push](https://img.shields.io/badge/Expo%20Push-000020?logo=expo&logoColor=white) ![Cloudinary](https://img.shields.io/badge/Cloudinary-3448C5?logo=cloudinary&logoColor=white)

**Years of experience**

- PHP: 7 yrs · Kotlin: 6 yrs · HTML5/CSS3: 7 yrs · Git/GitHub: 7 yrs · VS Code: 7 yrs
- JavaScript (ES6+): 5 yrs · Node.js: 5 yrs · Express.js: 5 yrs · Flutter: 5 yrs · MySQL: 6 yrs · Firebase: 6 yrs
- React.js: 4 yrs · React Native: 4 yrs · Expo: 4 yrs · MongoDB: 5 yrs · REST API development: 5 yrs
- Android Studio: 6 yrs · CI/CD (GitHub Actions): 5 yrs · Postman: 5 yrs · npm: 5 yrs · API integration: 5 yrs
- TailwindCSS: 5 yrs · Cloud deployment: 4 yrs
- Data analysis (SPSS): 4 yrs

---

## 🔥 Current Focus

- Payments infrastructure for Ghana: ledgers, processor routing, settlements and merchant tooling
- Mobile apps that ship safely: over-the-air release channels, forced updates and crash and error telemetry
- Security by default: MFA, signed webhooks, audit trails, malware scanning and security scans in CI
- Observability across everything I run (Grafana, Prometheus, Loki, OpenTelemetry)
- Applied ML: model pipelines with walk-forward validation and drift detection, plus models for predicting disease

---

## 📚 Earlier Work

| Category | Project | Tech Stack | Description |
| --- | --- | --- | --- |
| Full Stack | [Delivery System](https://github.com/thexenon/DeliverySystem) | React Native, Node.js, Admin Dashboard | End-to-end delivery and e-commerce platform with real-time tracking and admin controls. |
| Full Stack | [Paid Voting System](https://github.com/thexenon/Voting) | React.js, Node/Express | Secure, scalable voting platform for paid events (the forerunner of FlexyVotes). |
| Mobile App | [Artisans Services Marketplace](https://github.com/thexenon/DeliverySystem) | React Native | Marketplace connecting local artisans with customers. |
| Full Stack | [School Management System](https://github.com/thexenon/SchoolSystem) | JavaScript | School management system I supervised. |
| AI/ML | [Disease Prediction Models](https://github.com/thexenon/ai4mpox) | Python, scikit-learn, TensorFlow | Machine learning models for predicting disease. |
| Bio + Tech | Bioinformatics pipelines | Python | DNA/RNA sequence analysis and dashboards for biology datasets. |

---

## 📫 Contact & Links

[![LinkedIn](https://img.shields.io/badge/LinkedIn-0A66C2?logo=linkedin&logoColor=white)](https://www.linkedin.com/in/derek-donkor-32047720a/) [![Email](https://img.shields.io/badge/Email-D14836?logo=gmail&logoColor=white)](mailto:donkorderek@gmail.com) [![Telegram](https://img.shields.io/badge/Telegram-26A5E4?logo=telegram&logoColor=white)](https://t.me/donkorderek) [![WhatsApp](https://img.shields.io/badge/WhatsApp-25D366?logo=whatsapp&logoColor=white)](https://wa.me/+233505389520)

---

Thanks for visiting! 🚀
