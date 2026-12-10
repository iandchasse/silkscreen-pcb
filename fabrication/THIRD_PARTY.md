# Third-party library files

The board **design** in this repository (schematic and PCB) is licensed **CERN-OHL-S-2.0**
(see [`../LICENSE`](../LICENSE)). A handful of component **library files** — symbols, footprints
and 3D models under `KiCad/9.0/3rdparty/` — were obtained from **SnapEDA**, **Ultra Librarian**
and **SamacSys / Component Search Engine**.

**What that means for licensing:**
- ✅ All three vendors permit *using* these parts in a design and distributing the resulting
  **board design under any license** — so the CERN-OHL-S license on this project is unaffected,
  and you may fabricate, use, sell and modify boards made from it.
- ⚠️ All three **restrict redistributing the raw model files** as a standalone, reusable PCB
  library. They are included here only for build convenience. **If you fork or redistribute this
  repo as a component library, re-download each part from its vendor** (links below).
- The board also builds without these files: symbols are cached in `silkscreen_pcb.kicad_sch`
  and footprints are embedded in `silkscreen_pcb.kicad_pcb`, so you can regenerate fab data even
  if the `3rdparty/` folder is absent.
- Manufacturer 3D STEP models (e.g. Hirose, TI) carry their own manufacturer terms.
- Everything else in the design uses **KiCad's standard libraries** (CC-BY-SA-4.0 with the
  library exception — freely redistributable).

## Vendored parts

