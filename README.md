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

## 🛡️ Adversarial Defense & Anti-Spoofing Strategy

*Our response to the Guidewire DEVTrails 2026 — 24-Hour Market Shift Challenge*

When we read the challenge brief, our first reaction was — we already thought about this.
Not fully. Not formally. But the question of "what if riders fake their location" came up
in our very first brainstorming session when we were designing the fraud layer.

The challenge made us formalize it. Here's our thinking.

---

### The Attack Scenario

500 riders. Organized via Telegram. Using GPS spoofing apps to fake their location inside
a disruption zone while sitting safely at home. The trigger fires. Mass false payouts drain
the liquidity pool.

The scary part is not the GPS spoofing — that's a solved problem in isolation.
The scary part is the **coordination.** A single spoofer is easy to catch.
A synchronized ring of 500 is a different threat entirely.

---

### 1. How We Tell a Stranded Rider from a Spoofer

The key insight we kept coming back to: **a genuine rider in a flood zone is
inconvenienced in ways a spoofer at home is not.**

Their battery is draining faster. Their GPS signal is drifting. Their network is unstable.
Their phone is being used differently — no social media, no YouTube, because they're
stressed and stuck. These are weak signals individually. Together they paint a picture.

We cross-reference 8 signals for every flagged claim:

| Signal | Genuine Stranded Rider | GPS Spoofer |
|--------|----------------------|-------------|
| GPS location | Inside disruption zone | Faked inside zone |
| Cell tower match | Tower matches GPS zone | Often mismatches — towers can't be spoofed |
| GPS movement | Erratic, micro-movements, slow drift | Suspiciously static or perfectly placed |
| Mock location flag | Off | Android exposes this in device metadata |
| Platform activity | Recently active in that zone | Zone is unfamiliar or no recent activity |
| Claim timing | Filed during or shortly after disruption | Filed within seconds of trigger firing |
| Device consistency | Same device since registration | New device, changed device, or emulator |
| Cluster pattern | Isolated claim | Part of a geographic spike of 20+ simultaneous claims |

No single signal is definitive. The combination is.

A spoofer can fake GPS. They cannot fake all 8 simultaneously without
physical presence in the zone.

---

### 2. The Specific Data Points We Use — Beyond GPS

We went through this carefully because "use more data" is easy to say
and hard to actually design for.

**Device & Network**
- Cell tower triangulation vs GPS claim — the most reliable mismatch signal
- Android mock location developer flag — cheap to check, often overlooked by amateur spoofers
- Device fingerprint — same hardware ID as registration? Emulator signatures detectable?
- IP geolocation — weak signal alone, but useful when combined with others

**Behavioral**
- Time-to-claim — a genuine rider doesn't file 3 seconds after the trigger fires. That's a bot.
- Order history in zone — has this rider ever actually delivered here before?
- Movement velocity during claim window — static for 45 minutes in a flood zone is suspicious.
  Micro-movement is normal. Zero movement is not.
- Platform-side disruption confirmation — if the platform itself paused ops in that zone,
  that's independent corroboration we can request via API

**Syndicate / Coordination Detection**
- This is the one we're most proud of designing.
- If 50 claims arrive from a 2km radius within 4 minutes of a trigger firing —
  that is not a natural disaster response pattern. Genuine riders don't all
  file at the exact same time.
- We flag geographic claim spikes above a threshold as a coordinated ring signal
  and hold the entire batch for review — not just the outliers.
- Device model homogeneity — a ring using the same spoofing app on the same
  phone model shows up in aggregate even when individual claims look clean.

---

### 3. How We Handle Flagged Claims Without Punishing Honest Riders

This kept us arguing for a while. Because the worst outcome for GigShield
is not fraud — it's a genuine rider in a flood, stressed and stranded,
getting their claim rejected because our system flagged them unfairly.

That rider never comes back. And they tell every rider they know.

So we designed three tiers based on fraud risk score:

**Tier 1 — Invisible verification (score: low suspicion)**
Nothing happens on the rider's end. We quietly check cell tower vs GPS
and platform-side disruption confirmation in the background.
If either matches — auto approve. Rider never knows it was checked.
This covers the vast majority of genuine claims.

**Tier 2 — One tap (score: medium suspicion)**
Rider gets a WhatsApp message:
*"We're verifying your claim. Tap to confirm you're in [Zone] right now."*
One tap. No form. No upload. Takes 3 seconds.
A genuine stranded rider does this immediately.
A spoofer at home either hesitates or isn't watching their phone —
and that delay is itself a signal we log.

**Tier 3 — Passive photo (score: high suspicion — coordinated ring indicators)**
Only triggered when cluster signals AND device signals AND timing signals
all point to coordinated fraud.
We ask for a 5-second video or single photo of surroundings.
Timestamp and GPS metadata are embedded automatically.
We do not ask for this lightly — it's reserved for clear ring patterns,
not for honest riders with bad GPS signal.

**The line we drew:**
> Friction should scale with suspicion — not with weather conditions.
> A rider in a flood already has a hard enough day.

---

### Why This Holds Against a Coordinated Ring of 500

| What the syndicate can do | Why it doesn't work against us |
|--------------------------|-------------------------------|
| Spoof GPS location | Cell tower data can't be spoofed — requires physical presence |
| Coordinate on Telegram | Geographic claim spike detection flags the batch, not just individuals |
| Use the same spoofing app | Device fingerprint homogeneity shows up in aggregate analysis |
| File immediately after trigger | Time-to-claim pattern flags bot-like behavior |
| Use 500 different phones | Cluster + movement + tower mismatch still catches them |
| Target a genuine disruption zone | Makes GPS match real — but tower, behavior, timing still flag the ring |

The liquidity pool stays protected.
Honest riders face zero friction for routine claims.
The syndicate has to defeat 8 independent signals simultaneously — not just one.

---

*This section was added on March 19, 2026 in response to the DEVTrails 24-hour
market shift challenge. The core fraud detection architecture was part of our
original design — this challenge pushed us to think through the coordinated
attack scenario specifically.*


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
