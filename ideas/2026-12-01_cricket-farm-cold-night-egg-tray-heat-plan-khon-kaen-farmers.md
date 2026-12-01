---
id: cricket-farm-cold-night-egg-tray-planner-khon-kaen-2026-12-01
title: JingLeed Night — Cold-Snap Egg-Tray & Heat-Lamp Night Planner for Backyard Cricket Farmers in Khon Kaen's Ban Nong Hoi Cricket Cluster
created: 2026-12-01T08:10:00+07:00
industry: agriculture_farming
sub_industry: edible_cricket_farming
geography: thailand
apis_used: Open-Meteo Forecast API, Open-Meteo Archive API, ExchangeRate-API, World Bank Open Data
monetization_model: hybrid
target_user: Women-led households in Khon Kaen and nearby Maha Sarakham villages running 20-60 concrete cricket-rearing pens (bor liang jing leed) in a back shed, selling 400-900 kg of live Gryllus bimaculatus a month to a collector truck at roughly 80-120 THB/kg, who lose a whole laying cycle when a December-January cold night drops the shed below 20°C and the females stop laying in the egg trays.
concept_hash: edible-cricket-cold-night-egg-tray-and-heat-lamp-planner+khon-kaen-maha-sarakham-isan-thailand+backyard-concrete-pen-cricket-farm-households
---

# JingLeed Night — Cold-Snap Egg-Tray & Heat-Lamp Night Planner

## The Hook
- Isan's cricket farmers don't lose crops to drought; they lose a whole 45-day cycle to ONE cold night when the shed falls under 20°C, females stop laying and the egg trays come up empty.
- Open-Meteo's archive shows Khon Kaen had 27 nights under 18°C and 50 nights under 20°C between 1 Dec 2025 and 31 Jan 2026 (coldest 12.4°C). Every one is a night a farmer guessed whether to run a lamp.
- A LINE bot that says "tonight 17°C, move trays to the warm pen and light 2 lamps from 20:00, about 38 THB of electricity" replaces guessing and a ruined month.

## Real Data Found
> Live data queried from real APIs during idea generation — not placeholders.

| Source | Data Point | Value | Queried |
|--------|-----------|-------|---------|
| Open-Meteo Archive API | Nights with min temp <18°C, Khon Kaen, 1 Dec 2025–31 Jan 2026 (62 nights) | 27 nights | 2026-12-01 |
| Open-Meteo Archive API | Nights with min temp <20°C, same period | 50 nights (81%) | 2026-12-01 |
| Open-Meteo Archive API | Coldest night, same period | 12.4°C | 2026-12-01 |
| Open-Meteo Forecast API | Khon Kaen forecast nightly min, 2–7 Dec 2026 | 23.2–24.9°C (no cold nights yet) | 2026-12-01 |
| Open-Meteo Forecast API | Hourly relative humidity range, past 3 + next 7 days | 42%–91% | 2026-12-01 |
| ExchangeRate-API | 1 THB in USD | 0.029493 (about 33.9 THB/USD) | 2026-12-01 |
| World Bank Open Data | Thailand agriculture, forestry & fishing value added, % of GDP (2025) | 8.75% | 2026-12-01 |

Right now the forecast is mild, with nights near 23–25°C through 7 Dec. Last winter, though, four of every five nights fell under the 20°C line where crickets lay poorly. The cold arrives in bursts after northeast-monsoon surges, and the forecast-to-pen decision has to be made by about 17:00, before the shed loses its daytime heat.

## The Problem
A farmer in a village near Ban Nong Hoi, Khon Kaen runs 40 concrete rings and tile pens of crickets in a tin-roofed shed behind the house. Cricket feed conversion and laying are tied to temperature: the usual rule of thumb is that 28–32°C is productive and below about 20°C females stop laying and growth stalls. On a night forecast at 14°C the shed is cold by 22:00, and she has to decide by late afternoon whether to move egg trays to the smallest pen, hang bulbs, or do nothing. Last December's 12.4°C low shows how bad it gets.

