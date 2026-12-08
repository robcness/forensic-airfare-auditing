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

Default example: 500 tickets per year, 35% affected, CAD 75 average markup, 3 years. Annual exposure: CAD 13,125; cumulative exposure: CAD 39,375.

The calculator is a scenario model, not a transaction audit or determination of recoverable damages.

## GitHub Pages

Deploy from the main branch, / (root), under Settings → Pages.

## Layout versions

- Current: compact native SVG Comet Dial, adapted from the supplied React Bits CometDial design (no React or Motion runtime required). Percentage adjustments use 1-point increments.
- [Original layout (v1)](https://github.com/robcness/forensic-airfare-auditing/tree/v1-original-layout): preserved branch containing the original slider-based application.