| MPN | Ref(s) | Files provided | Source | Re-download |
|---|---|---|---|---|
| FH34SRJ-24S-0.5SH(50) | J2 | symbol, footprint, 3D | SnapEDA | https://www.snapeda.com/search/?q=FH34SRJ-24S-0.5SH |
| FH34SRJ-6S-0.5SH(50) | J3, J4 | symbol, footprint, 3D | SnapEDA | https://www.snapeda.com/search/?q=FH34SRJ-6S-0.5SH |
| PPPC062LJBN-RC | J6 | symbol, footprint | SnapEDA | https://www.snapeda.com/search/?q=PPPC062LJBN-RC |
| TPD4E1U06DBVR | U1, U6–U9 | symbol | SnapEDA | https://www.snapeda.com/search/?q=TPD4E1U06DBVR |
| TSD05CDYFR | CR1–CR3 (symbol only; CR1 is SMF6.5CA and CR2/CR3 use standard SOD-323 footprints) | symbol | SnapEDA | https://www.snapeda.com/search/?q=TSD05CDYFR |
| FS8205A | Q1 | symbol | Ultra Librarian | https://app.ultralibrarian.com/search?queryText=FS8205A |
| TPS923610DRLR | U10 | symbol; footprints (unused since Rev 1.03, see the notes) | Ultra Librarian | https://app.ultralibrarian.com/search?queryText=TPS923610DRLR |
| MJTP1117 | SW1–SW5, SW7–SW10 (footprint) | footprint; the project-made variant `MJTP1117_FG` (see the notes) | SamacSys / Component Search Engine | https://componentsearchengine.com/search?term=MJTP1117 |
| SKRTLAE010 | SW11 | footprint (project copy of KiCad's), 3D model (project-made) | KiCad's stock `Button_Switch_SMD:SW_Push_1P1T-MP_NO_Horizontal_Alps_SKRTLAE010` (KiCad libraries, CC-BY-SA-4.0 with the library exception) | n/a, see the notes |
| 0603 LED, 0.6 mm | D2 | footprint (project copy of KiCad's), 3D model (project-made) | KiCad's stock `LED_SMD:LED_0603_1608Metric_Pad1.05x0.95mm_HandSolder` (same licence) | n/a, see the notes |
| 0603 link without paste | R43, R45, R58, R66 | footprint (project copy of KiCad's) | KiCad's stock `Resistor_SMD:R_0603_1608Metric_Pad0.98x0.95mm_HandSolder` (same licence) | n/a, see the notes |
| RV-8263-C7 | U14 | symbol (project-made) | derived from KiCad's stock `Timer_RTC:RV-3028-C7` symbol (KiCad libraries, CC-BY-SA-4.0 with the library exception), pins renamed for the RV-8263-C7; the footprint is KiCad-standard `Package_SON:MicroCrystal_C7_SON-8_1.5x3.2mm_P0.9mm` | n/a — edit `KiCad/9.0/3rdparty/RV-8263-C7/RV-8263-C7.kicad_sym` |
| microSD push-push (unified) | J7 | footprint (project-built), 3D model | GCT MEM2075 pad geometry + SHOU HAN TF PUSH DXF + FastEDA 3D (via Protoflow) | see note below |

Notes:
- `MJTP1117` contributes only the **footprint** (and 3D model); its symbol is KiCad standard
  (`Switch:SW_Push`). `SW6` uses a KiCad-standard MJTP1243 footprint. `L1` uses the KiCad-standard footprint
  `Inductor_SMD:L_APV_ANR5040` (and its standard 3D model), so no third-party inductor files are shipped.
- Only files the design references are vendored, except Ultra Librarian's three `U10` footprints (see below). The `SRN3010C-100M` footprint, the TSD05/TPD4E1U06/FS8205A
  footprints and 3D models, and the legacy KiCad-5 `MJTP1117` files are not included; re-download from the
  vendors above if you need them.
- `J1` (USB-C) and every passive/IC not listed above use **standard KiCad libraries** — no
  third-party terms apply.
- `J7`'s footprint `microSD_dualsource:microSD_PushPush_TFPUSH-MEM2075` is **project-built** in
  this repo (KiCad symbol is standard `Connector:Micro_SD_Card`). Its pad geometry was derived
  from GCT's official MEM2075 `.kicad_mod` and SHOU HAN's TF PUSH manufacturer DXF; the attached
  3D model (`TF-SMD_TF-PUSH.wrl`) is FastEDA-generated (obtained via Protoflow) and carries its
  generator's terms. The footprint is a dual-source land accepting either the SHOU HAN TF PUSH
  (LCSC C393941) or GCT MEM2075-00-140-01-A.
- `U10`'s footprint is `U_DRL0006A_6L_TI-LAND` (Rev 1.03), drawn from the example land pattern in TI's TPS923610 data
  sheet (SNVSCN8B, p. 30), not Ultra Librarian's. It sits in `KiCad/9.0/3rdparty/TPS923610DRLR/KiCADv6/footprints.pretty/`
  next to Ultra Librarian's three footprints (`U_DRL0006A_6L_TEX`, `-TEX-M`, `-TEX-L`), which are kept but unused. The Ultra
  Librarian symbol is still used; the project added the new footprint's name to its `ki_fp_filters` property.
- `MJTP1117_FG` (`Mjtp1117/MJTP1117_FG.kicad_mod`, Rev 1.03) is a variant made for this project: the SamacSys `MJTP1117`
  footprint with pad 3 (the mounting hole beside the GND pad) numbered 1, so the switch's metal cover is tied to GND. `SW1`–`SW5`,
  `SW8` and `SW9` use it (`SW11` too, until Rev 1.04); `SW7` and `SW10` keep the plain `MJTP1117`. It is derived from the SamacSys
  footprint, so treat it under the same terms.
- `Alps_SKRT.pretty` / `Alps_SKRT.3dshapes` (Rev 1.04, `SW11`): the footprint is KiCad's SKRTLAE010 land with its two mounting
  tabs numbered 1 (GND) and the data sheet's no-copper area added; the 3D model `SKRTLAE010_block.step` is a plain block made
  for this project from the part's outline dimensions. ALPS's own STEP model is not shipped.
- `LED_0603_h06.pretty` / `LED_0603_h06.3dshapes` (Rev 1.04, `D2`): KiCad's 0603 LED footprint with a project-made 0.6 mm 3D
  model (KiCad's stock 0603 LED model is 1.1 mm tall, which would misjudge the reset-pin clearance).
- `R_0603_NoPaste.pretty` (Rev 1.04, `R43` `R45` `R58` `R66`): KiCad's 0603 hand-solder resistor footprint with the paste layer
  removed from its two pads, because these unfitted links lie under the steel plate of the larger touch tail.
- `TPS923610DRLR`'s 3D model (`SOT563.STEP`) is the manufacturer's, added separately. The new `U10` footprint uses it too.
