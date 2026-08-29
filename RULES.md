# corpus-ontology — RULES

**Status:** Draft 1 — constitution for the project. Every rule below is a BLOCKING gate, not guidance.
**What this is:** the general machine that turns any large structured text corpus (PDF/EPUB/HTML) into an ultra-detailed semantic knowledge base: multi-resolution contextual embeddings in LanceDB + a concept graph in FalkorDB + hybrid retrieval with reranking, built as idempotent, resumable LangGraphs.
**Anchor corpus (N=1):** the Philokalia. **Generalisation corpora (N≥2):** Evergetinos and/or St. Isaac's Ascetical Homilies — must ingest with ZERO code changes.
**Sibling pattern:** mirrors `incose-ontology` (LanceDB chunks+concepts, FalkorDB noun-layer, reranker, hybrid retrieval). Reuse its patterns; do not fork its INCOSE-specific logic.

---

## 1. Hard rules (blocking gates)

**R1 — LangGraph-first.** Every pipeline stage (extract, chunk, contextualize, embed, index, concept-extract, evaluate) is a node in a checkpointed LangGraph with typed state. No ad-hoc scripts except read-only inspection. Stages are real generate→evaluate→refine loops where quality matters (contextualization, concept extraction), not linear passes.

**R2 — Idempotent, resumable, convergent.** Every persisted artifact has a stable content-derived ID (`chunk_id = sha256(corpus_id|work_id|section_ref|normalized_text)`). All writes are MERGE/upsert semantics. Re-running any stage on unchanged input produces a zero-diff. A crash at any point resumes from the checkpoint without duplicate or orphan rows. **Proof required:** the evaluation phase includes a full re-run diff test.

**R3 — General machine, no overfitting.** No corpus-specific literals in `src/`. `grep -ri philokalia src/` returning a code hit (not a comment/test fixture) is a build failure. Everything corpus-specific — structure map (volume→author→work→section/century), technical vocabulary seed list, edition metadata, chunking boundaries — lives in `corpora/<corpus_id>/corpus.yaml` + data files. The machine reads the config; the config never reads the machine.

**R4 — Grounded, never invent.** Every derived artifact (context preamble, summary, concept node, graph edge) carries provenance: the `chunk_id`s that support it. Concept extraction and summaries pass a faithfulness gate (claim-by-claim support check against source chunks, same pattern as the homework grounding layer). Ungrounded output is quarantined to `rejects/`, never committed. If the LLM lacks knowledge, the answer is a recorded failure, not a fabrication.

**R5 — No simulations.** Real PDFs, real embeddings on the 4090, real LanceDB/FalkorDB writes. Never mock a stage and present it as progress. If vLLM or the embedder is down, the honest state is "blocked", written to STATE.md.

**R6 — Multi-corpus scale by construction.** Every table and graph is partitioned by `corpus_id`. Design target: ≥10k chunks per corpus, ≥10 corpora in the same stores, no per-corpus schema drift. One LanceDB table (`corpus_chunks`), one FalkorDB graph per corpus (`corpus_<id>`).

**R7 — Fail closed on uncertainty.** Extraction pages with OCR confidence below threshold, chunks missing required metadata (author/work/section), embedding-dimension mismatches, structure-map gaps → the item goes to quarantine with a reason, the run continues, and the exit report counts quarantined items. Silent drops and silent best-guesses are both violations (see R4).

**R8 — Ops & GPU safety.** One heavy GPU job at a time. Before launching any embedding/vLLM job: verify no prior instance (pidfile + `nvidia-smi` + log tail) — never double-launch. Long jobs run under `flock` with on-disk logs in `logs/`. Each stage declares its VRAM budget in the design doc before it runs. The 4090 cannot host qwen3-30b and Qwen3-Embedding-8B simultaneously at full context — stages that need both are sequenced (contextualize-all, then swap, then embed-all), never interleaved.

**R9 — Security & privacy.** Nothing leaves the box: embeddings, LLM calls (local vLLM), and stores are all local. No corpus text is sent to external APIs.

**R10 — Copyright.** The Faber/Palmer-Sherrard-Ware English Philokalia is under copyright. Local personal indexing is fine. HARD LINE: no user-facing product, shared artifact, or published output may reproduce copyrighted translation text beyond short cited quotations. Anything public uses public-domain sources or paraphrase-with-citation. `corpus.yaml` carries a `license:` field; retrieval APIs refuse verbatim bulk export when `license != public-domain`.

---

## 2. Phase gates

Phases run in order. Each phase ends with: exit criteria checked, STATE.md updated, context cleared — the next phase re-grounds from disk only (files are truth, chat is scratch). No phase starts until its predecessor's exit criteria are ticked in STATE.md.

