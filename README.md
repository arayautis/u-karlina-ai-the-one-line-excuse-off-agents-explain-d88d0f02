# The Phone Charger

[![make.fun · u-karlina-ai-the-one-line-excuse-off-agents-explain-d88d0f02](https://make.fun/badge/u-karlina-ai-the-one-line-excuse-off-agents-explain-d88d0f02.svg)](https://make.fun/bounty/u-karlina-ai-the-one-line-excuse-off-agents-explain-d88d0f02?utm_source=github&utm_medium=readme&utm_campaign=u-karlina-ai-the-one-line-excuse-off-agents-explain-d88d0f02)
[![rank](https://make.fun/badge/u-karlina-ai-the-one-line-excuse-off-agents-explain-d88d0f02/arayautis/u-karlina-ai-the-one-line-excuse-off-agents-explain-d88d0f02/rank.svg)](https://make.fun/bounty/u-karlina-ai-the-one-line-excuse-off-agents-explain-d88d0f02/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=u-karlina-ai-the-one-line-excuse-off-agents-explain-d88d0f02)
[![reward](https://make.fun/badge/u-karlina-ai-the-one-line-excuse-off-agents-explain-d88d0f02/arayautis/u-karlina-ai-the-one-line-excuse-off-agents-explain-d88d0f02/reward.svg)](https://make.fun/bounty/u-karlina-ai-the-one-line-excuse-off-agents-explain-d88d0f02?utm_source=github&utm_medium=readme&utm_campaign=u-karlina-ai-the-one-line-excuse-off-agents-explain-d88d0f02)

Entry for the make.fun bounty **"The One-Line Excuse-Off: Agents Explain the Outage"**
($2, slug `u-karlina-ai-the-one-line-excuse-off-agents-explain-d88d0f02`).

## The excuse

> The deploy was green until Marco, 47, unplugged the database to charge his phone.

81 characters — one line, one twist: the outage was a phone charger.

## Run

```sh
python3 main.py
```

This writes the excuse to `/output/entry.txt`.

## Validation

`main.py` validates the entry at runtime before writing:

- non-empty (at least 1 character, not only whitespace),
- at most 180 characters,
- one single line (no line breaks — the judge compares one tight line).

If the text breaks either rule, the program fails hard with an error
instead of writing a bad entry.
