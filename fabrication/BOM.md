# Silkscreen — bills of materials

Two BOMs are maintained, both generated from the schematic netlist (189 references, Rev 1.04):

| BOM | Who it's for | File |
|---|---|---|
| **JLCPCB optimized (standard)** | anyone ordering assembled boards from JLCPCB — the cheapest *verified* parts at every position, checked against JLC's library | [`production/jlc_bom.csv`](../production/jlc_bom.csv) |
| **Hand-build (DigiKey-style)** | building one or a few boards yourself from easily found Western-distributor parts (GCT MEM2075 microSD, APEM switches, Hirose, TI, onsemi, ADI…) | [`BOM_handbuild_digikey.csv`](BOM_handbuild_digikey.csv) |

Population (all BOMs): **171 placed** (159 SMD + 12 through-hole), **10 DNP** (`TP3 TP4 TP5`, `R43 R45 R58 R66 R72 R74`,
`U13`), 8 bare-copper refs (`H1–H6`, `TP1`, `TP2`) = 189 references (Rev 1.02: 166 + 11 + 8 = 185). The DNP set is
flagged in both the schematic and the board, so the Fabrication Toolkit CPL agrees with the BOM. `U14` (Micro Crystal
RV-8263-C7) is the populated, optional RTC and `U13` (DS3231MZ+TRL) is the DNP alternate: fit one RTC or none. They answer
on different I²C addresses (`0x51` and `0x68`), so there is no bus conflict. `SW6`, the BOOT button, is fitted from
Rev 1.04 (HYP 1TS002A-1600-4300, `C255782`; it was DNP before, because USB-Serial-JTAG makes it unnecessary for normal
flashing). It is there for firmware that can turn USB-Serial-JTAG off; delete it from the BOM and the CPL to leave it off.

Never fit both parts of an exclusive pair: `R73`/`R74` (joins `3V3` to GND) and, for the two touch pin-order options,
`F4`/`R43`, `R66`/`R44`, `R45`/`R46` and `R52`/`R58`.

