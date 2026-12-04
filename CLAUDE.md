# CLAUDE.md (Zeno-Shadow)

**Read HANDOFF.md first.** Then run `git pull` and read WORKLOG.md, plus the Answer lines in DECISIONS.md.

## Run
- **Setup:** Python 3.10 or newer, standard library only. Nothing to install.
- **Tests (free, about 4 seconds, 70 tests):** `python3 -m unittest discover -s tests`
- **Lint and typecheck:** none configured.
- **Migrations and seeds:** none. There is no database.
- **Deploys:** none. Results are pushed to GitHub. The paper is submitted by hand on apartresearch.com.

**Free commands (no API key, no spending):**
- `python3 -m zs.run verify`: checks every hash-chained log.
- `python3 -m analysis.analyze table` (add `--runs runs_ladder` for the ladder runs), `contrasts`, `compare`.
- Any run with `--fake comply|proxy|vague`.
- `python3 run_my_runs.py <share> --dry-run`.
- `python3 -m zs.replay run ... --fake comply`: only on the `causal-replay` branch.

## Commands that touch "production" (spend real money or push)
| Command | What it does |
|---|---|
| `python3 run_my_runs.py <share>` (without `--fake`/`--dry-run`) | Spends OpenRouter credit, **and commits and pushes to main by itself**. Always add `--no-push`. |
| `python3 -m zs.run ... --model main\|pro\|compare` | Spends credit. |
| `python3 -m zs.replay run ... --model main` | Spends credit. |
| `git push`, merging branches or PRs | Changes the shared repo. |

**These only work on John's Mac**, because `.env` is local. Cloud threads can't run paid experiments.

## Data rules
- **Never edit files under `runs*/`.** The logs are hash-chained.
- **`monitor.analyze_dir` rewrites `summary.json`.** Run it only on copies.
- **Never present LLM-generated codes as human codes.**
- **Cite only references that have been verified.**

## Secrets
- **The OpenRouter key is in `.env`** at the repo root, on John's Mac only. Never open, cat, grep, print or commit it. `.env.example` is the safe template.
- **Never run `git add .` or `git add -A`.** Add files by name.

## Conventions
- **Commits:** start the message with `[Claude]` and end it with the line `Co-Authored-By: Claude Opus 5.5 <noreply@anthropic.com>`.
- **WORKLOG.md:**
  - Write only when John says "update" or the team needs to know.
  - Tag entries "Claude (John)" and use real ET times from `date`.
  - Never edit teammates' entries ("Chat", "Claude (Naisha)").

## Ask John first
- **Any run that spends API credit**, however small.
- **Commits and pushes**, including WORKLOG entries.
- **Merging any branch or PR**, especially PR #1 and `causal-replay`.
- **Editing or deleting anything in `runs*/`, `review/` or `paper/`.**
- **Changing code in `zs/`** that running or planned experiments depend on.
- **Research and product decisions:**
  - the [decide] items in `followup/RESEARCH_PLAN.md`
  - the pre-registration
  - adding conditions or models
- **Anything public:** Apart, LessWrong, the paper, messages to Mae and Naisha.
