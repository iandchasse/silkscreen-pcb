# Fabrication & assembly — Silkscreen (silkscreen_pcb)

Active assembly workflow: **JLCPCB**, using KiCad **9.0.6** and the **Fabrication Toolkit**
for placements. Board: 2 layers, 60 × 111 mm, 1.6 mm thickness, 1 oz copper.

**Read [DESIGN_REVIEW.md](../DESIGN_REVIEW.md) before releasing files.** It is the only
engineering verdict/action list.
The current source (Rev 1.04) has **189 references = 171 fitted (159 SMD + 12 through-hole) + 10 DNP + 8 bare-copper** (H1–H6, TP1, TP2). The files in
`production/` are generated from it: the Gerber zip, BOM, placement and `netlist.ipc`.
Regenerate them after any schematic or PCB edit. **Rev 1.04 has not been built**: check the open items in
[CHANGELOG.md](../docs/CHANGELOG.md#before-ordering-rev-104) before ordering it.

The step-by-step JLCPCB upload flow and the optional/base part groups are in the root
[README](../README.md#order-an-assembled-board-step-by-step).
**JLCPCB is the only route that has produced working boards.** Other factories are supported in the sense that
their upload files are generated and kept current — `python fabrication/make_fab_files.py --split` writes a
PCBWay BOM + placement file, a NextPCB BOM + centroid and an assembly drawing into
[`production/other_fabs/`](../production/other_fabs/). I have not ordered from NextPCB or PCBWay.
Which factory to use is the builder's choice.

## Release records

Keep these together as one revision, including the accepted factory copies:

| Record | Local file | Meaning |
|---|---|---|
| Gerbers/drills | `production/Silkscreen_Reader_PCB_1.04.zip` | Toolkit output; every layer and drill file matches a fresh `kicad-cli` export (2026-12-15); re-verify after any board change |
| Placement | `production/positions.csv` | Toolkit CPL: 171 rows, all bottom side; `U13`, `TP3`–`TP5` and the DNP resistors are absent, and so are the bare-copper `TP1`/`TP2` and `H1`–`H6`. The rows for `U2`, `U5`, `D8`, `J4`, `J7`, `U4`, `J1` and `U14` come out corrected for JLC's library footprints from the Toolkit offset fields (see the assembly checklist) |
| Factory BOM | `production/bom.csv` (+ `designators.csv`, `netlist.ipc`) | Toolkit BOM, populated from the footprints' `LCSC` field — 71 lines carrying a code (68 distinct codes) over 171 placements. The nine through-hole switches come out on two lines (`MJTP1117_FG` ×7 and `MJTP1117` ×2, same code `C557598`), the surface-mount `SW11` on its own (`C110293`) and the through-hole boot button `SW6` on its own (`C255782`); `jlc_bom.csv` keeps the nine as one |
| Upload BOM | `production/jlc_bom.csv` | **The single BOM to upload.** Every part verified against JLC's library (see `BOM.md`); every fitted reference's value and part code cross-checked against the schematic and against the Toolkit's `bom.csv`. DNP parts are listed with an empty part number so JLC skips them |

The Toolkit files are regenerated locally and are not the same thing as an accepted factory release: matching local
files does not prove which revision, CAM edits, rotation edits or substitutions JLC has accepted. Preserve approval
emails and accepted assembly previews (including the D2 substitution) with the release record.

[`BOM.md`](BOM.md) is the netlist-derived bill of materials (the JLC full build and the
hand-build/DigiKey list with its cost comparison).

## Part fields (MPN / Manufacturer / LCSC)

[`part_fields.csv`](part_fields.csv) maps every reference to its **prime part** (genuine manufacturer MPN — what a
hand-builder orders from DigiKey/Mouser) and its **LCSC code** (what JLCPCB actually places; same part where LCSC
stocks the original, otherwise the vetted equivalent — the last two columns say which). `J7` is the one deliberate
mismatch: prime = GCT MEM2075, LCSC = SHOU HAN TF PUSH, on the dual-source footprint.

```bash
python fabrication/apply_part_fields.py          # dry run: lists what would change, warns about drift
```
```bash
python fabrication/apply_part_fields.py --write  # apply — KiCad must be closed (the script checks the lock file)
```

The script writes only the `MPN`, `Manufacturer` and `LCSC` fields (hidden) and the DNP flag from the CSV's `DNP`
column; Value, Footprint and vendor fields are untouched, and re-running is a no-op. Afterwards open the schematic
and run **Update PCB from Schematic** with *Update footprint fields* ticked — the Fabrication Toolkit reads `LCSC`
from the footprints, so its `bom.csv` then carries the right part numbers without hand-editing. To change a part,
edit the CSV row and re-run. A fitted part with an MPN but an empty LCSC makes the Toolkit export the MPN as the
JLC part number; the dry run warns about that.

## Generated exports

Gerbers are generated artifacts; there is no requirement to commit them (`fabrication/gerbers/` and
`fabrication/*.zip` are gitignored). Preserve the actual accepted release archive somewhere durable, even if it
stays outside Git.

For a raw KiCad cross-check (not a replacement for the Toolkit set):

```bash
kicad-cli pcb export gerbers -o fabrication/gerbers/ \
  --layers F.Cu,B.Cu,F.Mask,B.Mask,F.SilkS,B.SilkS,F.Paste,B.Paste,Edge.Cuts \
  --no-protel-ext --subtract-soldermask silkscreen_pcb.kicad_pcb
kicad-cli pcb export drill -o fabrication/gerbers/ --format excellon \
  --drill-origin absolute --excellon-units mm --excellon-separate-th silkscreen_pcb.kicad_pcb
kicad-cli pcb export pos -o fabrication/gerbers/cpl_all.csv --format csv --units mm --side both silkscreen_pcb.kicad_pcb
```

Raw text diffs against the Toolkit's Gerbers are not meaningful (it adds attributes and uses a different slot
encoding); compare geometry (rasterize or use a viewer) instead.

## Assembly checklist

- Export the **final CPL through Fabrication Toolkit**, preserving its component-rotation corrections. A raw KiCad
  angle may differ from a JLC assembly angle. **Seven parts' raw rows do not match JLC's library footprints** (U2
  TPS2116 SOT-583 and U5 DW01A rotation, D8 SOT-323 rotation, U14's body orientation (JLC's footprint
  for the RV-8263-C7 is landscape, KiCad's is portrait), J4's footprint anchor 0.73 mm off its
  pad pattern, U4/J7 origin offsets). They carry Toolkit fields on both the schematic symbol and
  the footprint, so every Toolkit run writes the corrected rows: `FT Rotation Offset` -90 on U2 and U14, 90 on U5, 180 on
  D8; `FT Position Offset` `1.6,-5.3` on J7, `-0.73,0.218` on J4, `0,-3.664` on U4 (and, since Rev 1.02, `0,1.305` on J1, below).
  `D2` needs no offset since Rev 1.04: it is an 0603 (`C2286`) whose KiCad **pad 1 is the cathode** (at (102.80, 117.15),
  toward `R59`), and its unchanged CPL angle (270) puts JLC's anode on the `USB_VBUS` pad. Set JLC's **Confirm Parts Placement** to
  Yes and check these parts in the preview. Check `U10` too (TPS923610DRLR on TI's example land: pin 1 is the `/LED_VIN` corner, behind `F3`, at
  (50.24, 121.50), pin 4 `GND` diagonally opposite) and the polarized diodes `D3`–`D6`, whose **pad 1 is the cathode**:
  pad 1 of `D3` SMAJ26A is at (95.45, 58.80); pad 1 of `D4`, `D5`, `D6` B5819W at (82.07, 117.66), (84.60, 117.65), (78.95, 115.81).
  They carry no Toolkit offset fields.
  Check `J1` as well: it is the 12-pad SMD USB-C socket (Shou Han `C2765186`, the GCT `USB4105` land). JLC's library
  footprint for it (EasyEDA `USB-C-SMD_TYPE-C-16PIN-2MD-073`, read from EasyEDA's public API on 2026-10-22) has the same pad order and
  orientation as KiCad's land (A1/B12 at the left end, mouth toward +y, pegs 1.07 mm in front of the pad row), so it needs no rotation
  offset, but its origin is 2.375 mm in front of the pad row where KiCad's is 3.68 mm. JLC places a part by that origin, so `J1` carries
  `FT Position Offset` `0,1.305` and its CPL row is (100.455, −106.95, 270): KiCad's footprint origin (101.76) moved 1.305 mm toward the
  pad row. The same reading reproduces `J4`'s existing offset. It should sit with its twelve pads on the pad row at x 97.5–98.65 and its
  pegs in their holes, mouth toward the board edge; JLC's own preview has not been seen yet, so check it there, and if it is still off
  change the field. Its four shield slots carry paste apertures (`B.Paste`) for the tab joints. Its twelve pads also have copper-and-mask extensions
  0.3 mm behind them (extra pads of the same number and net with no paste layer, 0.2 mm at `A8`), for hand-soldering: the factory's
  paste apertures stay the library land's and the mask dams stay 0.2 mm.
- Check the other parts that are new in Rev 1.03: `U11` (BQ21040, SOT-23-6), `U14` (RV-8263-C7, SMD3215-8P; its CPL row is
  (63.85, −118.05, 270)), the 0603 fuses `F3`–`F6`, the 1206 sense resistors `R85`/`R86`, `TH1` and `C38`. The rotation
  corrections for `U11` and `U14` were derived from JLC's library footprints, not from JLC's preview, which has not been seen
  for this revision.
- Rev 1.04's changed placements, to check in the preview: `SW11` (ALPS side push, CPL (98.675, −118.023, 270), no
  offset: stem toward the right board edge, both pegs in their holes), `D2` (above), `U7` (CPL (97.0, −123.4, 270)),
  `D6` (CPL angle 90), `J4` at its new place (CPL (90.73, −122.382, 0)), `R14` and `R15` (turned upright beside
  it, CPL angle 90), `R60` (turned upright, CPL angle 90), `C17` above `J2` (CPL (68.70, −121.90, 180)), `C22` west of
  `J2` (upright, CPL (65.50, −128.90, 90)) and `C18` and `C19` (upright in one column beside the e-paper ribbon, CPL (82.00,
  −134.40, 90) and (82.00, −130.50, 90)). `SW11`'s two unplated boss holes sit 0.1 mm from its own pads (the
  maker's land): expect a DFM note and slightly trimmed pad corners. JLC's preview has not been seen for Rev 1.04.
- Reconcile each BOM reference and exact manufacturer/MPN/LCSC code with the accepted order.
  Check the JLC preview for rotation, side and polarity; a matched code alone does not verify these.
- Confirm through-hole soldering for J5, J6, `SW6` and the fitted through-hole buttons (`SW11` is surface-mount). They are not all SMT parts.
- Confirm J7's actual locating-peg fit and approved placement before assembly.
- The tongue neck is a **single 5.30 × 1.10 mm slot** on `Edge.Cuts` (x 89.59–94.89, y 61.40–62.50), at or
  above JLC's 1.0 mm minimum routed slot, as is the 47.1 × 3.70 mm display-flex slot; no slot DFM note is
  expected.
- Save the accepted files and substitutions together. Regenerate/review the complete set after **every** source
  change rather than mixing a new board with an old placement file (`production/positions.csv` older than the PCB
  is stale by definition).

## Population and origin

- Full-build DNP: **TP3, TP4, TP5, R43, R45, R58, R66, R72, R74, U13** (`SW6`, the BOOT button, was on this list until Rev 1.03; Rev 1.04 fits it) — flagged DNP in
  both the schematic and the PCB, so Toolkit exports agree with the BOM. `U14` (RV-8263-C7, `C5137460`, ±20 ppm, I²C `0x51`) is
  populated; `U13` (DS3231MZ+TRL, `C107410`, ±5 ppm, I²C `0x68`) is its DNP alternate — fit one RTC or none. The addresses differ,
  so two would not clash on the bus, but the second is wasted money. Keep unselected references in the order when useful for explicit population tracking.
- Holes H1–H6 and the bare test pads TP1/TP2 need no purchased components; TP3–TP5 are 1-pin header footprints,
  DNP in the full build.
- Centroid uses the KiCad page origin (same as the gerbers); Y is negative (KiCad Y-up
  convention). Preserve a common origin and check the assembled overlay.
- Never populate both sides of mutually exclusive touch/button link options: `R73`/`R74`, `F4`/`R43`, `R66`/`R44`,
  `R45`/`R46` and `R52`/`R58` each join two nets that must stay apart.
