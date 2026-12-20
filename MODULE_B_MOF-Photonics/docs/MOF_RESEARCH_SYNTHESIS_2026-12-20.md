# From Molecular Sieves to Processual Matter
![THE_TWO_LEAVES](../img/THE_TWO_LEAVES.png)
## Metal–Organic Frameworks as Candidate Substrates for Physical Information Processing

**LifeNode Research Collective · PHASE_1 · Module B · 20 December 2026**  
Research synthesis v0.1 · Proposed experiments · [CC BY-NC-SA 4.0](../../LICENSE)

[Module B](../README.md) · [Engineering specification](../SPEC.md) · [Falsification conditions](../FALSIFICATION.md) · [Polish draft](v0.1_spec_PL.md)

> Two leaves release the same amount of ethylene. One releases it in evenly spaced bursts. The other releases it in clusters. By the time we inspect the sensor, the air around both samples is clean. Could the sensor still tell us which leaf was which?

This question separates two jobs that LifeNode has assigned to the same material. A chemical sensor should follow an emission as faithfully as possible. A physical memory should retain some consequence of that emission after it ends. Slow recovery can help the second job and compromise the first. Module B needs a way to measure both.

The central proposal of this review is to test **how much timing information survives each physical transformation**. We begin with controlled gas histories and a single film. A useful first result would be a measured interval over which two histories remain distinguishable, together with a model that explains why. The experiment can succeed scientifically even if a simple adsorption model accounts for the entire effect.

**Scope and status.** This is a targeted synthesis of project documents and selected experimental literature. The studies use different materials, guests, temperatures and observables, so pooling their effect sizes would be misleading. This document reports no new LifeNode measurements, changes no formal gate and assigns no increase in technology readiness. The August specification and its three failure conditions remain the baseline. All tests introduced below are prospective.

## 1. How the question entered LifeNode

Early LifeNode sketches explored whether a metal–organic framework (MOF) could take over some functions attributed to a crystalline core. The ambition was broad. A material might respond to an environment, retain a trace of that encounter and change how it responds next time. The sketches called this a physical memory of rhythm.

The January 2026 EDEN integration notes divided those functions among materials. MOF-74(Zn) would respond to chemical exposure. UiO-66(Zr) and MIL-125(Ti) appeared in proposals for the local environment of the core. DUT-8(Ni) would carry a structural trace associated with *Ax_Reflection*, the project's term for retaining consequences of earlier events. Diamond nitrogen-vacancy (NV) centers would provide a spin interface. These assignments record design intent. Each requires evidence under the conditions of its intended use.

The [4 August specification](../SPEC.md) gave Line 2 a concrete input, ethylene, and a proposed optical route. A MOF-525 pre-filter precedes a Zn-MOF-74 sensing layer. A polished D-shaped fiber samples the coating through its evanescent field. Changes in optical phase would feed a photonic stage and eventually a spin interface. DUT-8(Ni) supplies a candidate memory layer. The specification also proposes rubidium vapor for nonlinear propagation and a connection to Module E.
![THE_MATERIAL_THAT_LISTENS](../img/THE_MATERIAL_THAT_LISTENS.png)
The August design made the hardware easier to discuss. It left one question difficult to answer. **What information must reach the far end for the transduction to count as successful?** Detecting a gas, measuring a dose, recognizing a rhythm and reconstructing a waveform impose increasingly demanding and sometimes different requirements on the instrument.

## 2. What the experiments establish

### 2.1 Ethylene and the other molecules in the room

A 2024 solid-state NMR study examined ethylene and ethane in mixtures on Mg-MOF-74, Zn-MOF-74 and UTSA-74. Co-adsorbed water and carbon dioxide reduced ethylene uptake and ethylene/ethane selectivity under the reported conditions [1]. This directly affects the interpretation of a proposed plant-facing sensor.

