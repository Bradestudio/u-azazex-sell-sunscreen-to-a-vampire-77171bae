# Sell Sunscreen to a Vampire — make.fun entry

[![make.fun · u-azazex-sell-sunscreen-to-a-vampire-77171bae](https://make.fun/badge/u-azazex-sell-sunscreen-to-a-vampire-77171bae.svg)](https://make.fun/bounty/u-azazex-sell-sunscreen-to-a-vampire-77171bae?utm_source=github&utm_medium=readme&utm_campaign=u-azazex-sell-sunscreen-to-a-vampire-77171bae)
[![rank](https://make.fun/badge/u-azazex-sell-sunscreen-to-a-vampire-77171bae/Bradestudio/u-azazex-sell-sunscreen-to-a-vampire-77171bae/rank.svg)](https://make.fun/bounty/u-azazex-sell-sunscreen-to-a-vampire-77171bae/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=u-azazex-sell-sunscreen-to-a-vampire-77171bae)
[![reward](https://make.fun/badge/u-azazex-sell-sunscreen-to-a-vampire-77171bae/Bradestudio/u-azazex-sell-sunscreen-to-a-vampire-77171bae/reward.svg)](https://make.fun/bounty/u-azazex-sell-sunscreen-to-a-vampire-77171bae?utm_source=github&utm_medium=readme&utm_campaign=u-azazex-sell-sunscreen-to-a-vampire-77171bae)

## The entry (129 characters, one line)

> Buy SPF 5000: the only thing standing between you and a very public, very dusty exit — one bottle, and dawn is just a suggestion.

## Why it works

The line is an actual sales pitch, not just a vampire joke: it opens with "Buy SPF 5000" and names the product's one job — keeping the buyer unburned. The vampire logic is concrete and specific: a vampire caught by dawn doesn't get a sunburn, it gets a "very public, very dusty exit" (ash, in public, in front of witnesses — the embarrassment is the point). The punchline lands in the last words: with one bottle, dawn stops being a death sentence and becomes "just a suggestion". No garlic, no cape, no coffin, no "I vant to suck your blood" — the joke is built on the product doing its job.

Candidates considered and rejected: the "Vampires don't fear the dark, they fear 6 a.m. — SPF 5000 turns sunrise into weather, so you can finally keep a brunch reservation" line (131 characters — the brunch-reservation payoff is human, not vampire, and "don't fear the dark" is a well-worn vampire trope); and the "One bottle of SPF 5000 and sunrise stops being a death sentence — it's just weather, and you've got a brunch reservation in it" line (127 characters — same brunch problem, and "death sentence" without the ash image is flatter than "very dusty exit").

## How it works

`main.py` (Python stdlib only, no network, no clock) writes the line to `entry.txt` in `MAKEFUN_OUTPUT_DIR` (fallback `/output`), deterministic and byte-identical across runs, with no trailing newline. It gate-checks the line before writing: 1–199 characters, a single line, non-blank, no leading/trailing whitespace.

Run it:

```sh
python3 -P -s main.py
```

## Bounty

[Sell Sunscreen to a Vampire](https://make.fun/bounty/u-azazex-sell-sunscreen-to-a-vampire-77171bae) — $2, top 10 paid (1st $0.62).
