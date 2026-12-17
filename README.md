# Apex Retail Pick Module: picker handheld prototype

A clickable prototype of the picker handheld for the Apex Retail Pick Module case study. It runs in any browser as a single page (`index.html`).

**Live prototype:** https://mahikaarya18-droid.github.io/Pick-App-Prototype/

## How to use it

- Pick a scenario on the start screen. The badge you scan sets the role, so a picker badge and a runner badge open different screens.
- Press the trigger button (or Space) for each scan.
- The log beside the device shows what the WMS and the AI agents do behind every scan.

## Scenarios

| Scenario | What it shows |
|---|---|
| Core pick flow | Badge sign-in, one cart scan that assigns every tote, location, unit and order-tote scans, the bin-empty check, the trip map, and a one-scan drop at Pack. |
| Mezzanine cart | The picker starts and ends at the upstairs lift lane, and a runner takes the full cart to Pack. |
| Runner | The runner collects a full cart, drops it at Pack and sends an empty cart up through a lift lane. |
| Short pick | The bin is empty, a count is created, and the line moves to the next-oldest bin on the same route. |
| Wrong item and wrong PO | A wrong product is blocked, a newer PO is accepted as a FIFO miss, and a held PO is blocked. |
| Quality hold mid-pick | A hold lands after units are in a tote, and the handheld interrupts with a removal task and a replacement stop. |
| Aged stock | The screen points to the aged colour dot, and the optional camera finder rings the aged units in a bin photo. |

Products, POs and orders are sample data.
