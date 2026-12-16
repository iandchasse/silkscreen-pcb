# Silkscreen — Hardware Design Documentation

**An open-source, open-hardware e-reader mainboard.**
Compatible displays · adaptable cases · firmware development · single-cell power.

Successor to [de-link](https://de-link.me).

---

> ### ⚠️ About this document
>
> This document is a **post-hoc explanation and review aid**, produced by tracing the finished
> schematic net-by-net and checking each block against the manufacturers' datasheets. Its
> purpose is to (a) make the board understandable to newcomers, and (b) support review and
> incremental tweaking — whether you are building it, modifying it, or writing firmware for it.
>
> Where this document explains *why* something is the way it is, that is a reconstruction, informed by
> the designer's own schematic annotations and by what the circuit demonstrably does, and not the
> design rationale that produced the board.
>
> **Open issues, component qualification, proposed changes and the assembly decision live in a
> separate document: [`DESIGN_REVIEW.md`](../DESIGN_REVIEW.md).** This file describes the board
> *as it is* and flags — inline, where it matters for understanding or firmware — the places
> where the review found something that needs attention (reverse-battery path, the `Q4`
> switching device, the microSD socket fit, frontlight current margin). It does not repeat the
> review's analysis; it points to it.
>
> Connection facts are checked against the KiCad netlist; designed in **KiCad 9**. The
> module is **ESP32-S3-WROOM-1-N16R8**.
>
> **Rev 1.04.** This document describes Rev 1.04. Both title blocks read Rev 1.04 and 2026-12-15, the back silkscreen prints the same revision, and the release zip is `Silkscreen_Reader_PCB_1.04.zip`. No Rev 1.04 board has been made, and its mechanical changes have not been tried on a real board (the new `J4` position was chosen with a 3D-printed model, then moved 1 mm back toward the slot); check the open items in [CHANGELOG.md](CHANGELOG.md#before-ordering-rev-104) before ordering it. Rev 1.03 (branch `1.03`) is the ordered revision. Rev 1.0 is the only revision in use so far, so the text says where a Rev 1.0 board differs. The full list of changes since the Rev 1.0 order is in [CHANGELOG.md](CHANGELOG.md); the engineering hand-over for Rev 1.03 is [REV_1_03_STATUS.md](REV_1_03_STATUS.md). On every revision, use a 5 V USB source only ([§3.1](#31-usb-c-input--protection)).
>
> **Revision history:**
>
> - **Rev 1.0** (ordered 2026-09-21; the only revision built). The charger is a TP4056 (about 230–250 mA, `TEMP` grounded, no timer), `J1` is the through-hole `USB4085`, `C34` is 2.2 nF, battery protection senses only across its FETs, the RTC is the DS3231MZ, and there is no `R84` (1 Ω in series with `C2`'s ground leg, a USB hot-plug damper, [§3.1](#31-usb-c-input--protection)). It lacks the 3V3 link and ground stitching vias below the cut line ([§16](#16-design-notes--conventions)) and prints the `J6` pinout table with its two lines the other way round ([§11](#11-expansion-header)). The charge-enable gate (`Q2`, `R81`, `R82`) is fed from 3V3, with `R79`/`R80`/`R81`/`R82` = 100 kΩ/1 MΩ/1 MΩ/1 MΩ ([§3.3](#33-cell-protection--reverse-polarity)). That costs about 10 µA of sleep current more than the `USB_VBUS`-fed gate of Rev 1.02.
> - **Rev 1.01** (published 2026-10-01; never built). Added `R84`, the 3V3 link and ground stitching vias below the cut line, and the corrected `J6` label. It kept the through-hole `J1` and the 3V3-fed gate.
> - **Rev 1.02** (never built). `J1` became the 12-pad SMD receptacle ([§3.1](#31-usb-c-input--protection)). The charge-enable gate moved to `USB_VBUS`, with `R79`/`R80`/`R81`/`R82` = 1 MΩ/10 MΩ/100 kΩ/10 kΩ.
> - **Rev 1.04** (2026-12-15; not yet built). The design this document describes. The circuit is Rev 1.03's, with every net and connection unchanged; parts move to make room for a panel variant whose touch tail carries a larger steel-backed IC block close to the fold:
>   - `J4`, the touch connector, sits 3.4 mm further from the display-flex slot and 2.5 mm toward `J2`, with the touch ESD array `U7` beside it ([§8](#8-touch-interface)).
>   - Fewer part types: `C3`, `C10` and `C12` are now `C2`'s 10 µF 25 V capacitor (`C10` and `C12` were 4.7 µF), and `C38` is 0.1 µF instead of 0.22 µF.
>   - The display-flex slot is 3.70 mm wide (47.1 × 3.70 mm; before, 47.04 × 1.30 mm) ([Enclosure dimensions](#enclosure-dimensions)).
>   - The e-paper capacitors `C13`–`C20` and `C22`, and `R14`, `R15`, `D6`, `F4`, `R43`, `R44`, `R46`, `R52` and `R60`, have new places, and the tracks along the slot moved up with its edge. The QR codes on the front moved up too.
>   - The unfitted links `R43`, `R45`, `R58` and `R66` get no solder paste ([§8](#8-touch-interface)).
>   - The reset switch `SW11` is a surface-mount side-push switch (ALPS `SKRTLAE010`) whose plunger sits about 0.9 mm closer to the board ([§9.3](#93-boot--reset)).
>   - The BOOT button `SW6` is fitted in the full build (HYP `1TS002A-1600-4300`, JLC `C255782`); the footprint was DNP before ([§9.3](#93-boot--reset)).
>   - The power LED `D2` is an 0603 under the reset plunger, and `R59` is 4.7 kΩ ([§3.1](#31-usb-c-input--protection)).
> - **Rev 1.03** (2026-11-04). Its changes:
>   - Four branch PTCs (Bourns MF-FSMF010X-2, 0.10 A hold, 0.30 A trip): `F3` ahead of the frontlight boost (net `/LED_VIN`, [§7](#7-frontlight-driver)); `F4` in the touch supply, in place of `R42` ([§8](#8-touch-interface)); `F5` on `J6` pin 7 (net `J6_3V3`, [§11](#11-expansion-header)); `F6` ahead of the e-paper boost and the panel's logic supply (net `EINK_3V3`, [§6](#6-display-interface)).
>   - Battery protection: `R85` ∥ `R86` (two 0.1 Ω 1206 resistors) from `Q1` pin 3 to GND, and `C34` = 0.1 µF ([§3.3](#33-cell-protection--reverse-polarity)).
>   - Charger: TI's BQ21040 with a 10 kΩ NTC (`TH1`) and `C38` on its `TS` pin, in place of the TP4056. It charges only between about 0 and 41 °C at `TH1`, with 30 min pre-charge and 10 h fast-charge timers, at about 115 mA. `Q2` is a BSS138 acting on `TS`, `R82` is 200 kΩ, and `R71` and the `STDBY` line are gone ([§3.2](#32-battery-charger), [§3.3](#33-cell-protection--reverse-polarity), [§3.7](#37-usb--charge-status)).
>   - The USB-C shell is tied straight to GND, and `R1` and `C1` are removed ([§3.1](#31-usb-c-input--protection)).
>   - `U10` sits on TI's example land pattern ([§7](#7-frontlight-driver)).
>   - Layout: ground pours pulled back from the switch nodes and high-voltage nets (`silkscreen_pcb.kicad_dru`), pour-free areas at the cut line, more ground vias, 860 teardrops, and pad 3 of the tact-switch frames tied to GND ([§9.1.1](#911-front-mounted-bottom-buttons-optional-hand-fitted), [§16](#16-design-notes--conventions)).
>   - The default RTC is `U14`, the RV-8263-C7; `U13`, the DS3231MZ, is the DNP alternate ([§10](#10-real-time-clock)).
>
> **Full plots:** [`silkscreen_pcb_schematic.pdf`](silkscreen_pcb_schematic.pdf)
> (schematic, one A2 sheet) and [`silkscreen_pcb_layout.pdf`](silkscreen_pcb_layout.pdf) (PCB layout: front view, then the back as you see it) are
> plotted from the current source. The per-block images in `images/` are crops of the schematic plot.
>
> **Field-reported failures** (the owner's account, photos, measurements, and what they mean for the design, including on Rev 1.02) are logged in [`BOARD_FAILURES.md`](BOARD_FAILURES.md).

---

## Table of contents

1. [What Silkscreen is](#1-what-silkscreen-is)
2. [System overview](#2-system-overview)
3. [Power chain](#3-power-chain)
   - 3.1 [USB-C input & protection](#31-usb-c-input--protection)
   - 3.2 [Battery charger](#32-battery-charger)
   - 3.3 [Cell protection & reverse polarity](#33-cell-protection--reverse-polarity)
   - 3.4 [Power-path mux](#34-power-path-mux)
   - 3.5 [3.3 V regulation](#35-33-v-regulation)
   - 3.6 [Battery monitoring](#36-battery-monitoring)
   - 3.7 [USB / charge status](#37-usb--charge-status)
4. [The processor](#4-the-processor)
5. [Storage — 4-bit SDMMC](#5-storage--4-bit-sdmmc)
6. [Display interface](#6-display-interface)
   - 6.1 [24-pin e-paper connector](#61-24-pin-e-paper-connector)
   - 6.2 [Charge pump](#62-charge-pump)
7. [Frontlight driver](#7-frontlight-driver)
8. [Touch interface](#8-touch-interface)
9. [Human input](#9-human-input)
   - 9.1 [Button ladders](#91-button-ladders)
     - 9.1.1 [Front-mounted bottom buttons (optional)](#911-front-mounted-bottom-buttons-optional-hand-fitted)
   - 9.2 [Power button](#92-power-button)
   - 9.3 [Boot & reset](#93-boot--reset)
10. [Real-time clock](#10-real-time-clock)
11. [Expansion header](#11-expansion-header)
12. [Test points & mounting](#12-test-points--mounting)
13. [Complete GPIO map](#13-complete-gpio-map)
    - 13.1 [Firmware contract — things the board needs firmware to do](#131-firmware-contract--things-the-board-needs-firmware-to-do)
14. [Design themes](#14-design-themes)
15. [What changed from de-link](#15-what-changed-from-de-link)
16. [Design notes & conventions](#16-design-notes--conventions)

---

## 1. What Silkscreen is

Silkscreen is a **mainboard for e-ink development**. It provides shared power and interface
electronics for compatible displays, cells, controls and firmware, so projects can adapt the
display, case and software without always starting with a new board. Each configuration still
needs its own compatibility and assembly checks.

**Primary target:** 4.26" `GDEQ0426T82` family
- `GDEY0426T82` — plain (Good Display sells the plain panel under this number)
- `GDEQ0426T82-T01C` — with capacitive touch
- `GDEQ0426T82-FL01C` — with bonded frontlight
- `GDEQ0426T82-FT01C` — with bonded frontlight **and** capacitive touch

`GDEQ0426T82` is the base part number of the variants; the suffix selects the option set —
`-T01C` touch, `-FL01C` front light, `-FT01C` both. Order by the full suffixed number, because
the suffix is what decides which optional blocks you fit.

**Other panels are development projects.** A 24-pin connector alone does not establish
compatibility: check the panel's pinout, drive requirements, voltage rails, physical fit and
firmware support. An adapter or board changes may be needed.

### Adaptability goals and their limits

| Goal | Mechanism |
|---|---|
| **Display agnostic** | Standard 24-pin 0.5 mm ZIF (`J2`) carrying SPI + the full HV rail set. The panel's own controller drives the charge pump, so the board adapts to the panel rather than the reverse. |
| **Case agnostic** | Six `MountingHole_Pad`s; the buttons are grouped onto resistor ladders that cost only one pin per group, so a build can fit one edge, the other, both or neither — including the optional front-mounted bottom buttons of §9.1.1 — without changing the pin budget. |
| **Firmware agnostic** | Nothing on the board requires a specific software stack. Every peripheral is a standard interface (SDMMC, SPI, I²C, ADC, native USB) with no board-specific handshake. |
| **Compatible single-cell packs** | On-board DW01A + FS8205A protection for a single 4.2 V-charge Li-ion/LiPo cell; choose a protected pack whose charge limits, condition, polarity and fit suit the board. The two protection circuits cascade. **Reverse-insertion tolerance is *not* established when USB is present** — verify cable polarity and see [DESIGN_REVIEW.md](../DESIGN_REVIEW.md) §4 before relying on it. |

### Optional-by-design

Several blocks are populated only if the chosen panel needs them:

- **Frontlight** (`U10` boost, its PTC `F3`, support parts and `J3`): for a `-FL01C` / `-FT01C` panel, or a compatible external light through `J6` or an external-light flex PCB on `J3`. That flex PCB is in development. Keep `J3` with the driver, including on a plain or touch-only panel.
- **Touch** (`J4` + `U7` + its PTC `F4`) — only for `-T01C` / `-FT01C` panels
- **RTC** (`U14`, or `U13` as the alternate footprint) — always useful, but not required to boot (`U14` is populated in the full build; omit it if you don't need it, and fit one RTC or none)
- **Expansion header** (`J6` + `U8`/`CR2`/`CR3`/`F2`/`F5`) — omit the connector and its own protection parts together

The full part list for each group is in the README, [Choosing a configuration](../README.md#choosing-a-configuration).

---

## 2. System overview

![Full schematic sheet](images/full-capture.png)

The whole design is a single A2 sheet. It divides into four domains:

| Stage | Path |
|---|---|
| Input | USB-C → PPTC fuse → `USB_VBUS` |
| Charging | `USB_VBUS` → BQ21040 (with an NTC on the board) → `P+` (protected cell) |
| Source select | TPS2116 picks `USB_VBUS` or `P+` → `LDO_IN` |
| Regulation | `LDO_IN` → TLV75533P → `3V3` (everything digital) |
| Frontlight | `LDO_IN` → PTC `F3` → TPS923610 boost → up to 24.5 V (bypasses the LDO) |
| Panel HV | `3V3` → PTC `F6` → charge pump driven by the panel → ±15–22 V |

The processor sits on `3V3` and reaches the outside world through native USB (no UART bridge),
4-bit SDMMC to the microSD, SPI to the e-paper ZIF, I²C to the RTC and touch panel, and five
ADC channels for the buttons, battery, USB status and frontlight monitor.


**Voltage domains:**

| Domain | Range | Feeds |
|---|---|---|
| `USB_VBUS` | ~4.4–5.5 V | charger, mux input 1 |
| `P+` / `LDO_IN` | 3.0–5 V | mux output → LDO, frontlight boost |
| `3V3` | 3.3 V | everything digital |
| *(local)* `/LED_VIN`, `EINK_3V3`, `J6_3V3` | 3.0–5 V, 3.3 V, 3.3 V | the same rails after one PTC each: the frontlight boost input (`C12`, `L2`, `U10`) behind `F3`; the e-paper boost (`L1`, `C10`) and the panel's logic supply (`J2` pins 15/16) behind `F6`; `J6` pin 7 and `CR2` behind `F5` |
| *(local)* `LED_SW` | up to 24.5 V | frontlight LEDs only |
| *(local)* panel HV | ±15–22 V | e-paper gate/source rails only |

---

## 3. Power chain

### 3.1 USB-C input & protection

![USB-C input](images/01-usb-input.png)

`J1` is a USB 2.0 Type-C receptacle in the 12-pad SMD hybrid style: twelve contact pads in a row along
the rear edge (the two VBUS pins and the two GND pins of each side share a wide pad), two locating
pegs and four plated shield slots. The land is the GCT `USB4105-GF-A` footprint; the JLC part is the
Shou Han `TYPE-C 16PIN 2MD(073)` (`C2765186`) on the same land. Each pad has a copper-and-mask extension 0.3 mm long
behind it (0.2 mm at `A8`), so an iron can reach the contact tails without touching the housing; the paste apertures stay
the library land's and the 0.2 mm mask dams between the pads remain. The receptacle has **16
contacts**, not 14 — a USB 2.0 C receptacle keeps both SBU positions even though nothing on this
board uses them (pads `A8` and `B8` stay unconnected). Both VBUS pins and both GND pins are
paralleled, and D+/D− from both sides are tied together — standard for a USB 2.0 sink in a
reversible connector.

**`R2` / `R3` = 5.1 kΩ from CC1 / CC2 to ground.** This is what makes the board a
USB-C *sink*. A source detects those pull-downs and enables VBUS. Two separate 5.1 k
resistors (not one shared) is correct — it lets the source determine cable orientation.

> **This board has no USB-PD controller**, so it never sends or receives a PD contract request
> over CC — only the fixed `Rd` pull-downs above. A spec-compliant source therefore has no
> mechanism to raise VBUS above the 5 V default: PD voltage changes are negotiated, not imposed,
> and a source that never receives a request has nothing to act on. A genuinely sustained fault
> above 5 V requires a **non-compliant or malfunctioning source**, not anything a normal PD
> charger or cable does by design — this has reportedly held up across prior boards with a
> similar CC arrangement. `F1`/`CR1` below are still under-margined *if* that narrower fault
> category occurs (see [DESIGN_REVIEW.md](../DESIGN_REVIEW.md) §3), which is judged an
> acceptable residual risk for this board rather than something worth a design change.

**Use a 5 V USB source only.** Nothing on the input protects against over-voltage ahead of `U2`: `CR1` breaks down at 7.22–7.98 V, above `U2`'s 6.0 V absolute maximum, and `F1` is a current limit only. A compliant USB-C or USB-A charger stays at 5 V, because the board never asks for more. A fixed 9 V or 12 V supply, or any non-compliant source, kills the board: `CR1` fails, normally as a short, and `U2`, `U3` and `U10` may die. The BQ21040 charger survives such a source (it is rated 30 V and stops charging above about 6.6 V), but `U2` and everything behind it do not. A 5 V over-voltage switch ahead of `U2` is a next-revision item ([NEXT_REVISION.md](NEXT_REVISION.md#10-independent-review-items-for-later-recorded-2026-11-03), M-4).

**Input protection chain:** `VBUS_PRE → F1 → USB_VBUS`

- **`F1` `0805L100WR`** — resettable PPTC, **1.0 A hold / ~1.95 A trip at 25 °C**. The hold
  current is temperature-dependent: the Littelfuse derating table gives roughly **0.65 A at
  60 °C**, so a warm enclosure matters even when room-temperature current is below 1 A. A PTC
  does not negotiate USB current. See [DESIGN_REVIEW.md](../DESIGN_REVIEW.md) §3.

> **There is no series Schottky in the VBUS path.** It would be redundant:
> the TPS2116 specifies ~1 nA reverse leakage out of an unselected input **at 25 °C** (the same
> `I_REV` spec is 0.05 µA at 85 °C and 0.15 µA at 105 °C — small enough that the
> conclusion holds), and the BQ21040 charger takes at most 1 µA from the cell into `OUT` with
> `VIN` at 0 V, its terminals being high-impedance below the undervoltage lockout (TI SLUSCE2
> §8.3.1). Both paths off `USB_VBUS` already block. A series diode would also drop 0.3–0.6 V and, at
> the ~1 A `F1` passes, would exceed a SOD-123 part's rating. `F1` feeds
> `USB_VBUS` directly, and with no diode drop to allow for, `R38` = 300 k sets the switchover threshold (§3.4). A
> series Schottky does damp hot-plug ringing (with de-link's 6.5–7 V input parts, it is what kept
> de-link safe), and nothing else on this input does that; `R84` takes over the job (see
> the `CR1` note below).

**Shield handling:** Rev 1.02 has `R1` (1 MΩ) ∥ `C1` (1 nF) from the shell to GND. From Rev 1.03
the shell is tied straight to GND: `J1`'s four plated shell tabs sit in both GND pours, on thermal
spokes so they still solder easily, and `R1`/`C1` are gone. The RC suits products with a metal
chassis, which it keeps off signal ground at DC. This board has no chassis or earth, and the
cable's ground already joins board ground through `J1`'s GND pins, so here the RC only hurt: an
8 kV contact discharge to the shell (IEC 61000-4-2) shares its charge with `C1` and lifts the shell
to about 1 kV, across a 50 V capacitor and next to the receptacle's signal contacts. The tabs go
into the pours rather than through a 0 Ω because the thin track to a resistor adds a few
nanohenries: about 100–200 V for a nanosecond during that strike, and tens of ohms at Wi-Fi
frequencies, where the cable shield should be grounded
([CERT_REVIEW_AUDIT.md](records/audit-2026-11-03/CERT_REVIEW_AUDIT.md#31-a1-shell-to-gnd), A1).

**Power LED:** `D2` + `R59` (4.7 kΩ) across `USB_VBUS`. At 5 V this is **~0.55–0.68 mA** —
deliberately dim. **`D2` indicates USB power present, *not* charging state**; it lights whenever
USB is attached, so it never costs battery runtime. It is an outward-emitting red 0603, 0.6 mm
tall, under the reset switch's plunger ([§9.3](#93-boot--reset)): KENTO `KT-0603R` (LCSC `C2286`,
JLC Basic) on the JLC build, Lite-On `LTST-C191KRKT` for hand builds. Rev 1.03 and earlier use a
1206 with `R59` = 2 kΩ (~1.3–1.6 mA). By the datasheet brightness ratings, a Rev 1.04 JLC build
looks about three quarters as bright as a Rev 1.03 one (the new LED is rated brighter), and a
hand build with the Lite-On part less than half.

![USB-C ESD](images/01b-usb-esd.png)

**`U6` `TPD4E1U06`-class array** clamps D+, D−, CC1 and CC2 — a 4-channel, ultra-low-capacitance
(~0.7 pF) TVS array. Low capacitance matters here: anything heavier would distort USB
full-speed edges. **`CR1`** clamps the VBUS rail itself. **`CR1` is `SMF6.5CA`** (6.5 V standoff,
`V_BR` 7.22–7.98 V, bidirectional; see [DESIGN_REVIEW.md](../DESIGN_REVIEW.md) §12), a full
volt clear of the 5.5 V a USB-C source may legally sit at.

> **`CR1`'s breakdown voltage can't clamp a fast hot-plug ringing transient** the way it clamps
> a genuine over-voltage fault. When a source whose VBUS is already live — a USB-A charger, PC
> port or power bank on an A-to-C cable — is plugged in, the cable inductance rings against the
> ceramics on `USB_VBUS`, `C2` (10 µF/25 V, the charger's input capacitor) and `C25` (1 µF, at
> `U2`). The first peak arrives 6–9 µs after contact and lasts a few microseconds; it mostly
> stays under `CR1`'s 7.22 V minimum breakdown, and even at the worst case `CR1` trims only
> ~0.1 V. A USB-C charger on a C-to-C cable ramps VBUS up after attach and does not overshoot.
> This is a narrower, faster phenomenon than the sustained-fault question above.
>
> A hot-plug study graded it **MEDIUM** without `R84`. Typical USB-A chargers (aluminum
> output capacitor) stay at or below ~5.9 V at a 5.0 V source on 1 m cables (6.26 V on 20 AWG at
> 5.25 V); low-ESR fast-charge bricks with 20–24 AWG cables put **6.1–6.9 V on `U2`'s
> `VIN1`/`MODE`** (6.0 V absolute maximum); the worst stack-up reaches **7.95 V**. The
> charger is not the limit (the BQ21040 is rated 30 V and stops charging above about 6.6 V); `U2`'s 6.0 V is, and it
> is still the reason for `R84`. `LDO_IN` stays at or below ~5.2–5.6 V because
> `U2` has not connected yet when the first peak arrives. de-link's clean record does not carry
> over: its series Schottky and 6.5–7 V input parts are what kept it safe.
>
> **`R84` (1 Ω, 0603) sits in series with `C2`'s ground leg** (`C2` pin 2 → `R84` →
> GND; Yageo `RC0603FR-071RL`, ordered at JLC as `C22936`, a UNI-ROYAL `0603WAF100KT5E`), which
> turns `C2` into a damper — the kind of series resistor the Rev 1.0 charger's datasheet prescribes (it gives
> 1.5 Ω, which the hot-plug study found too stiff on this board: `C25` then rings on its own).
> `C25` goes straight from `USB_VBUS` to GND. No DC current flows in `R84`, so
> it costs no VBUS drop and nothing in sleep. With it the worst stack-up falls to **5.60 V** on
> `VIN1`; only unrealistic ideal 5.5 V-source corners graze 6.11–6.65 V, for at most 0.9 µs.
> 1 Ω is a little less damping than the 0.5–0.7 Ω optimum; it is used because it is 0603 (the
> board has no 0402 parts) and a JLC Basic part. Inrush charge, charge start, load steps and
> unplug are unaffected; the one side effect is that the battery-switchover dip
> ([§3.4](#34-power-path-mux)) with a 3.0 V cell can be up to ~0.35 V deeper — bench-check it.
>
> **A board without `R84` needs no rework.** On it, prefer a USB-C charger, an ordinary USB-A charger
> or a PC port, and avoid fast-charge USB-A bricks with short, thick cables until measured.
> Bench check: probe `U2` `VIN1` at `C25`'s `USB_VBUS` pad with a ground spring, 20 MHz
> bandwidth limit, 2 µs/div, single-shot rising trigger at 5.6 V. With `R84` every peak should
> stay at or below 5.6 V, and the voltage at the `R84`/`C2` junction divided by 1 Ω is the
> damper current. See [DESIGN_REVIEW.md](../DESIGN_REVIEW.md) §3 and §13.

---

### 3.2 Battery charger

![Charger](images/04-charger.png)

*(`C2` returns to GND through `R84`, 1 Ω, see §3.1.)*

**`U11` BQ21040 (Texas Instruments, SOT-23-6)** — a standalone linear Li-ion charger, 4.2 V float, with a battery-temperature input and built-in safety timers. (Rev 1.0 boards have a TP4056 here, with its `TEMP` pin grounded and no timer; see the revision history at the top.)

| Pin | Connection | Meaning |
|---|---|---|
| `TS` (1) | `TH1` (10 kΩ NTC), `R82` (200 kΩ) and `C38` (0.1 µF), each to GND, and **`Q2`'s drain** (the cell-polarity detector, §3.3) | temperature input and enable: charging runs only between about 0 and 41 °C at `TH1`, and `TS` pulled below about 76 mV disables the charger |
| `OUT` (2) | `P+` | charges the protected cell |
| `CHG` (3) | `CHRG`, with `R67` on the status ladder (§3.7) | open drain, low during the first charge after plug-in or cell insertion |
| `ISET` (4) | `R6` = 4.7 kΩ to GND | **I ≈ 115 mA** (see below) |
| `GND` (5) | GND | ground |
| `VIN` (6) | `USB_VBUS` | charge only from USB |

**Charge current ≈ 115 mA.** `R6` = 4.7 kΩ sets the fast-charge current from `I = K_ISET / R6`, with
`K_ISET` = 490–590 AΩ (540 typical): **105–125 mA**, about 115 mA. A 500 mAh cell charges in about 5 h.
Below 2.5 V the charger pre-charges at about 20 % of that, and it ends the charge when the current has fallen
to about 10 % of it. The cell is regulated to 4.2 V ±1 % (4.16–4.23 V). After the first charge ends, a top-up
starts when the cell falls below 4.04–4.16 V. `R6` is the knob: a 300 mAh cell wants less current
(`R6` = 6.8 kΩ ≈ 80 mA, 0.26C), a cell above about 1000 mAh less time (see the timers). These are datasheet
values; none has been measured on a built board ([NEXT_REVISION.md §6](NEXT_REVISION.md#6-verification) lists the checks).

**Timers.** A 30 min pre-charge timer and a 10 h fast-charge timer stop a charge that is not making progress.
Both count at half speed while the charger is in thermal regulation or input DPM. Above about 1000 mAh a
charge may not finish inside 10 h at 115 mA; `R6` = 3.9 kΩ (about 140 mA) restores the margin.

**Loads on `P+` while charging.** The BQ21040 has no power path, so everything on `P+` is part of the charge current.
With USB present the system runs from `USB_VBUS` (`U2` selects it), and the only DC load left on `P+` is about 10 µA
(the `R12`/`R10` divider, `R83`, `U2`'s `VIN2`), so termination is unaffected. The one load that can break this is an
accessory on `J6` pin 12 (`P+` through `F2`, [§11](#11-expansion-header)). The charge ends when the current into `P+`
has fallen to about 10 % of the fast-charge current (9–14 mA at 115 mA; Rev 1.0's TP4056 ended at about 23 mA), so
**a continuous load of more than about 5 mA on pin 12 keeps the charge from terminating.** The cell then stays at 4.2 V
with the charger carrying the load, and the 10 h timer finally stops the charge, after which the accessory runs from the
cell although USB is plugged in. The datasheet does not say whether the charger restarts when the cell then falls to the
recharge level. Switch such an accessory off while charging, or accept this
([audit finding 1](records/audit-2026-11-07/BQ21040_AUDIT.md#2-findings-that-matter-merged-across-the-lenses)).

**Input.** The BQ21040 is rated 30 V at `VIN` and stops charging above about 6.6 V (OVP, 6.5–6.8 V). If the
source sags to 4.24–4.46 V it cuts the charge current (input DPM) rather than pull the source down, and it
starts at 3.15–3.45 V (UVLO). `C2` (with its `R84` damper) and `C25` are the input capacitance. TI asks for 1 µF
at `VIN`; none was added, because a plain ceramic there would undo the hot-plug tuning of `C2`/`R84`/`C25`
([§3.1](#31-usb-c-input--protection)), and the 30 V rating makes it unnecessary. The charger surviving a 9–12 V
source does not make one safe: `U2` and what it feeds do not survive it, so "5 V sources only" stands.

**`TS`: temperature window and enable.** `TS` sources 50 µA (48–53 µA) into `TH1` (Murata `NCP18XH103F03RB`,
10 kΩ NTC, 0603) in parallel with `R82`. The charger runs while `TS` sits between about 0.28 V (hot) and 1.25 V
(cold). With this NTC and `R82` that is about **0 to 41 °C at `TH1`** (typical; −2 to +2 °C at the cold end and
38 to 44 °C at the hot end over the datasheet tolerances), not TI's nominal 0 to 45 °C. Charging resumes about
2 °C inside each limit. `C38` (0.1 µF, `TS` to GND) is the optional ESD capacitor the datasheet lists (0.22 µF
typical; 0.1 µF is the part the board already uses). The 30 ms deglitch on `TS` is inside `U11`.

**Guaranteed window.** With the tolerances of `TH1` (R25 and B, ±1 %), `R82` (1 %) and the bias current added to those of
the datasheet thresholds, the independent audit puts the guaranteed charging window at **+1.6 to +37.7 °C** at `TH1` and
the nominal one at −1.1 to +40.9 °C
([audit finding 2](records/audit-2026-11-07/BQ21040_AUDIT.md#2-findings-that-matter-merged-across-the-lenses)).

**Fail-safe for a missing or open `TH1`.** `R82` makes an open or missing `TH1` read as cold, so nothing
charges. Without `R82`, `TS` would float up into TI's no-sensor mode (TTDM), which also turns off the timers
and termination. Holding 1.525 V across 200 kΩ takes 7.6 µA, more than the 4–6.5 µA the bias current folds back
to there, so `TS` cannot climb into TTDM. The price is about 3 °C at the cold end, the trade TI describes for its
suggested 237 kΩ.

**Where `TH1` sits.** `TH1` is on the board beside `R82` at (91.2, 94.15), about 7 mm from `U11`, as an ambient
sensor: it measures the board, not the cell, so choose the cell and its charge-temperature range accordingly.
Spots at the edge of the battery bay would need a 66 mm `TS` route with four vias around the board's east side,
and the `J5` area has no room for an 0603 and its ground via. While charging, `TH1` reads an estimated 1–3 °C above
the cell, and sitting 7 mm from `U11` adds an estimated 2–3 K of self-heating (a conduction-only estimate).
In a 30–35 °C room or a closed case that can be enough to pause a charge until `TH1` has cooled by about 2 °C.

**Heat.** At the start of a fast charge from a flat cell the charger dissipates
(5.25 V − 3.0 V) × 0.125 A ≈ 0.28 W. At TI's 131 °C/W for the SOT-23-6 that is about a 37 °C rise, far below the
125 °C thermal-regulation point.

**`TS` is also the enable, driven by the cell-polarity detector** (§3.3). `Q2` is a BSS138 N-FET (gate
`/DET_NODE`, drain `TS`, source GND). It holds `TS` below the disable level until `Q9` sees a correctly oriented
cell, then lets go. Its gate pull-up `R81` runs from `USB_VBUS`, so with USB absent the charger is unpowered,
its terminals are high-impedance (TI SLUSCE2 §8.3.1) and `R81` draws nothing. Charging is therefore automatic
whenever USB is present **and a correctly oriented cell is detected**; there is no GPIO on `TS`, so firmware
cannot inhibit charging.

The `CHG` open-drain status output feeds the status ladder ([§3.7](#37-usb--charge-status)). It is low only
during the charge that starts at USB plug-in, at cell insertion or when a flat cell enters pre-charge; later
top-ups run with `CHG` off. It also stays low if that first charge pauses for temperature.

---

### 3.3 Cell protection & reverse polarity

![Battery protection](images/05-battery-prot.png)

**`U5` DW01A + `Q1` FS8205A** — the standard 1-cell protection pair.

The DW01A monitors cell voltage and current and drives two N-channel MOSFETs inside the
FS8205A (a common-drain dual):

| Condition | Threshold (typical) | Action |
|---|---|---|
| Over-charge | 4.30 V | `OC` opens the charge FET |
| Over-discharge | 2.40 V | `OD` opens the discharge FET |
| Over-current | `V_OIP` 120 / **150** / 180 mV across the FETs' R_DS(on) plus the sense pair `R85` ∥ `R86` (below) | `OD` opens the **discharge FET only** — the charge FET stays on, so the pack can still be charged out of the fault |
| Short circuit | `V_SIP` 1.00–1.35 V across the same path, much shorter delay | `OD` opens the discharge FET |

The FETs are back-to-back so that blocking one direction still permits the other through the
opposite body diode — an over-discharged cell can still be charged, and an over-charged cell
can still be discharged.

**Three details that are easy to get wrong, and are right on this board (all verified in the netlist):**

1. **`R16` (1 kΩ) from `CS` to system `GND`.** The DW01A senses current as the
   voltage across *both* FETs' R_DS(on) and, since Rev 1.03, the sense pair `R85` ∥ `R86` (below):
   `R16` returns `CS` to `GND` beyond the pair, and the DW01A's own `GND` sits at `B−`. The 1 k also provides
   latch-up protection when a charger meets an over-discharged pack.
2. **`R83` (100 Ω) + `C7` (0.1 µF) — the datasheet's VCC filter.** `R83` sits in the *side
   branch* that feeds only `U5` pin 5 from `P+`; it is not in the load path, so it costs nothing
   (the DW01A draws about 3 µA, which is 0.3 mV across 100 Ω). `C7` goes from pin 5 to `B−` — not
   to system ground, because the DW01A's ground reference *is* `B−`. Together they are a 16 kHz
   low-pass (τ = 10 µs) that keeps load steps and charger ripple out of the voltage comparators,
   and `R83` limits the current into pin 5 when a pack is hot-plugged or a charger is connected
   backwards.
3. **`C34` (0.1 µF) from `CS` to `B−`.** With `R16` it is a 100 µs filter on the current-sense
   pin, so the inrush spike when a cell is first connected (10–15 A for 3–4 µs, the board's bulk
   capacitors charging through the FETs and the sense pair) reaches `CS` as only about 0.04–0.08 V instead of
   being read as a short circuit (the DW01A's short-circuit threshold starts at 0.82–1.0 V) and latched.
   Rev 1.0's 2.2 nF was enough without the sense pair; with it, the spike would reach that threshold.
   The price is a slower response to a real short circuit, of the order of the 100 µs time constant, on top of
   the DW01A's own delay (400 µs typical for the PUOLOP part JLC fits). `CS` is
   never pulled to GND by this part: `C34` returns to `B−`, the same node `U5` measures from.

**Sense pair `R85` ∥ `R86` (new in Rev 1.03).** Two 0.1 Ω 1206 resistors in parallel (Yageo `RL1206FR-070R1L`,
JLC Basic `C25334`), 50 mΩ, sit between `Q1` pin 3 (net `/B-_SENSE`) and GND. They add to the FETs' resistance in
the DW01A's measurement. Rev 1.0 sensed only across the FETs, so their R_DS(on) alone set its over-current trip.
With the copper, the path from `Q1` pin 3 to the ground pour is about 62 mΩ, and the over-current trip sits at
**0.83–1.68 A** (1.32 A typical) with the PUOLOP DW01A that JLC fits (Fortune's part: 0.77–1.78 A). The coincident
battery peak from the datasheets (Wi-Fi transmit, SD write, e-paper refresh, light at its 50 % cap) is about 0.55 A,
0.63 A worst plausible, so the lowest trip point leaves about 1.3× margin. The measured peak is still an open
bench item. There are no test pads on the sense node: probe `/B-_SENSE` at `R85` pad 1 (about 54 mV per amp across
`R85`), and `OD` at `Q1` pin 6 against `B−`
([BENCH_THEORY.md §3.2](records/audit-2026-11-03/BENCH_THEORY.md#32-the-sense-path-as-placed)).

**What `Q3` and `Q8` do (AO3401A P-channel).** As built (per netlist): `Q3`
source = `B+`, drain toward `R27`/`Q8`, gate pulled toward `B−` through `R56` (10 kΩ) with
`R57` (10 MΩ, to keep standing drain low) to `B+`; **`Q8` source = `P+`, drain toward `R27`/`Q3`, gate permanently at board
GND.** The two parts were added for different reasons. The owner keeps the circuit as it is (decided 2026-11-04:
the boards start and run fine), so this describes it and changes nothing
([TRIAGE.md §5.1](records/independent-review-2026-11-03/TRIAGE.md#51-l-8-what-q3-and-q8-do)).

- **`Q3`** is labelled "Reverse polarity protection" on the schematic, but its gate goes to the cell's own
  negative, `B−`. It is on whenever a cell is connected, and its body diode faces into `B+`, so it does not
  block a reversed cell.
- **`Q8`** is the DW01A's load switch, from the EEVblog forum thread
  ["Pain and suffering getting the DW01 and 8205A protection circuit work right"](https://www.eevblog.com/forum/projects/pain-and-suffering-getting-the-dw01-and-8205a-protection-circuit-work-right/)
  — that is where the short link printed beside `Q8` on the schematic goes. The thread puts the FET's source on
  the battery, so with its channel off the load really is disconnected while the DW01A's ground is open. That
  lets the DW01A reach its normal state at first connection, and return to it after an over-current trip.
  `Q8` is fitted the other way round, with its source on `P+`: its body diode keeps the load connected whether
  the channel is on or off, and the DW01A never sees its load released. The DW01A's start-up therefore relies on
  `C34` alone, which works on the owner's boards (`C34` is 0.1 µF now, 2.2 nF on Rev 1.0).
- By the same orientation, **`Q8` is the part that blocks a reversed cell**: drain toward the battery, source to
  the load, gate to ground, the textbook reverse-polarity P-channel. It holds while `P+` stays near ground; the
  charge-enable detector below covers the case with USB present.

**If the board shuts off on battery after an overload and stays off,** plug USB in: charger detection resets the
DW01A's protection (re-connecting the cell does too). The board's standby load, roughly 45–75 kΩ, is far below
the 500 kΩ at which Fortune's DW01 datasheet releases an over-current trip by itself.

> ### ⚠️ Reverse-polarity precautions and charger-enable mitigation
>
> **The series FETs alone do not establish reverse-insertion protection with USB present.**
> With USB powering an enabled charger, `Q8` can turn on even with a reversed cell;
> `Q3`'s body diode then leaves a path toward `B+`, and `U5` (VCC = `P+`, GND = `B−`) can be
> driven with a strongly **reversed supply**. "`Q3` is off" does not establish isolation from
> the charger, because a P-channel body diode conducts drain-to-source. Selecting USB in the
> mux does *not* disconnect the charger branch, so normal USB operation does not make this
> harmless.
>
> **Practical guidance:** for a controlled prototype, **verify battery-cable polarity before
> connecting, and disconnect USB during any battery work.** Do not describe the board as
> providing bare-cell / USB-present reverse-insertion protection. **Mitigation:** the charger's `TS` pin
> is held low, which disables the BQ21040, unless a cell-polarity detector referenced to raw
> `B−` (`Q9` BSS138 + `Q2` BSS138 + `R79`–`R82`, ≈0.4 µA idle, see below) sees a correctly oriented cell. This
> circuit is designed to inhibit charging with a reversed cell. Analysis, simulation and the wiring table are in
> [DESIGN_REVIEW.md](../DESIGN_REVIEW.md) §4 (written for the Rev 1.0–1.02 wiring, where `Q2` gated the TP4056's `CE`
> pin; the detector is the same). **Do not test this by reversing a real LiPo** — use
> a current-limited emulator.
>
> **Charger enable limitation:** the detector can only release `TS`, and so enable the charger, while a correctly
> oriented cell shows above roughly 1–1.8 V at `J5` (the same mechanism as on Rev 1.0–1.02, which gated `CE`). A pack whose own protection IC has already
> latched into over-discharge lockout (0 V at its terminals) or a bare cell drained past that
> point cannot be charged by this circuit. A 0 V reading does not establish that a pack is safe
> to recover. Follow the cell or pack manufacturer's handling instructions; do not bypass its
> protection or try to recharge an unknown, damaged or deeply discharged cell.

`J5` is a 2-pin battery connector: **pin 1 = `B−`, pin 2 = `B+`.** A matching connector housing
does not guarantee cable polarity — check it electrically. Two resistor networks sit **outside**
the protection FETs, where the DW01A can never disconnect them, so they keep draining the cell
after an over-discharge cutoff: the `R56`+`R57` gate divider (~0.4 µA with `R57` at 10 MΩ)
and the detector's `R79` (1 M) + `R80` (10 M) across the raw cell
(~0.4 µA). That is **≈0.8 µA of resistors**, or ≈3.8 µA once the DW01A's own supply current is
included. That leaves out a loop that `R81`, `Q2` and `R82` could close around an open `Q1` through the system load after a cut-off. It was simulated for the Rev 1.02 circuit, where `Q2` was a P-FET feeding `CE` (7–21 µA at 2.5 V depending on the load; see `docs/records/audit-2026-10-15/SCH-2_CHARGE_ENABLE.md` §9). Rev 1.03's `Q2` is an N-FET acting on `TS`, so the loop has not been re-simulated for it, and has not been measured. This is a design estimate, not a qualified safe-storage duration. Follow the cell
manufacturer's storage limits and check its condition and voltage before reuse.

---

### 3.4 Power-path mux

![Power path](images/02-power-path.png)

**`U2` `TPS2116DRL`** — a 2:1 priority power multiplexer choosing between USB and battery.

| Pin | Connection |
|---|---|
| `VIN1` (3) | `USB_VBUS` |
| `VIN2` (6) | `P+` (protected cell) |
| `VOUT` (2, 7) | `LDO_IN` |
| `MODE` (5) | `USB_VBUS` → **priority mode** |
| `PR1` (4) | `R38`/`R51` divider from `USB_VBUS` |
| `ST` (8) | status → ladder |

**Priority mode with a threshold divider.** `R38` = 300 k, `R51` = 100 k, `V_REF` = 1.00 V:

```
V_switchover = 1.00 V × (300k + 100k) / 100k = 4.00 V   (≈3.63–4.39 V worst case)
```

Above ~4.0 V on USB, the board runs from USB and the battery is untouched; below it, the mux
hands over to the cell. **Break-before-make** switching (~8 µs) prevents the two sources
shorting; `C4` (22 µF) on the output holds the rail up across the gap. The device also blocks
reverse current at ~42 mV, so a charged battery cannot back-feed a collapsed USB rail.

Lowering `R38` is *not* a free improvement — the threshold spread is already wider than a narrow
LDO-headroom guard band. `ST` is a selection/status output, **not a USB-present comparator**: it
can also read low when a channel is disabled or in thermal shutdown (see §3.7).

**Why a mux rather than diode-OR?** A diode-OR wastes a forward drop continuously and cannot
express priority. The TPS2116's ~40 mΩ FET path costs almost nothing, and priority means the
battery genuinely rests while USB is present.

---

### 3.5 3.3 V regulation

![LDO](images/03-ldo.png)

**`U3` `TLV75533PDBVR`** — 500 mA LDO, fixed 3.3 V, ~25 µA quiescent. *(Its pins 1/5 (OUT/IN)
are swapped relative to the AP2112K-3.3, so the two are not pin-compatible.)*

`EN` is tied to `VIN`, so the rail is **always live** whenever any source is present. There is
no hardware off switch — "off" means ESP32 deep sleep. This is a deliberate simplification
consistent with an e-paper device: the display holds its image with zero power, so "off" and
"asleep" look identical to the user.

Decoupling is generous: `C4` 22 µF in, and on the output `C6` 22 µF and `C32` 22 µF, plus 1 µF and 0.1 µF
locals. (`C10`, 10 µF since Rev 1.04, is the e-paper boost's input capacitor and sits on `EINK_3V3`, behind the PTC `F6`
([§6.2](#62-charge-pump)). `C37` is 1 µF on the switched `SD_VDD` rail — see
[§5](#5-storage--4-bit-sdmmc).)

**The frontlight boost does *not* run from 3V3** — it is fed from `LDO_IN`, upstream of the LDO, through the PTC `F3` ([§7](#7-frontlight-driver)).
Boosting to ~20 V from a rail an LDO has already dropped would be a pointless double conversion,
and it would put ~130 mA through a small SOT-23-5. The designer's schematic note says exactly
this: *"Powered via LDO_IN source instead of 3V3 to reduce stress on LDO output power."*

> **U3 shares a 500 mA budget** between the ESP32, SD card, panel logic and touch. That is the
> module's own recommended-supply figure for the MCU alone, so there is no established worst-case
> margin, and the LDO's dropout/thermal behaviour **on USB** at high sustained load is the
> qualification item. **The thermal worst case is USB, not battery**: on USB the LDO drops
> ≈1.55 V, and the SOT-23-5 (DBV) package's ≈231 °C/W puts the junction past 125 °C at roughly
> **280 mA** at room temperature and ≈240 mA in a warm case — so treat ~250 mA continuous as the
> USB ceiling. On battery it drops 0.2–0.9 V and dissipates ≤0.18 W at 200 mA, which is a
> non-issue. Point the thermocouple at the USB case. The expected duty cycle
> (transient SD/Wi-Fi, no continuous refresh) makes this likely fine, but it is measured, not
> assumed — see
> [DESIGN_REVIEW.md](../DESIGN_REVIEW.md) §3 for the full thermal treatment and the thermocouple
> plan.
>
> **Headroom to the ESP32-S3's 3.0 V minimum is also unmeasured, not just heat.** Chain math
> (mux `RON` + LDO dropout at 500 mA) leaves only a few hundred millivolts of margin at a
> battery voltage — around 3.3 V — that neither the on-board protection nor a healthy cell
> would consider "empty." What likely keeps this from mattering in practice is firmware: it
> already treats battery voltages near 3.3 V as effectively 0 % and should be shutting the device
> down well before this region. **Do not expect the bulk capacitance to cover a Wi-Fi TX burst**
> — about 40 µF effective (a little less now that `C10` sits behind `F6`) holds a 355 mA pulse for about 5.6 µs before the rail has sagged 50 mV, while
> a Wi-Fi frame lasts hundreds of microseconds to milliseconds. The capacitors smooth the
> microsecond edges; the LDO supplies the whole burst. That firmware behavior is not
> hardware-verified here (see [DESIGN_REVIEW.md](../DESIGN_REVIEW.md) §3), so it is worth a
> bench check — sweep a bench supply 4.2→3.3 V while pulsing Wi-Fi TX and watch for brown-out
> resets — but it is not treated as a build-blocking concern.

---

### 3.6 Battery monitoring

![Battery monitor](images/06-batt-monitor.png)

`R12` / `R10` (1 M / 1 M) divide `P+` by two into `IO8` (`BAT_MONIT`), with `C8` (1 µF) as a
reservoir.

- 4.2 V (full) → 2.10 V
- 3.0 V (empty) → 1.50 V

Both sit comfortably inside ADC1's range.

**Why 1 MΩ resistors?** Idle current. 2 MΩ total draws ~2 µA — significant when the whole
board sleeps in the tens of µA. The trade-off is ~500 kΩ source impedance, well above the
ESP32 ADC's ~10 kΩ preference, which is what `C8` compensates for: it holds charge during the
sampling window (RC ≈ 0.5 s). The designer's note reads *"High resistor values → low idle
current."*

**It measures `P+`, not `B+`** — downstream of the protection and reverse-polarity FETs. That
is the right choice: the divider current flows *through* the protection (so the DW01A can cut
it at over-discharge), and a reversed cell cannot drive the ADC pin positive through this path.
The cost is a load-dependent offset. The resistance `BAT_MONIT` actually sees is the FS8205A
pair, `Q3`, `R27`, `Q8` and the traces — **≈0.24–0.27 Ω typical, ≈0.35 Ω worst case** — so the
offset is about **12–14 mV at 50 mA and 120–135 mV at 500 mA** (up to ≈175 mV). `U2` is not in
that path: the divider taps `P+`, upstream of the mux. Sample when the radio is quiet. This is a
slow monitor, not a fast brownout detector.

---

### 3.7 USB / charge status

![USB status ladder](images/17-usb-status.png)

Two open-drain status signals (`ST` from the mux, `CHG` from the charger) are encoded onto **one ADC pin**
(`IO9`, `USB_STAT`) through a resistor ladder — a neat piece of pin economy. Each asserted signal pulls its resistor to ground
against the 1 MΩ pull-up (`R70`); `C23` = 0.1 µF filters it and holds the node steady while the
ADC samples.

**The ladder is scaled for sleep current** — `R70` 1 M, `R17` 2 M, `R67` 510 k,
`C23` 0.1 µF, all JLC Basic parts. On battery it
draws **1.1 µA** (a ladder a tenth of these values would draw 11 µA). The price is speed: the node is
high-impedance (up to 667 kΩ) and takes **about half a second to settle** after a state change,
which is irrelevant for "is it charging?" but means firmware must not poll it quickly or turn on
the pin's internal pull-up/pull-down (≈45 kΩ, which would swamp a 1 MΩ ladder).

| State | Asserted | `USB_STAT` (ideal) |
|---|---|---:|
| `CHG` off: charger idle, charge finished, no cell, or a stopped charge (USB healthy, or no USB fault to report) | none | **3.30 V** |
| On battery (unplugged, or USB too weak to charge) | ST | **2.20 V** |
| Charging (the first charge after plug-in or cell insertion) | CHG | **1.11 V** |
| Charging, weak USB (mux has fallen back to the battery) | ST + CHG | **0.95 V** |

The three normal states are **2.20 / 1.11 / 3.30 V**. The weak-USB row (0.95 V) is the charging
state seen while a sagging source has pushed the power-path mux onto the battery; with the decode
windows in [§13.1](#131-firmware-contract--things-the-board-needs-firmware-to-do) it resolves to charging.
There is no "charge complete" level: the charger marks only the first charge, so a finished charge and an
idle charger read the same 3.30 V.

**`CHG` marks only the first charge.** It is low during the charge that starts at USB plug-in, at cell
insertion (releasing `TS` counts) or when a flat cell enters pre-charge. Later top-ups, which start when the cell
falls below 4.04–4.16 V, run with `CHG` off, and so does a charge that has stopped. It also stays low if the
first charge pauses for temperature. Plugging in at any charge level shows as charging, because every power-up
starts a charge (TI SLUSCE2 Figure 7): on a full cell it ends within about a minute, or a few minutes for a
cell that has rested for hours.

**The 3.30 V cases are told apart by `P+`.** Firmware reads `P+` = 2 × `BAT_MONIT`
([§3.6](#36-battery-monitoring)): about 4.0 V or more is a full cell, near 0 V is no cell, and a cell present
below about 4.0 V is a stopped charge (the 10 h timer ran out, the input is above 6.6 V, or `TS` is out of
range). The decode is in [§13.1](#131-firmware-contract--things-the-board-needs-firmware-to-do).

**`ST` reports which input the mux picked, not whether a cable is attached** — it asserts
whenever the mux is on the battery. So `ST`+`CHG` is not a contradiction: it means **"USB is
attached and charging, but too weak to run the load, so the load is on the battery"** — a
genuine "weak charger/cable" diagnostic. With no series diode, a compliant source keeps `USB_VBUS`
above the switchover even at 1 A, so this state appears only with a marginal source.

**There is no "no battery fitted" level.** With **no cell at plug-in**, the charge-enable gate never
releases `TS`, the charger stays off and `USB_STAT` reads a steady **3.3 V** — the same as charger
idle — with `P+` near 0 V. If the **cell is unplugged while USB is already present**, `USB_STAT` also
reads a steady **3.3 V**: the charger's own output keeps the detector released, and the BQ21040's
battery-detect routine cycles `P+` between about 4.2 V and 3.8 V in 25 ms steps, which `BAT_MONIT` averages
to about 4.0 V. There is no blink on `USB_STAT` to look for.

> **Firmware cautions** (see [DESIGN_REVIEW.md](../DESIGN_REVIEW.md) §9, written for the Rev 1.0–1.02 charger)**:**
> - **Idle 3.3 V can top-code** the ESP32-S3 calibrated ADC range — do not require a reading
>   *above* ~3.10 V to recognize idle, or you will misclassify it.
> - `ST` low is **not** proof of physical USB absence (it also covers disabled/thermal states).
>   Calibrate on the real device over source voltage.
> - On battery the level should be the designed **2.20 V**, because TI specifies all the BQ21040's
>   pins high-impedance when USB is absent (SLUSCE2 §8.3.1). Read it once on a built board.

---

## 4. The processor

![MCU](images/07-mcu.png)

**`U4` ESP32-S3-WROOM-1-N16R8** — dual-core Xtensa LX7, Wi-Fi + BLE, with **16 MB flash + 8 MB
octal PSRAM**. PSRAM matters here: a 4.26" panel at 800×480 needs meaningful framebuffer space,
and e-reader firmware wants room for page rendering and font caches.

**Native USB.** `IO19`/`IO20` connect directly to the USB-C connector's D−/D+ — the S3 has a
USB OTG peripheral, so there is **no CH340/CP2102 bridge**. That removes a part, its power draw
and its driver headaches, and it enables USB Mass Storage (exposing the SD card to a host) and
native DFU. `EN` has 10 kΩ / 1 µF (`R7`/`C5`) startup timing, with `SW11` reset through 100 Ω
(`R63`). There is **no UART DTR/RTS auto-reset circuit** — UART RX/TX come out on `TP1`/`TP2`.

**`SW6` is there for firmware that can turn off USB-Serial-JTAG.** `SW6` (BOOT, `IO0`) is fitted from Rev 1.04 (it
was DNP before), and `IO0` has no other pad, so without it download mode depends on USB-Serial-JTAG. Firmware that
disables that peripheral (for example by claiming the USB-OTG peripheral for mass storage) or that crashes early leaves
no way back in without a button or soldering to `IO0`. Hold `SW6` while tapping `SW11` to enter download mode
([§9.3](#93-boot--reset)).

> **Self-powered USB needs a disconnect policy.** After USB removal the MCU stays powered from
> the battery, and there is **no dedicated VBUS-sense GPIO**. Espressif's self-powered
> USB-OTG/TinyUSB configuration expects VBUS monitoring; `USB_STAT` is an analog status mixture,
> not a drop-in digital `vbus_monitor_io`. Firmware may implement a qualified software
> detect/disconnect path but must not equate `ST` with physical USB presence. See
> [DESIGN_REVIEW.md](../DESIGN_REVIEW.md) §3.

### Strapping and JTAG-overlapped pins

Boot straps `IO0`, `IO3`, `IO45`, `IO46` must be at valid levels at reset; attached accessories
on the expansion header must respect this (setting a software pull afterward cannot repair a
wrong sampled strap). `IO46` is a **normal bidirectional pin** — the ESP32-S3 has no input-only
pins (those were `GPIO34`–`GPIO39` on the original ESP32) — but it *is* a strapping pin with an
internal pull-down, and it must read **LOW at reset**. **`IO39`–`IO42` overlap JTAG roles**, so firmware
must configure them for their board functions (`I2C_SCL`, `COLOR_SEL`, `TP_INT`, `PWM_LED`);
do not assume a debug configuration is harmless to the connected peripherals.

### `IO35`/`IO36`/`IO37` — the PSRAM pins

`IO37`/`IO36`/`IO35` are consumed internally by the PSRAM bus on **octal-PSRAM** parts (the
`R8` variants, including the `N16R8` fitted here) and **must not be connected or probed**. On
every other S3 variant they are ordinary free GPIO. They are **not broken out** on this board —
IO35–37 have no pads or vias. (The `TP3`–`TP5` designators serve the frontlight driver, not
these pins — see [§12](#12-test-points--mounting).) If IO35–37 are ever exposed for
non-octal builds, keep the stubs short so an `R8` build cannot load a DDR PSRAM line.


## 5. Storage — 4-bit SDMMC

![SD card](images/08-sdcard.png)

`J7` is a **push-push** microSD socket wired for **4-bit SDMMC**, not SPI. That is a deliberate
performance choice: 4-bit at ~40 MHz is roughly 8× the throughput of 1-bit SPI, which matters
when loading page images or large fonts.

**Contact pinout (identical across the original, TF PUSH and GCT parts):**
`1 DAT2, 2 DAT3, 3 CMD, 4 SD_VDD, 5 CLK, 6 GND, 7 DAT0, 8 DAT1`. Shield/detect pins are
grounded — there is **no independent firmware card-detect signal**.

**Bus conditioning (verified against the netlist):**

| Function | Parts |
|---|---|
| Series termination, all 6 lines | `R21`–`R26` = 33 Ω |
| Pull-ups on DAT0–3 + CMD (to `SD_VDD`) | `R8`, `R9`, `R53`, `R54`, `R55` = 10 kΩ |
| ESD on **CLK, CMD, DAT2, DAT3** | `U1` TPD4E1U06 |
| ESD on **DAT0, DAT1** | `U9` TPD4E1U06 (its spare channel covers expansion `IO46`) |

**33 Ω series resistors** damp reflections — the ESP32's ~30–40 Ω output impedance plus 33 Ω
brings the source close to the ~60 Ω trace impedance (slightly over-damped, good for EMC).
**Pull-ups on data and command, none on clock** — per the SD spec, DAT/CMD are bidirectional
and idle high while CLK is always driven. The pull-ups return to switched **`SD_VDD`**, not
`3V3` (see below). CLK has no pull-up.

### Power gating

The card's `VDD` is **switched** — `Q7` (AO3401A P-FET) with `R40` (100 k) holding the gate off
by default, driven from `IO10` (`SD_ACTIVATE`) through `R78` (1 k). There is no gate slow-down, so `Q7` turns
on in microseconds into `C36`/`C37` (≈1.1 µF) plus the card's own capacitance — faster than the SD spec's
suggested VDD ramp, and a brief dip on 3V3 of a few hundred mV is possible (modelled: ≈0.1 V at `U4` with no card,
≈0.27 V with a typical card, and ≈0.3 V, bottoming near 3.0 V, if the card is switched on at the peak of a 350 mA
Wi-Fi burst, against a brownout threshold of ≈2.4–2.8 V depending on its setting); if card
init glitches, add 47–100 nF from `Q7`'s gate to 3V3 (τ ≈ 50–100 µs with `R78`). Once the card is on, 50–200 mA
read/write bursts cost only 10–40 mV; the realistic way to brown out is toggling `SD_ACTIVATE` at kilohertz rates,
faster than the bulk capacitors recharge. Polarity, stated plainly on
the schematic: **`SD_ACTIVATE` LOW = ON, HIGH (or high-impedance with internal pulls disabled)
= OFF** through `R40`. No actively latched high GPIO is required during sleep — the 100 k pull-up
wins uncontested, and `IO10` (not a strapping pin, no power-up glitch, no reset pull) comes out
of reset with the card unpowered until firmware asks for it.

**Why gate it?** An idle-but-powered SD card draws 0.2–2 mA depending on brand — up to ~20× the
board's sleep budget, with no reliable "sleep" command in SD mode. Cutting power is the only
deterministic fix.

**Everything on the card's rail is switched with it.** All five pull-ups and both decoupling
caps (`C36`, `C37`) connect to `SD_VDD`. If the pull-ups stayed on the always-on rail they would
inject current into the card's I/O pins while its supply was at 0 V, phantom-powering it through
its ESD structures. `R77` (100 k) bleeds the rail down when gated off (RC ≈ 0.11 s no-card;
the card adds capacitance). SD cards need `VDD` below ~0.5 V for a true reset, so the schematic
requires **all data signals driven low before power-off**; verify `SD_VDD` actually reaches a
low level before assuming a short off interval is a real power cycle.

**The battery normally sits in front of the card slot.** In the usual layout the cell occupies
the board's cut-out directly in front of `J7`, so you lift or slide the battery aside to insert
or remove a card. That is intended, not an oversight: the card is not meant to be swapped often,
and keeping the cell there is what makes the bay and the slot both fit on a 60 mm-wide board.

> ### Socket footprint — an open mechanical item
>
> `J7` uses a project-local **dual-source** land
> (`microSD_dualsource:microSD_PushPush_TFPUSH-MEM2075`) intended to accept either the SHOU HAN
> **TF PUSH** (LCSC `C393941`, for JLC-assembled builds) or the GCT **MEM2075** (DigiKey, for
> hand builds). The electrical contacts match, but the **mechanical fit is unresolved**:
> the two parts' locating pegs and keepouts differ, so peg-vs-hole fit is the open question.
> The board uses a slot + round-hole compromise. **Confirm the
> actual socket's pegs/feet against the board before ordering assembly.** Full measurements and
> disposition are in [DESIGN_REVIEW.md](../DESIGN_REVIEW.md) §6.

---

## 6. Display interface

### 6.1 24-pin e-paper connector

![E-paper interface](images/09-epaper.png)

`J2` is a 24-pin, 0.5 mm-pitch ZIF (`FH34SRJ-24S-0.5SH`) — the de-facto standard for this
panel class, which is what makes the board display-agnostic.

| Pin | Signal | Connection |
|---|---|---|
| 1, 4 | NC | — |
| 2 | `GDR` | gate driver → `Q4` gate |
| 3 | `RESE` | current sense → `R14` / `Q4` source |
| 5 | `VSH2` | `C17` 4.7 µF/50 V |
| 6, 7 | `TSCL`, `TSDA` | NC (touch uses `J4`) |
| 8 | `BS` | **GND** → 4-wire SPI mode |
| 9 | `BUSY` | `IO48` |
| 10 | `RST` | `IO47`, + `R5` 10 k pull-up |
| 11 | `DC` | `IO21` |
| 12 | `CS` | `IO14` |
| 13 | `SCLK` | `IO13` |
| 14 | `SDI` | `IO12` |
| 15, 16 | `VDDIO`, `VCI` | `EINK_3V3` (3V3 behind the PTC `F6`, §6.2), with `C22` |
| 17 | `VSS` | GND |
| 18–24 | `VDD`,`VPP`,`VSH1`,`VGH`,`VSL`,`VGL`,`VCOM` | decoupling / charge-pump rails |

All SPI and control lines carry 33 Ω series resistors (`R29`–`R34`), matching the SD bus.

**`BS` tied to GND** selects 4-wire SPI (separate D/C pin), letting the panel use a normal
hardware SPI peripheral. **`R5` (10 k) pull-up on `RST`** — the annotation explains it:
*"pull-up on RST recommended to avoid epd wakes when in deep sleep."* Without it a floating
reset can let the panel self-wake and silently drain the battery. **`CS` has no discrete
pull-up** — firmware should establish an inactive `CS` before clock activity and hold defined
panel control levels in sleep (a `CS` pull-up is an optional improvement, not a
wiring defect).

> **Bench check — can `RST`/`BUSY` back-feed the module's flash supply in deep sleep?**
> `IO47` (`RST`) and `IO48` (`BUSY`) are the S3's `SPICLK_P`/`SPICLK_N` pads. ESP32-S3 datasheet
> v2.2 Table 2-1 gives their supply as `VDD_SPI`/`VDD3P3_CPU`, chosen by an eFuse bit (note 3;
> ESP-IDF documents that bit for `GPIO33`–`GPIO37` only), and its note 4 has these two pins
> running at the `VDD_SPI` voltage on the 1.8 V `R8V`/`R16V` chips — so `VDD_SPI` is the likely
> supply. ESP-IDF powers `VDD_SPI`, the in-module flash/PSRAM supply, down in deep sleep. If these
> pads do sit on `VDD_SPI` in this module, `R5` (10 kΩ to 3V3) and the SSD1677, which drives
> `BUSY` HIGH throughout its own deep sleep, can feed that dead rail through the pads' protection
> diodes: an estimated **100–300 µA**, roughly two to five times the whole sleep floor
> ([§16](#16-design-notes--conventions)), and unverified. Check it on a built board. In deep
> sleep, measure across `R5` itself: it should read ≈0 V, and every 0.1 V is 10 µA flowing into
> `IO47`. Deep-sleep current with the `J2` flex unplugged and plugged in should differ by only a
> few µA (the panel's own deep-sleep draw is 2–6 µA); a larger gap points at the `BUSY` path, or
> at a panel that never reached deep sleep (≈40–70 µA in its ordinary sleep mode). If either
> shows up, the remedy is to move `RST`/`BUSY` to pads powered from `VDD3P3_RTC` or
> `VDD3P3_CPU` — ESP-IDF forces `VDD_SPI` off in deep sleep regardless of configuration, so there
> is no simple firmware fix.

**Every panel rail is decoupled**, with the HV rails explicitly rated **50 V**: `C13`–`C17`
(4.7 µF/50 V), `C18`–`C20` (1 µF). **Keep the 50 V rating** on any substitution — effective
capacitance under bias is a separate qualification.

### 6.2 Charge pump

The e-paper panel needs roughly **±22 V** gate rails and ±15 V source rails, generated on-board.
`L1` and `Q4` form a boost stage whose switch node (`EINK_SW`) feeds two rectifier legs: `D5`
produces the positive rail (`PREVGH` → `VGH`), while `C11` with `D6`/`D4` forms an inverting
charge pump for the negative rail (`PREVGL` → `VGL`). `D4`–`D6` are B5819W (40 V Schottky).

**Supply path (new in Rev 1.03).** The boost (`L1`, with its input capacitor `C10`) and the panel's logic supply
(`J2` pins 15/16, `VDDIO` and `VCI`, with `C22`) run from the net `EINK_3V3`. That is `3V3` through the PTC `F6`
(Bourns MF-FSMF010X-2, 0.10 A hold, 0.30 A trip), which sits in the trunk east of the hub. A fault in the e-paper
block trips `F6` instead of loading the whole `3V3` rail. The touch feed is tapped upstream of `F6`, so a touch
fault and a display fault do not take each other down. On the first boards, measure the `EINK_3V3` current and
ripple at `J2` pins 15/16 during a full refresh: the panel's logic supply now sits behind `F6`
([NEXT_REVISION.md §6](NEXT_REVISION.md#6-verification)).

**The panel drives its own supply.** `GDR` (panel pin 2) switches `Q4`'s gate; `RESE` (pin 3)
is the panel's current-sense return through `R14` (2.2 Ω). The panel's internal controller decides
switching frequency and peak current — the board only supplies the passive power train. This is
architecturally important: the HV rails automatically match whatever panel is fitted, which is a
large part of how one board supports many displays. `R15` (**1 MΩ**) pulls `Q4`'s gate down so the
pump stays off when the panel is unpowered or high-Z. 1 MΩ is the value
in Good Display's reference circuit for this panel (`GDEQ0426T82` datasheet §8.2, `R1` = 1 M),
and it keeps the pull-down from fighting the panel's `GDR` driver.

**`R14` = 2.2 Ω.** Yageo `RC0603FR-072R2L` is the prime part, ordered at JLC as
`C22939` — a UNI-ROYAL `0603WAF220KT5E`, JLC **Basic**, so it carries no Extended-part fee.
It matches the SSD1677 reference design's sense resistor exactly, and with `L1` (below)
also at the reference inductance, the pair sits on the reference operating point.
Modeled safe against every component rating (peak current and per-pulse energy stay
far under `L1`'s Isat and `Q4`'s current
rating), but this **has not been bench-verified** — scope `GDR`/`RESE` and confirm `VGH`/`VGL`/
`VSH` settle within SSD1677 spec (Table 11-1) on a built board.

A **larger** sense resistor terminates each pulse at a **lower** peak current — less ripple,
lower EMI, gentler duty on `Q4`/`L1` — at the cost of less energy per cycle, so the rails come up
more slowly; a **smaller** resistor is the opposite tradeoff. If a future display shows slow
refreshes or sagging gate rails, this is the resistor to lower; if it shows overshoot or
ringing, raise it.

**`L1` = 47 µH.** **Laird `TYS5040470M-10`** is the prime part (DigiKey-direct,
active, 5.00×5.00×4.20 mm, shielded — confirmed against Laird's own datasheet, "magnetic shielded
structure" — Isat 1.1 A, DCR 272 mΩ max, rated current 1 A, ~$0.41/$0.34/$0.28 at qty 1/10/100),
with **Sunltech `SLW5040S470MST` / LCSC `C206267`** as the JLC-build part — 5.0×5.0×4.0 mm,
shielded, Isat 1.3 A, DCR 650 mΩ, ~$0.046/pc at qty 10 dropping to $0.024/pc past qty 10k. Both
parts are shielded and the same physical size, so there's no shielding or footprint asymmetry
between the two builds. *(A Bourns part is only semi-shielded, so it is not
used.)*

**Why:** the Solomon Systech SSD1677 datasheet (§13, Table 13-1) specifies 47 µH / 2.2 Ω for this
exact boost stage, so the board matches the reference design rather than carrying an open
qualification question.

**Footprint and placement.** `L1`'s land is
`Inductor_SMD:L_APV_ANR5040` (1.4×4.2 mm pads at ±1.85 mm — 2.3 mm gap, 5.1 mm span). Both parts solder correctly to that land: it matches
Laird's own terminal dimensions and sits within Bourns'/Sunltech's published recommended patterns (about
1.5 mm pads, 2.1 mm gap). Copper clearance from the pads to the nearest
different-net copper is ≥0.87 mm, and there are no vias under the part.

`EINK_SW` copper is 15.4 mm
(no vias). On Rev 1.03 the `C10`→`L1`→`Q4`→`R14` pad-center loop area was **roughly 20–27 mm²**, depending on
how the four pad centers are joined. In Rev 1.04 `R14` stands upright about 2 mm closer to
`J2`: the ground copper from it back to `C10` is longer than on Rev 1.03 (about 15 mm against 11 mm), and the
loop that includes that copper is still smaller (about 19 mm² against 28 mm²; from the copper geometry, not
simulated). The inductor's larger body is what makes the loop bigger than a small part would. That is a modest
EMI/ripple penalty, not a functional problem, and only a bench check of the rails (below) can say whether it matters. When 3V3 first comes up, `L1` charges `C14` (4.7 µF, through `D5`
to `PREVGH`) and `C11` (4.7 µF, through `D6` to ground) in parallel: about 9.4 µF nominal and 8.4 µF at bias, an
LC half-period of 62–66 µs. 3V3 itself takes about 165–175 µs to rise (`U3`'s current limit charging the ≈28 µF
on the rail), slower than that half-period, so the start-up peak is about 0.3 A in simulation, well under the
1.1 A Isat of the Laird part. A 3V3 step much faster than the half-period, which this board does not produce,
could ring toward 1 A or more, so check the 3V3 ramp time and the `GDR`/`RESE` waveforms together. (These
figures are for Rev 1.02, where `L1` ran from `3V3` directly; `F6` now adds series resistance in that path.)

> **`Q4` = Infineon IRLML6346TRPBF (JLC `C67276`).** A **BSS138** does not meet the panel
> supplier's switch-device criterion (`R_DS(on)` ≤ 0.4 Ω with a low
> gate-drive guarantee; the BSS138 is 3 Ω max at 4.5 V). The IRLML6346 (80 mΩ at 2.5 V) sits on
> the same SOT-23 pads; make sure the factory BOM carries `C67276`. Verify panel-driven switching
> on the bench. `Q5`/`Q6` only select the ~15 mA frontlight branches and are BSS138. See
> [DESIGN_REVIEW.md](../DESIGN_REVIEW.md) §7.

---

## 7. Frontlight driver

![LED driver](images/10-led-driver.png)

Optional block, for panels with a bonded frontlight (or an external light strip).

**`U10` `TPS923610DRLR`** — a synchronous boost LED driver, up to 24.5 V. It boosts `/LED_VIN`
(`LDO_IN` through the PTC `F3`, below) to the string's forward voltage on `LED_SW`, which feeds the anodes of
both LED strings; each string's cathode returns through its own N-FET (`Q5` warm, `Q6` cool) to the shared sense
resistor `R37`. `U10` sits on TI's DRL0006A example land pattern (footprint `U_DRL0006A_6L_TI-LAND`, 0.67 × 0.30 mm
pads over a 1.48 mm span), with a "U10 pad pitch" rule in `silkscreen_pcb.kicad_dru` for the 0.20 mm gaps between
its pads.

**Input PTC `F3` (new in Rev 1.03).** `F3` (Bourns MF-FSMF010X-2, 0.10 A hold, 0.30 A trip) joins `LDO_IN` to the
boost's input net `/LED_VIN`, which carries `C12` (`U10`'s input capacitor, kept on the `U10` side so its ripple
does not run through the PTC), `L2` and `U10` `VIN`. It is there because of field failure case 1
([BOARD_FAILURES.md](BOARD_FAILURES.md)): a fault in the boost stage drew less than 1 A, too little to trip `F1`,
and burned. With `F3`, a short on the boost trips the PTC in seconds instead. A PTC trips on its own heat, and
copper carries that heat away, so `F3` has **no copper pour within 1 mm of its pads, on either layer** (a rule area
on the board). That keep-out sets the trip time: for a 7 Ω short from a 3.0 V cell at 25 °C the worst part trips in
about 6 s with it, against about 30 s without
([BENCH_THEORY.md §2.4](records/audit-2026-11-03/BENCH_THEORY.md#24-the-studys-model-with-these-numbers)). A tripped `F3`
looks like a dead light on a working board; firmware can flag "light commanded on but `LED_MONIT` ≈ 0"
([NEXT_REVISION.md](NEXT_REVISION.md#4-firmware-changes-no-hardware), F5). At 100 % from a low cell, `F3`'s series
resistance can put `U10` into undervoltage lockout, which is why the firmware keeps the 50 % brightness cap and
allows 100 % only above about 3.8 V on battery (F6).

**Constant-current, not constant-voltage.** `U10` regulates `FB` to a ~195–206 mV reference
across `R37`:

```
I_LED = ~200 mV / 15 Ω ≈ 13.3 mA   (nominal 13.3, up to ~13.9 mA with reference + R tolerance)
```

**Target load:** the GDEQ bonded frontlights are **V_f ≈ 15 V, I_f ≤ 15 mA** per channel.
`R37` = 15 Ω sets a ~13.3 mA ceiling at full `ADIM` duty (≈13.9 mA worst case) — deliberately under the panel's
maximum. The boost runs at ~15 V out from a
3–5 V input, well inside the 24.5 V ceiling. Brightness is dimmed from that ceiling by `ADIM`.

### Warm / cool selection

Both LED strings share **one boost and one sense resistor**; colour is selected by which
string's return path is closed:

- `COLOR_SEL` (`IO40`) → `Q5` gate (warm)
- `COLOR_SEL` → `U12` (74LVC1G04 inverter) → `COLOR_SEL_INV` → `Q6` gate (cool)

Because `U12` inverts, the **static** case is one string on and one off — using an inverter
rather than two GPIOs makes "both strings driven on" impossible in steady state and frees a pin.
The shared `R37` sets total steady current regardless of which string conducts, so a firmware
fault cannot double the *steady* load.

> **What the inverter does *not* guarantee.** On a colour transition, propagation delay and gate
> charge can produce a brief **overlap** or a brief **both-off** interval — the "exactly one
> string ever conducts at every instant" claim is too strong. This matters only transiently, but
> qualify it if you drive fast colour blending. (See [DESIGN_REVIEW.md](../DESIGN_REVIEW.md) §8.)

`R49`/`R50` (1 M) bleed the two cathode nets so neither floats when its FET is off (so "off" is
microamp-leaky, not mathematically zero). `R75` (100 k) holds `COLOR_SEL` low at boot so the
inverter never sits at mid-rail (which would draw shoot-through).

### Colour-temperature blending

Intermediate CCT is produced by **time-multiplexing `COLOR_SEL`** — the duty cycle becomes the
warm/cool mix. Because total current is set by the shared sense resistor, CCT and brightness are
close to orthogonal (`COLOR_SEL` duty → colour, `ADIM` duty → brightness), the main coupling
being a 10–20 % efficacy difference between warm and cool dies.

The binding constraint on blend frequency is `C9` re-slew: on a color switch the boost must move
`LED_SW` to the new string's forward voltage, and it can only *discharge* `C9` (= **4.7 µF/50 V**
nameplate) through the LED current, so `t ≈ C9 × ΔV_f / I_LED`.

> **Warm/cool blending has been demonstrated on prototypes.** When adapting the firmware or
> using a different panel, measure ΔV_f between the two strings and each branch's current and
> output voltage at full and low brightness, and derive
> any needed blanking/dwell from those results. If ΔV_f turns out large, prefer reducing `C9`
> over slowing `COLOR_SEL` into the flicker-visible region. (See [DESIGN_REVIEW.md](../DESIGN_REVIEW.md) §8.)
>
> **`C9` is 4.7 µF/50 V, which slows this re-slew.** A
> 1 µF/50 V/X7R/0805 part derates to roughly 0.6–0.8 µF effective at the 15–24 V the LED rail runs at —
> below TI's own recommended COUT minimum (1 µF effective) for the TPS923610 — so the value is
> 4.7 µF/50 V (Samsung `CL21A475KBQNNNE` prime / Samwha `CS2012X5R475K500NRE`, LCSC `C513770`, the same
> part as `C11`/`C13`–`C17`), inside TI's stated 1–4.7 µF window. TI's architecture keeps that from
> being a *PWM-dimming* flicker risk: the ADIM PWM signal chops the IC's internal reference, which is
> low-pass-filtered *before* it reaches the current-control loop, so there is no PWM-edge current transient
> at the LED string for a bigger `C9` to smear (TI datasheet §7.3.8). The cost is this blend re-slew:
> with a derated effective capacitance of roughly 1–2 µF at operating bias, a 1 V string difference at
> 13.3 mA settles in about 100–150 µs (up to ~350 µs at the full 4.7 µF nameplate) against ~75 µs with a
> 1 µF part — almost certainly imperceptible for a color-temperature blend, but an estimate, not a
> waveform, and blending is unvalidated. **Check blend timing on the bench at the populated value.**

### Brightness and enable

`PWM_LED` (`IO42`) drives `ADIM`. Despite being a PWM input this is **analog** dimming: the part
chops its internal reference at the PWM duty and low-pass filters it, so `V_FB = duty × V_ref`
and the LED current is genuinely DC — **no visible flicker**, which matters for a reading light.
TI's recommended carrier is **10–200 kHz**.

> **Two timing facts firmware must honor** (see [DESIGN_REVIEW.md](../DESIGN_REVIEW.md) §8)**:**
> - **`ADIM` is also the enable, and enabling needs an initial HIGH pulse longer than ~40 µs.**
>   At 20 kHz/50 % each high pulse is only 25 µs — *insufficient to enable*. Give an explicit
>   enable pulse with margin first, *then* apply the dimming waveform.
> - **`ADIM` held low longer than ~2.5 ms shuts the part down** (into a ~130 nA state) and resets
>   latched protection.

### Monitoring, protection and connector

`R39`/`R41` (1 M / 120 k) divide `LED_SW` into `LED_MONIT` (`IO2`) with `C31` (100 nF), letting
firmware watch the boost output and apply a software over-voltage limit. `D3` (SMAJ26A) clamps
transients at the connector and `D8` (PESD2IVN-UX) protects the return lines. `U10`'s own OVP is
~25 V typical.

> **Firmware note — off-state is not zero.** A boost always has a DC path from input to output
> through the inductor and the high-side FET's body diode, so with `U10` disabled `LED_SW` sits
> at roughly `LDO_IN` (through `F3`) minus **a diode drop** (not a fixed 0.7 V; the exact idle voltage depends
> on leakage/load). `LED_MONIT` therefore reads a small non-zero voltage tracking the battery
> when the frontlight is off — the healthy off state, not a fault. The LED string sees far below
> its ~15 V forward voltage, so nothing lights.

> **USB plug-in with a low cell.** With the light off and a depleted cell (≈3.0 V), `U2` moves `LDO_IN` to 5.0 V in
> about 8 µs (its `VOUT` is already above 1 V, so there is no soft-start). That 2 V step into `L2` (10 µH) and `C9`
> (4.7 µF; `Z0` ≈ 1.5–1.6 Ω) gives a damped current pulse of about 0.9–0.97 A in simulation, just under `L2`'s
> guaranteed 1.0 A saturation current (1.3 A typ). Its rated current is lower, 0.85 A (1.0 A typ), because it is
> set by the 40 K temperature rise, a continuous-current limit that a microsecond pulse does not approach. The
> pulse charges `C9`, and so `LED_SW`, to about 5.3–5.8 V through the high-side body diode. With the light
> on, `C9` sits near the string voltage (≈15 V), the body diode is reverse-biased and the step does nothing. This
> is a simulation, not a measurement: scope `LED_SW` and the `L2` current at plug-in on a built board to confirm it.
> It was run for Rev 1.02. `F3` now sits in this path, between `LDO_IN` and `C12`/`L2`, and its series resistance
> can only lower the peak.

**`J3`** is a 6-pin ZIF. **Mapping verified against a physical sample:**
`1 C+, 2 C−, 3 NC, 4 NC, 5 W+, 6 W−` — both positive pins to `LED_SW` (common anode), `C−`/`W−`
the switched returns.

> **Procurement warning.** A supplier FT01C drawing shows a **different, reversed** mapping. The
> physical sample matches the schematic above — **keep this wiring for that
> sample** — but a genuinely differently-wired panel would reverse-bias the LEDs (not merely
> swap colours), which the TVS parts do not make safe. Re-check each lot against the panel's FPC
> drawing. (See [DESIGN_REVIEW.md](../DESIGN_REVIEW.md) §8.)

---

## 8. Touch interface

![Touch connector](images/15-touch.png)

Optional block for `-FT01C`-class panels with bonded capacitive touch.

`J4` is a 6-pin 0.5 mm ZIF. **Default pins: `1 GND, 2 3V3, 3 RST, 4 INT, 5 SDA, 6 SCL`** — a
standard I²C touch-controller interface. `TP_RST` (`IO11`) and `TP_INT` (`IO41`) are dedicated;
SDA/SCL join the shared I²C bus (pull-ups `R47`/`R48` = 2.2 kΩ, sized for fast-mode with the
extra FFC/header capacitance). `U7` (TPD4E1U06) clamps connector pins 3–6, which in the default
mapping are all four signal lines (`RST`, `INT`, `SDA`, `SCL`); pin 2, the supply, has no channel.

**Placement (new in Rev 1.04).** `J4` sits 3.4 mm further from the display-flex slot than on
Rev 1.03 and 2.5 mm toward `J2` (−x), for a panel variant whose touch tail carries a larger
steel-backed IC block close to the fold. `U7` sits beside the connector, turned so that each of
the four lines runs from `J4` through its own `U7` pad and on, with no side branch: 5.8–9.8 mm
from `J4` to the clamp (Rev 1.03: 9.8–15.5 mm, with 5–14 mm stubs). `R46` and `R52` sit beside
`U7`. `TP_INT`, which runs on from `U7` to `R44`, is about 16 mm longer than before.
A fit test on a 3D-printed model passed `J4` 4.4 mm out; it was then set 1 mm nearer the slot, and
that final place has not been tested. By calculation, pulled straight, the usual tail reaches `J4`
with about 1.9 mm to spare with the panel flat on the board and 1.2 mm with it 1.4 mm up, where the
4.26 case holds it; the large-block tail has about 1.4 mm flat and 0.4 mm at 1.4 mm (±0.6 mm). The
usual tail's IC block stops about 0.7 mm short of `U7`'s pads and covers `R43`'s
([CHANGELOG.md](CHANGELOG.md#before-ordering-rev-104)).

![Touch jumper mux](images/15b-touch-jumpers.png)

**The jumper mux.** Touch panels are inconsistent about pin order, so a re-map is built from
0 Ω resistors, and since Rev 1.03 one PTC — swapping **VDD and INT** between connector pins 2 and 4:

| Config | Fitted | Not fitted (DNP) |
|---|---|---|
| **Default** | `F4` (3V3→PIN_2, a PTC), `R44` (TP_INT→PIN_4) | `R43`, `R66` |
| **Alternate** | `R43` (TP_INT→PIN_2), `R66` (3V3→PIN_4, with a PTC on its pads) | `F4`, `R44` |

Also `R46`/`R52` (default SDA/SCL) vs `R45`/`R58` (swapped). The whole alternate mapping therefore removes `F4`,
`R44`, `R46` and `R52`, and fits `R43`, `R45`, `R58` and `R66`; the back silkscreen's touch-option note reads
"unpopulate F4,R44,46,52". From Rev 1.04 the pads of `R43`, `R45`, `R58` and `R66` get no solder paste (they lie
under the steel plate of the larger touch tail; project footprint `r_0603_nopaste`), so the alternate parts are
soldered by hand. **Choose exactly one option in each
pair** — these are mutually exclusive wiring choices, not spare jumpers to fit together. Confirm
the whole mapping against the specific panel before changing them.

**`F4` is a PTC, not a link.** `F4` (Bourns MF-FSMF010X-2, 0.10 A hold, 0.30 A trip) replaced the 0 Ω `R42` in
Rev 1.03, on the same pads and traces, so a fault on the touch tail trips `F4` instead of loading the `3V3` rail.
In the alternate mapping, 3V3 reaches `J4` pin 4 through `R66`: fit a PTC of the same type (MF-FSMF010X-2) on
`R66`'s pads, not a 0 Ω link.

**The alternate option leaves `INT` without a board-level ESD clamp.** `U7`'s four channels sit on
`J4` pins 3–6 only (`TP_RST`, `/PIN_4`, `/PIN_5`, `/PIN_6` in the netlist); nothing clamps pin 2.
With `R43`/`R66` fitted, `TP_INT` lands on that unclamped pin 2, leaving only `IO41`'s on-chip
protection, and 3V3 moves onto the clamped pin 4, where a clamp matters far less. The `SDA`/`SCL`
swap is unaffected: both options keep them on pins 5 and 6.

> **`TP_INT` on `IO41` is *not* an RTC-domain wake pin.** It cannot provide ordinary EXT0/EXT1
> deep-sleep wake on the ESP32-S3 (light-sleep GPIO wake is a separate option). Do not confuse an
> external I²C touch-controller interrupt with the ESP32's internal touch-wake hardware; if
> deep-sleep wake from panel touch is required, revise the pin assignment. There is also no
> discrete `TP_INT` pull-up here — if the controller's INT is open-drain, provide a pull-up or
> configure an MCU pull. (See [DESIGN_REVIEW.md](../DESIGN_REVIEW.md) §10.)

---

## 9. Human input

### 9.1 Button ladders

![Buttons](images/11-buttons.png)

Eight buttons are read on **two ADC pins** using resistor ladders. Each button connects its own
resistor from the ADC node to ground; a 10 kΩ pull-up holds the node at 3.3 V when idle.

**Ladder 1 — `BUTTON_ADC_1` (`IO1`), pull-up `R4` 10 kΩ — the four bottom-edge buttons:**

| Button | Function | Resistor | Voltage |
|---|---|---|---:|
| `SW2` | RIGHT | `R60` 100 Ω | 0.03 V |
| `SW3` | LEFT | `R18` 5.6 kΩ | 1.19 V |
| `SW8` | OK | `R19` 20 kΩ | 2.20 V |
| `SW9` | BACK | `R20` 56 kΩ | 2.80 V |
| — | idle | — | 3.30 V |

Bottom row, as the user faces the screen: **BACK · OK · LEFT · RIGHT** (the board silkscreen
prints `OK`).

**Ladder 2 — `BUTTON_ADC_2` (`IO4`), pull-up `R28` 10 kΩ — the four side buttons:**

| Button | Function | Side | Resistor | Voltage |
|---|---|---|---|---:|
| `SW1` | DOWN(1) | right | `R61` 100 Ω | 0.03 V |
| `SW4` | UP(1) | right | `R11` 12 kΩ | 1.80 V |
| `SW5` | DOWN(2) | left | `R35` 33 kΩ | 2.53 V |
| `SW7` | UP(2) | left | `R36` 68 kΩ | 2.88 V |
| — | idle | — | — | 3.30 V |

The `(1)` pair is the **right** edge and `(2)` the **left**, so page-turns work one-handed from
either side. Grouping both sides onto one ADC pin lets a build populate one side, the other, or
both without electrical change.

**Why ladders?** Pin economy — 8 buttons on 2 pins. On a board that already commits pins to
SDMMC (6), SPI (6), I²C (2) and USB (2), that is the difference between fitting and not.

These are **single-press** inputs: both ladders idle high, and multiple keys form parallel
combinations that can alias other keys (the 100 Ω buttons dominate any combination, usable as a
deliberate priority scheme). Single-press levels decode reliably at ±1 % resistors / ±1.5 % rail;
below regulation the levels move with the rail. Two chords sit within tolerance of a single key and cannot be
told apart by the ADC alone (ladder 1: `SW3`+`SW9` ≈ 1.11 V vs `SW3` alone ≈ 1.19 V, a gap smaller than the
ESP32-S3 ADC's ±50 mV error; ladder 2: `SW4`+`SW7` ≈ 1.67 V vs `SW4` ≈ 1.80 V) — treat any reading that is not
close to one of the six clean levels of its ladder as "ignore". `C27`/`C28` (2.2 nF) are anti-aliasing, **not
debounce** — mechanical bounce (1–10 ms) is handled in software.

**Sleep wake from the ladders is limited.** Both ladders idle at 3.3 V, and only the lowest step of each
(`SW2` RIGHT and `SW1` DOWN(1), ≈33 mV) presents a valid logic low. The ESP32-S3's input thresholds scale with
the pad supply, which is the ladders' own `3V3`, so rail tolerance cancels: a valid low is ≤ 0.25 × VDD
(0.825 V) and a valid high ≥ 0.75 × VDD (2.475 V) (datasheet Table 5-4, specified at 3.3 V / 25 °C).
`SW3` LEFT (1.19 V), `SW4` UP(1) (1.80 V) and `SW8` OK (2.20 V) sit in the undefined band between the two;
`SW5` DOWN(2) (2.53 V, ≈46 mV clear at ±1 % worst case), `SW9` BACK (2.80 V) and `SW7` UP(2) (2.88 V) read as
logic high. A GPIO-level wake (`ext0`/`ext1`, light-sleep GPIO) therefore fires reliably only for `SW1`,
`SW2` and the power button; waking on the other buttons needs the ADC awake
or an extra "any press" line (e.g. a diode-OR to a spare RTC-capable GPIO), which would be a board change. Both caps are placed at the
ESP32 per the schematic annotations. The bottom-switch anchors are spaced 12 / 13 / 12 mm with a
common actuator offset that preserves mirror symmetry.

#### 9.1.1 Front-mounted bottom buttons (optional, hand-fitted)

**As manufactured** the four bottom-edge buttons (`SW2` RIGHT, `SW3` LEFT, `SW8` OK, `SW9` BACK) are
right-angle through-hole tactile switches on the **back** (the assembly side): the `MJTP1117` land, fitted
with the SHOU HAN `TS365ZJ` on the JLC build. Every fitted part on the board is on that one side, so a
one-shot order pays for **single-sided assembly only**, which is the cheapest way to have it built. This is
the full build and nothing in this section changes it.

**Alternative, for a case that wants the buttons on the front face:** leave `SW2`, `SW3`, `SW8` and `SW9`
unpopulated, buy four **APEM `MJTP1243`** yourself (the same vertical 6 × 3.5 × 4.3 mm two-pin part
as the BOOT button in [§9.3](#93-boot--reset)), and solder each one in from the front, with two solder
bridges per button. The button then works exactly as the right-angle one does: same ladder resistor,
same voltage levels, same firmware.

**How it works.** The `MJTP1117` land has four holes. Pads 1 and 2 are the two contacts (GND and the
button's ladder resistor). Pads 3 and 4 are the two large plated mounting holes (ø 1.3 mm, 1.95 mm rings,
7.0 mm apart). **Pad 4 carries no net.** Since Rev 1.03, **pad 3, the hole beside the GND pad, is tied to GND**
(footprint `MJTP1117_FG`, which numbers it 1) on `SW1`–`SW5`, `SW8` and `SW9` (and, on Rev 1.03, `SW11`), so the
metal cover of a fitted right-angle switch is grounded for ESD; pad 4 is left free on purpose, because the signal
bridge below lands on it. The `MJTP1243`'s two legs go in those mounting holes, and two small copper tabs on the **front** connect them
to the contacts:

| Bridge | From (tab on the front) | To (mounting-hole ring) | Result |
|---|---|---|---|
| GND | tab growing from pad 1 (GND) | pad 3 ring (the hole beside the GND pad) | one `MJTP1243` leg is on GND (on Rev 1.03 pad 3 is already on GND, so this bridge is optional and harmless) |
| Signal | tab growing from pad 2 (ladder resistor) | pad 4 ring (the hole beside the signal pad) | the other leg is on the ladder node |

Each tab stops short of its ring by two different measurements, and both matter. **Exposed copper to
exposed copper is 0.30 mm** — the 0.6 × 0.6 mm `F.Mask` window on the tab tip to the ring's own mask
opening, with mask expansion set to 0 — and that is the gap a solder blob actually has to cross.
**Copper edge to copper edge, underneath the solder mask, is 0.151–0.188 mm**, because the mask window
sits entirely on the 0.8 mm tab; the board's minimum clearance rule is 0.15 mm, so this is inside the
rule but with very little to spare. With the solder mask opened over the tab tip, a small
blob of solder from an iron closes the gap. The tabs are plain copper, not parts: they add nothing to the
schematic or the BOM, and left open (every shipped build) the board is electrically identical to one
without them. **The eight tabs (two per button) are intentional and are meant to stay open on a factory build.**
Each is a short `F.Cu` track on the net of the pad it grows from: GND for the pad-1 tab, the button's ladder net
for the pad-2 tab. KiCad reports the four signal tabs as dangling tracks (excluded in DRC); that is expected. They are a DIY
hand-soldering feature — nothing for a PCB fab to populate, bridge or "correct".

| Button | Function | Ladder resistor | If the switch is left permanently pressed |
|---|---|---|---|
| `SW2` | RIGHT | `R60` 100 Ω | ~330 µA idle |
| `SW3` | LEFT | `R18` 5.6 kΩ | ~210 µA |
| `SW8` | OK | `R19` 20 kΩ | ~110 µA |
| `SW9` | BACK | `R20` 56 kΩ | ~50 µA |

(The right-hand column is why the warning below matters: it is `3.3 V` through `R4` plus the ladder resistor,
against a deep-sleep budget of roughly 60 µA.)

**Build steps, per button:**

1. Leave the `MJTP1117` unfitted. If you are ordering assembled boards, take `SW2`, `SW3`, `SW8` and `SW9`
   out of the assembly BOM/CPL (in `production/jlc_bom.csv` they share the grouped `SW_Push` / `C557598` line — edit
   the designator list in that cell — and each has its own row in `production/positions.csv`) or mark them DNP in
   KiCad the way `U13` is, so the fab does not fit them.
2. **Bridge both tabs first**, before the switch goes in; its body sits over them. Use a normal iron; the GND
   tab is on the ground pour and takes a little more heat than the signal tab (on Rev 1.03 pad 3 is also on the
   pour, with a solid connection, so the GND leg takes the most heat).
3. Push the `MJTP1243` into pad 3 and pad 4 from the front (it is a two-pin switch, so it has no
   orientation) and solder the two legs.
4. Check before powering: with the board unpowered and the switch released, the ladder node reads open to GND;
   pressed, it reads roughly the ladder resistor above.

**The pitch is not identical.** The `MJTP1117` mounting holes are 7.0 mm apart and the `MJTP1243`'s legs are
6.5 mm apart, so each leg sits 0.25 mm inside its hole. In my builds the part seats fine in the 1.3 mm
holes; fit one first and check before soldering the other three. The front silkscreen legends (RIGHT, LEFT,
BACK, OK) sit where the switch body goes and will be covered.

> **Never bridge these tabs on a board that has an `MJTP1117` / `TS365ZJ` fitted, or in any other
> scenario.** The tabs are only for the front-mounted `MJTP1243`. On the right-angle switch, pads 3 and 4 are
> the two legs of its metal cover, tied together inside the part (APEM lists the `MJTP1117` as a "grounding"
> type, and the `TS365ZJ` drawing shows legs ③ and ④ as one grounded node, isolated from the contacts).
> Bridging both tabs there puts the ladder node permanently on GND through the cover: that button reads
> pressed all the time, the other three on its ladder become unreadable, and the idle current climbs by
> the amount in the table. Bridging only one tab is also unsupported. It either puts the cover on the ladder
> node or grounds it for no reason. On Rev 1.03 boards pad 3 already grounds the cover, so the GND tab is
> redundant there and the signal tab is the dangerous one: it ties the ladder node to the grounded cover.

The side buttons (`SW1`, `SW4`, `SW5`, `SW7`) and the power/reset buttons have no front option. Only the four
bottom-edge buttons carry these tabs.

### 9.2 Power button

![Power button](images/12-power-button.png)

`SW10` connects `3V3` through `R62` (10 k) to `PWR_BUTTON` (`IO18`), with `R76` (100 k)
pull-down: pressing gives ~3.00 V logic high, releasing a defined 0 V. Because 3V3 is always
live, the power button is a **wake source**, not a true power switch — `IO18` is RTC-capable, so
it can wake the chip from deep sleep. It could serve as an `ext0` source, but the current firmware
arms it as `ext1` (`ANY_HIGH`) instead: `ext0` keeps the RTC peripherals powered through deep
sleep, while `ext1` lets them power down — ≈7 µA rather than ≈8 µA typical (ESP32-S3 datasheet
v2.2, Table 5-10).

`R73`/`R74` are 0 Ω configuration jumpers; **`R72` is 10 kΩ, not a 0 Ω link** (it is the series
resistor for the alternate path, matching `R62`). Annotation: *"UP(2) can serve as a power button
if R36/R73 are unpopulated and R72/R74 are populated."* As shipped, **`R36`/`R73` are
fitted for normal `SW7`; `R72`/`R74` are DNP.** **Never fit both `R73` and `R74`** — that shorts
the rails through the alternate link.

**Never fit `R72` while `R36` is still fitted, either.** `SW7` pin 2 is one node shared by `R36`
(to `BUTTON_ADC_2`) and `R72` (to `PWR_BUTTON`); pin 1 is the node that `R73` takes to GND and
`R74` to 3V3 (netlist). With `R36` and `R72` both in, ladder 2's pull-up `R28` reaches `IO18`
through `R36` + `R72`, so with nothing pressed `IO18` idles at **≈1.76 V**
(3.3 V × 100k / (10k + 68k + 10k + 100k)) — inside the undefined input band (valid low ≤ 0.825 V,
valid high ≥ 2.475 V, §9.1). If a given chip reads 1.76 V as high, it wakes straight back up every
time it goes to sleep (a wake storm) and, awake, sees the button as held all the time, so presses
do nothing; if it reads it as low, the button works with no noise margin at all. The same path
pulls ladder 2's idle from 3.30 V to ≈3.12 V, drags the other side-button levels down by up to
≈0.1 V and costs ≈18 µA of sleep current. **To make UP(2) the power button, remove `R36` and
`R73` first, then fit `R72` and `R74`** — in that order, so a half-finished rework never sits in
either the `R73`+`R74` short or the 1.76 V idle. A board shortened at the cut line loses `SW10`
and needs this option (see the cut-line row in [§16](#16-design-notes--conventions)). The cut also leaves `R62`
(10 kΩ, `SW10`'s series resistor) on the main board with one pad on a sawn copper stub 0.15 mm from `GND`: remove
it along with `R36` and `R73`, or move it onto the `R72` pads, which need a 10 kΩ. If a saw burr bridged the stub
to `GND`, `R62` would form a divider with `R72` and hold `PWR_BUTTON` at ≈1.57 V (`R72` 10 kΩ against `R62` ∥
`R76`, ≈9.1 kΩ), below the 2.475 V an ESP32-S3 input needs for a high.

### 9.3 Boot & reset

![Boot buttons](images/13-boot-buttons.png)

Standard ESP32 programming interface:

| Signal | Circuit | Purpose |
|---|---|---|
| `ESP32_EN` | `R7` 10 k pull-up, `C5` 1 µF, `SW11` via `R63` 100 Ω | reset, ~10 ms RC (**populated**) |
| `ESP32_IO0` | `R13` 10 k pull-up, `SW6` via `R64` 100 Ω | boot mode select (**`SW6` fitted** since Rev 1.04: HYP 1TS002A-1600-4300, `C255782`) |

Holding `IO0` low during reset enters the ROM bootloader; the 100 Ω series resistors limit
current if firmware ever drives these pins.

**`SW6` (BOOT/`IO0`) is fitted from Rev 1.04** (it was DNP before). It uses a different land from the side
buttons: a vertical 6 × 3.5 × 4.3 mm two-pin THT tactile (the schematic names the **APEM MJTP1243**, 6.5 mm pin
pitch; the JLC build fits the **HYP 1TS002A-1600-4300**, `C255782`, whose drawing gives the same body and pitch), not
the right-angle `TS365ZJ`. Normal flashing does not need it: the ESP32-S3's **USB-Serial-JTAG** lets `esptool` trigger
download mode over USB-C with no BOOT button. It is the way back in if application firmware fully claims the USB-OTG
peripheral and hangs ([§4](#4-the-processor)), and it gives hardware boot-mode entry: hold it while tapping `SW11`.
(On a board without it, momentarily ground `IO0` by hand; it is on `R64`/`R13`.) It costs about $0.04 of parts and
two hand-soldered joints a board ([BOM.md](../fabrication/BOM.md#cost)); to leave it off, remove `SW6` from the BOM
and the CPL, and `R64` then does nothing. As supplied its legs stand about 1.9 mm proud of the front: a case with a
midplate behind the board needs a hole for each (the `silkscreen-enclosures` midplates have them since 2026-12-14),
or the legs trimmed.

**`SW11` (reset) is a surface-mount side-push switch (new in Rev 1.04):** ALPS `SKRTLAE010` (LCSC `C110293`),
about 4.5 × 3.55 mm. Its two common terminals and its metal frame tabs are on GND, the third terminal goes to
`R63`, and two plastic bosses sit in unplated holes. The Ø2 mm plunger points at the right edge: its tip is at
about x 100.73, y 118.02, some 3.5 mm inside the edge, with its axis about 1.8 mm behind the board's back face.
Rev 1.03 and earlier use the same through-hole right-angle switch here as the other buttons, with its axis about
2.7 mm behind the face, so **a case made for those boards has its reset pinhole about 0.9 mm too far from a Rev
1.04 board** (a pin that comes in level catches only the top of the button). `D2` lies under the plunger and is
0.6 mm tall: a pin that comes in straight through a Ø1.2 mm hole centred on the plunger clears it by at least
0.5 mm, but a thin pin tilted hard toward the board can still touch it. The switch's 3D model in this repository
is a plain block made from the part's outline dimensions.

---

## 10. Real-time clock

![RTC](images/14-rtc.png)

**`U14` `RV-8263-C7` (Micro Crystal)** — the default RTC, fitted in the full build (LCSC `C5137460`, JLC
Extended; omit it if you don't need a clock). A 3.2 × 1.5 mm module with the crystal inside: **±20 ppm at 25 °C
(about ±10.5 minutes/year)**, **190 nA typical and 240 nA maximum** in timekeeping mode (I²C idle, 3 V, 25 °C; the
datasheet gives no hot figure), I²C address **0x51**. The ±20 ppm is a 25 °C figure: the crystal is not
temperature-compensated, so the error grows away from 25 °C (see the datasheet's frequency-versus-temperature
curve). It is a conventional single-supply part, wired like this (verified in the netlist):

- **`VDD` (5) → 3V3**, **`VSS` (2) → GND**, `SCL` (7) and `SDA` (8) on the shared I²C bus
- **`CLKOE` (3) → GND**, so the clock output stays off
- **`INT` (4) and `CLKOUT` (6) unconnected**, so there is no RTC interrupt / wake output to the MCU

JLC's library footprint for the part is landscape and KiCad's is portrait, so the placement file carries a −90°
rotation correction for `U14` (the Toolkit field `FT Rotation Offset`); look at it in JLC's placement preview. JLC's
stock of the part is small (about 1,000 on 2026-11-04).

**`U13` `DS3231MZ` — the accurate alternate, DNP by default.** A temperature-compensated RTC, **±5 ppm (about
±2.6 minutes/year)**, about 2 µA, I²C address **0x68**. Fit it in place of `U14` if you want the better clock (LCSC
`C107410`, DS3231MZ+TRL — the reel part; see `fabrication/BOM.md`). It costs more ($2.72 against $1.14 at 30 pieces
on LCSC, 2026-11-04) and draws about 1.8 µA more in sleep.

`U13`'s wiring looks wrong at first glance but is correct (verified in the netlist):

- **`VBAT` (6) → 3V3**
- **`VCC` (2) → GND**

This is the datasheet's **Figure 5 single-supply VBAT-only configuration**, which explicitly
requires `VCC` grounded, not floating. Three consequences firmware must know (the first applies to
`U13` only, the other two to either RTC):

1. On `U13` the oscillator **does not start until a valid I²C write occurs**, because `VCC` never rises
   above the power-fail threshold. Init code must touch the RTC and check the oscillator-stop
   flag rather than assume valid time at first power-up. (The RV-8263-C7 has oscillator stop detection too;
   check it as well.)
2. Neither RTC's interrupt output is connected (`U13`: `RST` (pin 4) and `INT`/`SQW` (pin 3); `U14`: `INT`) —
   so there is **no RTC interrupt / wake output** to the MCU.
3. There is **no independent time backup**: with no coin cell, time is lost if the battery is
   removed or fully discharged. For an e-reader that is an acceptable trade to avoid a coin-cell
   holder that would fight the "case agnostic" goal.

The RTC's local decoupler is **`C30` = 0.1 µF**, about 4–5 mm from the centre of either footprint. `R47`/`R48`
(2.2 kΩ) pull up the shared I²C bus. (`C22` = 1 µF decouples the panel's logic supply, `EINK_3V3`, at `J2`; it is
not an RTC part.)

**Fit one RTC or none, never both.** The board only ever needs one clock, and there is no reason to pay for
two. They answer on different I²C addresses (`0x68` for the DS3231MZ, `0x51` for the RV-8263-C7), so the two would
not clash on the bus if both were fitted; the rule is about cost, not conflict. The Silkscreen firmware probes
`0x68` first, counting a device there as a DS3231 only when its registers show the DS3231 pattern, and falls back
to `0x51`, which it drives as a PCF85063-class RTC. `U14` is the default because it costs less and draws a tenth of
the current; `U13` is the accurate one (±5 ppm, temperature-compensated), for builds that need good time.

---

## 11. Expansion header

![Expansion](images/16-expansion.png)

**`J6` `PPPC062LJBN-RC`** — a 2×6, 0.1"-pitch female header.

| | 1 | 2 | 3 | 4 | 5 | 6 |
|---|---|---|---|---|---|---|
| **row 1** (far from the board) | GND | IO46 | IO45 | GND | LED_SW | W− |
| | **7** | **8** | **9** | **10** | **11** | **12** |
| **row 2** (next to the board) | 3V3 | SDA | IO3 | SCL | C− | P+ |

**Which socket is which.** `J6` is a right-angle socket on the back of the board, with its openings in
the top edge. The row of solder holes nearer the edge (pins 7–12) feeds the socket row next to the board;
the other row (pins 1–6) feeds the outer one. The front silkscreen prints the pinout as you see the
openings with the display side toward you, looking down at the top edge: the top line,
`GND 46 45 GND LED+ W-`, is the outer row (farther from you), the bottom line, `3V3 SDA 3 SCL C- BAT+`,
is the row next to the board, and pin 1 (`GND`) is on the left. `LED+` is `LED_SW` and `BAT+` is the
fused `P+`. Seen from the back or from beyond the edge, the rows or the left-to-right order reverse.

> **Check before you plug anything in.** A board without `R84` prints that table with
> its two lines the other way round: it maps the solder holes as seen from the front, so on those
> boards the table's *bottom* line is the outer socket row. On any board, confirm with a meter first:
> pins 1 and 4 beep to `GND` (any mounting-hole pad), pin 12 (`BAT+`) reads the cell voltage with a cell
> fitted, and pin 7 (`3V3`) reads 3.3 V on a powered board. A mix-up puts up to 4.2 V on an accessory's
> 3.3 V supply, or `LED_SW` (up to ≈25.5 V) on a logic pin.

What it exposes:

| Category | Pins |
|---|---|
| Power | `3V3` (7, behind the PTC `F5`, 20 mA budget — see the rules below), `P+` raw battery (12, PPTC-fused — see the rules below), 2× `GND` (1, 4) |
| I²C | `SDA` (8), `SCL` (10) — shared bus, already pulled up |
| Spare GPIO | `IO46` (2, strap — internal pull-down, must be LOW at reset), `IO45` (3, strap), `IO3` (9, strap) |
| Frontlight | `LED_SW` (5), `W−` (6), `C−` (11) — drive external LED strips |

**Pin ordering groups signals by voltage domain**, which matters on a 0.1" header a user can
bridge with a solder whisker. `LED_SW` (pin 5) — the only net that can reach 25.5 V — is bounded
by `GND` (4), `W−` (6) and `C−` (11), all LED-domain or ground. No logic pin touches it.
Likewise `P+` (raw cell) sits at the corner where its only neighbours are the LED returns.

`W−` and `C−` are low-voltage in normal operation (`R49`/`R50` bleed them to ground; the
conducting one sits at the `FB` sense voltage).

![Expansion ESD](images/16b-expansion-esd.png)

**Every signal pin is ESD-protected:** `U8` covers `IO45`/`IO3`/`SDA`/`SCL`, `U9`'s spare
channel covers `IO46`, `CR2` protects the 3V3 pin (it sits on the `J6` side of the PTC `F5`, net `J6_3V3`, so, as with `CR3` and `F2`, a TVS that fails short is current-limited by the fuse), `CR3` protects the battery pin (it sits on the `J6` side of the PPTC `F2`, net `/P+_FUSE`, so a clamped surge is also current-limited by the fuse), `D3` (SMAJ26A) clamps
`LED_SW`, and `D8` (PESD2IVN-UX) covers the `C−`/`W−` returns. The three GPIOs carry 33 Ω series
resistors (`R65`, `R68`, `R69`).

**Which of those go away with `J6`.** Leave `J6` off and **`U8`, `CR2`, `CR3`, `F2` and `F5` come off with
it** — all four of `U8`'s channels land on `J6` pins, `CR2`/`CR3` only guard the `3V3` and
`P+` rails at the point where they leave the board, and `F2`/`F5` are the fuses in series with pins 12 and 7. The others stay:

- **`U9` is not `J6`-only** — its other two channels are the microSD `DAT0`/`DAT1` lines.
- **`D3` and `D8` are not `J6`-only** — they clamp `LED_SW`, `W−` and `C−`, which are the front
  light's own nets. Fit them with the front light whether or not `J6` is there. (They sit on the tongue, so a
  board shortened at the cut line loses both — see the cut-line row in [§16](#16-design-notes--conventions).)
- The three 33 Ω series resistors `R65`/`R68`/`R69` are on the GPIO nets and cost nothing; leave
  them fitted. Strictly they only serve `J6` (with `J6` off they connect each GPIO to an empty
  net, or to `U9`'s spare channel for `IO46`), so a header-less build may drop them.

**This is not a general-purpose isolated GPIO header.** It exposes `LED_SW`, switched LED
cathodes and raw `P+` beside logic; external supply injection can back-power rails, and the
strap pins (`IO3`/`IO45`/`IO46`) need boot-time care. Exposing `P+` is deliberate — it lets a
daughterboard draw meaningful current or add its own regulation rather than being limited by the
LDO's remaining headroom.

### Rules for anything you plug into `J6`

**1. Never pull or drive `IO45` or `IO46` HIGH during power-up or reset.** Both are ESP32-S3
strapping pins, read at reset and brought out here with only a 33 Ω series resistor. `IO45` sets
`VDD_SPI`: held high at reset it selects 1.8 V and **the module will not boot** — the board looks
dead until the accessory is unplugged. `IO46` is sampled the same way. Both have only the chip's
internal ~45 kΩ weak pull-down on this board, so an accessory with its own pull-up wins. Use
**`IO3`** (pin 9) for anything that idles high; it is not sampled into a boot-critical
configuration. If an accessory must hold `IO45`/`IO46`, give it its own reset-time isolation.

**2. An external LED string with a low forward voltage is not current-limited.** `LED_SW`
(pin 5) with `W−` (6) or `C−` (11) is the front-light boost output, and a synchronous boost has a
body-diode path from its input to its switch node. If the string's total forward voltage is
**below the battery/`LDO_IN` voltage**, current flows through `L2` and `U10`'s high-side body
diode **even with the driver switched off**, with nothing regulating it. On USB (`LDO_IN` = 5 V,
`LED_SW` ≈ 4.3 V) a single 3 V white LED would see roughly 43 mA — about twice its rating. The
board silkscreen gives the *upper* limit (V_f < 22 V); the lower limit matters just as much:
**use at least three LEDs in series, V_f > 6 V.** Nothing on the board is stressed by this — it is
the accessory's LEDs that burn.

**3. `J6` pin 12 is raw battery positive.** It is connected to `P+` through the PPTC `F2`, upstream of the
3.3 V LDO and downstream of the cell protection, and it is **fused by a 0.75 A PPTC**
(`0805L075WR`) in series with the pin. Treat it as a
battery terminal: it is live whenever a cell is connected, it is not current-limited beyond the
PPTC, and a short from pin 12 to GND will trip the fuse rather than the cell's own
protection. Pin 12 also sits next to pin 11 (`C−`) and across from pin 6 (`W−`). A bridge to either, such as a
solder whisker or an accessory wired wrongly, turns that string's N-FET (`Q6` for `C−`, `Q5` for `W−`) into a source
follower while its gate is high. The independent review estimates about 80 mA flowing continuously, with `R37` at
about its 0.1 W rating and `Q6` at about 0.24 W, until the cell is flat; `F2` does not trip. That is an
estimate, not a measurement. Check an accessory's pin order before plugging it in.
While USB is connected, keep an accessory's average draw on pin 12 below about 5 mA: the charger ends a charge only when
the current into `P+` falls to about 10 % of 115 mA, so a larger continuous load stops it terminating and, after the 10 h
timer, the accessory runs from the cell ([§3.2](#32-battery-charger)).

**4. `J6` pin 7 (`3V3`) is behind a PTC and limited to 20 mA.** It is fed from `3V3` through `F5` (Bourns
MF-FSMF010X-2, 0.10 A hold, 0.30 A trip), so a short or a miswired accessory on pin 7 trips `F5` instead of
loading the `3V3` rail. Budget **20 mA per accessory** on this pin. Across the part's tolerance `F5` adds 0.9–6.0 Ω
in series, which drops 19–127 mV at 20 mA and 25 °C (up to 0.26 V at 60 °C), and its hold current falls as it
warms, so at 80 mA it can trip. Anything heavier should take power from `P+` on pin 12 and regulate it itself, within the charging limit of item 3
([PROTECTION_FOLLOWUP.md](records/audit-2026-10-29/PROTECTION_FOLLOWUP.md) has the table).

---

## 12. Test points & mounting

Two bare test pads and three unpopulated header footprints are provided:

| TP | Net | Purpose |
|---|---|---|
| `TP1` | `RX` | UART0 RX — ROM bootloader / early boot messages |
| `TP2` | `TX` | UART0 TX — serial debug |
| `TP3` | `LED_SW` | Frontlight boost output (probe the LED rail / software OVP) |
| `TP4` | `C−` | Cool-string cathode return (frontlight bring-up / CCT tuning) |
| `TP5` | `W−` | Warm-string cathode return |

`TP1`/`TP2` are useful even though programming is over native USB, since boot messages come out
on UART. `TP3`–`TP5` make the frontlight driver measurable — handy for setting current, checking
the CCT blend, and confirming the boost output. `IO35`–`IO37` (PSRAM pins on `R8` modules) are
**not broken out** — see [§4](#4-the-processor).

![Mounting](images/19-mounting.png)

`H1`–`H6` are `MountingHole_Pad`s tied to GND — plated holes, so a metal standoff bonds the
enclosure to ground. (Make that a deliberate EMC choice — see [§16](#16-design-notes--conventions).)

---

## 13. Complete GPIO map

Every ESP32-S3 pin, as used (SD series resistors verified against the netlist):

| Pin | GPIO | Net | Function |
|---|---|---|---|
| 3 | EN | `ESP32_EN` | Reset (SW11) |
| 4 | IO4 | `BUTTON_ADC_2` | Side button ladder (ADC1_CH3) |
| 5 | IO5 | — | SD DAT1 (via `R26`) |
| 6 | IO6 | — | SD DAT0 (via `R25`) |
| 7 | IO7 | — | SD CLK (via `R24`) |
| 8 | IO15 | — | SD CMD (via `R23`) |
| 9 | IO16 | — | SD DAT3 (via `R22`) |
| 10 | IO17 | — | SD DAT2 (via `R21`) |
| 11 | IO18 | `PWR_BUTTON` | Power button / wake |
| 12 | IO8 | `BAT_MONIT` | Battery voltage (ADC1_CH7) |
| 13 | IO19 | `DN` | USB D− |
| 14 | IO20 | `DP` | USB D+ |
| 15 | IO3 | — | Spare → `J6` pin 9 (strap) |
| 16 | IO46 | — | Spare → `J6` pin 2 (strap; must read LOW at reset) |
| 17 | IO9 | `USB_STAT` | Charger status ladder (ADC1_CH8) |
| 18 | IO10 | `SD_ACTIVATE` | microSD power gate (active low) |
| 19 | IO11 | `TP_RST` | Touch reset |
| 20 | IO12 | — | EPD SDI (via `R29`) |
| 21 | IO13 | — | EPD SCLK (via `R30`) |
| 22 | IO14 | — | EPD CS (via `R31`) |
| 23 | IO21 | — | EPD DC (via `R32`) |
| 24 | IO47 | — | EPD RST (via `R33`) |
| 25 | IO48 | — | EPD BUSY (via `R34`) |
| 26 | IO45 | — | Spare → `J6` pin 3 (strap) |
| 27 | IO0 | `ESP32_IO0` | Boot mode (SW6) |
| 28–30 | IO35–37 | — (no net) | Reserved for the module's octal PSRAM; not connected on the board |
| 31 | IO38 | `I2C_SDA` | I²C data |
| 32 | IO39 | `I2C_SCL` | I²C clock (JTAG-overlapped) |
| 33 | IO40 | `COLOR_SEL` | Frontlight warm/cool (JTAG-overlapped) |
| 34 | IO41 | `TP_INT` | Touch interrupt (JTAG-overlapped; **not** RTC-wake) |
| 35 | IO42 | `PWM_LED` | Frontlight brightness / ADIM enable (JTAG-overlapped) |
| 36 | RXD0 | `RX` | UART0 → `TP1` |
| 37 | TXD0 | `TX` | UART0 → `TP2` |
| 38 | IO2 | `LED_MONIT` | Frontlight voltage sense (ADC1_CH1) |
| 39 | IO1 | `BUTTON_ADC_1` | Bottom button ladder (ADC1_CH0) |

**All five analog signals are on ADC1.** ADC2 is unusable while Wi-Fi is active on the
ESP32-S3, so this is a necessary constraint — and with five analog functions it consumes a
substantial share of ADC1's channels.

### 13.1 Firmware contract — things the board needs firmware to do

Several behaviours this board depends on are not enforced by anything on the PCB — they only happen
if the firmware does them. This list is written for whoever ports firmware to the board.

* **`USB_STAT` (`IO9`, ADC1_CH8, 11 dB attenuation) — decode "`CHG` off" as
  `> 2.6 V`, not `> 3.10 V`.** The ESP32-S3's SAR ADC is only specified to **2900 mV** at 11 dB
  (datasheet Table 5-6), so a `> 3.10 V` test asks the converter for a reading it is not specified to
  produce. Nothing real sits between about 2.3 V and 3.27 V, so there is ~1 V of free space to put
  the threshold in. Nominal node levels: **2.20 V** on battery,
  **1.11 V** charging, **3.3 V** with `CHG` off. Decode on battery as
  `1.80–2.60 V`.
* **Accept `0.80–1.35 V` as charging.** When a weak USB source sags `VBUS` below the power-path mux's ≈4.0 V
  threshold while the charger is still running, charging reads **0.95 V** instead of 1.11 V. The wider window
  keeps the rare weak-USB case decoding as charging.
* **Split the 3.3 V cases with `P+`.** `CHG` marks only the first charge after plug-in or cell insertion, so
  above 2.6 V the ladder cannot tell a full cell from an idle charger, no cell, or a charge that stopped. Read
  `P+` = 2 × `BAT_MONIT` ([§3.6](#36-battery-monitoring)): about 4.0 V or more is full, near 0 V is no cell,
  and a cell present below about 4.0 V is a stopped charge (the 10 h timer, an input above 6.6 V, or `TS` out of
  range). The levels have not been read on a built board, including with VBUS absent
  ([NEXT_REVISION.md](NEXT_REVISION.md#4-firmware-changes-no-hardware), F11).
* **Treat `USB_STAT` as a slow, high-impedance node.** The ladder is 1 MΩ-class (up to 667 kΩ
  source impedance) with `C23` = 0.1 µF on the pin, so it needs **about 0.5 s to settle** after a
  cable or charge-state change — read it once a second or slower, never in a tight loop after a
  wake, and **leave the pin's internal pull-up and pull-down off** (they are ≈45 kΩ and would
  swamp the ladder). Keep the 11 dB attenuation; no other ADC setting matters at this impedance
  because `C23` supplies the sampling charge.
* **Do not look for a no-battery blink on `USB_STAT`.** At a cold plug-in with no cell fitted the `TS` gate
  keeps the charger off entirely: the node reads a steady 3.3 V and `P+` sits near 0 V. If the cell is
  unplugged while USB power is present, the node also reads a steady 3.3 V, and the charger's battery-detect
  routine cycles `P+` between 3.8 V and 4.2 V in 25 ms steps, which `BAT_MONIT` averages to about 4.0 V.
* **Front light (`PWM_LED` / `IO42` → `TPS923610` `ADIM`) — `ADIM` is also the enable.** TI datasheet
  SNVSCN8 §6.5: the first HIGH pulse must be **≥ 40 µs** (`tADIM_EN`), and LOW for **> 2.5 ms**
  (`tADIM_SD`) shuts the driver down. A bare 10–25 kHz PWM carrier may never start it — at 25 kHz /
  50 % the HIGH time is only 20 µs. Drive `PWM_LED` HIGH for **≥ 100 µs**, *then* start the carrier.
* **Recover the front light after an open-LED over-voltage event by taking `ADIM` low, not by
  re-applying PWM.** The driver latches off after three OVP trips (SNVSCN8 §7.3.6 / §7.4.2) and no
  amount of PWM restarts it: hold `PWM_LED` **LOW for > 2.5 ms** (use ≥ 3 ms) or power-cycle `VIN`.
  Monitor `LED_MONIT` (`IO2`, ADC1_CH1) against a software trip below the 24.25 V minimum OVP — the
  current firmware uses 23 V on `LED_SW`, 23 V × 120k / 1.12M ≈ 2.46 V at `IO2` — and treat a
  reading above it as "no light connected": switch the light off (`ADIM` low) and leave it off
  until the user asks again.
* **Ideally the boost is never powered with no LED load, but doing so is safe on the standard
  build.** With `J3` empty and nothing on `J6`, `U10` climbs to its own OVP (24.25–25.5 V), retries
  twice as `LED_SW` sags by the 1 V OVP hysteresis, and then latches off. `D3` (SMAJ26A) keeps
  ≈3 V of margin to its 28.9 V minimum breakdown even with some inductor overshoot past the OVP
  level, so it passes only standoff leakage, and `C9` is rated 50 V. The software trip is not what
  makes this safe — `U10`'s latch is: while the driver retries, `LED_SW` can sag to 23.25 V, only
  ≈1 % above the 23 V trip, so firmware that samples slowly can miss an open load; sample
  `LED_MONIT` quickly right after the enable. The README's TPS923611 swap
  ([If the frontlight driver is out of stock](../README.md#if-the-frontlight-driver-is-out-of-stock))
  is equally safe only with its SMAJ33A: the TPS923611's OVP (29.6–31.4 V) overlaps the SMAJ26A's
  breakdown (28.9 V minimum), so with the stock `D3` the driver can push current into `D3` before
  its own protection trips. Enable the boost only as part of a user action, as the current firmware
  does — turning the light on, or restoring it on wake if the user enabled that — so a board with
  no light sees at most one OVP latch-off per enable.
* **After an open-load enable, turn the light off and wait about 10 s before plugging a light into
  `J3` or `J6`.** `C9` is left charged near the OVP level, and its main discharge path is the
  `LED_MONIT` divider (other leakage only speeds it up): τ ≈ `C9` × (`R39` + `R41`) =
  4.7 µF × 1.12 MΩ ≈ 5.3 s at the nameplate value. At ≈24 V the 50 V 0805 X5R part keeps an
  estimated 1–1.5 µF — less than §7's 1–2 µF, which is at the ≈15 V operating point — so the first
  volts fall faster (τ under 2 s) and the decay slows toward the nameplate figure as the voltage
  drops; 10 s is nearly two nameplate time constants. Plugging in sooner dumps `C9` through one
  string. For the Silkscreen light attachment (200 Ω per string) that pulse is ≈47–53 mA from a
  TPS923610 board and ≈71–77 mA from a TPS923611 one — under its LEDs' 80 mA pulse rating only by
  estimate, since that rating is for 0.1 ms pulses; a light with no series resistor of its own
  takes a larger pulse. If a light's own documentation asks for a longer wait, follow it.
* **Front-light colour select (`COLOR_SEL`, `IO40`) — change colour only with the PWM duty at 0.**
  `Q5` takes `COLOR_SEL` directly while `Q6` takes it through `U12`'s inverter, so the two string
  switches have no guaranteed non-overlap; mid-transition the driver can momentarily see both strings
  or an open load. **After an open-load trip, also leave `COLOR_SEL` alone until `LED_MONIT` reads below 15 V
  (about 1.6 V at `IO2`).** `C9` stays charged near the OVP level; if one string is open and the other is intact,
  switching to the intact string dumps `C9` through that string, `Q5`/`Q6` and `R37`, and the drop across `R37`
  appears at `U10`'s `FB` pin. At the TPS923610's 25.5 V ceiling that is about 0.1 A (1.9 V at `FB`) for a string
  with 75 Ω of dynamic resistance and about 0.4 A (5.9 V) for one with 10 Ω, against `FB`'s 5.5 V absolute
  maximum, and more with a TPS923611. The current firmware waits for 15 V (4 s at most) and then tries the other
  string.
* **microSD (`SD_ACTIVATE`, `IO10`, HIGH = gate off) — park the bus before gating `SD_VDD` off.**
  De-initialise the SDMMC peripheral, then drive `CLK`, `CMD` and `DAT0`–`DAT3` (`IO5`–`IO7`,
  `IO15`–`IO17`) **LOW as outputs with the internal pull-ups disabled**, and hold ≥ 20 ms. Otherwise
  the five external 10 kΩ bus pull-ups back-feed the card to about **3.2 V** through `R77` and the
  gate saves nothing.
* **Deep-sleep wake sources are the RTC-capable pins `GPIO0`–`GPIO21` only.** The power button
  (`PWR_BUTTON`, `IO18`) can wake the chip; arm it as `ext1` (`ANY_HIGH`), not `ext0`, so the RTC
  peripherals can power down in sleep (§9.2). `TP_INT` is on `IO41` and **cannot**, and the RTC's interrupt pin
  (`INT`/`SQW` on the DS3231, `INT` on the RV-8263-C7) is deliberately not routed — there is no alarm wake on this board, by design.
* **Battery edge cases to tell users about.** A 0 V or protection-latched pack **will not start
  charging**: the charge-enable gate needs roughly **1.7 V at `J5`** in the worst case (`Q9`'s
  BSS138 threshold is 0.5–1.6 V behind a 0.909 divider, so 0.6–1.8 V across the lot), and a
  dead-pack-in, nothing-happens board is indistinguishable from a broken one. And after any
  battery-protection trip the board restarts **only when USB is plugged in** — `Q8`'s gate sits on
  system `GND`, which floats up when the DW01A's discharge FET opens.

---

## 14. Design themes

Reading the board as a whole, several consistent principles emerge.

**1. Pin economy as an enabler.** The button ladders (8→2), the status ladder (3→1) and the
shared I²C bus are all the same move. The ESP32-S3-WROOM-1 has ~35 usable GPIO; SDMMC, SPI, I²C
and USB claim 16 before any user interface exists. Multiplexing onto ADC pins is what leaves
room for expansion.

**2. Idle current treated as a first-class constraint.** 1 MΩ dividers, a 100 k gate pull-up, a
power-gated SD card, a ~130 nA-shutdown LED driver, and a 100 k (not 10 k) rail bleed. On an
e-paper device the display costs nothing to hold an image, so standby current *is* battery life.

**3. Defense in depth on power.** PPTC → TVS on the input; a PTC on each branch that can fault
(frontlight, touch, `J6` pin 7, e-paper); DW01A + FS8205A on the cell, with a current-sense pair; a charger
that stops outside about 0–41 °C and on its timers; a
priority mux that blocks reverse current; back-to-back FETs *intended* for reverse-polarity
blocking. That last item is the qualifier: as-built it does **not** hold when USB is present
(§3.3, and [DESIGN_REVIEW.md](../DESIGN_REVIEW.md) §4). The rest genuinely make "bring your own cell" a defensible proposition once
polarity is verified.

**4. ESD on everything a user can touch.** USB (`U6`), SD (`U1` + `U9`), touch (`U7`), expansion
GPIO (`U8`), plus `CR1`/`CR2`/`CR3` on rails and `D3`/`D8` on the LED lines. Six arrays on a
board this size directly serves the "hand it to anyone" goal.

**5. Configuration by resistor.** Touch pin swap, power-button reassignment, LED colour routing.
Each is a 0 Ω jumper or DNP option that lets one PCB serve several builds.

**6. Let the peripheral drive itself.** The e-paper charge pump is the clearest case: the panel's
own controller runs the switching, so the board's HV rails adapt to whatever display is fitted —
the single biggest contributor to display agnosticism.

---

## 15. What changed from de-link

Silkscreen is a substantial revision of [de-link](https://de-link.me) rather than a new board.
The material differences:

| Area | Change |
|---|---|
| **Accessory header** | Refined into the current 12-pin `J6`, grouped by voltage domain and fully ESD-protected |
| **Power path** | Reworked around the TPS2116 priority mux; idle-current behaviour tightened throughout (high-value dividers, power-gated SD, low-shutdown LED driver) |
| **Touch** | Added — `J4` plus the `U7` ESD array and the 0 Ω pin-swap jumpers |
| **RTC** | Added — `U14` RV-8263-C7 (or the `U13` DS3231MZ alternate) on the shared I²C bus |
| **Frontlight** | Moved from the AP3012 to the TPS923610, gaining proper dimming; the two colour-select GPIOs became one GPIO plus the `U12` inverter |
| **ESD** | Expanded and refined — now six arrays plus three rail clamps |
| **Charge reporting** | Added the `USB_STAT` resistor ladder |
| **Mechanical** | The battery now sits in a cut-out *in* the PCB rather than stacked on top |

The through-line is that de-link proved the concept and Silkscreen makes it a **mainboard**:
more of the board is optional, more of it is protected, and much more of it is configurable
without a respin.

---

## 16. Design notes & conventions

**Sleep current target.** No numeric spec — the goal is "as low as practical." The figures
below are itemized part by part against the netlist and the firmware's sleep path; **none
of it has been measured on a board.** Conditions: on battery with USB and any UART adapter
unplugged, panel in its deep sleep, light off (`ADIM` held low), SD gated off, `U14` fitted, `J6`
empty, no touch tail; typical at a 3.7 V cell and 25 °C, maximum at 4.2 V with datasheet maxima.

| Contributor | Typ µA | Max µA | Basis |
|---|---:|---:|---|
| `U3` TLV75533P quiescent (`EN` tied to `IN`, §3.5) | 25 | 33 | datasheet; max at 85 °C |
| Cell-polarity detector: `R79` + `R80` across the cell (`R81` runs from `USB_VBUS` and `R82` from the charger's `TS` pin: 0 on battery) | 0.3 | 0.4 | calculated: 3.7 V / 4.2 V across 11 MΩ |
| `U4` ESP32-S3 deep sleep, `ext1` wake, RTC peripherals off (§9.2) | 7 | 13 | datasheet typ (v2.2 Table 5-10); Espressif publishes no max, so 13 is a placeholder |
| `U5` DW01A | 3 | 6 | datasheet (a generic DW01A sheet; the fitted clone's own sheet was not obtained) |
| `LED_MONIT` divider `R39` + `R41`, fed from `LED_SW` through `U10`'s body diode (§7) | 2.9 | 3.4 | calculated; the body-diode drop is estimated |
| Panel (GDEQ0426T82) in deep sleep | 2 | 6 | panel datasheet |
| `BAT_MONIT` divider `R12` + `R10` | 1.9 | 2.1 | calculated |
| `U2` TPS2116 on battery (`VIN2` only) | 1.4 | 3.7 | datasheet |
| `USB_STAT` ladder `R70` + `R17` (`ST` low) | 1.1 | 1.2 | calculated: 3.3 V (3.4 V at the max) across 3 MΩ (2.97 MΩ); TI specifies the unpowered BQ21040's pins high-impedance (§8.3.1), so no status-pin clamp is assumed |
| `U11` BQ21040 `OUT` pin with `VIN` = 0 | 1 | 1 | datasheet `I_OUT(PDWN)`; TI gives only a 1 µA maximum, used for both columns |
| `R56` + `R57` (`Q3` gate bias) | 0.4 | 0.4 | calculated |
| `U14` RV-8263-C7, timekeeping | 0.19 | 0.24 | datasheet: I²C idle, 3 V, 25 °C (190 nA typ, 240 nA max); no hot figure |
| `U12` SN74LVC1G04 (TI), input low | 0.1 | 10 | datasheet: TI's maximum over temperature (TI's part has been fitted since 2026-11-12). TI gives no typical, so the 0.1 is Nexperia's for the same function |
| `U10` TPS923610 in shutdown | 0.1 | 0.5 | datasheet; max at 85 °C |
| Leakage: MCU pads, `Q4`, `Q7`, ESD/TVS parts, MLCCs | ≈0.1 | ≈5 | estimate; the max is mostly datasheet limits specified at far higher voltages than these parts see (`Q7` at −30 V, `Q4` at 24 V) |
| **Total** | **≈46** | **≈82–86** | ≈44 µA typ without the panel; ≈82 once the `Q4`, `Q7` and ESD/TVS limits are discounted |

That is ≈1.1 mAh a day typical and ≈2.1 mAh at the maximum. (Against the Rev 1.02 table, which had the DS3231MZ, the
TP4056 and the MDD inverter costed at Nexperia's 4 µA limit, and totalled ≈48 µA typ and ≈81–85 µA max: the typical total
falls by about 1.8 µA from the RTC. The maximum falls by about 5 µA from the RTC, the charger and the ladder row, and rises
by 6 µA because `U12` is now costed at TI's documented 10 µA limit, so it ends about 1 µA higher.) The maximum mixes 25 °C and 85 °C
datasheet limits, so it is not a hot-case figure (the leakage terms rise steeply at 60–85 °C), and
two terms are left out of it on purpose: the LDO's extra ground current at its real ≈20–40 µA load
(TI characterises it at no load and from 1 mA up — ≈145 µA at 1 mA — with nothing in between; an
estimated +0–20 µA, to be measured), and the possible `IO47`/`IO48` back-feed (an unverified
100–300 µA; see the bench check in [§6.1](#61-24-pin-e-paper-connector)). The detector row
is `R79`/`R80` across the cell (1 MΩ + 10 MΩ, ≈0.4 µA); `R81` runs from `USB_VBUS` and `R82` hangs on the
charger's `TS` pin, so both conduct only while USB is present (§3.3 covers the DW01A lock-out state). §3.3's ≈3.8 µA — what keeps draining the cell after an over-discharge cutoff — is a subset
of these rows (`R79`/`R80`, `R56`/`R57` and the DW01A), not an addition. The LDO's own quiescent
draw is the largest single term.

Two situations move the board well off that floor:

- **A touch tail on `J4`.** `J4`'s 3V3 is not switched, so a connected FT6336U-class controller
  adds **≈55 µA even hibernated** (datasheet typical at 2.8 V; no max), more than doubling the floor.
  Never sent to hibernate, it idles in its monitor mode at ≈220 µA, and holding `TP_RST` LOW
  through sleep costs ≈1.1 mA (estimate: 3.3 V across the controller's internal ≈3 kΩ reset
  pull-up) — so firmware should hibernate the controller and leave `TP_RST` high.
- **A nearly empty cell.** Once `LDO_IN` falls below about 3.3–3.35 V the TLV75533P is in dropout
  and its quiescent current climbs from 25 µA to ≈190–260 µA (datasheet typical curve, 25–85 °C).
  Nothing on the board avoids that: a reader left in storage after a low-battery shutdown gets
  there eventually, and from then on drains four to five times faster — so the firmware's
  low-battery shutdown (§3.5) should leave the resting cell comfortably above that knee.

**Detector term already cut (Rev 1.02):** `R81` and `R82` (then 100 kΩ and 10 kΩ) were moved from 3V3 to
`USB_VBUS` (−6.6 µA), and `R79`/`R80` made 1 MΩ/10 MΩ (−3.0 µA at the same 1:10 ratio and thresholds). In Rev 1.03
`R82` is the 200 kΩ `TS` pull-down and draws only while the charger is powered. The
price is a tenfold smaller leakage tolerance at `Q9`'s gate, which still leaves roughly 6–19× margin
over the BSS138's guaranteed gate leakage ([DESIGN_REVIEW.md](../DESIGN_REVIEW.md) §4; the analysis is in
`docs/records/audit-2026-10-15/SCH-2_CHARGE_ENABLE.md`). Check it on the first board, with USB present: `TS` should sit at
about 0.48 V at 25 °C (50 µA through `TH1` ∥ `R82`, 10 kΩ ∥ 200 kΩ) once a supply on the cell pins passes about 2 V,
and be held near 0 V with no cell. With USB absent the charger is unpowered and `TS` carries nothing whatever the cell.
If deep-sleep current is ever worth chasing seriously, the LDO's always-on `EN` tied to `IN`
(§3.5) is the bigger, more separable target. Past that, the *avoidable* loads
are the `LED_MONIT` divider, which `LED_SW` keeps fed through the boost's body diode while
the light is off (the ≈3 µA row above — the LED driver itself drops to a sub-µA shutdown), a touch
controller on `J4`'s unswitched 3V3 (above), and possibly the §6.1 back-feed. The SD card is
power-gated and every monitoring divider is 1 MΩ-class.

**Enclosure.** My own enclosure is 3D-printed and is not published in this repository; the board is meant to be housed in
anything. Implications for a custom case:

- The six `MountingHole_Pad`s (`H1`–`H6`) are **plated and GND-connected**, so a conductive
  enclosure will be bonded to signal ground through the standoffs — usually good for EMC, but make
  it deliberate (use one bonded standoff and isolate the rest if a chassis ground loop is a concern).
- **Keep screw heads at or under 4 mm, and use no metal washer or standoff wider than Ø4.4 mm (nylon is
  fine at any size).** Each hole's exposed GND pad is 3.8 mm across. Rev 1.03 moved other nets' copper out of
  2.5 mm of five of the eight hole centres. Three nets could not move without moving parts, and pass under
  nothing but solder mask: the `Q3` gate net at `H5` (2.07 mm from the centre), `R20`'s net at `H3` (2.15 mm) and
  the fused battery rail to `J6`, `/P+_FUSE`, at `H1` (2.22 mm). A 5 mm washer or pan head sits on top of all three.
  Solder mask is not insulation you should clamp a screw onto. A Ø4.4 mm part just reaches the `Q3` gate net and
  `R20`'s net (by 0.05–0.13 mm); touching the `Q3` gate net only holds `Q3` on, which is harmless with a correctly
  fitted cell. An M2 cap-head or a nylon washer is fine everywhere
  ([TRACE_AUDIT.md](records/audit-2026-11-03/TRACE_AUDIT.md#t17-copper-within-25-mm-of-a-mounting-hole)).
- A conductive case must not bridge the exposed high-voltage nets: `LED_SW` (up to 25.5 V at OVP) and
  the panel's ±22 V rails are the ones to keep clear of metalwork.
- **Keep the battery, screws and metal away from the antenna corner.** The ESP32-S3-WROOM-1's
  PCB antenna overhangs a cut-out in the board edge: the board is cut completely away underneath
  it, with **no copper pour, no track, no hole and no part** in that notch. That is the one part
  of the board where enclosure choices can ruin Wi-Fi. Leave roughly 10 mm of air in front of
  the antenna, and do **not** lay the battery over it, route battery leads across it, put a
  screw boss, a metal insert or a magnet there, or let the display's metal backplane extend over
  that corner. The cell, the e-paper boost (`L1`) and the other connectors are on the far side
  of the board, but not everything is: the frontlight boost (`L2`, `U10`) is
  6.5–10 mm from the antenna, the microSD slot `J7` 10.7 mm and the frontlight connector `J3`
  12.7 mm, all inside the 15 mm Espressif recommends
  ([CERT_REVIEW_AUDIT.md](records/audit-2026-11-03/CERT_REVIEW_AUDIT.md#33-b1-and-z3-the-antenna-clearance), B1/B3).
  A case is the easiest way to make it worse.
- **The battery sits in front of the microSD slot.** In the normal layout the cell fills the
  board's cut-out directly in front of `J7`, so the card can only be inserted or removed with
  the battery lifted or slid aside. Design for that rather than around it — the card is not a
  frequently swapped item (see [§5](#5-storage--4-bit-sdmmc)).

### Enclosure dimensions

The **authoritative source is the 3D model**, [`mechanical/silkscreen_pcb.step`](mechanical/silkscreen_pcb.step)
— use it for anything that has to fit. The table below is a quick reference, not a substitute.
All x/y figures are board (KiCad page) coordinates, the same frame the STEP and the layout PDF use.

| Dimension | Value |
|---|---|
| PCB outline | **60.00 × 111.25 mm**, **1.6 mm** FR-4, 2 layers |
| Cavity above the top face | ≥ **2.5 mm** panel only; ≥ **4.0 mm** if the panel is stood off 1.5 mm to clear the through-hole leads; ≥ **6.8 mm** with front-mounted buttons |
| Cavity below the bottom face | ≥ **7.5 mm** (6.80 mm of switch body plus plug and wire room) |
| Total internal stack | ≥ **10.38 mm** |
| Display panel | 105.33 × 62.37 × 1.98 mm; overhangs the PCB by **1.185 mm per side**; 5.75 mm of visible bezel below it |
| Mounting bosses | M2 × 6: `H1` (94.241, 51.646) · `H2` (53.900, 70.500) · `H3` (47.987, 145.250) · `H4` (100.487, 145.250) · `H5` (94.600, 72.200) · `H6` (69.200, 117.500); keep bosses and screw heads ≤ **4 mm** diameter, all six GND-plated |
| Button plunger axis (side, bottom and power buttons) | **≈2.7 mm** behind the bottom face (4.3 mm from the top face), from the 3D model; travel 0.25 mm; force 1.77 N; tip ≈1.5 mm |
| Reset plunger (`SW11`) | axis **≈1.8 mm** behind the bottom face; Ø2 mm, tip at (100.73, 118.02), 3.5 mm inside the right edge; needs a pinhole in the case ([§9.3](#93-boot--reset)) |
| BOOT button (`SW6`) legs | plated holes ø 1.3 mm at (79.479, 118.533) and (72.979, 118.533), 6.5 mm apart. The body (6 × 3.5 × 4.3 mm) is behind the bottom face; the legs come through the front face about 1.9 mm proud as supplied (a 3.5 ± 0.2 mm leg on the HYP drawing, less the 1.6 mm board). Trim them, or give a midplate a hole for each ([§9.3](#93-boot--reset)) |
| Bottom-button centres | x = 55.737 / 67.737 / 80.737 / 92.737 (12 / 13 / 12 mm apart, centred) |
| Side-button centres | left x = 46.9875, y = 75.25, 89.25; right x = 101.4875, y = 70.25, 84.25, and 52.25 for `SW10`. All five sit 2.75 mm behind their edge, so every plunger tip stands 0.97 mm past it (Rev 1.0 had `SW10` 0.22 mm and `SW1` 0.05 mm off that) |
| Inner walls | right ≥ x 105.6, left ≤ x 43.1, bottom ≥ y 150.4 (plunger tips) |
| USB-C aperture | mating face x = 105.485, centred y = 103.975; opening ≥ **9.3 × 3.6 mm** |
| microSD access | no wall aperture: the card goes in from the battery cut-out, moving +y into `J7` (slot centred x = 63.05, mouth at y ≈ 69.3), with the cell lifted or slid aside (see [§5](#5-storage--4-bit-sdmmc)); keep ≥ **12 × 2.2 mm** clear for the card |
| Expansion (`J6`) aperture | top wall, x 87.2 … 103.0, ≈6 mm tall |
| Battery bay | **38.75 × 30.50 mm** at x 44.24 … 82.99, y 37.00 … 67.50; lead exit at `J5`, which opens toward −x into the bay (mouth at about x 88, y 63.5 … 69.5, with **- +** / CHECK printed beside it) |
| Antenna keep-out | x 44.24 … 50.60, y 93.30 … 112.00, **plus ~10 mm of air** — nothing conductive, no battery |
| Display-flex slot | **47.1 × 3.70 mm**, at x 50.65 … 97.75, y 138.80 … 142.50, corner radius 1.5 mm along the edge nearer `J4` and 1.0 mm along the other (Rev 1.03 and earlier: 47.04 × 1.30 mm at x 51.26 … 98.30, y 141.20 … 142.50) |
| Tongue-neck slot | **5.30 × 1.10 mm** at x 89.59 … 94.89, y 61.40 … 62.50 |
| Cut line (optional shortening) | y = 61.86, x 84.42 … 104.24 (the 3.68″ build cuts at y = 62.00) — cutting here removes `J6` with its protection parts (`U8`, `CR2`, `CR3`, `F2`, `F5`), the front-light clamps `D3`/`D8`, `SW10` and mounting hole `H1`. A Rev 1.03 board keeps the rest of the board whole after the cut: the charge-enable switch `Q2`/`R81` is fed from `USB_VBUS` and needs nothing from 3V3, and GND stitching vias join the power-section ground (`U3`, `U2`, `Q1`) to the main ground. A Rev 1.0 board (no `R84`; its `Q2`/`R81` take 3V3 over a tail that the cut removes) needs two wires after the cut: `R40` pad 2 to `R81` pad 2 (or bridge the two cut 3V3 stubs at x 87.53 and 100.60), and `C6` pad 2 to `C21` pad 2. The cut also leaves the unfused `P+` trace (0.4 mm, F.Cu, x ≈ 87.4) bare at the new edge, because `F2` goes with the tongue and has no room below the line: deburr, check `P+` to GND, and seal the edge before reconnecting the battery (README, "Cutting the board down"). Rev 1.03 added two pour-free areas (x 86.2–88.6 and 98.85–102.45, y 60.8–63.1, both layers) that keep ground about 1 mm from `P+` and 3V3 at the cut, where it was 0.2 mm; keep the deburr, check and seal steps anyway. `SW10` is the power button, so a shortened board **needs the UP(2)-as-power option** ([§9.2](#92-power-button): remove `R36`/`R73` and `R62`, then fit `R72`/`R74`; `R62`, `SW10`'s series resistor, stays on the main board on a sawn stub). Without it `PWR_BUTTON` sits at 0 V through `R76`, so with firmware that wakes only on the power button, as the current firmware does, the board leaves deep sleep only through the `SW11` reset (waking on `SW1`/`SW2`, [§9.1](#91-button-ladders), or on a timer would need firmware support) |
| Status-LED window | (102.80, 118.02), back face |

**Frontlight load.** The GDEQ bonded frontlights are V_f ≈ 15 V at I_f ≤ 15 mA per channel;
`R37` = 15 Ω sets ~13.3 mA at full `ADIM` duty, under the panel's 15 mA maximum (§7).
**13.3 mA at full `ADIM` duty is the figure everywhere** — the schematic's design note and the
board silkscreen both print 13.3 mA.

**Button geometry.** Bottom edge, left-to-right facing the screen: BACK · OK · LEFT ·
RIGHT. Sides: UP(1)/DOWN(1) on the right edge, UP(2)/DOWN(2) on the left edge — the front
silkscreen abbreviates these `UP1`/`DWN1`/`UP2`/`DWN2`. (The board
silkscreen prints **OK**.)

### Things that look like mistakes and are not

A handful of items look like errors in KiCad or in a fab's DFM check. They are deliberate:

- **Four dangling `F.Cu` stubs at the bottom button row.** These are the landing tabs described
  in [§9.1.1](#911-front-mounted-bottom-buttons-optional-hand-fitted) — copper for a DIY builder
  to bridge with an iron when fitting front-mounted `MJTP1243` buttons. They carry no net, they
  are not for a PCB fab to populate or "repair", and KiCad's dangling-track DRC warnings on them
  are expected.
- **The empty, mirrored silkscreen text box at the tongue neck is the cut line** — the marked
  line for shortening the board for a smaller panel. It is mirrored because it reads from the
  front face.
- **`J1`'s peg holes are closer to its own pads than the board's hole rule allows.** The two locating pegs (Ø0.65 mm,
  unplated) of the USB-C land sit 0.194 mm from the stacked GND pads `A1`/`B12` and `A12`/`B1`, against the board's
  0.25 mm hole rule (four `hole_clearance` errors). That is the manufacturer's land (GCT `USB4105-GF-A`; the Shou Han
  part draws the same), not a board mistake. Since Rev 1.03 the rule file `silkscreen_pcb.kicad_dru` waives it (next
  bullet), where Rev 1.02 excluded the four errors in the project file.
- **`H2` and `H5` are deliberately not in line** (`H2` at y 70.5, `H5` at y 72.2). They serve
  different things in the case; they are not a misplaced pair.
- **`D2` is a "USB power present" indicator for the user**, not a charge-state indicator. It
  lights whenever USB is attached and says nothing about charging — charge state is read from
  `USB_STAT` ([§3.7](#37-usb--charge-status)).
- **Eight `lib_symbol_mismatch` ERC warnings are expected** — `CR1`–`CR3`, `D8`, `J3`, `J4`, `J5` and `U10`. Their
  symbols were edited inside this schematic (pin names, graphics) after being placed, so the copy cached in the
  schematic differs from the library it came from. Do **not** run "Update symbols from library" on them.
- **Nine `footprint_link_issues` ERC warnings are expected** — `F1`–`F6` and `CR1`–`CR3` use hand-solder
  footprints that their symbols' footprint filters do not list (`Q1`'s is excluded in the project file for the same reason).
  `F3`–`F6` are the four branch PTCs that Rev 1.03 added. ERC reports 45 warnings and no errors in all: those 17, plus
  24 `pin_to_pin`, 2 `single_global_label`, 1 `multiple_net_names` and 1 `four_way_junction`.
- **Nine DRC rules are set to "ignore" in the project file** (`solder_mask_bridge`, `text_height`, `text_thickness`,
  `footprint_type_mismatch`, `lib_footprint_mismatch`, `footprint_filters_mismatch`, `missing_courtyard`,
  `npth_inside_courtyard`, `pth_inside_courtyard`). They silence noise from the vendor footprints, the 0.5 mm-pitch
  FPC connectors and the fine silkscreen art; none of them hides a clearance, connection or parity check.
- **A custom rule file, `silkscreen_pcb.kicad_dru`, is part of the design (new in Rev 1.03).** It holds eight rules.
  Four add clearance around high-voltage nets: GND pours stay 0.5 mm from the switch nodes and the frontlight boost
  output (net class `SW`: `TPS_SW_NODE`, `LED_SW`, `EINK_SW`), 0.3 mm from the panel's high-voltage rails (`PREVGH`,
  `PREVGL` and the charge-pump nodes) and 0.25 mm from the bare LED-cathode pads (`W−`, `C−`); and other nets' vias stay
  0.4 mm from the two switch nodes. Four waive geometry that a part's footprint fixes, only between that part's own
  pads and only down to the as-built value, so anything closer is still flagged: `J3`'s FPC pads and `U10`'s pads
  (0.2 mm gaps), `J1`'s peg holes (0.19 mm) and, since Rev 1.04, `SW11`'s two boss holes (0.099 mm from its own pads,
  the maker's land; expect the board house to trim those pad corners a little). Without those four, KiCad reports
  errors that are not board mistakes. Keep the file next to the project.
- **Six `starved_thermal` DRC warnings are expected** (a pad whose thermal relief has fewer than two spokes
  connected). Five were kept on purpose ([TRACE_AUDIT.md §2.5](records/audit-2026-11-03/TRACE_AUDIT.md#25-ground-pour)):
  `R41` and `R50` (DC only), `J2` pin 17 (one ground pin of the FPC, where even heating during reflow matters more
  than a solid connection), and `J6` pin 4 and `SW9` pin 1 (through-hole, so they also connect on the other layer).
  The sixth is `J1`'s top-left shell tab on F.Cu, which is bonded to ground on both layers
  ([CERT_REVIEW_AUDIT.md §6](records/audit-2026-11-03/CERT_REVIEW_AUDIT.md#6-applied-on-2026-11-03)).
- **DRC on the Rev 1.04 files:** 0 errors, 0 unconnected items, schematic parity clean, and 55 warnings, the same
  items as on Rev 1.03: the 6 starved thermals, the 4 dangling stub tracks above (`track_dangling`, excluded in the
  project file), 44 silkscreen warnings on artwork and part outlines (31 `silk_edge_clearance`, 10
  `silk_over_copper`, 3 `silk_overlap`), none on a reference designator, and one `mirrored_text_on_front_layer` (the
  empty cut-line text box above). The board has 265 vias and 873 teardrops.

---

## Appendix — component summary

| Type | Count | Notable |
|---|---:|---|
| Resistors | 83 | all **0603** (except `R27`, 0805, and `R85`/`R86`, 1206); incl. 15× 33 Ω series, 5× DNP 0 Ω config jumpers plus the DNP 10 kΩ `R72`, 4× cell-polarity detector (R79–R82; `R82` is also the 200 kΩ `TS` pull-down), `R83` DW01A VCC filter, `R84` 1 Ω USB hot-plug damper, `R85` ∥ `R86` 0.1 Ω DW01A current sense |
| Capacitors | 36 | 23× **0603**, 13× **0805** (HV / bulk — see below); 10× marked 50 V (`C9`, `C11`, `C13`–`C20`) |
| ICs | 14 | see below; includes the **DNP** alternate RTC `U13` |
| Switches | 11 | 8 ladder + power (right-angle `TS365ZJ`) + reset `SW11` (SMD ALPS `SKRTLAE010`) + boot `SW6` (through-hole HYP `1TS002A-1600-4300`, `C255782`; all 11 populated) |
| Diodes | 6 | 3× B5819W, SMAJ26A, PESD2IVN-UX, LED |
| Connectors | 7 | USB-C, 24p ZIF, 2× 6p ZIF, microSD, 2-pin battery, 2×6 header |
| Transistors | 9 | 3× AO3401A (Q3/Q7/Q8; see `fabrication/BOM.md`), 4× BSS138 (Q2/Q5/Q6/Q9), IRLML6346 (Q4), FS8205A (Q1, SOT-23-6 — TECH PUBLIC/EVVOSEMI make this MPN in that package; Fortune Semiconductor's own FS8205A is TSSOP-8 only, their SOT-23-6 part is "FS8205" with no A) |
| Thermistor | 1 | `TH1`, Murata NCP18XH103F03RB, 10 kΩ NTC (0603, LCSC `C13564`) on the charger's `TS` pin ([§3.2](#32-battery-charger)) |
| Test points | 5 | UART RX/TX bare pads (`TP1`/`TP2`, fitted) + frontlight `LED_SW`/`C−`/`W−` 1-pin header footprints (`TP3`–`TP5`, **DNP**) |
| Mounting | 6 | plated, GND (`H1`–`H6`) |
| TVS | 3 | `CR1` SMF6.5CA (VBUS, SOD-123FL, LCSC `C19077501`); `CR2`/`CR3` TSD05CDYFR prime / DOWO SD05C-01FTG (`C5299440`) on `J6`'s 3V3 pin (`J6_3V3`, behind `F5`) and on `J6`'s fused battery pin (`/P+_FUSE`) |
| Inductors | 2 | 47 µH (charge pump, `L1`), 10 µH (frontlight, `L2`) |
| Fuse | 6 | `F1` 0805L100WR 1 A PPTC on VBUS; `F2` 0805L075WR 0.75 A PPTC in series with `J6` pin 12 (both 0805); `F3`–`F6` Bourns MF-FSMF010X-2 PTCs, 0.10 A hold / 0.30 A trip (0603, `C210355`) ahead of the frontlight boost (`F3`), in the touch supply (`F4`), on `J6` pin 7 (`F5`) and ahead of the e-paper boost and the panel's logic supply (`F6`) |
| **Total** | **189** | full build: 171 fitted + 10 DNP (TP3–TP5, R43/R45/R58/R66/R72/R74, U13) + 8 bare-copper refs (H1–H6, TP1, TP2); includes the six cell-polarity detector parts Q2/Q9/R79–R82 |

**Passive case sizes.** The board standardizes on **0603** for hand-solderability at the smallest
comfortable size. **Thirteen capacitors are 0805** because the value does not exist in 0603 or
DC-bias derating would gut it:

| Refs | Value | Reason |
|---|---|---|
| `C11`, `C13`–`C17` | 4.7 µF @ 15–23 V | **4.7 µF/50 V does not exist in 0603**; the 0603/50 V ceiling is ~2.2 µF (X5R) / 1 µF (X7R) |
| `C4`, `C6`, `C32` | 22 µF | 0603 22 µF/6.3 V delivers only ~6.7 µF at 3.3 V vs ~12.7 µF for the 0805 part. Prime part is the Murata `GRM21BR61E226ME44L` (the Samsung `CL21A226MAQNNNE` is obsolete at DigiKey); JLC places the Samsung part itself, `C45783` (Basic) |
| `C9` | 4.7 µF/50 V | Frontlight boost output (`TPS923610` COUT). A 1 µF part derates to ~0.6–0.8 µF effective at the 15–24 V LED rail bias, below TI's own COUT minimum; 4.7 µF sits inside TI's 1–4.7 µF window. See §7's blend-time note |
| `C18`–`C20` | 1 µF @ 15 V | Kept with the rest of the `J2` HV cluster |

`F1` and `F2` (fuses) are 0805, `R85`/`R86` (current-sense resistors) are 1206, and `D2` (power LED) is 0603.

**Integrated circuits:**

| Ref | Part | Function |
|---|---|---|
| `U1`, `U6`–`U9` | TPD4E1U06DBVR | ESD arrays (SD data DAT2/3+CLK/CMD on `U1`; SD DAT0/1 + expansion on `U9`; USB `U6`; touch `U7`; expansion `U8`) |
| `U2` | TPS2116DRL | Power-path mux |
| `U3` | TLV75533PDBVR | 3.3 V LDO |
| `U4` | ESP32-S3-WROOM-1-N16R8 | Processor |
| `U5` | DW01A | Cell protection controller |
| `U10` | TPS923610DRLR | Frontlight boost driver |
| `U11` | BQ21040DBVR | Li-ion charger with an NTC input and safety timers |
| `U12` | 74LVC1G04 | Inverter (colour select) |
| `U13` | DS3231MZ | Alternate real-time clock, **DNP** — fit one RTC or none, never both ([§10](#10-real-time-clock)) |
| `U14` | RV-8263-C7 | Real-time clock (fitted in the full build; optional) |

> **Manufacturer note.** Several fitted parts are house-brand equivalents (TECH PUBLIC, PUOLOP,
> etc.) rather than the TI/Onsemi/Nexperia parts the schematic labels suggest.
> The exact parts' pinouts are verified in
> [DESIGN_REVIEW.md](../DESIGN_REVIEW.md) §10 and §12.

---

*Silkscreen is open-source hardware. Predecessor project: [de-link.me](https://de-link.me).*
