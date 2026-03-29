# Sparse Conditional Orderings and the Learnability Limits of VNM Utility
## A Complete Research Specification for Development with Claude Code

---

## 1. Project Overview

### 1.1 Core Claim

Von Neumann-Morgenstern utility theory requires agents to possess a **complete, transitive preference ordering** over all outcomes in the outcome space. This paper argues that this completeness requirement is not merely behaviorally unrealistic — it is **statistically unachievable** by any learning system operating in high-dimensional, expanding outcome spaces.

The argument is structural, not psychological. We do not claim agents are irrational. We claim that the VNM completeness axiom requires an object — a complete preference ordering over a high-dimensional expanding outcome space — whose **sample complexity exceeds any realistic observation rate** above a computable threshold. The axiom violation is a consequence of the geometry of the learning problem, not a cognitive failure.

This parallels and generalizes the Ellsberg paradox's challenge to Savage's Sure Thing Principle. Ellsberg showed that rational agents cannot form complete probability assignments over ambiguous events. We show that rational agents cannot form complete preference orderings over high-dimensional expanding outcome spaces. Both failures have the same root: the completeness axiom requires a defined response to situations the agent has never encountered and cannot have learned from.

### 1.2 The Sparse Conditional Ordering

What learning agents actually converge to is a **sparse conditional ordering (SCO)**: a partial preference order over encountered outcomes, extended by a sparse set of conditional rules that apply in recognized contexts. Formally:

- A set of directly learned pairwise preferences from observed comparisons
- A set of conditional rules of the form: *if context C then x ≻ y*
- Genuine incompleteness over unencountered outcome pairs — not indifference, but undefined preference

The SCO is not a deficient version of VNM utility. It is the correct representation of what preference data actually contains and what a learning system can actually recover.

### 1.3 Why This Matters

**For decision theory:** The VNM representation theorem is an existence result, not a learnability result. We show these come apart. A utility function may exist in a mathematical sense while being unlearnable from any finite sample in an expanding environment.

**For economics:** This provides a decision-theoretic foundation for bounded rationality that is grounded in statistical learning theory rather than psychology. Agents with SCOs are not irrational — they are correctly calibrated to what they can learn.

**For ABM methodology:** The standard objection to agent-based models is that agents should be rational expected utility maximizers. Our result shows that in high-dimensional reflexive markets, SCO agents are the theoretically correct specification, not a behavioral concession.

**For financial markets:** Reflexive asset markets — where outcome spaces expand endogenously through new instruments, protocols, and correlation structures — satisfy the conditions under which our learnability result bites hardest. The Terra/UST collapse is a direct application.

---

## 2. Theoretical Framework

### 2.1 Setup and Notation

**Outcome space:** Let $\mathcal{X}_t$ denote the outcome space at time $t$, with $|\mathcal{X}_t| = N_t$. We allow $\mathcal{X}_t$ to be $d$-dimensional, where each outcome $x \in \mathcal{X}_t$ is characterized by $d$ attributes.

**Expansion rate:** The outcome space expands at rate $\varepsilon$: a fraction $\varepsilon$ of outcomes at time $t+1$ are novel — not present in $\mathcal{X}_t$. Formally, $|\mathcal{X}_{t+1} \setminus \mathcal{X}_t| = \varepsilon N_t$.

**Observation rate:** The agent observes $n$ pairwise comparisons per period, each revealing one bit of preference information.

**Preference ordering:** A complete preference ordering $\succ$ over $\mathcal{X}_t$ is a binary relation satisfying completeness and transitivity. The number of distinct pairwise comparisons required to specify it fully is $\binom{N_t}{2}$.

**Coverage:** Define the **coverage** $\kappa_t$ of the agent's learned ordering at time $t$ as the fraction of pairwise comparison pairs for which the agent has a defined preference:

$$\kappa_t = \frac{|\{(x,y) : x \succ y \text{ or } y \succ x \text{ is defined in agent's ordering}\}|}{\binom{N_t}{2}}$$

VNM completeness requires $\kappa_t = 1$ for all $t$. Our result characterizes when this is unachievable.

### 2.2 The Learnability Framework

We use a variant of PAC (Probably Approximately Correct) learning adapted to preference orderings in nonstationary environments.

**Classical PAC learnability (Valiant 1984):** A concept class $\mathcal{C}$ is PAC learnable if there exists an algorithm $A$ such that for any $\varepsilon, \delta > 0$, given $m \geq \text{poly}(1/\varepsilon, 1/\delta, \text{VC}(\mathcal{C}))$ examples, $A$ outputs a hypothesis $h$ satisfying:

$$\Pr[\text{error}(h) \leq \varepsilon] \geq 1 - \delta$$

**Our adaptation:** The concept being learned is a preference ordering (partial order) over an expanding outcome space. The concept class $\mathcal{C}_t$ at time $t$ consists of all complete orderings consistent with the $nt$ observations made up to time $t$. The relevant complexity measure is the VC dimension of $\mathcal{C}_t$.

**Key departure from classical PAC:** The target concept is nonstationary — the complete ordering the VNM agent would need expands as new outcomes appear. This places the problem in the **online learning with concept drift** framework, where the sample complexity required to maintain a given coverage level $\kappa$ may grow faster than the observation rate.

### 2.3 The Main Theoretical Result

**Theorem (Preference Learnability Bound):** Let $\mathcal{X}_t$ be a $d$-dimensional outcome space expanding at rate $\varepsilon > 0$, with agents observing $n$ pairwise comparisons per period. Let $\kappa^* \in (0,1)$ be the minimum coverage required for VNM completeness (formally, $\kappa^* = 1$). Then:

There exists a threshold $\varepsilon^*(n, d)$ such that:

- If $\varepsilon < \varepsilon^*(n, d)$: coverage converges to $\kappa^* = 1$ asymptotically. VNM completeness is achievable.
- If $\varepsilon > \varepsilon^*(n, d)$: coverage converges to $\bar{\kappa}(n, d, \varepsilon) < 1$ strictly. VNM completeness is unachievable regardless of agent rationality.

The threshold satisfies:

$$\varepsilon^*(n, d) = f\left(\frac{n}{\text{VC}(\mathcal{C}_t)}\right)$$

where $\text{VC}(\mathcal{C}_t)$ grows with $d$ and $N_t$.

**Corollary (VNM Incompatibility):** In any environment where $\varepsilon > \varepsilon^*(n, d)$, the VNM completeness axiom is violated in expectation for any agent learning preferences from pairwise comparisons. The violation is not a failure of rationality but a structural consequence of the sample complexity of the learning problem.

**Proof Strategy:**

1. Reduce preference learning to binary PAC learning: each pairwise comparison $(x \succ y?)$ is a binary classification problem over the product space $\mathcal{X}_t \times \mathcal{X}_t$.

2. Compute the VC dimension of the class of complete orderings consistent with $nt$ observations. This grows as $O(N_t \log N_t)$ with the size of the unexplored outcome space.

3. Apply the fundamental theorem of statistical learning: the sample complexity required to achieve coverage $\kappa$ with confidence $1-\delta$ is $\Omega(\text{VC}(\mathcal{C}_t) / \varepsilon^2)$ where here $\varepsilon$ is the approximation parameter.

4. Show that when the expansion rate exceeds the threshold, the VC dimension grows faster than $nt$, making coverage $\kappa = 1$ unachievable.

*Note for Claude Code: The exact VC dimension calculation for preference orderings over d-dimensional expanding spaces is the technical core. Consult Fürnkranz & Hüllermeier (2010) "Preference Learning" for existing results on VC dimension of ranking functions. The Natarajan dimension may be more appropriate than standard VC dimension for the multiclass ranking problem — this needs resolution.*

### 2.4 The Ellsberg-Savage Connection

**Savage's Sure Thing Principle** fails under the Ellsberg paradox because agents face **ambiguity** — they cannot assign probabilities to events whose likelihood is unknown. The failure is a completeness failure in probability space.

**Our result** shows VNM fails because agents face **novelty** — they cannot assign utilities to outcomes they have never encountered and whose comparison structure they have not learned. The failure is a completeness failure in outcome space.

**The unifying structure:** Both failures instantiate the same underlying problem — the completeness axiom requires a defined response to situations outside the agent's experience. Ellsberg attacks completeness over probability assignments. We attack completeness over outcome valuations. The learnability argument is the formal statement of why both failures are structural rather than behavioral.

**Formal bridge:** Let $\mathcal{U}$ be the class of utility functions consistent with an agent's observed choices, and $\mathcal{P}$ be the class of probability measures consistent with an agent's observed beliefs. Completeness requires $|\mathcal{U}| = 1$ and $|\mathcal{P}| = 1$. Ellsberg shows $|\mathcal{P}| > 1$ for ambiguous events. We show $|\mathcal{U}| > 1$ for novel outcomes in expanding spaces. Expected utility $E_P[u(x)]$ is then doubly incomplete: undefined probability and undefined utility over the relevant region of outcome space.

### 2.5 Sparse Conditional Orderings: Formal Definition

**Definition (Sparse Conditional Ordering):** A sparse conditional ordering $\mathcal{S}$ over outcome space $\mathcal{X}$ is a tuple $(\succ_D, \mathcal{R})$ where:

- $\succ_D$ is a partial order over directly observed comparison pairs $D \subseteq \mathcal{X} \times \mathcal{X}$
- $\mathcal{R} = \{(C_i, x_i \succ y_i)\}_{i=1}^k$ is a sparse set of conditional rules: *if context $C_i$ is recognized then $x_i \succ y_i$*
- For outcome pairs $(x,y) \notin D$ and no rule $C_i$ applies: preference is **genuinely undefined** (not indifferent)

**Key distinction from incomplete preferences (Bewley, Dubra-Maccheroni-Marinacci):** The incomplete preferences literature typically motivates incompleteness by axiom modification — relaxing completeness as a normative requirement. Our incompleteness is motivated by **learnability** — it is the correct representation of what a learning system can recover from finite data in an expanding environment. The incompleteness is epistemic, not normative.

**Key distinction from satisficing (Simon):** Simon's bounded rationality is motivated by computational constraints — agents satisfice because optimization is too costly. Our result is statistical — agents have incomplete orderings because the data required to complete them exceeds what the environment provides. The constraint is informational not computational.

**Approximation theory connection:** The class of VNM utility functions $\mathcal{U}_{VNM}$ is a function class mapping $\mathcal{X} \to \mathbb{R}$. The approximation theory question is: does $\mathcal{U}_{VNM}$ form a class that can approximate the behavior of SCO agents in reflexive markets?

**Claim:** The answer is no, in a PAC sense. For any $u \in \mathcal{U}_{VNM}$ and any SCO agent $\mathcal{S}$, the behavioral divergence $d(u, \mathcal{S})$ does not go to zero as the function class is enriched, because the divergence is concentrated in the undefined region of $\mathcal{S}$'s ordering — the region where the VNM agent's behavior is determined by the utility function but the SCO agent has no defined preference. The divergence is not a parameterization error but a domain mismatch.

*Note for Claude Code: This approximation theory claim needs formal development. The argument should use something like the covering number of $\mathcal{U}_{VNM}$ restricted to the undefined region of $\mathcal{S}$. This is the harder formal result and may be better as a proposition with a proof sketch rather than a full theorem in the first draft.*

---

## 3. Simulation Design

### 3.1 Overview

Two simulations are required:

1. **Stylized simulation:** Minimal agent-environment setup designed to make the theorem's predictions visible. Priority is transparency of mechanism over realism.

2. **Terra/UST application:** Full ABM calibrated to empirical data showing the same mechanism operating in a realistic reflexive market.

Both simulations should be implemented in Julia for performance and consistency with the existing research infrastructure.

### 3.2 Stylized Simulation

#### 3.2.1 Environment

**Outcome space:** $\mathcal{X}_t$ initialized with $N_0$ outcomes, each described by $d$ continuous attributes drawn from $\mathcal{N}(0, I_d)$.

**Expansion:** Each period, $\lfloor \varepsilon N_t \rfloor$ new outcomes are added, drawn from the same distribution. This is the key parameter to vary.

**Market mechanism:** Sequential bilateral trading. Each period, agents are randomly paired and presented with a choice between their current holdings and a potential exchange. They act on their preference if defined; pass if preference is undefined.

#### 3.2.2 Agents

Each agent $i$ maintains a sparse conditional ordering $\mathcal{S}_i = (\succ_{D_i}, \mathcal{R}_i)$.

**Learning rule:** After each comparison encounter, if the agent has a defined preference they record it in $\succ_{D_i}$. Transitivity closure is computed periodically to extend coverage via inference.

**Conditional rules:** Agents form rules by recognizing contexts — clusters in attribute space where their observed preferences are consistent. Rule formation uses a simple decision tree over the $d$ attributes with a minimum support threshold. This is the "tree" structure from the theoretical discussion — not a utility function representation but a sparse generalization rule.

**Undefined preference behavior:** When an agent encounters a comparison pair $(x,y)$ with no defined preference and no applicable rule, they pass — take no action. This is the key behavioral signature of coverage collapse.

#### 3.2.3 Measurements

Per period, record:

- **Coverage $\kappa_t$:** Fraction of encountered comparison pairs with defined preference, averaged across agents
- **Pass rate $\pi_t$:** Fraction of potential trades where at least one agent passes due to undefined preference
- **Consistency index $\gamma_t$:** Fraction of an agent's choices that are consistent with a single utility function (VNM consistency test)
- **Market volume $V_t$:** Number of completed trades per period
- **Herding index $H_t$:** Variance of agent actions conditional on identical choice sets — low variance indicates herding

#### 3.2.4 Experimental Design

**Experiment 1: Threshold verification**

Vary $\varepsilon \in \{0.01, 0.02, 0.05, 0.10, 0.20, 0.50\}$ with $d \in \{5, 10, 20, 50\}$ and $n \in \{10, 50, 100\}$ (comparisons per agent per period). For each combination, run to steady state and measure $\bar{\kappa}$. Verify that coverage collapse occurs at the threshold $\varepsilon^*(n,d)$ predicted by the theorem.

*This is the key validation of the formal result. The simulation is testing the theorem's quantitative prediction, not just illustrating it qualitatively.*

**Experiment 2: Behavioral signatures at threshold**

Fix $n$ and $d$. Run with $\varepsilon$ just below $\varepsilon^*$ (normal regime) and just above $\varepsilon^*$ (coverage collapse regime). Compare:

- Pass rate, herding index, consistency index, market volume
- Distribution of trade outcomes
- Recovery dynamics after a shock that temporarily spikes $\varepsilon$

**Experiment 3: VNM agent counterfactual**

Replace SCO agents with VNM agents (random utility function, stable). Show that VNM agents cannot reproduce the behavioral signatures observed in SCO agents during coverage collapse. This is the falsification of the alternative.

Specifically: find parameters for VNM agents that match SCO behavior in normal regime, then show the fitted VNM agents diverge during coverage collapse. The divergence should be qualitative — herding, passing, inconsistency — not just quantitative.

**Experiment 4: Transitivity extension**

Vary the frequency of transitivity closure computation. Show that more frequent closure (more reasoning from existing preferences) raises $\varepsilon^*$ — it's a form of leverage on the learning rate. This connects to the bounded rationality literature: reasoning ability raises the threshold but does not eliminate it.

#### 3.2.5 Implementation Notes for Claude Code

```julia
# Core data structures

struct SparseConditionalOrdering
    direct_preferences::Dict{Tuple{Int,Int}, Bool}  # (x,y) => x ≻ y
    rules::Vector{ConditionalRule}
    coverage::Float64
end

struct ConditionalRule
    context::Function  # predicate over outcome attributes
    preferred::Int     # outcome index
    dominated::Int     # outcome index
    support::Int       # number of observations supporting this rule
end

struct Agent
    id::Int
    ordering::SparseConditionalOrdering
    history::Vector{Tuple{Int,Int,Bool}}  # (x, y, acted)
end

struct Environment
    outcomes::Matrix{Float64}  # N × d matrix of outcome attributes
    t::Int
    expansion_rate::Float64
end
```

Key functions needed:
- `expand_outcome_space!(env, ε)` — add new outcomes
- `compute_coverage(agent, env)` — measure fraction of defined comparisons
- `transitivity_closure!(ordering)` — extend via inference
- `form_rules!(agent, min_support)` — learn conditional rules from history
- `compare(agent, x, y)` — return preference if defined, missing otherwise
- `consistency_test(agent, sample_size)` — test VNM consistency on random subsample

Performance notes:
- Coverage computation is O(N²) — cache and update incrementally
- Transitivity closure via Floyd-Warshall or similar — expensive for large N, compute periodically not every period
- Rule formation via decision tree — use DecisionTree.jl or implement simple version

### 3.3 Terra/UST Application

#### 3.3.1 Connection to Stylized Model

The Terra/UST collapse is an instance of coverage collapse in a reflexive asset market. The mapping is:

- **Outcome space:** Positions in Terra ecosystem — UST holdings, LUNA holdings, Anchor protocol deposits, external stablecoin alternatives
- **Expansion rate $\varepsilon$:** During the depeg event, new outcome combinations appeared rapidly — partial depeg states, partial redemption outcomes, correlated failure modes — that agents had never encountered and had no learned preferences over
- **Coverage collapse:** Agents encountered the undefined region of their preference orderings — they had no calibrated preference between "hold UST at 0.95 peg" and "convert to USDC" because this comparison had never been relevant before
- **Behavioral signatures:** Herding (everyone selling simultaneously), inconsistency (same agent making contradictory decisions in rapid succession), and paralysis (agents failing to act at critical moments)

#### 3.3.2 Modifications to Existing Terra/UST ABM

The existing Terra/UST model uses heterogeneous agents with behavioral rules. Modifications needed:

1. **Replace utility maximization with SCO:** Each agent type (retail holders, arbitrageurs, validators, LFG) gets an SCO calibrated to their pre-crisis behavior
2. **Add coverage tracking:** Measure per-agent coverage collapse during the depeg event
3. **Add outcome space expansion measurement:** Track the rate at which novel outcome combinations appear during the crisis
4. **Verify threshold:** Check whether the observed $\varepsilon$ during the crisis exceeds the $\varepsilon^*$ predicted by the stylized model for the relevant $n$ and $d$

#### 3.3.3 Empirical Targets

The ABM should reproduce (from ERC20 transaction data):

- Timing of coverage collapse relative to initial depeg
- Herding dynamics — the characteristic acceleration of selling
- Inconsistency signatures — agents reversing positions in rapid succession
- Volume collapse — the drop in completed transactions as pass rate increases
- Recovery failure — why the death spiral is absorbing rather than recoverable

#### 3.3.4 The Counterfactual

Run the Terra/UST model with VNM agents (rational expected utility maximizers with full probability assignments). Show that VNM agents either:

(a) Predict the collapse too early — because they have defined preferences over depeg scenarios and exit immediately at any signal, preventing the initial metastability

(b) Predict no collapse — because with common knowledge of fundamentals and complete preferences, the coordination failure doesn't occur

Neither (a) nor (b) matches the empirical dynamics. The SCO model should reproduce the empirical pattern: initial metastability, then rapid coverage collapse triggering herding, then death spiral.

---

## 4. The Approximation Theory Argument

### 4.1 The Core Claim

The claim is that the class of VNM utility functions $\mathcal{U}_{VNM}$ cannot approximate the behavior of SCO agents in reflexive markets, and that this non-approximability is structural — it persists as you enrich the function class.

### 4.2 Formal Setup

Define **behavioral divergence** between a VNM utility function $u$ and an SCO agent $\mathcal{S}$ over a sequence of choice situations $\{(x_t, y_t)\}_{t=1}^T$:

$$d(u, \mathcal{S}, T) = \frac{1}{T} \sum_{t=1}^T \mathbf{1}[\text{action}(u, x_t, y_t) \neq \text{action}(\mathcal{S}, x_t, y_t)]$$

where action$(u, x, y) = \mathbf{1}[u(x) > u(y)]$ and action$(\mathcal{S}, x, y) = $ preference if defined, pass otherwise.

The **approximation question** is: does $\inf_{u \in \mathcal{U}_{VNM}} d(u, \mathcal{S}, T) \to 0$ as $T \to \infty$ and the function class is enriched?

### 4.3 The Non-Approximability Result

**Claim:** For an SCO agent $\mathcal{S}$ with coverage $\bar{\kappa} < 1$ in an environment above the threshold, $\inf_{u \in \mathcal{U}_{VNM}} d(u, \mathcal{S}, T) \geq (1 - \bar{\kappa}) \cdot \pi > 0$ where $\pi$ is the pass rate.

**Intuition:** The VNM agent always acts — it has a defined preference over every outcome pair and always trades when $u(x) \neq u(y)$. The SCO agent passes on a fraction $(1-\bar{\kappa})$ of comparisons. No utility function can approximate the pass behavior because passing is not in the action space of a VNM agent.

This is not a quantitative divergence that can be reduced by choosing a better utility function. It is a **qualitative** divergence: the VNM agent and the SCO agent have different action spaces in the region where coverage is undefined.

### 4.4 Connection to Coefficient Instability in Metalog Distributions

*This connection needs development but the intuition is:*

The coefficient instability observed in metalog distributions fitted to financial data — where the coefficient vector doesn't converge as sample size grows — may be a manifestation of the same underlying phenomenon. If the data generating process involves SCO agents whose effective preference ordering is nonstationary (because the outcome space is expanding), then any parametric representation trying to summarize their behavior will have unstable coefficients. The instability is not a regularization problem but a signal that the assumed parametric form is the wrong function class.

The tail-aware Bayesian shrinkage approach to metalog regularization can be reinterpreted as imposing a prior that the effective preference ordering is sparse — putting weight on simple conditional structures rather than dense global orderings. The regularization is then theoretically motivated by the SCO framework rather than being purely a statistical device.

*Note for Claude Code: This connection is speculative and may be better as a discussion section or a separate paper rather than a core result. Develop it carefully.*

---

## 5. Literature Positioning

### 5.1 What This Paper Is Not

**Not behavioral economics:** We are not showing that agents violate VNM in experiments. Behavioral economics documents violations empirically and attributes them to psychological biases. We are showing that VNM completeness is structurally unachievable in a class of environments, regardless of agent psychology.

**Not bounded rationality in Simon's sense:** Simon's agents satisfice because optimization is computationally costly. Our agents have incomplete orderings because the data required to complete them exceeds what the environment provides. The constraint is informational not computational.

**Not incomplete preferences in Bewley's sense:** Bewley motivates incomplete preferences by relaxing the completeness axiom as a normative requirement. Our incompleteness is derived, not assumed — it follows from the learnability structure of the problem.

**Not ambiguity aversion in Ellsberg's sense:** Ellsberg's agents face known outcomes with unknown probabilities. Our agents face unknown outcomes with potentially known probabilities. The Ellsberg result is a special case of our framework when the ambiguity is about probability assignments rather than outcome valuations.

### 5.2 What This Paper Is

A **statistical learning theory** foundation for the incompleteness of rational preferences in high-dimensional expanding environments. The contribution is:

1. A formal theorem connecting PAC learnability to VNM completeness
2. A constructive alternative — the sparse conditional ordering — that is learnable under the conditions where VNM fails
3. A simulation demonstration that SCO agents reproduce empirical phenomena in reflexive markets that VNM agents cannot
4. A unification of the Ellsberg-Savage failure and the VNM failure under a single learnability framework

### 5.3 Key Literature to Engage

**Decision theory:**
- Von Neumann & Morgenstern (1944) — original VNM theorem
- Savage (1954) — Sure Thing Principle, subjective expected utility
- Ellsberg (1961) — ambiguity paradox
- Bewley (1986/2002) — incomplete preferences
- Dubra, Maccheroni, Ok (2004) — expected multi-utility representation
- Gilboa & Schmeidler (1989) — maxmin expected utility under ambiguity
- Ok, Ortoleva, Riella (2012) — incomplete preferences and revealed preference

**Bounded rationality:**
- Simon (1955, 1956) — satisficing, bounded rationality
- Rubinstein (1998) — modeling bounded rationality
- Lipman (1991) — how to decide how to decide

**Statistical learning theory:**
- Valiant (1984) — PAC learning
- Vapnik & Chervonenkis (1971) — VC dimension
- Fürnkranz & Hüllermeier (2010) — preference learning (key technical reference)
- Shalev-Shwartz & Ben-David (2014) — Understanding Machine Learning (standard reference)

**Online learning / concept drift:**
- Littlestone & Warmuth (1994) — weighted majority algorithm
- Kuh, Petsche, Rivest (1991) — learning time-varying concepts
- Schlimmer & Granger (1986) — concept drift

**Reflexive markets and financial instability:**
- Minsky (1986) — financial instability hypothesis
- Soros (1987) — reflexivity in financial markets
- Shiller (1981, 2000) — excess volatility, irrational exuberance
- Gennaioli & Shleifer (2018) — a crisis of beliefs

**Agent-based modeling:**
- Epstein & Axtell (1996) — Sugarscape
- Axtell (2001) — firm size distributions
- LeBaron (2006) — ABMs in finance
- Farmer & Foley (2009) — economy needs agent-based modelling (Nature)

**Terra/UST specific:**
- Do Kwon et al. — Terra whitepaper
- Clements (2022) — post-mortem analyses
- On-chain ERC20 transaction data from the collapse period

### 5.4 The Gap We Fill

No existing paper:
1. Applies PAC learnability directly to VNM completeness as a structural constraint
2. Derives the incompleteness of rational preferences from sample complexity bounds rather than assuming it or motivating it psychologically
3. Connects the Ellsberg-Savage failure and the VNM failure under a single learnability framework
4. Proposes sparse conditional orderings as a constructive alternative with ABM validation

*Note for Claude Code: Run targeted Google Scholar searches on these query strings before finalizing the positioning:*
- *"PAC learning preference orderings VNM"*
- *"learnability VNM utility completeness"*
- *"incomplete preferences expanding outcome space"*
- *"preference learning sample complexity pairwise comparisons"*
- *"bounded rationality statistical learning theory"*

---

## 6. Paper Structure

### 6.1 Proposed Outline

**Abstract** (~250 words)
- State the learnability claim clearly
- State the main theorem
- Describe the simulation evidence
- State the implication for reflexive markets

**1. Introduction** (~2000 words)
- Open with the VNM existence-learnability distinction
- Connect to Ellsberg — same structural failure, different domain
- Preview the main results
- Road map

**2. The Learnability Framework** (~3000 words)
- Setup: outcome space, expansion, observation rate
- PAC learning background (brief — assume sophisticated reader)
- The preference learnability problem
- Main theorem with proof
- Corollary: VNM incompatibility

**3. Sparse Conditional Orderings** (~2000 words)
- Formal definition
- Relation to incomplete preferences literature
- Relation to Simon's bounded rationality
- The approximation theory result
- Connection to Ellsberg-Savage as special cases

**4. Stylized Simulation** (~3000 words)
- Setup and implementation
- Threshold verification — quantitative match to theorem
- Behavioral signatures at threshold
- VNM counterfactual
- Discussion of mechanism

**5. Terra/UST Application** (~3000 words)
- Background on Terra/UST mechanism
- Mapping to theoretical framework
- Calibration to ERC20 transaction data
- Coverage collapse during depeg event
- VNM counterfactual
- Behavioral signature matching

**6. Implications** (~2000 words)
- For decision theory: existence ≠ learnability
- For economics: SCO as theoretical foundation for ABM
- For financial regulation: early warning indicators from coverage metrics
- For the Ellsberg-Savage literature: unification
- Connection to metalog coefficient instability (brief)

**7. Conclusion** (~500 words)

**Appendix A:** Proof of main theorem (full technical detail)

**Appendix B:** Simulation implementation details and parameter tables

**Appendix C:** Terra/UST data sources and calibration procedure

### 6.2 Target Journals

**Primary targets (decision theory / economic theory):**
- Journal of Economic Theory
- Theoretical Economics
- Economic Theory
- Mathematics of Operations Research

**Secondary targets (broader economics):**
- American Economic Review (long shot but the result is significant enough)
- Journal of Political Economy
- Review of Economic Studies

**Alternative targets (if economics journals resist):**
- Journal of Artificial Intelligence Research
- Artificial Intelligence (Elsevier)
- NeurIPS proceedings (theory track) — learnability result
- COLT proceedings — statistical learning result

**The SFI working paper series** should receive this immediately upon draft completion, before journal submission, to establish priority and get community feedback.

---

## 7. Implementation Roadmap

### 7.1 Phase 1: Formal Results (Weeks 1-3)

**Week 1:**
- Literature search on the five query strings above — establish what exists
- Work through the VC dimension calculation for preference orderings over d-dimensional expanding spaces
- Determine whether standard VC dimension or Natarajan dimension is appropriate
- Draft Theorem 1 (learnability bound) with proof sketch

**Week 2:**
- Complete proof of Theorem 1
- Derive Corollary 1 (VNM incompatibility) from Theorem 1
- Draft Proposition 1 (approximation theory / non-approximability)
- Connect to Ellsberg-Savage formally

**Week 3:**
- Write Section 2 (learnability framework) and Section 3 (sparse conditional orderings)
- Internal consistency check — do all formal results cohere?
- Identify any gaps requiring additional lemmas

### 7.2 Phase 2: Stylized Simulation (Weeks 4-6)

**Week 4:**
- Implement core data structures in Julia (SparseConditionalOrdering, Agent, Environment)
- Implement outcome space expansion, coverage measurement, transitivity closure
- Implement simple market mechanism

**Week 5:**
- Run Experiment 1 (threshold verification) — this is the critical test
- If threshold verification fails, diagnose and fix — the theory may need adjustment
- Run Experiment 2 (behavioral signatures)

**Week 6:**
- Run Experiment 3 (VNM counterfactual)
- Run Experiment 4 (transitivity extension)
- Produce all figures for Section 4
- Write Section 4

### 7.3 Phase 3: Terra/UST Application (Weeks 7-9)

**Week 7:**
- Modify existing Terra/UST ABM to use SCO agents
- Add coverage tracking and outcome space expansion measurement

**Week 8:**
- Calibrate to ERC20 transaction data
- Run coverage collapse analysis
- Verify threshold exceedance during depeg event

**Week 9:**
- Run VNM counterfactual for Terra/UST
- Produce all figures for Section 5
- Write Section 5

### 7.4 Phase 4: Writing and Revision (Weeks 10-12)

**Week 10:**
- Write Introduction and Implications sections
- Assemble complete draft

**Week 11:**
- Internal revision
- Send to Axtell and 2-3 SFI contacts for feedback

**Week 12:**
- Revise based on feedback
- Post to SFI working paper series
- Identify submission target

---

## 8. Open Questions for Claude Code

These are the unresolved technical questions that need resolution before or during implementation:

### 8.1 Formal Questions

1. **VC dimension calculation:** What is the VC dimension of the class of complete preference orderings over a $d$-dimensional outcome space with $N$ points? Is there a closed form? Does it scale as $O(N \log N)$, $O(N^2)$, or something else?

2. **Natarajan vs VC:** For the ranking/preference problem, should we use standard VC dimension (reducing to binary classification) or Natarajan dimension (designed for multiclass)? What is the Natarajan dimension of the relevant concept class?

3. **Expanding space / concept drift:** What is the appropriate learning model for a concept class that is expanding over time? Is the Kuh-Petsche-Rivest (1991) framework the right starting point or is there more recent work?

4. **Transitivity leverage:** How does transitivity closure affect the effective sample complexity? If the agent has $k$ directly observed preferences and closes transitively, how many additional pairs are covered? What is the expected coverage gain from transitivity as a function of $k$, $d$, and $N$?

5. **Approximation theory formalization:** The non-approximability claim needs a precise statement. Is it best stated as a covering number result, a Rademacher complexity result, or something else? What is the right measure of divergence between VNM agent behavior and SCO agent behavior?

### 8.2 Simulation Questions

6. **Rule formation algorithm:** The simplest approach for conditional rule formation is a decision tree over outcome attributes. What depth should the tree be? What minimum support threshold? Should we use CART, ID3, or a custom implementation? How sensitive are results to this choice?

7. **Transitivity closure frequency:** How often should transitivity closure be computed? Every period is expensive for large $N$. Every $T$ periods introduces a lag. What is the right tradeoff?

8. **Coverage collapse dynamics:** Is coverage collapse gradual or sudden? Does it exhibit threshold behavior (phase transition) or smooth degradation? This affects both the simulation design and the theoretical interpretation.

9. **VNM agent specification:** For the counterfactual, what is the right VNM agent specification? Random utility function? Utility function calibrated to match SCO behavior in the pre-crisis period? The calibrated version is more informative but more complex.

10. **Herding measurement:** The herding index needs a precise definition. Suggested: $H_t = 1 - \text{Var}(\text{action}_{it}) / \text{Var}(\text{action}_{it} | \text{complete ordering})$ — the variance reduction in actions attributable to coverage collapse rather than preference heterogeneity. Is this the right measure?

### 8.3 Terra/UST Questions

11. **Outcome space definition:** In the Terra/UST context, what exactly constitutes an "outcome"? A portfolio position? A protocol state? A price vector? The definition determines $d$ and therefore the threshold calculation. Need a precise operational definition.

12. **Expansion rate measurement:** How do we empirically measure $\varepsilon$ during the depeg event? Suggested approach: count the number of distinct portfolio states observed in the transaction data per unit time, and measure how many are novel relative to the pre-crisis distribution. Is this operationally feasible with the available ERC20 data?

13. **Calibration target:** What moments from the ERC20 transaction data should the calibrated SCO model match? Transaction volume, herding index, inconsistency rate, timing of collapse? Need a precise set of calibration targets.

---

## 9. Connection to Broader Research Program

### 9.1 How This Paper Fits

This paper provides the **decision-theoretic foundation** for the broader ABM program. It answers the standard objection — agents should be rational expected utility maximizers — with a formal result showing that SCO agents are the correct specification in the relevant environments, not a behavioral concession.

**Upward connection to Hayek paper:** The learnability framework provides a formal foundation for Hayek's distributed information argument. If individual agents cannot learn complete preference orderings over high-dimensional outcome spaces, then aggregate coordination mechanisms (prices, institutions, protocols) are doing informational work that no individual agent can do internally. The spectral gap of the Laplacian as Coasean firm boundary can be reinterpreted as measuring the coverage gain from organizational aggregation of sparse individual orderings.

**Connection to copula pipeline:** The high-dimensional joint distribution estimation pipeline is designed for datasets where the marginals are heavy-tailed and flexible. SCO agents generate exactly this kind of distribution — sparse in the covered region, heavy-tailed in the undefined region. The copula pipeline is the right tool for characterizing the joint distribution of SCO agent behaviors and for calibrating the ABM to empirical data.

**Connection to metalog work:** As noted above, the coefficient instability in metalog distributions fitted to financial data may be a direct manifestation of SCO dynamics in the underlying agent population. The regularization approach (Bayesian shrinkage with tail-aware priors) is theoretically motivated by the SCO framework.

**Connection to ensemble methodology:** The model pluralism argument is strengthened by this paper. If agent preferences are genuinely incomplete — defined only over encountered comparisons — then different model specifications correspond to different hypotheses about which region of outcome space agents' orderings cover, and which conditional rules they have formed. An ensemble of ABMs with different SCO specifications represents genuine uncertainty about the coverage structure, not just parameter uncertainty.

### 9.2 Publication Sequencing

Given the broader program, this paper probably should be submitted before the copula pipeline paper but after the bank run paper. The bank run paper establishes the empirical domain. This paper provides the theoretical foundation. The copula pipeline paper provides the estimation methodology. The sequence tells a coherent story:

1. Bank run paper: here is an empirical phenomenon (reflexive market collapse) that conventional models explain poorly
2. This paper: here is why conventional utility theory fails in this domain and what the correct specification is
3. Copula pipeline paper: here is the estimation methodology for calibrating ABMs with SCO agents to empirical data

---

## 10. Notes on Tone and Positioning

The paper should be written to be **hard to dismiss** from multiple directions simultaneously:

- **For decision theorists:** The formal result is stated precisely, the proof is rigorous, the connection to existing literature (Bewley, Ellsberg, Dubra-Maccheroni-Ok) is explicit
- **For statistical learning people:** The learnability framework is stated in their language, the VC dimension calculation is careful, the PAC learning connection is made explicit
- **For behavioral economists:** The result explains the anomalies they document without requiring psychological assumptions
- **For macroeconomists:** The Terra/UST application shows the framework doing real work on a significant recent event
- **For ABM researchers:** The result provides the theoretical foundation that the field has been lacking

The aggressive framing — "why utility functions don't exist" — should be present in the paper's internal logic even if the title is conservative. The introduction should make clear that this is not a refinement of VNM but a structural critique.

The Coasean parallel is worth making explicit in the introduction: Coase asked why firms exist given that markets are efficient. We ask why preferences are incomplete given that agents are rational. Both questions are unanswerable within the existing framework and require stepping outside it to see what the framework assumes away.

---

*End of specification. This document is intended as a complete working spec for developing the paper with Claude Code. All open questions in Section 8 should be investigated before finalizing the formal results. The simulation implementation in Section 3 should be developed in parallel with the formal work, using the threshold prediction as the primary test of the theory.*

*Last updated: [date of conversation]*
*Status: Pre-writing specification*
*Next action: Literature search on five query strings in Section 5.4*