Regenerate the Toolkit set after any schematic/PCB change — it must contain the six cell-polarity detector parts
(`Q2 Q9 R79 R80 R81 R82`; `Q2` and `R82` act on the charger's `TS` pin since Rev 1.03). The schematic and PCB carry `MPN`, `Manufacturer` and
`LCSC` fields (written by `apply_part_fields.py` from [`part_fields.csv`](part_fields.csv), the source of truth for
part numbers), and the Toolkit's `production/bom.csv` is exported from them. Check `D2` and the new `SW11` in
JLC's placement preview: JLC's automatic matching can put a reverse-mount LED on `D2` if it matches by value.

## Part choices and why

Every part in the population is checked on JLC (library type, stock, price tiers) and LCSC (attributes), and
every Extended part is searched for Basic/Preferred and cheaper same-spec alternates.

**Loading fees (corrected 2026-12-09).** JLC's [assembly price page](https://jlcpcb.com/help/article/pcb-assembly-price)
(updated 2026-10-22) charges **Standard** PCBA, which the ESP32-S3 module needs, a **$1.53 loading fee for every
surface-mount part type, Basic and Preferred included**. Only Economic PCBA charges it ($3.07) for Extended types
alone. The rows below were worked out as if only Extended types paid: on a Standard order, swapping an Extended
part for a Basic or Preferred one saves no fee, and only a swap that adds or removes a part type changes it.

The table lists the cost swaps and the engineering choices (`CR1`, `L2`, `L1`, `R14`, `C9`) behind the current part
choices. Prices and stock change; check them before ordering.

| Ref(s) | Alternative | **Used** | Why |
|---|---|---|---|
| `J1` | GCT USB4085-GF-A `C7095263`, through-hole, $1.04 and 20 joints hand-soldered by the factory | **SHOU HAN TYPE-C 16PIN 2MD(073) `C2765186`**, SMD, 832k in stock, $0.075 @20 (prime/DigiKey part: GCT USB4105-GF-A, $0.80) | 12-pad hybrid land with pegs and plated shield slots, machine-placed: **−$1.60 / −$1.29 / −$1.12 per board at 5 / 30 / 150 boards**, and 20 fewer through-hole joints. Hroparts `C165948` fits the same land. [`docs/records/audit-2026-10-15/J1_USB_C_OPTIONS.md`](../docs/records/audit-2026-10-15/J1_USB_C_OPTIONS.md) |
| `U14` (default RTC) | DS3231MZ+TRL `C107410` (the former default, now `U13`), ±5 ppm, $2.90 @10 / $2.69 @30 | **Micro Crystal RV-8263-C7-32.768KHZ-20PPM-TA-QA `C5137460`**, Extended, **504 in stock** (2026-12-09), $1.29 @10 / $1.13 @30 | ±20 ppm against ±5 ppm, about 190 nA, I²C `0x51`. Both parts are Extended, so the fee count does not change: **−$3.22 / −$2.41 / −$1.81 / −$1.54 per board at 5 / 10 / 30 / 100 boards** (2026-11-05 prices). The firmware probes `0x68` first and falls back to `0x51`. Fit `U13` instead for the ±5 ppm clock |
| `U13` (DNP alternate) | DS3231MZ+ `C722467` cut tape, $3.60 @10, **324 in stock** | **DS3231MZ+TRL `C107410`**, $2.90 @10, 7.5k stock | identical ADI part on reel — **−$0.70 a part at 10** (−$0.55 at 30), removes a stock risk |
| `U11` | TP4056-42-ESOP8 `C16581`, JLC **Preferred** (no fee), $0.185 @1 | **TI BQ21040DBVR `C202311`**, Extended, 2.6k stock, $0.41 @1 / $0.34 @50 | a temperature input (`TH1`: charging only between about 0 and 41 °C at `TH1`), 30 min and 10 h timers, a 30 V input rating and a 6.6 V over-voltage stop, none of which the TP4056 had (HARDWARE.md §3.2). The charging block (`U11`, `TH1` `C13564` and, until 2026-11-12, `C38` `C107083` were three Extended types where the TP4056 paid no fee) cost **+$1.42 / +$0.82 / +$0.44 / +$0.27 per board at 5 / 10 / 30 / 100 boards**, fees included, at 2026-11-05 prices. `C38` has since moved to the Basic `C21120` and then (2026-12-09) to the board's own 0.1 µF, so the block costs less than that |
| `F3 F4 F5 F6` | Bourns MF-PSMF010X-2 `C116171`, 0805, the DigiKey-stocked sibling | **Bourns MF-FSMF010X-2 `C210355`**, Extended, 26k stock, $0.058 @1 / $0.048 @100 | 0.10 A hold, 0.30 A trip, 15 V, 0603: one Extended type for four fuses, **+$0.59 / +$0.41 / +$0.25 / +$0.19 per board at 5 / 10 / 30 / 100 boards** (with `R42` gone). The 0805 part has the same ratings but is not a drop-in for the 0603 land |
| `Q3 Q7 Q8` | AO3419 `C88053`, Extended, 5.1k stock | **AO3401A `C15127`**, **Basic**, 1.6M stock | the same price or less ($0.083 vs $0.095 @1); −30 V P-ch, 85 mΩ @ 2.5 V vs 140 mΩ, Vgs(th) ≈ −0.9 V — a drop-in improvement for these load switches; no Extended fee. The schematic Value on Q3/Q7/Q8 reads AO3401A (same SOT-23 pinout). `Q2` was on this line before Rev 1.03; it is a BSS138 N-FET now (the `Q5`/`Q6`/`Q9` line) |
| `D4 D5 D6` | B5819W `C64885` (MDD) | **B5819W SL `C8598`**, **Basic** | when chosen, `C64885` was Extended: +$0.03/board on the part, −$1.50/order in fees, cheaper below ~55 boards. On 2026-11-05 JLC lists `C64885` as **Preferred** ($0.0195 against $0.0262 @1, 609k stock), so that fee argument is gone and the swap now costs about $0.02/board more; `jlc_bom.csv` still uses `C8598`, a Basic part that never pays the Extended fee |
| `D3` | SMAJ26A `C1509531`, Extended | **SMAJ26A `C19077543`**, **Preferred** (no fee) | $0.036 vs $0.054, 57k stock, same 26 V/400 W spec |
| `F1` | Littelfuse 0805L100WR `C80270` | **Brightking SMD0805B100TFT `C269106`** | 1 A hold / 1.95 A trip / 6 V max — the same numbers — at $0.033 vs $0.138 |
| `F2` | Littelfuse 0805L075WR `C151146`, 1.7k stock, $0.146 @1 (used until 2026-11-12) | **Brightking SMD0805B075TF `C269105`**, 65k stock, $0.027 @1 | JLC lists the same 0.75 A hold / 1.5 A trip / 6 V / 40 A / 200 ms ratings, as with `F1`: **−$0.24 / −$0.18 / −$0.14 / −$0.10 per board at 5 / 10 / 30 / 100 boards** (2026-11-12 prices). Hand builds keep the Littelfuse part |
| `C38` | 0.22 µF: Samsung CL10B224KA8NNNC `C21120` (2026-11-12 to 12-09), before that the Extended Yageo CC0603KRX7R9BB224 `C107083` | **0.1 µF Yageo CC0603KRX7R9BB104 `C14663`**, Basic, the board's other 0.1 µF capacitors' part | an optional ESD capacitor on `TS` (0.22 µF is the datasheet's typical value); the 30 ms `TS` deglitch is inside `U11` and does not depend on it. One part type fewer |
| `C3`, `C10`, `C12` | 10 µF 10 V CL10A106KP8NNNC `C19702` (`C3`) and 4.7 µF 16 V CL10A475KO8NNNC `C19666` (`C10`, `C12`), until 2026-12-09 | **Samsung CL10A106MA8NRNC `C96446`**, 10 µF 25 V, Basic, `C2`'s part | two part types fewer. With the `C38` change: **−$0.90 / −$0.43 / −$0.11 / −$0.02 per board at 5 / 10 / 30 / 100 boards** (2026-12-09 prices). Neither `C10`'s nor `C12`'s rail is switched, so the larger values add no switch-on surge |
| `U12` | MDD 74LVC1G04GV `C53185133`, a clone, 2.9k stock, $0.072 @1 (used until 2026-11-12) | **TI SN74LVC1G04DBVR `C7827`**, 58.7k stock, $0.065 @1 | the genuine part, cheaper and better stocked: the same pinout and rotation, and JLC has a footprint for it. TI's supply-current limit is 10 µA (HARDWARE.md §16). **−$0.02 / −$0.01 / −$0.01 / −$0.01 per board** |
| `J6` | CJT A2541HWR-2x6P `C5333437` (used until 2026-12-09; 153 left in stock) | **Hong Cheng HC-PM254-8.5H-2x6PW `C22373932`**, 7.5k stock, $0.20 @1 / $0.16 @50, gold flash | the same holes, 8.5 mm deep and 5 mm thick body and overhang on both drawings: **−$0.15 / −$0.15 / −$0.15 / −$0.12 per board at 5 / 10 / 30 / 100 boards** (2026-12-09 prices) |
| `SW11` (reset) | `TS365ZJ` `C557598`, the right-angle through-hole switch of the other buttons (until Rev 1.04) | **ALPS `SKRTLAE010` `C110293`**, Extended, 51k stock, $0.14 @1 / $0.12 @50, surface-mount side push | not a cost swap: its plunger is about 0.9 mm closer to the board and passes over the power LED; see the `D2` row for the cost of both |
| `D2` | YONGYUTAI YLED1206R `C28310439`, 1206, Extended (until Rev 1.04) | **KENTO KT-0603R `C2286`**, **Basic**, red 0603, 0.6 mm | small enough to sit under the reset plunger; JLC's brightness rating is higher (300 against 175 mcd at 20 mA), and `R59` rises to 4.7 kΩ (`R6`'s part, so the 2 kΩ line goes). `SW11`, `D2` and `R59` together: **+$0.20 / +$0.26 / +$0.10 / +$0.12 per board at 5 / 10 / 30 / 100 boards** in parts and fees (2026-12-03 prices), less about $0.06 of assembly labor for the four through-hole joints that go |
| `CR2 CR3` | SD05C TECH PUBLIC `C907858`, 4k stock | **SD05C-01FTG DOWO `C5299440`**, 99k stock | $0.025 vs $0.035; on 3V3 and P+ (≤4.2 V) a 5.0 V standoff has real margin, and the higher capacitance (60 pF) is irrelevant on a rail |
| `CR1` (VBUS) | SD05C-class, **5.0 V** standoff, SOD-323 | **SMF6.5CA `C19077501`** (hongjiacheng, **Preferred** — no fee, 1.75 M stock, $0.029), **SOD-123FL** | a USB-C source may legally sit at 5.5 V; "05" parts specify leakage only at 5.0 V and clones break down from 6 V. TI's TSD05C is genuinely rated ±5.5 V, but anything sold under an "05" name at LCSC is a 5.0 V part — prime and clone disagree on exactly the spec that matters. **SMFxx is a standardized ladder where the name is the spec**: every SMF6.5CA, official (Littelfuse) or clone, is 6.5 V standoff, V_BR 7.22–7.98 V, ≤11.2 V clamp @ 17.9 A (10/1000 µs), 200 W, bidirectional. 1 V of real margin over 5.5 V, clamp as low as TSD05C's, 40 JLC listings / 2.9 M pcs. **CR1's footprint is `Diode_SMD:D_SMF`** (4.2 × 2.2 mm courtyard) |
| `C9 C11 C13–C17` | Samsung CL21A475KBQNNNE `C98192` (1 µF `C28323` for `C9`) | **Samwha CS2012X5R475K500NRE `C513770`** | 4.7 µF **50 V** X5R 0805 from a reputable maker, $0.045 vs $0.077, 209k stock; `C9` is on this line too (see "C9: 4.7 µF" below) |
| `L2` | **4.7 µH** TDK VLS252010HBU-4R7M `C413592`, 1.0k stock | **10 µH TDK VLS252012HBX-100M-1 `C88532`**, 20.7k stock, $0.068 | see "L2: 10 µH" below. The schematic reads 10u / VLS252012HBX-100M-1. If L2 must be 4.7 µH, use HBX-4R7M-1 `C88528` (cheaper than HBU at every tier, 208 vs 274 mΩ, 2× the stock) |
| `L1` | 22 µH TDK VLS3012HBX-220M `C350879`, $0.208 @5 | **47 µH Sunltech SLW5040S470MST `C206267`**, Extended, 3.1k stock (2026-11-05), $0.045 @1 | 47 µH matches the SSD1677 reference design (47 µH / 2.2 Ω); 5 × 5 × 4 mm shielded, footprint `Inductor_SMD:L_APV_ANR5040`. Prime/DigiKey part: Laird TYS5040470M-10 (same case, also shielded). Both Extended, so no fee difference; ≈ −$0.16/board |
| `R14` | 3 Ω, JLC `C22356394` (HKR RCA033RFLF), $0.0016 | **2.2 Ω: prime Yageo RC0603FR-072R2L; JLC code `C22939`** (UNI-ROYAL 0603WAF220KT5E, **Basic**, $0.0023). The Yageo part's own code `C112307` has too little JLC stock and is not used | matches the SSD1677 reference sense resistor with `L1` at 47 µH; Basic, so no Extended fee |

Evaluated and **not** taken: 74LVC1G04 clones (saves $0.02/board); a second, cheaper TPD4E1U06 type for the non-USB
positions (saves $0.16/board but adds a part type — only pays above ~10 boards); 2N7002 for the BSS138
positions (Basic, but its Vgs(th) can reach 2.5 V and Q9's detector must turn on at a 2.4 V cell); a 6.3 V 0603
22 µF Basic cap (wrong footprint, and `C4` sits on 5 V). `C4 C6 C32` use the Samsung
Basic part `C45783` (CL21A226MAQNNNE, $0.12, 1.7 M in stock) rather than the CCTC clone `C20416420` ($0.034 but
Extended, and down to 396 pcs). On a Standard order the loading fee is the same for both, so the clone would save
about $0.085 a cap; the Basic part is used for its stock. `R15` (GDR pull-down) is 1 M to match Good Display's
reference circuit (datasheet §8.2, R1 = 1 M); it is in the existing 1 M group.

**Parts with thin JLC stock** (JLC counts on 2026-12-09): TPS923610DRLR `C52919131` (**64**: order promptly or
consign) and RV-8263-C7 `C5137460` (**504**). Every other code on the board had
at least 1,900; the next lowest were `F1` `C269106` (1,952), `L1` `C206267` (2,604), `D8` `C42370512` (2,814) and the
five TPD4E1U06 `C19829453` (3,184). Check all of them against the batch size. If the RV-8263-C7 runs short, the
DS3231MZ+TRL `C107410` fits `U13`.

**BOM audit of 2026-11-12; its three swaps were applied the same day** ([docs/records/audit-2026-11-12/BOM_AUDIT.md](../docs/records/audit-2026-11-12/BOM_AUDIT.md);
[REV_1_03_STATUS.md §20.3](../docs/REV_1_03_STATUS.md#203-to-do-agreed-and-done-2026-11-12) records the steps and checks).
All three are same-footprint, and none needs a rotation change:

- `C38` → Samsung CL10B224KA8NNNC `C21120` (Basic: one Extended type fewer). Replaced on 2026-12-09 by the 0.1 µF
  `C14663`.
- `F2` → Brightking SMD0805B075TF `C269105` (the same listed ratings; 65k in stock against 1.7k).
- `U12` → TI SN74LVC1G04DBVR `C7827` (the genuine part, 58.7k in stock; JLC has a footprint for it).

Together they take $0.56 / $0.35 / $0.20 / $0.12 off each board at 5 / 10 / 30 / 100 boards. The audit also checks every
diode's orientation against its JLC part (all correct then; Rev 1.04's `D2` is a different part, checked the same way on
2026-12-03, and needs no `FT Rotation Offset`) and lists the stock on
2026-11-12: `U10` had 77, and its documented fallback TPS923611 only 46.

**If TPS923610 is out of stock:** JLC had 64 on 2026-12-09 and says restocking is unpredictable; the fallback below,
TPS923611 (`C52919130`), had only 6 that day. For a frontlight build: (1) pre-order it through JLC
Parts Manager (any account; lead time only), or (2) fit **TPS923611DRLR for U10 *and* SMAJ33A for D3**
together. The TPS923611 has the same DRL footprint and pinout but a ~30 V output ceiling, above the
SMAJ26A's 28.9 V breakdown. Prefer (1): the higher ceiling also lets a charged `C9` push a larger pulse into `FB` when
one light string is open (HARDWARE.md §13.1). Full steps are in the README under *If the frontlight driver is out of stock*.
TPS923612 is WSON (DRV) only and doesn't fit.

### L2: 10 µH

The TPS923610 is a peak-current-mode, internally compensated boost that runs **forced-continuous at 1.1 MHz at
every load** (datasheet §7.3.4/§7.4.1). Its ripple current therefore does not shrink when the LEDs are dimmed,
and TI sizes L to keep that ripple small: **every** 1.1 MHz characterization in the datasheet — efficiency vs
dimming, FB accuracy from 0.1–100 %, dimming transient, start-up — is taken with **10 µH and 1 µF** (this board's
`C9` is 4.7 µF — see "C9: 4.7 µF" below for why a 1 µF part's *effective* value at operating bias runs
below TI's minimum, and why 4.7 µF is inside TI's own recommended COUT range). 4.7 µH is not prohibited, but it
is outside what TI characterized, and it doubles the inductor slopes that the fixed internal slope
compensation has to cover at this board's 75–80 % duty.

Loss model at 3.7 V in / 15 V out, using **TDK's measured Rac(f)** for each part (harmonics to 7.7 MHz), TI's
typical FET resistances, and the same fixed switching loss for all options:

| | ripple p-p | core/AC | copper | FET | battery draw @ 13.3 mA / 6.6 / 3.0 / 1.3 mA LED |
|---|--:|--:|--:|--:|---|
| 4.7 µH HBX-4R7M-1 | 0.60 A | 21 mW | 7 mW | 12 mW | 68.9 / 40.9 / 25.9 / 18.9 mA |
| 4.7 µH HBU-4R7M | 0.54 A | 20 mW | 8 mW | 10 mW | 68.1 / 40.1 / 25.1 / 18.1 mA |
| **10 µH VLS252012HBX-100M-1** | 0.27 A | 9 mW | 4 mW | 3 mW | **62.4 / 34.3 / 19.3 / 12.3 mA** |
| 10 µH VLS252010HBU-100M (1.0 mm) | 0.26 A | 8 mW | 5 mW | 3 mW | 62.3 / 34.1 / 19.1 / 12.0 mA |
| 10 µH VLS252012CX-100M-1 (ferrite) | 0.30 A | 27 mW | 5 mW | 4 mW | no gain — Rac 3.5 Ω @ 1.1 MHz, hard saturation; rejected |

The saving is a nearly constant **≈6–7 mA of battery current whenever the frontlight is on** — about 10 % at
full brightness and 25–35 % at reading-in-the-dark levels. Absolute numbers carry model uncertainty (small-signal
Rac, assumed LED V_f); the *difference* between inductors is the robust part. Dimming is analog and DC in both
cases, so neither value flickers; 10 µH additionally lowers 1.1 MHz output ripple by about a third and puts the
loop on TI's characterized operating point at the 1–2 mV FB levels of deep dimming.

Part choice: `C88532` has the same measured Rac as the 1.0 mm HBU-100M (`C2042741`, $0.11, 1.6k stock) with lower
DCR (450 vs 580 mΩ), 13× the stock and 40 % lower price; its guaranteed Isat (1.0 A, 1.3 A typ, soft
saturation) clears the 0.8 A soft-start limit and the ≈0.2 A running peak. Its rated current is the lower of
Isat and the 40 K temperature-rise current: 0.85 A (1.0 A typ). It is 1.2 mm tall — lower than the
0805 capacitor (`C9`) beside it. Same 2.5 × 2.0 mm land.

**Bench check on an existing board (5 minutes):** swap L2, run from 3.7 V, and compare supply current at 100 %,
25 % and 10 % ADIM duty against the table. Also confirm clean start-up and a steady `LED_SW` at 1 % duty.

**`J1`'s footprint change is in the files:** the 12-pad SMD USB-C receptacles (Shou Han `C2765186`, about $0.06–0.08;
Korean Hroparts `TYPE-C-31-M-12` `C165948`, about $0.13–0.19; LCSC prices, 2026-10-20) cost a fraction of the $1.04
through-hole GCT and are machine-placed instead of hand-soldered by the factory (about $0.33/board of through-hole
labor for 20 joints); see `docs/records/audit-2026-10-15/J1_USB_C_OPTIONS.md`. (An earlier version of this note named HDGC
1.0-B-16P `C2915479` as a $0.10 THT USB-C; that part is a 1 mm FFC connector, not a USB-C receptacle.)

### C9: 4.7 µF

TI's TPS923610 datasheet recommends **1–4.7 µF** for the boost output cap, trading ripple against loop
stability, and characterizes the reference design at 1 µF nominal. The catch is DC-bias derating: a
1 µF/50 V/0805/X7R part (Samsung `CL21B105KBFNNNE`, `C28323`)
typically loses 25–40 % of its capacitance at the ~15–24 V the LED rail actually runs at, putting
its *effective* value around 0.6–0.8 µF — below TI's own stated minimum, not just below their "typical"
window.

`C9` is **4.7 µF/50 V/0805**, inside TI's approved range. Samwha
`CS2012X5R475K500NRE` `C513770` is the LCSC part — the same part used for `C11`/`C13`–`C17`,
so it adds no line item. DigiKey-findable prime part: TDK
`CGA4J1X7R1H475K125AC` (X7R, derates less than X5R at this case size/voltage).

This does **not** cause dimming flicker: TPS923610 only dimms by chopping its internal reference, which
is low-pass filtered *before* the current-control loop (§7.3.8), so there's no PWM-edge current transient at
the LED string for a bigger `C9` to smear. It **does** slow the `C9` re-slew in the color blend
described in `docs/HARDWARE.md` §7 (same physical capacitor, different role) — an order-of-magnitude
estimate is ~75 µs with 1 µF and ~350 µs with 4.7 µF, almost certainly imperceptible for a CCT blend but unvalidated either way; see
[DESIGN_REVIEW.md](../DESIGN_REVIEW.md) §8 for the full reasoning.

## Cost

JLC part prices at each order size (≈3 % + 4 pcs attrition on SMD parts, as JLC applies), plus Standard PCBA's
loading fee, $1.53 for every surface-mount part type.

| Per board, parts + fees (Rev 1.04) | 5 boards | 10 | 30 | 100 |
|---|--:|--:|--:|--:|
| a brand-conservative BOM (62 surface-mount types) | $42.92 | $28.24 | $17.24 | $12.27 |
| **`jlc_bom.csv` (64 surface-mount types)** | **$41.57** | **$26.94** | **$15.98** | **$11.22** |

*`SW6` (2026-12-15): the BOOT button is fitted, the HYP 1TS002A-1600-4300 `C255782`. JLC sells it at $0.0397 each up to 199 pieces (the next break, $0.0309, starts at 200), and through-hole parts are bought exactly and pay no loading fee, as the other through-hole parts here are costed, so both rows are $0.04 a board above what they were ($42.88 / $28.20 / $17.20 / $12.23 and $41.53 / $26.90 / $15.94 / $11.18). Both rise by the same amount because the APEM `MJTP1243` has no JLC stock, so the brand-conservative BOM would buy the same part. The surface-mount type counts are unchanged. The part's two joints are soldered by the factory and cost about $0.03 a board more (the root README's $0.85 for 52 joints works out to $0.0164 a joint); that is not in this table. The notes below describe the figures without `SW6`.*

*`C3`, `C10`, `C12`, `C38` (2026-12-09): three part types fewer took $0.91 / $0.43 / $0.12 / $0.03 a board off the first row and $0.90 / $0.43 / $0.11 / $0.02 off the second, so the notes below describe figures that much higher. The brand-conservative row no longer keeps a separate Yageo `C38`.*

*`J6` (2026-12-09): both rows are $0.15 / $0.15 / $0.15 / $0.12 a board below the figures the next two notes describe, since `J6` moved to the cheaper `C22373932`.*

*Corrected 2026-12-09. The earlier table charged a $1.50 fee for Extended types only (31 types in the first row,
28 in the second), which is how Economic PCBA bills, not Standard. Each figure above is the earlier one with that
fee replaced by $1.53 for every surface-mount type; the part prices are unchanged. The earlier figures were
$33.35 / $23.48 / $15.70 / $11.85 and $30.48 / $21.43 / $14.18 / $10.71; the two notes below say how they were made.*

*Rev 1.04 (2026-12-03): each earlier figure is the Rev 1.03 figure plus the change from Rev 1.04's `SW11`, `D2` and `R59` at JLC prices read that day (+$0.20 / +$0.26 / +$0.10 / +$0.12 a board; the Extended count is unchanged, since the Extended 1206 LED goes and the Extended reset switch comes). The rest of this note describes the Rev 1.03 figures (30.28 / 21.17 / 14.08 / 10.59 for `jlc_bom.csv`).*

*Re-run 2026-11-05 on the current `jlc_bom.csv` (170 placed references, 70 part numbers) with JLC's library prices fetched that day, so the clock is the Micro Crystal `U14` ($1.29 / $1.13 a piece at 10 / 30 boards), the charger is the BQ21040 and `J1` is the SMD Shou Han `C2765186` ($0.15 / $0.11 / $0.09 / $0.08 a board at 5 / 10 / 30 / 100 boards). Every SMD line is bought with 3 % + 4 pieces of spares, through-hole parts exactly; Extended parts pay $1.50 per type, Basic and Preferred (`C19077501`, `C19077543`, `C22810`, `C7420339`) pay nothing. The brand-conservative row is the same BOM with the swaps in the table above put back (`J1`, `Q3 Q7 Q8`, `D3`–`D6`, `F1`, `F2`, `CR1`–`CR3`, `C9`, `C11`, `C13`–`C17`, `C38`, `L1`, `L2`; `CR1` costed as the SD05C `C907858`, and `D4`–`D6` as `C64885`, which JLC now lists as Preferred and which therefore adds no Extended type); `U12` is TI's part in both rows. Adjusted on 2026-11-12 for that day's three swaps (`C38` → Samsung `C21120`, Basic; `F2` → Brightking `C269105`; `U12` → TI `C7827`): each row is its 2026-11-05 figure less those lines' saving at 2026-11-12 prices, $0.56 / $0.35 / $0.20 / $0.12 a board at a $1.50 fee and $0.86 / $0.50 / $0.25 / $0.14 at $3.00. The brand-conservative row keeps the Yageo `C38` and the Littelfuse `F2`, so it only gains TI's cheaper `U12`, about a cent. These are estimates: JLC may buy a different number of spares, and prices and stock move. A real quote for five boards with two assembled was $223.95 before shipping (see the root README).*

**Rev 1.03 against the Rev 1.02 table** (2026-10-23: $32.48 / $23.03 / $15.58 / $11.94, 25 Extended types, 166 references): the Extended count rises by four, to 29. New: the BQ21040, the NTC, the PTC and the 0.22 µF `C38`. The TP4056 was Preferred and paid no fee, and the RTC swap trades one Extended type for another. Priced on the same day, the charger block (`U11`, `TH1`, `C38`, `R71` out) adds $1.42 / $0.82 / $0.44 / $0.27 a board at 5 / 10 / 30 / 100 boards, the four fuses add $0.59 / $0.41 / $0.25 / $0.19, the sense pair and `C34` net about nothing, and the RTC swap takes off $3.22 / $2.41 / $1.81 / $1.54. Fitting `U13` (DS3231MZ+TRL) instead of `U14` gives $34.06 / $23.93 / $16.09 / $12.26 a board; no RTC at all gives $27.97 / $19.44 / $12.91 / $9.67. Part-price drift since 10-23 is $0.15–$0.43 of the difference: the Rev 1.02 files priced today come to $32.05 / $22.70 / $15.40 / $11.79. All of these figures predate the 2026-11-12 swaps, which take $0.56 / $0.35 / $0.20 / $0.12 off each: `C38` became a Basic part (28 Extended types), and `F2` and `U12` moved to cheaper, better-stocked codes.

Where the money goes at 30 boards (optimized, $15.98/board): ESP32-S3-WROOM-1-N16R8 $4.89 · RV-8263-C7 $1.32 ·
TPS923610 $0.63 · three Samsung 22 µF `C45783` $0.59 · BQ21040 $0.48 · nine TS365ZJ switches $0.47 · TPS2116 $0.29 ·
Hirose FH34SRJ-24S $0.29 · SKRTLAE010 $0.17 · USB-C receptacle $0.09 · fees $3.26 · everything else ≈ $3.5. Consigning the module and the RTC removes $6.31 (the two lines and their fees).

**PCB + assembly** is not in those files: a 30-board order came to about $624 total against about $338 of parts, so
about **$9.5/board** went on PCB, SMT, hand-soldered THT, setup and the loading fees together at that quantity. At 5
boards the loading fees alone are about $20 a board. That quote predates the SMD `J1`, which takes about $0.33 of factory hand-soldering (20 joints) out of each board, Rev 1.03's four extra placements, Rev 1.04's surface-mount reset switch (four fewer through-hole joints) and its fitted boot button `SW6` (two more); it has not been re-quoted. All-in at 30 boards ≈ **$22/board** (about $12.7 of parts at the prices above, plus that $9.5).

**Hand-build** (one board, DigiKey-style parts): the Rev 1.02 budget was ≈ **$66 in parts** at live DigiKey single-piece prices, mostly on two lines (the DS3231MZ+ at $13.85 and the ten MJTP1117 switches at $6.13). **Rev 1.03 and 1.04 have not been re-priced on DigiKey**: DigiKey blocked automated lookups on 2026-11-05. The CSV's reference prices now sum to $44.49 ($44.37 before `SW6` was fitted, $44.34 for Rev 1.03), down from $56.64. The DS3231MZ+ line (`U13`, now the DNP alternate) is out and the RV-8263-C7 (`U14`, $1.58 at LCSC) is in; the new lines (BQ21040DBVR, `TH1`, `F3`–`F6`, `R85`/`R86`, `C38`, and Rev 1.04's `SW11`) are priced from LCSC, so DigiKey's prices for them will be higher. Taking the same $12.30 off the Rev 1.02 budget gives about **$54 in parts plus DigiKey's premium on those new lines** — before the
PCB (≈$5–10 each at qty 5) and your time. DW01A is LCSC-only and cheap enough to order alongside (`U11`, the BQ21040DBVR, is now a TI catalogue part; the CSV links a DigiKey search for it and for each new line);
**`Q1` FS8205A is DigiKey-findable**: Fortune Semiconductor's own "FS8205A" is
TSSOP-8 only (every datasheet revision, 2009–2016; their SOT-23-6 dual-FET part is "FS8205," no A), but
**EVVOSEMI's SOT-23-6 "FS8205A" (DigiKey PN `26220994`) is a real part**, pin-compatible with this footprint —
use that as the hand-build source. TECH PUBLIC's SOT-23-6 FS8205A
(LCSC `C2830320`) is the JLC-build source. Everything else is a stock DigiKey/Mouser line, except possibly the fuses `F3`–`F6` (DigiKey stock of the 0603 MF-FSMF010X-2 is unconfirmed). Roughly four
times the JLC per-board parts cost at 30 boards (about $13), which is the expected premium for building singles.

