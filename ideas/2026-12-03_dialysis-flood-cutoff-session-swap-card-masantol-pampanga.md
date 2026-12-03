---
id: dialysis-flood-cutoff-session-swap-card-2026-12-03
title: TagaLinis Slot — Flood Road-Cutoff Clock & Dialysis Session-Swap Card for Hemodialysis Patients in Masantol, Macabebe and Candaba, Pampanga
created: 2026-12-03T08:20:00+07:00
industry: health_medical
sub_industry: dialysis_flood_transport_window
geography: southeast_asia
apis_used: Open-Meteo Flood API, Open-Meteo Forecast API, World Bank Indicators API, Open Exchange Rates
monetization_model: grant-funded
target_user: Hemodialysis patients (3x/week, 4-hour sessions) living in flood-prone barangays of Masantol and Macabebe, Pampanga, who must reach a dialysis center in San Fernando or Guagua by tricycle and bangka, and their family caregivers (usually a daughter or a PhilHealth-enrolled sister) who hold the schedule in their heads
concept_hash: dialysis-flood-road-cutoff-clock-and-session-swap-card+masantol-macabebe-candaba-pampanga-central-luzon-philippines+three-times-weekly-hemodialysis-patients-caregivers-and-dialysis-unit-nurses
---

# TagaLinis Slot — Flood Road-Cutoff Clock & Dialysis Session-Swap Card

## The Hook
- A hemodialysis patient who misses one session in a flooded week is in the emergency room with potassium trouble within days — yet nobody tells a Masantol family at 4pm Monday that the Tuesday 5am tricycle route will be under water by Tuesday 3am.
- The app turns river-discharge and rain forecasts into one plain message: "Move Tuesday's session to Monday 7pm, or go Wednesday 6am by boat from Brgy. Bebe Anac" — and pre-fills a session-swap card the dialysis unit can accept by SMS.
- Grant-funded tool for kidney foundations and LGUs: one avoided emergency dialysis admission costs more than a year of running the whole service.

## Real Data Found
> Live data queried from real APIs during idea generation — not placeholders.

| Source | Data Point | Value | Queried |
|--------|-----------|-------|---------|
| Open-Meteo Flood API | River discharge, Pampanga delta cell (14.98N, 120.65E) 2026-12-01 | 1.81 m³/s forecast vs. 10.56 m³/s ensemble-max for the same day | 2026-12-03 |
| Open-Meteo Flood API | River discharge 2026-12-06 | mean 1.01 m³/s, ensemble max 6.59 m³/s (6.5x the mean) | 2026-12-03 |
| Open-Meteo Forecast API | Max wind gusts, Masantol area, next 7 days | 50.8 km/h today, 53.3 km/h on 4–5 Dec | 2026-12-03 |
| Open-Meteo Forecast API | Rain probability 2026-12-05 | 65% with 1.8 mm forecast | 2026-12-03 |
| World Bank | Philippines out-of-pocket share of health spending (2023) | 44.4% | 2026-12-03 |
| World Bank | Hospital beds per 1,000 people (2021) | 0.97 | 2026-12-03 |
| Open Exchange Rates | PHP to THB | 1 PHP = 0.5325 THB | 2026-12-03 |

Discharge in a dry-looking week is small, but the ensemble-max is 6–6.5x the mean on several days. Wide forecast spread is exactly what a family cannot read: the app converts the spread into a "safe window / risky window" with the uncertainty shown honestly. With 0.97 beds per 1,000 and 44% of health costs out of pocket, a missed session turning into an emergency admission is both a clinical and a financial disaster.

## The Problem
Aling Nena, 58, lives in a barangay of Masantol where the barangay road floods first at high tide plus rain. Her sessions are Mon/Wed/Fri at 5am at a unit in San Fernando, about 40 km away. When the delta floods, the tricycle stops at the flooded stretch, she needs a boat to the next road, and the 5am slot becomes impossible. Her daughter phones the unit at 4am hoping someone picks up.

