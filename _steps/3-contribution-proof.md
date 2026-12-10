---
order: 3
who: Each contributor
title: Attaches a contribution proof.
sources:
  - { repo: fzkml, path: crates/fzkml-core/src/proof.rs }
  - { repo: fzkml, path: docs/PRIVATE-TRANSITION.md }
---
A Groth16 proof over BN254 shows that the contribution is an allowed transition for this round's context: its profile, relation, key epoch, model and parent. The setup is local and operator-run; whoever ran it could forge proofs.
