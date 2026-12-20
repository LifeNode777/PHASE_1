# What survived the audit?

**LifeNode PHASE 1 · Modules G and H · 20 December 2026**  
Zero-Build / Metasurface · Execution and cross-review record 01 · v1.0  
**Status — Work paused.** MITDB subset reviewed. Independent replication and registry entry pending.

One number in a wave simulation was being compared with the wrong background. One identifier in an ECG work order pointed to a recording that did not exist. A third problem surfaced when two descriptions of the *same* recording mentioned 117 and 30 windows. Each discrepancy changed a different part of the research record.

The most consequential result survived all three corrections. In nine ECG recordings, every evaluated window cleared the reported isotropic comparison. **None of the nine recordings passed either test of agreement among the proposed descriptions of coherence or of the predicted direction of association.** Finding directional structure, tracking its stability, choosing a common scale and forecasting events now require separate arguments.

| Question | Result at the stop point | Evidence |
|---|---|---|
| H · Does the numerical S2 control pass with the corrected reference? | Executor reports PASS after Amendment II | Run summary in the execution record |
| G · E1′ stability | 8/9 PASS | Both exports, exception 108 |
| G · E2′ agreement of four θ measures | 0/9 PASS | 54 exported pair coefficients |
| G · E3′ predicted inverse association | 0/9 PASS | Nine positive coefficients |
| G · E4′ comparison with isotropic rotations | 9/9 PASS | Each exported fraction equals 1.000 |
| Can these results establish six-hour warning or justify a hardware cutoff? | No. Those claims remain open. | Outside this run |

**Reading guide.** The two G exports support the counts and correlations below. Execution details, code edits, H results and recovery history are attributed to Qwen’s session reports. The audit checked export consistency without reprocessing ECG or rerunning the solver. No public commit, independent machine run or full source archive is implied by this report.

## 1. Why the work split into two tracks

PHASE 1 asks which properties of a changing signal survive measurement and transfer between media. G tests proposed measurements in software. H explores an optional optical processing stage. The two modules met here because both had an unresolved question about their measuring instruments. H needed a trustworthy negative control. G needed to replace provisional verdicts with the computations the work order described.

