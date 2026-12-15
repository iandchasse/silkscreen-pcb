# Silkscreen mainboard: changelog from Rev 1.0 to Rev 1.04

**Baseline:** Rev 1.0 is `aeb5b39`, the files ordered on 2026-09-21: the boards from that order
([records/audit-2026-09-30/AUDIT.md](records/audit-2026-09-30/AUDIT.md)). **Current:** Rev 1.04 (2026-12-15), whose layout is final but
has not been made yet; Rev 1.03 (2026-11-04, branch `1.03`) is the ordered revision. **Written:** 2026-11-04; Rev 1.04
added 2026-12-03, revised 2026-12-04, 2026-12-09, 2026-12-10 and 2026-12-15.

Revs 1.01 and 1.02 were never built; their changes are included and marked. Part and connection changes are read from
netlist diffs of each revision, and the board figures from the board files. The details behind each item are in
[REV_1_03_STATUS.md](REV_1_03_STATUS.md), [NEXT_REVISION.md](NEXT_REVISION.md) and the audits linked from them.

## At a glance

- **Unchanged:** the outline (60 × 111.25 mm), mounting holes, layer count and the ESP32-S3 pin map. No processor pin
  changed nets, so firmware pin assignments carry over. The only cut-out that changed is the display-flex slot (1.04).
- **Parts:** 184 → 189, with 11 not fitted before and after. Added `R84`, `F3`–`F6`, `R85`, `R86`, `TH1`, `C38`; removed
  `R1`, `C1`, `R42`, `R71`. Changed in 1.04: `SW11`, `D2` and `R59`.
- **New footprints:** `J1` (USB-C), `U10` (frontlight driver), `U11` (charger), `MJTP1117_FG` for seven of the nine
  right-angle tact switches, and in 1.04 `SW11` (surface-mount) and `D2` (0603).
- **Board:** vias 192 → 265, teardrops 0 → 873, three no-pour zones, and a custom design-rule file
  (`silkscreen_pcb.kicad_dru`).

## Rev 1.01 (never built)

- **`R84` (1 Ω) in series with `C2`'s ground:** damps the voltage spike when a live USB source is plugged in. The modelled
  worst case at the power switch `U2`'s input falls from 7.95 V to 5.60 V.
- **Cut-down boards:** five GND stitching vias below the cut line. The charge-enable switch also keeps its supply after
  the cut (a 3V3 link here, replaced in 1.02).
- **`J6` pinout label:** its two rows were printed the wrong way round on Rev 1.0; now swapped.
- **Production files:** JLC rotation and position offsets for `U2`, `U5`, `D2`, `D8`, `J7`, `J4`, `U4`, so the placement
  file matches JLC's footprints.
- **Silkscreen:** revision label and tidied reference labels.

## Rev 1.02 (never built)

- **`J1`:** the through-hole GCT USB4085 becomes the SMD USB4105 (JLC C2765186). It has hand-solder pad extensions and a
  JLC position offset, and its traces and shield ring were re-routed.
- **Charge-enable switch (`Q2`/`R81`):** fed from `USB_VBUS` instead of 3V3. `R79`/`R80`/`R81`/`R82` go from
  100k/1M/1M/1M to 1M/10M/100k/10k. That saves about 10 µA in sleep, and cut boards need no rewiring.

## Rev 1.03

### Branch protection, from the case 1 repair

- **Resettable fuses (PTCs)** (Bourns MF-FSMF010X-2: 0.10 A hold, 0.30 A trip) on four supply branches:
  - `F3`: the frontlight booster (net `/LED_VIN`), with a 1 mm no-pour zone so it trips as designed;
  - `F4`: the touch supply, replacing `R42`;
  - `F5`: `J6` pin 7 (net `J6_3V3`), budgeted at 20 mA; heavier loads go on pin 12;
  - `F6`: the e-paper booster and the panel's logic supply (net `EINK_3V3`).
- **Battery protection current sense:** `R85` ∥ `R86` (two 0.1 Ω 1206) between `Q1` pin 3 and GND. The DW01A protection
  chip now trips at 0.83–1.68 A; Rev 1.0 sensed only across its FETs. `C34` goes from 2.2 nF to 0.1 µF.
