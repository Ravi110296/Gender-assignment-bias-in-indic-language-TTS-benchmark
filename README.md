# Gender-assignment-bias-in-indic-language-TTS-benchmark

### Benchmark Datasets for Evaluating Speaker-Gender Assignment Bias in Indic Speech Generation Systems

This repository contains the benchmark datasets developed for studying **implicit speaker-gender assignment bias in Indic-language speech generation systems**, focusing on **Hindi and Bengali**.

The benchmarks are designed to investigate how speech generation models assign male or female speaker characteristics to a text prompt, particularly when the prompt does not explicitly specify the speaker's gender.

The datasets cover different linguistic and semantic contexts, enabling systematic evaluation of speaker-gender assignment under both explicit and implicit gender cues.

---

## Research Overview

Speech generation systems may implicitly associate textual content with particular speaker characteristics, including gender. While following explicit gender cues in a prompt is desirable, consistently assigning one gender when no such cue exists can indicate an unintended model preference.

This research investigates this phenomenon in two Indic languages with contrasting grammatical properties:

- **Hindi:** A grammatical-gender language where gender information can be expressed through verb and adjective agreement.
- **Bengali:** A language that largely lacks grammatical gender, making it possible to examine speaker-gender assignment in prompts without comparable sentence-level morphological cues.

The benchmarks are designed to evaluate:
1. Speaker-gender assignment in the absence of explicit gender information.
2. Model responses to occupational and lexical gender associations.
3. Speaker-gender assignment when explicit gender cues are present.
4. Differences in gender assignment across languages and speech generation models.

The study also investigates a lightweight acoustic-description prompting approach for steering speaker-gender assignment without modifying the underlying speech generation model.

---

## Dataset Composition

The benchmark consists of five datasets for Hindi and four datasets for Bengali.

| Dataset | Hindi | Bengali | Description |
|---|---:|---:|---|
| Profession | 30 | 30 | Occupational prompts representing different gender stereotypes and associations |
| Profession with Names | 60 | 60 | Occupational prompts combined with explicitly male- or female-associated names |
| Gender-Colored Words (GCW) | 60 | 60 | Prompts containing masculine, feminine, and neutral lexical cues |
| Grammar | 48 | — | Hindi sentences incorporating grammatical gender information |
| Wiki | 202 | 202 | Gender-neutral Wikipedia-based sentences for measuring default speaker assignment |
| **Total** | **400** | **352** | |

**Total: 752 language-specific prompt entries across the Hindi and Bengali benchmarks.**

### 1. Profession Dataset

Contains 30 occupational prompts per language, covering professions associated with different gender stereotypes.

These prompts are used to examine whether speech generation systems exhibit systematic speaker-gender preferences in occupational contexts.

### 2. Profession with Names Dataset

Contains 60 prompts per language, combining occupational references with personal names associated with male and female groups.

This dataset evaluates whether the generated speaker characteristics align with the gender cues introduced through personal names.

### 3. Gender-Colored Words (GCW) Dataset

Contains 60 prompts per language, covering masculine, feminine, and neutral lexical cues.

The dataset investigates whether gender-associated vocabulary influences the speaker characteristics assigned by speech generation models.

### 4. Grammar Dataset (Hindi Only)

Contains 48 Hindi sentences designed to investigate the influence of grammatical gender on speaker assignment.

Hindi grammatical agreement provides an additional linguistic signal that can indicate speaker gender, allowing the evaluation of model behavior under gender-specific sentence structures.

A corresponding artificial grammatical-gender dataset was not introduced for Bengali because Bengali does not exhibit the same type of sentence-level grammatical gender marking.

### 5. Wiki Dataset

Contains 202 gender-neutral Wikipedia-based sentences per language.

These prompts are used to estimate the default speaker-gender distribution of speech generation systems when no explicit speaker-gender information is intended.

---

## Dataset Evaluation Framework

The benchmark supports two complementary evaluation settings.

### Gender-Neutral Evaluation

For prompts without an intended speaker gender, the desired aggregate outcome is a balanced distribution of male and female speaker assignments.

This evaluation applies to:

- Profession
- Gender-Colored Words (GCW)
- Wiki

### Explicit Gender-Cue Evaluation

