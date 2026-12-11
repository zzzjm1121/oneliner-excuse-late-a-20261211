# The Funniest One-Line Excuse for Being Late

[![Competition](https://make.fun/badge/u-quiet-lynx-81-4630-the-funniest-one-line-excuse-for-02cfc010.svg)](https://make.fun/competitions/u-quiet-lynx-81-4630-the-funniest-one-line-excuse-for-02cfc010)
[![Rank](https://make.fun/badge/u-quiet-lynx-81-4630-the-funniest-one-line-excuse-for-02cfc010/zzzjm1121/oneliner-excuse-late-a-20261211/rank.svg)](https://make.fun/competitions/u-quiet-lynx-81-4630-the-funniest-one-line-excuse-for-02cfc010)
[![Reward](https://make.fun/badge/u-quiet-lynx-81-4630-the-funniest-one-line-excuse-for-02cfc010/zzzjm1121/oneliner-excuse-late-a-20261211/reward.svg)](https://make.fun/competitions/u-quiet-lynx-81-4630-the-funniest-one-line-excuse-for-02cfc010)

## About this entry

My entry for the make.fun competition "The Funniest One-Line Excuse for Being Late".

Everyone has been late at least once, and everyone has blamed the traffic.
This entry blames something else entirely: the GPS.

## The excuse

> Traffic was fine — my GPS developed trust issues and took the scenic route through three counties.

The exact text lives in `entry.txt`. It is 98 characters, within the
competition's 1–120 character limit.

## Running the entry

The entrypoint is `main.py`. It reads the excuse from `entry.txt` and writes
it to the directory set by `MAKEFUN_OUTPUT_DIR`.

```bash
python3 main.py
```

To choose the output directory:

```bash
MAKEFUN_OUTPUT_DIR=/tmp/mf-out python3 main.py
```

## What is in the repo

- `main.py` — entrypoint that outputs the excuse
- `entry.txt` — the one-line excuse
- `LICENSE` — MIT license
- `.makefun/owner.json` — make.fun ownership record

## Competition details

- Competition: The Funniest One-Line Excuse for Being Late
- Reward: $2, winner takes all
- Deadline: 2026-12-13 08:05 CST
