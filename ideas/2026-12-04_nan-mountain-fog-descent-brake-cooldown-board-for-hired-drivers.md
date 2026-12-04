---
id: longdoi-dawn-fog-descent-brake-board-2026-12-04
title: LongDoi Dawn — Sea-of-Mist Fog-Descent Board & Brake Cool-Down Stop Card for Hired Pickup and Van Drivers on Nan's Highway 1256 (Pua – Doi Phu Kha – Bo Kluea)
created: 2026-12-04T08:05:00+07:00
industry: transportation_mobility
sub_industry: mountain_fog_descent_brake_fade
geography: thailand
apis_used: Open-Meteo Forecast API (visibility/dew point), Open-Meteo Elevation API, World Bank Indicators API (SH.STA.TRAF.P5), Open Exchange Rates (open.er-api.com)
monetization_model: hybrid
target_user: Hired 4x4 pickup ("rot tour") and Commuter-van drivers based in Pua and Bo Kluea districts, Nan Province, who between November and February drive city tourists up Highway 1256 at 04:00–05:00 to reach Doi Phu Kha sea-of-mist viewpoints by sunrise. They climb about 1,000 m on a narrow road with hairpin bends, in fog thick enough to see only a few hundred metres, and come back down the same road at 08:00–10:00 with a full load and hot brakes. Most earn ฿1,500–2,500 per trip and do 15–40 trips a season; they find work through homestay owners' LINE groups.
concept_hash: sea-of-mist-dawn-fog-descent-and-brake-cooldown-stop-card+highway-1256-pua-doi-phu-kha-bo-kluea-nan-thailand+hired-pickup-and-van-drivers-and-homestay-trip-bookers
---

# LongDoi Dawn — Sea-of-Mist Fog-Descent Board & Brake Cool-Down Stop Card for Nan's Highway 1256

## The Hook
- Every cold-season morning, dozens of hired pickups and vans leave Pua (255 m) in the dark and climb to Doi Phu Kha (1,279 m), a 1,024 m climb up hairpin bends, to catch the sea of mist. Yesterday at 06:00 the model put visibility at the top at **320 metres** with the air **99 % saturated**.
- The dangerous part is the trip down, not the trip up. Full van, hot brakes, a driver who has been awake since 03:00, and a road that is still wet from fog. Nobody tells the driver *today's* fog-lift hour or *where on this road* to stop and let the brakes cool. LongDoi Dawn tells them both on a LINE card sent the night before.
- Homestays and tour desks pay for a "safe-sunrise" badge and a shared booking board, so drivers use it for free and the people who sell the trips cover the cost.

## Real Data Found
> Live data queried from real APIs during idea generation — not placeholders.

| Source | Data Point | Value | Queried |
|--------|-----------|-------|---------|
| Open-Meteo Forecast API | Visibility at Doi Phu Kha grid point (19.20 N, 101.08 E), 2026-12-03 05:00 / 06:00 / 07:00 | 400 m / 320 m / 320 m (3,620 m at 03:00, back to 3,580 m at 08:00) | 2026-12-04 |
| Open-Meteo Forecast API | Relative humidity & temp/dew-point spread, same point, 2026-12-03 04:00–07:00 | 99 %; 13.6/13.5 °C → 14.2/14.1 °C (spread 0.1–0.2 °C) | 2026-12-04 |
| Open-Meteo Forecast API | Forecast dawn visibility, same point, 2026-12-04 to 2026-12-07 05:00–07:00 | 12,000–20,040 m (model shows clear dawns ahead; RH still 92–97 %) | 2026-12-04 |
| Open-Meteo Forecast API | Afternoon (14:00) humidity, 2026-12-03 | 62 % at 23.3 °C, so the fog burns off completely by midday | 2026-12-04 |
| Open-Meteo Elevation API | Elevation: Pua town (19.18 N, 100.92 E) / mid-climb point (19.10 N, 100.97 E) / Doi Phu Kha (19.20 N, 101.08 E) / Bo Kluea side (19.15 N, 101.15 E) / Nan city (18.78 N, 100.78 E) | 255 m / 719 m / 1,279 m / 703 m / 201 m | 2026-12-04 |
| World Bank Indicators API | Road traffic deaths per 100,000 people, Thailand (SH.STA.TRAF.P5) | 32.2 (2019); 32.3 (2018); 35.1 (2017); 32.5 (2016); 32.8 (2015) | 2026-12-04 |
| Open Exchange Rates | USD → THB | 33.84 (updated Fri 04 Dec 2026 00:02 UTC) | 2026-12-04 |

