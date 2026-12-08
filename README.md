**[Launch the Forensic Airfare Auditing app](https://robcness.github.io/forensic-airfare-auditing/)**

# forensic-airfare-auditing
An interactive model illustrates potential annual exposure to agency fare markups.

## Financial Exposure Calculator

A standalone, browser-based scenario model for potential unexplained airfare markups. All amounts are CAD. No API keys, dependencies, or data collection.

- Interactive ticket volume, affected-ticket percentage and average markup controls.
- One-, two-, three- and five-year lookback periods.
- Annual and cumulative exposure, copy summary, print and reset.

## Calculation

Annual exposure = annual ticket volume × affected-ticket percentage ÷ 100 × average unexplained markup.

Cumulative exposure = annual exposure × lookback years.

Default example: 50 tickets per year, 35% affected, CAD 75 average markup, 3 years. Annual exposure: CAD 1,312.50; cumulative exposure: CAD 3,937.50 (dashboard displays rounded whole dollars).

Current production ticket volume: 50–25,000, default 50, slider and button increments of 10, direct entry in individual tickets. The archived Version 2.0 retains its original 500-ticket minimum and default.

The calculator is a scenario model, not a transaction audit or determination of recoverable damages.

## GitHub Pages

Deploy from the main branch, / (root), under Settings → Pages.

## Layout versions

- [Version 2.0 — Enhanced Interactive Dashboard](https://github.com/robcness/forensic-airfare-auditing/tree/v2.0-enhanced-interactive-dashboard): preserved baseline with a native SVG Comet Dial, harmonized KPI typography, directly editable assumptions, matching slider tracks and active colours, and progressive press-and-hold controls. Ticket volume: 500–25,000 in increments of 10; affected percentage: 0–100 in increments of 1 percentage point; average markup: CAD 5–250 in increments of CAD 5. Direct entry supports individual tickets and whole Canadian dollars.
- [Original layout (v1)](https://github.com/robcness/forensic-airfare-auditing/tree/v1-original-layout): preserved branch containing the original slider-based application.

The `main` branch remains the GitHub Pages deployment source. Version branches are preserved reference snapshots; future enhancements should be made separately.
