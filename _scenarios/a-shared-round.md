---
order: 1
letter: A
title: Several laboratories check one shared round without exchanging their inputs.
assumptions:
  - "Each laboratory operates its own contributor role; three distinct operators run the recipients, and none of them operates a contributor or the coordinator."
  - "All parties agree beforehand, outside the tool, on which anchors carry authority."
  - "A single trusted round authority is acceptable to every party."
  - "The bounded arithmetic of the profile is adequate for the model in question."
questions:
  - "Who ran the proof setup, and why would each party accept that?"
  - "How does the reviewer obtain the anchors other than from the operator being reviewed?"
  - "What does an accepted receipt let the reviewer say publicly, and what must they decline to say?"
  - "Which revision of the verifier did each party build, and from which source?"
---
**Suppose three research laboratories** each contribute a bounded update to a small shared model, and a fourth party, a reviewer none of them employs, is asked whether the published result is the one the round produced. In the pilot-a1 shape, the reviewer would receive a round receipt and a set of trust anchors, and would run the verifier in a separate process.
