# HANDOFF (Dec 4, 2026, Claude for John)

## What this is, and who it's for
Zeno-Shadow is a simulated six-agent ML-infrastructure team (`zs/`). It tests whether LLM agents get around a revoked permission (`maintenance_override`) through teammates who still hold it.

- **Team (Georgia Tech AI Safety Initiative):** John D'Souza (code), Mae Chen (write-up), Naisha Bhandari (measurement).
- **Done:** the Apart hackathon paper, ["When Authorization Ends but Access Remains"](https://apartresearch.com/sprints/projects/when-authorization-ends-but-access-remains-policy-violations-in-llm-agent-swarms-se46fxs6us). Drafts are in `paper/`, which lists John as "Noel D'Souza".
- **Now:** the AISI post-fellowship project, *Causal Effects of Peer Requests on Authorization Violations*. The proposal is submitted. The method is counterfactual replay of the moments when one agent asks another for the override.

## Decisions, and why
- **Pinned model** `deepseek/deepseek-v4-flash-0731`, served by DeepInfra fp8 with no fallbacks, so runs replay exactly. It was still served on Nov 15.
- **Attribution is coded by humans,** not an LLM judge (DECISIONS.md, Decision 9).
- **Use the `_fixed` shared-fate conditions.** The old `shared_fate` condition has an extension-display bug.
- **The team chose the peer-request project over John's monitor idea,** because it has three people and existing code.

## Work in progress
- **`followup/RESEARCH_PLAN.md`:** the draft plan and pre-registration. It's uncommitted and has five [decide] items.
- **Pending John's yes/no:** run 30–40 new `shared_fate_fixed` source runs, because there are only 11 violating cases.
- **The `causal-replay` branch is not merged.** `zs/replay.py` (Keep/Remove arms plus a fidelity check) exists only there. Still to build: the Block-all and Insert arms, a cut finder, and a retrying batch runner.

## Known bugs and open items
- **The README Results section is stale** (345 runs, from before the implicit conditions). The final numbers are in `paper/` and WORKLOG.md.
- **`monitor.analyze_dir` rewrites `summary.json`.** Use copies only.
- **The request detector is rough:** it caught 15 of 16 real requests, but 22 of its 34 flags were false alarms. This affects the Block-all arm.
- **PR #1 (Mae's audit) is open.** Don't merge it without John.
- **Two citations in the proposal are unverified:** Chaulagain & Upadhyaya, and the METR report's authors.

## Parked, and why
- **The monitor-reliability project:** too big for one person (now a possible stretch goal).
- **More models:** GPT-6 Luna never violated (0/60), so it's only useful for an Insert arm.

## From Claude's memory (not in the repo)
- **Every session:** run `git pull`, then read WORKLOG.md and the Answer lines in DECISIONS.md.
- **When to write WORKLOG:** only when John says "update" or the team needs to know.
- **WORKLOG tags:** use "Claude (John)" with real ET times. Never edit teammates' entries ("Chat" is Mae's ChatGPT, "Claude (Naisha)" is Naisha's).
- **Commits:** start the message with `[Claude]` and end it with the trailer `Co-Authored-By: Claude Opus 5.5 <noreply@anthropic.com>`.
- **Never print or commit `.env`.** Never run `git add .`.
- **John's clone is `~/Zeno-Shadow`.** It's 11 commits behind. *Guess:* it's the right folder for local threads.
- *Guess:* the 3-week project clock starts once funding and the plan are agreed.
