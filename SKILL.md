---
name: token-tracker
description: >
  Set up per-turn token tracking for Claude Code sessions. Installs a Stop hook
  that automatically prints token consumption (input, output, cache) broken down
  by each API call step after every Claude response. Also provides full-session
  and per-interaction report scripts. Use this skill when the user wants to
  monitor, audit, or understand how many tokens each conversation turn consumes.
---

# Token Tracker Skill

Instruments a Claude Code session so that after **every response**, the terminal
automatically prints how many API calls were made and how many tokens each one
consumed.

---

## What gets installed

| File | Purpose |
|------|---------|
| `token_last_turn.py` | **Stop hook** — prints this turn's breakdown after each response |
| `token_by_turn.py` | Full session report grouped by user message |
| `token_report.py` | All-sessions aggregate report with cost estimate |

---

## Phase 1 — Locate the session directory

Claude Code writes a JSONL transcript for every session under:

```
# macOS / Linux
~/.claude/projects/<project-slug>/<session-id>.jsonl

# Windows
C:\Users\<user>\.claude\projects\<project-slug>\<session-id>.jsonl
```

Find your project slug (URL-encoded working directory):

```bash
ls ~/.claude/projects/          # macOS/Linux
dir "C:\Users\%USERNAME%\.claude\projects\"   # Windows
```

The most recently modified `.jsonl` is the active session.

---

## Phase 2 — Install the Stop hook script

Save this file as `token_last_turn.py` somewhere permanent (e.g. `~/.claude/hooks/`):

```python
# token_last_turn.py
import json, sys
from pathlib import Path
from datetime import datetime

PRICE = {"i": 3.00, "o": 15.00, "cc": 3.75, "cr": 0.30}  # USD / 1M tokens

def cost(u):
    return (u["i"]*PRICE["i"] + u["o"]*PRICE["o"] +
            u["cc"]*PRICE["cc"] + u["cr"]*PRICE["cr"]) / 1_000_000

def tool_label(content):
    for blk in content:
        if isinstance(blk, dict) and blk.get("type") == "tool_use":
            name = blk.get("name", "")
            inp  = blk.get("input", {})
            if name in ("Read","Write","Edit","Glob"):
                p = inp.get("file_path", inp.get("path", inp.get("pattern","")))
                return f"{name}({Path(str(p)).name[:25]})"
            if name == "Bash":
                return "Bash(" + inp.get("command","")[:35].replace("\n"," ") + ")"
            return name
    return "→ reply"

# Claude Code passes hook context as JSON on stdin
hook_input = {}
try:
    hook_input = json.loads(sys.stdin.read())
except:
    pass

session_id = hook_input.get("session_id", "")

# Locate JSONL — prefer session_id match, fall back to most-recently-modified
project_dir = Path(hook_input.get("cwd", "."))
# Walk up to find .claude/projects
for parent in [Path.home() / ".claude" / "projects",
               Path("C:/Users") / Path.home().name / ".claude" / "projects"]:
    if parent.exists():
        candidates = sorted(parent.glob("*.jsonl"),
                            key=lambda f: f.stat().st_mtime, reverse=True)
        if session_id:
            exact = [c for c in candidates if session_id in c.name]
            if exact:
                candidates = exact
        break
else:
    candidates = []

jsonl = candidates[0] if candidates else None
if not jsonl:
    sys.exit(0)

# Load records and find last assistant turn
records = []
with open(jsonl, encoding="utf-8", errors="replace") as fh:
    for line in fh:
        line = line.strip()
        if not line: continue
        try: records.append(json.loads(line))
        except: continue

last_assts = []
for rec in reversed(records):
    if rec.get("isSidechain"): continue
    rtype = rec.get("type")
    if rtype == "assistant" and rec.get("message", {}).get("usage"):
        last_assts.insert(0, rec)
    elif rtype == "user" and last_assts:
        break

if not last_assts:
    sys.exit(0)

# Aggregate
total = {"i":0,"o":0,"cc":0,"cr":0}
for a in last_assts:
    raw = a["message"]["usage"]
    total["i"]  += raw.get("input_tokens", 0)
    total["o"]  += raw.get("output_tokens", 0)
    total["cc"] += raw.get("cache_creation_input_tokens", 0)
    total["cr"] += raw.get("cache_read_input_tokens", 0)
tc = cost(total)

print("\n" + "─"*68)
print(f"  Token usage — this turn  ({len(last_assts)} step{'s' if len(last_assts)>1 else ''})")
print("─"*68)
for si, a in enumerate(last_assts, 1):
    raw = a["message"]["usage"]
    su = {"i": raw.get("input_tokens",0),
          "o": raw.get("output_tokens",0),
          "cc":raw.get("cache_creation_input_tokens",0),
          "cr":raw.get("cache_read_input_tokens",0)}
    sc = cost(su)
    label = tool_label(a["message"].get("content",[]))
    print(f"  step {si:>2}: in={su['i']:,}  out={su['o']:,}  "
          f"cache✍={su['cc']:,}  cache✓={su['cr']:,}  ${sc:.4f}  [{label}]")
print("─"*68)
print(f"  TOTAL   in={total['i']:,}  out={total['o']:,}  "
      f"cache✍={total['cc']:,}  cache✓={total['cr']:,}  ${tc:.4f}")
print("─"*68 + "\n")
```

