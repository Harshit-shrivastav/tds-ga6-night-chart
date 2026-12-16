# TDS GA6 - The chart without a CSV

Submission for the GA6 question "The chart without a CSV" in Tools in Data Science (IITM BS,
Sep 2026 term). The question opens an interactive chart for a short window and asks for the exact
revenue of every date code on it, published as `report.json` in a public repository.

## What is in this repository

- `report.json` - the answer. `assignment` is the ID printed on the chart; `values` maps every
  date code on the chart (D01, D02, ...) to a whole-dollar integer.
- `extract.txt` - how each value was read, as reproducible steps.

## How the numbers were obtained

The chart prints a point's exact revenue as a small image of digits instead of as text, so every
figure was decoded from those images, never estimated from the plotted line or the axis ticks.
The twelve per-point images were read from the page's own series data, split into individual
glyphs, and the ten distinct glyph shapes were each identified once; that mapping decoded all
twelve five-digit values.

Two independent checks agree on all twelve. A separate visual read of the enlarged images matched
every value, and each decoded value sorts the same way as the chart's own vertical position for
that point: the two lowest points carry the two smallest values and the peak carries the largest.

## What was submitted

The answer box on the exam page holds the permalink to `report.json` at this commit, not a link
to the branch.