Imagine a humidity pulse followed by ethylene. Reverse their order and the optical responses might differ because water changes site occupancy. A classifier might recover the order perfectly while a calibration built in dry gas misreports ethylene concentration. The same observation could therefore be useful evidence for a sequence-sensitive device and a warning about the accuracy of an ethylene meter.

Module B should record humidity and carbon dioxide histories alongside the target gas. Compare the bare sensing film with the complete pre-filter stack. A nominal pore dimension alone cannot establish the selectivity of a deposited layer. Nor does evidence of adsorption establish the proposed unit-cell expansion or the target refractive-index change at 1 ppm. Guest uptake, lattice deformation and optical response need separate measurements.

### 2.2 A flexible framework can lose its flexibility during integration

In situ diffraction and X-ray absorption measurements documented substantial adsorption-induced deformation in DUT-8(Ni) [2]. A later study found a strong dependence on crystal size. In nitrogen at 77 K, crystals below roughly 500 nm showed adsorption characteristic of a rigid framework, while pronounced gating appeared above roughly 1 µm [3].

These dimensions belong to that experiment. Applying them as design limits for ethylene at ambient temperature would be premature. The important engineering consequence is that a batch selected for coating uniformity might behave differently from the powder used to justify it. The deposited film needs its own switching measurements, including particle size distribution, substrate, thickness and cycling history.

A separate study demonstrated a shape-memory phase in a flexible terpyridine framework after exposure to carbon dioxide at 195 K [4]. That work provides a useful example of how to identify a retained structure. Whether a DUT-8(Ni) film retains a distinguishable trace of an ethylene sequence at 15–35 °C remains open.

Three measurements deserve separate labels. An adsorption loop tracks loading along different pressure paths. A structural measurement asks which conformation persists after unloading. An electrical current–voltage loop measures a different response again. A result in any one channel needs an explicit model and independent checks before it can stand in for the others.

### 2.3 The optical fiber is already a credible starting point

Kim and colleagues demonstrated chemical sensing with MOF thin films on optical fibers [5]. This gives Module B an experimental precedent close to its first optical interface. The open question concerns the response of the selected coating, fiber geometry and gas mixture together.

Start with a reference fiber and a fiber carrying only the sensing film. Measure transmitted power as well as phase. Add the pre-filter and memory layer separately. If the full assembly distinguishes histories that the single film cannot, the comparison will help locate the additional time dependence. If the distinction disappears, it will identify where information was lost.

### 2.4 A MOF can change what an NV sensor can observe

In a nanoscale nuclear magnetic resonance experiment, researchers used a UiO-66 layer on diamond to restrict molecular diffusion near shallow NV centers. They detected a phosphorus-31 signal from confined trimethyl phosphate [6]. Confinement gave the molecules more time in the detection volume.
![THE_DIAMOND_AND_THE_CAGE](../img/THE_DIAMOND_AND_THE_CAGE.png)
This is a particularly useful precedent for LifeNode because it assigns the material a precise role in time. The framework changes the dynamics of the sample to bring them within reach of the instrument. The measured observable was a nuclear magnetic resonance signal. The experiment leaves the proposed optical phase-to-spin write mechanism unresolved.

There is a price to this form of observation. Slowing a molecule can improve detectability while changing the dynamics one hoped to observe. For each B–C experiment, specify which features may change and which must survive.

### 2.5 A transition can contain information absent from its endpoints

In July 2026, Banu and colleagues reported the formation of a photoinduced hidden state in a MOF [7]. With six-femtosecond laser pulses, time-resolved reflectance measurements revealed spectral changes associated with a new absorption band within about 30 femtoseconds. The authors combined spectroscopy and calculations to identify a short-lived intermediate with alternating stronger and weaker electronic bonds, a bond-order wave. Small atomic displacements followed. Calculations suggested that the resulting state may be polar.
![THIRTY_FEMTOSECONDS](../img/THIRTY_FEMTOSECONDS.png)
**Thirty femtoseconds describes formation.** Retention requires a separate measurement of how the response evolves after excitation. The study also gives no basis for assigning the same mechanism to MOF-525, Zn-MOF-74 or DUT-8(Ni) in the proposed stack.

