# AF Patent + DIA 2010 Report: Deep Research Findings

**Compiled:** June 28, 2026  
**Sources:** Primary documents retrieved directly from official repositories; secondary sources labeled.

---

## PART I — US AIR FORCE PATENT 6,470,214 B1

### Bibliographic Record

| Field | Value |
|---|---|
| Patent Number | US 6,470,214 B1 |
| Full Title | "Method and device for implementing the radio frequency hearing effect" |
| Inventors | James P. O'Loughlin; Diana L. Loree |
| Assignee | United States Department of the Air Force |
| Application Number | US08/766,687 |
| Filing Date | December 13, 1996 |
| Grant Date | October 22, 2002 |
| Expiration | December 13, 2016 (lapsed earlier due to nonpayment of maintenance fees — fee lapsed October 22, 2010) |
| Status | Expired — Fee Related |
| Source | https://patents.google.com/patent/US6470214B1 |

**Verified from primary source:** Google Patents — full patent text retrieved.

---

### Full Abstract (verbatim from patent)

> "A modulation process with a fully suppressed carrier and input preprocessor filtering to produce an encoded output; for amplitude modulation (AM) and audio speech preprocessor filtering, intelligible subjective sound is produced when the encoded signal is demodulated using the RF Hearing Effect. Suitable forms of carrier suppressed modulation include single sideband (SSB) and carrier suppressed amplitude modulation (CSAM), with both sidebands present."

---

### Background of the Invention (verbatim from patent)

> "This invention relates to the modulating of signals on carriers, which are transmitted and the signals intelligibly recovered, and more particularly, to the modulation of speech on a carrier and the intelligible recovery of the speech by means of the Radio Frequency Hearing Effect.
>
> The Radio Frequency ('RF') Hearing Effect was first noticed during World War II as a subjective 'click' produced by a pulsed radar signal when the transmitted power is above a 'threshold' level. Below the threshold level, the click cannot be heard.
>
> The discovery of the Radio Frequency Hearing Effect suggested that a pulsed RF carrier could be encoded with an amplitude modulated ('AM') envelope. In one approach to pulsed carrier modulation, it was assumed that the 'click' of the pulsed carrier was similar to a data sample and could be used to synthesize both simple and complex tones such as speech. Although pulsed carrier modulation can induce a subjective sensation for simple tones, it severely distorts the complex waveforms of speech, as has been confirmed experimentally.
>
> The presence of this kind of distortion has prevented the click process for the encoding of intelligible speech. An example is provided by AM sampled data modulation. Upon demodulation the perceived speech signal has some of the envelope characteristics of an audio signal. Consequently a message can be recognized as speech when a listener is preadvised that speech has been sent. However, if the listener does not know the content of the message, the audio signal is unintelligible.
>
> The attempt to use the click process to encode speech has been based on the assumption that if simple tones can be encoded, speech can be encoded as well, but this is not so. A simple tone can contain several distortions and still be perceived as a tone whereas the same degree of distortion applied to speech renders it unintelligible."

---

### All Independent Claims (verbatim from patent)

The patent contains **3 claims total**; Claim 1 is the only independent claim. Claims 2 and 3 depend on Claim 1.

**Claim 1 (Independent):**

> "A method of encoding an input audio signal a(t) to produce a double sideband output signal having a ω_c carrier frequency, which when transmitted to the head of a receiving subject, will by the radio frequency hearing effect induce a thermal-acoustic signal in the bone/tissue material of the head that replicates the input audio signal and is conducted by the bone/tissue structure of the head to the inner ear where it is demodulated by the normal processes of the cochlea and converted to nerve signals which are sent to the brain, thereby enabling intelligible speech to be perceived by the brain as any other nerve signal from the cochlea, the method comprising:
>
> applying an input audio signal a(t) to an audio pre-distortion filter with an As(f) filter function to produce a first output signal a(t)As(f);
>
> adding a very low frequency bias A to the first output signal to produce a second output signal a(t)As(f)+A;
>
> applying the second output signal to a square root processor to produce a third output signal (a(t)As(f)+A)^½;
>
> applying the third output signal to a balanced modulator to produce a double sideband output signal (a(t)As(f)+A)^½ sin(ω_c t), where ω_c is the carrier frequency; and
>
> transmitting the double sideband output signal to the head of the receiving subject."

**Claim 2 (Dependent):**

> "The method of claim 1, wherein the As(f) filter function step further comprises the step of de-emphasizing the high frequency content."

**Claim 3 (Dependent):**

> "The method of claim 1, wherein the further step of suppressing one of the sidebands of the double sideband output signal is done resulting in a single sideband modulation transmission."

---

### What the Patent Claims to Achieve

The patent claims a **specific encoding method** — not merely the phenomenon itself — to produce intelligible speech transmission via the RF Hearing Effect. The key technical contribution is:

