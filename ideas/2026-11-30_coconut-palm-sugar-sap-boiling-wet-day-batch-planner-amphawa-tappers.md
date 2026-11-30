---
id: coconut-palm-sugar-sap-boil-planner-amphawa-2026-11-30
title: NamTanMuea — Wet-Day Sap-Boil Decision Sheet & Batch Ledger for Coconut Palm-Sugar Climbers and Wok-Boilers in Amphawa, Samut Songkhram
created: 2026-11-30T08:10:00+07:00
industry: food_beverage
sub_industry: coconut_palm_sugar_sap_boiling
geography: thailand
apis_used: Open-Meteo Forecast API, Open-Meteo Archive API, ExchangeRate-API, World Bank Open Data
monetization_model: hybrid
target_user: Family coconut-sugar (nam tan maphrao) makers in Amphawa and Bang Khonthi, Samut Songkhram — a husband who climbs 40–80 palms twice a day (about 4–6am and 3–5pm) with bamboo sap tubes, and a wife or mother who boils the sap in a wide iron wok over coconut-husk fire, then sells blocks, discs or paste to a village middleman or the Amphawa weekend market at a thin per-kilo margin
concept_hash: coconut-palm-sugar-wet-day-sap-boil-decision-sheet-and-batch-ledger+amphawa-bang-khonthi-samut-songkhram-thailand+family-coconut-sugar-climbers-and-wok-boilers
---

# NamTanMuea — Wet-Day Sap-Boil Decision Sheet & Batch Ledger for Coconut Palm-Sugar Climbers and Wok-Boilers in Amphawa, Samut Songkhram

## The Hook
- Coconut-sap sugar ferments within hours of leaving the flower stalk, and a damp morning makes the sap thinner and the sugar slow to set. Nobody in the village writes down which weather days produced soft, sticky or rejected batches — so every family relearns it by losing a wok.
- A 5-line morning card — "tonight's rain odds, tomorrow dawn humidity, how long to boil, how to cool and mould it" — plus a one-tap batch ledger turns a family's lost-batch memory into a record they can show a middleman or a GI-label inspector.
- LINE-only, Thai-first, works with a thumb that smells like smoke.

## Real Data Found
> Live data queried from real APIs during idea generation — not placeholders.

| Source | Data Point | Value | Queried |
|--------|-----------|-------|---------|
| Open-Meteo Forecast API (13.43N, 99.96E, Amphawa) | Max rain probability, 28 Nov 2026 | 85% (1.4 mm) | 2026-11-30 |
| Open-Meteo Forecast API | Dawn (04:00–06:00) relative humidity, 28 Nov → 29 Nov → 4 Dec | 84–85% → 68–70% → 90% | 2026-11-30 |
| Open-Meteo Forecast API | Max rain probability next 5 days (1–4 Dec) | 51%, 56%, 45%, 73%; daily totals 1.6, 3.3, 1.1, 2.4 mm | 2026-11-30 |
| Open-Meteo Archive API | Rain Oct 1 – Nov 29 2026 | 304.1 mm total; 46 of 60 days with ≥1 mm | 2026-11-30 |
| ExchangeRate-API | THB → USD / MYR | 0.02948 / 0.1215 | 2026-11-30 |
| World Bank Open Data | Thailand GDP per capita (2025) | US$8,056.56 (2024: $7,386.64) | 2026-11-30 |

The point is the contrast: 29 Nov dawn humidity is about 68–70%, 4 Dec is forecast at 90%, and 46 of the last 60 days had measurable rain. Light drizzle days (1–3 mm forecast) are the ambiguous ones — not bad enough to skip climbing, wet enough to change the boil — and these are the days no generic weather app helps with. The humidity numbers are weather facts; the link to sugar quality is the app's hypothesis, which the ledger exists to test with the families' own batches.