The immediate lesson for Module B concerns measurement. If the relevant change occurs between two observations, endpoint measurements may conceal the mechanism. If the probe itself drives a transition, the experiment may record the history of illumination as well as the history of gas exposure. These are distinct ways an instrument can misrepresent a process.

## 3. Where does the history reside?

The same phase trace can arise from several physical histories. Gas can linger in a chamber, molecules can remain adsorbed, a framework can stay in a metastable conformation, and an interferometer can drift. Even a perfectly reversible sensor can appear to remember a pulse if the data acquisition software averages over a long window.

A minimal model for reasoning about those alternatives is

$$
c_{\mathrm{command}}(t) \rightarrow c_{\mathrm{film}}(t)
\rightarrow x(t) \rightarrow \Delta n_{\mathrm{eff}}(t)
\rightarrow \Delta\phi(t) \rightarrow y(t).
$$

Here the commanded concentration may differ from the concentration at the film. The internal state $x$ may include guest loading, conformation and temperature. The effective modal index determines the optical phase for a fixed path length. The recorded output $y$ also includes the detector response and processing. Probe illumination can act directly on $x$.
![THE_TRIAL_OF_MATTER](../img/THE_TRIAL_OF_MATTER.png)
This model suggests two distinct tests.

- **Transmission during exposure.** Give an observer access to the optical trace during the event. Can the observer recover a feature such as the interval between pulses?
- **Retention after exposure.** Hide the entire exposure trace. Give the observer only a fixed post-exposure measurement. Can the observer still recover that feature?

An instantaneous, reversible transducer could perform well on the first task and fail the second. A slow integrator could preserve total dose while erasing the intervals. A design that assigns transmission and retention to separate layers should measure the trade-off explicitly.

### Five independent questions

The following labels are local to this research note. They do not replace the numbered conditions in [FALSIFICATION.md](../FALSIFICATION.md).

| ID | Question | Evidence to collect | Main alternative explanation |
|---|---|---|---|
| B-D1 | Does exposure produce a response? | Calibrated signal relative to blanks | Flow, pressure or thermal transient |
| B-D2 | Can the target be distinguished? | Blinded mixtures and interferents | Cross-sensitivity or pre-filter delay |
| B-D3 | How long does a trace remain? | Response at fixed delays after verified clearance | Residual gas or instrument settling |
| B-D4 | Which histories can be distinguished? | Held-out sequence discrimination at matched dose | Recency, residual loading or run order |
| B-D5 | Which features survive transfer? | Same blinded task at successive readouts | Shared timing cue or electronic leakage |

The December work in Module G motivates this separation. A positive result under one comparison cannot settle every question about a signal. In particular, failures of the present E2 and E3 criteria in the reported ECG cohort do not decide the physics of a MOF. They do give a reason to require independent calibration before assigning a threshold such as $\theta = 0.70$ to optical hardware.

## 4. A first experiment that can change the design

### 4.1 Choose a history that defeats a trivial explanation
![SIX_PULSES_TWO_HISTORIES](../img/SIX_PULSES_TWO_HISTORIES.png)
Use six equal, non-overlapping ethylene pulses of identical width and amplitude. The following onset times are illustrative, expressed in arbitrary time units. Select the physical time unit from separate characterization of gas delivery and recovery before testing.

| History | Pulse onsets | Intervals |
|---|---|---|
| A | 0, 1, 4, 6, 10, 12 | 1, 3, 2, 4, 2 |
| B | 0, 4, 6, 7, 10, 12 | 4, 2, 1, 3, 2 |

Both histories have the same first pulse, final two pulses, total dose, duration and collection of intervals. Only their earlier ordering differs. This is a harder test than comparing a regular train with a clustered train, where interval variance alone can identify the class. Generate additional matched pairs for generalization. A decoder trained and tested on repeated presentations of this one pair establishes discrimination of that pair only.

