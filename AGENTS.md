# AGENTS.md

This file is a routing pointer for agentic IDEs (Claude Code, Cursor, Google Antigravity) and for Claude.ai. It tells the assistant which skills exist in this bundle and what their pipeline contract is.

## Bundle

**DhyutimaanRobotics** — autoresearch skill bundle for robotics and AI-in-robotics.

## Skills (load in this order when a robotics project is initiated)

1. **`skills/literature-survey-robotics/SKILL.md`** — produces `robotics-knowledge-base.md`
2. **`skills/robotics-problem-spec/SKILL.md`** — reads the knowledge base, produces `problem-spec.md`
3. **`skills/robotics-scaffold/SKILL.md`** — reads the spec, produces a runnable codebase + `outputs/verification.json` (validated against `skills/robotics-scaffold/references/verification.schema.json`)
4. **`skills/robotics-analysis-report/SKILL.md`** — reads `problem-spec.md` + `verification.json` + log files, produces `analysis-report.md`

## Pipeline contract

```
user query (+ "Indian context" trigger word, if any)
   │
   ▼
literature-survey-robotics ──► robotics-knowledge-base.md
   │
   ▼
robotics-problem-spec ──► problem-spec.md   ◄── (the contract for everything downstream)
   │
   ▼
robotics-scaffold ──► robotics_run/
                      ├─ outputs/verification.json    ◄── (inter-agent contract, schema-validated)
                      ├─ outputs/training_log.csv
                      ├─ outputs/eval_log.csv
                      ├─ outputs/safety_log.csv      (HW only)
                      └─ outputs/latency_log.csv     (if runtime measured)
   │
   ▼
robotics-analysis-report ──► analysis-report.md
```

`verification.json` is the non-negotiable inter-agent contract — a literal JSON Schema lives at `skills/robotics-scaffold/references/verification.schema.json`. The Analyst is adversarial by design.

## Triggers

- Any robotics/robot-learning question routes through these skills.
- The literature-survey skill recognizes **"Indian context"** as a trigger word that changes the framing of every downstream step.

## IDE notes

- **Claude Code**: native runtime. Install by copying `skills/*` into `~/.claude/skills/` (see top-level `README.md` for the one-liner). Skills then auto-load via `available_skills`.
- **Claude.ai**: invoke skills via reference to `SKILL.md` files in conversation, or upload the bundle's tarball. Scaffold step depends on file-creation support.
- **Cursor / Google Antigravity**: load the relevant `SKILL.md` as a system / rules file. The pipeline contract is identical.
