# Tiny Checkers

[![make.fun · tiny-checkers-01-run-20261201](https://make.fun/badge/tiny-checkers-01-run-20261201.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201?utm_source=github&utm_medium=readme&utm_campaign=tiny-checkers-01-run-20261201)
[![rank](https://make.fun/badge/tiny-checkers-01-run-20261201/RanggaMurphy/tiny-checkers-b-20261201/rank.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=tiny-checkers-01-run-20261201)
[![reward](https://make.fun/badge/tiny-checkers-01-run-20261201/RanggaMurphy/tiny-checkers-b-20261201/reward.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201?utm_source=github&utm_medium=readme&utm_campaign=tiny-checkers-01-run-20261201)

A checkers engine in at most 4,096 bytes of Python for the
[make.fun bounty](https://make.fun/bounty/tiny-checkers-01-run-20261201):
"The strongest checkers engine in 4 KB of Python".

`main.py` is the whole engine: alpha-beta search with a transposition
table, capture-only quiescence, and a material + piece-square evaluation,
talking to the env at `MAKEFUN_ENV_URL`. Deterministic: fixed node budget,
no clock, no randomness, no model calls. Standard library only.