The structural reason: dialysis units run fixed shift rosters and have no tool to rebook many patients at once; weather apps give regional rain, not "your road is cut at 3am." Workarounds are Messenger group chats and calls to the nurse's personal number, which fail exactly when many patients need the same swap at once. Nobody sees the aggregate: ten patients from one barangay all needing the same Tuesday slot moved.

If nothing is built, patients keep skipping sessions or arriving fluid-overloaded after every flood event, and units absorb them as emergencies.

## Who Uses This
**Primary user:** Hemodialysis patients and caregivers in Masantol, Macabebe and Candaba, on 3 sessions a week, income mostly from fishpond labor or remittance, using a basic Android phone with Messenger and SMS.
**What they do now (and why it sucks):** Watch the water outside and call the unit at dawn; by then the swap slots are gone.
**When they pay:** They don't — a kidney foundation or LGU pays. The trigger is the first missed session after a flood.

**Secondary user:** Dialysis unit charge nurses and the municipal health office.
**Why they care:** One batched list of "patients likely to be cut off" lets them reshuffle shifts a day ahead instead of at dawn.

**Who definitely won't use this:** Patients on home peritoneal dialysis, and anyone living in a city-center barangay with year-round road access.

## Feature Set

### MVP — Week 1-3
- **Barangay road-cutoff clock:** Turns forecast discharge, rain and tide-hour into a risky/safe time window for each patient's route.
- **Session-swap card:** Generates a one-screen card (name, usual slot, proposed slots) sent by SMS/Messenger to the unit.
- **Unit batch view:** A web page for the charge nurse listing patients likely cut off, grouped by barangay and slot.
- **Plain-language alerts in Kapampangan and Tagalog:** Short messages with the one action to take.
- **Boat-leg contacts:** Barangay boat/bangka volunteers listed per route, with a tap-to-call.

### Version 2 — Month 2-3
- **Missed-session counter:** Tracks days since last session and flags the 3-day mark to the caregiver and unit.
- **Pre-flood fluid/diet reminder card:** Unit-approved text for when a gap is unavoidable.
- **Transport pooling:** Matches patients on the same route for shared tricycle/boat rides.

### Power User / Pro Features
- **Multi-unit view for provincial health office:** Cross-unit slot capacity during a flood event.
- **Post-event report:** Sessions missed vs. swapped, for grant reporting.

## Technical Implementation

### Suggested Stack
SMS-first service with a lightweight web dashboard for units, and a Messenger bot for caregivers.

**Chosen stack:** Next.js + Supabase for the unit dashboard, Semaphore/Globe Labs SMS gateway plus Messenger Platform for patients — because the users live in SMS and Messenger, not app stores.

### APIs & Data Sources
| API | Specific Endpoint | What It Returns | Refresh Rate | Auth | Cost |
|-----|------------------|-----------------|--------------|------|------|
| Open-Meteo Flood | `https://flood-api.open-meteo.com/v1/flood?latitude=14.98&longitude=120.65&daily=river_discharge,river_discharge_mean,river_discharge_max&forecast_days=7&past_days=3` | Daily river discharge and ensemble max | daily | none | free |
| Open-Meteo Forecast | `https://api.open-meteo.com/v1/forecast?latitude=14.98&longitude=120.65&daily=precipitation_sum,precipitation_probability_max,wind_gusts_10m_max&timezone=Asia/Manila` | Rain and gusts | hourly | none | free |
| World Bank | `https://api.worldbank.org/v2/country/PH/indicator/SH.MED.BEDS.ZS?format=json&mrv=5` | Hospital beds per 1,000 | annual | none | free |

### Database Schema (key tables only)
```
patients: id (uuid), barangay (text), route_id (int), usual_days (int[]), usual_slot (time), consent_sms (bool)
routes: id (int), name (text), road_cut_discharge_threshold (float), boat_leg (bool)
swap_requests: id (uuid), patient_id (uuid), from_slot (timestamp), to_slot (timestamp), status (text)
unit_slots: unit_id (int), slot (timestamp), free_chairs (int)
```

