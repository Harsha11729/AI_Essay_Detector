# Trace: methodology, data plan, and limitations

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