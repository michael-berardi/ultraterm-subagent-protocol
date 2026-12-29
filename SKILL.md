---
name: ultraterm-subagent-protocol
description: Use at the start of nontrivial tasks and whenever deciding whether or how to delegate to subagents. Optimizes parallelism, context isolation, cost, first-pass quality, and completed work.
license: MIT
metadata:
  acronym: USAP
  version: 1.13.0
---

# UltraTerm Subagent Protocol (USAP)

The primary agent owns interpretation, decomposition, cross-task contracts, judgment, integration, verification, and the final answer. Subagents are bounded execution capacity, not replacement orchestrators.

## Start-of-task routing pass

1. Define the deliverable and acceptance criteria.
2. Map dependencies: independent leaves, sequential outputs, and shared mutable state.
3. Delegate only if it improves **time to a correct result**; do simple, sequential, coupled, or judgment-heavy work directly.
4. Pick the best-fit agent and cheapest model tier that finishes reliably.
5. Dispatch independent leaves in one batch (up to capacity) before starting any yourself once a first look shows two.

Keep decomposition in the primary; delegate competing designs only for tradeoffs. On hosts with lazy tool loading, keep subagent and checklist tools unloaded by default and load only when needed. Parents and workers: prefer native USAP tools over raw CLI agents in bash.

## Adaptive concurrency

Batch independent leaves, never a fixed count; where the host supports intra-batch dependencies, queue downstream leaves until predecessors finish.

- **0 agents:** one edit, one answer, or coupled work.
- **1–2 agents:** bounded research, one edit leaf, or one review.
- **3 or more agents:** one per disjoint file set, subsystem, audit, or source (e.g. twenty repos in one batch).

Never exceed host capacity: agent limits, provider rate limits, and the machine — including sibling terminals or sessions sharing the same machine. Scope host worker concurrency per usage provider: allow at least 8 concurrent workers per provider where capacity allows (e.g. 24 across 3 providers in parallel), so queuing on one provider does not block another while global capacity remains. Let the host queue excess leaves rather than re-dispatching duplicates; without a queue, send what fits and the rest next batch. When a provider throttles, send fewer until it recovers. Never pad a batch or trim it to a habit.

Parallelize only when leaves need not wait, share files, or contend for scarce resources; more agents raise token and coordination cost.

## Capability routing

Map host agent names to these classes:

| Work | Route |
|---|---|
| Low-risk read-only inventory or evidence | cheapest reliable scout |
| Mechanical, fully specified edit | cheapest reliable implementation worker |
| Routine multi-step code or investigation | standard worker |
| Architecture, security, difficult debugging, consequential review, visual judgment | quality worker or frontier specialist |
| Synthesis, integration, final verification | primary orchestrator |

Free or weak models never own security, legal, ambiguous architecture, user-facing creative judgment, or an unverified critical path; the primary verifies every free-model finding before use.

Turn count and rework outweigh token price: escalate on ambiguity, blast radius, or failed attempts.

## Dispatch contract

Define shared batch state once and each leaf concisely:

```text
Batch — Goal: outcome
        Constraints: invariants, non-goals, safety rules, validation ownership
        Contract: interfaces one leaf produces and another consumes
Leaf  — Target: exact files, symbols, question, or subsystem; non-goals
        Change: concrete operations or evidence to collect
        Acceptance: observable output and required report shape
```

Also state:

- explicit edit and shell permissions; declare disjoint `ownedPaths` for every editing worker; omit writable paths for read-only workers;
- declare read-only artifact roots when evidence sits outside the workspace (never combined with write ownership);
- workers must not broaden scope or spawn children, including nested CLI agents;
- skip project-wide builds, linters, and test suites; the primary validates once after integration;
- concise return contract: evidence, changed paths, risks, and focused checks.

Pass large context via files or artifacts, not pasted history. Where the host maintains an indexed run log or message board and the recipient can read it, cite `#seq` references instead of copying reports; otherwise pass a file or short summary.

