--- FILE: README.md ---
# AI Delivery Evaluation Lessons

This is a redacted account of lessons from a human-in-the-loop workflow product and an experimental AI delivery control plane. It is a case study, not a release of either system.

The source is the author's article, *In the Age of AI, Questioning Is a Superpower*. Project observations below are **REPORTED** by the author. This bundle does not include the underlying repositories, audit logs or runnable evaluation harness, so it does not independently establish those findings as VERIFIED.

## Read the case

- [Case study](case-study.md): decisions, counterevidence and corrected conclusions.
- [Evaluation principles](evaluation-principles.md): implications for future delivery work.
- [Failure taxonomy](failure-taxonomy.md): distinct ways apparent success can mislead.
- [Evidence boundaries](evidence-boundaries.md): what this material can and cannot establish.

The central question is: **What does a passing result actually prove?**

--- FILE: case-study.md ---
# Case study

## 1. A solution larger than the business problem

**Problem:** external records needed to enter a business workflow.

**Initial direction:** sophisticated ingestion, including signed APIs, webhooks and generalized entity resolution.

**Countercheck:** compare the design with the actual decision the user needed to make.

**Corrected requirement:** fixed JSON import, source-URL deduplication, consistent scoring and a human accept/reject/duplicate decision.

**Principle:** scope architecture around a complete business loop.

## 2. Evidence collection with incomplete or faulty methods

**Initial judgment:** an audit reported six copies of a control-plane directory.

**Counterevidence:** a later adversarial audit found seventeen. A separate dynamic-import scanner reused a global regular expression recursively without safely resetting its state.

**Reported correction:** nineteen conclusions were corrected across the review cycle; some had entered final decision materials. These nineteen corrections are not all attributed to the regex issue.

**Principle:** test the collector and its search boundaries, not only the conclusion it produces.

## 3. Passing evaluations without a real model path

**Observation:** twelve of twelve Gold Eval cases passed through a fake executor. The author reports working schemas and a scorer, with mutation tests exercising important controls.

**Boundary:** the real-model execution path was intentionally not implemented.

**Corrected conclusion:** the evaluation framework and fake executor were validated in that reported context; real-model performance and production capability were not demonstrated.

A separate inherited test-environment variable could cause a failing child test to appear successful. The test environment is part of the system under review.

## 4. Accounting versus external effects

An idempotent call-ID reservation can prevent duplicate ledger entries without preventing duplicate paid actions. The article identifies this as a control-boundary problem; it does not provide a measured incident count or verified production fix.

The proposed boundary covers reservation, authorization, execution, settlement, reconciliation and retry behavior.

## 5. Governance without an end condition

During system separation, each finding could justify a broader review. The author's response was to distinguish phase objectives, blocking failures, deferrable findings, sufficient evidence, stop conditions and authority to expand scope.

This is a reported delivery lesson, not a claim that every open risk was resolved.

--- FILE: evaluation-principles.md ---
# Evaluation principles

These are practices derived from the case, not a certification of the original systems.

1. State the business decision before designing the automation.
2. Define a claim at the narrowest level the evidence supports.
3. Label fake, mocked and real execution paths separately.
4. Challenge collectors with inputs that expose omissions and state leakage.
5. Use deliberately broken behavior to test whether evaluators can fail.
6. Pin evidence to the tested revision and record execution context.
7. Treat uncertain external outcomes as unresolved until reconciled.
8. Preserve acceptance criteria so implementation work cannot silently rewrite them.
9. Assign a human owner to acceptance and scope changes.
10. Define sufficient evidence and a stop condition for the current phase.

## Conceptual business loop

The diagram describes the requirement in the article; it is not a verified trace of deployed execution.

```mermaid
flowchart LR
  A[Fixed JSON records] --> B[Import]
  B --> C[Deduplicate by source URL]
  C --> D[Score consistently]
  D --> E[Human decision]
  E --> F[Accept]
  E --> G[Reject]
  E --> H[Mark duplicate]
```

--- FILE: failure-taxonomy.md ---
# Failure taxonomy

| Failure | Misleading signal | Better question |
| --- | --- | --- |
| Scope mismatch | Detailed architecture | Does this close the required business loop? |
| Incomplete collection | Concrete paths and counts | What was outside the search boundary? |
| Collector defect | Machine-generated evidence | Can a controlled input expose collector failure? |
| Mocked capability | Green evaluation summary | Which executor and real side effects ran? |
| Runner contamination | Successful child result | Can a deliberately failing child propagate failure? |
| Boundary mismatch | Idempotent accounting | Can retries repeat a paid external effect? |
| Unbounded governance | More checks and documents | What is sufficient for this phase to end? |

These categories describe risks observed or discussed in the source. They are not a frequency study. Criteria drift is also a useful review concern, but this bundle does not document a separate measured incident of it.

--- FILE: evidence-boundaries.md ---
# Evidence boundaries

## Status meanings

- **VERIFIED:** directly checked within a stated scope against inspectable evidence.
- **REPORTED:** described by the author; underlying evidence is not supplied here.
- **UNKNOWN:** unresolved or unsupported in this public bundle. Never silently treat this as PASS.

## Claims in this bundle

| Claim | Status here | Missing material for independent checking |
| --- | --- | --- |
| Directory-count correction from 6 to 17 | REPORTED | Search scopes, commands and redacted outputs |
| Nineteen corrected conclusions | REPORTED | Correction ledger and links to original decisions |
| Twelve fake-executor evaluation passes | REPORTED | Pinned revision, harness, fixtures and run logs |
| Real-model path intentionally absent | REPORTED | Relevant source revision and execution-path inspection |
| Child-test environment failure mode | REPORTED | Minimal reproduction and sanitized environment details |
| External-effect retry protection works end to end | UNKNOWN | Provider behavior and interruption/recovery tests |
| Production readiness | UNKNOWN | Defined acceptance criteria and supporting operational evidence |

No fake hashes, fabricated log excerpts, customer names, credentials or internal URLs are included. No numerical finding should be presented as independently reproduced from these documents alone.

Future evidence should be redacted before release, tied to a revision and clear about what it proves. A passing illustrative example would establish only that example's behavior, not the original systems' correctness.