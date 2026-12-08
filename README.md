**[Launch the Forensic Airfare Auditing app](https://robcness.github.io/forensic-airfare-auditing/)**

# forensic-airfare-auditing
An interactive model illustrates potential annual exposure to agency fare markups.

## Financial Exposure Calculator

A standalone, browser-based scenario model for potential unexplained airfare markups. All amounts are CAD. No API keys, dependencies, or data collection.

- Interactive ticket volume, affected-ticket percentage and average markup controls.
- One-, two-, three- and five-year lookback periods.
- Annual and cumulative exposure, copy summary, print and reset.

## Version 2.1 — Scenario Comparison & Sensitivity Analysis

- Toggle between Single scenario and Scenario comparison; Base case, annual ticket volume and lookback synchronize both ways.
- Conservative and aggressive assumptions default to −20/+25 percentage points and −/+ CAD 50 markup relative to the Base case, bounded by the valid ranges. Alternative edits update their relative offsets; reset restores the defaults.
- Exposure spread = highest minus lowest cumulative scenario; exposure multiple = aggressive / conservative (N/A when conservative exposure is zero).
- Sensitivity heatmap samples the minimum, conservative, base, aggressive and maximum values on each axis (duplicate samples removed). Each cell gives cumulative exposure in CAD and can be selected to adopt its rate and markup as the Base case. A first selection captures the original four assumptions and alternative offsets; Reset to original Base restores that snapshot even after multiple selections. During exploration the initial grid axes are retained, with the current Base values included.
- Nine solid teal-to-gold bands are anchored to the current Base exposure. Dark navy text has measured contrast of at least 6.86:1 on all nine backgrounds. Gold denotes exposure at or above Base, not confirmed loss. This is a colour-contrast check, not a full accessibility audit.
- The Scenario Comparison ticket control matches the single-scenario slider, including ten-ticket increments, direct entry and accelerated hold buttons.
- All calculations remain local to the browser. Scenario comparison can be printed or saved as PDF.

## Calculation

Annual exposure = annual ticket volume × affected-ticket percentage ÷ 100 × average unexplained markup.

Cumulative exposure = annual exposure × lookback years.

Default example: 500 tickets per year, 35% affected, CAD 75 average markup, 3 years. Annual exposure: CAD 13,125; cumulative exposure: CAD 39,375.

Current production ticket volume: 50–25,000, default 500, slider and button increments of 10, direct entry in individual tickets. The archived Version 2.0 retains its original 500-ticket minimum and default.

The calculator is a scenario model, not a transaction audit or determination of recoverable damages.

## GitHub Pages

Deploy from the main branch, / (root), under Settings → Pages.

## Layout versions

- [Version 2.0.1 — Ticket range refinement](https://github.com/robcness/forensic-airfare-auditing/tree/v2.0.1-ticket-range): preserved pre-scenario dashboard, including the 50-ticket minimum and 500-ticket default.

- [Version 2.0 — Enhanced Interactive Dashboard](https://github.com/robcness/forensic-airfare-auditing/tree/v2.0-enhanced-interactive-dashboard): preserved baseline with a native SVG Comet Dial, harmonized KPI typography, directly editable assumptions, matching slider tracks and active colours, and progressive press-and-hold controls. Ticket volume: 500–25,000 in increments of 10; affected percentage: 0–100 in increments of 1 percentage point; average markup: CAD 5–250 in increments of CAD 5. Direct entry supports individual tickets and whole Canadian dollars.
- [Original layout (v1)](https://github.com/robcness/forensic-airfare-auditing/tree/v1-original-layout): preserved branch containing the original slider-based application.

The `main` branch remains the GitHub Pages deployment source. Version branches are preserved reference snapshots; future enhancements should be made separately.
