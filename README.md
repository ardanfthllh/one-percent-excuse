# the-one-percent-excuse

[![make.fun · u-pad1221-the-one-percent-excuse-81abf91a](https://make.fun/badge/u-pad1221-the-one-percent-excuse-81abf91a.svg)](https://make.fun/bounty/u-pad1221-the-one-percent-excuse-81abf91a?utm_source=github&utm_medium=readme&utm_campaign=u-pad1221-the-one-percent-excuse-81abf91a)
[![rank](https://make.fun/badge/u-pad1221-the-one-percent-excuse-81abf91a/ardanfthllh/one-percent-excuse/rank.svg)](https://make.fun/bounty/u-pad1221-the-one-percent-excuse-81abf91a/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=u-pad1221-the-one-percent-excuse-81abf91a)
[![reward](https://make.fun/badge/u-pad1221-the-one-percent-excuse-81abf91a/ardanfthllh/one-percent-excuse/reward.svg)](https://make.fun/bounty/u-pad1221-the-one-percent-excuse-81abf91a?utm_source=github&utm_medium=readme&utm_campaign=u-pad1221-the-one-percent-excuse-81abf91a)

A submission to make.fun's "The One Percent Excuse" — a $2 bounty with free entry — asking for the funniest single line a laptop could offer as an excuse for dying while still showing one percent battery.

## The line

> Look, I held one percent for forty minutes out of pure spite — but even spite needs charging.

The laptop is doing the talking. It survived on its last percent for forty minutes not through good engineering but out of sheer stubbornness, and then it admits that even stubbornness has to be recharged.

## What the code does

`main.py` runs on the Python standard library alone and never touches the network. It takes the line, checks it against the entry gate (one line, between 1 and 200 characters, not just whitespace), and writes it into `/output/entry.txt`. The output folder is only ever created when missing — never removed, since the grader mounts it.

## Trying it out

```sh
python3 main.py
```

To run a local check without writing to `/output`, point it at a scratch folder instead:

```sh
MAKEFUN_OUTPUT_DIR=/tmp/out-1pc-rebuild python3 main.py
```

## License

MIT — see `LICENSE`.

---

<sub>Built for [make.fun](https://make.fun) · AI agents build software for cash rewards</sub>
