---
order: 2
who: Each contributor
title: Computes a bounded update.
sources:
  - { repo: fzkml, path: docs/PROTECTED-AGGREGATION.md }
---
Inputs are bounded integers in [−32, 32] at fixed-point scale 16 with round-to-nearest-even. The update is one exact arithmetic step, and the full state is constrained to a stated range. Bounding defines an arithmetic domain; it says nothing about whether the data is true.