## The Problem
A family in Amphawa gets a Monday forecast of 85% rain. The husband still climbs because the flowers must be tapped twice daily or the cut dries over. Rain can get into open tubes or dilute the sap, so the wife faces a choice at 6am: boil a longer, costlier batch of thin sap or discard part of it. Over dozens of palms this is real firewood and labour, and she decides by smell and habit.

The knowledge is oral and varies house to house. Weather apps show rain percentage for a district, not "should I cover the tubes, and how long should I reduce". Middlemen reject soft or dark blocks with no record to dispute, and buyers who want a 100%-pure label cannot see batch history.

If nothing is built, younger family members keep leaving for factory work in Samut Sakhon, the rule-of-thumb knowledge ages out with the climbers, and lost-batch losses stay invisible.

## Who Uses This
**Primary user:** A couple in Amphawa or Bang Khonthi tapping about 50–70 palms. He climbs at dawn and late afternoon; she boils for 3–5 hours over a husk fire and pours moulds before the morning market. Income is irregular and margin is small.
**What they do now (and why it sucks):** Check a generic weather app, ask a neighbour, and write nothing down.
**When they pay:** After a rainy-week run of rejected blocks, when a middleman docks the price and they cannot show which batches were fine.

**Secondary user:** The Amphawa community enterprise / OTOP group coordinator who aggregates blocks from 10–20 families.
**Why they care:** Batch records and rain-day patterns support quality grading and fewer rejected lots.

**Who definitely won't use this:** Industrial sugar mills, or sellers who add cane sugar and don't want records.

## Feature Set

### MVP — Week 1-3
- **Dawn Card (LINE):** 6pm daily message with next-dawn humidity, rain odds, and a plain "cover tubes / normal / expect thin sap" suggestion.
- **Batch Ledger:** Three taps after each boil — litres of sap, finished kg, and result (set well / soft / rejected).
- **Rain-Day Tagging:** Auto-attaches that day's recorded rain and dawn humidity from the archive to each batch.
- **Boil Timer Notes:** Family-editable boil-time and cooling notes per weather type.
- **Weekly Summary:** Which weather days produced soft batches.

### Version 2 — Month 2-3
- **Palm-Round Log:** Count of palms tapped per round with weather note.
- **Middleman Price Log:** Price per kg offered by buyer with THB trend.
- **Print/Share Sheet:** One-page batch record for community-enterprise graders.

### Power User / Pro Features
- **Group Dashboard:** Aggregated, anonymised patterns across member families.
- **GI/Label Audit Export:** CSV batch history for certification paperwork.

## Technical Implementation

### Suggested Stack
LINE bot (Messaging API) because the users live in LINE and won't install anything.

**Chosen stack:** LINE bot + Supabase (Postgres) + a scheduled Vercel function pulling Open-Meteo; Rich Menu with big Thai buttons.

### APIs & Data Sources
| API | Specific Endpoint | What It Returns | Refresh Rate | Auth | Cost |
|-----|------------------|-----------------|--------------|------|------|
| Open-Meteo Forecast | `https://api.open-meteo.com/v1/forecast?latitude=13.43&longitude=99.96&hourly=temperature_2m,relative_humidity_2m,precipitation&daily=precipitation_probability_max&timezone=Asia/Bangkok` | Dawn humidity, rain odds | hourly | none | free |
| Open-Meteo Archive | `https://archive-api.open-meteo.com/v1/archive?latitude=13.43&longitude=99.96&start_date=...&daily=precipitation_sum` | Recorded rain per batch day | daily | none | free |
| ExchangeRate-API | `https://open.er-api.com/v6/latest/THB` | Exchange rates for export buyers | daily | none | free |

### Database Schema (key tables only)
```
families: id (uuid), line_user_id (text), village (text), palms (int)
batches: id (uuid), family_id (uuid), boil_date (date), sap_litres (numeric), kg_out (numeric), result (enum), dawn_rh (int), rain_mm (numeric)
price_log: id (uuid), family_id (uuid), buyer (text), thb_per_kg (numeric), logged_on (date)
```

