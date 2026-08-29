# corpus-ontology — STATE

**Ledger discipline:** this file is the single source of truth between phases. Context is cleared between phases; every session re-grounds from RULES.md + this file. Update on every phase transition and every blocking event.

---

## Current phase: 0 — Requirements (OPEN)

### Phase 0 exit criteria
- [ ] Source PDF(s) on disk under `corpora/philokalia/source/`, sha256 recorded in corpus.yaml
- [ ] Edition + license recorded (`corpus.yaml: edition, translator, license`)
- [ ] `docs/acceptance_queries.yaml` — ≥10 queries covering all 4 classes, `status: locked` (Travis confirms)

### Open decisions (blocking, fail closed until resolved)
1. **Which edition/PDF?** No source file exists on this box yet (nothing found; do not assume). Candidates: Faber English (copyrighted — local-only per R10), 1782 Greek original (public domain), Dobrotolubiye (public domain, Slavonic/Russian). Travis to supply or approve acquisition.
2. **Acceptance queries** — draft to be written once edition is known (terminology differs per translation), then confirmed by Travis.
3. **N=2 corpus choice** — Evergetinos vs St. Isaac's Ascetical Homilies. Decide by phase 8, not now.

### Infrastructure state (last verified 2026-07-07)
- vLLM qwen3-30b (:8000): **assumed DOWN** (stopped per prior session; verify with `curl :8000/v1/models` before phase 3).
- Qwen3-Embedding-8B: available on box (hivemind uses it); NOT resident — needs GPU slot.
- LanceDB / FalkorDB: running per pac/hivemind projects — verify before phase 4/5.
- GPU: single 4090 — phase 3 (contextualize, needs qwen3-30b) and phase 4 (embed) must run sequenced, not interleaved (R8).

### Done so far
- 2026-07-07: Project created. RULES.md drafted (Draft 1). No code, no data yet.

### Next actions
1. Travis: supply/approve source PDF + edition (open decision 1).
2. Then: write `corpora/philokalia/corpus.yaml` + draft `docs/acceptance_queries.yaml` for confirmation.
3. Then: phase 1 engineering design doc (`docs/engineering/pipeline_design.md`) at code-level depth BEFORE any code.
