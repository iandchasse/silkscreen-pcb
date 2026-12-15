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

| File | What it is |
|---|---|
| [records/](records/) | Dated audits, reviews and studies from the design work, one folder each; [records/README.md](records/README.md) lists them. None of it is needed to build or order a board. |
| [REV_1_03_STATUS.md](REV_1_03_STATUS.md) | The log of the Rev 1.03 work: what changed, where it differs from NEXT_REVISION.md, and how it was checked. |

## Elsewhere in the repository

| File | What it is |
|---|---|
| [../README.md](../README.md) | How to order an assembled board, step by step, and how to choose a configuration. |
| [../DESIGN_REVIEW.md](../DESIGN_REVIEW.md) | The first full design review and its action list. |
| [../fabrication/BOM.md](../fabrication/BOM.md) | The sourcing reference: the JLC build and the hand-build list, with prices and the reason for each swap. |
| [../fabrication/README.md](../fabrication/README.md) | How the fabrication files are made and regenerated. |
| [../fabrication/NEXTPCB_REV0_NOTES.md](../fabrication/NEXTPCB_REV0_NOTES.md) | What happened when the board was uploaded to NextPCB's Rev0 assembly flow in September 2026. |