1. **Problem identified:** Prior pulsed-carrier AM modulation (the "click process") produces audible tones but generates nonlinear harmonic distortion that renders complex speech unintelligible.
2. **Solution:** Use AM with a **fully suppressed carrier** (double-sideband suppressed carrier, DSSC, or single-sideband, SSB), combined with:
   - A pre-distortion audio filter that de-emphasizes high-frequency content by **40 dB per decade**
   - Addition of a low-frequency DC bias term to maintain positivity
   - **Square root processing** of the pre-distorted signal before modulation
3. **Result claimed:** The encoded signal, when demodulated by the thermoelastic mechanism of the brain, will produce an undistorted acoustic replication of the original speech.

**Physical mechanism described:** The RF Hearing Effect is modeled as a thermal-to-acoustic transducer. RF energy absorbed in brain tissue causes thermal expansion/contraction, producing acoustic pressure waves conducted to the cochlea. The brain is modeled as a sphere of ~7 cm radius, with a lower cutoff break frequency for acoustic impedance of ~3,547 Hz.

---

### Stated Power Levels and Frequency Parameters

The patent does **not specify transmission range** or operational frequency in the claims. In the detailed description:

- The worked calculation uses a **1 GHz RF carrier** at **100 mW/cm²** (within the ANSI exposure limit for 10-second exposures at 1 GHz).
- This yields a calculated sound pressure level of **~50 dB** — described as "approximately the level of a normal male voice at one meter."
- The inventors note the calculation omits several loss sources, and the actual sound level would be "somewhat lower."
- The frequency of the acoustic signal (speech) operates in the range of ~300–3,000 Hz — below the 3,547 Hz acoustic cutoff frequency of the spherical brain model.
- The auditory pre-distortion filter applies a **−40 dB/decade roll-off** to de-emphasize high frequencies.

**No explicit operating range (distance from transmitter) is stated in the patent claims or description.** The description concerns the encoding method, not transmission distance.

---

### Is It Theoretical or a Described Built Device?

**Hybrid:** The patent describes both a theoretical framework (the thermoelastic demodulation model, mathematical derivations) and a **physical circuit implementation** (FIG. 4 shows an analog circuit with specific components: constant-K low-pass filter, diode-based square root processor, balanced modulator with transformers).

Per the inventors' own Air Force memorandum (cited in secondary sources): *"the fact that when the signal is processed by the teachings of the invention the signal is intelligible has also been experimentally demonstrated."* Prior experiments using simple AM modulation at the Air Force Phillips Laboratory (week of October 24, 1994) produced barely intelligible speech where subjects could only recognize messages if pre-advised of the content. The new method (DSSC with square-root preprocessing) is claimed to resolve this.

