# V2K — 2026 Findings Report

**Last updated:** 2026-06-30
**Scope:** Public-domain, citable evidence on the microwave auditory effect ("Voice-to-Skull" / V2K) — physics, patents, military interest, and the Havana Syndrome policy arc.

---

## 1. The underlying physics: the Frey effect

The microwave auditory effect (MAE), also called the **Frey effect**, is a documented neurophysiological phenomenon: when a human head is exposed to **pulsed** radio-frequency energy (roughly **0.1–10 GHz**), the subject perceives clicks, buzzes, hisses, or — under specific modulation — short words, despite no acoustic source.

- First peer-reviewed report: Allan H. Frey, "Human auditory system response to modulated electromagnetic energy," *Journal of Applied Physiology* 17(4), 1962 ([source](https://journals.physiology.org/doi/abs/10.1152/jappl.1962.17.4.689)). Frey reported effects at average power densities as low as **400 µW/cm²** and noted normal and deaf subjects could both perceive it, ruling out a peripheral-ear mechanism.
- Accepted mechanism: **thermoelastic expansion**. A short RF pulse deposits energy in head tissue; the resulting microsecond-scale thermal expansion launches an acoustic pressure wave that the cochlea detects. Reviewed in Lin, *Auditory Effects of Microwave Radiation* (Springer, 2021) and summarized by [The Conversation, 2021](https://theconversation.com/directed-energy-weapons-shoot-painful-but-non-lethal-beams-are-similar-weapons-behind-the-havana-syndrome-167318).
- Most recent open-literature engineering review: Lin, "Can the Microwave Auditory Effect Be 'Weaponized'?", *Bioelectromagnetics* / [PubMed 35004589](https://pubmed.ncbi.nlm.nih.gov/35004589/), 2021. Conclusion: physics permits weaponization in principle, but no public evidence of a fielded device that produces intelligible speech at standoff range.

---

## 2. The patent record

Three US patents are repeatedly cited as the engineering blueprint for an RF hearing system. **All have expired.**

| US Patent | Title | Inventor(s) / Assignee | Issued | Key claim |
|---|---|---|---|---|
| [US 4,877,027](https://patents.google.com/patent/US4877027A/en) | Hearing System | Wayne B. Brunkan (individual) | 1989-10-31 | Sound induced in the head by 100 MHz – 10 GHz microwaves, pulsed in bursts of 10–20 pulses, each pulse 10 ns – 1 µs, burst width 500 ns – 100 µs, audio-frequency-modulated. |
| [US 6,470,214](https://patents.google.com/patent/US6470214B1/en) | Method and device for implementing the radio frequency hearing effect | James P. O'Loughlin & Diana L. Loree / **US Air Force** | 2002-10-22 | Pulse-shape and modulation scheme intended to produce intelligible RF-hearing signal. |
| [US 6,587,729](https://patents.google.com/patent/US6587729B2/en) | Apparatus for audibly communicating speech using the radio frequency hearing effect | James P. O'Loughlin & Diana L. Loree / **US Air Force** | 2003-07-01 | Fully-suppressed-carrier AM with audio preprocessor filtering; claims "intelligible subjective sound" on demodulation via the RF hearing effect. |

Notes:
- A patent is not proof a device was ever built or fielded — only that the idea was novel and described in working detail. See discussion in the open-literature review on [IEEE Xplore](https://ieeexplore.ieee.org/iel7/7873543/9682635/09682645.pdf) ("Weaponizing the Microwave Auditory Effect and the Havana Syndrome").
- A USAF-assigned patent does establish official government interest in the engineering problem.

Full patent dossiers (PDFs / mirrors) are indexed in [`patents/patent-index.md`](./patents/patent-index.md).

---

## 3. US military and DARPA interest

- **US Army, "Bioeffects of Selected Nonlethal Weapons," 1998** (DTIC, declassified via FOIA). The report explicitly lists "Microwave Hearing" as a candidate non-lethal capability and notes it could be "psychologically devastating," with potential to transmit words audible only to the target. Mirror via [National Security Archive / GWU](https://nsarchive.gwu.edu/) and discussed by [Dannielle Blumenthal, 2025](https://dannielleblumenthal.substack.com/p/the-don-friedman-foia-its-importance).
- **US Air Force Research Lab**: assignee on the two O'Loughlin & Loree patents above.
- **DARPA**: the 2008 DARPA Fact File ([Black Vault mirror](https://documents2.theblackvault.com/documents/dod/15-F-1407_DARPA_Fact_File-A_Compendium_of_Programs_2008.pdf)) and the DARPA FOIA Reading Room ([WHS](https://www.esd.whs.mil/Records-Declass/FOIA/Reading-Room/Reading-Room-List_2/DARPA/)) catalog programs touching directed-energy bioeffects, though no public DARPA program is named "V2K."

---

## 4. Havana Syndrome / Anomalous Health Incidents (AHI), 2016–2024

The clearest modern policy debate over the Frey effect is the AHI / "Havana Syndrome" arc.

| Year | Document | Conclusion |
|---|---|---|
| 2018 | Swanson et al., *JAMA* 319(11) | Neurological symptoms in US diplomats in Havana; cause not determined. |
| 2020 | [National Academies of Sciences, Engineering & Medicine](https://nap.nationalacademies.org/catalog/25889/) (NASEM) | "Directed pulsed RF energy … appears to be the most plausible mechanism" for the core cases ([NPR coverage](https://www.npr.org/2020/12/06/943531538/microwave-radiation-most-plausible-cause-of-diplomats-ailments-report-says); [NBC](https://www.nbcnews.com/news/all/havana-syndrome-likely-caused-microwave-energy-government-study-finds-n1250094)). |
| 2022 | IC Experts Panel | "Pulsed electromagnetic energy plausibly explains" core cases; no specific device identified ([NBC](https://www.nbcnews.com/politics/national-security/havana-syndrome-symptoms-small-group-likely-caused-directed-energy-say-rcna14584)). |
| 2023 | [ODNI Intelligence Community Assessment](https://www.dni.gov/index.php/newsroom/press-releases/press-releases-2023/3582-2023-assessment-on-anomalous-health-incidents) | Most agencies judge it "very unlikely" a foreign adversary is responsible for the AHIs; most cases attributed to pre-existing conditions, environmental factors, or stress. |
| 2024 | NIH studies in *JAMA* | No consistent MRI or biomarker differences between AHI patients and controls. |

Full chronology and source links in [`reports/havana-syndrome-timeline.md`](./reports/havana-syndrome-timeline.md). Wikipedia maintains a reasonable secondary-source overview at [Havana syndrome](https://en.wikipedia.org/wiki/Havana_syndrome).

---

## 5. What is and is not established

**Established in the open record:**
- The microwave auditory effect is a real physical phenomenon, reproducible in laboratory settings.
- The US government (Air Force, Army, intelligence community) has actively studied it for decades.
- Multiple expired US patents describe engineering paths to speech-grade transmission.
- US-government bodies (NASEM 2020, IC Panel 2022) consider pulsed RF a plausible mechanism for the AHI core cases.

**Not established in the open record:**
- That any nation possesses an operational, covert, intelligible-speech V2K weapon usable at standoff range against a moving target.
- That any specific reported case of "voices in the head" outside the AHI cohort has been forensically linked to RF exposure.
- A peer-reviewed open-literature demonstration of continuous, clean speech (not just clicks/syllables) reproduced reliably in a free-field human subject.

**Open research questions (legitimate / fundable):**
- Dosimetry: what RF exposure thresholds are required for syllable-level intelligibility vs. clicks?
- Shielding: what materials/architectures meaningfully attenuate pulsed RF at 1–10 GHz in real-world environments? (Faraday-cage-grade enclosures work; "tin-foil hats" do not.)
- Detection: what off-the-shelf RF spectrum analyzers + pulse-detection logic could flag a candidate Frey-effect waveform in the field?

---

## 6. How to use this repo

- For citations, use [`references/bibliography.md`](./references/bibliography.md).
- For patent text, see [`patents/patent-index.md`](./patents/patent-index.md).
- For the AHI policy chronology, see [`reports/havana-syndrome-timeline.md`](./reports/havana-syndrome-timeline.md).
- For definitions, see [`docs/glossary.md`](./docs/glossary.md).

PRs that add primary sources (not blogs / social) are welcome.
