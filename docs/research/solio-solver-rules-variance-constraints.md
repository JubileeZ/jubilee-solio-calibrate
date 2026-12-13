# Quantitative Justification for Solio Planner Rules & Variance Constraints

## 1. Executive Summary & Problem Formulation

Deterministic Mixed-Integer Linear Programs (MILP) optimize team selection and transfer pathways by maximizing total expected points across a finite planning horizon:

$$\max \sum_{t=1}^{T} \sum_{i \in \text{Squad}} x_{i,t} \cdot \widehat{xP}_{i,t} - \sum_{t=1}^{T} c_{\text{hit}} \cdot H_t$$

While mathematically optimal under the assumption that $\widehat{xP}_{i,t}$ represents true expected value with zero variance, deterministic solvers suffer in practice from the **Optimizer's Curse**:
1. **Selection Bias on Upper Estimation Errors**: An optimizer systematically over-selects assets whose point estimates are inflated by positive estimation error $\epsilon_i > 0$, because $\max_i (\mu_i + \epsilon_i) > \max_i \mu_i$.
2. **Zero-Variance Assumption**: Point estimates ignore estimation variance ($\sigma_{\epsilon} \approx \pm 1.5 \text{ to } 2.5 \text{ pts/GW}$).
3. **Zero-Covariance Assumption**: Standard linear objectives treat player returns as mutually independent, completely ignoring cross-player covariance $\text{Cov}(X_i, X_j)$.

Without user-specified strategic constraints, deterministic solvers exhibit three distinct operational failure modes:
1. **Horizon Overfitting (Noisy Hits)**: The solver takes a $-4$ hit for a marginal $+4.3\text{ xP}$ edge over 5 gameweeks ($+0.06\text{ xP/GW}$ net). In reality, single-week injury surprises, benchings, or normal estimation noise wipe out multi-week edges with probability $> 60\%$.
2. **The Bimodal xMins Trap**: Fractional minutes projections (e.g. $60\text{ xMins}$) are modeled as linear points. Real returns are bimodal: an asset starts ($75\text{–}85\text{ mins}$) or makes a 10-minute cameo ($1\text{ pt}$), instantly destroying clean sheet equity and blocking automatic bench substitutions.
3. **Tail-Risk Covariance**: Tripling up on defenders from a single club maximizes joint clean sheet upside, but creates severe downside concentration: a single conceded goal wipes out 12 points across 3 players simultaneously ($\text{Cov}(CS_i, CS_j) \approx 1.0$).

---

## 2. Solio Sentence Builder: Constraint Mechanics

In the Solio web planner UI, rules are defined using a structured sentence builder combining **Actions** (`own`, `start`, `bench`, `buy`, `sell`, `captain`, `take hit`, `roll transfer`, `carry ITB`), **Filters** (`position`, `club`, `projected mins/pts`, `price`, `ownership/EO`, `cross-play`), and **Constraint Modifiers**:

| Constraint Type | Solio Keyword | Mathematical Formulation | Operational Role |
|:---|:---|:---|:---|
| **Hard Constraint** | `Must` / `Must not` | $g(x) \le b$ (strict inequality, zero slack) | Invariant boundary. Infeasible solutions are pruned from the branch-and-bound tree. |
| **Soft Constraint** | `Prefer to` / `Prefer not to` | $\text{Objective} - \lambda \cdot s$, subject to $g(x) - s \le b$, $s \ge 0$ | Slack penalty $\lambda \in [0.1, 5.0\text{ pts}]$. Broken only if upside exceeds $\lambda$. |

---

## 3. Audit of Common Rule Configurations

| Strategy / Rule | Solio Builder Syntax | Quantitative Verdict | Optimal Adjustment | Rationale |
|:---|:---|:---|:---|:---|
| **Defensive Stack Cap** | `Prefer to start at most 2 DEF/GKP from each club` | **Keep as `Prefer`, default `1.2 pts`; waive on Free Hit when supported** | Cap at 2 starting DEF/GKP per club | A $1.2\text{ pt}$ hurdle guards against defensive tail risk without forcing sub-optimal benchings. FPL F3 also waives this cap on Free Hit. |
| **Transfer Hit Policy** | `Prefer not to take hit in each GW` | **Keep Solio soft friction at `1.8 pts`; add max 2 paid hits/GW if supported** | Never hard-block all hits; cap at 2 only when sentence builder supports hit counts | FPL F3 allows at most 2 Strategic hits/GW and keeps `1.8` horizon-scaled friction. Solio's `1.8 pt` rule is a separate UI coefficient; do not present it as the same horizon-scaled hurdle. |
| **Starter xMins Floor** | `Prefer not to start players projected under 65 mins` | **Use `65 mins` threshold; approximate with up to `4.0 pts` per affected starter only if Solio penalty units are per player** | Prefer a soft threshold over a hard block when supported | FPL F3 applies a linear risk ramp from `35–65m`, up to `4.0 pts` per starter, including starting GKs. Solio's soft-rule slack units may differ; a flat soft rule is only an approximation. Do not set `4.0` per minute of slack. |
| **Outfield Bench Cover** | `Prefer to own at least 11 outfield players projected over 65 mins` | **Set total to `11`, exclude GKP; add positional minima `DEF 4 / MID 3 / FWD 2` when supported** | Replace all-player `12` count with outfield `11` | FPL F3 counts weighted outfield cover over `35–65m` and adds position-specific `min+1` protection. A hard `>65m` Solio count is stricter and only an approximation. |

---

## 4. Covariance Asymmetry: Defending vs Attacking

A fundamental distinction in FPL portfolio construction is the mathematical asymmetry between defensive covariance and attacking covariance:

### Defensive Covariance (Step-Function Risk)
Clean sheet returns are strictly coupled binary step-functions:
$$CS_{\text{club}} \in \{0, 1\}$$
The first opposition goal destroys $100\%$ of clean sheet equity across all started defenders simultaneously:
$$\text{Cov}(CS_i, CS_j) \approx \text{Var}(CS) > 0 \quad \text{for } i, j \in \text{Defenders of Club } C$$
Starting 3 defenders from the same club converts an independent portfolio into an all-or-nothing lottery.

### Attacking Covariance (Positive Synergy in Routs)
Unlike defense, goals scored are non-binary counting processes ($G \in \{0, 1, 2, \dots\}$). When an elite attack (e.g. Arsenal, Liverpool, Man City) scores 3+ goals:
1. **Assister-Scorer Coupling**: An assist from player $A$ directly correlates with a goal for player $B$.
2. **Bonus Point Concentration**: Multiple attackers from the winning team absorb the 3, 2, and 1 bonus points.
3. **Compound Upside**: When high goal volume occurs, individual attacking expectations are positively correlated ($\text{Cov}(G_i, G_j) > 0$).

**Guideline**: **Never hard-cap attacking triple-ups on elite teams.** Apply a soft cap (`Prefer to start at most 2 MID or FWD from each club` worth `0.8–1.0 pts`) strictly filtered to mid-table/low-xG clubs, or apply a minimal $0.5\text{ pt}$ global penalty purely to diversify near-even xP alternatives.

---

## 5. Cross-Play (Attacker vs Defender) Mathematical Analysis

Many managers instinctively apply Solio's **cross-play penalty** (penalizing starting an attacker against one's own defender or goalkeeper).

**Quantitative Finding**:
$$\mathbb{E}[X_{\text{attacker}} + X_{\text{defender}}] = \mathbb{E}[X_{\text{attacker}}] + \mathbb{E}[X_{\text{defender}}]$$
By linearity of expectation, cross-play **does not reduce expected points**. 

Furthermore, because $\text{Cov}(G_{\text{attacker}}, CS_{\text{defender}}) < 0$, starting an attacker against your defender creates negative covariance, which **reduces total gameweek variance and raises your scoring floor**:
- If the match ends $0–0$, your defender collects $6\text{ pts}$.
- If the match ends $3–1$ with your attacker scoring, your attacker collects $6\text{–}10\text{ pts}$.

**Recommendation**: **Do not enable Solio's cross-play penalty.** Penalizing cross-play lowers expected points while artificially increasing variance.

---

## 6. Recommended Solio Baseline — F3-Aligned Approximation

Use following five rule groups in Solio web planner sentence builder. These are external-UI recommendations mapped to FPL-Jubilee-Ascent [ADR 0081](https://github.com/JubileeZ/FPL-Jubilee-Ascent/blob/main/docs/adr/0081-strategic-arm-f3-outfield-cover-gk-risk-and-chip-waivers.md), not a copy of local solver controls. Solio builder syntax, soft-rule units, and chip conditions may differ; apply only mappings supported by the UI and label any fallback as an approximation.

```
1. Hit Friction and Hit Count
   Prefer not to -> take hit -> in each GW -> worth up to 1.8 pts
   If supported: Must not -> take more than 2 hits -> in each GW
   Keep Solio's 1.8 pt coefficient as its own setting. FPL F3 scales 1.8 by horizon;
   Solio's value is not an equivalent effective hit hurdle.

2. Starter xMins Floor
   Prefer not to -> start -> players -> projected under 65 mins
   Use up to 4.0 pts per affected starter only if Solio charges per player.
   FPL F3 uses a linear 35–65m ramp, max 4.0 pts per starter, including starting GKs;
   Solio's closest soft rule is approximate. Avoid 4.0 per minute of slack.

3. Outfield Bench Cover
   Prefer to -> own -> at least 11 outfield players -> projected over 65 mins -> worth up to 1.5 pts
   Exclude GKP. This >65m count is stricter than FPL's weighted 35–65m cover.
   Add positional cover when supported: DEF >= 4, MID >= 3, FWD >= 2.
   Bench Boost: waive bench cover, while retaining starter risk for all 15 scoring spots.
   Free Hit: use outfield >= 11 soft cover at 0.5 pts, waive positional cover.
   If chip-aware rules are unavailable, state that manual chip handling is required.

4. Defensive Stack Limiter
   Prefer to -> start -> at most 2 -> defenders or goalkeepers -> from each club -> worth up to 1.2 pts
   Free Hit: waive the cap when supported.

5. Goalkeeper Transfer Friction
   Prefer not to -> buy -> goalkeepers -> worth up to 1.5 pts
   Waive on Wildcard/Free Hit and next GW if no owned GK projects >= 65 mins, when supported.
```

Also keep attacking and cross-play guidance from Sections 4–5: do not hard-cap elite attacking triple-ups; do not enable Solio's cross-play penalty. Solio conditions unavailable in the sentence builder require manual handling; do not imply exact F3 parity.

---

## 7. Relationship to Sibling Repository `fpl-jubilee-ascent`

- **`jubilee-solio-calibrate`**: Calibrates venue-neutral team ratings (`Goals`, `Goals Conceded`) and empirical Home Advantage Factor ($h$). Output CSVs and Home Advantage parameters are uploaded to external Solio web planner UI. This note recommends UI settings only; it does not implement a squad solver.
- **`fpl-jubilee-ascent`**: Sole owner of local MILP transfer planning (`open-fpl-solver`, `commands.solve`). ADR 0081 owns exact F3 Strategic behavior. This Solio mapping is not a guarantee of parity: Solio may lack horizon-scaled hit friction, linear starter-risk ramps, outfield/positional cover semantics, GK risk, or chip waivers.
