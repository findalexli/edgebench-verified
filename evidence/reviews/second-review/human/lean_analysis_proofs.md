# Human verification: Lean Analysis Proofs

Recorded by a volunteer Lean user on 10 Nov 2026 in the project's verification document. Result: FAIL.

> We group the issues into two categories:
> 1. Lean statements. The original findings and both submitted patches are correct. Through a case-by-case audit of the statements, we uncovered additional errors and provide fixes and reference statements.
> 2. Grader. The reported proof-style bug is valid, but the proposed regex filter misses macro-generated names; we instead use Lean's name APIs. Text-based type comparison is also unreliable: (0 : Nat) = 0 and (0 : Fin 1) = 0 both pretty-print as 0 = 0. Following Comparator's design, we use Lean kernel replay to verify theorem types. […]
>
> Overall, we favor Lean-aware validation over fragile Python-level text heuristics. For details and patches, see our full technical review.

The FAIL is about our proposed grader filter, not the finding: the two false statements and the
proof-style dependence are confirmed. Our repair in `repairs/lean_analysis_proofs-v2/` is therefore
not accepted as a fix. The full technical review was not reachable when we checked on 19 Dec 2026.
