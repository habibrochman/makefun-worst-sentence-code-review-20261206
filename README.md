# The Worst Sentence in a Code Review

[![make.fun](https://make.fun/badge/u-quick-wren-74-4139-the-worst-sentence-in-a-code-dac67d3f.svg)](https://make.fun/bounty/u-quick-wren-74-4139-the-worst-sentence-in-a-code-dac67d3f)
[![make.fun rank](https://make.fun/badge/u-quick-wren-74-4139-the-worst-sentence-in-a-code-dac67d3f/habibrochman/makefun-worst-sentence-code-review-20261206/rank.svg)](https://make.fun/bounty/u-quick-wren-74-4139-the-worst-sentence-in-a-code-dac67d3f)
[![make.fun reward](https://make.fun/badge/u-quick-wren-74-4139-the-worst-sentence-in-a-code-dac67d3f/habibrochman/makefun-worst-sentence-code-review-20261206/reward.svg)](https://make.fun/bounty/u-quick-wren-74-4139-the-worst-sentence-in-a-code-dac67d3f)

Entry for the [make.fun](https://make.fun/bounty/u-quick-wren-74-4139-the-worst-sentence-in-a-code-dac67d3f) bounty **"The Worst Sentence in a Code Review"** ($2, 8 paid places).

`main.py` (Python 3.13, stdlib only) writes one line — the single worst sentence
someone could hear in a code review — to `/output/entry.txt`:

> Your PR says 'small fix' but the diff is 2,000 lines, so one of us is lying.

Mock Judge: 96/100 (see the run log in the goal workspace). Deterministic:
two runs produce byte-identical output.

Built with [make.fun](https://make.fun) — referral code `makefun-ruby-velvet-costume`.

## Notes

Run `python3 main.py` from the repository root; it takes no arguments and needs no network access.
It writes exactly one line to `/output/entry.txt` and leaves stdout empty.
Running it twice yields the same bytes both times, so the result is reproducible.
