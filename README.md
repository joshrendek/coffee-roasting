# Coffee roasting

A running experiment log for home roasting on the **Fresh Roast SR540**.

Goal: develop repeatable, minimal-adjustment profiles for the coffees we actually enjoy, especially lower bitterness and good sweetness in drip coffee.

## Logs

- [Roast data](data/roasts.csv): completed and planned batches, settings, weights, crack observations.
- [Tasting data](data/tastings.csv): brew recipe, rest time, flavor, scores.
- [December 31, 2026 — first Guatemala and Chiapas comparisons](notes/2026-12-31.md).

## Coffees

- [Smokin' Beans Guatemala Huehuetenango](https://www.smokinbeans.com/shop/unroasted-green-guatemala-huehuetenango-coffee-beans/) — washed green coffee.
- [Smokin' Beans Mexican Chiapas](https://www.smokinbeans.com/shop/unroasted-green-mexican-coffee-beans/) — green coffee.

## Current experiments

| Coffee | Target | Fan | Power | Timer (min) | Result |
|---|---|---:|---:|---:|---|
| Guatemala | Light | 7 | 9 | 8.0 | 95 g (~15.9% loss*) |
| Guatemala | Medium | 7 | 9 | 8.5 | 94 g (~16.8% loss*) |
| Guatemala | Dark | 7 | 9 | 9.0 | 94 g (~16.8% loss*) |
| Chiapas | Light | 7 | 9 | 7.5 | 94 g (~16.8% loss*) |
| Chiapas | Medium | 7 | 9 | 8.0 | 95 g (~15.9% loss*) |
| Chiapas | Dark | 7 | 9 | 9.0 | 95 g (~15.9% loss*) |

*Assumes 113 g starting weight. Targets are labels for comparison, not guaranteed roast levels. See complete logs for earlier trials and uncertainty.

## Weight-loss benchmarks

For a 113 g green batch, use these approximate comparison targets, based on the [Sweet Maria's home-roasting reference](https://library.sweetmarias.com/how-to-calculate-weight-loss-in-coffee-roasting/):

| Target | Weight loss | Approximate cooled weight |
|---|---:|---:|
| Light | 12–13% | 98–99 g |
| Medium | 14–15% | 96–97 g |
| Dark | 16–17% | 94–95 g |

These are comparison goals, not hard roast-level thresholds. Starting moisture, roaster and bean differences affect weight. The current 94–95 g batches cluster near the darker end of that reference if they all started at 113 g, despite their target labels. Next light trial: aim for a cooled yield around 98–99 g, but only after adequate first-crack development. Do not sacrifice proper development or safe cooling to meet a weight number. Weigh only after cooling.

## How to log a roast

1. Assign a stable ID (e.g. `CHIAPAS-004`) and record bean, reported date and batch weight.
2. Record the fan, heater-power and timer presets; if changed, note all stages in the profile field. Record actual heating duration and first/second crack if observed.
3. Weigh cooled beans, compute `100 × (green_g − roasted_g) / green_g`, rounded to one decimal. If weight is assumed, label it. Leave unknown fields blank.
4. Record photo observations. Only publish appropriately cropped, metadata-free photos when intended for public sharing.
5. Add tastings as separate rows linked by roast ID so multiple evaluations can be compared. Use a stable anonymous taster ID (A, B, etc.) for separate household ratings. Score 1–5 (higher means more of the characteristic, or better for overall); blank = not rated.
6. Change one variable per comparison, keep brew recipe and rest period consistent, and update planned rows with actual results rather than inventing data.

## SR540 operating guardrails

- Use approximately 113 g / 4 oz in the original chamber; do not overfill. Fixed settings are supervised trials, not unattended roasting. Fan and power are levels rather than a target temperature.
- The entire bean bed must circulate. If fan 7 is insufficient, increase to 8 or 9. If movement remains stalled, use RUN/COOL; do not keep heating.
- Light target: cool after first crack becomes established. Medium: after first crack subsides. Dark trial: cool at the onset of second crack; do not wait for heavy smoke or the timer to finish. Listen and watch; timing varies with bean, ambient conditions, and power.
- Run the full cooling cycle before handling, clean chaff after cooling and unplugging, and allow at least 30 minutes between completed roast cycles. Use a grounded outlet, ventilation and a safe countertop (not a hot burner).
- See the [SR540 manual](https://www.roastmasters.com/reference/SR540-Instructions.pdf), [manufacturer tips](https://homeroastingsupplies.com/pages/home-coffee-roasting-tips), and [weight-loss method](https://library.sweetmarias.com/how-to-calculate-weight-loss-in-coffee-roasting/).

## License

[MIT + No Claude (MITNC-1.0)](LICENSE).
