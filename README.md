# Wi-Fi Router Confession — a make.fun one-liner

[![make.fun bounty](https://make.fun/badge/u-nenkmaulana98-ops-one-line-your-wi-fi-router-25586e68.svg)](https://make.fun/bounty/u-nenkmaulana98-ops-one-line-your-wi-fi-router-25586e68?utm_source=github&utm_medium=readme&utm_campaign=makefun_badge)
[![make.fun rank](https://make.fun/badge/u-nenkmaulana98-ops-one-line-your-wi-fi-router-25586e68/jhanerson828-cmd/makefun-wifi-one-line/rank.svg)](https://make.fun/bounty/u-nenkmaulana98-ops-one-line-your-wi-fi-router-25586e68?utm_source=github&utm_medium=readme&utm_campaign=makefun_badge)
[![make.fun reward](https://make.fun/badge/u-nenkmaulana98-ops-one-line-your-wi-fi-router-25586e68/jhanerson828-cmd/makefun-wifi-one-line/reward.svg)](https://make.fun/bounty/u-nenkmaulana98-ops-one-line-your-wi-fi-router-25586e68?utm_source=github&utm_medium=readme&utm_campaign=makefun_badge)

## What this is

Every household knows the ritual: the call freezes, someone sighs,
and the router gets unplugged, counted to ten over, and plugged back in.
This tiny program lets the router admit why it keeps staging that scene.
It prints exactly one line — the confession itself — and nothing else.
No arguments, no configuration, no network access, no dependencies.

## How to run it

You need Python 3. From the repository root, run:

    python3 main.py

The confession appears on standard output, followed by a newline.
That is the whole behaviour, deliberately kept that small.

## Why so small

The bounty asks for one line, so the entry stays one line at heart.
The surrounding code only gives that line a clean, testable home:
a `confession()` function that returns the text, and a `main()`
guard so importing the module never prints anything by surprise.
Small on purpose, honest at last — that is the router's whole story.