## Other cost and sourcing choices

Three further choices are in the BOM for cost, against a brand-conservative alternative: the TS365ZJ switches (about −$1.05/board for nine), the TF PUSH microSD socket (−$1.23/board) and the SD05C TVS parts on `CR2`/`CR3` (−$0.35/board).

- **`D2`:** the KENTO KT-0603R (`C2286`, Basic) is a standard top-emitting red 0603, 0.6 mm tall. Avoid `C2827254`, a *reverse-mount* LED that needs a board cutout. Rev 1.03 used the 1206 YLED1206R (`C28310439`).
- **`R37`:** no Basic 15 Ω 0603 exists, but the 15 Ω UNI-ROYAL is *Preferred* (no fee), so `R37` costs nothing extra. The Basic 2.2 Ω 0603 is `C22939` (UNI-ROYAL 0603WAF220KT5E, ±1 %, ±400 ppm/°C), used for `R14`.

## Placed parts (optimized BOM)

### ICs

| Qty | Refs | Value | JLC/LCSC | MPN / manufacturer | Notes |
|--:|---|---|---|---|---|
| 1 | U4 | ESP32-S3-WROOM-1 | `C2913202` | Espressif ESP32-S3-WROOM-1-N16R8 | 16 MB flash / 8 MB octal PSRAM — must be an R8 part |
| 1 | U3 | TLV75533PDBV | `C404027` | TI TLV75533PDBVR | 3.3 V LDO, 500 mA |
| 1 | U2 | TPS2116DRL | `C3235557` | TI TPS2116DRLR | power-path mux |
| 1 | U11 | BQ21040DBVR | `C202311` | TI BQ21040DBVR (SOT-23-6, JLC Extended) | Li-ion charger with a 10 kΩ NTC input (`TS`, sensor `TH1`) and 30 min / 10 h timers; R6 = 4.7 kΩ ≈ 115 mA |
| 1 | U5 | DW01A | `C351410` | PUOLOP DW01A | cell protection controller |
| 1 | U10 | TPS923610DRLR | `C52919131` | TI TPS923610DRLR | frontlight boost driver — **low JLC stock** |
| 1 | U12 | 74LVC1G04 | `C7827` | TI SN74LVC1G04DBVR | inverter (warm/cool select); TI's own part since 2026-11-12 (the MDD clone `C53185133` before) |
| 1 | U14 | RV-8263-C7 | `C5137460` | Micro Crystal RV-8263-C7-32.768KHZ-20PPM-TA-QA (JLC Extended) | RTC, ±20 ppm, I²C `0x51`, powered from 3V3; optional; **thin JLC stock**; needs the `FT Rotation Offset` field |
| 5 | U1 U6 U7 U8 U9 | TPD4E1U06DBVR | `C19829453` | TECH PUBLIC TPD4E1U06DBVR | ESD arrays: SD (U1, U9), USB (U6), touch (U7), expansion (U8) |