The fog data shows the problem very clearly. On 3 December, visibility at the summit grid point fell from 3.6 km at 03:00 to **320 m by 06:00**. That is exactly the hour vans are arriving. Temperature and dew point were only 0.1–0.2 °C apart, so the air was completely saturated. By 08:00 visibility was back above 3.5 km. In other words, the dangerous fog sits right where the sunrise trips are, then clears just as the drive down begins. The next four mornings show the other side of the same problem: humidity stays at 92–97 % but visibility is forecast at 12–20 km. Drivers who go by "it was foggy yesterday" or "it's always foggy in December" will get it wrong both ways. The danger has to be read for each morning, and a free API can already do that.

Nan city sits at 201 m and Doi Phu Kha at 1,279 m, a drop of more than a kilometre to come back down. Most of that is the 1,024 m between the summit and Pua. Thailand's road death rate has stayed around **32–35 per 100,000** for five straight years, one of the highest anywhere. Mountain descents in the cold season are a well-known part of that toll. A full van coming down 1,000 m on the footbrake alone is how brakes fade.

## The Problem

It is 08:40 on a Saturday in mid-December. Lung Somchai, a hired pickup driver from Pua, has six Bangkok tourists in the back bench seats. They have just finished taking photos at the viewpoint. He has been awake since 03:15 and spent 50 minutes crawling uphill through 320 m visibility. Now he points the truck downhill. The road is still damp from fog, there are four more pickups and a van behind him, and his passengers are asking him to hurry because breakfast at the homestay ends at 09:30. He has done this run for years. He does not know that today's descent has more hairpins wet with fog than yesterday's. He also does not know that the van driver behind him is from Phrae, has never driven this road, and is coming down in third gear on the footbrake.

Nothing about this is hidden. Every driver knows "ลงดอยใช้เกียร์ต่ำ" ("use a low gear going down the mountain"). The problem is that the knowledge is not organised. Fog forecasts on Thai weather apps are given per province. Nan city's forecast says nothing about 1,279 m. Highway signs warn about steep grades but do not mark *where* a full vehicle can safely pull over to cool its brakes. Homestay owners book drivers through LINE groups by saying "พรุ่งนี้ทะเลหมอกสวยไหม" ("will the sea of mist be pretty tomorrow?"), which is about photos, not safety. Hired vans from outside the province (Phrae, Uttaradit, even Bangkok) arrive with no local knowledge at all. No one is trying to turn "how foggy at 05:00 and how wet is the descent at 08:30" into a single card a driver can read in 10 seconds.

If nothing changes, the pattern every cold season stays the same. A tour van loses its brakes on a mountain road in the north, it becomes national news for a day, the province posts a "drive carefully" banner, and next December's drivers again set off with nothing but habit. The weather data already exists, free, for each hour and each grid point. It just never reaches the person holding the steering wheel at 04:00.

## Who Uses This

**Primary user:** Hired 4x4 pickup and van drivers in Pua and Bo Kluea districts. In Nov–Feb they do 15–40 sunrise runs up Highway 1256 per season, earning ฿1,500–2,500 per trip (about $44–74 at ฿33.84/$). They live in LINE and get trips from 3–6 homestay owners' groups. Most are men in their 40s–60s with Android phones, who read short Thai text and voice notes better than maps.
**What they do now (and why it sucks):** Look at the sky at 03:30, check the Nan provincial forecast, and phone a friend who is already up the mountain. None of this tells them how wet the descent will be at 08:30 or where to stop to cool their brakes.
**When they pay:** They don't. Drivers get it free. The trigger to *use* it is the first morning a homestay group forwards the card and says "trips go up at 05:15 tomorrow, card says fog lifts by 07:30."

**Secondary user:** Homestay and resort owners in Pua, Bo Kluea and Santisuk, Doi Phu Kha National Park visitor-centre staff, and Nan tour desks who sell "ทะเลหมอก" sunrise packages.
**Why they care:** One crash on their booking ends the business through a single viral post. A visible "LongDoi safe-sunrise" badge and a shared departure board are cheap reputation insurance, and they also cut the number of 04:00 "is it worth going?" calls they get.

**Who definitely won't use this:** Big tour bus companies with their own fleet rules and GPS telematics, and self-drive tourists in rental cars. Those tourists might read a public web page, but they won't join LINE groups and aren't the main risk the product is built for.

## Feature Set