**The Air Force disclosure form for this invention listed the first application as "Psychological Warfare."** (Source: secondary — Gavin Publishers article on Frey effect, https://www.gavinpublishers.com/article/view/the-frey-effect-of-microwave-sonic-weapons)

---

## PART II — RELATED PATENTS IN THE RF HEARING LINEAGE

### Patent US 6,587,729 B2 (Follow-on Air Force Patent)

| Field | Value |
|---|---|
| Patent Number | US 6,587,729 B2 |
| Title | "Apparatus for audibly communicating speech using the radio frequency hearing effect" |
| Inventors | James P. O'Loughlin; Diana L. Loree |
| Assignee | United States Department of the Air Force |
| Application Number | US10/131,626 |
| Filing Date | April 24, 2002 |
| Grant Date | July 1, 2003 |
| Priority | Divisional of US08/766,687 (same filing as '214 patent, December 13, 1996) |
| Expiration | December 13, 2016 |
| Status | Expired — Fee Related |
| Source | https://patents.google.com/patent/US6587729B2 |

**Relationship to '214:** This is a divisional patent covering the **apparatus** (hardware implementation) while the parent '214 patent covers the **method** (encoding process). The technical content is substantially identical; the division was made to separately claim the physical device embodiment. Both patents share the same filing date priority.

The apparatus claims cover the physical implementation: the pre-distortion filter, bias addition, square root processor, balanced modulator, and transmission of the encoded signal. The "spherical demodulator" (the head) is identified as the receiver.

---

### Patent US 4,858,612 A (Stocklin)

| Field | Value |
|---|---|
| Patent Number | US 4,858,612 A |
| Title | "Hearing Device" |
| Inventor | Philip L. Stocklin |
| Assignee | Mentec AG |
| Filing Date | December 19, 1983 |
| Grant Date | August 22, 1989 |
| Expiration | August 22, 2006 |
| Source | https://patents.google.com/patent/US4858612A/en |

**What it claims:** A method and apparatus for simulation of hearing in mammals by introducing a **plurality of microwave signals at different frequencies** into the region of the auditory cortex directly. Unlike the Frey thermoelastic mechanism (which produces acoustic waves through thermal expansion), Stocklin's theory posits that the auditory cortex itself normally produces microwave signals as part of EEG potentials, and that introducing simulated microwave signals at those frequencies directly stimulates the auditory cortex. A microphone converts sounds to electrical signals; a processor generates multiple microwave frequencies from those signals; the multifrequency microwaves are applied to the brain region of the auditory cortex.

**Technical significance:** Stocklin's approach is fundamentally different from the Frey/O'Loughlin thermoelastic mechanism. It claims to operate by direct neuroelectrical modulation of the cortex rather than cochlear acoustic stimulation. The theoretical basis (that the auditory cortex emits microwave signals) has not been independently validated in peer-reviewed literature; it is considered highly speculative by mainstream bioelectromagnetics researchers.

---

### Patent US 4,877,027 A (Brunkan)

| Field | Value |
|---|---|
| Patent Number | US 4,877,027 A |
| Title | "Hearing System" |
| Inventor | Wayne B. Brunkan |
| Filing Date | 1987 |
| Grant Date | October 31, 1989 |
| Source | https://patents.google.com/patent/US4877027A/en |

**What it claims:** Sound is induced in a person's head by radiating with **microwaves in the range of 100 MHz to 10,000 MHz** modulated with frequency-modulated bursts. Each burst consists of 10–20 uniformly spaced pulses grouped tightly together, with burst width between 500 nanoseconds and 100 microseconds, and pulse width in the range of 10 nanoseconds to 1 microsecond. The bursts are frequency-modulated by the audio input.

**Key specification verbatim (from patent abstract):** *"Sound is induced in the head of a person by radiating the head with microwaves in the range of 100 megahertz to 10,000 megahertz that are modulated with a particular waveform. The waveform consists of frequency modulated bursts."*

The inventor states: *"I have discovered that a pulsed signal on a radio frequency carrier of about 1,000 megahertz (1000 MHz) is effective in creating intelligible signals inside the head of a person if this electromagnetic (EM) energy is projected through the air to the head of the person."*

**Technical note:** The patent specifies that *"inasmuch as microwaves can damage human tissue, any projected energy must be carefully regulated to stay within safe limits."* It suggests a standard voltage of ~50% of peak audio voltage to reduce heating and spurious audio.

---

### Lineage Summary Table

| Patent | Year | Inventor/Org | Mechanism | Key Claim |
|---|---|---|---|---|
| US 4,858,612 (Stocklin) | 1989 | Philip Stocklin / Mentec AG | Direct auditory cortex microwave stimulation | Multifrequency microwaves at cortex frequencies |
| US 4,877,027 (Brunkan) | 1989 | Wayne Brunkan (individual) | Thermoelastic (Frey) — FM bursts | 100 MHz–10 GHz pulsed, FM modulated for intelligible speech |
| US 6,470,214 (O'Loughlin/Loree) | 2002 | USAF | Thermoelastic — DSSC with √ preprocessing | Method for intelligible speech via DSSC + square root preprocessing |
| US 6,587,729 (O'Loughlin/Loree) | 2003 | USAF | Same as '214 | Apparatus (hardware) for same |

---

## PART III — TECHNICAL CRITIQUE AND FEASIBILITY ASSESSMENT

### Scientific Consensus on the Frey/RF Hearing Effect

The underlying phenomenon is **scientifically established and extensively replicated.** Key verified facts:

1. **Frey (1962):** First systematic study. Pulsed microwaves (0.4–3.0 GHz) produced auditory sensations in humans at average power densities as low as **0.4 μW/cm²** at carrier frequencies of 1310 MHz and 2982 MHz. Sensation perceived as buzzing or clicking. Threshold peak power density: ~80 mW/cm² at 1.245 GHz. (Source: Frey, *Journal of Applied Physiology*, 1962, PDF at https://www.smartmetereducationnetwork.com/uploads/health/GE%20Report-Human-Auditory-System-Response-to-Modulated-Electromagnetic-Energy-1962.pdf)

2. **Sharp and Grove (1974, Walter Reed Army Institute of Research):** First demonstration of intelligible word transmission using the Frey effect. Subjects could hear and identify 9 spoken words. Technique: transmit a pulse every time the voice waveform crosses zero. Limitation explicitly noted: *"Communication of more complex words and of sentences was not attempted because the averaged densities of energy required to transmit longer messages would approach the current 10 mW/cm² limit of safe exposure."* (Secondary: bio.net post citing Justesen)

3. **Thermoelastic mechanism confirmed:** Guy, Chou, and others confirmed via physical measurement (hydrophones in animal brains and head phantoms) that the mechanism is thermoelastic expansion of tissue — a calculated temperature rise of only **5 × 10⁻⁶ °C** per pulse at threshold. (Source: Guy, *Microwave-Induced Acoustic Effects*, 1975, http://www.gbppr.net/mil/havana/guy1975.pdf)

---

### Peer Review of the O'Loughlin Patent's Specific Claims

**Foster, Garrett, Ziskin (2021) — "Can the Microwave Auditory Effect Be 'Weaponized'?"**  
*Frontiers in Public Health*, PMC8733248 — https://pmc.ncbi.nlm.nih.gov/articles/PMC8733248/

This is the most rigorous published technical critique directly relevant to the patent's feasibility:

| Assessment | Finding |
|---|---|
| Basic effect (clicks/buzzes) | Real and well-established |
| Feasibility of intelligible speech at range | "For reasons of effect size and practicality this appears unlikely" |
| Equipment requirements | "Existing microwave systems can produce pulses with sufficient fluence to induce unexpected and perhaps frightening auditory sensations, but the equipment is large and would be very obvious" |
| Threshold fluence | ≈ 0.02–0.4 J/m² for low-GHz pulses |
| Harm threshold (intracranial pressure) | ~20 Pa (Lin's suggested tissue-injuring level) |
| Stress-confinement-limited maximum fluence at 1 GHz | 130 J/m² (peak acoustic pressure ~0.3 kPa, 144 dB) |
| Brain damage thresholds | Pressure "likely to fall short of thresholds for damaging the brain" at reasonable upper-limit exposures |
| Conclusion | "There are easier ways to harass or harm an adversary" |

**Specific technical limits identified by Foster et al.:**

- For millimeter waves (smaller equipment): shallower energy penetration and strong skull attenuation offset the smaller transmitter size.
- An AN/FPS-67B radar (antenna 37 × 15 meters) generates sufficient pulses at 1.3 GHz to produce *"obvious and distracting but not distressing"* auditory responses at 45 meters, at an RF field strength of 4.6 kV/m. This is the type of equipment required.
- Whether covert systems capable of the required pulse fluences exist is *"not publicly known."*

**Commentary on O'Loughlin patent specifically (from Google Groups sci.psychology.misc post citing internal Air Force documents):**  
https://groups.google.com/g/sci.psychology.misc/c/6LCXCwd88O8

- The draft patent includes a worked calculation using 1 GHz at 100 mW/cm², yielding ~50 dB SPL.
- The prior AM experiments at Phillips Laboratory (October 1994) produced speech that was recognizable only with pre-knowledge — confirming the distortion problem the patent seeks to solve.
- O'Loughlin states in the letter to the Judge Advocate that the DSSC method with square-root preprocessing *"will produce an undistorted subjective sound"* and that intelligible speech *"has also been experimentally demonstrated."*
- The analysis notes: the calculation omits several loss factors; actual sound levels would be lower. The 100 mW/cm² figure is at the ANSI safety limit for 10-second exposures at 1 GHz.

**National Academies of Sciences (2020) — Havana Syndrome Assessment:**  
https://www.ncbi.nlm.nih.gov/books/NBK566405/

The NASEM committee identified pulsed radio frequency energy as the most plausible cause of "Havana Syndrome" symptoms — identifying the Frey effect mechanism as capable of producing the reported pressure sensations and auditory effects. This is the strongest recent institutional validation of the basic phenomenon as operationally relevant.

**Key limitation for long-range covert use (consensus across sources):**

1. **Power-distance tradeoff:** To produce clear intelligible speech, power densities approaching or exceeding safety limits are required. At distance, this requires large, visible transmitters.
2. **Spectral complexity problem:** Sharp and Grove demonstrated single words; sentences require sustained average power densities approaching the 10 mW/cm² exposure limit (1974 safety standard).
3. **Individual hearing variability:** The RF hearing effect requires the subject to have normal high-frequency acoustic hearing above ~5 kHz (as determined by Frey; confirmed in multiple studies). People with high-frequency hearing loss do not perceive the effect.
4. **No public peer-reviewed demonstration** of fully intelligible sentence-level speech at covert operational ranges (beyond a few meters with lab equipment) has been published.

---

## PART IV — DIA 2010 DOCUMENT: "ANOMALOUS ACUTE AND SUBACUTE FIELD EFFECTS ON HUMAN BIOLOGICAL TISSUES"

### Provenance and Public Availability

**VERIFIED PUBLIC FOIA RELEASE.** The document exists as an official public release from the DIA's FOIA Electronic Reading Room.

| Field | Value |
|---|---|
| Official Title | "Anomalous Acute and Subacute Field Effects on Human Biological Tissues" |
| Document Type | Defense Intelligence Reference Document (DIRD) |
| Program Area | Acquisition Threat Support |
| Date | 11 March 2010 |
| ICOD (Information Cutoff Date) | 1 December 2009 |
| Classification at release | UNCLASSIFIED (with redactions under b(3):10 USC 424 and b(6)) |
| Program | Advanced Aerospace Weapon System Applications (AAWSA) Program |
| Author | Redacted — b(6); attributed by researchers to Dr. Christopher "Kit" Green, M.D., Ph.D. |
| Prepared by | Defense Intelligence Agency (specific unit redacted) |
| DIRD Number | Document 26 in the AAWSAP DIRD series (of 38 total DIRDs) |
| Official URL | https://www.dia.mil/FOIA/FOIA-Electronic-Reading-Room/FileId/170026/ |
| Mirror (Black Vault) | https://documents2.theblackvault.com/documents/dia/AAWSAP-DIRDs/DIRD_26-DIRD_Anomalous_Acute_and_Subacute_Field_Effects_on_Human_Biological_Tissues.pdf |

**Note on "DIA-603-001-00":** This designation does not appear in the document itself. The document is identified within the AAWSAP DIRD series as Document 26. The classification number DIA-603-001-00 appears to be cited only in secondary or derived references; it is **not confirmed as the document's official internal designation** from the primary source.

---

### Author Attribution

The document's author field is redacted (b(6) — personal privacy exemption). However:
- The document is universally attributed by researchers to Dr. Christopher "Kit" Green, M.D., Ph.D., F.A.A.F.S., described on the title page of a related (companion) document as "Fellow, Neuroimaging."
- Dr. Green confirmed in an April 2022 phone call (reported by journalist Jack Brewer, https://ufotrail.blogspot.com/2022/04/the-ufo-injury-study-that-wasnt.html) that he authored the paper and that his conclusion is the injuries were caused by **human technology**, not extraterrestrial.
- Green is a professor at Wayne State University School of Medicine (forensic neuroimaging) and a former CIA officer (1969–1985) who served as Assistant National Intelligence Officer for Science and Technology.

---

### Document Structure

| Chapter | Title |
|---|---|
| Preface and Summary | Preface and Summary |
| Chapter One | Definition of Topic and Domain of this Study |
| — A | What is addressed in this review |
| — B | What is not addressed in this review |
| Chapter Two | Background: What is Thought to Cause Harm? |
| — A | Setting the Stage: What others have said openly about injury caused by EMR Field Effects |
| — B | Newly Unclassified Material |
| — C | Field effects and hearing / communications |
| — D | Relationships of Physics and Biophysics to Injuries |
| Chapter Three | How Damage Occurs |
| — A | The effects that burn |
| — B | The enigma of "non-thermal" wheals and localized "burns" |
| — C | Some thoughts on neurological correlates |
| Chapter Four | Applicable Subacute Injury Effects |
| Chapter Five | Cognitive and Neural Injury Mechanisms and Effects |
| References & Working Databases | — |
| Appendix A | Schuessler Catalog of UFO-Related Human Physiological Effects (Frequency Distribution) |
| Appendix B | Green/Morris ICD Case Inputs From Multiple Data Sources |
| Appendix C | Green/Morris ICD-Codes versus Environmental Effects after Vallée CE2,CE4,CE5 ratings |

---

### Full Verbatim Conclusions (from Summary and Preface)

**Preface — Key Case:**

> "Several years ago three previous fit and active individuals experienced an anomalous ['irregular, incongruous and inconsistent with their domain'] aerospace-related event. Within 72 hours they suffered medical signs and symptoms [acute and subacute effects]. These included almost immediate erythema (heat and redness) over exposed [to the presumed source of an electromagnetic radiation] skin, and varying degrees of the following as a function of their body-surface exposure times: fever, pain, headaches, numbness and parasthesiae, malaise, diarrhea, loss of hair and alopecia, skin eruptions/boils, cardiac palpitations, beginnings of what were to become chronic headaches and symptoms of insomnia and other sleep and dream disturbances, moderate to occasional severe anxiety and insomnia. Two of the persons also experienced photophobia (extreme sensitivity to light), dry and scratchy-stinging eyes, and extreme inflamed blood-shot sclerae (whites of the eyes) with soft tissue swelling of the eyelids. One of the three experienced moderate blood dyscrasia and signs of radiation illness, and over several years developed signs of malignant transformations."
>
> "Extensive, but controversial investigations revealed the three had been subjected to an accidental exposure in the near-field [meters] to a broad-band ultrahigh radiofrequency mixed radiation of RF (radio frequency), NIEMR (non-ionizing electromagnetic radiation) & microwave energies [including non-specific and un-measured induced ionizing effects, probably mixed UVA, UVB and UVC (Ultra Violet A, B, C)] centered at about **785 MHz**."
>
> "These three persons were antennae engineers subjected to an anomalous 'accident.'"

**Summary — Core Conclusions (verbatim):**

> "This paper relates, summarizes, and analyzes evidence of unintended injury to human observers by anomalous advanced aerospace systems."
>
> "Additionally, an argument is made that the subsequent work can inform (e.g., reverse engineer), through clinical diagnoses, certain physical characteristics of possible future advanced aerospace systems from unknown provenance that may be a threat to United States interests."
>
> "Based on historical cases, humans have been found to have been injured from exposures to anomalous vehicles, especially airborne, and when in relatively close proximity."
>
> "The primary mechanisms of injury are related to electromagnetic radiation field effects (EMR field effects)."
>
> "The biophysical characteristics of the injuries are well understood."
>
> "The energy related propulsion systems are not well understood."
>
> "Sufficient incidents/accidents have been accurately reported, and medical data acquired, as to support a hypothesis that some advanced systems are already deployed, and opaque to full US understanding."
>
> "The medical analyses while not requiring the invention of an alternative biophysics, do indicate the use of (to us) unconventional and advanced energy systems."

---

### Key Technical Findings Within the Document

#### Frequency and Power Data

| Effect / context | Frequency | Power level / threshold |
|---|---|---|
| Tissue effects bandwidth of interest | 300 kHz – 300 GHz | — |
| Primary case (antenna engineers) | ~785 MHz (center) | "broad-band… mixed radiation" |
| Additional 42 peer-reviewed + 300 unpublished cases | 1–10 GHz | Above 100 mW/cm² |
| RF hearing / communication bandwidth | 2.4 – 10,000 MHz | Threshold: ~16 mJ/kg per pulse |
| Hearing effect detailed | *"Incident energy densities of 10–20 mJ/kg threshold; 40 μJ/pulse, energy absorption per pulse 16 μJ/g"* | — |
| Severe anxiety marker | Broadband RF/NIEMR | >500 mW/cm² (5×10³ W/m²) |
| Seizures (grand mal) at 915 MHz | 915 MHz | Elevation of 8°C in brain temperature after 1 minute |
| Active Denial System | 94 GHz (mm-wave) | Within 100 meters — localized discomfort |
| Core body temperature increase | VHF (e.g., 225 MHz) | ~10 W/kg over 15–30 min |

#### Chapter Two, Section C — "Field Effects and Hearing/Communications" (Key Verbatim Excerpts)

> "The frequencies are amazingly broad: contained within the bandwidth of **2.4 – 10,000 MHz** {MF, HF, VHF, UHF, SHF, EHF; wavelengths 1km – 1cm; incident energy densities of 10–20 mJ/kg threshold; 40 μJ/pulse, energy absorption per pulse 16 μJ/g}."
>
> "Voice frequencies of **5 kHz–20 kHz** can be RF modulated, and transmitted covertly, with intelligible effect. However, it is absolutely required that to hear the sounds, a human must have a capability to hear a frequency acoustic wave in the kHz range above 5kHz through 20 kHz."
>
> "Thus, the character of the perceived sounds can be used to accurately 'back-calculate' the emitter characteristics: many thousands of human experiments over the above ranges have been consistent and repeatable."
>
> "Simple shielding, including tin-foil hats (sic!) will attenuate and often block totally the sounds and communications."
>
> "[There are] over 240,000 peer-reviewed scientific papers on the phenomena of RF hearing and covert communication, with and without engagement of the inner ear, in the medical literature. Yet, to this day, persons who during experiencing of anomalous RF hearing and skin heating when confronted by unknown objects in the near-field are nonetheless ubiquitously {at first, at least} said to be paranoid, or paraphrenic, or paranoid schizophrenic."

#### Pathophysiological Effects Catalogued (from Summary)

- Heating and burn injuries (ionizing and non-ionizing; thermally induced)
- Neurological effects:
  - Cognitive / central nervous system
  - Neuromuscular / central & autonomic nervous systems
  - Sensory / peripheral nervous system
  - Neuropsychiatric / neuroendocrine
- Auditory / cranial nerves VII & VIII
- Communication & disabling effects
- Noise and central neurocognitive effects

#### Scope of Evidence Base

- **42 cases** from peer-reviewed medical literature
- **~300 unpublished cases** (primarily where fields were measured or emitters were known; mixed 1–10 GHz exposures at power densities above 100 mW/cm²)
- Appendix A: Schuessler MUFON catalog — 356 cases of UFO-related physiological effects, 1873–1994

---

### Relationship to the 1998 NGIC Report

**CONFIRMED:** The document explicitly cites the 1998 NGIC report and frames it as foundational context. **Verbatim from Reference [5] in the document:**

> "Addendum to Nonlethal Technologies — Worldwide (NGIC-1147-101-98): 'Bioeffects of Selected Nonlethal Weapons,' Army INSCOM (Intelligence and Security Command) Report (1998)."

**Description in Chapter Two, Section B ("Newly Unclassified Material"):**

> "It was a recent (1998), classified (until 2006) and controlled document: SECRET / NOFORN; Not to be disseminated to US Allies, NATO, or physically even be taken outside the United States except to secure US Embassy Military Attaché Facilities. It was from a unit in the Intelligence and Security Command {INSCOM}, the US Army Analytical Element responsible for coordinated National Intelligence Community Assessments of military threat potentials... based on current known worldwide (including US for benchmarking) research."

The document describes the 1998 NGIC report as demonstrating that the systems it discussed (RF/EM/NIEMR effects on humans) are "real and potential" — consistent with what observers injured by anomalous vehicles reported.

**Characterization of the relationship:** The 2010 DIA DIRD is **not formally labeled as an addendum** to the 1998 NGIC report. It is an independent product under the AAWSAP contract. However, it explicitly incorporates and references the 1998 NGIC report as one of its primary evidential sources (Reference [5]), and the 1998 report's framework of documented EM/RF bioeffects informs the 2010 document's injury-classification methodology. The 2010 document extends the 1998 findings by applying them to the UAP/anomalous vehicle encounter context and adding 42 additional peer-reviewed cases plus the 300 unpublished cases.

---

### Context: AAWSAP Program

The document is one of **38 Defense Intelligence Reference Documents (DIRDs)** produced under the Advanced Aerospace Weapon System Applications Program (AAWSAP), a $22 million DIA contract awarded to Bigelow Aerospace Advanced Space Studies (BAASS) for the 2008–2012 period. Other DIRDs in the series cover topics such as warp drive, traversable wormholes, quantum vacuum extraction, and antigravity. Document 26 (this one) is the medical/biological-effects DIRD.

The full AAWSAP DIRD set is available at: https://www.dia.mil/FOIA/Records/AAWSAP-Reports/

---

## PART V — EVIDENCE CLASSIFICATION

### Verified Primary Source Content (direct document retrieval)

| Claim | Evidence Status | Source URL |
|---|---|---|
| Patent US6470214B1 full text including all 3 claims, background, description | **VERIFIED — PRIMARY** | https://patents.google.com/patent/US6470214B1 |
| Patent US6587729B2 is a divisional of '214, filed April 24, 2002, same inventors | **VERIFIED — PRIMARY** | https://patents.google.com/patent/US6587729B2 |
| DIA 2010 document exists as public FOIA release at dia.mil | **VERIFIED — PRIMARY** | https://www.dia.mil/FOIA/FOIA-Electronic-Reading-Room/FileId/170026/ |
| DIA 2010 document is DIRD #26 of 38 in AAWSAP series | **VERIFIED — PRIMARY** | https://documents2.theblackvault.com/documents/dia/AAWSAP-DIRDs/DIRD_26-DIRD_Anomalous_Acute_and_Subacute_Field_Effects_on_Human_Biological_Tissues.pdf |
| DIA 2010 dated March 11, 2010; ICOD December 1, 2009 | **VERIFIED — PRIMARY** | Same |
| DIA 2010 produced under AAWSA Program | **VERIFIED — PRIMARY** | Same |
| DIA 2010 verbatim summary conclusions (as quoted above) | **VERIFIED — PRIMARY** | Same |
| DIA 2010 explicitly cites NGIC-1147-101-98 as Reference [5] | **VERIFIED — PRIMARY** | Same |
| DIA 2010 Chapter Two, Section C verbatim content on RF hearing | **VERIFIED — PRIMARY** | Same |
| Patent US4858612A (Stocklin) and US4877027A (Brunkan) — full descriptions | **VERIFIED — PRIMARY** | https://patents.google.com/patent/US4858612A/en ; https://patents.google.com/patent/US4877027A/en |

### Secondary Source Characterizations

| Claim | Evidence Status | Source |
|---|---|---|
| Air Force disclosure form listed first application as "Psychological Warfare" | **SECONDARY** (not visible in patent text; attributed to Air Force disclosure form) | Gavin Publishers article: https://www.gavinpublishers.com/article/view/the-frey-effect-of-microwave-sonic-weapons |
| Author of DIA 2010 DIRD is Dr. Christopher "Kit" Green | **SECONDARY — HIGH CONFIDENCE** (author field redacted in document; Green confirmed in phone call; universally attributed) | UAP Trail blog: https://ufotrail.blogspot.com/2022/04/the-ufo-injury-study-that-wasnt.html ; UAP Logbook: https://uaplogbook.com/kit-green-ufo-medical-effects/ |
| Green stated "the perpetrators — in my judgment — are human" | **SECONDARY** (from reported phone call, not document) | UAP Trail blog: https://ufotrail.blogspot.com/2022/04/the-ufo-injury-study-that-wasnt.html |
| O'Loughlin Air Force memo states speech intelligibility "experimentally demonstrated" | **SECONDARY** (memo cited, not primary) | sci.psychology.misc post: https://groups.google.com/g/sci.psychology.misc/c/6LCXCwd88O8 |
| Phillips Laboratory experiments, October 24, 1994, simple AM — barely intelligible | **SECONDARY** (draft patent description, not final patent) | Same |
| Sharp and Grove (1974) word transmission demonstration | **SECONDARY** (cited in multiple sources; original paper not retrieved) | bio.net post; Justesen citation in multiple secondary sources |
| DIA 2010 document number "DIA-603-001-00" | **UNVERIFIED** — not found in the document's text | Not confirmed from primary source |

---

## PART VI — KEY ANALYTICAL FINDINGS

### On the Patent

1. **The patent's core technical contribution is narrow and specific:** it does not claim to invent RF hearing, or to demonstrate it for the first time. It claims a specific signal-processing method (DSSC modulation + √ preprocessing + 40 dB/decade pre-distortion filter) to solve the known harmonic distortion problem that prevented earlier pulsed-carrier AM methods from producing intelligible speech.

2. **The stated power level (100 mW/cm² at 1 GHz) is the ANSI safety limit for a 10-second exposure,** not an arbitrary choice. This is a significant constraint: achieving the 50 dB claimed output while staying within safety limits is only possible for brief, close-range exposures.

3. **No range is specified in the patent.** The working calculation at 100 mW/cm² does not discuss transmission distance or antenna requirements. At distance, maintaining 100 mW/cm² incident on the target requires power that scales as r², making covert long-range use physically demanding.

4. **The patent expired** (maintenance fees lapsed October 22, 2010) — it is now fully in the public domain with no active IP protection.

5. **The patent represents a documented built device** (FIG. 4 shows the circuit; the inventors state intelligible speech was experimentally demonstrated), not purely theoretical. The scope is the encoding electronics and the human head as passive demodulator.

### On the DIA 2010 Document

1. **The document is genuine, publicly released, and verifiably produced under a $22M DIA program.** Its conclusions are the product of a contractor-researcher (Kit Green) working under a DIA-funded UAP program, not a formal DIA analytical assessment.

2. **The document's framing is primarily epidemiological/medical,** not a weapons assessment. Green reviews known human injury patterns from EM/RF exposures and then argues that observed injuries in UAP-encounter cases are consistent with those patterns. The "reverse engineering" claim is that injury data can help characterize an unknown emitter's physical properties.

3. **The most consequential statement** — that *"some advanced systems are already deployed, and opaque to full US understanding"* — is framed as a hypothesis supportable by incident data, not a confirmed intelligence finding.

4. **The 1998 NGIC report relationship:** The 2010 DIRD is not an addendum to the 1998 NGIC report in any formal sense. It is an independent document that cites the 1998 report as one of several sources. The NGIC report (NGIC-1147-101-98) was a classified Army INSCOM analysis of worldwide nonlethal weapons bioeffects research; the 2010 DIRD applies that framework to the specific domain of anomalous vehicle encounters.

5. **Appendix A (Schuessler catalog) is explicitly UFO-sourced data** — compiled from MUFON reports and published in "newspapers, magazines, UFO organization journals." Critics (including journalist Curt Collins/BlueBlurryLines) have noted this is anecdotal, not clinical data, and that structural reliance on it weakens the document's evidentiary quality.

6. **The document does not assign a document number "DIA-603-001-00"** in any portion retrieved. This designation may be an external cataloging reference or a secondary-source attribution error; it is not confirmed from the primary document.

---

## APPENDIX: SOURCE LIST

| Source | URL | Type |
|---|---|---|
| US Patent 6,470,214 B1 (Google Patents) | https://patents.google.com/patent/US6470214B1 | Primary — patent text |
| US Patent 6,587,729 B2 (Google Patents) | https://patents.google.com/patent/US6587729B2 | Primary — patent text |
| US Patent 4,858,612 A (Google Patents) | https://patents.google.com/patent/US4858612A/en | Primary — patent text |
| US Patent 4,877,027 A (Google Patents) | https://patents.google.com/patent/US4877027A/en | Primary — patent text |
| DIA FOIA Electronic Reading Room — Document FileId 170026 | https://www.dia.mil/FOIA/FOIA-Electronic-Reading-Room/FileId/170026/ | Primary — official FOIA release |
| DIA FOIA AAWSAP Reports index | https://www.dia.mil/FOIA/Records/AAWSAP-Reports/ | Primary — official DIA |
| Black Vault mirror of DIRD 26 | https://documents2.theblackvault.com/documents/dia/AAWSAP-DIRDs/DIRD_26-DIRD_Anomalous_Acute_and_Subacute_Field_Effects_on_Human_Biological_Tissues.pdf | Primary — document mirror |
| Foster, Garrett, Ziskin (2021) — "Can the Microwave Auditory Effect Be 'Weaponized'?" | https://pmc.ncbi.nlm.nih.gov/articles/PMC8733248/ | Peer-reviewed critique |
| NASEM 2020 — Additional Comments on Directed RF Energy | https://www.ncbi.nlm.nih.gov/books/NBK566405/ | Peer-reviewed / institutional |
| Frey (1962) — Human Auditory System Response to Modulated EM Energy | https://www.smartmetereducationnetwork.com/uploads/health/GE%20Report-Human-Auditory-System-Response-to-Modulated-Electromagnetic-Energy-1962.pdf | Primary scientific literature |
| Guy (1975) — Microwave-Induced Acoustic Effects | http://www.gbppr.net/mil/havana/guy1975.pdf | Primary scientific literature |
| sci.psychology.misc — Comments on O'Loughlin patent FOIA documents | https://groups.google.com/g/sci.psychology.misc/c/6LCXCwd88O8 | Secondary commentary |
| UAP Trail blog — Kit Green phone call report | https://ufotrail.blogspot.com/2022/04/the-ufo-injury-study-that-wasnt.html | Secondary |
| UAP Logbook — Kit Green AAWSAP analysis | https://uaplogbook.com/kit-green-ufo-medical-effects/ | Secondary |
| UAPedia — Dr. Christopher Green profile | https://www.uapedia.ai/wiki/dr-christopher-kit-green-a-forensic-neurologist-at-the-edge-of-the-uap-problem/ | Secondary |
| Gavin Publishers — Frey effect of microwave sonic weapons | https://www.gavinpublishers.com/article/view/the-frey-effect-of-microwave-sonic-weapons | Secondary |
| Space.com — 1,500 pages UFO reports declassified | https://www.space.com/ufo-report-human-biological-injuries | Secondary |
| Wikipedia — Microwave auditory effect | https://en.wikipedia.org/wiki/Microwave_auditory_effect | Secondary |
| Internet Archive — NGIC-1147-101-98 (Bioeffects of Selected Nonlethal Weapons 1998) | https://archive.org/details/bioeffects-of-selected-non-lethal-weapons-1998 | Primary (1998 report, separate document) |
