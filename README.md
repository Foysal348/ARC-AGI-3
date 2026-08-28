# ARC-AGI-3 — Experiment 1
## Passive Evidence Layer for Duck + Qwen3.8

**E1** is the first controlled step toward an **AVO-inspired, evidence-grounded ARC-AGI-3 agent**.

The objective was intentionally narrow: **build a reliable evidence substrate without changing the behavior of the original Duck agent**.

The Qwen3.8-27B-FP8 model, Duck prompts, sampling, concurrency, game ordering, scheduler, and environment-action path were kept unchanged. E1 only reuses Duck's existing `*_events.jsonl` streams and adds passive validation, hashing, indexing, provenance tracking, and diagnostics.

### Results

| Metric | E0 Base | E1 |
|---|---:|---:|
| Public Mean | 3.79 | **5.26** |
| Median | 2.22 | **2.22** |
| Solved Levels | 25 | **26** |
| Actions | 1,697 | **1,309** |

**Evidence validation passed:** all **25/25 games** were captured, with **2,295 events** and **1,309 action records**. Benchmark actions matched the evidence log exactly (**1,309/1,309**), as did solved-level events (**26/26**). No corrupted JSON, invalid boards, missing required action fields, evidence hash mismatches, or `board_changed` inconsistencies were found.

> **Important:** the score increase is **not evidence of an AVO reasoning improvement**. E1 is passive and never exposes historical evidence to Qwen. The difference is consistent with stochastic trajectory variation, including a large gain on `ft09`. The real E1 success is that the evidence infrastructure worked **without changing Duck's decision-making behavior**.

### Important Discovery

`benchmark.json` does **not reliably preserve ACTION6 coordinates**, while Duck's raw event stream does.

In this run, **520 / 1,309 actions (~39.7%) were ACTION6**. Using benchmark history alone would therefore discard a major part of the agent's interaction history.

This confirms an important design decision for future AVO stages:

> **Raw Duck event streams are the evidence ground truth. Derived benchmark history is not.**

### Issues Found

- Notebook metadata still contained an older E1 version identifier.
- The current PASS/WARN validator is slightly too permissive and should mark any structural inconsistency as `WARN`.
- Future evidence records should include structured ACTION6 coordinates, before/after hashes, rewards, batch/animation metadata, and terminal run records.
- Existing summary metrics undercount total generated tokens relative to solver-level accounting.
- **40 analyzer timeout/failure events** were observed. This is a baseline Duck/Qwen issue, not caused by E1, but it is important because future AVO stages should avoid unnecessary additional LLM calls.

## Verdict: **PASS / KEEP**

E1 successfully established a **passive, integrity-checked, low-overhead evidence layer** while preserving the original Duck/Qwen3.8 actor.

This provides the foundation for **E2 — Historical Evidence Retrieval**, the first stage where stored evidence will be allowed to influence Qwen's reasoning.