### MVP — Week 1-3
- **Tomorrow-Dawn Card (LINE, sent 19:00):** One image per route (1256 Pua→Phu Kha, 1081 Bo Kluea climb) with three numbers: forecast visibility at 05:00/06:00/07:00 at the summit grid point, the fog-lift hour (first hour with visibility above 3 km), and a 🟢/🟡/🔴 "wet descent" flag based on temp/dew-point spread under 0.5 °C at 08:00.
- **Brake Cool-Down Stop List:** A fixed, human-checked list of 5–8 pull-outs per route (temple car parks, viewpoint lay-bys, park checkpoint), labelled with km markers and "how far down from summit" in metres, shown on the card as "หยุดพักเบรก: กม. X, กม. Y".
- **Low-Gear Voice Note:** A 20-second Thai voice clip recorded by a respected local driver, attached to red-flag days ("วันนี้ถนนเปียกถึงสามโมง เกียร์ 2 ตลอด อย่าแตะเบรกยาว" — "the road stays wet till 9 today; second gear all the way, don't ride the brake").
- **Departure Board:** Homestay owners tap "my guests leave at 05:00, 6 people, driver = X". This gives the park and drivers a rough count of vehicles on the road per hour, and no personal data beyond a first name.
- **Out-of-Province Driver Mode:** A one-page web link that homestays send to drivers hired from outside Nan, with the route profile (255 m → 1,279 m, hairpin count), stop list, and today's card.

### Version 2 — Month 2-3
- **Driver Check-In Pings:** Optional "ลงถึงแล้ว" ("I'm down") button at the bottom. If it hasn't been pressed by 11:00 on a red-flag day, the homestay owner gets a gentle alert.
- **Ground-Truth Fog Reports:** Drivers at the summit tap "visibility: 50 m / 200 m / 1 km+", which is used to tune the model offset per grid point.
- **Second Valley Pack:** Copy the template to Phu Chi Fa (Chiang Rai), Doi Samer Dao (Nan), and Khao Kho/Phu Thap Boek (Phetchabun). Same problem, different roads.

### Power User / Pro Features
- **Fleet Season Log:** For a homestay or tour desk with 5+ regular drivers, a season log showing trips per driver, red-flag-day trips, and check-in completion. This becomes evidence for insurance or provincial tourism-safety certification.
- **Park-Office Dashboard:** For Doi Phu Kha National Park staff, expected vehicle counts per dawn hour plus forecast fog, so they can decide when to station a ranger at the steepest bend.

## Technical Implementation

### Suggested Stack
**Chosen stack:** LINE Official Account + Messaging API, Cloudflare Workers (cron) for forecast pulls, a tiny Supabase Postgres for the stop list and departure board, and server-rendered PNG cards (Satori/resvg). Drivers already live in LINE, cards have to render on a ฿3,000 Android at 04:00 on one bar of signal, and nobody here will install an app.

### APIs & Data Sources
| API | Specific Endpoint | What It Returns | Refresh Rate | Auth | Cost |
|-----|------------------|-----------------|--------------|------|------|
| Open-Meteo Forecast | `https://api.open-meteo.com/v1/forecast?latitude=19.20&longitude=101.08&hourly=temperature_2m,dew_point_2m,relative_humidity_2m,visibility,precipitation,cloud_cover_low&timezone=Asia/Bangkok&forecast_days=3` | Hourly visibility (m), temp, dew point, RH, rain, low cloud at the summit grid point | Hourly (pull at 18:30 and 03:00) | none | free (non-commercial; commercial plan if monetised) |
| Open-Meteo Elevation | `https://api.open-meteo.com/v1/elevation?latitude=19.18,19.10,19.20,19.15&longitude=100.92,100.97,101.08,101.15` | DEM elevation per route waypoint, used for descent profile and "metres below summit" labels | Static (once) | none | free |
| OpenStreetMap Overpass | `https://overpass-api.de/api/interpreter?data=[out:json];way["ref"="1256"](18.9,100.8,19.4,101.3);out geom;` | Road geometry of Highway 1256, used to count hairpins and place km stops | Monthly | none | free |
| World Bank Indicators | `https://api.worldbank.org/v2/country/TH/indicator/SH.STA.TRAF.P5?format=json&mrv=5` | National road-death rate, for the public landing page and grant applications | Yearly | none | free |
| Open Exchange Rates | `https://open.er-api.com/v6/latest/USD` | THB/USD for grant budgets and pricing | Daily | none | free |