- **USB-C shell:** tied straight into the ground pours; `R1` (1 MΩ) and `C1` (1 nF) removed.

### Charger

- **`U11`:** the TP4056 is replaced by TI's BQ21040 (SOT-23-6), plus `TH1`, a 10 kΩ temperature sensor (NTC) on the
  board ([REV_1_03_STATUS §14](REV_1_03_STATUS.md#14-bq21040-charger-2026-11-04)):
  - charging only between about 0 and 41 °C at `TH1`;
  - a 30 min pre-charge timer and a 10 h charge timer;
  - input rated to 30 V, and charging stops above 6.6 V;
  - charge current about 115 mA, against about 234 mA from Rev 1.0's TP4056.
- **Charge-enable switch now drives the charger's `TS` pin:** `Q2` goes from AO3401A to BSS138, and `R82` becomes 200k,
  so an unplugged sensor means no charging. `R71` and the `STDBY` status line are removed, so the charge-status ADC
  reading loses its "charge complete" level.
- **`TS` hardening (layout pass, 2026-11-04):** `C38`, the BQ21040 datasheet's optional 0.22 µF ESD capacitor, from
  `TS` to GND, and `TH1` moved from beside the USB-C port to beside `R82` (about 7 mm from `U11`). `TS` is 15.75 mm
  long instead of 23 mm and no longer runs between `F1`'s pads.

### Frontlight driver

- `U10` sits on TI's example land pattern (DRL0006A, 0.20 mm pad gaps, with its own design rule).
- Its corner is re-laid out: GND via moved off the switch node, pour pulled back, pin 4 solid to ground, and a second
  GND via.

### Layout, EMC and durability (no circuit change)

- Ground pours pulled back from switch nodes (0.5 mm) and high-voltage nets; 9 traces and vias moved off high-voltage
  pads.
- New GND vias at:
  - the ESD parts;
  - 10 power layer changes;
  - 14 along the edges;
  - 8 beside fast-signal vias;
  - `U4` pins 1 and 40.
- `C33` and `R7` swapped, so the 0.1 µF sits about 1 mm from the ESP32's 3V3 pin.
- Copper cleared from the mounting holes and the right edge, the antenna keep-out now also blocks pour, and 19 traces
  were straightened.
- Pour-free areas keep ground about 1 mm from `P+` and 3V3 where they cross the cut line.
- To make room for `R85`/`R86`: `R76` relocated, `R8`, `R9` and `U9` moved and rotated, `R72`/`R74` nudged.
- Teardrops on all pads and vias (860).
- Tact-switch metal covers: the leg beside the GND pad (pad 3) is tied to GND on `SW1`–`SW5`, `SW8`, `SW9` and `SW11`.
  The other leg (pad 4) stays free for the front-mounted bottom-button option
  ([HARDWARE.md §9.1.1](HARDWARE.md#911-front-mounted-bottom-buttons-optional-hand-fitted)); `SW7` and `SW10` are
  unchanged.
- The duplicate GND via inside `D3`'s pad is removed; `D3` keeps its own via beside the pad.
- **Side buttons level (2026-11-07):** `SW1`, `SW4`, `SW10` (right) and `SW5`, `SW7` (left) now all sit 2.75 mm behind
  their edge, so the plungers stand out the same 0.97 mm. In Rev 1.0, `SW10` stood out 0.22 mm more than `SW4` and
  `SW1` 0.05 mm less. The copper that ran beside `SW10` (`J6_3V3`, `W-`, `C-`, `R62`, `3V3`) and `SW1` (`R61`) moved with
  them. The 4.26 case draws its power key (`SW10`) from the board file, so a lid printed for Rev 1.0 boards does not
  suit Rev 1.03 boards: regenerate and reprint it with them ([REV_1_03_STATUS §17](REV_1_03_STATUS.md#17-side-buttons-level-straight-left-edge-2026-11-07)).
- **Straight left edge (2026-11-07):** the left edge and the antenna notch's walls leaned 0.045° (the bottom end sat
  0.06 mm further in than the top); they are now exactly vertical, so the main body is 60.000 mm wide from top to
  bottom. The right edge was already straight.

### Silkscreen

The title blocks and back silkscreen print Rev 1.03 and the date 2026-11-04, every reference label is 0.5 mm, and the
touch-option note names `F4`.

### Default build (2026-11-05)

- **RTC:** the default is now `U14`, the Micro Crystal RV-8263-C7 (±20 ppm, about 190 nA, I²C 0x51), in place of `U13`,
  the DS3231MZ (±5 ppm, I²C 0x68). That is about $1.6 less per board at 30 boards. `U13` stays on the board as the DNP
  alternate: fit one RTC or none. The firmware probes 0x68 first and falls back to 0x51. JLC stock of the RV-8263-C7 is
  thin (1,058 on 2026-11-05).
- **Production files:** regenerated for Rev 1.03: the Gerber zip `Silkscreen_Reader_PCB_1.03.zip`, the Toolkit BOM and
  placement, the hand-edited `jlc_bom.csv` and the other-fab files. The Rev 1.02 zip moved to `production/backups/`.
  `U14` carries a JLC rotation correction (the `FT Rotation Offset` field), because JLC's library footprint for the part
  is landscape and KiCad's is portrait.

### BOM and field fixes (2026-11-12)

- **Parts, BOM only** (same footprints and rotations; [BOM audit](records/audit-2026-11-12/BOM_AUDIT.md)): `C38` is now Samsung
  CL10B224KA8NNNC (`C21120`, 25 V, a Basic part; `TS` self-clamps at about 2 V), which removes one Extended fee. `F2` is
  Brightking SMD0805B075TF (`C269105`), with the same listed ratings as the Littelfuse 0805L075WR and 65k in stock against
  1.7k. `U12` is TI's own SN74LVC1G04DBVR (`C7827`) in place of the MDD clone. Together they take about $0.56 / $0.35 /
  $0.20 / $0.12 off each board at 5 / 10 / 30 / 100 boards. Hand builds keep the Yageo `C38` and the Littelfuse `F2`.
- **`U14` fields:** its Datasheet and Description were still the RV-3028-C7's, on the schematic symbol and the footprint.
  Both now match the RV-8263-C7 library symbol. No production file carried them.

## Rev 1.04 (2026-12-15)

Room for a variant of the touch panel's flex tail, whose steel-backed IC block is larger and sits closer to the fold,
plus a surface-mount reset switch and three fewer part types. **No circuit change:** every net and connection is Rev
1.03's; the parts that differ are `SW11`, `D2` (new parts), `R59`, `C10`, `C12`, `C38` (values) and `C3` (a higher
voltage rating). The boot button `SW6`, which Rev 1.03 left off, is fitted.

- **`J4`** (touch connector) sits 3.9 mm further from the display-flex slot and 2.5 mm toward `J2` (−x); the last
  1.5 mm of the sideways move, on 2026-12-09, turned `R14` and `R15` upright beside it. `U7` moved beside `J4`, so each
  touch line runs from `J4` through its `U7` pad with no side branch (5.6–10.0 mm; Rev 1.03: 9.8–15.5 mm with 5–14 mm
  stubs). `R44`, `R46`, `R52` and `F4` moved with them. A 3D-printed fit test passed `J4` 4.4 mm out; it was then set
  0.5 mm nearer the slot (2026-12-10) to give the touch tails more length.
- **Capacitors** (2026-12-09): `C3`, `C10` and `C12` are now `C2`'s 10 µF 25 V part (`C96446`; before, 10 µF 10 V for
  `C3` and 4.7 µF 16 V for `C10` and `C12`), and `C38` is the board's usual 0.1 µF (`C14663`; before, 0.22 µF). Three
  part types fewer, so three JLC loading fees less: about $0.90 / $0.43 / $0.11 / $0.02 off each board at 5 / 10 / 30 /
  100 boards. Neither `LED_VIN` (`C12`) nor `EINK_3V3` (`C10`) is switched, so the larger capacitors add no switch-on
  surge.
- **No solder paste on the unfitted pin-order links** `R43`, `R45`, `R58`, `R66` (2026-12-09): the larger tail's steel
  plate lies over them. Their footprint is a project copy without paste (`r_0603_nopaste`); to use the swapped pin
  order, solder them by hand.
- **Display-flex slot:** 47.1 × 3.70 mm (x 50.65–97.75, y 138.80–142.50), corner radius 1.5 mm along the edge nearer
  `J4` and 1.0 mm along the other; was 47.04 × 1.30 mm. The copper along it moved up with that edge, with `R43` and
  `R60` (now upright beside the light-strip tail's path from `J3`).
- **Front silkscreen:** the four QR codes moved up 1.6 mm (three of them also a little to the right), each with its
  label turned to read vertically beside it. On the back, the revision line (now smaller), the swapped-pinout note and
  the "extra LED outputs" line moved.
- **E-paper parts clear of the touch tail's steel plate:** `C13`–`C20` and `C22` moved toward `J2` (1.5–4 mm), with
  `R14` and `R15`; `D6` moved too. By the copper geometry (not simulated), the booster's input loop is smaller
  (28 → 19 mm²) although its ground return from `R14` to `C10` is longer (10.6 → 15.2 mm); the commutation loop
  encloses less (41 → 35 mm²), with a longer ground path from `R14` to `C14` (3.8 → 6.7 mm).
- **E-paper capacitors off the ribbon's path (2026-12-15):** `C17` and `C22` moved to above `J2`'s pin 5 and west of
  `J2`, and `C18` and `C19` stand upright side by side in the strip between the ribbon's tongue and the touch tail's
  plate. Before, all four lay under or against the ribbon. From the board file and the case model's outline of the
  ribbon (calculated, not measured; the outline is good to about ±0.5 mm at the tongue's edge and ±1–2 mm at its
  shoulders): `C17` and `C22` are now 2.4 mm and 1.6 mm clear of it; `C18`'s courtyard no longer meets it (before,
  1.5–1.9 mm²) and `C19`'s overlaps it by 0.3–0.5 mm² (before, 1.5 mm²); the pad copper of `C18` and `C19` over it fell
  from 1.6 mm² to 0.01 mm², and `C19`'s west pad stands 0.18 mm from the tongue's edge. Fitting two upright capacitors
  into the 3.2 mm strip puts `C18`'s pad 0.4 mm inside a margin of 1.5 mm drawn around the plate (an approximate box),
  which is still about 1.1 mm from the plate itself. Track lengths from the pin stubs: `C17` 15.8 → 2.4 mm, `C18`
  9.8 → 11.9 mm, `C19` 8 → 8.4 mm, `C22`'s branch 12.2 → 13.7 mm. DRC reports the same items as before the move.
- **Supporters' names (2026-12-15):** eight more names on the front silkscreen, 50 in all (`TDS`, `Brandon D`, `Rai S`,
  `myki224`, `TuxedoMakes`, `Shannon L`, `Vitaly K`, `Chris`, after `Lian K`), at the same type size and line spacing.
  The box cannot grow downward (the QR codes start 0.7 mm under it and end 0.35 mm above the display-flex slot's
  edge), so its top edge rose 1.0 mm (to y 117.6), the "made with love by Ian C" heading moved up 0.25 mm, and the
  text's inner margins shrank (1.0 → 0.6 mm at the sides), which makes room for a seventh line. The top line is split
  around `H6`'s ring and `SW6`'s two pads, as two separate text items (the box's own first line is blank). The stray
  full stops that steered the old text around `SW11`'s hole are gone, and no silkscreen now overlaps a solder-mask
  opening (before, a few letters touched or crossed them, near `SW6` and `SW11`'s hole); the nearest text is about
  0.07 mm from `SW6`'s pad opening (plotted silkscreen and mask, ±0.05 mm). About 25 mm of line length is free, enough
  for three or four more names. DRC reports the same items as before.
- **Renders:** `docs/images/board-top.png` and `board-bottom.png` now show a white solder mask with black silkscreen
  (JLCPCB's white option) in place of KiCad's default green, and the gold pads in a muted champagne / rose gold (about
  RGB 206, 170, 136, matched to photographs of white JLCPCB boards with ENIG; KiCad itself draws them lemon yellow).
  Colour is a rendering choice only: the board file sets none, and the factory files carry none. Both images were
  redrawn from the 2026-12-15 board, so the back one carries the new date label.
- **Reset switch `SW11`:** ALPS `SKRTLAE010` surface-mount side push (JLC `C110293`) in place of the through-hole
  right-angle switch. Its plunger axis is about 1.8 mm behind the board's back face instead of 2.7 mm, so **a case made
  for Rev 1.03 or earlier needs a new reset pinhole** (about 0.9 mm closer to the board).
- **Power LED:** `D2` is now a red 0603 (KENTO KT-0603R, `C2286`, Basic) under the reset plunger, 0.6 mm tall, and `R59`
  is 4.7 kΩ instead of 2 kΩ. A straight reset pin clears it by at least 0.5 mm.
- **Boot button `SW6` fitted (2026-12-15):** its do-not-populate flag is cleared in the schematic and the board, so it
  is in the BOM and the placement file, and its JLC part is the HYP `1TS002A-1600-4300` (`C255782`, Extended,
  through-hole, soldered by the factory's hand-soldering step; 3,010 in stock on 2026-12-15, where the APEM `MJTP1243`
  the schematic names had none). The land, copper and every fabrication layer are unchanged: the Gerber and drill
  files match the previous export, and DRC and ERC give the same items. The two makers' drawings give the same body
  (6 × 3.5 × 4.3 mm) and a 6.5 mm pin pitch; the HYP cap is white and the APEM black. It makes download mode independent
  of USB-Serial-JTAG: hold it while tapping `SW11`. Cost: $0.04 a board in parts (JLC's price up to 199 pieces) and two
  more hand-soldered joints, about $0.03 ([BOM.md](../fabrication/BOM.md#cost)). The legs are 3.5 ± 0.2 mm long on the
  HYP drawing, so they stand about 1.9 mm proud of the front (calculated: leg less the 1.6 mm board): a case with a
  midplate behind the board needs a hole for each, or the legs trimmed. The printable cases in `silkscreen-enclosures` have the
  holes since 2026-12-14, but their copy of the board still lists `SW6` as unfitted. Renders, STEP model, assembly
  drawing, schematic plot and `13-boot-buttons.png` were regenerated with it.
- **Board:** 14 more vias (265), teardrops 873, and an eighth design rule for `SW11`'s two boss holes.
- **Expansion header `J6`:** the JLC part is now Hong Cheng HC-PM254-8.5H-2x6PW (`C22373932`) in place of the CJT
  A2541HWR-2x6P (`C5333437`), of which JLC had 153 left on 2026-12-09. By the two drawings the holes, body and
  overhang are the same, so neither board nor case changes. About $0.15 a board cheaper.
- **Revision date (2026-12-15):** both title blocks, schematic and board, read 2026-12-15 (were 2026-12-09), and so does
  the back-silkscreen label, which is the text `Rev ${REVISION} ${ISSUE_DATE}` and so follows the board's title block.
  The schematic PDF, the layout PDF, `full-capture.png` and the Gerber zip were regenerated with it; in each only the day
  changed (09 to 15, in the title block and in the label), and DRC and ERC give the same items as before.
- **Factory files:** regenerated 2026-12-10 and again 2026-12-15, after the capacitor move, for the supporters' names,
  for the new revision date and for `SW6` (`Silkscreen_Reader_PCB_1.04.zip`, which `SW6` leaves unchanged;
  the 1.03 zip is in `production/backups/`). In
  `jlc_bom.csv`, `SW6` is on its own through-hole line (`C255782`), `SW11` has its own surface-mount line, `D2` is `C2286`, `R59` joined `R6`'s 4.7 kΩ line, `C3`, `C10`
  and `C12` joined `C2`'s line and `C38` the 0.1 µF line. `D2` no longer needs a JLC rotation correction. `SW11`, `D2`
  and `R59` add about +$0.20 / +$0.26 / +$0.10 / +$0.12 a board in parts and fees at 5 / 10 / 30 / 100 boards, less
  about $0.06 of through-hole assembly labor; the capacitor merges take off more than that at 5 and 10 boards
  ([BOM.md](../fabrication/BOM.md#cost)).
- **Checks:** DRC and ERC give the same items as on Rev 1.03 (0 errors, 0 unconnected, schematic parity clean), and the
  Gerber and drill files match an independent KiCad export.

### Before ordering Rev 1.04

None of the mechanical changes has been tried on a real board, and `J4`'s final place has not been in a fit test (the
printed model had it 0.5 mm further out). The margins below are calculated, not measured, so check your own panel.

1. **The usual touch tail.** With `J4` 3.9 mm further out, it reaches when pulled straight, with about 1.4 mm to spare
   with the panel flat on the board and 0.7 mm with it 1.4 mm up, where the 4.26 case holds it. A relaxed fold comes up
   about 3 mm short in the case model (which does not yet include the new slot). Test on a Rev 1.03 board with the panel
   fitted, centred across the board and 1.4 mm up: mark the tail at `J4`'s mouth, unplug it and pull it straight along
   the board. The mark must pass the mouth by at least 3.2 mm (3.6 mm on the large-block tail); the calculation gives
   about 3.9 and 3.5 mm. The panel drawing's tongue spacing would put `J4` 1.1–1.7 mm further from `J2` than this; try
   the real tails.
2. **Its IC block, `U7` and `R43`.** With the usual tail's spare length left at the slot end, its block stops about
   0.2 mm short of `U7`'s pads, and its other end reaches about 0.2 mm onto the pads of the unfitted link `R43`. The
   FT01C drawing grounds the block's stiffener, so tape over `R43`, and over `U7`'s leads if the block rides on them.
3. **The large-block tail** is tighter still, because its steel plate starts 4.5 mm below the glass and cannot bend
   over the slot's edge. It has about 0.9 mm to spare with the panel flat on the board and is about 0.1 mm short with it
   1.4 mm up, which is nothing next to the ±0.6 mm of figures taken from photos. Fit-test it with the panel 1.4 mm up,
   with a printed model of the board if no board is at hand.
4. **The e-paper ribbon** no longer passes over `C17` (1.25 mm tall) or `C22` (0.8 mm): they stand above and west of
   `J2`. `C17` is about 1.2 mm behind `J2`'s rear face, where its lever opens, and Hirose's open-lever drawing has not
   been checked against it. `C18` and `C19` (1.25 mm tall) stand upright beside the ribbon's tongue, `C19`'s pad 0.18 mm
   from its edge on the case model's outline (good to about ±0.5 mm). Check that the lever opens freely, that the ribbon
   lies flat beside `C18` and `C19` without resting on them, and, with the large-block panel, that its steel plate
   clears `C18` (about 1.1 mm by the model).
5. With the large-block panel, its steel plate lies over the unfitted links `R43` (fully), `R45`, `R58` and `R66`
   (partly). Their pads now get no solder paste; check that the plate does not touch the bare pads, and tape over them
   if it does.
6. **JLC placement preview:** `SW11`, `D2`, `U7`, `D6`, `J4`, `R14`, `R15`, `R60`, `C17`, `C18`, `C19`, `C22` (the last
   three upright, CPL angle 90), `C3`, `C10`, `C12`, `C38`, `F2`, `U12`, `J6` (whose part codes have changed), and `SW6`
   (now fitted; a symmetric two-pin part, so only its place matters, and the factory solders it by hand). None of these
   has been seen yet.
7. **Case:** redraw the reset pinhole and its pin guide, and give the case model the new slot and the fitted `SW6`
   (its midplate holes exist; the board copy in `silkscreen-enclosures` lists `SW6` as unfitted).
8. **Stock:** as for 1.03, `U10` is the scarce part (64 at JLCPCB on 2026-12-09; its fallback TPS923611 had 6). No
   firmware change is needed.

## Behaviour that differs from Rev 1.0

- **Charging:** slower (about 5 h for 500 mAh, against 2.5–3 h), stops outside about 0–41 °C, and is capped at 10 h.
- **Charge-status reading:** firmware must decode it differently (NEXT_REVISION item F11).
- **Frontlight:** keep the 50 % brightness cap (item F6).
- **Battery protection:** it trips at 0.83–1.68 A, and a trip on battery needs USB to clear
  ([TRIAGE §5.1](records/independent-review-2026-11-03/TRIAGE.md#51-l-8-what-q3-and-q8-do)).
- **Faults:** on the frontlight, e-paper, touch or `J6` pin 7 branches, a fault now trips that branch's fuse instead of
  loading the whole rail.
- **`J6` pin 12 while charging:** the BQ21040 ends a charge when the current into `P+` falls to about 10 % of 115 mA
  (9–14 mA; the TP4056 ended at about 23 mA). A continuous load of more than about 5 mA on pin 12 while USB is connected
  keeps the charge from terminating, and the 10 h timer then stops it
  ([audit](records/audit-2026-11-07/BQ21040_AUDIT.md#2-findings-that-matter-merged-across-the-lenses), finding 1).
- **Charging window:** guaranteed only from +1.6 to +37.7 °C at `TH1` (nominal −1.1 to +40.9 °C), and `TH1` reads about
  1.5–3 K warm while charging, so in a warm room or a closed case a charge can pause and resume (audit finding 2).

## Readiness for an order of Rev 1.03 (2026-11-04)

The design is well checked. Every change passed the design-rule check with 0 errors, the schematic and board agree, and
the netlists diff cleanly. Most changes are protective: they close the gap that both field failures fell into, faults
that draw less than 1 A and so never trip the input fuse ([BOARD_FAILURES.md](BOARD_FAILURES.md)). A case-1-style short
in `U10` now trips `F3` in seconds instead of burning.

A batch working like the 1.0 batch is a different question. Rev 1.0 is a proven build. Its record isn't spotless
(case 1 was traced to `U10`, case 2 is still unexplained), but most of the board is proven. In 1.03, several changes
reach every board and none has ever been built:

| Change | If it were wrong | How to retire the risk |
|---|---|---|
| `J1` SMD USB-C and its JLC offset (1.02) | Every board: no USB or charging; weaker mechanical hold than the through-hole part | JLC placement preview; first-article build; plug-cycle and side-load check |
| BQ21040, sensor and switch (1.03) | No charging, or charging at the wrong temperatures | Placement preview (chip rotation); first-article charger checks ([NEXT_REVISION §6](NEXT_REVISION.md#6-verification)) |
| `U10` on the new land pattern (1.03) | Frontlight dead or pins bridged | Placement preview; inspect the solder joints |
| Branch fuses `F3`–`F6` (1.03) | Brown-outs or false trips during refresh, full brightness, or touch | Full refresh, 30 min at 100 % light, touch test |
| Sense resistors and `C34` (1.03) | Protection trips on load peaks, device dead until USB | Measure the combined peak current (review item L-2) |
| Layout edits, vias, teardrops, shield tie | Low; all pass the design-rule check | Visual inspection |

An independent audit of the charger block (2026-11-07: the IC and its power path, the `TS` network and enable logic, the
JLC files, the layout) found no blocker and no major. Its minor findings and the added first-article checks are in
[records/audit-2026-11-07/BQ21040_AUDIT.md](records/audit-2026-11-07/BQ21040_AUDIT.md).

**Before any order:**

1. **Production files: regenerated on 2026-11-05.** `production/` is Rev 1.03, with the BQ21040 and the new fuses. What is
   left is the placement preview at JLC: look at the rotation of `U11`, `U14`, `J1`, the fuses `F3`–`F6` and the new
   0.22 µF `C38` before approving the order. The rotation corrections for `U11` and `U14` were derived from JLC's
   library footprints, not from the preview.
2. **Check `U10` stock.** On 2026-11-04 LCSC showed only 68 TPS923610. Everything else new was plentiful (the BQ21040
   at 3,365). Check JLC's own stock against the batch size; the README describes a two-part substitute if it runs out.
3. **Firmware:** the pin map is the same. Add the charge-status decode (F11), keep the 50 % brightness cap (F6), and
   ideally the touch-sleep and low-battery items (F9, F10).

**Recommendation:** build a small first-article run of about five boards and run the checks in
[NEXT_REVISION §6](NEXT_REVISION.md#6-verification) and
[REV_1_03_STATUS §10](REV_1_03_STATUS.md#10-review-checklist-in-kicad) before a full batch. If those pass, 1.03 deserves
at least the confidence 1.0 has, and more on safety.
