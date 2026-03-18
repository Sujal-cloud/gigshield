# GigShield 🛡️
### AI-Powered Parametric Income Protection for Q-Commerce Delivery Riders

![Hackathon](https://img.shields.io/badge/Guidewire-DEVTrails%202026-008B8B?style=for-the-badge)
![Team](https://img.shields.io/badge/Team-Caffeine%20N%20Commits-F58A07?style=for-the-badge)
![Phase](https://img.shields.io/badge/Phase%201-Complete-00C86E?style=for-the-badge)

> **Guidewire DEVTrails 2026 — University Hackathon**  
> Team: **Caffeine N Commits** | Parul University, Vadodara  
> Team Members: Anjali Mulchandani · Sujal Jethwani · Parth Sudani · Garv Patel · Dhruvi Dhakan  
> Persona: Q-Commerce Delivery Partners (Zepto, Blinkit, Swiggy Instamart)

---

## The Problem We Noticed

Every time it rains heavily in Vadodara, we see Zepto and Blinkit riders still out on the road — because they have no choice. If they stop, they lose the day's income. If they keep going, they risk themselves. But here's the part nobody talks about: even when platforms pause operations due to weather or local disruptions, **the rider still loses that income with zero compensation and zero protection.**

These riders earn roughly ₹600–₹900 a day. A single bad weather day wipes out 10–15% of their weekly earnings. A flood or curfew can mean 2–3 lost days in a row. There's no insurance product in India today that specifically covers this gap for Q-Commerce workers.

That's what GigShield is trying to fix.

---

## What We're Building

GigShield is a parametric income protection platform built specifically for Q-Commerce riders. The core idea is simple — instead of asking riders to file claims, we monitor their delivery zone in real-time using weather and civic data APIs. When a verified disruption crosses a threshold (say, rainfall above 20mm/hr), the system automatically triggers a payout to the rider's UPI.

No forms. No waiting. No rejection risk. Just money when they need it most.

---

## Who We're Building For

**Persona: Ravi, 26 — Blinkit Delivery Partner, Vadodara**

Ravi works 10–12 hours a day, 6 days a week. His weekly earnings are around ₹4,500–₹5,500. He operates in 2–3 zones across the city depending on demand. During the monsoon season (June–September), he loses roughly 1–2 working days per week to heavy rain and waterlogging. That's nearly ₹1,000–₹1,500 gone every week with no way to recover it.

Ravi doesn't have time to research insurance products. He's not going to fill out a form or wait 7 days for a claim to process. He needs something that works automatically and costs less than what he spends on chai in a week.

**Key scenarios GigShield covers for Ravi:**

- *It's monsoon season. Heavy rain hits his zone for 3 hours. Blinkit pauses operations. Ravi loses ₹300 in that window.* → GigShield detects the rainfall threshold breach, validates it, and credits ₹300 to his UPI automatically.

- *A local bandh is called in his area with 2 hours notice. He can't reach his pickup zone.* → GigShield's civic disruption trigger fires based on news/alert API data. Payout processed.

- *AQI in his zone crosses 400 (Severe). Platform reduces active delivery slots.* → Air quality trigger activates. Partial payout based on estimated lost hours.

---

## Application Workflow

```
STEP 1 — ONBOARDING
Rider opens GigShield on phone browser (no app install needed)
→ Registers via mobile OTP
→ Selects their platform (Blinkit / Zepto / Swiggy Instamart)
→ Marks their primary delivery zones on a map
→ AI generates their Zone Risk Profile instantly

STEP 2 — WEEKLY POLICY
AI calculates a weekly premium based on zone risk + season + forecast
→ Rider picks a coverage tier
→ Premium auto-deducted every Monday via UPI/Razorpay

STEP 3 — BACKGROUND MONITORING (Always On)
GigShield checks weather, AQI, and civic alert APIs every 30 minutes
→ Monitors all active riders' registered zones

STEP 4 — DISRUPTION DETECTED
System detects: Rainfall > 20mm/hr in Rider's zone for 2+ hours
→ Parametric trigger threshold crossed
→ No action needed from rider

STEP 5 — AI CLAIM VALIDATION
Claude AI cross-checks: Is this disruption genuine?
→ Verifies across 2+ data sources
→ Checks rider's GPS activity vs disruption zone
→ Screens for fraud patterns

STEP 6 — INSTANT PAYOUT
Payout calculated: Lost hours × Average hourly wage
→ Credited to rider's registered UPI within minutes
→ Rider gets WhatsApp/SMS notification:
   "₹350 credited for 3 hours lost due to heavy rain in your zone."
```

---

## Weekly Premium Model

We chose weekly pricing deliberately. Q-Commerce riders get paid weekly by their platforms — monthly insurance feels expensive and disconnected from how they actually manage money. Weekly pricing also means lower commitment risk for riders who are new to insurance.

### Coverage Tiers

| Tier | Weekly Premium | Max Weekly Payout | What's Covered |
|------|---------------|-------------------|----------------|
| 🟢 Basic | ₹29/week | ₹500 | Weather disruptions only |
| ⭐ Standard | ₹49/week | ₹1,000 | Weather + Civic disruptions |
| 🔶 Premium | ₹79/week | ₹2,000 | Weather + Civic + Platform outages |

> **Note: All tiers cover INCOME LOSS ONLY. Vehicle repairs, health, and accidents are strictly out of scope.**

### How the AI Adjusts the Premium Each Week

Every Sunday night, our risk model recalculates each rider's premium for the coming week. It considers:

- **Zone flood/waterlogging history** — Is this zone historically prone to disruptions?
- **7-day weather forecast** — Is a heavy rain week predicted?
- **Rider's claim history** — Clean record = small loyalty discount
- **Season** — Monsoon months carry a higher base risk multiplier
- **Upcoming civic events** — Festivals, election days, known bandh dates

Example: Ravi's base Standard premium is ₹49/week. During the first week of monsoon with a high-rain forecast for Vadodara, his AI-adjusted premium becomes ₹56/week. He gets notified in advance and can choose to upgrade or stay on his tier.

---

## Parametric Triggers

| # | Trigger | Data Source | Threshold | Payout Rate |
|---|---------|-------------|-----------|-------------|
| 1 | 🌧️ Heavy Rainfall | OpenWeatherMap API | >20mm/hr for 2+ hrs | ₹120/hr lost |
| 2 | 🌡️ Extreme Heat | OpenWeatherMap API | >43°C for 3+ hrs | ₹100/hr lost |
| 3 | 🌊 Flood / Waterlogging | IMD alerts + mock civic API | Official warning issued | ₹150/hr lost |
| 4 | 😷 Severe Air Quality | AQICN API (free tier) | AQI > 400 | ₹100/hr lost |
| 5 | 🚫 Civic Disruption | NewsAPI + mock alerts | Curfew/Bandh in zone | ₹130/hr lost |

All triggers are objective and verifiable — no subjective judgment involved. This is what makes parametric insurance powerful and fraud-resistant.

---

## AI/ML Integration Plan

### Dynamic Weekly Premium Engine
We'll train a risk scoring model (XGBoost) on simulated historical disruption and weather data mapped to Vadodara and other Tier-1/2 Indian cities. The model outputs a weekly risk score per zone (0–100) which directly adjusts the base premium.

### Fraud Detection Layer
The most common fraud patterns we're designing against:
- Rider claims disruption but GPS shows active movement in unaffected zone
- Multiple claim attempts for the same disruption event
- Newly registered rider claiming on Day 1 during a known disruption

We'll use Claude API to analyze claim context — cross-referencing rider location history, registration age, zone data, and API-verified disruption data — and return an APPROVE / FLAG / REJECT decision with reasoning logged for audit.

### Predictive Disruption Alerts
Using 7-day forecasts, the system will proactively notify riders the night before a predicted disruption: *"Heavy rain expected in your zone tomorrow. Your coverage is active."* This builds trust and increases platform stickiness.

---

## Tech Stack

| Layer | Technology | Why |
|-------|-----------|-----|
| Frontend | React.js + Tailwind CSS | Responsive, works on mobile browser without app install |
| Backend | Node.js + Express | Lightweight, fast REST APIs |
| Database | Firebase Firestore | Real-time sync, easy auth, free tier sufficient |
| Auth | Firebase OTP Auth | Phone-number login — familiar to riders |
| AI/ML | Claude API + Python/XGBoost | Fraud detection + dynamic pricing |
| Weather | OpenWeatherMap API | Free tier, reliable, covers Indian cities |
| AQI | AQICN API | Free, real-time air quality data |
| News/Civic | NewsAPI (mock fallback) | Civic disruption detection |
| Payments | Razorpay Test Mode | Simulated premium collection + payouts |
| Hosting | Vercel (frontend) + Render (backend) | Free tier, easy deployment |

### Why Web App over Native Mobile?
- No Play Store approval needed — faster to ship and demo
- Riders can access via a WhatsApp link or SMS — zero install friction
- Single codebase for mobile + desktop (responsive design)
- Can be added to home screen as a PWA later

---

## Development Roadmap

### ✅ Phase 1 — Ideation & Foundation (March 4–20)
- [x] Define persona, triggers, and pricing model
- [x] Complete README and project documentation
- [x] Set up GitHub repository structure
- [x] Record 2-minute strategy video

### 🔨 Phase 2 — Core Build (March 21 – April 4)
- [ ] Rider onboarding + OTP registration flow
- [ ] Zone selection on map interface
- [ ] Dynamic weekly premium calculator (AI-backed)
- [ ] Policy creation and management UI
- [ ] Weather + AQI API integration with trigger simulation
- [ ] Basic claims dashboard
- [ ] Claude API integration for fraud scoring
- [ ] Razorpay test mode for premium collection

### ⬜ Phase 3 — Scale & Polish (April 5–17)
- [ ] Advanced fraud detection (GPS spoofing detection, duplicate claim prevention)
- [ ] Instant payout simulation with Razorpay
- [ ] Rider dashboard — active coverage, earnings protected, claim history
- [ ] Admin/Insurer dashboard — loss ratios, zone-level disruption analytics, predictive claims forecast
- [ ] Final pitch deck + 5-minute walkthrough demo video

---

## Why GigShield

India has 5+ million Q-Commerce delivery workers across Zepto, Blinkit, and Swiggy Instamart — a segment growing at 40%+ YoY. None of them have income protection against external disruptions. Traditional insurance companies ignore them because they're informal workers without salary slips or credit history.

GigShield works for them because it's parametric — no paperwork, no proof of loss, no claim rejection. The trigger is the data. The payout is automatic. At ₹49/week, it's affordable. At ₹2,000/week max payout, it's meaningful.

We're starting with Q-Commerce in Tier-2 cities like Vadodara because the disruption frequency is high, the rider density is growing fast, and the insurance penetration is essentially zero.

---

## 📽️ Phase 1 Video

> 🎬 Video link will be added here after recording — Guidewire DEVTrails 2026 submission

---

## Repository Structure *(updated as we build)*

```
gigshield/
├── frontend/          # React.js app
├── backend/           # Node.js + Express API
├── ml-service/        # Python risk scoring model
├── docs/              # Architecture diagrams, wireframes
└── README.md
```

---

*Team Caffeine N Commits — Parul University, Vadodara*  
*Guidewire DEVTrails 2026*