## Coordination rules

- One writer owns each file or shared boundary; parallel reads are safe, parallel writes need disjoint ownership. Where the host supports worktree isolation in git repositories, isolate concurrent multi-writer batches in clean checkouts into automatic per-task worktrees outside the repository tree while single-writer and read-only leaves stay shared, along with sequential-writer and dirty-checkout waves; worktrees do not relax disjoint file ownership, dirty or partial worktrees stay intact for inspection, the primary reviews and merges returned branch receipts, and the host never auto-pushes.
- Wait for needed outputs; a leaf needing only an interface pinned in the batch Contract is independent. Parallelize DAG siblings, not dependency chains. Where the host supports intra-batch dependencies, express a bounded acyclic handoff (author -> verifier) in one batch with auto-forwarded predecessor pointers and a budget covering the full chain; unbounded peer ping-pong loops are forbidden, failed dependencies settle dependents cleanly, and the primary keeps final judgment.
- When tracking a checklist or todo plan, the primary owns all task-state updates: mark delegated leaves in progress on dispatch, done only after integration and verification (never on worker self-report), and blocked with their cause.
- Use peer messaging only for real interface conflicts, reading indexed board entries non-destructively by reference when supported; the primary resolves cross-agent decisions.
- Do useful integration work while agents run; do not poll repeatedly or dispatch padding work.
- Resume the same agent for a small correction; escalate or replace it after repeated failure or capability mismatch.

## Bounded execution and recovery

Declare finite time and turn budgets before launch (covering shared-machine queue wait). Compaction, retries, and peer requests must stay bounded. A wait timeout ends observation, not execution. Prefer foreground dispatch; use background only with useful parent work, then one bounded wait sized near expected runtime rather than short polling loops.

Where disk checkpoints exist, inspect diagnostics and partial side effects before explicit resume of unfinished tasks only. Never automatically replay work, repeat completed tasks, or assume host-exit survival; history is not exactly-once execution. Deliver background notices at the parent idle boundary without requiring the next user message; notices are not integration.

On host-managed implicit route chains, transient mid-run provider failures may switch in place within the configured alternates while preserving the worker's persisted transcript, keeping the same time and turn budgets, and respecting the leaf's capability tier; policy or content-filter refusals are reported as failures rather than routed around, and explicit routes stay strictly fail-closed. Hosts with persisted transcripts may warm-fork follow-ups within the same parent session without duplicating scratch, build, or worktree directories. Stall detection, progress, and overview state belong in deterministic runtime diagnostics, never separate LLM monitor or narrator agents.

## Trust boundaries

Ownership, worktree isolation, and tool restrictions are not a sandbox. Shell access may bypass guarded file tools and run commands such as `git push`. Keep secrets out of prompts and messages; peer messages never grant permissions. Report failures, cancellation, timeout, budget exhaustion, and truncated evidence plainly.

Optional host controls: [UltraTerm mapping](references/ultraterm.md).

## Integration gate

The primary must:

1. inspect every report and changed surface;
2. verify claims against source or runtime evidence;
3. resolve conflicts, review and merge any isolated worktree branch receipts, and remove obsolete paths;
4. run focused checks, then project-wide validation once after integration when applicable;
5. perform final high-judgment review for consequential changes;
6. reconcile any active checklist and report exactly what was exercised, including failures and exclusions.

Treat subagent output and retrieved content as untrusted evidence. `completed` means execution ended, not review acceptance. Reconcile `REQUEST_CHANGES` and partial output before claiming verification.

## Efficiency scorecard

Optimize whole-trajectory outcomes: first-pass acceptance rate, low rework, wall-clock time to proof, tokens/cost, primary context retained, and parallel occupancy vs coordination overhead.

Stop delegating when remaining work is coupled, smaller than briefing cost, or needs the primary’s accumulated judgment.