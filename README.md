# PPS OETC Delivery Simulation — Artome 2026

An interactive delivery planning tool for the Portland Public Schools Teaching Wall deployment program. Built for the OETC / Artome project team to simulate container shipping schedules, production timelines, and the impact of key trigger dates.

---

## What it does

The simulator lets you adjust the key variables in the PPS delivery plan and instantly see how every downstream date shifts — production windows, ship dates, sea transit, and final arrival dates for all 6 containers.

**Two independent trigger chains:**

| Chain | Trigger | Controls |
|---|---|---|
| PO1 | Production start date | C2 and C3 cascade from this date · C1 is fixed in transit |
| PO2 | Prepayment received date | Kicks off supplier lead → startup prep → production → transit for C4, C5, C6 |

---

## Files

| File | Description |
|---|---|
| `pps_oetc_v13_cleaned.html` | **Current version** — use this one |
| `pps_oetc_v12_po1_trigger.html` | Previous version (archived for reference) |

---

## How to use

1. Download `pps_oetc_v13_cleaned.html`
2. Open it in any modern browser (Chrome, Firefox, Safari, Edge)
3. No installation, no internet connection required after opening
4. Adjust sliders — all dates update instantly

---

## Sliders & parameters

### PO1 section
| Slider | Default | Range | What it affects |
|---|---|---|---|
| PO1 production start | 27 Apr 2026 | Today → +60 days | Sets C2 start date; C3 chains immediately after C2 ends |
| Production rate | 35 u/wk | 20–50 u/wk | Days per container = ⌈units ÷ rate × 7⌉ |
| Sea transit | 60 days (9 wks) | 42–84 days (6–12 wks) | Applied to all 6 containers |

### PO2 section
| Slider | Default | Range | What it affects |
|---|---|---|---|
| PO2 prepayment received | 14 Apr 2026 (today) | Today → +60 days | Master trigger — entire C4/C5/C6 chain starts here |
| Supplier lead time | 42 days (6 wks) | 14–84 days | One-time wait after prepayment before C4 prep begins |
| Startup prep per container | 2 weeks (14 days) | 1–6 wks | Applied to each of C4, C5, C6 before their production |

### Lock buttons
Every slider has a 🔒 lock button. Click it to freeze that value — prevents accidental changes while exploring other parameters.

---

## Container unit breakdown

Both purchase orders are fixed at **391 units** each (782 total).

| Container | PO | Units | Notes |
|---|---|---|---|
| C1 | PO1 | 135 | Fixed — already in transit |
| C2 | PO1 | 128 | Starts on PO1 production start date |
| C3 | PO1 | 128 | Chains from C2 end |
| C4 | PO2 | 131 | Chains from prepayment → supplier lead → prep |
| C5 | PO2 | 130 | Chains from C4 production end |
| C6 | PO2 | 130 | Chains from C5 production end |

---

## PO2 chain logic

```
Prepayment received
       ↓
  Supplier lead (42 days, one-time, C4 only)
       ↓
  Startup prep (14 days, each container)
       ↓
  Production (~27 days at 35 u/wk)
       ↓
  Ship
       ↓
  Sea transit (60 days)
       ↓
  Arrival
```

C5 and C6 skip the supplier lead — their prep window starts the same day the previous container's production ends. No gaps in the chain.

---

## Deadline

All containers must arrive by **30 November 2026**. The simulator flags any container arriving after this date in red and shows the number of days late.

---

## Tabs

| Tab | Shows |
|---|---|
| Timeline | Gantt chart with all 6 containers, trigger lines, summer break, and deadline marker |
| Cash flow | Monthly unit flow bar chart + cumulative units vs 782 total |
| Schedule | Full date table with week numbers for every milestone |

---

## Project context

- **Program:** Portland Public Schools Technology Bond 2020 — Teaching Wall deployment
- **Product:** Artome Teaching Wall units
- **Reseller:** OETC (Oregon Education Technology Consortium)
- **Total units:** 782 (PO1: 391 + PO2: 391)
- **Containers:** 6 (C1–C3 = PO1, C4–C6 = PO2)
- **Deadline:** 30 November 2026
- **Warehouse:** Rose City facility, Portland OR — arranged by OETC/Artome at zero cost to PPS

---

## Browser compatibility

Works in all modern browsers. No frameworks, no build step, no dependencies except Chart.js (loaded from CDN — requires internet for first load, then cached).

---

*Prepared by Artome · April 2026*
