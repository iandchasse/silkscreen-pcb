# docs

What is in this folder, in the order a reader is likely to want it. Nothing here is needed to order a board: the ordering
steps are in the [root README](../README.md). To understand or change the design, start with [HARDWARE.md](HARDWARE.md).

## Reference

| File | What it is |
|---|---|
| [HARDWARE.md](HARDWARE.md) | The hardware reference: every block of the schematic, why each part is there and what its value was chosen for, the GPIO and connector maps, and the design conventions. |
| [CHANGELOG.md](CHANGELOG.md) | What changed from one board revision to the next, Rev 1.0 to Rev 1.04. |
| [silkscreen_pcb_schematic.pdf](silkscreen_pcb_schematic.pdf) | The schematic, on one A2 sheet. |
| [silkscreen_pcb_layout.pdf](silkscreen_pcb_layout.pdf) | The board, two pages: the front, then the back as you see it. |
| [mechanical/silkscreen_pcb.step](mechanical/silkscreen_pcb.step) | The board as a STEP model, for case design. |
| [images/](images/) | The renders, the full schematic sheet and the schematic block crops that the other documents use. |

## Failures and the next revision

| File | What it is |
|---|---|
| [BOARD_FAILURES.md](BOARD_FAILURES.md) | Failures reported from the field: the owner's account, photos ([board-failures/](board-failures/)), measurements, and what they mean for the design. |
| [NEXT_REVISION.md](NEXT_REVISION.md) | The changes decided because of them, as a checklist. |
| [LED_ALT.md](LED_ALT.md) | A study of an alternate front-light driver for `U10`. Nothing in it is on the board. |

## History

Dated review logs and studies from the design work. Each one is a snapshot: it describes the board as it stood on its
date. Later changes are in [CHANGELOG.md](CHANGELOG.md) and the documents above, which win where they disagree. None of
this is needed to build or order a board.

| Folder or file | Date | What it holds |
|---|---|---|
| [audit-2026-09-16/](audit-2026-09-16/) | 2026-09-16 | The data behind [DESIGN_REVIEW.md](../DESIGN_REVIEW.md), the first full design review: board and netlist extracts, DRC and ERC runs, component review sheets, figures. |
| [audit-2026-09-18/](audit-2026-09-18/) | 2026-09-18 | A pre-order audit, then a second full review after the `L1`, `R14`, `C9` and `Q1` changes. |
| [final-review-2026-09-19/](final-review-2026-09-19/) | 2026-09-19 | A block-by-block review before the Rev 1.0 order, with the author's responses. |
| [audit-2026-09-30/](audit-2026-09-30/) | 2026-09-30 | An audit of Rev 1.0 as ordered and of Rev 1.01, with the bench bring-up checklist for Rev 1.0. |
| [audit-2026-10-15/](audit-2026-10-15/) | 2026-10-15 | A Rev 1.01 audit and the studies that came out of it: charge enable (SCH-2), USB-C connector options, EMI/EMC, certification and test plan. |
| [audit-2026-10-29/](audit-2026-10-29/) | 2026-10-29 | Studies after the first field failure (the front-light boost): electronic fuse, current limiter, PTC placement, protection follow-up, durability. |
| [audit-2026-11-03/](audit-2026-11-03/) | 2026-11-03 | Audits of the Rev 1.03 working copy: traces (durability and EMI/EMC), bench theory, certification review. |
| [independent-review-2026-11-03/](independent-review-2026-11-03/) | 2026-11-03 | An independent engineering review of Rev 1.03, and the triage of its findings. |
| [audit-2026-11-07/](audit-2026-11-07/) | 2026-11-07 | An audit of the BQ21040 charger block: the main report and four sub-reports. |
| [audit-2026-11-12/](audit-2026-11-12/) | 2026-11-12 | A BOM audit and a diode orientation check. |
| [REV_1_03_STATUS.md](REV_1_03_STATUS.md) | 2026-11-03 on | The log of the Rev 1.03 work: what changed, where it differs from NEXT_REVISION.md, and how it was checked. |

## Elsewhere in the repository

| File | What it is |
|---|---|
| [../README.md](../README.md) | How to order an assembled board, step by step, and how to choose a configuration. |
| [../DESIGN_REVIEW.md](../DESIGN_REVIEW.md) | The first full design review and its action list. |
| [../fabrication/BOM.md](../fabrication/BOM.md) | The sourcing reference: the JLC build and the hand-build list, with prices and the reason for each swap. |
| [../fabrication/README.md](../fabrication/README.md) | How the fabrication files are made and regenerated. |
| [../fabrication/NEXTPCB_REV0_NOTES.md](../fabrication/NEXTPCB_REV0_NOTES.md) | What happened when the board was uploaded to NextPCB's Rev0 assembly flow in September 2026. |