Two readings of the same repository led to different questions. GPT traced how a result would affect later modules, especially the ASCALON filter in E. Qwen examined executable code, numerical conventions and run budgets. Krzysztof Baran chose to combine those readings and authorized execution. The session used a draft division of labor alongside the [Auditable Epistemic Relay Protocol](https://github.com/LifeNode777/PHASE_1/blob/main/docs/Auditable_Epistemic_Relay_Protocol.md).

| Participant | Responsibility in this session |
|---|---|
| Krzysztof Baran / LifeNode777 · Human Anchor | Set scope, authorized the run, retained authority over revisions and called the stop |
| Qwen · T-Q1, T-Q2, partial T-Q3 | Inspected implementation, ran numerical checks, exported results, investigated discrepancies |
| GPT · T-G5 | Compared reports and exports, challenged the scope of claims and requested continuous results and provenance |

A review of a result and a second execution answer different questions. Only the former took place across the two models here. The division of labor was exercised on one case. Its cost advantage was never measured.

## 2. How the session unfolded

Times below are approximate Warsaw display times from the session record. They locate observations, not compute durations. The cohort JSON carries its own UTC timestamp.

| Time | Event and consequence |
|---|---|
| 11:20–11:45 | Parallel repository reviews led to the model work orders. The review separated build order, live signal flow and offline validation. |
| 11:52–11:58 | A poster, comic and systems diagram documented the roles. The comic used the earlier H failure, before the amended run. |
| 12:09 | The Anchor authorized work. Qwen checked the work order, dependency pins and the October decision on H. |
| 12:13 | Qwen reported an H Gate 1 pass and checked the optimized G rotation routine against its predecessor. |
| 12:18–12:21 | G execution continued. The executor updated methods and handoff notes. Early observations did not determine the final verdicts. |
| 12:29–12:32 | The missing 110 output triggered a catalog check. The export preserved both denominators. GPT reviewed the nine evaluable records. |
| 12:36–12:38 | The 117/30 discrepancy exposed an overwrite. The review requested continuous E2/E3 values, the 108 split and run-specific identifiers. |
| 12:46 | Qwen reported a regenerated full run, an audit manifest and local preservation. It narrowed the E4 interpretation. The Anchor stopped further experiments for consolidation. |

## 3. Module H · Why the control failed

The [H analytical log](https://github.com/LifeNode777/PHASE_1/blob/main/MODULE_H_Metasurface/sim/L1_analytical/LOG.md) records the earlier failure history. The split-step Fourier method (SSFM) propagates the S2 test waveform. The focusing case should reproduce the Peregrine reference. Its defocusing companion should suppress the peak. An overlap score can remain high when two traces share a long flat background even if only one has a peak. The revised guard therefore checks peak suppression and the background separately.

The second issue was the reference itself. Under the normalization used for the input at |κ| = 0.85, the background amplitude is **1/√0.85 ≈ 1.084652**. Comparing it with 1.0 builds in an offset of about 0.08465, already larger than the allowed 0.05. The October 26 decision identified this mismatch before the December rerun.

Qwen reported cleaning Markdown fences from the runner, implementing the reference correction in the configuration and guard, and updating the runner and documentation. The earlier baseline check used NumPy 1.24.2 and SciPy 1.10.1. The amended run used NumPy 1.26.4 and SciPy 1.14.1. Those are different execution contexts.

| Reported check | Earlier run | Amendment II run | Rule |
|---|---:|---:|---|
| Focusing η_self | 0.9999923 | 0.9999923 | Reported PASS |
| Defocusing peak E_max | 0.0198 | 0.0198 | ≤ 0.10 |
| Maximum background deviation | 0.0842 | 0.000472 | ≤ 0.05 |
| Gate 1 | FAIL | PASS reported | Keep both entries |

The reference changed. Qwen reported unchanged tolerances. The two deviations use different origins, so their ratio would misrepresent solver improvement. The numerical result concerns the S2 propagation check only. Physical metasurface fidelity, α-invariance, F5 and full kernel selectivity remain outside it. A formal review still needs the exact diff, frozen amendment and H output.

## 4. Module G · What changed in the instrument

The [G work order](https://github.com/LifeNode777/PHASE_1/blob/main/MODULE_G_Zero-Build/docs/WORK_ORDER_v1.md) and [G log](https://github.com/LifeNode777/PHASE_1/blob/main/MODULE_G_Zero-Build/LOG.md) provide the baseline. Earlier work on MITDB 101 returned the Boolean pattern TRUE / FALSE / FALSE / TRUE. At that stage the split-half overlap term was provisional and the full isotropic comparison had exceeded the execution budget. Repeating the same four Booleans with the completed checks changes their evidential basis.

Qwen reported the following implementation changes.

- **E1′.** Replaced the unconditional overlap flag with a comparison of bootstrap confidence intervals for the medians of the two halves, alongside the interval-width condition. The summary exposes the overlap flag. It omits the underlying bootstrap samples and width statistics.
- **E4′.** Replaced the provisional median cutoff with the fraction of windows exceeding the 95% envelope of isotropic model (c). The executor reports 100 null realizations per window.
- **Runtime.** Batched QR rotations replaced a Python loop over samples. Qwen retained the legacy path for comparison. An initial contraction differed by about 8.9 × 10⁻¹⁶. Batched matrix multiplication then produced equal arrays in the reported comparison. This single check cannot establish byte identity across environments. The reported roughly 12-fold speedup at n = 2,000 concerns the routine alone.
- **Version boundary.** These results belong to the G work-order v1 line. The separate G-v2 RC1 six-dimensional discrepancy remains unresolved. No reference values were changed here.

### Population and denominator

The frozen list named ten consecutive identifiers, 101–110. The [PhysioNet MIT-BIH Arrhythmia Database v1.0.0 catalog](https://physionet.org/content/mitdb/1.0.0/) jumps from 109 to 111. The initial aggregation treated the missing output as a failed test. The corrected export preserves that calculation for audit and separately describes the nine existing records. No substitute entered this analysis.

| Accounting | E1′ | E2′ | E3′ | E4′ |
|---|---:|---:|---:|---:|
| Original aggregation, 10 attempted | 80% | 0% | 0% | 90% |
| Evaluated subset, 9 records | 88.89% | 0% | 0% | 100% |

Record 110 is **unavailable**. The correction affects fractions, while all nine recorded verdict vectors remain intact. Adding 111 would change the sample and would require a separately identified decision. NSRDB was deferred. This closes the description of the available MITDB subset only.

## 5. What the continuous values reveal

Each row contains 30 accepted windows. E2′ uses the minimum of six pairwise Spearman correlations across the four θ measures. Its required minimum is +0.90. E3′ compares canonical θ with the exported log condition measure, with a required correlation ≤ −0.50. The signed differences below follow the export convention, observed value minus threshold. E2′ fails below zero and E3′ fails above zero.

| MITDB | E1′ | E2′ min ρ | Δ to +0.90 | E3′ ρ | Δ to −0.50 | E4′ fraction |
|---|---|---:|---:|---:|---:|---:|
| 101 | PASS | -0.4834 | -1.3834 | +0.4994 | +0.9994 | 1.000 |
| 102 | PASS | -0.6997 | -1.5997 | +0.1275 | +0.6275 | 1.000 |
| 103 | PASS | -0.6774 | -1.5774 | +0.3522 | +0.8522 | 1.000 |
| 104 | PASS | -0.4857 | -1.3857 | +0.7499 | +1.2499 | 1.000 |
| 105 | PASS | -0.3998 | -1.2998 | +0.5791 | +1.0791 | 1.000 |
| 106 | PASS | -0.3495 | -1.2495 | +0.6761 | +1.1761 | 1.000 |
| 107 | PASS | -0.9568 | -1.8568 | +0.7499 | +1.2499 | 1.000 |
| 108 | **FAIL** | -0.6552 | -1.5552 | +0.6877 | +1.1877 | 1.000 |
| 109 | PASS | -0.8354 | -1.7354 | +0.0309 | +0.5309 | 1.000 |

**E2′.** All nine minima are negative. The strongest anticorrelation is projection versus TT on 107 (−0.9568). Across all 54 pair coefficients the largest positive value is +0.7655, on 106. Zero pairs meet even the +0.85 sensitivity check. Only one coefficient has absolute magnitude ≥ 0.85. A sign reversal preserves magnitude, so **no choice of sign conventions alone can bring all six pairs in any record to +0.90**. This follows directly from the exported values and leaves the original test intact.

**E3′.** All nine correlations are positive, ranging from +0.0309 to +0.7499. The smallest is close to zero. The shared sign does not establish a strong reverse law. An inverse relation of the specified magnitude failed in every evaluated record. Reversing the hypothesis after reading these values would require a new prospective test.

<details>
<summary>All six Spearman pairs per record</summary>

The labels follow the export. C = canon, P = proj, T = TT, A = ASC. These are within-record comparisons, not 54 independent replications.

| MITDB | C/P | C/T | C/A | P/T | P/A | T/A |
|---|---:|---:|---:|---:|---:|---:|
| 101 | +0.6481 | -0.2294 | +0.3620 | -0.4834 | +0.3482 | +0.4772 |
| 102 | +0.1818 | -0.6997 | +0.7059 | +0.0785 | -0.2881 | -0.6374 |
| 103 | +0.4558 | -0.2796 | +0.3299 | -0.6360 | +0.6770 | -0.6774 |
| 104 | +0.1043 | -0.1991 | -0.1586 | -0.4857 | -0.1061 | -0.3166 |
| 105 | +0.5880 | +0.4407 | +0.2231 | +0.3829 | -0.3998 | -0.3068 |
| 106 | +0.7655 | +0.1471 | +0.3295 | -0.3495 | +0.4283 | +0.2859 |
| 107 | +0.6561 | -0.5373 | -0.0781 | -0.9568 | -0.0412 | +0.0509 |
| 108 | +0.1956 | +0.4225 | +0.7268 | -0.6552 | -0.2845 | +0.6334 |
| 109 | -0.1217 | -0.2400 | -0.1212 | +0.5604 | -0.8354 | -0.5208 |

</details>

### E4′ and the limit of the isotropic comparison

Every record has an exported E4 fraction of 1.000. Across 270 accepted windows that is consistent with 270 exceedances under the reported definition. The executor’s count of 100 realizations per window implies 27,000 null draws. The summary contains the fractions, without window-level envelopes or draw counts.

The isotropic control randomizes directions. Even if each speed is preserved, independently changing directions can destroy temporal alignment between neighboring velocity vectors. A smooth embedded signal may therefore separate from this control for reasons shared by many signals. Three explanations remain open.

1. Directional organization specific to the ECG dynamics under study.
2. Structure common to smooth, temporally correlated signals after embedding.
3. Separation induced by the particular contrast between preprocessing and random rotation.

The original interpretation gave the result weight as evidence for Finsler geometry. The cross-review narrowed it to **separation from the specified isotropic null**. Establishing that a particular geometry is necessary would require discrimination against competing explanations. E4′ also provides no class comparison between MITDB and NSRDB.

### Record 108 · an exception worth keeping

108 alone has a false E1 overlap flag and a true E4 verdict. Qwen reported split-half median intervals of [2.419, 3.521] and [1.919, 2.260] with a gap of about 0.1596 before rounding. The separate diagnostic file was unavailable for this review. The intervals refer to the analyzed segment. Their separation does not establish nonstationarity over the full recording or its cause.

The distinction is practical. A statistic can stay above a reference in every window while its typical level changes between halves. The nine-row summary would have hidden this distinction if it had retained only an overall pass rate.

## 6. The audit trail · How two runs became one filename

The first review found **117 windows** in the standalone account of 101 and **30** in the cohort export. Qwen traced the mismatch to two legitimate scopes and one storage failure.

| Run | Scope reported by executor | Evidence retained here |
|---|---|---|
| 101 standalone, original | 117 accepted windows, uncapped | Original JSON overwritten by cohort run |
| 101 in cohort | First 30 windows of the same sequence | Row in both attached exports |
| 101 standalone, regenerated | 117/117 accepted, E4 fraction 1.000, same four verdicts, tag `full117` | Executor account only |

Qwen reported a 60-second window, 15-second stride and 75% overlap. Thirty consecutive windows span **495 seconds (8 min 15 s)** from first start to last end. The full 117 span 1,800 seconds. The prefix repeats observations from the longer run. Neither the 30 nor the 117 windows are independent replicates. The reported 11,700 standalone null draws are separate computational work. They add no new subjects to the cohort.

The regenerated run is labeled **REGENERATED**. Matching verdicts and a fixed seed cannot authenticate an overwritten file without the original bytes or a previously recorded digest. Qwen reported adding a `--tag` option and a run-distinction note. A tag distinguishes paths when used uniquely. A future writer should also reject an existing destination by default.

### What changed because of cross-review

| First account | Challenge | Recorded disposition |
|---|---|---|
| E4 supports a specific geometry | Could the null be too easy to beat? | Narrowed to a control-specific contrast |
| Two failed Boolean tests | How far from their thresholds? | Continuous export shows a large E2 gap and opposite E3 signs |
| One record, two window counts | Is either run independent? | Prefix relationship documented, overwrite exposed |
| Missing 110 counted as FAIL | Was there a measurement? | Both denominators retained, no silent replacement |
| H gate described as closed | Which layer passed? | Executor-reported numerical S2 pass, hardware untested |

The first three rows describe the return from GPT to Qwen. Qwen identified the missing record during aggregation, before GPT’s review. No model certified its own execution as independently reproduced.

## 7. Consequences for PHASE 1

**Four questions now have distinct evidence requirements.**

| Question | What the session permits us to say |
|---|---|
| Is there directional organization relative to the selected control? | E4′ cleared that comparison throughout the evaluated subset. |
| Is the measured quantity stable over the analyzed segment? | E1′ passed on eight records. Record 108 failed the split-half overlap check. |
| Can four θ measures share the proposed interpretation? | E2′ and E3′ failed throughout this subset under the supplied rules. |
| Can a change anticipate a clinical event? | No event prediction or lead-time test was performed. |

For **Module E**, a numerical cutoff of 0.70 remains a design hypothesis. E3′ tests a correlation, not the operating characteristics of an alarm at that cutoff. This study supplies no basis for treating 0.70 as a universal geometric boundary or hardwiring it as a validated safety threshold. It also cannot determine whether an independently calibrated empirical cutoff might be useful.

For **Modules A, B, C and D**, the proposed experiment on preservation of history across three carriers remains a design question. The ECG analysis does not demonstrate transfer across physical media. H’s simulated control does not validate G’s metric. For **TRAJECTORY OS**, the reusable observation is that a reviewer found a storage fault by comparing a summary with an earlier description. A comparison of model teams would need a separate design and cost log.

## 8. Stop point and handoff

The Anchor paused work here. The following items are open, with no new runs authorized by this document.

- Preserve the executor’s source diff, per-record outputs, H run JSON and amendment, then verify the reported manifest before any registry entry. Replication under work-order §10 remains pending.
- Resolve the missing identifier in a versioned work-order decision. Keep this nine-record snapshot unchanged.
- Review how the four θ definitions encode direction and scale. The proposed sign-triangle diagnostic is exploratory and was not executed in this session. Keep the negative verdicts intact.
- Review the draft stronger controls before execution. Proposed candidates include Fourier phase surrogates, AR(1) signals and smooth synthetic controls processed through the same pipeline. Freeze their decision rules first.
- Keep NSRDB, G-v2 and the RC1 6D probes separate. H still has α-invariance and F5 open. The three-carrier protocol remains unexecuted.

### Provenance and evidence boundary

The cohort export identifies Qwen’s Arena environment as `83ff6f589cd32eb8`, seed `1618`, UTC time `2026-12-20T11:29:57.833635+00:00`. It lists NumPy 1.26.4, SciPy 1.14.1, WFDB 4.1.2, pandas 2.2.2, Matplotlib 3.9.2 and scikit-learn 1.5.1. The nine runtime fields sum to 691.3 seconds. This is a sum of recorded durations, not elapsed session time.

Qwen reported base `9ad06e8`, local preservation commit `1d6ef96` on its Arena main branch, patch digest prefix `217e362a…` and 13 output hashes. The executor explicitly reported no push. These identifiers are leads for retrieval. The local commit and full patch digest were unavailable here.

The missing executor material includes the complete G and H patch, nine individual JSONs, the regenerated 101 file, H results, cohort log, `AUDIT_PACKAGE_20261220.json`, `mitdb108_diagnostics_20261220.json`, `RUN_DISTINCTION_101.md`, the prospective controls draft and the updated methods, log and relay files. This publication preserves the evidence actually handed over. It cannot reproduce the original computation on its own.

**Attribution.** Krzysztof Baran / LifeNode Research Collective · research direction and stop decision. Qwen · reported execution and exports. GPT · cross-review, arithmetic checks and editorial synthesis. Project text and illustrations under CC BY-NC-SA 4.0. Original database attribution and terms remain with [Moody & Mark, MIT-BIH Arrhythmia Database v1.0.0](https://doi.org/10.13026/C2F305). No raw ECG data are included.

## Evidence · exported JSON

SHA-256 values refer to the original files. The audit checks arithmetic and cross-file consistency.

<details>
<summary>E2_E3_continuous_20261220.json</summary>

`7f69a04e8057d32444ccb955aeb5b84b5f83e469dc2e1d14890e5abd33e49df0`

```json
{
  "title": "T-G5 audit request 1: continuous E2/E3 metrics and distances from acceptance thresholds",
  "date": "2026-12-20",
  "source": "per-record JSONs of TIER-1 mitdb cohort (no recomputation)",
  "thresholds": {
    "E2_spearman_min": 0.9,
    "E2_sensitivity": 0.85,
    "E3_spearman_max": -0.5
  },
  "reading": "E2 failures are NOT marginal: min pair rho spans -0.35..-0.96 against required >= +0.90 (margins -1.25..-1.86); several pairs are strongly ANTI-correlated. E3 failures are NOT marginal and have the OPPOSITE sign: rho(theta_canon, log cond g) = +0.03..+0.75 against required <= -0.50 (margins +0.53..+1.25). The records sit in a different value region, not just below the bar.",
  "records": [
    {
      "record": "mitdb/101",
      "spearman_pairs": {
        "canon_proj": 0.6481,
        "canon_TT": -0.2294,
        "canon_ASC": 0.362,
        "proj_TT": -0.4834,
        "proj_ASC": 0.3482,
        "TT_ASC": 0.4772
      },
      "E2_min_pair_rho": -0.4834,
      "E2_margin_to_threshold": -1.3834,
      "E2_pairs_at_sensitivity_0.85": 0,
      "E3_rho": 0.4994,
      "E3_margin_to_threshold": 0.9994,
      "E3_sign": "positive (OPPOSITE to hypothesised negative)",
      "verdicts": {
        "E1": true,
        "E2": false,
        "E3": false,
        "E4": true
      },
      "windows_accepted": 30
    },
    {
      "record": "mitdb/102",
      "spearman_pairs": {
        "canon_proj": 0.1818,
        "canon_TT": -0.6997,
        "canon_ASC": 0.7059,
        "proj_TT": 0.0785,
        "proj_ASC": -0.2881,
        "TT_ASC": -0.6374
      },
      "E2_min_pair_rho": -0.6997,
      "E2_margin_to_threshold": -1.5997,
      "E2_pairs_at_sensitivity_0.85": 0,
      "E3_rho": 0.1275,
      "E3_margin_to_threshold": 0.6275,
      "E3_sign": "positive (OPPOSITE to hypothesised negative)",
      "verdicts": {
        "E1": true,
        "E2": false,
        "E3": false,
        "E4": true
      },
      "windows_accepted": 30
    },
    {
      "record": "mitdb/103",
      "spearman_pairs": {
        "canon_proj": 0.4558,
        "canon_TT": -0.2796,
        "canon_ASC": 0.3299,
        "proj_TT": -0.636,
        "proj_ASC": 0.677,
        "TT_ASC": -0.6774
      },
      "E2_min_pair_rho": -0.6774,
      "E2_margin_to_threshold": -1.5774,
      "E2_pairs_at_sensitivity_0.85": 0,
      "E3_rho": 0.3522,
      "E3_margin_to_threshold": 0.8522,
      "E3_sign": "positive (OPPOSITE to hypothesised negative)",
      "verdicts": {
        "E1": true,
        "E2": false,
        "E3": false,
        "E4": true
      },
      "windows_accepted": 30
    },
    {
      "record": "mitdb/104",
      "spearman_pairs": {
        "canon_proj": 0.1043,
        "canon_TT": -0.1991,
        "canon_ASC": -0.1586,
        "proj_TT": -0.4857,
        "proj_ASC": -0.1061,
        "TT_ASC": -0.3166
      },
      "E2_min_pair_rho": -0.4857,
      "E2_margin_to_threshold": -1.3857,
      "E2_pairs_at_sensitivity_0.85": 0,
      "E3_rho": 0.7499,
      "E3_margin_to_threshold": 1.2499,
      "E3_sign": "positive (OPPOSITE to hypothesised negative)",
      "verdicts": {
        "E1": true,
        "E2": false,
        "E3": false,
        "E4": true
      },
      "windows_accepted": 30
    },
    {
      "record": "mitdb/105",
      "spearman_pairs": {
        "canon_proj": 0.588,
        "canon_TT": 0.4407,
        "canon_ASC": 0.2231,
        "proj_TT": 0.3829,
        "proj_ASC": -0.3998,
        "TT_ASC": -0.3068
      },
      "E2_min_pair_rho": -0.3998,
      "E2_margin_to_threshold": -1.2998,
      "E2_pairs_at_sensitivity_0.85": 0,
      "E3_rho": 0.5791,
      "E3_margin_to_threshold": 1.0791,
      "E3_sign": "positive (OPPOSITE to hypothesised negative)",
      "verdicts": {
        "E1": true,
        "E2": false,
        "E3": false,
        "E4": true
      },
      "windows_accepted": 30
    },
    {
      "record": "mitdb/106",
      "spearman_pairs": {
        "canon_proj": 0.7655,
        "canon_TT": 0.1471,
        "canon_ASC": 0.3295,
        "proj_TT": -0.3495,
        "proj_ASC": 0.4283,
        "TT_ASC": 0.2859
      },
      "E2_min_pair_rho": -0.3495,
      "E2_margin_to_threshold": -1.2495,
      "E2_pairs_at_sensitivity_0.85": 0,
      "E3_rho": 0.6761,
      "E3_margin_to_threshold": 1.1761,
      "E3_sign": "positive (OPPOSITE to hypothesised negative)",
      "verdicts": {
        "E1": true,
        "E2": false,
        "E3": false,
        "E4": true
      },
      "windows_accepted": 30
    },
    {
      "record": "mitdb/107",
      "spearman_pairs": {
        "canon_proj": 0.6561,
        "canon_TT": -0.5373,
        "canon_ASC": -0.0781,
        "proj_TT": -0.9568,
        "proj_ASC": -0.0412,
        "TT_ASC": 0.0509
      },
      "E2_min_pair_rho": -0.9568,
      "E2_margin_to_threshold": -1.8568,
      "E2_pairs_at_sensitivity_0.85": 0,
      "E3_rho": 0.7499,
      "E3_margin_to_threshold": 1.2499,
      "E3_sign": "positive (OPPOSITE to hypothesised negative)",
      "verdicts": {
        "E1": true,
        "E2": false,
        "E3": false,
        "E4": true
      },
      "windows_accepted": 30
    },
    {
      "record": "mitdb/108",
      "spearman_pairs": {
        "canon_proj": 0.1956,
        "canon_TT": 0.4225,
        "canon_ASC": 0.7268,
        "proj_TT": -0.6552,
        "proj_ASC": -0.2845,
        "TT_ASC": 0.6334
      },
      "E2_min_pair_rho": -0.6552,
      "E2_margin_to_threshold": -1.5552,
      "E2_pairs_at_sensitivity_0.85": 0,
      "E3_rho": 0.6877,
      "E3_margin_to_threshold": 1.1877,
      "E3_sign": "positive (OPPOSITE to hypothesised negative)",
      "verdicts": {
        "E1": false,
        "E2": false,
        "E3": false,
        "E4": true
      },
      "windows_accepted": 30
    },
    {
      "record": "mitdb/109",
      "spearman_pairs": {
        "canon_proj": -0.1217,
        "canon_TT": -0.24,
        "canon_ASC": -0.1212,
        "proj_TT": 0.5604,
        "proj_ASC": -0.8354,
        "TT_ASC": -0.5208
      },
      "E2_min_pair_rho": -0.8354,
      "E2_margin_to_threshold": -1.7354,
      "E2_pairs_at_sensitivity_0.85": 0,
      "E3_rho": 0.0309,
      "E3_margin_to_threshold": 0.5309,
      "E3_sign": "positive (OPPOSITE to hypothesised negative)",
      "verdicts": {
        "E1": true,
        "E2": false,
        "E3": false,
        "E4": true
      },
      "windows_accepted": 30
    }
  ]
}
```

</details>

<details>
<summary>cohort_summary.json</summary>

`53b7c6d2ef4da6a1c5551e89cd62fb1cf9d8ca95d862db7e9b0f11ce51429dd8`

```json
{
  "n_records_attempted": 10,
  "n_records_evaluated": 9,
  "missing_records": [
    {
      "record": "mitdb/110",
      "reason": "404: record 110 does not exist in PhysioNet mitdb 1.0.0 (48 records; 111 present, 110 absent). Pre-registered TIER-1 list defect; see METHODS_NOTES 2026-12-20."
    }
  ],
  "scope": "TIER-1 mitdb subset as pre-registered (101-110); 110 non-existent -> evaluated denominator = 9 existing records",
  "pass_fractions_evaluated": {
    "E1": 0.8889,
    "E2": 0.0,
    "E3": 0.0,
    "E4": 1.0
  },
  "pass_fractions_as_run_error_counted": {
    "E1": 0.8,
    "E2": 0.0,
    "E3": 0.0,
    "E4": 0.9
  },
  "cohort_pass": {
    "E1": true,
    "E2": false,
    "E3": false,
    "E4": true
  },
  "records": [
    "mitdb/101",
    "mitdb/102",
    "mitdb/103",
    "mitdb/104",
    "mitdb/105",
    "mitdb/106",
    "mitdb/107",
    "mitdb/108",
    "mitdb/109"
  ],
  "per_record": [
    {
      "record": "mitdb/101",
      "verdicts": {
        "E1": true,
        "E2": false,
        "E3": false,
        "E4": true
      },
      "e4_fraction": 1.0,
      "e1_overlap": true,
      "windows_accepted": 30,
      "runtime_s": 70.7
    },
    {
      "record": "mitdb/102",
      "verdicts": {
        "E1": true,
        "E2": false,
        "E3": false,
        "E4": true
      },
      "e4_fraction": 1.0,
      "e1_overlap": true,
      "windows_accepted": 30,
      "runtime_s": 77.2
    },
    {
      "record": "mitdb/103",
      "verdicts": {
        "E1": true,
        "E2": false,
        "E3": false,
        "E4": true
      },
      "e4_fraction": 1.0,
      "e1_overlap": true,
      "windows_accepted": 30,
      "runtime_s": 77.1
    },
    {
      "record": "mitdb/104",
      "verdicts": {
        "E1": true,
        "E2": false,
        "E3": false,
        "E4": true
      },
      "e4_fraction": 1.0,
      "e1_overlap": true,
      "windows_accepted": 30,
      "runtime_s": 77.3
    },
    {
      "record": "mitdb/105",
      "verdicts": {
        "E1": true,
        "E2": false,
        "E3": false,
        "E4": true
      },
      "e4_fraction": 1.0,
      "e1_overlap": true,
      "windows_accepted": 30,
      "runtime_s": 77.0
    },
    {
      "record": "mitdb/106",
      "verdicts": {
        "E1": true,
        "E2": false,
        "E3": false,
        "E4": true
      },
      "e4_fraction": 1.0,
      "e1_overlap": true,
      "windows_accepted": 30,
      "runtime_s": 77.0
    },
    {
      "record": "mitdb/107",
      "verdicts": {
        "E1": true,
        "E2": false,
        "E3": false,
        "E4": true
      },
      "e4_fraction": 1.0,
      "e1_overlap": true,
      "windows_accepted": 30,
      "runtime_s": 79.1
    },
    {
      "record": "mitdb/108",
      "verdicts": {
        "E1": false,
        "E2": false,
        "E3": false,
        "E4": true
      },
      "e4_fraction": 1.0,
      "e1_overlap": false,
      "windows_accepted": 30,
      "runtime_s": 77.1
    },
    {
      "record": "mitdb/109",
      "verdicts": {
        "E1": true,
        "E2": false,
        "E3": false,
        "E4": true
      },
      "e4_fraction": 1.0,
      "e1_overlap": true,
      "windows_accepted": 30,
      "runtime_s": 78.8
    }
  ],
  "seed": 1618,
  "executor": "Qwen (Arena sandbox, T-Q2/T-Q3 leg 2026-12-20)",
  "machine_sha": "83ff6f589cd32eb8",
  "timestamp_utc": "2026-12-20T11:29:57.833635+00:00",
  "libs": {
    "numpy": "1.26.4",
    "scipy": "1.14.1",
    "wfdb": "4.1.2",
    "pandas": "2.2.2",
    "matplotlib": "3.9.2",
    "sklearn": "1.5.1"
  },
  "denominator_note": "As-run summary counted the non-existent record 110 as a fail (E1 0.8, E4 0.9). Corrected denominator = 9 evaluated records (E1 0.8889, E4 1.0). No threshold changed; config MITDB_RECORDS left frozen pending WORK_ORDER_v2 amendment."
}
```

</details>

