# Human verification: NetHack Dungeon Agent

Recorded by a volunteer on 5 Nov 2026 in the project's verification document. Result: PASS.

> Issue verdict: PASS — failed seeding makes scores non-repeatable. What I checked: The upstream grader, saved 4-CPU/8-GB native run, 12 original evaluations, and an isolated seed patch.
>
> The judge calls env.seed(seed) on PassiveEnvChecker, swallows the exception, and then resets unseeded; NLE 1.2 blocks public seed changes.
>
> The explorer scored 6.805–15.470 across 12 original gradings; only 1/120 repeat pairs were equal and 0/11 later score vectors matched the first.
>
> The isolated core-seed patch scored 14.500 in all 12 same-day gradings, with 120/120 equal repeat pairs and 11/11 identical vectors; no arm timed out.
>
> Fix status: Prototype only. It proves the cause, but uses a private backend and changes the fixed dungeon sample, so it is not a production-safe repair.