---

## Phase 3 — Register the Stop hook

Edit `~/.claude/settings.json` (or `C:\Users\<user>\.claude\settings.json`) and add:

```json
{
  "hooks": {
    "Stop": [
      {
        "matcher": "",
        "hooks": [
          {
            "type": "command",
            "command": "python /path/to/token_last_turn.py"
          }
        ]
      }
    ]
  }
}
```

On Windows use double-backslashes or forward slashes:

```json
"command": "python \"C:/Users/<user>/.claude/hooks/token_last_turn.py\""
```

**Restart Claude Code** after editing `settings.json` for the hook to activate.

---

## Phase 4 — Per-interaction full report (optional)

Save as `token_by_turn.py` and run manually with `python token_by_turn.py`:

```python
# token_by_turn.py
import json, sys
from pathlib import Path
from datetime import datetime

PRICE = {"i": 3.00, "o": 15.00, "cc": 3.75, "cr": 0.30}
JSONL = Path("~/.claude/projects/<slug>/<session>.jsonl").expanduser()
# ← replace with your actual path, or auto-detect as in token_last_turn.py

def cost(u):
    return (u["i"]*PRICE["i"] + u["o"]*PRICE["o"] +
            u["cc"]*PRICE["cc"] + u["cr"]*PRICE["cr"]) / 1_000_000

def tool_label(content):
    for blk in content:
        if isinstance(blk, dict) and blk.get("type") == "tool_use":
            name = blk.get("name", "")
            inp  = blk.get("input", {})
            if name in ("Read","Write","Edit","Glob"):
                p = inp.get("file_path", inp.get("path", inp.get("pattern","")))
                return f"{name}({Path(str(p)).name[:28]})"
            if name == "Bash":
                return "Bash(" + inp.get("command","")[:40].replace("\n"," ") + ")"
            return name
    return "→ reply"

records = {}
ordered = []
with open(JSONL, encoding="utf-8", errors="replace") as fh:
    for line in fh:
        line = line.strip()
        if not line: continue
        try: rec = json.loads(line)
        except: continue
        uid = rec.get("uuid")
        if uid: records[uid] = rec
        ordered.append(rec)

turns = []
current_user = None
current_assts = []
for rec in ordered:
    if rec.get("isSidechain"): continue
    rtype = rec.get("type")
    if rtype == "user":
        if current_user is not None:
            turns.append((current_user, current_assts))
        current_user = rec; current_assts = []
    elif rtype == "assistant" and rec.get("message", {}).get("usage"):
        current_assts.append(rec)
if current_user is not None:
    turns.append((current_user, current_assts))

SEP = "─" * 112
print(SEP)
print(f"{'#':>4}  {'Time':>14}  {'Steps':>5}  {'In':>7}  {'Out':>8}  "
      f"{'Cache✍':>9}  {'Cache✓':>10}  {'Cost':>8}  Message")
print(SEP)

grand = {"i":0,"o":0,"cc":0,"cr":0}; grand_cost = 0.0; grand_steps = 0
for idx, (urec, assts) in enumerate(turns, 1):
    if not assts: continue
    tu = {"i":0,"o":0,"cc":0,"cr":0}
    for a in assts:
        raw = a["message"]["usage"]
        tu["i"] += raw.get("input_tokens",0); tu["o"] += raw.get("output_tokens",0)
        tu["cc"]+= raw.get("cache_creation_input_tokens",0)
        tu["cr"]+= raw.get("cache_read_input_tokens",0)
    tc = cost(tu)
    content = urec.get("message", urec.get("content",""))
    if isinstance(content, list):
        for blk in content:
            if isinstance(blk,dict) and blk.get("type")=="text":
                content=blk.get("text",""); break
    msg = str(content).replace("\n"," ")[:50]
    ts_str = urec.get("timestamp","")
    try: ts = datetime.fromisoformat(ts_str.replace("Z","+00:00")).strftime("%m-%d %H:%M")
    except: ts = "—"
    print(f"{idx:>4}  {ts:>14}  {len(assts):>5}  {tu['i']:>7,}  {tu['o']:>8,}  "
          f"{tu['cc']:>9,}  {tu['cr']:>10,}  ${tc:>7.4f}  {msg}")
    for si, a in enumerate(assts, 1):
        raw = a["message"]["usage"]
        su = {"i":raw.get("input_tokens",0),"o":raw.get("output_tokens",0),
              "cc":raw.get("cache_creation_input_tokens",0),
              "cr":raw.get("cache_read_input_tokens",0)}
        sc = cost(su)
        label = tool_label(a["message"].get("content",[]))
        print(f"      step{si:>2}  {'':14}  {'':5}  {su['i']:>7,}  {su['o']:>8,}  "
              f"{su['cc']:>9,}  {su['cr']:>10,}  ${sc:>7.4f}  └─ {label}")
    for k in grand: grand[k] += tu[k]
    grand_cost += tc; grand_steps += len(assts)
    print()

print(SEP)
print(f"{'TOT':>4}  {'':14}  {grand_steps:>5}  {grand['i']:>7,}  {grand['o']:>8,}  "
      f"{grand['cc']:>9,}  {grand['cr']:>10,}  ${grand_cost:>7.4f}")
print(SEP)
print(f"\nPricing: in=${PRICE['i']}/MTok  out=${PRICE['o']}/MTok  "
      f"cache✍=${PRICE['cc']}/MTok  cache✓=${PRICE['cr']}/MTok")
```

