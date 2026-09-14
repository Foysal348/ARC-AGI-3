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


# ARC-AGI-3 — Experiment 2

## Historical Evidence Retrieval for Duck + Qwen3.8

**Status: PLANNED / NOT YET EVALUATED**

**E2** is the first behavior-changing stage of the AVO-inspired, evidence-grounded ARC-AGI-3 agent.

The objective is deliberately focused:

> **Allow the Duck/Qwen3.8 actor to retrieve a small, relevant subset of validated historical evidence before choosing its next action.**

E1 established that raw Duck `*_events.jsonl` streams can serve as a reliable evidence ground truth. E2 builds on that foundation by making selected historical evidence available to the model during inference.

## Hypothesis

Relevant historical interactions may help the agent:

- recognize previously encountered board states or interaction patterns;
- avoid repeating actions that produced no useful state change;
- reuse successful action sequences across related situations;
- reason more consistently about `ACTION6` coordinates;
- reduce unnecessary exploration without restricting valid novel actions.

The experiment does **not** assume that more context is automatically beneficial. Irrelevant retrieval, prompt pollution, additional latency, and stale evidence are explicit risks.

## Controlled Change

The following components should remain unchanged from the E1 parent configuration:

- Qwen3.8-27B-FP8 model and serving configuration;
- Duck actor and environment-action execution path;
- sampling parameters;
- concurrency and scheduler;
- public game list and game ordering;
- runtime limits and diagnostic instrumentation.

The only intended behavioral change is the addition of a bounded historical-evidence retrieval block before model inference.

## Retrieval Design

For each decision point, E2 should:

1. Construct a query from the current game, level, board state, recent actions, and available animation context.
2. Search only validated evidence produced before the current decision.
3. Rank candidate records by relevance.
4. Select a small, token-bounded set of evidence.
5. Provide the selected evidence to Qwen with explicit provenance.
6. Record which evidence influenced each generated action.

Every retrieved record should remain traceable to its source event through:

- source game and level;
- event index and timestamp;
- before/after board hashes;
- action type and structured coordinates;
- reward or level-transition outcome;
- raw evidence hash.

## Leakage Prevention

E2 must not expose:

- future events from the current trajectory;
- terminal outcomes unavailable at decision time;
- private-evaluation information;
- derived labels that reveal a future successful action;
- evidence whose source or ordering cannot be verified.

Any uncertain or malformed evidence should be excluded rather than silently used.

## Evaluation Protocol

E2 should be compared against the unchanged E1 parent configuration using the same evaluation shape.

| Metric                    | E1 Reference | E2 | Delta |
| ------------------------- | -----------: | -: | ----: |
| Public Mean               |         5.26 | —  | —     |
| Median                    |         2.22 | —  | —     |
| Solved Levels             |           26 | —  | —     |
| Actions                   |        1,309 | —  | —     |
| Analyzer Timeout/Failures |           40 | —  | —     |

Because ARC trajectories are stochastic, a single score increase will not be treated as sufficient evidence of improvement. Per-game trajectories, repeated-action behavior, evidence usage, latency, and failure counts must also be examined.

## Required Diagnostics

The E2 run should report:

- retrieval attempts and successful retrievals;
- number of candidates considered;
- selected evidence count and token cost;
- retrieval latency;
- provenance validation failures;
- decisions made without evidence;
- repeated actions and unchanged-board actions;
- analyzer timeout/failure events;
- per-game score and solved-level changes;
- examples where retrieval helped, hurt, or was ignored.

## Acceptance Criteria

E2 will be considered successful only if:

- every retrieved record passes provenance and integrity validation;
- no future-information leakage is detected;
- the action path remains fully auditable;
- retrieval overhead does not materially destabilize the run;
- retrieved evidence is demonstrably relevant in inspected trajectories;
- any performance claim is supported by more than one isolated stochastic gain.

## Risks

- Retrieved evidence may be visually similar but causally irrelevant.
- Extra context may distract the model from the current board.
- Long evidence blocks may reduce effective reasoning capacity.
- Additional processing may increase timeout frequency.
- Successful actions from one game may not transfer safely to another.
- Incorrect ACTION6 serialization may corrupt otherwise useful evidence.

## Results

**Pending.** Populate this section only after the controlled E2 evaluation has completed.

The results section should include aggregate metrics, per-game deltas, evidence-usage statistics, failure analysis, and representative trajectory examples.

## Verdict: **PENDING**

E2 has not yet produced enough evidence for a `KEEP`, `REVISE`, or `REJECT` decision.

The experiment will be judged primarily on whether bounded historical retrieval improves decision quality while preserving provenance, preventing leakage, and keeping runtime behavior stable.