Verify the delivered waveforms with an independent reference at the sample. Define the start of the retention interval by a predeclared gas-clearance rule. Keep the elapsed time since the last pulse comparable across classes. Record clearance time separately and test whether it predicts the label. If clearance itself reveals the answer, attribution to the film remains unresolved.

### 4.2 Give ordinary kinetics a fair chance

A single relaxing variable can retain information about the order of pulses. For example, take a low-coverage approximation with response gain $k$ and relaxation time $\tau$.

$$
\frac{dx}{dt}=k c(t)-\frac{x}{\tau},
\qquad
x(T)=x(0)e^{-T/\tau}+k\int_0^T c(t)e^{-(T-t)/\tau}\,dt.
$$

Equal total dose fixes the unweighted integral. It leaves the exponentially weighted integral free to differ. Even the matched pair above may therefore be distinguishable with one ordinary relaxation time.

This gives the project a strong first computational task. Fit a chamber model and a single-time-constant film model on separate calibration traces. Add a multi-timescale or saturating adsorption model when justified by calibration. Freeze the models before presenting the blinded test histories. Search for new pulse pairs predicted to leave similar terminal loading under those models, within calibration uncertainty.

If the experiment separates those pairs reproducibly, the fitted models are missing something. Structural measurements can then test whether the missing variable is a conformation. A failure of the model alone cannot identify that variable.

### 4.3 Locate the source of the trace

| Comparison | What it can reveal |
|---|---|
| Empty chamber and uncoated reference fiber | Gas delivery, thermal drift and optical settling |
| Zn-MOF-74 alone, then with MOF-525 | Added delay, interference rejection and optical loss |
| DUT-8(Ni) alone, then integrated | Whether its contribution survives deposition and stacking |
| Dry gas and controlled humidity/CO₂ histories | Competition for sites and environmental confounding |
| Dark exposure with a common final read versus repeated probing | Whether illumination changes the retained response |
| Fresh specimens versus repeated cycles with a defined reset | Carryover, fatigue and irreversible damage |

Include a light-only control and a temperature-matched control. When feasible, use separate specimens for different read delays so that early measurements cannot alter later ones. An independent structural measurement, such as a calibrated Raman spectrum, needs its own illumination control.

### 4.4 Decide the interpretation before observing the labels

Randomize history order within independently prepared batches. Keep all windows from one exposure together. Reserve complete specimens and acquisition days for final evaluation. Exclude filenames, timestamps, valve commands and gas-reference traces from the decoder. Give the retention decoder only the prespecified post-exposure interval.

For a balanced two-history task, report balanced accuracy, uncertainty across independent preparations and a label-permutation baseline that respects the randomization blocks. Compare against predictions from the frozen kinetic models under the same noise and readout assumptions. Report the full curve across delays and identify the primary delay in advance.

Before the confirmatory run, specify the minimum useful effect, sample count, exclusion rules, acceptable reference-channel leakage, baseline drift, reset tolerance and treatment of multiple delays. Estimate these from independent pilot data and the intended use. No numerical pass threshold is assigned here.

| Observed outcome | Defensible interpretation |
|---|---|
| Only the exposure trace distinguishes A and B | Timing information passed through the sensor during exposure |
| A blank or reference channel also distinguishes A and B | The experiment has not isolated a material contribution |
| Post-exposure discrimination agrees with ordinary kinetics | The device has useful fading memory over the measured interval |
| Discrimination exceeds the frozen models on held-out specimens | Further investigation of unmodeled state variables is warranted |
| No detectable distinction after clearance | Report the sensitivity bound, tested histories and delay range |

Preserve negative and inconclusive outcomes separately. A broken reference channel makes a run inconclusive. A valid measurement with enough sensitivity to exclude the minimum useful effect can reject a specific device requirement.

## 5. Engineering consequences for Line 2
![THE_OBSERVER_LEFT_FINGERPRINTS](../img/THE_OBSERVER_LEFT_FINGERPRINTS.png)
### Phase budget and choice of light

For a fixed interaction length $L$ and vacuum wavelength $\lambda$, a first estimate of the optical response is