---

## Output example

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

---

## How it works

Claude Code writes a JSONL transcript in real time. Each `assistant`-type record
contains a `message.usage` object with four fields:

| Field | Meaning |
|-------|---------|
| `input_tokens` | Non-cached prompt tokens |
| `output_tokens` | Generated tokens |
| `cache_creation_input_tokens` | Tokens written into the prompt cache this call |
| `cache_read_input_tokens` | Tokens read from the prompt cache (cheap) |

The Stop hook reads the JSONL after each response, finds the assistant records
belonging to the last turn, and prints a per-step breakdown.

---

## Pricing reference (claude-sonnet-4-6)

| Token type | Price |
|------------|-------|
| Input | $3.00 / MTok |
| Output | $15.00 / MTok |
| Cache write (5-min ephemeral) | $3.75 / MTok |
| Cache read | $0.30 / MTok |

Cache reads are **10× cheaper** than regular input — heavy cache usage is normal
and desirable in long sessions.

---

## Checklist

```
[ ] 1. Identify your project's JSONL path
[ ] 2. Save token_last_turn.py to a permanent location
[ ] 3. Add the Stop hook to ~/.claude/settings.json
[ ] 4. Restart Claude Code
[ ] 5. Send any message — token report prints automatically at the end
[ ] 6. (Optional) Run token_by_turn.py for a full session per-turn table
```