### Key Technical Decisions
1. **Rule suggestions are conservative and editable:** The app does not claim a scientific threshold; it shows each family's own history first.
2. **One grid point for the district:** Simple and good enough; micro-climate differences are noted by users.

### Hardest Technical Challenge
Getting honest result entries, since logging happens with smoky hands at 6am. Mitigation: three giant buttons, voice note fallback transcribed later, and a weekly "fill the gaps" prompt.

## Monetization Strategy

> Note: families have thin margins — free for them, paid by groups.

**Model chosen:** hybrid (free to families, group/grant subscription)

| Tier | Price | What's Included | Why They Pay This |
|------|-------|-----------------|-------------------|
| Free | $0 | Dawn Card, ledger | Acquisition |
| Group | $12/mo | Dashboard, export for up to 25 families | Coordinator needs grading data |
| Grant | project | Pilot funding via local agriculture office / OTOP programme | Quality and traceability |

**Why someone pays:** A coordinator stops arguing over rejected lots when records exist.

**12-month revenue trajectory:**
- Month 3: ~2 groups × $12 = $24/month
- Month 12: ~15 groups × $12 = $180/month (plus any grant)

**Alternative if SaaS doesn't work:** Fund as a university or provincial agriculture-office pilot.

## Marketing Strategy

**Exact communities to reach:**
- Amphawa coconut-sugar community enterprise LINE groups (reach through the sub-district agriculture extension office; sizes unverified)
- Facebook searches for "น้ำตาลมะพร้าว สมุทรสงคราม" groups and "ชาวสวนมะพร้าวสมุทรสงคราม" (member counts not verified — confirm before outreach)
- Samut Songkhram Provincial Agricultural Extension Office

**First 10 users and how you get them:**
Visit the Amphawa weekend market and talk to sugar sellers directly; recruit 10 families through one community-enterprise coordinator.

**The press angle:**
"Rainy-season ledger shows which weather days spoil coconut sugar" — only once real batch data exists.

**Content / SEO play:**
Thai-language pages: "ทำน้ำตาลมะพร้าวหน้าฝน" tips, backed by aggregated data.

**Launch sequence:**
1. Visit 3 families, collect past batch memories.
2. Launch Dawn Card to 10 families.
3. Week 1: first weekly summary; adjust wording.

## Competitive Landscape

| Existing Solution | What They Do | Where They Fall Short | Why This Wins |
|-------------------|-------------|----------------------|---------------|
| Generic weather apps / TMD | District rain forecasts | No sap-boil framing, no batch memory | Tailored card plus ledger |
| Notebook / memory | Free | Not shared or searchable | Structured and exportable |

**Moat:** Accumulated per-family batch history and trust of the community-enterprise coordinator.

## Risk Factors

1. **Adoption:** Families may not log consistently → **Mitigation:** three-tap entry, coordinator-led onboarding.
2. **Data:** Humidity-to-quality link may be weak → **Mitigation:** present as a hypothesis; the ledger tests it and says so if no pattern appears.
3. **Market:** Tiny paying base → **Mitigation:** grant/pilot route.

## Build Reality Check

| Phase | Realistic Timeline | What Exists at End |
|-------|-------------------|-------------------|
| Prototype | 2 weeks | LINE Dawn Card + ledger for a test family |
| Beta | 6 weeks | 10 families logging real batches |
| Launch | 12 weeks | Group dashboard for one enterprise |

**Solo founder feasibility:** Yes — a LINE bot with two public APIs.
**Biggest execution risk:** Gaining trust and consistent logging from time-poor families.

---
*Generated: 2026-11-30 | Industry: food_beverage | Sub-industry: coconut_palm_sugar_sap_boiling | Geography: thailand*
*APIs queried for real data: Open-Meteo Forecast API, Open-Meteo Archive API, ExchangeRate-API, World Bank Open Data*
