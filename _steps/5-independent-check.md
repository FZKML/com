---
order: 5
who: Independent reviewer
title: Checks the receipt in a separate process.
sources:
  - { repo: fzkml, path: crates/fzkml-core/src/bin/fzkml-verify.rs }
---
With the receipt and the supplied anchors, `fzkml-verify receipt` re-checks every signature, proof and binding, and answers accepted or rejected with a registry code. It is a separate process, not a second implementation.
