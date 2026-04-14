# Changelog

All notable changes to the PPS OETC Delivery Simulation are recorded here.

---

## v13 — April 2026 (current)
**File:** `pps_oetc_v13_cleaned.html`

### Changed
- Removed unit price slider and full contract value — out of scope for this tool
- Fixed PO unit totals: PO1 = 391 units, PO2 = 391 units (containers do not need to be fully stacked)
- Sea transit range updated to 6–12 weeks (42–84 days), default set to **60 days (9 wks)**
- Week numbers now shown in brackets on all dates throughout the tool — Gantt tooltips, stat cards, schedule table, chain flow bar
- Cash flow tab now shows unit volumes instead of dollar amounts

---

## v12 — April 2026
**File:** `pps_oetc_v12_po1_trigger.html`

### Added
- **PO1 production start trigger** — new slider that sets the C2 start date; C3 chains immediately after C2. C1 remains fixed in transit.
- PO1 trigger green line visible across all PO1 Gantt rows
- PO2 prepayment trigger green line visible across all PO2 Gantt rows
- Removed Excel cross-check panel (no longer needed)

---

## v11 — April 2026

### Changed
- **Prepayment date is now the master trigger** for all PO2 dates — moving it cascades every downstream date with zero lag
- New "PO2 prepayment received" slider (green card) replaces the old prepayment lead slider
- Chain flow bar shows live dates at each end

---

## v10 — April 2026

### Added
- **Supplier lead time** slider (blue card) — one-time 6-week wait starting on prepayment date, C4 only
- Supplier lead band (blue dashed) visible on C4 Gantt row
- Excel cross-check panel verifying dates against spreadsheet calculations

### Fixed
- Corrected chain logic: C5 and C6 no longer inherit the supplier lead — they chain directly from the previous container's production end

---

## v9 — April 2026

### Fixed
- **Removed idle gaps between prep and production** — containers now flow back-to-back with no waiting. Prepay diamond is informational only and no longer gates the schedule.
- Prep window now anchored to production start (not prepay due date), eliminating the visual gap

---

## v8 — April 2026

### Fixed
- Prep window correctly positioned flush against production bar (was floating to prepay due date, creating a large visual gap)

---

## v7 — April 2026

### Changed
- Prepayment lead slider default raised to 90 days, range 60–120 days
- Removed cycle breakdown bar (per feedback)

---

## v6 — April 2026

### Added
- Lock toggles on all sliders — click to freeze a value against accidental changes
- Locked/unlocked padlock icon state per slider

---

## v5 — April 2026

### Added
- Slider range adjustments per project spec:
  - Production rate: 20–50 units/week
  - Container size: 110–135 units
  - Sea transit: 4–10 weeks (in days)
  - Prepayment lead: 30–75 days
  - Startup prep: 2–6 weeks

---

## v4 — April 2026

### Changed
- Each slider now has its own card with large readable value display
- No more overlapping labels and controls

---

## v3 — April 2026

### Added
- Production rate converted to units/week (from days/container)
- Sea transit shown in days with week equivalent in brackets
- Startup prep window enforced: after PO2 prepayment, production cannot start until prep completes
- Schedule cascades automatically if prep window pushes containers forward

---

## v2 — April 2026

### Added
- Cash flow tab with monthly inflow bar chart and cumulative line chart
- Payment event register table

---

## v1 — April 2026

### Initial release
- 6-container Gantt chart
- PO2 prepayment lead and unit price sliders
- Delivery schedule table with week numbers
- Summer break band, deadline marker, today marker
