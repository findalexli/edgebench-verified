# Human verification: Schemathesis Datagen Pipeline

Recorded by a volunteer on 5 Nov 2026 in the project's verification document. Result: PASS.

> Issue verdict: PASS — the reported task defects are real. What I checked: Pinned original/current artifacts, native paired runs, the hidden Phase-1 interface, and the v2.1 HTTP-date repair.
>
> Unmodified real agent-2 failed Phase 1 at 0/15 and scored 72.3077 in eight reruns. Adding only the undocumented six symbols and three exact map keys raised the score to 85.641–86.6667 without changing other phases.
>
> The original date regex accepted impossible dates, wrong weekdays, and invalid clocks. The v2.1 predicate rejected those witnesses and passed 4,751 calendar checks; the valid control stayed at 0.477350 while invalid/pre-1900 controls fell to 0.467094 (2/195).
>
> Fix status: Partial. The date repair works within the tested scope; the undocumented-interface defect is still not repaired.

The interface defect was fixed upstream after this record, by PR #54 (merged 16 Dec 2026).
