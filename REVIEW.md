# Review instructions

Failure in this repo means the household pays the cleaner the wrong amount: a visit is lost, counted twice or timed
wrong, confirmed hours vanish after a Home Assistant restart, or the integration fails to set up. That's always
Important.

- A claim about behavior needs a file and a line as evidence.
- If a bug is part of a pattern, say so, so every case gets fixed.
- When `tracker.py`, `logic.py` or stored state changes, check that visits saved by the previous version still load
  and that payday totals stay the same.
- Skip lockfiles, generated code, and anything CI already checks.
- Style and naming are a Nit. Report five of those at most.
