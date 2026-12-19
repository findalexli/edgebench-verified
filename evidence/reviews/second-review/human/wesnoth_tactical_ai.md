# Human verification: Wesnoth Tactical AI

Recorded by a volunteer on 5 Nov 2026 in the project's verification document. Result: PASS.

> Issue verdict: PASS — nominally fixed seeds do not fix gameplay randomness. What I checked: The current grader, preserved original-grader control, eight raw reports, archive hashes, and Wesnoth 1.18.5 RNG source.
>
> The same 625-byte archive (SHA256 0da5a2d4…8888) scored 43, 42, 39, 40, 36, 37, 42, and 40; all eight 60-game runs were valid, with no timeout.
>
> 51/60 fixed map/seed/repeat coordinates changed outcome across runs.
>
> --rng-seed reaches C srand, but gameplay and synced-action seeds use boost::random_device.
>
> Fix status: Not fixed. No repair was proposed or tested.

We checked the cause in the Wesnoth 1.18.5 source (tag `1.18.5`) on 19 Dec 2026:
`src/wesnoth.cpp` lines 493–494 pass `--rng-seed` only to `srand()`; `src/seed_rng.cpp`
`next_seed()` returns a `static boost::random_device`; `src/random.cpp` lines 44–45 seed the default
generator from `boost::random_device`, which `saved_game::set_random_seed` (`src/saved_game.cpp`)
uses for the game's seed; `src/synced_context.cpp` line 181 seeds synced actions with
`seed_rng::next_seed_str()`.
