# token-tracker — Claude Code Skill

A Claude Code skill that adds **real-time per-turn token tracking** to any session.

After every Claude response, the terminal automatically prints:
- How many API calls (steps) were made
- Input / output / cache tokens for each step
- Estimated USD cost for the turn

## Quick look

```
────────────────────────────────────────────────────────────────────
  Token usage — this turn  (3 steps)
────────────────────────────────────────────────────────────────────
  step  1: in=4  out=812  cache✍=958  cache✓=63,440  $0.0140  [→ reply]
  step  2: in=6  out=193  cache✍=311  cache✓=64,402  $0.0085  [Read(SKILL.md)]
  step  3: in=2  out=1,953  cache✍=402  cache✓=131,494  $0.0699  [Bash(python …)]
────────────────────────────────────────────────────────────────────
  TOTAL   in=12  out=2,958  cache✍=1,671  cache✓=259,336  $0.0924
────────────────────────────────────────────────────────────────────
```

Each **step is one real API call** (collapsed by `message.id`), so the totals
match what Claude Code bills — verify with `/cost`.

## Install

```
/token-tracker
```

Or follow the manual steps in [SKILL.md](SKILL.md).

## Requirements

- Python 3.7+
- Claude Code with a writable `~/.claude/settings.json`

## Files

| File | Description |
|------|-------------|
| `SKILL.md` | Full skill — setup guide + all script code |
| `README.md` | This file |
| `LICENSE` | MIT |

## License

MIT © 2026 sunjingjun99