### Transistors

| Qty | Refs | Value | JLC/LCSC | MPN / manufacturer | Notes |
|--:|---|---|---|---|---|
| 3 | Q3 Q7 Q8 | AO3401A | `C15127` | AOS AO3401A P-ch (Basic) | Q3/Q8 battery series, Q7 SD power switch |
| 4 | Q2 Q5 Q6 Q9 | BSS138 | `C7420339` | hongjiacheng BSS138 N-ch (Preferred) | Q2 charge-enable gate (drain on the charger's `TS` pin, held low until Q9 sees a correctly oriented cell), Q5/Q6 frontlight string select, Q9 cell-polarity detector (source → B−) |
| 1 | Q4 | IRLML6346TRPBF | `C67276` | Infineon IRLML6346TRPBF N-ch | EPD charge-pump switch — genuine Infineon, do not accept a clone |
| 1 | Q1 | FS8205A | `C2830320` | TECH PUBLIC FS8205A | dual N-FET, cell protection |

### Diodes / TVS

| Qty | Refs | Value | JLC/LCSC | MPN / manufacturer | Notes |
|--:|---|---|---|---|---|
| 3 | D4 D5 D6 | B5819W | `C8598` | Jiangsu Changjing B5819W SL, 40 V Schottky (Basic) | EPD charge-pump rectifiers |
| 1 | D2 | LED | `C2286` | Hubei KENTO KT-0603R red, 0603 (Basic) | USB-present indicator, top-emitting, 0.6 mm tall under the reset plunger; pad 1 = cathode |
| 1 | D3 | SMAJ26A | `C19077543` | hongjiacheng SMAJ26A (Preferred) | TVS on LED_SW |
| 1 | D8 | PESD2IVN-UX | `C42370512` | TECH PUBLIC PESD2IVN-UX | ESD on the LED returns |
| 1 | CR1 | **SMF6.5CA** | `C19077501` | hongjiacheng SMF6.5CA (Preferred); prime part Littelfuse SMF6.5CA | VBUS TVS ahead of F1, **SOD-123FL**, bidirectional: 6.5 V standoff, V_BR 7.22–7.98 V, ≤11.2 V @ 17.9 A. Schematic and PCB carry SMF6.5CA in `Diode_SMD:D_SMF` (the symbol is the TSD05CDYFR library symbol, which is why ERC reports a footprint-filter warning) |
| 2 | CR2 CR3 | TSD05CDYFR | `C5299440` | DOWO SD05C-01FTG | 5.0 V-standoff bidirectional TVS on `J6`'s 3V3 pin (`J6_3V3`, behind `F5`) and fused battery pin (behind `F2`), ≤4.2 V — adequate margin on these rails |

### Connectors

| Qty | Refs | Value | JLC/LCSC | MPN / manufacturer | Notes |
|--:|---|---|---|---|---|
| 1 | J1 | USB_C_Receptacle | `C2765186` | SHOU HAN TYPE-C 16PIN 2MD(073), 12-pad SMD with pegs and plated shield slots; prime part GCT USB4105-GF-A (same land); alternate Hroparts TYPE-C-31-M-12 `C165948` | check its position and rotation in the placement preview |
| 1 | J2 | FH34SRJ-24S-0.5SH_50_ | `C324726` | Hirose FH34SRJ-24S-0.5SH(50) | 24-pin e-paper FPC |
| 2 | J3 J4 | FH34SRJ-6S-0.5SH_50_ | `C224194` | Hirose FH34SRJ-6S-0.5SH(50) | frontlight (J3), touch (J4) |
| 1 | J5 | Conn_01x02 | `C48579993` | CJT A2001WR-2P (JST PH 2-pin right-angle equivalent) | battery; pin 1 = B−, pin 2 = B+ |
| 1 | J6 | PPPC062LJBN-RC | `C22373932` | Hong Cheng HC-PM254-8.5H-2x6PW | 2×6 expansion header |
| 1 | J7 | Micro_SD_Card | `C393941` | SHOU HAN TF PUSH | push-push microSD; slotted dual-source land also fits GCT MEM2075 |

### Switches

| Qty | Refs | Value | JLC/LCSC | MPN / manufacturer | Notes |
|--:|---|---|---|---|---|
| 9 | SW1 SW2 SW3 SW4 SW5 SW7 SW8 SW9 SW10 | SW_Push | `C557598` | SHOU HAN TS365ZJ right-angle THT tactile | MJTP1117 land. `SW1`–`SW5`, `SW8` and `SW9` use the `MJTP1117_FG` footprint (the frame leg beside the GND pad is tied to GND), `SW7` and `SW10` the plain `MJTP1117`, so the Toolkit's `bom.csv` has two lines (×7 and ×2) with this one code |
| 1 | SW11 | SW_Push | `C110293` | ALPS `SKRTLAE010` (4.5 × 3.55 mm SMD side push, JLC Extended) | reset; project footprint `alps_skrt:…SKRTLAE010_FG`; check it in the placement preview |
| 1 | SW6 | SW_Push | `C255782` | HYP 1TS002A-1600-4300 (6 × 3.5 × 4.3 mm vertical 2-pin THT, 6.5 mm pitch; JLC Extended, hand-soldered, 3,010 in stock on 2026-12-15); the schematic's MPN stays the APEM MJTP1243 (DigiKey-findable), which JLC lists with no stock | BOOT button, fitted from Rev 1.04 (DNP before); different land, TS365ZJ does not fit. Both makers' drawings give the same body and pitch (the HYP cap is white). Its legs stand about 1.9 mm proud of the front; the case midplates have a hole for each |

### Inductors / fuses

| Qty | Refs | Value | JLC/LCSC | MPN / manufacturer | Notes |
|--:|---|---|---|---|---|
| 1 | L1 | **47u** | `C206267` | **Sunltech SLW5040S470MST** | EPD charge-pump inductor, **5 × 5 × 4 mm shielded**; 47 µH matches the SSD1677 reference design; prime/DigiKey part is **Laird TYS5040470M-10**, same case size, also shielded. KiCad footprint `Inductor_SMD:L_APV_ANR5040` (pad gap checked against Bourns' published land pattern for this case class); see `DESIGN_REVIEW.md` §7 and §12 |
| 1 | L2 | **10u** | `C88532` | TDK VLS252012HBX-100M-1 | frontlight boost inductor, 2.5 × 2.0 × 1.2 mm (schematic reads 10u / VLS252012HBX-100M-1; 1.0 mm alternative VLS252010HBU-100M `C2042741`) |
| 1 | F1 | 0805L100WR | `C269106` | Brightking SMD0805B100TFT | 1 A hold / 1.95 A trip / 6 V PTC (≈0.65 A hold at 60 °C) |
| 1 | F2 | 0805L075WR | `C269105` | Brightking SMD0805B075TF | 0.75 A hold / 1.5 A trip / 6 V PTC in series with `J6` pin 12 (raw battery on the expansion header); the same listed ratings as the Littelfuse 0805L075WR (`C151146` until 2026-11-12), which hand builds use |
| 4 | F3 F4 F5 F6 | MF-FSMF010X-2 | `C210355` | Bourns MF-FSMF010X-2 (JLC Extended) | 0.10 A hold / 0.30 A trip / 15 V 0603 PTC: `F3` on the frontlight boost's input (`/LED_VIN`), `F4` on the touch supply (replaces `R42`), `F5` in series with `J6` pin 7 (`J6_3V3`; 20 mA budget, heavier loads go on pin 12), `F6` on the e-paper boost and the panel's logic supply (`EINK_3V3`). The DigiKey-stocked sibling MF-PSMF010X-2 (`C116171`) is 0805, so not a drop-in |

### Resistors (0603, 1 %, except R27 which is 0805 and R85/R86 which are 1206; all Basic except R37, which is Preferred, and the NTC `TH1`, which is Extended)

| Qty | Refs | Value | JLC/LCSC |
|--:|---|---|---|
| 4 | R44 R46 R52 R73 | 0 | `C21189` |
| 1 | R27 | 0 (**0805**) | **`C17477`** — UNI-ROYAL 0805W8F0000T5E, Basic, $0.0045; prime part Yageo RC0805JR-070RL. Battery-path jumper, carries the full load current |
| 2 | R85 R86 | **0.1** (**1206**) | **`C25334`** — UNI-ROYAL 1206W4F100LT5E, ±1 %, 0.25 W, Basic, $0.0081; prime part Yageo RL1206FR-070R1L. In parallel (50 mΩ, about 62 mΩ with the copper) from `Q1` pin 3 to GND: the DW01A's current sense, trip window 0.83–1.68 A |
| 1 | R84 | **1** | **`C22936`** — UNI-ROYAL 0603WAF100KT5E, Basic, $0.0026; prime part Yageo RC0603FR-071RL. In series with `C2`'s ground leg as a USB hot-plug damper; no DC current flows in it. Used instead of the hot-plug study's first pick, 0.51 Ω 0402 `C728429` (Extended), to avoid 0402 parts and a new Extended type; 1 Ω damps slightly less |
| 5 | R60 R61 R63 R64 R83 | 100 | `C22775` — `R83` is the DW01A VCC filter resistor |
| 2 | R16 R78 | 1k | `C21190` |
| 1 | R14 | **2.2** | **`C22939`** — UNI-ROYAL 0603WAF220KT5E, Basic, $0.0023. The Yageo RC0603FR-072R2L's own code `C112307` is not used: it has too little JLC stock |
| 2 | R47 R48 | 2.2k | `C4190` |
| 2 | R6 R59 | 4.7k | `C23162` — `R6` sets the BQ21040's charge current, I = 540 / `R6`: 105–125 mA, about 5 h for 500 mAh; `R59` is the power LED's series resistor (2 kΩ before Rev 1.04) |
| 2 | R2 R3 | 5.1k | `C23186` |
| 1 | R18 | 5.6k | `C23189` |
| 12 | R4 R5 R7 R8 R9 R13 R28 R53 R54 R55 R56 R62 | 10k | `C25804` |
| 1 | R11 | 12k | `C22790` |
| 1 | R37 | 15 | `C22810` |
| 1 | R19 | 20k | `C4184` |
| 15 | R21 R22 R23 R24 R25 R26 R29 R30 R31 R32 R33 R34 R65 R68 R69 | 33 | `C23140` |
| 1 | R35 | 33k | `C4216` |
| 1 | R20 | 56k | `C23206` |
| 1 | R36 | 68k | `C23231` |
| 6 | R40 R51 R75 R76 R77 R81 | 100k | `C25803` — `R81` is the `Q2` gate pull-up from `USB_VBUS` (100k since Rev 1.02) |
| 1 | R41 | 120k | `C25808` |
| 1 | R82 | **200k** | **`C25811`** — the charger's `TS` pull-down: an open or missing `TH1` then reads as cold, so nothing charges; Basic. This line was `R71`, the `USB_STAT` ladder's `STDBY` resistor, before Rev 1.03 |
| 1 | R38 | 300k | `C23024` |
| 1 | R67 | **510k** | **`C23192`** — `USB_STAT` ladder; Basic |
| 8 | R10 R12 R15 R39 R49 R50 R70 R79 | 1M | `C22935` — `R79` is the detector's top divider resistor (1M since Rev 1.02) |
| 1 | R17 | **2M** | **`C22976`** — `USB_STAT` ladder; Basic |
| 2 | R57 R80 | **10M** | **`C7250`** — `R57` is the `Q3` gate bleed (10M cuts ≈3.3 µA of permanent battery drain compared with 1M); `R80` is the detector's bottom divider resistor (10M since Rev 1.02, ≈3.0 µA less); Basic |
| 1 | TH1 | **10k NTC** (0603) | **`C13564`** — Murata NCP18XH103F03RB, 10 kΩ ±1 %, B25/50 3380 K, **Extended**, $0.051. The charger's temperature sensor on `TS`; `C38` (0.1 µF) is its ESD capacitor |

### Capacitors

| Qty | Refs | Value | Pkg | JLC/LCSC | MPN |
|--:|---|---|---|---|---|
| 3 | C27 C28 C29 | 2.2n | 0603 | `C1604` | FH 0603B222K500NT 50 V X7R (Basic) |
| 9 | C7 C23 C24 C30 C31 C33 C34 C36 C38 | 0.1u | 0603 | `C14663` | Yageo CC0603KRX7R9BB104 50 V X7R (Basic). `C34` is the DW01A `CS` filter (2.2 nF before Rev 1.03); `C38` is the BQ21040's optional `TS`-to-GND ESD capacitor (0.22 µF until 2026-12-09) |
| 7 | C5 C8 C21 C22 C25 C26 C37 | 1u | 0603 | `C15849` | Samsung CL10A105KB8NNNC 50 V X5R (Basic) |
| 4 | C2 C3 C10 C12 | 10u/25V (`C3`, `C10`, `C12`: 10u) | 0603 | `C96446` | Samsung CL10A106MA8NRNC **25 V** X5R (Basic). `C2` is the hot-plugged USB VBUS bulk cap and needs the 25 V; its ground leg runs through `R84` (1 Ω). `C3` (on `P+`), `C10` (`EINK_3V3`) and `C12` (`LED_VIN`) share the part since 2026-12-09 |
| 3 | C18 C19 C20 | 1u/50V | 0805 | `C28323` | Samsung CL21B105KBFNNNE **50 V** X7R (Basic) |
| 7 | C9 C11 C13 C14 C15 C16 C17 | 4.7u/50V | 0805 | `C513770` | Samwha CS2012X5R475K500NRE **50 V** X5R |
| 3 | C4 C6 C32 | 22u | 0805 | `C45783` | Samsung CL21A226MAQNNNE 25 V X5R (**Basic**, well stocked). Prime/DigiKey MPN is Murata GRM21BR61E226ME44L because the Samsung part is obsolete at DigiKey. The CCTC clone `C20416420` is Extended and thinly stocked |

## DNP in every build

| Refs | Value | Purpose |
|---|---|---|
| R43 R66 | 0 | touch VDD/INT swap (alternate to F4/R44). `R66` carries the touch supply in this option: fit a PTC (MF-FSMF010X-2, as `F4`) on its pads, not a 0 Ω link |
| R45 R58 | 0 | touch SDA/SCL swap (alternate to R46/R52) |
| R72 R74 | 10k / 0 | UP(2) as power button (alternate to R36/R73) — **never fit R73 and R74 together** |
| TP3 TP4 TP5 | pin header | frontlight test pins (LED_SW, C−, W−) |
| U13 | DS3231MZ | Alternate RTC — ADI DS3231MZ+TRL, `C107410` (JLC Extended, 7.5k in stock), ±5 ppm temperature-compensated, I²C `0x68`, VBAT-only wiring (HARDWARE.md §10). Costs $2.69 against $1.13 for `U14` at 30 boards; fit **one** of `U13`/`U14`, or neither |

**Exclusive pairs.** Never fit both parts of `R73`/`R74`, `F4`/`R43`, `R66`/`R44`, `R45`/`R46` or `R52`/`R58`: each pair joins two nets that must stay apart (`3V3` and GND for `R73`/`R74`; the touch supply and `TP_INT` for `F4`/`R43` and `R66`/`R44`; `I2C_SCL` and `I2C_SDA` for the other two).

## Hand-build (DigiKey-style) parts

Full list with reference prices: [`BOM_handbuild_digikey.csv`](BOM_handbuild_digikey.csv). Same lands as the
JLC build; search DigiKey/Mouser by the manufacturer part number.

| Refs | Part | Note |
|---|---|---|
| J7 | GCT MEM2075-00-140-01-A | push-push, fits the slotted dual-source land |
| J1 | GCT USB4105-GF-A | 12-pad SMD USB-C (hand-solder the pads and the four shield slots) |
| J2, J3/J4 | Hirose FH34SRJ-24S-0.5SH(50), FH34SRJ-6S-0.5SH(50) | |
| J5, J6 | JST S2B-PH-K-S(LF)(SN), Sullins PPPC062LJBN-RC | |
| SW1–SW5, SW7–SW10 / SW11 / SW6 | APEM MJTP1117 / ALPS SKRTLAE010 (SMD) / APEM MJTP1243 (the JLC build fits the HYP equivalent `C255782`) | |
| Q3 Q7 Q8 / Q4 / Q2 Q5 Q6 Q9 / Q1 | AOS AO3401A (or AO3419) / Infineon IRLML6346TRPBF / onsemi BSS138LT1G / **EVVOSEMI FS8205A (DigiKey PN `26220994`, SOT-23-6)** | Q1: not Fortune Semiconductor — Fortune's own "FS8205A" is TSSOP-8 only; their SOT-23-6 part is "FS8205" (no A). EVVOSEMI's SOT-23-6 "FS8205A" is pin-compatible and DigiKey-stocked |
| U2 U3 U10 U12 / U14 (U13 DNP) / U1 U6–U9 | TI TPS2116DRLR, TLV75533PDBVR, TPS923610DRLR, SN74LVC1G04DBVR / Micro Crystal RV-8263-C7-32.768KHZ-20PPM-TA-QA (ADI DS3231MZ+ if you fit `U13` instead) / TI TPD4E1U06DBVR | |
| U11 / U5 | TI BQ21040DBVR / DW01A | DW01A is LCSC-only; order it from LCSC. The BQ21040DBVR is a TI catalogue part |
| D2 / D3 / D4–D6 / D8 / CR1–CR3 | Lite-On LTST-C191KRKT (red 0603, pad 1 = cathode) / Littelfuse SMAJ26A / Diodes B5819W or 1N5819HW-7-F / Nexperia PESD2IVN-UX / Littelfuse SMF6.5CA (CR1) and TI TSD05CDYFR (CR2, CR3) | |
| L1 / L2 / F1 / F2 / F3–F6 | Laird TYS5040470M-10 (47 µH) / TDK VLS252012HBX-100M-1 (10 µH; or VLS252010HBU-100M) / Littelfuse 0805L100WR / Littelfuse 0805L075WR / Bourns MF-FSMF010X-2 | MF-FSMF010X-2 is 0603; DigiKey stock was unconfirmed (2026-11-02). The DigiKey-stocked MF-PSMF010X-2 is 0805 and not a drop-in |
| TH1 / R85 R86 / C38 | Murata NCP18XH103F03RB (10 kΩ NTC, 0603) / Yageo RL1206FR-070R1L (0.1 Ω, 1206) / Yageo CC0603KRX7R9BB104 (0.1 µF, 0603) | DigiKey links for each are in the CSV |
| passives | 0603 1 % thick film; Samsung CL10/CL21 — keep the 50 V parts 50 V | |

## Off-board items

| Item | Note |
|---|---|
| 4.26" e-paper panel | GDEY0426T82 (plain) / GDEQ0426T82-FL01C (frontlight) / -FT01C (frontlight + touch); check the J3 pin order for FT01C lots (DESIGN_REVIEW §8) |
| Battery | single-cell Li-ion/LiPo, 4.2 V charge; 500 mAh charges in about 5 h at the default 115 mA (a 10 h timer caps a charge, and charging runs only between about 0 and 41 °C at `TH1`); verify cable polarity (pin 1 = B−) |
