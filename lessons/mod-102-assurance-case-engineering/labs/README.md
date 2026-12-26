# Labs for mod-102-assurance-case-engineering (Assurance-Case Engineering for AI Evaluation Evidence)

Guided, hands-on drills on atomic skills from the module's chapters. These labs are shorter than the module's exercises and operate on material the chapters already provide (so the student can concentrate on the discipline being drilled). The exercises in [`../exercises/`](../exercises/) are the applied-at-scale output.

- [`lab-01-translate-a-gsn-snippet-into-cae.md`](lab-01-translate-a-gsn-snippet-into-cae.md) — translate the chapter-`02` `Aurelia-v3.2` GSN snippet into CAE prose node-for-node, with explicit CAE building-block labels on every argument and a fidelity-check table at the bottom. ~45 min.
- [`lab-02-hand-persist-a-slice-as-sacm.md`](lab-02-hand-persist-a-slice-as-sacm.md) — hand-write a four-claim slice of the worked case as SACM 2.2 JSON, then run the three standard chapter-`04` queries (artefact→claims, assumption listing, obligation→evidence) with `jq`. ~60 min.
- [`lab-03-defeater-brainstorm-on-one-leaf.md`](lab-03-defeater-brainstorm-on-one-leaf.md) — walk chapter `05`'s seven defeater categories against the `C1.1.15.a` leaf, produce four defeater rows with flavour / mitigation / residual, and convert un-mitigated residuals into explicit assumption nodes. ~40 min.
