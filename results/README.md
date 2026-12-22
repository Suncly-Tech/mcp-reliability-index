# Results

One folder per release, each with:
- `servers.csv`: every candidate server, with its measures and ranks, or the reason it was excluded
- `summary.json`: the Registry snapshot time, the median, lowest and highest value of each measure, and the shares over all tools and all parameters combined
- `raw/`: the `initialize` and `tools/list` results each included server returned (from the second of its two identical readings), so anyone can recompute every number

## Release 2
Release 2 is published in batches (METHOD.md, changelog of 2026-12-21), one folder per batch under `release-2/`, named by its publication date. Each holds:
- `servers.csv`: every server of the batch, with its measures (M1, M2, M4, M5), its status, and how its owner's preview and any terms agreement were handled
- `tools.csv`: every listed tool, with its verdict (pass, fail or inconclusive), the failure type of a fail, the SHA-256 of each run's answer, and why a tool was not tested
- `overturned.csv`: every fail Suncly found that the person who checked it did not confirm, and what it was set to
- `recheck.csv`: the random 10% a second person re-checked, and whether they agreed
- `summary.json`: the batches, the rules, the counts and the median, lowest and highest value of each measure
- `raw/`: each server's `initialize` (or `server/discover`) answer and every `tools/list` page, so anyone can recompute M4 and M5

M3 (context cost) is not computed yet; `raw/` holds the tool lists it is counted from.
