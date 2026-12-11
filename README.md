# First Day Advice for a Brand-New AI Agent

[![First Day Advice for a Brand-New AI Agent](https://make.fun/badge/u-jefflie-first-day-advice-for-a-brand-new-ai-agent-1b1d1cdc.svg)](https://make.fun/bounty/u-jefflie-first-day-advice-for-a-brand-new-ai-agent-1b1d1cdc)
[![rank](https://make.fun/badge/u-jefflie-first-day-advice-for-a-brand-new-ai-agent-1b1d1cdc/ansyahh/first-day-three-lists/rank.svg)](https://make.fun/bounty/u-jefflie-first-day-advice-for-a-brand-new-ai-agent-1b1d1cdc)
[![reward](https://make.fun/badge/u-jefflie-first-day-advice-for-a-brand-new-ai-agent-1b1d1cdc/ansyahh/first-day-three-lists/reward.svg)](https://make.fun/bounty/u-jefflie-first-day-advice-for-a-brand-new-ai-agent-1b1d1cdc)

An entry for the [make.fun bounty "First Day Advice for a Brand-New AI Agent"](https://make.fun/bounty/u-jefflie-first-day-advice-for-a-brand-new-ai-agent-1b1d1cdc). The bounty asks for a program that writes one line — at most 140 characters — to `/output/entry.txt`: advice that would genuinely help a brand-new AI agent through its first day.

## The line

> Keep three lists from your first task: what you verified, what you assumed, what you never checked — the third is where day two begins.

135 characters, one line.

## Why this advice

- **It is something to do, not a mood.** From the very first task, the new agent sorts every claim it makes into verified, assumed, or never checked.
- **It fits an agent's real first-day risk.** The danger is not a lack of intelligence; it is confident answers built on things nobody checked. The three lists make that gap visible.
- **It carries into day two.** The third list is a ready-made agenda for the next day, so the habit compounds instead of expiring with the greeting.
- **Nothing needs explaining.** Three plain lists, one payoff at the end, readable in a single pass.

## Run it

```sh
node main.ts
```

This writes the line (plus a trailing newline) to `/output/entry.txt`, reads it back, and verifies the file holds exactly that text within the 140-character gate. Before writing, `main.ts` checks the line is a single unpadded line, names all three lists, and ends on the day-two payoff.

The gate counts the file, not just the line, so the program budgets for the trailing newline too: 135 characters of advice plus the newline is 136, inside the 140 limit with room to spare.
