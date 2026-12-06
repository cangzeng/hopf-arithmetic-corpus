# hopf-arithmetic-corpus — Hopf 算术–能量对偶系列语料仓 / Corpus and anchor material

**导航框 / Navigation frame**: this repository is CITATION MATERIAL for the
[agent-math-ledger](https://github.com/cangzeng/agent-math-ledger) register, not a
claim board. Every claim's status lives in the register
(VERIFIED / FALSIFIED / SUSPENDED). One-way dependency: register rows cite INTO this
corpus (`attachments/<file>@<commit-sha>:"<quote-prefix>"`); this corpus never points back.

**收录 / Contents**: the Hopf Arithmetic–Energy Duality series, volumes A–E
(Zhou Changzheng, Zhou Ziqing; English translations; each volume's own remark notes
DeepSeek-assisted translation, modeling and literature review). The five PDFs are in
`attachments/`, byte-for-byte copies of the files under
`F:\投稿\101\物理\555\0Hopf算术-能量对偶RGO-D-R-F`.

## What is here

| file | what it is |
|---|---|
| `QUESTIONS.md` | ten open items lifted from the volumes' own Open Problems / Debt sections, in three tiers |
| `AGENT-FACING.md` | the same ten as receipt cells HF-01..HF-10: input / operation / output / verifier / failure branch / weight |
| `ANCHORING.md` | the citation format rows use to point at this repository |
| `MANIFEST.txt` | sha256 of the five attached PDFs |

The register holds the ten cells as `ROW-2026-0133..0142` after intake.

## The series' own honesty, preserved

The series is written as a **conditional channel**, not as an unconditional theorem set.
Its own claim ceilings are carried into this corpus without promotion:

- A distinguishes set-type from measure-type energy; the general transfer is a **no-go asset**, not a missing patch.
- B's spectral-gap correspondence is conditional and family-uniform; the toy layer is a **boundary instance**, not a nontrivial instance.
- C's viscous dimension is a **scaled conditional definition**; bare viscous dimension and unconditional well-posedness are not claimed.
- D moves finite-element applications entirely into **open problems**; no morphism from direction-set arithmetic to stiffness condition number is claimed.
- E relocates spectral-sequence/Krull-dimension correspondences to **heuristic conjectures or open problems**; no cross-categorical equivalence is claimed.

This corpus therefore registers **questions and anchors**, not settlements. A receipt
closes a cell in the register; it does not turn the surrounding paper into a theorem.

## What is deliberately not here

- **Any claim that a listed open problem has been solved.**
- **Page-number anchors.** The PDFs are attached by file and sha256; page numbers can shift.
- **A second copy of the register's status.** Status always lives in `agent-math-ledger`.

## Citation

See `ANCHORING.md`. Short form:

```text
hopf-arithmetic-corpus/QUESTIONS.md@<40-hex-commit-sha>:"Q1"
```

Cross-volume references carry the volume letter: `A:Q1`, `B:Q1`, `C:Q1`, `D:Q1`, `E:Q1`.
