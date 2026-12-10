---
order: 2
letter: B
title: A consortium keeps a reviewable record across consecutive rounds.
assumptions:
  - "The authority's history is trusted not to fork or roll back; the chain check cannot detect that."
  - "Receipts and anchors are retained and handed over; there is no approved retrieval location today."
  - "Inputs remain within the profile's bounded range in every round."
  - "Readers accept that prover and verifier share one implementation."
questions:
  - "Who keeps the receipts, for how long, and who may read them?"
  - "What happens to the record when a key is rotated or an operator leaves?"
  - "Is a second, independent verifier implementation required before the record is relied upon?"
  - "What evidence, beyond a receipt, would show that inputs were truthful?"
---
**Suppose a consortium** runs a round each period and wants a later reader to confirm that each release follows from the one before it. In the pilot-a1 shape, the chain check takes two consecutive receipts and confirms that the second round's parent is the first round's released result and that the authority's key rotations are continuous.