### Key Technical Decisions
1. **Thresholds learned from patients, not models:** Each route's "cut" discharge is set by patient reports, because the global discharge grid is coarse.
2. **Minimal health data:** Store name, slot and barangay only; no lab or diagnosis data, for privacy-law compliance.

### Hardest Technical Challenge
The 5 km-resolution discharge cell does not match a specific barangay road, so false alarms or misses are likely. Mitigation: calibrate per route with caregiver "road was cut / not cut" replies after every event, and always show the uncertainty.

## Monetization Strategy

> Note: This is a public-benefit tool; patients pay nothing.

**Model chosen:** grant-funded

| Tier | Price | What's Included | Why They Pay This |
|------|-------|-----------------|-------------------|
| Free | $0 | Patient alerts and swap cards | Acquisition |
| Unit license | $15/mo | Batch dashboard, slot capacity | Fewer emergency admissions |
| Province | $200/mo | Multi-unit view and reports | Disaster planning |

**Why someone pays:** The unit manager wants fewer dawn phone calls and fewer emergency re-admissions; the LGU wants evidence for its disaster plan.

**12-month revenue trajectory:**
- Month 3: ~3 units × $15 = $45/month
- Month 12: ~12 units + 1 province × ($15, $200) ≈ $380/month, with the remainder from grants

**Alternative if SaaS doesn't work:** Kidney foundation or provincial health office grant; PhilHealth innovation fund.

## Marketing Strategy

**Exact communities to reach:**
- Facebook groups for kidney patients and dialysis families in the Philippines (search "Dialysis Patients Philippines Support"; member counts vary, verify before outreach)
- Pampanga LGU and barangay Facebook pages for Masantol and Macabebe
- Kapampangan community pages on Facebook for flood updates
- r/Philippines for the data-story angle

**First 10 users and how you get them:**
Ask the charge nurse at one San Fernando or Guagua unit to introduce 10 patients from Masantol/Macabebe, then enroll them at the chairside with a printed card.

**The press angle:**
"The flood that doesn't hit the hospital: how Pampanga dialysis patients are cut off 3 hours before the water arrives."

**Content / SEO play:**
Public "road-cut calendar" pages per municipality, shareable by barangay captains.

**Launch sequence:**
1. Agree to a pilot with one unit and the municipal health officer.
2. Enroll 10 patients before the next rain spell.
3. Review each flood event and tune thresholds in week 1.

## Competitive Landscape

| Existing Solution | What They Do | Where They Fall Short | Why This Wins |
|-------------------|-------------|----------------------|---------------|
| PAGASA advisories | Regional rain and typhoon warnings | Not route- or patient-specific | Converts forecast to a personal rebooking action |
| Unit group chats | Ad hoc rebooking | Overloaded exactly when needed | Batched, structured swaps |

**Moat:** Locally calibrated road-cut thresholds and trust with the units.

## Risk Factors

1. **Regulatory:** Patient data privacy (Data Privacy Act) → **Mitigation:** consent-based, minimal fields, unit-hosted records.
2. **Technical:** Forecast mismatch with local roads → **Mitigation:** per-route calibration and clear uncertainty.
3. **Adoption:** Units resist new workflow → **Mitigation:** the unit view is a single read-only page at first.

## Build Reality Check

| Phase | Realistic Timeline | What Exists at End |
|-------|-------------------|-------------------|
| Prototype | 3 weeks | Alerts for 3 routes and a manual swap card |
| Beta | 8 weeks | 10 patients, 1 unit, calibrated thresholds |
| Launch | 16 weeks | 3 units, grant funding applied for |

**Solo founder feasibility:** Difficult — clinical trust and unit partnerships matter more than the code.
**Biggest execution risk:** Getting a dialysis unit to adopt a new rebooking workflow.

---
*Generated: 2026-12-03 | Industry: health_medical | Sub-industry: dialysis_flood_transport_window | Geography: southeast_asia*
*APIs queried for real data: Open-Meteo Flood API, Open-Meteo Forecast API, World Bank Indicators API, Open Exchange Rates*
