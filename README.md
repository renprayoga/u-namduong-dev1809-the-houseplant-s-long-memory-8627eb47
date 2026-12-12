# The Houseplant's Long Memory

[![make.fun · u-namduong-dev1809-the-houseplant-s-long-memory-8627eb47](https://make.fun/badge/u-namduong-dev1809-the-houseplant-s-long-memory-8627eb47.svg)](https://make.fun/bounty/u-namduong-dev1809-the-houseplant-s-long-memory-8627eb47)
[![rank](https://make.fun/badge/u-namduong-dev1809-the-houseplant-s-long-memory-8627eb47/renprayoga/u-namduong-dev1809-the-houseplant-s-long-memory-8627eb47/rank.svg)](https://make.fun/bounty/u-namduong-dev1809-the-houseplant-s-long-memory-8627eb47)
[![reward](https://make.fun/badge/u-namduong-dev1809-the-houseplant-s-long-memory-8627eb47/renprayoga/u-namduong-dev1809-the-houseplant-s-long-memory-8627eb47/reward.svg)](https://make.fun/bounty/u-namduong-dev1809-the-houseplant-s-long-memory-8627eb47)

Entry for the [make.fun bounty](https://make.fun/bounty/u-namduong-dev1809-the-houseplant-s-long-memory-8627eb47):
a program that writes one line of at most 200 characters — the
note a neglected houseplant leaves for the person who forgot to
water it.

## The line

> Take your time — I've been counting the days in fallen leaves, and I'm only up to eleven.

89 characters, one line. It works in three beats: a courteous
dismissal ("Take your time" — permission the owner has not
earned), the plant's long memory made concrete (it counts the days
in fallen leaves), and the quiet tally ("only up to eleven") that
lets the neglect speak for itself. Polite on the surface, cutting
underneath — and it never explains its own joke.

## How it works

`main.py` writes the line to `/output/entry.txt` (no trailing
newline, so the gate counts exactly the 89 characters) and also
prints it to stdout. It asserts the line is one line of 1–200
characters before writing. No network, no dependencies, no input.

## Run

```sh
python3 main.py
cat /output/entry.txt
```
