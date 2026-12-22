# DIY 5" FPV drone — plan (2026-12-22)

## No-budget route (Skel has no €640; see bottom section "Zero-budget path")
## Zero-budget path
- €0 now: free browser FPV sims with keyboard — fpv0.com/simulator (tested OK: angle/acro, no account), webfpv.org (Betaflight 4.5), keymap.io PROPWASH, dronesim.coworkgamestudio.com/play. Free native demo: FPV Freerider on itch (full $5.99).
- €20-50 real: used micro FPV kit on LeBonCoin — Eachine E013/E010 + goggles bundle (new pack was €90 at studioSPORT), or a toy quad. Geev word search "drone" (Dec 2026, 35 km) = nothing.
- No €0 flying quad: a scavenged dead toy drone gives only brushed motors + props, not a flight controller.
- Order of savings if it becomes possible: used radio (~€30-40) → sim → used analog goggles → quad parts.


Prices: Drone-FPV-Racer / La Caméra Embarquée (France), 22 Dec 2026. He owns no soldering iron (inventory checked).

## Drone (~€285)
- Frame: TBS Source One V6 ~€35 (V5 €27.42 out of stock) — carbon 5", open-source, 3D-printed TPU parts exist
- FC+ESC stack: GEPRC Taker F405 BLS 60A V2 — €79.90
- Motors: iFlight XING-E Pro 2207 1800KV ×4 — €14.92/pc = €59.68 (alt: X-NOVA Lite Racing 2207 1800KV 4-pack €75)
- Props: HQProp 5" ×2 sets — ~€6
- Camera analog: Foxeer Razer / RunCam micro — ~€25
- VTX analog (SpeedyBee TX800 / AKK) — ~€30 (set to 25 mW in Betaflight; legal limit FR)
- Receiver: RadioMaster RP1 ELRS 2.4 — €19
- Battery: CNHL 1300 mAh 6S — €29.90 (2nd €29.90)

## Gear (~€355)
- Radio: RadioMaster Pocket ELRS — €77.90
- Goggles: analog 008DPro diversity DVR — €139.90 (800D €176.90; digital starts at BetaFPV VR04 HD €199 + Walksnail/DJI air unit)
- Charger: SkyRC B6AC Neo — €65.90 (B6 Neo+ DC €35.75 but needs DC PSU)
- Soldering iron + solder + flux (TS101/Pinecil) — ~€50  ← NOT owned, mandatory for a DIY build
- Tools: hex drivers, wire cutter — ~€20
- Optional: LiPo bag + smoke stopper ~€15

Total ≈ €640 (with 2nd battery + safety ~€685).

## Cheaper path to compare
- BNF GEPRC Vapor X5 Analog ~$237 vs DIY $250 parts (Oscar Liang) — BNF is cheaper but you learn nothing.
- Mini whoop (BetaFPV Air65, <250 g, A1) for indoor winter practice — ~€100, still needs radio + goggles.

## Staging (recommended)
1. Sim first: radio + FPV sim (Liftoff/Velocidrone ~€20 or free) — proves you like it before €500.
2. Order gear + practice soldering on a €3 practice board.
3. Order drone parts (DFR France 2-3 days, AliExpress 2-3 weeks), assemble in 3-4 evenings.
4. Betaflight config, first hover with props off check, first flight in a field with a spotter.

## France rules 2026 (catégorie ouverte)
- FPV goggles: spotter required, standing next to you, naked-eye visual contact, able to tell you to land. No qualification but must know the rules.
- >250 g homebuilt → A3: stay 150 m away from residential/commercial/industrial/recreational areas; no uninvolved people. Freestyle = private land with owner OK, club, or open countryside. His Colomiers street = not allowed.
- <250 g + <19 m/s homebuilt → A1 (can overfly people, never crowds).
- AlphaTango: operator registration (number on the drone) mandatory if ≥250 g OR carries a camera; free A1/A3 online exam.
- VTX 5.8 GHz: max 25 mW EIRP, channels within 5725–5875 MHz (Arcep). RC 2.4 GHz ELRS EU: 100 mW EIRP max.
- 120 m max altitude, daylight only, VLOS.

Sources: fpvbuilder.io/en/build-list/5-inch; oscarliang.com/cheapest-fpv-drone-build; prepa-drone.fr/actualites/reglementation-drone-fpv; drone-fpv-racer.com product pages.