### Database Schema (key tables only)
```
routes: id (text), name_th (text), summit_lat (float), summit_lon (float), base_elev_m (int), summit_elev_m (int)
cooldown_stops: id (serial), route_id (text), km_marker (float), metres_below_summit (int), name_th (text), capacity_vehicles (int), verified_by (text), verified_at (date)
dawn_forecasts: route_id (text), for_date (date), vis_05 (int), vis_06 (int), vis_07 (int), fog_lift_hour (int), spread_0800_c (float), flag (text)
departures: id (serial), homestay_id (int), for_date (date), depart_time (time), pax (int), driver_first_name (text), checked_in_down (bool)
fog_reports: id (serial), route_id (text), reported_at (timestamptz), visibility_bucket (text), reporter_line_id_hash (text)
```

### Key Technical Decisions
1. **Image card, not text or map:** Older drivers skim a picture with three big numbers and a colour faster than any table. Images also forward cleanly between LINE groups, and that forwarding *is* the distribution channel.
2. **Stops are human-verified, never auto-generated:** An OSM lay-by can be a ditch. Every cool-down stop is walked and photographed by a local driver before it appears on the card. A wrong stop is worse than no stop.

### Hardest Technical Challenge
Model visibility at a ~1–2 km grid point is not the visibility at a specific bend. Valley fog in Nan pools in some places and lifts in others, and Open-Meteo's next four mornings at 12–20 km may be optimistic for valley floors even if the summit really is clear. **Mitigation:** Present the card as *"chance of thick fog"* with a confidence colour, not a promise. Use the free driver "visibility at summit" taps to build a per-route bias correction over the first season. Always show the fog-lift hour and the "road wet until" flag, which depend on the temperature/dew-point spread and are more reliable than raw visibility.

## Monetization Strategy

> Note: Not every idea needs Stripe. Some are better as free tools, grant-funded, or sold B2G.

**Model chosen:** Hybrid. Free for drivers, a small monthly fee for homestays and tour desks, plus provincial or road-safety grants for the public-good part.

| Tier | Price | What's Included | Why They Pay This |
|------|-------|-----------------|-------------------|
| Free (drivers & public) | $0 | Nightly dawn card, stop list, voice note, out-of-province link | Adoption. Drivers are the users, and the card has to be free to spread. |
| Homestay | ฿290/mo (~$8.60) Nov–Feb only | Departure board, "safe-sunrise" badge for their Facebook/Agoda page, check-in alerts for their guests' drivers | One crash on their booking ends the business; the badge also sells rooms |
| Tour Desk / Fleet | ฿990/mo (~$29) | Fleet season log, multi-route board, export for insurer or tourism-office certification | Gives them evidence for insurers and the TAT/provincial safety programme |

**Why someone pays:** A homestay owner reads, on a December morning, a news post about a van crash on another northern mountain road. Their guests leave at 05:00 tomorrow with a driver they hired by phone. ฿290 to show "we check the fog and the driver stops to cool the brakes" is the easiest yes of the season.

**12-month revenue trajectory:**
- Month 3: ~25 homestays × ฿290 + 2 tour desks × ฿990 ≈ ฿9,230 (~$273)/month during season
- Month 12 (second season, 4 routes): ~120 homestays × ฿290 + 10 desks × ฿990 ≈ ฿44,700 (~$1,320)/month for 4 months a year

**Alternative if SaaS doesn't work:** Small grants from ThaiHealth (สสส.) road-safety programmes or the Thai Roads Foundation, or a sponsorship from a brake-pad or lubricant brand ("cool-down stop presented by …"), or hand it to Nan Provincial Office of Tourism & Sports as a free public service.

## Marketing Strategy

**Exact communities to reach:**
- Facebook page "อุทยานแห่งชาติดอยภูคา Doi Phukha National Park" (official park page; tens of thousands of followers, exact count to be checked at launch). Partner for re-posting the nightly card.
- Facebook group "เที่ยวน่าน" / "น่านเที่ยวไหนดี" style Nan travel groups (large Thai travel groups, typically 50k–200k members; pick the 2–3 most active at launch).
- Homestay owners' LINE groups in Pua, Bo Kluea and Santisuk (unlisted; reached in person, one owner at a time).
- Pantip.com "ห้องบลูแพลนเน็ต" (Blue Planet travel board), where every cold season brings threads like "ขับรถขึ้นดอยภูคาอันตรายไหม" ("is driving up Doi Phu Kha dangerous?").

