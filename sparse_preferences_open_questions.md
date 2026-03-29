# Sparse Conditional Orderings Paper — Open Questions and Deferred Decisions
## Supplementary Note

*These are questions deferred from the main spec. Review before finalizing the paper structure, particularly before writing Section 5 (application) and before journal submission.*

---

## 1. The Terra/UST Overlap Problem

**The issue:** The bank run paper is already doing the empirical heavy lifting on the Terra/UST / crypto collapse — calibrated network model, contagion mechanics, protocol-specific dynamics. Using Terra/UST as the primary application in this paper creates redundancy that weakens both papers.

**The clean division:**
- Bank run paper: the *what happened* paper — calibrated empirical model of the collapse
- This paper: the *why it had to happen* paper — decision-theoretic foundation

**Resolution needed:** Choose an application that doesn't overlap with the bank run paper's empirical territory. Options below.

**Note on current Terra/UST ABM:** The ERC20 pipeline is built but early. Even if overlap weren't a concern, the calibration isn't tight enough for first submission. Don't block the paper on it either way.

---

## 2. Alternative Application Cases

### Option A: 1987 Stock Market Crash

**Why it works theoretically:**
- Portfolio insurance created endogenous outcome space expansion — agents' pre-crisis preference orderings didn't cover the outcome combinations that portfolio insurance produced at scale
- Behavioral signatures are well documented: sudden volume collapse, herding, inconsistent institutional behavior, market maker withdrawal
- Demonstrates the mechanism is not crypto-specific — strengthens generality claim
- Predates current work entirely, no overlap concern

**Data question — UNRESOLVED:**
- Aggregate series (intraday price, volume) definitely available
- Individual order flow / microdata: TAQ database starts 1993 — probably doesn't cover 1987
- Check: Holthausen-Leftwich-Mayers dataset, Blume-MacKinlay-Terker dataset from contemporary research — are these archived and accessible?
- Check: Brady Commission report data — what was released publicly?
- **Likely conclusion:** Aggregate data yes, microdata probably no

### Option B: 2010 Flash Crash

**Why it works theoretically:**
- Well-documented case of sudden liquidity collapse where agents stopped acting on comparisons they normally would
- Algorithmic interactions produced price states nobody had pre-formed preferences over
- The E-mini S&P 500 futures dynamics are particularly clean mechanistically

**Data question — MORE OPTIMISTIC:**
- SEC/CFTC joint report released detailed audit trail data
- Kirilenko et al. (2017, Journal of Finance) used this data — check whether replication archive exists
- CFTC website: check for Sarao case data release
- **Likely conclusion:** Better microdata availability than 1987, worth checking seriously

### Option C: FTX Collapse

**Why it works theoretically:**
- Different mechanism from Terra/UST (fraud + liquidity mismatch vs algorithmic stablecoin)
- Contagion to other crypto assets produced novel outcome combinations consistent with SCO framework
- No overlap with bank run paper's specific focus

**Data question:**
- On-chain data publicly available by definition for crypto side
- FTX-specific order book data patchy — centralized exchange, records entangled in bankruptcy proceedings
- **Likely conclusion:** Partial data availability, mechanism less theoretically clean than 1987 or Flash Crash

### Option D: No Real Microdata — Qualitative Illustration Only

**The fallback and possibly the right answer:**
- The theorem is the contribution
- The stylized simulation verifies the theorem quantitatively
- A qualitative mapping of 1987 or Flash Crash dynamics to the theoretical framework is sufficient
- Don't replicate the bank run paper's empirical calibration methodology in a different domain — that's not this paper's contribution

**What a qualitative application section looks like:**
- Map documented behavioral signatures of chosen case onto the theoretical framework
- Show aggregate data series consistent with threshold being exceeded
- Argue VNM agents would not produce these dynamics
- Honest about not claiming precise microdata calibration

**Advantage:** This is actually cleaner theoretically. The bank run paper owns the careful empirical calibration. This paper owns the theory. The qualitative application shows non-vacuousness without muddying the contribution.

---

## 3. Data Access Checks To Run

Before deciding on application case, spend one hour checking:

**Check 1 — WRDS access:**
GMU likely has institutional Wharton Research Data Services access. If so, TAQ, CRSP, and several other relevant databases are available. This resolves many data questions for post-1993 events. Log in and verify what's covered under the GMU subscription.

**Check 2 — Flash Crash replication data:**
Search: "Kirilenko Flash Crash replication data archive"
Check: CFTC website for audit trail data releases associated with Sarao prosecution
Check: Journal of Finance data availability policy for the 2017 paper

**Check 3 — 1987 microdata:**
Search: "1987 crash NYSE microdata TAQ"
Search: "Brady Commission data archive"
Search: "Blume MacKinlay Terker 1989 data"
**Expected finding:** Microdata probably not available. Confirm before ruling out qualitative use.

**Check 4 — Google Scholar queries for existing work:**
Search: "1987 crash agent behavior microdata"
Search: "Flash Crash individual trader behavior coverage"
If others have already done the microdata analysis, can cite their findings rather than replicating.

---

## 4. Positioning Relative to Bank Run Paper

However the application question resolves, the two papers need explicit cross-positioning.

**Suggested framing in this paper's introduction or implications section:**

*"The decision-theoretic framework developed here provides the theoretical foundation for the empirical findings in [bank run paper citation]. That paper demonstrates coverage collapse dynamics in a calibrated network model of the Terra/UST collapse. The present paper establishes why such collapse is the theoretically correct prediction for any agent satisfying the learnability conditions derived in Section 2, regardless of the specific institutional mechanism."*

**Advantage:** Positions the papers as a research program rather than two isolated contributions. SFI community and heterodox journals will read them this way anyway. Makes both papers stronger.

**Risk to avoid:** Don't let this paper duplicate the bank run paper's empirical content. The cross-citation should flow one direction — this paper cites the bank run paper as an empirical instantiation of the theory. Not the other way around for this purpose.

---

## 5. Minimum Viable Application Section

If data questions remain unresolved at writing time, the minimum viable application section is:

1. **Mechanism description** of chosen case (1987 or Flash Crash) using published secondary sources and aggregate data — no original microdata analysis required

2. **Theoretical mapping** — explicit identification of: outcome space $\mathcal{X}_t$, dimensionality $d$, expansion rate $\varepsilon$ estimated from aggregate dynamics, observation rate $n$ estimated from market structure

3. **Threshold check** — does estimated $\varepsilon$ exceed $\varepsilon^*(n,d)$ at the relevant moment? If yes, the theory predicts coverage collapse. Show it happened.

4. **Behavioral signatures** — cite documented behavioral anomalies from existing literature (Brady Commission, SEC/CFTC reports, academic papers) and map them onto the predicted signatures: pass rate increase, herding, inconsistency, volume collapse

5. **VNM counterfactual** — qualitative argument for why VNM agents would not produce the observed dynamics

This is writeable without any original data work and is sufficient for first submission.

---

## 6. Timing

**Don't resolve these questions before writing starts.** Write the theorem, write the stylized simulation, write the framework sections. Come back to the application question when those are drafted.

**Resolve before submission:** The application section needs a decision — which case, what data, qualitative or quantitative — before the paper goes out.

**Suggested decision point:** When stylized simulation results are in hand (roughly end of Phase 2 per the main spec). By then the paper's core contribution is visible and the application section's role is clearer.

---

*This note supplements the main spec file: sparse_preferences_paper_spec.md*
*Status: Deferred — review at Phase 2 completion*
