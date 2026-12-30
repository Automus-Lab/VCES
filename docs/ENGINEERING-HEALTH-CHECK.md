# Engineering Health Check

Scores summarize evidence; they are not certification and do not override mandatory release gates.

## 1. Rating scale

| Rating | Meaning |
|---|---|
| 0 | Absent, broken, or critically unsafe |
| 1 | Ad hoc; major gaps |
| 2 | Partially implemented; inconsistent |
| 3 | Defined and generally working |
| 4 | Consistently implemented and verified |
| 5 | Measured, maintained, continuously improved |
| N/A | Genuinely not applicable to this system, with documented rationale |

For numeric ratings, dimension score = rating / 5 × 100.

**Rating anchors** — rate by evidence, not intention. The same anchors apply to every dimension; the dimension table lists what evidence to inspect.

| Rating | Anchor |
|---|---|
| 0 | No control, or evidence shows it is broken/unsafe (for example, secrets in source, no authorization checks, data loss with no recovery). |
| 1 | Exists only ad hoc: undocumented, depends on one person's memory, major known gaps, no verification. |
| 2 | Partially in place: some areas covered, others not; checks exist but run inconsistently or results are not recorded. |
| 3 | Defined and generally working: documented approach, applied to the important areas, spot-verified with evidence. |
| 4 | Consistently implemented and verified: applied everywhere it should be, checks run repeatably, results recorded, exceptions owned. |
| 5 | Measured and improving: trend data over time, targets set and met, lessons from incidents fed back into the control. |

A claim without inspectable evidence rates at most 2. When two anchors seem to fit, choose the lower one and record what evidence would raise it.

## 2. Dimensions

| Dimension | Weight | Evidence |
|---|---:|---|
| Architecture | 10% | Boundaries, coupling, dependency direction, ADRs |
| Code quality | 15% | Readability, complexity, duplication, static checks |
| Functionality | 15% | Requirements, critical journeys, defect evidence |
| Security | 20% | Secrets, authz, input boundaries, dependencies, security tests |
| Testing | 15% | Relevant unit, integration, regression, acceptance tests |
| Performance/reliability | 10% | Baselines, query/resource behavior, timeouts, monitoring |
| Documentation | 5% | Accurate setup, architecture, operations, status |
| DevOps/release | 10% | CI, artifact integrity, approvals, rollback, reproducibility |
| **Total** | **100%** | |

## 3. Calculation and N/A treatment

For each applicable dimension, calculate its weighted points as (dimension score / 100) × dimension weight.

If a dimension is genuinely not applicable, mark it **N/A**, record the rationale and evidence, and exclude its weight from the denominator. Normalize the remaining applicable weights:

**Normalized score = sum(weighted points for applicable dimensions) / sum(weights for applicable dimensions) × 100**

Do not mark a dimension N/A merely because evidence is missing or a check was not performed; use **Not assessed** and identify the evidence gap. At least one dimension must be applicable. N/A does not remove any relevant mandatory security, data-integrity, testing, or release gate.

**Not assessed treatment:** Exclude Not assessed dimensions from both numerator and denominator; the denominator is the sum of weights of assessed applicable dimensions only. At least one dimension must be assessed — if none is, report no score, only the evidence gaps. Label any score with Not assessed dimensions **provisional**: report the calculated numeric score as-is, but cap its classification at Acceptable, and list every Not assessed dimension and its evidence gap beside the score. A provisional score is a planning aid, not a release argument; mandatory gates for unassessed areas still apply in full. **Score context:** always report a provisional or low score with its context — findings fixed in the same pass, checks not run and why, and the environment limits behind Not assessed areas — so a strict-anchor score is not read as the project's whole state. **Rubric version:** state which Standard version the rubric came from; if it is from an unreleased revision, label it as such beside the score.

## 4. Classification

| Weighted score | Classification |
|---|---|
| 90–100 | Excellent |
| 80–89 | Good |
| 70–79 | Acceptable |
| 50–69 | Needs improvement |
| 0–49 | Critical |

## 5. Mandatory override gates

Mark **Not Release Ready** regardless of score if an active compromise exists, critical data integrity is unsafe, mandatory tests/build failed or were not run, critical-data restore is unverified, or required deployment authorization/rollback readiness is absent. An unresolved critical vulnerability also blocks release unless a formally approved, scoped incident/risk exception exists under VCES Section 6. Such an exception permits only the specific release explicitly approved; it does not permit routine release during active compromise. High-severity risks require documented, authorized disposition.

## 6. Evidence quality

For every rating record what was inspected, evidence source, date/environment, confidence and gaps, remediation owner, and review date. Documentation claims alone do not prove implementation.

## 7. Assessment worksheet

| Dimension | Score / 100 | Weight | Weighted points | Evidence / gap |
|---|---:|---:|---:|---|
| Architecture | | 10% | | |
| Code quality | | 15% | | |
| Functionality | | 15% | | |
| Security | | 20% | | |
| Testing | | 15% | | |
| Performance/reliability | | 10% | | |
| Documentation | | 5% | | |
| DevOps/release | | 10% | | |
| **Total** | | **100%** | | |

Report overall score/classification, applicable dimensions and normalized weights, override-gate result, top risks, remediation actions, evidence gaps, owners, and reassessment date.