**First 10 users and how you get them:**
Spend a weekend in Pua in mid-December. At 04:30, stand at the Pua junction where pickups wait for guests. Hand drivers a printed copy of tomorrow's card and a QR code for the LINE OA. Recruit one respected senior driver to record the voice notes and walk the cool-down stops (pay him ฿500/day). His name on the card *is* the trust. Then sit with 5 homestay owners whose drivers you just met and add the OA to their guest-trip LINE groups.

**The press angle:**
"We measured the sea of mist: at sunrise on Doi Phu Kha, visibility was 320 metres — and the vans were driving into it." Ride along with a driver, publish the before/after fog-lift chart, and pitch it to Thai PBS cold-season travel segments and The Cloud.

**Content / SEO play:**
A public page for each route: "ทะเลหมอกดอยภูคา พรุ่งนี้" ("Doi Phu Kha sea of mist tomorrow"), updated nightly. These are the exact search terms tourists use in Nov–Jan. The safety stop list and descent profile go on the same page. People come to it for the forecast and leave with the safety information.

**Launch sequence:**
1. Before launch (October): walk and photograph every cool-down stop with the senior driver; build cards; backtest last season's fog days against Open-Meteo history.
2. Launch day (1 November, start of cold-season tourism): park page and 3 homestays post the first nightly card; Pua driver junction QR posters.
3. Week 1: collect the first driver fog taps, then publish the "model vs reality" chart publicly. Being open about where the forecast is wrong builds more trust than claiming it's always right.

## Competitive Landscape

| Existing Solution | What They Do | Where They Fall Short | Why This Wins |
|-------------------|-------------|----------------------|---------------|
| TMD (Thai Meteorological Department) app / provincial forecast | Daily province-level weather and cold-wave warnings | Nan city at 201 m, not the summit at 1,279 m; no hourly dawn visibility; nothing about the descent | Route- and hour-specific, delivered where the drivers already are |
| Windy / Ventusky | Global visibility and cloud layers | English, map-heavy, needs interpretation; not something a 55-year-old pickup driver opens at 03:30 | Three numbers in Thai on one image, plus local stops |
| Highway Department signs ("ทางลาดชัน ใช้เกียร์ต่ำ" — "steep grade, use low gear") | Static warnings on the road | Same message on every day; no cool-down locations; nothing about fog timing | Changes every day; names the actual stops |
| Homestay "ทะเลหมอกสวยไหม" ("will the mist be pretty?") chat | Word of mouth about photo conditions | About photos, not safety; often wrong; no descent info | Same habit of asking, but answered with data and a safety layer |

**Moat:** The verified cool-down stop list, the season-by-season driver fog reports that correct the model for each route, and the trust of one respected local driver per valley. None of these can be scraped.

## Risk Factors

1. **Liability / Regulatory:** If a driver follows a "green" card and crashes, LongDoi could be blamed. → **Mitigation:** Cards never say "safe". They show "chance of thick fog" and "road wet until", always with the low-gear rule. Clear disclaimer, and stops verified by local drivers and named as their recommendation.
2. **Data:** The model misses valley fog, and drivers stop trusting a card that said "clear" on a white-out morning. → **Mitigation:** Driver taps feed a per-route bias correction; publish hit/miss rates openly every week.
3. **Adoption:** Experienced drivers see it as an outsider telling them how to drive their own mountain. → **Mitigation:** The voice and stop list come from one of them. The product only adds the *timing*, which even veterans can't see from the valley floor at 03:30.

## Build Reality Check

| Phase | Realistic Timeline | What Exists at End |
|-------|-------------------|-------------------|
| Prototype | 2 weeks | Nightly dawn card for Highway 1256 posted by a cron job to a test LINE OA |
| Beta | 6 weeks (needs one field trip) | Verified stop list, voice notes, 5 homestays and ~15 drivers receiving cards; driver fog taps live |
| Launch | 10 weeks (aim for 1 November) | Two Nan routes, departure board, first paying homestays, park page re-posting |

**Solo founder feasibility:** Yes. The software is small (cron, image render, LINE push). The real work is two field trips to Pua and earning one senior driver's trust.
**Biggest execution risk:** It is seasonal. The product matters for only about 4 months a year. If the field trip and stop verification slip past October, a whole season is lost, and there is no off-season to iterate in.

---
*Generated: 2026-12-04 | Industry: transportation_mobility | Sub-industry: mountain_fog_descent_brake_fade | Geography: thailand*
*APIs queried for real data: Open-Meteo Forecast API, Open-Meteo Elevation API, World Bank Indicators API (SH.STA.TRAF.P5), Open Exchange Rates (open.er-api.com)*