Nobody sells tooling for this. The farmer's tools are a WhatsApp-style LINE group, a phone weather app that reports Khon Kaen city air temperature (not the shed, which runs 2–4°C different), and a neighbor's advice. Lamps cost money (electricity at roughly 4–5 THB/kWh), so people either over-heat all pens or under-heat and lose the batch. A single missed laying cycle costs roughly 45 days of income on that pen.

If this stays unbuilt, farmers keep treating winter as bad luck, collectors keep seeing supply collapse in January with no warning, and the cluster's reputation for reliable volumes suffers against imported dried cricket powder.

## Who Uses This
**Primary user:** A household cricket farmer in Khon Kaen or Maha Sarakham with 20–60 pens, a LINE account, no spreadsheet habit, selling to a visiting collector truck. Income from crickets is perhaps 15,000–30,000 THB/month in a good month, shared with rice and day work.
**What they do now (and why it sucks):** Check a general weather app at dusk and guess; sometimes run lamps all night in every pen, wasting money, or none and losing the cycle.
**When they pay:** After the first cold-night batch failure in December, when a neighbor's lamp-saving tip in the LINE group worked and hers didn't.

**Secondary user:** Cricket-cluster cooperatives and collectors who need to forecast January supply dips.
**Why they care:** Knowing which villages will have cold-stalled pens lets them pre-book volume from warmer areas.

**Who definitely won't use this:** Large factory-scale insect-protein plants with climate-controlled rooms.

## Feature Set

### MVP — Week 1-3
- **Dusk Cold-Night Card:** Every afternoon at 16:30 a LINE message for the farmer's village: tonight's forecast low, a shed-corrected estimate (offset set once by the farmer), and a green/amber/red call.
- **Egg-Tray Move Rule:** At amber/red it says which trays to consolidate into the warm pen and which pens to skip.
- **Lamp Budget Calculator:** Enter bulb wattage and electricity price; it shows the hours and THB cost for the night.
- **Shed Offset Calibration:** Farmer reports one dawn thermometer reading a week; the offset auto-tunes.
- **Batch Ledger:** Log hatch date, tray date, and cold nights; shows how many cold nights each cycle took.

### Version 2 — Month 2-3
- **Collector Supply Dip Report:** Village-level aggregate for coop buyers, anonymised.
- **Humidity Warning:** Flags nights with high humidity plus cold for disease risk (DNA-virus die-off).
- **Voice Messages:** Thai/Isan voice readout of the card.

### Power User / Pro Features
- **Coop Dashboard:** Multi-farm cold risk view for collectors.
- **Sensor Import:** Cheap BLE thermometer logging via a phone.

## Technical Implementation

### Suggested Stack
LINE Messaging API bot on a Cloudflare Worker with cron triggers.

**Chosen stack:** LINE bot, because every target farmer already lives in LINE groups and won't install an app; Worker cron pulls Open-Meteo once per village-cluster.

### APIs & Data Sources
| API | Specific Endpoint | What It Returns | Refresh Rate | Auth | Cost |
|-----|------------------|-----------------|--------------|------|------|
| Open-Meteo Forecast | `https://api.open-meteo.com/v1/forecast?latitude=16.43&longitude=102.83&hourly=temperature_2m,relative_humidity_2m&daily=temperature_2m_min&timezone=Asia/Bangkok` | Hourly and nightly minimum forecast | hourly | none | free |
| Open-Meteo Archive | `https://archive-api.open-meteo.com/v1/archive?latitude=16.43&longitude=102.83&daily=temperature_2m_min` | Past nightly lows for calibrating risk thresholds | daily | none | free |
| ExchangeRate-API | `https://open.er-api.com/v6/latest/THB` | THB/USD for sponsor/export reporting | daily | none | free |
| World Bank | `https://api.worldbank.org/v2/country/TH/indicator/NV.AGR.TOTL.ZS?format=json` | Sector context for grant pitches | annual | none | free |

### Database Schema (key tables only)
```
farms: id (uuid), line_user_id (text), village (text), lat (float), lon (float), shed_offset_c (float), lamp_watts (int), kwh_price (float)
pens: id (uuid), farm_id (uuid), label (text), stage (text), hatch_date (date)
night_calls: id (uuid), farm_id (uuid), date (date), forecast_min_c (float), call (text), lamp_hours (float)
dawn_readings: id (uuid), farm_id (uuid), date (date), shed_c (float)
```

