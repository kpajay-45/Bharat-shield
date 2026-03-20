# BharatShield — Parametric Income Insurance for India's Gig Delivery Workers

> **Guidewire DEVTrails 2026 | Phase 1 — Ideation & Foundation**
> **Team:** Elite Devs | **Persona:** Food Delivery Partners (Zomato / Swiggy) | **Platform:** Mobile-first PWA
> **Submission Deadline:** March 20, 2026

---

## Table of Contents

1. [The Problem We're Solving](#the-problem-were-solving)
2. [Who Is Our User, Really?](#who-is-our-user-really)
3. [Our Solution — BharatShield](#our-solution--bharatshield)
4. [Weekly Premium Model](#weekly-premium-model)
5. [Parametric Triggers](#parametric-triggers)
6. [How AI Actually Works in BharatShield](#how-ai-actually-works-in-bharatshield)
7. [Fraud Detection Architecture](#fraud-detection-architecture)
8. [Application Workflow](#application-workflow)
9. [Tech Stack & Justification](#tech-stack--justification)
10. [GitHub Folder Structure](#github-folder-structure)
11. [Market Crash Response](#market-crash-response)
12. [Development Plan](#development-plan)
13. [Business Viability](#business-viability)

---

## The Problem We're Solving

India has **~12 million gig delivery workers** on platforms like Zomato, Swiggy, Blinkit, and Dunzo. They earn between ₹600–₹1,000/day — but this income is entirely dependent on their ability to physically be on the road.

When external disruptions strike — a monsoon, an AQI spike, a sudden curfew — they can't deliver. And they earn nothing. No sick pay. No rain-day allowance. No buffer.

> **The typical food delivery worker loses 4–6 working days per month to uncontrollable disruptions. That's ₹2,400–₹6,000 in lost income — roughly 15–25% of their monthly earnings.**

Existing insurance products for gig workers focus on health, accident, or vehicle coverage. **Nobody insures their income against environmental and civic disruptions.** That gap is what BharatShield closes.

We are building a **parametric income insurance platform** — one that monitors real-world data, detects disruptions automatically, and pays workers within hours. No paperwork. No claims officer. No waiting.

---

## Who Is Our User, Really?

We didn't pick a persona. We researched one.

### Primary Persona — Ravi Kumar, 27, Food Delivery Rider

| Attribute | Detail |
|---|---|
| **City** | Chennai (also applies to Bengaluru, Mumbai, Hyderabad) |
| **Platform** | Dual-app: Zomato + Swiggy simultaneously |
| **Device** | Android smartphone (₹8,000–₹12,000 range) |
| **Daily routine** | 10am–2pm lunch rush, 6pm–11pm dinner rush |
| **Avg. daily earnings** | ₹700–₹900 on good days |
| **Avg. weekly earnings** | ₹4,200–₹5,500 |
| **Vehicle** | Two-wheeler (petrol) — rented or owned |
| **Bank account** | Yes — Paytm / PhonePe / UPI-linked |
| **Financial literacy** | Moderate — understands EMIs, knows UPI, has never bought insurance |
| **Language** | Tamil (primary), basic Hindi, limited English |

### What Ravi Actually Experiences

**On a normal rainy day in Chennai (July):**
- Morning — checks weather, sees rain forecast. Debates whether to go out.
- 11am — heavy rain starts. Can't ride safely. Stays home.
- 3pm — rain stops but roads are waterlogged. Still can't ride.
- Evening — misses entire lunch rush + partial dinner rush.
- That day's earnings: **₹0.**
- His reaction: *"Kya karein, kismat hai."* (What to do, it's fate.)

**With BharatShield:**
- Morning — app shows "Heavy Rain Alert active in your zone."
- 11am — rainfall threshold crossed → claim auto-initiated in the background.
- 2pm — ₹500 credited to UPI. Notification: *"Aapka ₹500 income protection payout bhej diya gaya."*
- Ravi's reaction: *Worth paying ₹70/week for this.*

### Why Ravi Will Actually Use This

Most insurance products fail in this market because:
1. Onboarding is too complex (forms, documents, agents)
2. Claim filing requires effort (photos, descriptions, weeks of waiting)
3. Payouts are slow (7–14 days post-approval)
4. Language and literacy barriers

BharatShield is designed around Ravi's actual constraints:
- **Onboarding in under 3 minutes** — phone number, platform, zone, UPI ID. Done.
- **Zero-touch claims** — he never has to file anything. Ever.
- **UPI payouts within 2 hours** of a verified disruption
- **Vernacular-first UI** — Tamil, Hindi, Kannada support from Day 1
- **Weekly opt-in/opt-out** — no annual lock-in. Pay ₹70 this week, skip next week. His choice.

---

## Our Solution — BharatShield

BharatShield is a **mobile-first Progressive Web App (PWA)** that:

1. Onboards food delivery workers in 3 minutes with minimal KYC
2. Calculates a personalised weekly premium using an ML model trained on zone-level risk data
3. Activates weekly income coverage upon payment
4. Monitors external disruption triggers continuously (every 60 minutes) via APIs
5. Auto-initiates and processes claims the moment thresholds are crossed
6. Runs multi-signal fraud scoring on every claim before any payout is released
7. Delivers UPI payouts and sends SMS/WhatsApp notifications in the worker's language

**Why PWA, not a native Android app?**
- No Play Store install required — workers share a link on WhatsApp and it works instantly
- Runs on low-end Android devices (2GB RAM, Android 8+)
- Offline-capable for dashboard viewing (PWA service worker)
- Easier to iterate and deploy — no app review cycles

---

## Weekly Premium Model

Gig workers live week-to-week. They don't think in months. BharatShield's pricing is structured to match their cash flow reality exactly.

### Base Tier Structure

```
Tier 1 — Low Risk Zone:    ₹49/week  →  Coverage up to ₹400/disruption day
Tier 2 — Medium Risk Zone: ₹69/week  →  Coverage up to ₹500/disruption day
Tier 3 — High Risk Zone:   ₹99/week  →  Coverage up to ₹600/disruption day
```

**Maximum weekly payout:** ₹1,500 (capped at 3 disruption days/week)
**Coverage is ONLY for lost income — not vehicle damage, health, or accidents.**

### How the Weekly Premium is Personalised (ML Pipeline)

Our XGBoost model scores each worker within their risk tier to apply a ±₹10 personal adjustment:

```
Input Features:
  ├── zone_disruption_days_12m     ← How many disruption days in this zone last year
  ├── zone_flood_risk_score        ← 0–1, derived from elevation + drainage data
  ├── worker_shift_pattern         ← Morning / Evening / Both (different exposure windows)
  ├── platform_tenure_months       ← Longer tenure = more reliable worker profile
  ├── monsoon_season_flag          ← June–September = elevated base risk
  ├── prior_claim_count            ← Historical claim frequency (0 for new users)
  └── zone_aqi_avg_30d             ← Rolling AQI average for pollution risk

Output:
  └── Premium score → mapped to ₹49/₹69/₹99 ± ₹10 personal adjustment
```

**Concrete Example:**
Ravi works in Tambaram, Chennai. Zone: Tier 3 (high monsoon risk). Evening shift. 8 months on Swiggy. No prior claims. Monsoon season active. → Premium: **₹92/week** (₹99 Tier 3, adjusted down ₹7 for clean claim history).

### Payment Collection
- **Primary:** Auto-deducted from Zomato Pay / Swiggy Money earnings wallet (aligned to their natural payout cycle)
- **Secondary:** UPI AutoPay mandate (weekly standing instruction)
- **Fallback:** Manual UPI transfer (first-time users before mandate setup)

---

## Parametric Triggers

Parametric insurance pays out when a measurable external event crosses a pre-defined threshold — not when a worker submits a complaint. This eliminates paperwork and dramatically reduces fraud simultaneously.

### Trigger Definitions

| # | Trigger | Data Source | Threshold | Payout |
|---|---|---|---|---|
| 1 | Heavy Monsoon Rain | OpenWeatherMap API | Rainfall > 64.5mm/day (IMD "Heavy Rain" classification) | ₹500 |
| 2 | Extreme Heat Advisory | OpenWeatherMap + IMD RSS | Temperature > 43°C AND IMD Heat Alert issued | ₹300 |
| 3 | Severe Air Pollution | CPCB AQI API | AQI > 400 (Severe) sustained for > 4 hours | ₹400 |
| 4 | Urban Flooding | NDMA / IMD District Alerts | Flood warning issued for worker's district | ₹500 |
| 5 | Civic Disruption (Curfew/Bandh) | NewsAPI + Platform Activity Monitor | Delivery volume drops > 65% in zone within 2 hours | ₹500 |

### How Triggers Fire — Zero Human Involvement

```
Every 60 minutes (Cron Job runs on backend):
    ├── Fetch weather data for all active worker zones (OpenWeatherMap)
    ├── Fetch AQI readings for all active zones (CPCB API)
    ├── Scan NewsAPI for disruption keywords (bandh, curfew, strike) + geo-match
    └── Check mock Platform API for zone-level delivery volume drop

    For each disruption detected:
        ├── Find all workers with active policies in that zone
        ├── Check Redis dedup store (already triggered today?)
        │       └── YES → skip (no duplicate claims)
        │       └── NO → create ClaimEvent record
        ├── Send claim to Fraud Scoring Engine
        │       ├── Score < 60 → AUTO-APPROVE → initiate UPI payout
        │       └── Score ≥ 60 → Hold for review
        └── Notify worker via SMS + WhatsApp in their language
```

**Key design principle:** Triggers are **zone-based and API-verified**, not self-reported. The worker doesn't have to do anything. The system detects, decides, and pays.

---

## How AI Actually Works in BharatShield

This is not "AI" as a marketing term. Here is exactly what model runs, on what data, and what decision it makes.

### Module 1 — Dynamic Premium Calculator

**Algorithm:** XGBoost Gradient Boosting Regressor

**Training Data Sources:**
- OpenWeatherMap historical API — 5 years of weather data across 15 Indian cities (free tier)
- IMD public disruption bulletins (2019–2024) — downloaded and parsed
- Synthetic gig worker earnings profiles — modelled from NITI Aayog + BCG gig economy reports

**Model Output:** Continuous premium score → bucketed into tier pricing with personal adjustment

**Retraining:** Every Sunday night with the latest week's API data to keep zone risk scores current

**Why XGBoost?**
- Handles mixed feature types (numeric + categorical) without heavy preprocessing
- Interpretable via feature importance (critical for explaining pricing to regulators)
- Fast inference (<5ms per prediction) — no latency on onboarding flow

---

### Module 2 — Fraud Detection Engine

Every claim passes through a **multi-signal scoring pipeline** before any payout is released.

**Primary Algorithm:** Isolation Forest (unsupervised anomaly detection)
**Layered with:** Rule-based hard filters (deterministic blocks)

#### Signal 1 — GPS Zone Validation
- Worker's last app-recorded GPS location is compared against the disruption zone boundary (GeoJSON polygon)
- Location mismatch > 15km → +40 fraud score points
- Worker never pinged app that day → +25 fraud score points

#### Signal 2 — Platform Activity Corroboration (Mock API)
- Query: "Did this worker have any completed deliveries in the 4 hours before disruption onset?"
- Yes → consistent with active working day → claim is plausible → 0 additional score
- No deliveries for 12+ hours prior → worker may not have been working → +30 fraud score points

#### Signal 3 — Multi-Source Disruption Corroboration
- Is the trigger confirmed by ≥ 2 independent data sources?
- Example: Rain > 64.5mm confirmed by both OpenWeatherMap AND a 65%+ drop in platform deliveries
- Single-source only → +15 fraud score points (requires stronger GPS evidence)

#### Signal 4 — Historical Claim Pattern (Isolation Forest)
- Isolation Forest trained on all historical claim records
- Flags workers whose claim frequency is statistically anomalous vs. their zone peers
- Example: Claims disruption every single week for 6 consecutive weeks → anomaly score spikes → +35 fraud score points

#### Fraud Score Outcomes
```
0  – 30:  Auto-approved → payout within 2 hours
31 – 60:  Auto-approved + enhanced audit log (monitored)
61 – 80:  Claim held 24 hours → secondary automated review
81 – 100: Blocked → manual review queue → worker notified transparently
```

#### Hard Rule Filters (Run Before ML Scoring)
- Duplicate: Same worker + same date + same disruption type → instant block
- Late claim: Filed > 24 hours after disruption window closed → rejected
- No active policy: Worker's policy expired before disruption → rejected

---

### Module 3 — Zone Risk Predictor (Insurer Intelligence Layer)

**Algorithm:** LSTM (Long Short-Term Memory) time-series model

**Purpose:** Forecast next week's disruption probability per delivery zone to help the insurer pre-allocate claims reserves.

**Inputs:** 5 years of weekly weather sequences per city zone
**Output:** P(disruption) score 0–1 per zone for the coming week

This feeds:
- The **insurer dashboard** — shows which zones need reserve reinforcement
- The **weekly premium recalibration** — new policy purchasers in high-forecast zones may see a ₹10 premium bump the following week

---

## Application Workflow

```
┌─────────────────────────────────────────────────────────────────┐
│                       WORKER JOURNEY                            │
└─────────────────────────────────────────────────────────────────┘

  📱 Opens BharatShield PWA link (received via WhatsApp)
           │
           ▼
  ┌─────────────────────────┐
  │   ONBOARDING  (~3 min)  │
  │  • Phone number + OTP   │
  │  • Delivery platform    │
  │  • Operating zone (map) │
  │  • Avg weekly income    │
  │  • UPI ID               │
  └────────────┬────────────┘
               │
               ▼
  ┌─────────────────────────┐
  │   AI RISK PROFILING     │  ← XGBoost runs in background (<100ms)
  │   Zone risk assessed    │
  │   Premium calculated    │
  │   Tier displayed        │
  └────────────┬────────────┘
               │
               ▼
  ┌─────────────────────────┐
  │   POLICY ACTIVATION     │
  │   Worker sees:          │
  │   "₹92/week covers      │
  │    up to ₹1,500 loss"   │
  │   Pays via UPI          │
  └────────────┬────────────┘
               │
               ▼
  ┌──────────────────────────────────────────────────────────────┐
  │             CONTINUOUS BACKGROUND MONITORING                 │
  │                                                              │
  │  Every 60 min: Weather + AQI + News + Platform APIs checked  │
  │                                                              │
  │  Disruption detected in worker's zone?                       │
  │     NO ────────────────────────────→ Continue monitoring     │
  │     YES                                                      │
  │      │                                                       │
  │      ▼                                                       │
  │  Multi-signal Fraud Score calculated                         │
  │      │                                                       │
  │   Score < 60?                                                │
  │     YES → Claim auto-approved                                │
  │     NO  → Held for review                                    │
  └────────────┬─────────────────────────────────────────────────┘
               │
               ▼
  ┌─────────────────────────┐
  │   UPI PAYOUT RELEASED   │
  │   ₹300–₹500 sent        │
  │   within 2 hours        │
  └────────────┬────────────┘
               │
               ▼
  ┌─────────────────────────┐
  │  SMS + WhatsApp Alert   │
  │  Sent in worker's       │
  │  preferred language     │
  └─────────────────────────┘
```

---

## Tech Stack & Justification

### Frontend — React.js PWA
- **React:** Component reusability across onboarding, dashboard, and claims; mature ecosystem
- **PWA:** No Play Store friction; installable via browser; sharable via WhatsApp link; offline dashboard caching
- **Tailwind CSS:** Utility-first, fast iteration, mobile-optimised by default
- **react-i18next:** Tamil / Hindi / Kannada localisation from Day 1

### Backend — Node.js + Express.js
- **Node.js:** Non-blocking I/O is ideal for the trigger monitoring cron that fires API calls every 60 minutes across hundreds of zones simultaneously
- **PostgreSQL:** Relational model is essential — policy/claim data requires ACID compliance and auditability
- **Redis:** Deduplication store for trigger events (prevents double-firing claims in the same hour)
- **Prisma ORM:** Type-safe queries, clean migration system
- **node-cron:** Lightweight scheduler for the 60-minute trigger monitoring job

### ML Service — Python FastAPI
- **Decoupled as a separate microservice** — ML models (XGBoost, Isolation Forest) run natively in Python; Node backend calls it via REST
- **FastAPI:** Async, high-performance, automatic OpenAPI docs
- **scikit-learn + XGBoost:** Industry-standard for tabular data ML tasks
- **joblib:** Model serialisation and versioning (.pkl files)

### External APIs

| API | Purpose | Cost |
|---|---|---|
| OpenWeatherMap | Weather triggers (rain, heat) | Free tier |
| CPCB AQI API | Pollution triggers | Free / public |
| NewsAPI | Curfew/strike detection | Free tier |
| Razorpay Sandbox | Mock UPI payouts | Test mode (free) |
| MSG91 / Twilio | SMS notifications | Trial credits |
| Firebase Cloud Messaging | PWA push notifications | Free tier |

### Infrastructure
- **Docker + Docker Compose** — one command spins up Node + Python + PostgreSQL + Redis locally
- **Vercel** — frontend deployment (free tier, global CDN)
- **Railway** — backend + ML service deployment (free tier)
- **GitHub Actions** — CI pipeline: lint, test, and deploy on every push to main

---

## GitHub Folder Structure

```
bharatshield/
│
├── README.md                            ← Phase 1 submission (this file)
├── .env.example                         ← All environment variables documented
├── .gitignore
├── docker-compose.yml                   ← Full local dev stack (one command)
│
├── frontend/                            ← React PWA
│   ├── public/
│   │   └── manifest.json               ← PWA manifest (makes it installable)
│   ├── src/
│   │   ├── components/
│   │   │   ├── Onboarding/
│   │   │   │   ├── PhoneOTP.jsx
│   │   │   │   ├── WorkerProfileForm.jsx
│   │   │   │   └── ZoneSelector.jsx    ← Map-based zone picker
│   │   │   ├── Dashboard/
│   │   │   │   ├── WorkerDashboard.jsx
│   │   │   │   ├── CoverageStatusCard.jsx
│   │   │   │   ├── PayoutTimeline.jsx
│   │   │   │   └── WeeklyPremiumCard.jsx
│   │   │   ├── Policy/
│   │   │   │   ├── PremiumCalculatorWidget.jsx
│   │   │   │   └── PolicyActivationFlow.jsx
│   │   │   ├── Claims/
│   │   │   │   └── ClaimStatusTracker.jsx
│   │   │   └── shared/
│   │   │       ├── Navbar.jsx
│   │   │       ├── LanguageSwitcher.jsx ← Tamil / Hindi / Kannada
│   │   │       └── LoadingSpinner.jsx
│   │   ├── pages/
│   │   │   ├── Home.jsx
│   │   │   ├── Onboarding.jsx
│   │   │   ├── Dashboard.jsx
│   │   │   └── ClaimHistory.jsx
│   │   ├── services/
│   │   │   ├── api.js
│   │   │   ├── policyService.js
│   │   │   └── claimService.js
│   │   ├── i18n/
│   │   │   ├── en.json
│   │   │   ├── ta.json                 ← Tamil
│   │   │   └── hi.json                 ← Hindi
│   │   ├── App.jsx
│   │   └── main.jsx
│   ├── package.json
│   └── tailwind.config.js
│
├── backend/                             ← Node.js + Express API
│   ├── src/
│   │   ├── routes/
│   │   │   ├── auth.routes.js
│   │   │   ├── worker.routes.js
│   │   │   ├── policy.routes.js
│   │   │   ├── claims.routes.js
│   │   │   └── triggers.routes.js
│   │   ├── controllers/
│   │   │   ├── workerController.js
│   │   │   ├── policyController.js
│   │   │   └── claimsController.js
│   │   ├── services/
│   │   │   ├── weatherService.js       ← OpenWeatherMap integration
│   │   │   ├── aqiService.js           ← CPCB AQI
│   │   │   ├── newsService.js          ← Civic disruption detection
│   │   │   ├── platformService.js      ← Mock platform delivery data
│   │   │   ├── payoutService.js        ← Razorpay sandbox payouts
│   │   │   ├── mlService.js            ← Calls Python FastAPI
│   │   │   └── notificationService.js  ← SMS + Push alerts
│   │   ├── jobs/
│   │   │   └── triggerMonitor.js       ← Cron: every 60 min
│   │   ├── middleware/
│   │   │   ├── auth.middleware.js
│   │   │   └── errorHandler.js
│   │   └── app.js
│   ├── prisma/
│   │   └── schema.prisma               ← PostgreSQL schema
│   └── package.json
│
├── ml-service/                          ← Python FastAPI ML Microservice
│   ├── app/
│   │   ├── main.py
│   │   ├── routers/
│   │   │   ├── premium.py              ← POST /predict-premium
│   │   │   └── fraud.py                ← POST /score-claim
│   │   ├── models/
│   │   │   ├── premium_model.pkl       ← Trained XGBoost model
│   │   │   └── fraud_model.pkl         ← Trained Isolation Forest
│   │   └── utils/
│   │       ├── feature_engineering.py
│   │       └── validators.py
│   ├── notebooks/
│   │   ├── 01_data_exploration.ipynb
│   │   ├── 02_premium_model_training.ipynb
│   │   └── 03_fraud_model_training.ipynb
│   ├── data/
│   │   └── synthetic_training_data.csv
│   └── requirements.txt
│
├── docs/
│   ├── architecture-diagram.png
│   ├── trigger-workflow.png
│   ├── persona-research.md
│   └── api-spec.yaml                   ← OpenAPI 3.0 spec
│
└── scripts/
    ├── seed-db.js                       ← Seeds sample workers + policies
    └── simulate-disruption.js           ← Triggers a fake rain event for demo
```

---

## Market Crash Response

> The organizers have introduced a **Market Crash** scenario as a mid-competition stress test. This section is our formal response — how BharatShield survives and adapts.

### What a Market Crash Means for BharatShield

In an insurance context, this scenario likely represents one or more of:
1. **Simultaneous mass claim event** — a super-cyclone or multi-city flooding triggers thousands of concurrent claims, threatening to exhaust the reserve pool
2. **Premium revenue collapse** — workers stop buying weekly policies due to economic hardship, cutting off inflows
3. **Reinsurance pullback** — backing capital dries up, limiting our payout capacity
4. **Operating cost spike** — API costs or infrastructure costs surge unexpectedly

### Our Response — Four Layers of Resilience

**Layer 1 — Segregated Reserve Architecture**

BharatShield never commingles premium income with operations. Every rupee collected is split:
```
60% → Claims Reserve Pool       (for payouts)
25% → Operating Budget          (APIs, infra, team)
15% → Catastrophe Buffer        (untouched unless reserve < 2x weekly max payout)
```
In a crash, we draw from the Catastrophe Buffer first. Payouts continue. Workers are not the first to feel the pain.

**Layer 2 — Dynamic Payout Throttling (Transparent)**

If claims in a week exceed 150% of reserve pool projections:
- Per-claim payout cap is temporarily reduced (e.g., ₹500 → ₹350)
- Workers are notified **before** the week begins via app notification
- The shortfall is logged as a credit and applied to their next week's coverage
- No silent cuts. Full transparency always.

**Layer 3 — API Cost Reduction Mode**

If external API costs spike or free-tier limits are hit:
- OpenWeatherMap polling: 60-min → 3-hour intervals (reduced cost, acceptable latency)
- IMD RSS feeds activated as free primary source (government public data)
- NewsAPI replaced with self-hosted RSS scraper (zero cost)
- Platform API mock: already self-hosted — no external dependency

**Layer 4 — B2B2C Pivot**

If individual worker signups drop in a crash (workers can't afford ₹70/week):
- We approach Zomato / Swiggy directly for a **platform-bundled insurance deal**
- BharatShield becomes a benefit workers receive automatically as part of their platform membership
- The platform pays a bulk weekly rate per active worker (lower per-unit cost for them, stable revenue for us)
- This decouples our revenue from individual worker affordability — the crash that hurts workers becomes the argument FOR the platform to subsidise coverage

### What We Will NOT Do in a Market Crash
- We do **not** suspend payouts silently or without notice
- We do **not** cut the fraud detection layer — crash periods historically see fraud attempts spike
- We do **not** abandon the weekly model — it's our core product promise to workers

---

## Development Plan

### Phase 1 — Ideation & Foundation ✅ (March 4–20)
- [x] Deep persona research with real-world scenario mapping
- [x] Weekly premium model designed and financially justified
- [x] 5 parametric triggers defined with specific thresholds and data sources
- [x] AI/ML pipeline fully specified — algorithm, features, training data, retraining cadence
- [x] Fraud detection architecture designed — multi-signal, rule + ML hybrid
- [x] Tech stack selected with explicit justifications
- [x] GitHub repository structure defined
- [x] Market Crash response strategy documented
- [ ] 2-minute strategy video (to be uploaded before EOD March 20)

### Phase 2 — Automation & Protection (March 21 – April 4)
- [ ] Worker registration + phone OTP authentication
- [ ] Zone selector with map-based UI
- [ ] XGBoost premium model trained and deployed to FastAPI
- [ ] Policy creation + UPI payment flow (Razorpay sandbox)
- [ ] 5 automated disruption triggers live (API integrations)
- [ ] Claims management module (auto-initiation + status tracking)
- [ ] Worker dashboard with coverage status and payout history

### Phase 3 — Scale & Optimise (April 5–17)
- [ ] Isolation Forest fraud model deployed + integrated into claim pipeline
- [ ] GPS zone validation on every claim
- [ ] Instant payout simulation end-to-end (Razorpay test mode → UPI)
- [ ] Worker dashboard: earnings protected, active coverage, payout timeline
- [ ] Insurer analytics dashboard: loss ratios, next-week disruption forecast (LSTM)
- [ ] Advanced fraud detection: GPS spoofing detection, historical cross-check
- [ ] Final 5-min demo video (simulated disruption → auto-approval → payout)
- [ ] Pitch deck PDF

---

## Business Viability

| Metric | Value |
|---|---|
| Target market (food delivery, India) | ~5 million active workers |
| Addressable market (Tier 1 cities, early rollout) | ~1.5 million workers |
| Average weekly premium | ₹70 |
| Average weekly payout per affected worker | ₹450 |
| Target loss ratio | 60–65% (standard parametric insurance benchmark) |
| Annual revenue per worker | ~₹3,640 |
| Annual payout per worker | ~₹2,257 (at 62% loss ratio) |
| Retained per worker (ops + growth) | ~₹1,383 |
| Break-even pool size per zone | 500 active policies |

**The unit economics work.** At 500 policies in a Chennai zone, we collect ₹35,000/week. A major disruption event affects ~30% of workers → 150 claims → ₹67,500 in payouts. The Catastrophe Buffer absorbs the excess; standard weeks remain profitable.

---

## Phase 1 Links

- 🔗 **GitHub Repository:** *(this repo)*
- 🎥 **2-Minute Strategy Video:** *(link to be added before EOD March 20)*

---

> *BharatShield — Because India's delivery workers deserve a safety net as reliable as the platforms they work for.*