$$
\Delta\phi(t)=\frac{2\pi}{\lambda}\int_0^L \Delta n_{\mathrm{eff}}(z,t)\,dz
\approx \frac{2\pi L}{\lambda}\,\Gamma\,\Delta n_{\mathrm{film}}(t).
$$

The dimensionless sensitivity factor $\Gamma$ approximates how a film-index change affects the guided mode. Determine it for the actual fiber, coating, wavelength and polarization. Strain and changes in optical path length require additional terms.

For illustration, take $L=10$ mm, $\lambda=1550$ nm and the specification's proposed film-index change of $10^{-4}$. The estimate is $4.05\,\Gamma$ radians. At $\Gamma=10^{-3}$ it becomes approximately 4.05 milliradians. Neither value is a measured response at 1 ppm. A noise figure near one microradian is meaningful only with a bandwidth, averaging time and drift specification. A system that resolves a fast phase step may still lose an hour-long chemical trajectory to drift.

The [concept illustration](../img/module_B_MOF-Photonics_transduction.png) shows a 432 nm carrier. The specification separately identifies 532 nm for NV pumping and leaves the fiber wavelength open. A reported MOF-525 spectrum includes absorption features around 411 and 528 nm [8]. Measure the spectrum of the deposited film and the light reaching it from each source. A downstream pump matters here only if its light reaches the coating. Select the probe wavelength using measured loss, phase sensitivity and perturbation.

### The electrical boundary and the spin interface

The proposed homodyne receiver driving a conventional electro-optic modulator introduces an analog electrical signal. That route can remain free of analog-to-digital conversion in the coupling loop. A stricter claim of an entirely optical signal path requires a different implementation or a narrower system boundary. Document both boundaries explicitly and keep digital analysis offline.

In standard NV spin protocols, green light prepares and reads the spin, while a resonant microwave field can drive coherent rotations [9]. A phase shift on the 532 nm pump therefore needs an explicit mechanism connecting it to the desired spin observable. Test that bridge independently with a known phase input, an intensity-matched control and a measured spin response. A positive fiber result can stand on its own while this question remains open.

The same discipline applies to rubidium stabilization, the proposed mapping from hexagonal channels to S3 and the ASCALON interface. Each stage must show which feature it preserves or improves relative to a bypass measurement. For Module H, a useful comparison would ask whether an optical correlator preserves the distinction between matched pulse histories under realistic loss and noise.

## 6. What to build first

| Stage | Deliverable | Decision it supports |
|---|---|---|
| Zero-Build | Phase and drift budget, chamber and film models, matched pulse library, blinded synthetic benchmark | Which histories and timescales can discriminate competing models? |
| Single film | Calibrated ethylene response with humidity, CO₂ and illumination controls | Which coating warrants integration? |
| Layer comparison | Response and recovery curves for each layer and their combinations | Where is timing information gained, blurred or retained? |
| Fiber integration | Phase, loss, drift and held-out discrimination versus a reference arm | Can the optical channel carry the selected feature? |
| Cross-substrate test | Same history labels evaluated at the material, optical and spin interfaces | Which transformation limits transfer? |

The existing [three falsification conditions](../FALSIFICATION.md) still govern the v0.1 design. They concern ethylene detection at or above 1 ppm with at least 15 dB SNR, thermal stability across 15–35 °C for at least 48 hours, and the specified DUT-8(Ni) hysteresis requirement. A future work order should define the SNR convention, allowable phase drift and separate structural and electrical observables before execution. Any revision to the original criteria should be dated and explicit.

For each run, retain the planned and delivered histories, sample identifiers, geometry, environmental records, probe settings, raw traces, calibration version, model parameters, analysis revision and exclusions. Archive each run under a unique identifier. A rerun should retain a link to the original and its reason. Independent replication needs a separately executed measurement or analysis with its provenance recorded.

