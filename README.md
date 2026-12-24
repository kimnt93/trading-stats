---
kind: page
title: "Period stats"
summary: "A dashboard table of one dataset: each symbol's last close, change, low, high, place in the range and average volume over N bars."
tags: [vth-community, dashboard, table, market]
license: MIT
support_url: https://github.com/kimnt93/trading-stats/issues
changelog:
  "1.0.1": "The code is in src/. It works as before."
  "1.0.0": "The first version: per-symbol stats of one dataset over the last 20, 60 or 250 bars, through host API 1 (market.read)."
---

Period stats is a dashboard page for vth: one table for one dataset on this machine, with a row
per symbol over its last 20, 60 or 250 bars.

## What it shows

- The last close, and the change from the first close of the period to the last, with an arrow
  and a sign, so colour is never the only signal.
- The period's low and high, and a bar that marks where the last close sits between them.
- The average volume of the period.

Pick the dataset and the number of bars at the top. A dataset with no bars shows an empty table;
with no dataset at all, the page says how to download one.

## What it reads and sends

It reads only through the host (host API 1, permission `market.read`): the list of datasets and
their recent bars. Its manifest connects nowhere, so the page's content security policy lets
nothing leave the browser, and nothing leaves the machine. It reaches no host.

## Check it

`make install` once, then `make check`: the checker of the vth community catalog
(EquitySI/vth-community at the commit in `checker.txt`, with the core it pins) runs the core
checker, `python -m vector_trading.extensions.check --type page`, the tests in `tests/` with
`node --test`, and the page in the catalog's offline mock host. CI runs the same with no secret.

`docs/` holds the guides of this kind, and `.agents/skills/page-developer/SKILL.md` the contract
and the checks for an agent.
