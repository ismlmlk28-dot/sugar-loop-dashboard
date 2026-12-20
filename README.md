# Sugarloop Smart Production Dashboard

A daily inventory and production dashboard for Sugarloop, a multi-branch donut business. It replaces guesswork with recorded data.

## The daily loop
1. **Record** opening stock, production, sales, wastage and sell-out times per branch.
2. **Reconcile** expected closing stock against the physical count.
3. **Check yield** by comparing dough planned with usable donuts.
4. **Forecast** from the last six matching weekdays, with sell-out and event adjustments.
5. **Second wave**: finish about 70% in the morning and adjust the remaining 30% in the afternoon from actual sales pace.

## What is in this repo
| Path | What it is |
|---|---|
| `index.html` | Working front-end prototype with sample data. Open it in any browser. |
| `docs/build-prompt.md` | Full prompt for an AI coding assistant to build the real, database-backed version. |

## Run the prototype
Open `index.html` in a browser. No install needed. All figures are sample data, and edits are not saved between visits.

## Roadmap
- **Phase 1:** digital recording (this prototype is the interface).
- **Phase 2:** automatic reconciliation, weekday forecasts and second-wave recommendations.
- **Phase 3:** AI-assisted forecasting once enough reliable data exists.

## Assumptions to confirm
Waste thresholds (10% and 15%), yield target (95%), 65% of sales by 2 pm, trading hours 9 am to 9 pm, and the 25% late-day factor for lost sales are placeholders.
