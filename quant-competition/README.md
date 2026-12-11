# Quant Competition Skills

A small subset of this library picked for equity market neutral research and tabular
cross-sectional ranking competitions (DataCrunch, Numerai-style tournaments): many eras,
anonymised features, a rank-correlation score, and a leaderboard that rewards out-of-sample
stability more than in-sample fit.

The three skills are verbatim copies of the upstream versions. Their `SKILL.md` files are
unmodified, so they can be diffed against upstream and refreshed later. The Autoresearch skill is
left out on purpose, because it runs an unattended loop that does not suit round-by-round
competition work.

| Skill | Upstream source | Stage |
|-------|-----------------|-------|
| [brainstorming-research-ideas](brainstorming-research-ideas/SKILL.md) | `21-research-ideation/brainstorming-research-ideas` | Choosing the next direction |
| [creative-thinking-for-research](creative-thinking-for-research/SKILL.md) | `21-research-ideation/creative-thinking-for-research` | Getting unstuck on a plateau |
| [rigor-reviewer](rigor-reviewer/SKILL.md) | `22-agent-native-research-artifact/rigor-reviewer` | Reviewing a result before submitting |

## Which skill at which stage

**1. After EDA or after a round's results: `brainstorming-research-ideas`.**
Use it to turn a findings write-up into a ranked list of next experiments. The frameworks that
pay off most for ranking competitions:
- *What Changed?*: what differs between the eras where the model scores well and badly
  (regime shifts, feature drift, target definition).
- *Failure Analysis and Boundary Probing*: start from the worst eras, feature groups or
  leaderboard drops, not from the mean score.
- *The Simplicity Test*: before a new model, check that a linear or rank-averaged baseline
  doesn't already capture the effect.
- The Diverge, Converge and Refine workflow gives you a short list of candidate ideas with a stated
  expected effect and a kill criterion for each.

**2. When gains stall: `creative-thinking-for-research`.**
Use it when the usual moves (more features, another GBDT sweep, more blending) stop
helping. Useful ways to reframe the problem:
- *Problem Reformulation*: regression vs. per-era ranking vs. classifying the tails; predicting the
  target vs. predicting the residual after neutralisation.
- *Analogical Reasoning*: borrow from recommender ranking (listwise losses), domain
  adaptation (era as domain), or robust optimisation (worst-era objective).
- *Constraint Manipulation*, *Negation and Inversion*: drop or invert an assumption
  (e.g. "features are i.i.d. across eras") and see what the method then needs to do.

**3. Before trusting a result or submitting: `rigor-reviewer`.**
The skill is written for Agent-Native Research Artifacts and expects an ARA directory
(`PAPER.md`, `logic/claims.md`, `logic/experiments.md`, `trace/exploration_tree.yaml`, ...).
For competition work, you can either set up a minimal version of that layout for a round, or
tell the agent to apply the six review dimensions to a findings document directly. The
dimensions map closely onto the usual ways a backtest result fails:

| Dimension | Competition reading |
|-----------|---------------------|
| D1 Evidence Relevance | Does the CV metric actually match the leaderboard metric (per-era Spearman, top/bottom-k)? |
| D2 Falsifiability | Was a "this idea is dead if..." threshold set *before* running? |
| D3 Scope Calibration | Is a gain claimed from one fold or seed, or a few eras, presented as general? |
| D4 Argument Coherence | Does the story from diagnosis to fix to improvement hold together? |
| D5 Exploration Integrity | Are the failed variants recorded, so the number of trials (and selection bias) is visible? |
| D6 Methodological Rigor | Purged or embargoed era splits, no target or future leakage, seeds, baselines, ablations. |

## Suggested loop for one round

- [ ] Write up the round's results (scores per era, what changed, leaderboard position).
- [ ] Run `brainstorming-research-ideas` on the write-up and keep 2 or 3 ideas, each with a kill criterion.
- [ ] If none look promising, run `creative-thinking-for-research` to reframe the problem.
- [ ] Run the experiments with era-aware CV.
- [ ] Run `rigor-reviewer` on the findings, and fix every Critical or Major issue before submitting.

## Installing

Copy one skill folder (or all three) into your agent's skills directory, for example
`~/.claude/skills/`. The folder names and frontmatter `name` fields are the same as
upstream, so don't install the same skill twice, once from here and once from its numbered category.

These copies are excluded from `scripts/check-inventory.sh`, so the documented counts
(98 skills, 23 categories) still describe the upstream library.
