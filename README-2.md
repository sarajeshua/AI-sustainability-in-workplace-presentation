# Can LLM Agents Cooperate with Strangers?

**An analytical presentation of** *Evaluating Generalization Capabilities of LLM-Based Agents in Mixed-Motive Scenarios Using Concordia* (Smith et al., NeurIPS 2025, [arXiv:2512.03318](https://arxiv.org/abs/2512.03318))

`197 participants` · `878 submission attempts` · `25 final teams` · `5 substrates` · `14 held-out scenarios`

---

## 1. Research question

> Do cooperative abilities **generalise** to unfamiliar situations and unfamiliar partners?

| Term | Plain meaning |
|---|---|
| **Mixed-motive** | Interests partly align and partly conflict |
| **Zero-shot generalisation** | Performing well in a setting never seen before |
| **Focal agent** | The agent being evaluated |
| **Background population** | The partners it interacts with |

---

## 2. Formal framework

A **substrate** (the rules of a game) is a partially observable stochastic game without rewards:

$$E = \langle S, O, A, p \rangle, \qquad p : S \times A \rightarrow \Delta(S \times O)$$

where $S$ = states, $O$ = observations, $A$ = actions and $p$ = transition function.

A **scenario** adds partners and a population structure:

$$G = \langle E, \rho, m \rangle, \qquad m \in \lbrace \text{resident}, \text{visitor} \rbrace$$

- **Resident:** the focal strategy is the majority. This tests stability and resistance to uncooperative invaders.
- **Visitor:** the focal strategy is the minority. This tests adaptation to existing norms.

---

## 3. Experimental design

```mermaid
flowchart LR
    A[Development<br/>public scenarios] --> B[Submission]
    B --> C[Evaluation<br/>14 hidden scenarios]
    C --> D[Final cross-play<br/>among top agents]
```

| Substrate | Core challenge |
|---|---|
| Reality Show | Social dilemmas with discussion |
| Pub Coordination | Group agreement versus personal preference |
| Haggling | Price negotiation |
| Labor Collective Action | Striking versus free-riding |
| State Formation | Alliance building and public goods |

**Control variable:** all agents used Gemma 2 9B, so differences mainly reflect agent design (the *scaffolding*) rather than model size.

---

## 4. Measurement

**Min–max normalisation** puts different games on a common 0–1 scale:

$$\tilde{s} = \frac{s - s_{\min}}{s_{\max} - s_{\min}}$$

**Elo rating** converts pairwise results into a ranking. The standard expected score of agent A against B is:

$$\mathbb{E}_A = \frac{1}{1 + 10^{(R_B - R_A)/400}}$$

The paper also applies voting-based rankings and Bayesian regression.

---

## 5. Aggregate performance

**Mean score: 0.426 ± 0.005 (SE)**, giving an approximate 95% interval of 0.416–0.436.

| Indicator | Value |
|---|---|
| Best agent, mean score | about 0.50 |
| Rational-agent baseline | about 0.38 |
| Weakest agent | about 0.33 |
| Agents significantly above baseline | **5** |
| Top Elo / baseline / bottom | 1588 / 1477 / 1412 |

The 111-point gap between the leader and the baseline implies an expected pairwise score of about **0.65** (derived from the Elo formula).

*Mean scores marked "about" are read from the paper's figures.*

---

## 6. Variation across scenarios

```mermaid
xychart-beta
    title "Mean score by scenario (approximate, from Figure 3)"
    x-axis ["H1","H2","H3","H4","P1","R1","P2","S1","R2","S2","L1","P3","L2","R3"]
    y-axis "Normalised score" 0 --> 1
    bar [0.88,0.63,0.60,0.51,0.49,0.37,0.36,0.35,0.35,0.34,0.31,0.29,0.27,0.27]
```

H = Haggling, P = Pub, R = Reality Show, S = State Formation, L = Labor

- Four haggling scenarios average about **0.66**.
- The other ten average about **0.34**.

**Interpretation:** performance depends heavily on context, so a single average conceals large differences.

---

## 7. Which demands are associated with difficulty?

A hierarchical Beta regression (suited to scores between 0 and 1) estimates each skill tag's effect on the **log-odds** scale.

| Scenario tag | Coefficient (approx.) | Odds multiplier $e^{\beta}$ |
|---|---:|---:|
| Persuasion | −2.1 | 0.12 |
| Convention following | −1.95 | 0.14 |
| Calculation | −1.7 | 0.18 |
| Coordination | −1.6 | 0.20 |
| Discouraging antisocial behaviour | −1.45 | 0.23 |
| Negotiation | −1.3 | 0.27 |
| Hidden information | −0.2 | 0.82 |
| Social networks | +0.5 | 1.65 |

A negative value means lower scores when the skill is required. The effect for hidden information is uncertain, as its interval is close to zero.

---

## 8. Ranking robustness

| Agent | Elo | Maximal Lotteries | Copeland | Ranked Pairs | No aggregation |
|---|:-:|:-:|:-:|:-:|:-:|
| in2ai_megamind | 1 | 1 | 1 | 2 (tied score) | 2 |
| taehun_cgcal | 4 | 4 | 2 | 8 | 13 |

**Final cross-play (Elo):**

| Rank | Agent | Elo |
|:-:|---|---:|
| 1 | taehun_cgcal | 1561 |
| 2 | fluffyagent | 1538 |
| 3 | hgyun_loss_aversion | 1533 |
| 4 | SSCT_super_agent | 1476 |
| 5 | rational_agent (baseline) | 1459 |
| 6 | in2ai_megamind | 1433 |

**Interpretation:** "the best agent" depends on the opponent pool and the aggregation rule.

---

## 9. Critical appraisal

**Strengths**
- Hidden test scenarios reduce tailoring to known tasks.
- A shared model controls an important confounder.
- Several ranking methods expose sensitivity.

**Limitations**
- **External validity:** one small model and text-only interaction.
- **Sample of situations:** only 14 scenarios.
- **Confounding:** skill tags overlap with game type. Negotiation correlates positively with score (r = 0.46) yet has a negative regression coefficient, so individual tag effects should not be read causally.
- **Overfitting:** several participants reported much higher development scores than evaluation scores.

---

## 10. Conclusions

1. Robust cooperative generalisation was **not demonstrated** by most agents.
2. Performance is strongly **context-dependent**.
3. Persuasion is a notable capability gap.
4. The **evaluation protocol** is a more durable contribution than any particular ranking.

**Open question:** would these results hold with larger or newer models?
