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
  step  1: in=3  out=277  cache✍=402  cache✓=131,494  $0.0451  [→ reply]
  step  2: in=3  out=277  cache✍=402  cache✓=131,494  $0.0451  [→ reply]
  step  3: in=3  out=277  cache✍=402  cache✓=131,494  $0.0451  [PowerShell]
────────────────────────────────────────────────────────────────────
  TOTAL   in=9  out=831  cache✍=1,206  cache✓=394,482  $0.1354
────────────────────────────────────────────────────────────────────
```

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