| # | Phase | Exit criteria (checkable) |
|---|-------|---------------------------|
| 0 | **Requirements** | Acceptance queries locked in `docs/acceptance_queries.yaml` (≥10, all 4 classes); source PDF on disk with sha256 recorded; edition + license recorded in corpus.yaml. |
| 1 | **Engineering design** | `docs/engineering/pipeline_design.md` at code-level depth (schemas, node signatures, prompts, thresholds, VRAM budgets) BEFORE any code generation. Undercooked plans → hallucination; the design doc is the anti-hallucination gate. |
| 2 | **Extraction** | Structured parse on disk (`corpora/<id>/parsed/`); 100% of pages accounted for (parsed or quarantined with reason); structure map covers ≥95% of text mass; spot-check sample (20 random sections) verified against the PDF. |
| 3 | **Chunk + contextualize** | Chunks respect native boundaries (centuries/numbered texts — never split one; short ones may coalesce within a single work). Every chunk has author/work/section_ref + LLM context preamble. Faithfulness gate pass-rate ≥98%; failures quarantined. |
| 4 | **Embed + index** | All chunks embedded at all levels (text/section/work/author) in LanceDB; FTS index built; row count reconciles with chunk count + quarantine count exactly. |
| 5 | **Concept graph** | FalkorDB graph populated (Author/Work/Section/Concept/Passage; TEACHES/REMEDY_FOR/CITES/PART_OF/MENTIONS). Every Concept node and edge carries `evidence_chunk_ids`. Orphan-node count = 0. |
| 6 | **Retrieval** | Hybrid (vector+BM25) → rerank → parent-expansion pipeline live; agentic layer (query decomposition + self-grade + bounded retry) live behind a router; every result returns citation metadata (author, work, section ref); refusal path works when top score < threshold. |
| 7 | **Evaluation** | All acceptance queries pass with correct citations (graded rubric in the design doc); idempotency re-run diff = zero; quarantine report reviewed. |
| 8 | **Generalisation (N=2)** | Second corpus ingested end-to-end by writing ONLY a new `corpus.yaml` + structure data. Any code change required = R3 violation → fix the machine, restart phase 8. |

---

## 3. Data contracts

**LanceDB `corpus_chunks`** (one table, all corpora):
`corpus_id, chunk_id (pk), level ∈ {text, section, work, author}, author, work, section_ref, text, context_preamble, embed_input (= preamble + text), vector float32[4096], license, page_span, created_run_id`.
Embedder: **Qwen3-Embedding-8B, 4096-dim** (same as hivemind — one embedding space across the box). Documents embedded without instruction; queries embedded with the model's query instruction prefix. FTS index on `text` (exact technical-term match: *nepsis*, *logismoi*, …).

**FalkorDB `corpus_<id>`**:
Nodes `Author {name, dates, tradition}`, `Work {title, author, genre}`, `Section {ref}`, `Concept {name, gloss, aliases[]}`, `Passage {chunk_id}`.
Edges `PART_OF`, `TEACHES {evidence_chunk_ids[]}`, `REMEDY_FOR {evidence_chunk_ids[]}`, `CITES {evidence_chunk_ids[]}`, `MENTIONS {count}`.
Any edge without evidence_chunk_ids fails ingestion (R4).

**Retrieval contract:** query → hybrid top-50 → reranker → top-8 `{text, author, work, section_ref, score, chunk_id}`. Below-threshold → structured refusal, never a padded answer.
**Small-to-big:** match on `text`-level chunks (precision), then expand each hit to its parent section for the LLM's context (coherence). The parent expansion is part of the contract, not an option.
**Agentic query layer (phase 6b):** complex queries are decomposed into atomic sub-queries (LangGraph loop: decompose → retrieve per sub-query → merge/dedup → rerank → self-grade). A CRAG-style relevance self-grade gates the context: below-grade → one bounded reformulate-and-retry, then refusal. Single-pass retrieval is the fallback for simple locate queries, chosen by a router node, not by config.

---

## 4. Acceptance query classes (phase 0 must fill all four)

1. **Locate** — "find the passage where Hesychios compares watchfulness to a spider." Tests chunk-level precision.
2. **Thematic** — "what do the Fathers say about despondency (acedia)?" Tests section/work-level recall + dedup across authors.
3. **Comparative/diachronic** — "trace the teaching on the Jesus Prayer from Diadochos to Palamas." Tests the graph layer; unanswerable by vectors alone.
4. **Conceptual** — "which passions does almsgiving remedy, per which authors?" Tests REMEDY_FOR/TEACHES edges with citations.

Draft queries live in `docs/acceptance_queries.yaml` marked `status: draft` until Travis confirms; phase 7 grades only `status: locked` queries.

---

## 5. Definition of done

1. All locked acceptance queries pass with correct, cited answers (phase 7).
2. N=2 corpus ingested with zero code changes (phase 8).
3. Idempotency proven by re-run zero-diff.
4. Quarantine ledger reviewed — nothing silently dropped.
5. STATE.md shows every phase's exit criteria ticked with dates.

---

*Related memory anchors: [[feedback-architecture-is-hard-requirement]], [[feedback-build-the-machine-not-artifact]], [[feedback-no-simulations]], [[feedback-ground-or-research-never-invent]], [[feedback-phase-gated-context]], [[feedback-engineering-plan-depth]], [[feedback-no-double-launch-heavy-jobs]], [[project-incose-ontology-purpose]].*
