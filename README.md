# multi-agent-sdlc-basic

A simple, reference implementation of a multi-agent SDLC pipeline. Takes a Product Requirements Document (PRD) and generates a working Spring Boot codebase through a sequential pipeline of specialized AI agents — powered by the Claude CLI.

> **Looking for the optimized version?** See [multi-agent-sdlc](https://github.com/neisii/multi-agent-sdlc) for the v2 pipeline with 70–90% lower token usage, Sonnet/Opus model tiers, and per-file code generation.

## How It Works

```
PRD file
  └─► Planner   → structured specification
  └─► Architect → system design
  └─► Builder   → Spring Boot code (writes files to disk)
  └─► Reviewer  → PASS / FAIL verdict
        ├─ PASS → done
        └─ FAIL → Fixer → (back to Reviewer, up to N times)
```

Each agent is a separate Claude CLI invocation with a focused role and only the tools it needs.

| Agent | Role | Tools |
|-------|------|-------|
| **Planner** | PRD → structured spec | _(none)_ |
| **Architect** | Spec → system design | _(none)_ |
| **Builder** | Design → Spring Boot files on disk | `Write`, `Bash` |
| **Reviewer** | Validates code against PRD | `Read`, `Glob`, `Grep` |
| **Fixer** | Applies minimal targeted fixes | `Read`, `Glob`, `Grep`, `Edit`, `Write` |

All agents use `claude-opus-4-6`.

## Prerequisites

- **macOS / Linux** with Python 3.9+
- **Claude Code CLI** installed and logged in

```bash
npm install -g @anthropic-ai/claude-code
claude login
```

## Setup

```bash
git clone https://github.com/neisii/multi-agent-sdlc-basic.git
cd multi-agent-sdlc-basic

# No extra packages required — only stdlib + Claude CLI
pip install -r requirements.txt
```

## Usage

```bash
python3 main.py <your_prd.txt> [max_fix_iterations]
```

**Examples:**

```bash
python3 main.py example_prd.txt        # default 3 fix iterations
python3 main.py my_project.txt 5       # up to 5 fix iterations
python3 main.py my_project.txt 1       # single pass, no fix loop
```

## Output

```
output/
├── spec.md              # Planner output
├── architecture.md      # Architect output
├── code_raw.md          # Builder snapshot
├── audit_1.md           # Reviewer report, iteration 1
├── code_fixed_1.md      # Code after Fixer (if applicable)
├── final_code.md        # Final code snapshot
└── code/                # Spring Boot project files
    ├── pom.xml
    └── src/...

state.json               # Full pipeline state snapshot
```

## Token & Cost Report

Printed at the end of every run:

```
── Token & Cost Report ──────────────────────────────────────
Agent                        In      Out
------------------------------------------
planner                   1,066      533
architect                 1,600      800
builder                   6,666    2,666
reviewer                  4,000      666
==========================================
TOTAL                    13,332    4,665
ALL TOKENS               17,997

  Model         : claude-opus-4-6
  Estimated cost: $0.6832
────────────────────────────────────────────────────────────
```

## Project Structure

```
multi-agent-sdlc-basic/
├── main.py              # CLI entry point
├── orchestrator.py      # Execution flow + review/fix loop
├── state.py             # Shared SDLCState dataclass
├── requirements.txt
├── example_prd.txt      # Sample PRD (task management REST API)
└── agents/
    ├── base.py          # BaseAgent + TokenLedger
    ├── planner.py
    ├── architect.py
    ├── builder.py
    ├── reviewer.py
    └── fixer.py
```

## How the Claude CLI Integration Works

Each agent calls the Claude CLI in non-interactive print mode:

```
claude --print \
  --model claude-opus-4-6 \
  --output-format stream-json --verbose \
  --no-session-persistence \
  --tools "Write,Bash" \
  --append-system-prompt "..." \
  --permission-mode acceptEdits
```

The prompt is piped via stdin. The output is parsed as JSONL events; the line with `"type": "result"` contains the agent's final response.

## Limitations

- Generates Spring Boot (Java/Maven) projects only.
- Requires Claude Code CLI to be installed and authenticated.
- No support for resuming a partially completed pipeline run.
- All agents use Opus — see [multi-agent-sdlc](https://github.com/neisii/multi-agent-sdlc) for Sonnet/Opus model tiering and 70–90% token reduction.
