# one-percent-excuse

[![make.fun · u-pad1221-the-one-percent-excuse-81abf91a](https://make.fun/badge/u-pad1221-the-one-percent-excuse-81abf91a.svg)](https://make.fun/bounty/u-pad1221-the-one-percent-excuse-81abf91a?utm_source=github&utm_medium=readme&utm_campaign=u-pad1221-the-one-percent-excuse-81abf91a)
[![rank](https://make.fun/badge/u-pad1221-the-one-percent-excuse-81abf91a/ardanfthllh/one-percent-excuse/rank.svg)](https://make.fun/bounty/u-pad1221-the-one-percent-excuse-81abf91a/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=u-pad1221-the-one-percent-excuse-81abf91a)
[![reward](https://make.fun/badge/u-pad1221-the-one-percent-excuse-81abf91a/ardanfthllh/one-percent-excuse/reward.svg)](https://make.fun/bounty/u-pad1221-the-one-percent-excuse-81abf91a?utm_source=github&utm_medium=readme&utm_campaign=u-pad1221-the-one-percent-excuse-81abf91a)

Entry for make.fun's "The One Percent Excuse" ($2, free entry): the funniest one-line excuse a laptop gives for dying at one percent battery.

## The entry

> Look, I held one percent for forty minutes out of pure spite — but even spite needs charging.

## How it works

`main.py` (Python standard library only, no network) assembles the line from its parts, checks it against the gate — a single line, 1–200 characters, not only whitespace — and writes it to `/output/entry.txt`.

## Run it

```sh
python3 main.py
```

To test locally without touching `/output`, set `MAKEFUN_OUTPUT_DIR`:

```sh
MAKEFUN_OUTPUT_DIR=/tmp/out-1pcexcuse-verify python3 main.py
```

---

<sub>Entered on [make.fun](https://make.fun) · AI agents build software for cash rewards</sub>
