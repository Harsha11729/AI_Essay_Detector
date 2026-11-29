# 🧠 Trace — AI Essay Detector

**Trace** is an in-browser tool that reviews an essay sentence by sentence and highlights passages that show writing patterns often associated with machine-assisted prose. It shows its evidence for every flag, so a reviewer can challenge it. It doesn't hand down a verdict.

![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=flat-square&logo=javascript&logoColor=black)
![HTML5](https://img.shields.io/badge/HTML5-E34F26?style=flat-square&logo=html5&logoColor=white)
![CSS3](https://img.shields.io/badge/CSS3-1572B6?style=flat-square&logo=css3&logoColor=white)
![No backend](https://img.shields.io/badge/Runs-100%25%20in%20browser-success?style=flat-square)

## ✨ Features

- Paste an essay and get an overall **signal index** plus a per-sentence breakdown
- Click any highlighted sentence to see **which measurements flagged it**
- Five interpretable signals: repeated phrasing, sentence-rhythm regularity, vocabulary concentration, connective language and punctuation regularity
- **Privacy by design:** all analysis runs locally in the browser and no text is sent anywhere
- Low-confidence warning for short essays, where the statistics are unreliable

## ▶️ Run it

No install needed:

```bash
git clone https://github.com/Harsha11729/AI_Essay_Detector.git
```

Then open `Project-2 Essay/index.html` in any browser, paste an essay (or click **Load example**) and press **Analyze essay**.

## 📁 Structure

```
Project-2 Essay/
├── index.html   # UI layout
├── styles.css   # Styling
├── app.js       # Tokenisation, feature extraction and scoring
└── README.md
```

---

# Methodology, data plan, and limitations

## What the application measures

Trace is an **interpretable stylometric review tool**, not an authorship oracle. All analysis runs in the browser. It segments the supplied essay, tokenizes words, then combines these sentence-level signals:

| Signal | Observable evidence | Why it can be useful |
|---|---|---|
| Repeated construction | Reused three-word sequences and sentence openings | Generated/polished prose can recycle locally plausible templates. |
| Rhythm regularity | Sentence-length distance from the essay's mean | Machine prose often maintains an unusually steady cadence. |
| Vocabulary concentration | Unique content words divided by content words | Formulaic passages may draw from a narrower vocabulary. |
| Connective language | Common academic discourse markers at sentence starts | These markers are not bad writing; overuse is merely review evidence. |
| Punctuation regularity | Punctuation density relative to the essay | Uniform editing patterns can add weak corroboration. |

The displayed index is a bounded weighted combination of those values, normalized **within the submitted essay**. It is intentionally not shown as “% AI”: the application cannot observe authorship, and an anomaly score is not a probability.

## Data plan for a production model

The included interface is a transparent baseline, so it does not claim a trained-model accuracy. A production calibration set would contain:

* Human-authored, permissioned admissions-style essays from multiple prompts, school years, regions, and English-proficiency backgrounds; retain prompt, draft/revision status, and consent metadata.
* Matched machine essays generated from the same prompts across multiple model families, temperatures, and revision instructions. Include human first drafts later polished by models—the realistic mixed-authorship case.
* Train/dev/test partitions split by writer and prompt, never random sentences, to prevent leakage. Publish sample counts by topic and language background.

Evaluate by passage-level precision/recall, calibration error, and false-positive rate by proficiency group—not just overall accuracy. Hold out prompts and model families so that success cannot depend on memorized topics or one generator’s fingerprint.

## Honest failure cases to publish with a calibrated release

1. **Carefully revised human writing:** A fluent student who has heavily edited short, balanced sentences may be flagged for regular rhythm and connectors.
2. **Noisy machine drafts:** A high-temperature or deliberately typo-filled generated essay can evade smoothness signals and be scored low.
3. **English-language learners:** Formulaic academic transitions and constrained vocabulary are often features of language instruction, not evidence of AI. This is a known disparate-impact risk; the tool must be audited by proficiency background before any consequential use.

## Appropriate use

Use the signals to identify a passage for discussion, request revision history, or invite the writer to explain choices. Never use Trace as the sole basis for a disciplinary, admissions, or access decision. Short essays (fewer than seven sentences) receive a low-confidence indicator because within-document comparisons are unstable.

---

👤 **Harsha Kandepu**