Three outcomes could justify independent instruments. A rapidly reversible film could support time-resolved chemical sensing. A reproducible slow response could support a passive exposure indicator. A device that discriminates the order of earlier events under matched conditions could support a physical sequence sensor. Each has a different useful lifetime, reset requirement and calibration problem.

## 7. What would count as progress?

Return to the two leaves. Suppose the optical signal identifies the correct history during exposure, loses it after ten minutes, and retains only total dose after an hour. Those are illustrative outcomes. Together they would tell us which question to ask at each delay, when to interrogate the sensor and what a downstream device could still recover.

The most informative early result for LifeNode may be a map of **what survives, for how long, through which transformation, and at what cost to the process being observed**.

That map would remain useful even if the proposed spin interface never works.

---

## Sources and provenance

The internal design history draws on the [English specification](../SPEC.md), [Polish draft](v0.1_spec_PL.md) and six early project materials supplied for this review. The working notes are listed to make the origin of the ideas explicit. They carry no independent evidentiary weight for material performance.

- *MOF-y w kontekście LifeNode*
- *MOF-y i rdzeń kryształowy*
- *Połączenie MOF-ów z Q-Core*
- *FIZYCZNA INTEGRACJA Q-CORE i MOFów W EDENIE*
- *Q-CORE+MOFy*
- *Transdukcja Bez Konwersji — Ocena Strategiczna Technologii MOF, NV-Center i Biohybrydów w Realizacji Membrany Hybrydowej LifeNode*

### Selected literature

1. [Effect of Co-Adsorbed Guest Adsorbates on the Separation of Ethylene/Ethane Mixtures on Metal-Organic Frameworks with Open Metal Sites](https://doi.org/10.1002/chem.202401006). *Chemistry – A European Journal* (2024). [Abstract](https://pubmed.ncbi.nlm.nih.gov/38625163/).
2. [Exceptional adsorption-induced cluster and network deformation in the flexible metal-organic framework DUT-8(Ni) observed by in situ X-ray diffraction and EXAFS](https://doi.org/10.1039/C5CP02180D). *Physical Chemistry Chemical Physics* (2015).
3. [Tuning the gate-opening pressure and particle size distribution of the switchable metal-organic framework DUT-8(Ni) by controlled nucleation in a micromixer](https://doi.org/10.1039/C7DT02809A). *Dalton Transactions* (2017).
4. [Shape-Memory Effect Triggered by π–π Interactions in a Flexible Terpyridine Metal–Organic Framework](https://doi.org/10.1021/acsmaterialslett.3c00068). *ACS Materials Letters* (2023). [Open text](https://pmc.ncbi.nlm.nih.gov/articles/PMC10074452/).
5. Kim et al. [Metal–Organic Framework Thin Film Coated Optical Fiber Sensors: A Novel Waveguide-Based Chemical Sensing Platform](https://doi.org/10.1021/acssensors.7b00808). *ACS Sensors* (2018).
6. [Using Metal–Organic Frameworks to Confine Liquid Samples for Nanoscale NV-NMR](https://doi.org/10.1021/acs.nanolett.2c03069). *Nano Letters* (2022). [Open manuscript](https://arxiv.org/abs/2209.05308).
7. Banu et al. [Ultrafast Formation of a Photoinduced Hidden State Driven by a Bond-Order Wave in a Metal-Organic Framework](https://doi.org/10.1103/x43y-61c1). *Physical Review Letters* (2026). The mechanistic account above follows the [authors’ institutional summary](https://admissions.isct.ac.jp/en/news/mgy32nipxgp2).
8. [Comparative characterization of MOF-525 and cobalt-modified MOF-525](https://pmc.ncbi.nlm.nih.gov/articles/PMC10888103/), Figure 2c (2024). Cited only for the reported absorption spectrum.
9. [Principles and techniques of the quantum diamond microscope](https://doi.org/10.1515/nanoph-2019-0209). *Nanophotonics*. [Open manuscript](https://arxiv.org/abs/1910.00061).

[Return to Module B](../README.md) · [PHASE_1](../../README.md)

