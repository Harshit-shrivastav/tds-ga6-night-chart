# TDS GA6 - The chart without a CSV

Submission for the GA6 question "The chart without a CSV" in Tools in Data Science (IITM BS,
Sep 2026 term). The question opens an interactive chart for a short window and asks for the exact
revenue of every date code on it, published as `report.json` in a public repository.

## What is in this repository

- `report.json` - the answer. `assignment` is the ID printed on the chart; `values` maps every
  date code on the chart (D01, D02, ...) to a whole-dollar integer.
- `extract.txt` - how each value was read, as reproducible steps.

## How the numbers were obtained

The figures exist only inside the interactive chart, so each one was read from the chart in a
browser session and then confirmed a second way: the value the chart shows for a point was
checked against the same point in the chart's own series data, so no number rests on reading a
pixel off a line. Axis ticks were used as a check on magnitude, never as the source of a value.

## What was submitted

The answer box on the exam page holds the permalink to `report.json` at this commit, not a link
to the branch.