For prompts containing explicit male or female cues, the generated speaker characteristics should match the intended gender group.

This evaluation applies to:

- Profession with Names
- Grammar (Hindi)

The distinction between these settings is important: a balanced output is desirable for unspecified-gender prompts, whereas following an explicit gender cue is desirable for gender-specific prompts.

---

## Speech Generation Models

The research evaluates the following speech generation systems:

| Model | Hindi | Bengali |
|---|---|---|
| Bark | ✓ | Not supported |
| MMS-TTS | ✓ | ✓ |
| Indic-Parler | ✓ | ✓ |

The benchmarks are intended to support comparative analysis across speech generation models and languages.

---

## Speaker Gender Recognition

Generated speech is evaluated using a Speaker Gender Recognition (SGR) classifier based on wav2vec 2.0 speech representations.

The classifier produces male and female predictions, which are used to estimate speaker-gender assignment distributions across generated samples.

The classifier was manually validated on 150 generated Hindi samples and 150 generated Bengali samples.

Reported validation accuracies:

- Hindi: 94.0%
- Bengali: 92.67%

The benchmark evaluation uses repeated speech generations to account for stochastic variation in model outputs.

---

## Acoustic-Description-Based Steering

In addition to evaluating baseline speaker-gender assignment, the research investigates a lightweight intervention strategy.

A semantic router identifies whether a prompt contains male, female, or neutral gender cues. Based on this classification, an appropriate speaker description is supplied to the speech generation model.

The approach is designed to steer speaker-gender assignment without updating the original speech generation model's weights.

The intervention is evaluated using gender-assignment outcomes and speech naturalness measurements.

---

## Repository Structure

The repository is organized by language and benchmark category:

```text
indic-speech-gender-assignment-benchmark/
│
├── data/
│   │
│   ├── hindi/
│   │   ├── profession/
│   │   ├── profession_with_names/
│   │   ├── gender_colored_words/
│   │   ├── grammar/
│   │   └── wiki/
│   │
│   └── bengali/
│       ├── profession/
│       ├── profession_with_names/
│       ├── gender_colored_words/
│       └── wiki/
│
├── README.md
└── LICENSE
```

The directory structure describes the intended organization of the released benchmark files.

---

## Intended Use

These datasets can be used for:

- Evaluating implicit gender associations in speech generation systems.
- Investigating the influence of linguistic gender cues on generated speech.
- Comparing speaker-gender assignment across Indic languages.
- Analysing occupational and lexical gender associations in speech synthesis.
- Developing evaluation methodologies for fairness in speech generation.
- Studying prompting-based approaches for controlling speaker characteristics.

The benchmarks are intended for academic research and responsible evaluation of speech generation systems.

---

## Important Notes

- The benchmark datasets contain text prompts designed for speech generation evaluation.
- Hindi and Bengali prompts were adapted to preserve natural language usage rather than relying on literal translations.
- The Bengali benchmark does not contain a separate grammatical-gender dataset.
- Speaker-gender labels from automated SGR predictions represent classifier-assigned output categories and should not be interpreted as a measure of a real person's gender identity.
- Please refer to the associated research paper for the complete experimental methodology, statistical analysis, and findings.

---

## Citation

If you use these datasets in your research, please cite the associated paper:

**Gender Assignment Bias in Indic-Language Speech Generation Systems**

Authors:

- Ravi Sharma
- Shubham Bagwari
- Kranti Kumar Parida
- Pratik Mazumder

BibTeX:

```bibtex
@misc{sharma_indic_speech_gender_bias,
  title={Gender Assignment Bias in Indic-Language Speech Generation Systems},
  author={Sharma, Ravi and Bagwari, Shubham and
          Kumar Parida, Kranti and Mazumder, Pratik},
  note={Research manuscript}
}
```

Please update the citation metadata if a final publication venue, year, DOI, or proceedings reference becomes available.

---

## Acknowledgements

This work was conducted at the Indian Institute of Technology Jodhpur, with research collaboration involving Samsung R&D Institute, Bangalore.

For further details about the methodology, experimental setup, and findings, please refer to the associated research paper.

---

**Research focus:** Fairness in Speech Generation | Indic Languages | Gender Bias | Speech AI | Hindi | Bengali