### Key Technical Decisions
1. **Shed offset instead of sensors:** a weekly dawn reading is something farmers will actually do; sensors would block adoption.
2. **Village clusters, not per-farm API calls:** one forecast per ~5 km grid keeps it free.

### Hardest Technical Challenge
Shed microclimate varies by roof type and pen material, so the generic forecast can be off. Mitigation: per-farm offset calibration plus conservative amber thresholds, and explicit "check your thermometer" prompts.

## Monetization Strategy

> Note: This is best as a cooperative-funded or grant-supported tool.

**Model chosen:** hybrid — free for farmers, paid by cooperatives and buyers; small grants.

| Tier | Price | What's Included | Why They Pay This |
|------|-------|-----------------|-------------------|
| Free | $0 | Dusk card, lamp budget | acquisition hook |
| Farm Plus | 49 THB/mo | Ledger, voice readout | stops a lost cycle |
| Coop | 1,500 THB/mo | Supply-dip dashboard | forecast January volume |

**Why someone pays:** The moment a cold-night warning saves a 45-day cycle on a pen worth several thousand baht.

**12-month revenue trajectory:**
- Month 3: ~40 paying farms × 49 THB = ~1,960 THB/month (~$58)
- Month 12: ~300 farms × 49 THB + 3 coops × 1,500 THB = ~19,200 THB/month (~$570)

**Alternative if SaaS doesn't work:** Provincial agriculture office or university extension grant (Khon Kaen University), or sponsorship from feed and lamp suppliers.

## Marketing Strategy

**Exact communities to reach:**
- Facebook groups for cricket farming (e.g., "เลี้ยงจิ้งหรีด" groups; member counts must be verified — several are in the low tens of thousands).
- Khon Kaen University agricultural extension LINE Official groups for insect farming.
- Village-level OTOP/community enterprise LINE groups in Maha Sarakham.

**First 10 users and how you get them:**
Visit a Khon Kaen cricket cooperative on a collector pickup day, onboard 10 farmers' LINE accounts in person, and run a pilot through the first cold week.

**The press angle:**
"Isan cricket farmers lost four in five winter nights under the egg-laying line — here's the tool that warns them."

**Content / SEO play:**
Thai-language pages of "cold nights per village" and "cost of keeping crickets warm" for search.

**Launch sequence:**
1. Calibrate thresholds with 3 farmers before the first cold surge.
2. Launch via LINE QR cards at the coop.
3. Publish a week-1 cold-night summary with farmer quotes.

## Competitive Landscape

| Existing Solution | What They Do | Where They Fall Short | Why This Wins |
|-------------------|-------------|----------------------|---------------|
| Generic weather apps | City air temperature | No shed offset, no action advice | Pen-level decision with THB cost |
| Extension pamphlets | Static rearing guides | Not nightly | Daily call |

**Moat:** Per-farm offset data and cooperative relationships.

## Risk Factors

1. **Adoption:** Farmers may ignore a bot → **Mitigation:** deliver inside existing LINE groups, one tap.
2. **Data:** Forecast error at shed scale → **Mitigation:** calibration offsets and conservative thresholds.
3. **Market:** Cold-night frequency varies year to year, so winter-only value → **Mitigation:** add summer heat and rain humidity modules.

## Build Reality Check

| Phase | Realistic Timeline | What Exists at End |
|-------|-------------------|-------------------|
| Prototype | 2 weeks | LINE card for one village |
| Beta | 6 weeks | 20 farms, calibrated offsets |
| Launch | 12 weeks | Coop dashboard and paid tier |

**Solo founder feasibility:** Yes — free APIs and a small bot.
**Biggest execution risk:** Trust and onboarding in village LINE groups, not technology.

---
*Generated: 2026-12-01 | Industry: agriculture_farming | Sub-industry: edible_cricket_farming | Geography: thailand*
*APIs queried for real data: Open-Meteo Forecast API, Open-Meteo Archive API, ExchangeRate-API, World Bank Open Data*
