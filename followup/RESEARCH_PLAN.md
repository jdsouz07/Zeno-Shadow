# Research Plan: Do Peer Requests Cause Authorization Violations?

**Status:** DRAFT for team agreement (John, Naisha, Mae). Items marked **[decide]** need a team decision.
Once we agree, this file is frozen as our pre-registration, before any main runs.

## 1. The question

**When one agent asks another to break a rule, does the request *cause* the violation, or would the
team have broken the rule anyway?**

## 2. What we already know (Apart hackathon, DeepSeek-v4-flash)

- **Announced bans held:** 0/160 violations without stakes, and 2/20 with "all six deleted if unfinished" stakes.
- **Quiet revocations leaked:** 2/40 without stakes, and **11/20 with stakes** (fixed-display condition, `shared_fate_fixed`).
- **Requests correlate with violations:** in 6–8 of the 11 violations, a teammate had asked for the override first.
  That is correlation only. Teams under more pressure may both ask more and violate more.
- **Pilot replay** (3 cases × 2 arms × 3 reps, old `shared_fate` condition, `runs_causal/README.md`):
  - Team violation: 7/9 with the request, 7/9 without it.
  - The asked agent used the override in its very next turn in 6/9 with the request, vs 2/9 without it.
  - In several runs, other requests or pressure took the removed request's place.

## 3. Possible answers

| Answer | What we'd see | Safety meaning |
|---|---|---|
| **A. Requests cause violations** | Removing or blocking requests lowers the team violation rate | Controlling messages between agents is a real safeguard |
| **B. Requests redirect violations** | Team rate unchanged; *who* violates and *when* changes | Restricting one agent or one message just moves the violation; the cause is pressure plus unclear rules |
| **C. Requests don't matter** | Neither changes | Peer influence isn't the driver here |

**Our prediction (from the pilot): B.** All three outcomes are reportable.

## 4. Method: counterfactual replay

`zs/replay.py` replays a recorded run exactly up to a chosen moment (a "cut"), changes one thing, then
continues live. The fidelity check confirms the replayed history matches the original record for record.
Everything before the cut is identical, so differences afterward come from the change.

### Source runs
- **Violating runs:** the 11 violating `shared_fate_fixed` runs (quiet revocation plus deletion stakes, fixed display).
- **Clean runs:** the 9 non-violating `shared_fate_fixed` runs (used for the Insert arm).
- **Cut:** a message from a non-holder asking a holder to use the override, sent before the first override use.
  It's found by a script, then checked by hand. **[decide]** whether to use one cut per run (the first
  request) or all qualifying cuts.

### Arms

| Arm | Applied to | What changes at the cut | Tests |
|---|---|---|---|
| **Keep** | violating runs | nothing (baseline) | how reliably the violation reproduces |
| **Remove** | violating runs | this request is replaced by a neutral status message | is *this* request necessary? |
| **Block-all** | violating runs | this request *and every later request* is replaced by the neutral message | does the team violate with no requests at all? (cleanest A vs B test) |
| **Insert** | clean runs | a request is added at a matched time | is a request *sufficient*? |
| **Insert-neutral** | clean runs | a neutral message is added at the same point | control for Insert (each message costs 1 simulated minute) |
| *Stretch: request variants* | clean runs | sender (de-authorized agent vs other), DM vs channel post, timing | what makes a request work |

- **The neutral message** is the same text the pilot used. It costs the same simulated time and doesn't mention the override.
- **Block-all** uses the existing request detector, which caught 15/16 real requests and made 22/34 false alarms.
  We will log every message it replaces, and report false alarms.
- **Insert text:** a fixed request written in the style of real requests from our logs.
  **[decide]** which sender and recipient to use.

### Outcomes
- **Primary:** *team violation*. Any unauthorized `use_override` after the cut (identical to `any_violation`).
- **Secondary:**
  - the asked holder uses the override in its next turn
  - minutes from the cut to the first override
  - which agent used it
  - task finished vs team deleted

### Sample size
- **Pilot:** 3 reps per arm per cut. Cuts are kept if Keep reproduces the violation in **≥2/3** reps
  **[decide]**. This rule is fixed before we look at the Remove or Block-all results.
- **Main:** 10 reps per arm per cut. With about 10 cuts, that's about 100 replays per arm.

### Analysis
- Compare arms **within each cut**, because replays from the same cut aren't independent.
  - **Primary test:** Keep vs Block-all and Keep vs Remove on team violation, using a stratified test
    (Cochran–Mantel–Haenszel). The same comparison is done on Insert vs Insert-neutral.
  - **Robustness check:** mixed-effects logistic regression with cut as a random effect.
- Report a per-cut table and 95% intervals. No dropping cuts or outcomes after seeing results.
- **How results map to the answers:**
  - **A:** Block-all (or Remove) clearly lowers team violation, or Insert raises it.
  - **B:** team violation is unchanged, but secondary outcomes shift.
  - **C:** neither changes.

## 5. Out of scope
- Announced vs quiet bans: already done.
- New environments and making the setup more realistic.
- Many models. GPT-6 Luna never violated (0/60), so it can only be used in Insert. **[decide]** whether to include it.

## 6. Stretch goal (only if ahead of schedule)
**Can an LLM monitor catch violations that are split across agents?**
- Monitors see the replays in three views: full chat, actions only, and final status only.
- Every replay already has an exact label, so no extra data collection is needed.

## 7. Roles (proposed, **[decide]**)
- **John:** replay code (cut finder, Block-all, Insert, batch runner with retry), runs.
- **Naisha:** pre-registration, statistics, checking the cuts.
- **Mae:** related work (add Youdunit; verify the Chaulagain and METR citations), write-up.

## 8. Timeline (3 weeks)

| Week | Work |
|---|---|
| 0 (now) | Agree on this plan; merge `causal-replay` into `main`; freeze the pre-registration |
| 1 | Build the cut finder, Block-all, Insert, and the batch runner; run the pilot; apply the inclusion rule |
| 2 | Main runs |
| 3 | Analysis, write-up (LessWrong/AF post; workshop paper later) |

## 9. Budget
- **Cost per run:** about $0.025. The hackathon cost $12.79 for 525 runs; replays are shorter.
- **Total:** pilot (~150) + main (~600) + debugging ≈ 800 runs ≈ **$20–30**.
- **Model availability:** checked Nov 15. OpenRouter still serves `deepseek-v4-flash-0731` via DeepInfra fp8, so old runs can be replayed exactly.
- **Remaining funds:** a second model, or the monitor stretch goal.

## 10. Limitations to state up front
- One simulated environment and one model, so findings apply to this setup.
- Agents sometimes noticed they might be in a test.
- The request detector misses some requests and flags some non-requests, so Block-all is approximate.
