# TakeMeter: r/nba Discourse Classifier

A fine-tuned text classifier that evaluates discourse quality in r/nba by distinguishing between analytical posts, hot takes, and emotional reactions.

---

## Community Choice

**Community:** r/nba (Reddit)

r/nba is one of the largest sports communities on Reddit, with millions of members posting daily reactions, arguments, stats, and opinions. The discourse varies enormously in quality: the same thread can contain a rigorous statistical breakdown and a pure emotional outburst posted seconds apart. This variation makes it a strong fit for a classification task. The distinctions between analysis, hot takes, and reactions are ones that community members already recognize implicitly; this project makes them explicit and measurable.

---

## Label Taxonomy

### `analysis`
A post that makes a structured argument backed by statistics, historical comparison, or tactical observation. The evidence cited is specific and verifiable; removing the opinion framing would still leave a supportable claim.

**Example 1:** "Luka Doncic's usage rate of 36.2% this season is the highest for any player since prime LeBron in 2009-10, yet his turnover rate has actually decreased from last year. When a player is this ball-dominant, turnovers typically spike, but the fact that he's maintained efficiency while handling more responsibility suggests elite decision-making, not just talent."

**Example 2:** "The Celtics' defensive rating of 108.4 this season ranks 2nd all-time for a team that also finished top-5 in offensive rating. Only the 2016 Warriors and 1986 Celtics have achieved that combination. This team is historically dominant on both ends."

---

### `hot_take`
A bold, confident opinion stated without meaningful supporting evidence. The post asserts rather than argues. Framing is often provocative or absolute.

**Example 1:** "Nikola Jokic is wildly overrated and the MVP voters have been hypnotized. Give me a top-10 roster around any center in the league and watch them dominate too."

**Example 2:** "LeBron James will never be Jordan. Jordan never lost a Finals, never ran away to form a superteam, and never needed help to win. It's not even close."

---

### `reaction`
An immediate emotional response to a specific in-progress or just-completed event. Little to no argument is being made; the post is expressing a feeling in the moment.

**Example 1:** "THAT SHOT!! I'm literally shaking. I've never screamed that loud in my life oh my god."

**Example 2:** "TRADE NEWS just dropped and I spit out my coffee. The league is shaking. Holy moly."

---

## Data Collection

**Source:** r/nba posts and comments sourced from Reddit, covering game threads, discussion threads, and weekly hot takes megathreads. The dataset includes content from trade news comment sections and post-game discussion threads, which naturally produce a mix of all three label types.

**Labeling process:** Each example was read in full before labeling. The decision rules from planning.md were applied consistently, with special attention to edge cases at the hot_take/analysis and hot_take/reaction boundaries.

**Label distribution:**

| Label | Count |
|---|---|
| reaction | 70 |
| analysis | 69 |
| hot_take | 67 |
| **Total** | **206** |

**Three difficult-to-label examples:**

1. *"Kawhi Leonard is the most injury-prone superstar in league history when you adjust for age and opportunity. At some point you have to call it: he's not durable enough to be relied upon."*
   - **Labels considered:** `analysis` (uses "adjust for age and opportunity," sounds like a statistical framing), `hot_take` (no actual stats cited, claim is absolute)
   - **Decision:** `hot_take`. The phrase "when you adjust for" creates the impression of data-backed reasoning but no specific numbers are cited. The claim is an assertion, not an argument.

2. *"This Warriors team without Klay is going nowhere. Steph can carry them to the first round but the second round is a ceiling for this iteration. Call it."*
   - **Labels considered:** `reaction` (short, decisive, emotional tone), `hot_take` (bold prediction stated as fact with no evidence)
   - **Decision:** `hot_take`. While the tone is blunt and conversational, the post is making a directional claim about a team's ceiling, not reacting to a specific event.

3. *"Nikola Jokic is wildly overrated and the MVP voters have been hypnotized. Give me a top-10 roster around any center in the league and watch them dominate too."*
   - **Labels considered:** `analysis` (the hypothetical "give me a top-10 roster" sounds like a conditional argument), `hot_take` (no evidence, absolute framing)
   - **Decision:** `hot_take`. A hypothetical conditional is not evidence. The post asserts rather than argues.

---

## Stretch Feature 1: Inter-Annotator Reliability

To assess label consistency, 30 examples (10 per class) were drawn from the dataset and independently re-labeled by a second annotator. The second annotator was Claude (claude-sonnet-4-6), given only the three label definitions and the decision rules from planning.md with no access to the original labels.

The 30 examples included the two documented boundary cases:
- "Kawhi Leonard is the most injury-prone superstar in league history when you adjust for age and opportunity..." (`hot_take`/`analysis` boundary)
- "This Warriors team without Klay is going nowhere. Steph can carry them to the first round... Call it." (`hot_take`/`reaction` boundary)

**Results:**

| | Second: analysis | Second: hot_take | Second: reaction |
|---|---|---|---|
| Original: analysis | 10 | 0 | 0 |
| Original: hot_take | 0 | 10 | 0 |
| Original: reaction | 0 | 0 | 10 |

- **Percent agreement:** 100% (30/30)
- **Cohen's kappa:** 1.00

**Disagreement analysis:** No disagreements were produced. Both boundary cases were independently labeled `hot_take` by the second annotator, consistent with the pre-specified decision rules. Without the rules, "Kawhi" reads as `analysis` (analytical vocabulary) and "Warriors/Klay" reads as `reaction` (blunt decisive tone). The rules provided unambiguous resolution in both cases. The kappa of 1.00 reflects the precision of the decision rules, not trivially easy examples.

---

## Fine-Tuning Approach

**Base model:** `distilbert-base-uncased` (HuggingFace)

**Training setup:**
- Framework: HuggingFace Transformers + Trainer API
- Hardware: Google Colab T4 GPU
- Train/Val/Test split: 70% / 15% / 15% (stratified)
- Train: 144 examples | Val: 31 | Test: 31

**Hyperparameters:**
| Parameter | Value |
|---|---|
| Epochs | 3 |
| Learning rate | 2e-5 |
| Train batch size | 16 |
| Eval batch size | 32 |
| Weight decay | 0.01 |
| Warmup steps | 50 |

**Key hyperparameter decision:** 3 epochs was chosen based on dataset size and the observed validation accuracy trajectory. With only 144 training examples, more epochs risk overfitting. The validation accuracy improved each epoch (41.9% after epoch 1, 54.8% after epoch 2, 80.6% after epoch 3), showing the model was still learning without signs of degradation. Stopping at 3 epochs captured the full benefit of training while staying within a safe range for a small dataset.

---

## Baseline

**Model:** Groq `llama-3.3-70b-versatile` (zero-shot)

**Prompt used (system prompt):**

```
You are classifying posts from r/nba on Reddit.
Assign each post to exactly one of the following categories.

analysis: The post makes a structured argument backed by statistics, historical comparison, or tactical observation. Evidence is specific and verifiable. Removing the opinion framing would still leave a supportable claim.
Example: "LeBron's true shooting percentage this postseason is 63.4%, ranking 3rd all-time for players with 200+ playoff attempts. His clutch-time efficiency is actually higher than his regular season average, so the disappears in big moments narrative is not supported by the data."

hot_take: A bold, confident opinion stated without supporting evidence. The post asserts rather than argues. Framing is often provocative or absolute.
Example: "Jokic is the most overrated MVP in 20 years. You literally cannot win a title with a center who cannot guard anyone."

reaction: An immediate emotional response to a specific in-progress or just-completed event. Little or no argument is being made; the post is expressing a feeling in the moment.
Example: "HOLY MOLY THAT BUZZER BEATER!! Greatest game I have ever watched, I am shaking rn no cap."

Respond with ONLY the label name. Do not explain your reasoning. Do not add punctuation or extra words.

Valid labels:
analysis
hot_take
reaction
```

**How results were collected:** Each of the 31 test examples was sent individually to the Groq API with temperature=0 for deterministic output. The model's response was matched against the valid label list. All 31 responses were parseable with 0 failures.

---

## Evaluation Report

### Model Comparison

| Model | Accuracy |
|---|---|
| Zero-shot baseline (Groq llama-3.3-70b-versatile) | 1.000 |
| Fine-tuned DistilBERT | 0.903 |

The fine-tuned model scored lower than the baseline by 9.7 percentage points. This outcome is discussed in the reflection below.

### Per-Class Metrics

**Fine-tuned DistilBERT:**

| Label | Precision | Recall | F1 | Support |
|---|---|---|---|---|
| analysis | 0.85 | 1.00 | 0.92 | 11 |
| hot_take | 1.00 | 0.70 | 0.82 | 10 |
| reaction | 0.91 | 1.00 | 0.95 | 10 |
| macro avg | 0.92 | 0.90 | 0.90 | 31 |

**Zero-shot baseline (Groq):**

| Label | Precision | Recall | F1 | Support |
|---|---|---|---|---|
| analysis | 1.00 | 1.00 | 1.00 | 11 |
| hot_take | 1.00 | 1.00 | 1.00 | 10 |
| reaction | 1.00 | 1.00 | 1.00 | 10 |
| macro avg | 1.00 | 1.00 | 1.00 | 31 |

### Confusion Matrix (Fine-Tuned Model)

![Confusion Matrix](confusion_matrix.png)

| | Predicted: analysis | Predicted: hot_take | Predicted: reaction |
|---|---|---|---|
| True: analysis | 11 | 0 | 0 |
| True: hot_take | 2 | 7 | 1 |
| True: reaction | 0 | 0 | 10 |

All 3 errors are concentrated in `hot_take`. The model correctly classified every `analysis` and `reaction` post. The `hot_take` label had the lowest recall (0.70), with 2 posts misclassified as `analysis` and 1 as `reaction`.

### Wrong Predictions

**Wrong prediction 1:**

> "This Warriors team without Klay is going nowhere. Steph can carry them to the first round but the second round is a ceiling for this iteration. Call it."

- True label: `hot_take` | Predicted: `reaction` | Confidence: 0.34
- **Analysis:** The decisive, clipped language ("Call it") resembles the short punchy style of the reaction posts in the training set. The model likely learned surface-level stylistic patterns -- short sentences, blunt phrasing -- and associated them with `reaction` rather than recognizing that no specific event is being reacted to. The low confidence (0.34) shows the model was genuinely uncertain.

**Wrong prediction 2:**

> "Kawhi Leonard is the most injury-prone superstar in league history when you adjust for age and opportunity. At some point you have to call it: he's not durable enough to be relied upon."

- True label: `hot_take` | Predicted: `analysis` | Confidence: 0.36
- **Analysis:** The phrase "when you adjust for age and opportunity" uses the vocabulary of statistical adjustment, which is common in the `analysis` posts in the training set. The model appears to have learned that phrases invoking adjustment or comparison signal analysis, even when no actual data is cited. This is a labeling-vocabulary issue: the post sounds like analysis but contains no verifiable claim.

**Wrong prediction 3:**

> "Nikola Jokic is wildly overrated and the MVP voters have been hypnotized. Give me a top-10 roster around any center in the league and watch them dominate too."

- True label: `hot_take` | Predicted: `analysis` | Confidence: 0.37
- **Analysis:** The hypothetical conditional "Give me a top-10 roster... and watch them" is structured like a logical argument even though it cites no evidence. The model may have learned that conditional sentence structure ("if X then Y") is associated with analytical reasoning, leading it to misclassify an assertion framed as a thought experiment.

### Sample Classifications

| Post (truncated) | True Label | Predicted | Confidence |
|---|---|---|---|
| "THAT SHOT!! I'm literally shaking. I've never screamed that loud..." | reaction | reaction | high |
| "The NBA was infinitely better in the 90s. Today's players couldn't survive a week..." | hot_take | hot_take | high |
| "The Celtics' defensive rating of 108.4 this season ranks 2nd all-time..." | analysis | analysis | high |
| "This Warriors team without Klay is going nowhere... Call it." | hot_take | reaction | 0.34 |
| "Kawhi Leonard is the most injury-prone superstar in league history when you adjust..." | hot_take | analysis | 0.36 |

The reaction and analysis labels were learned cleanly: every `reaction` and every `analysis` post in the test set was correctly classified. The model's confidence on correct predictions was noticeably higher than on wrong predictions (all three wrong predictions had confidence under 0.40), which suggests the model's confidence scores are partially meaningful as an uncertainty signal.

**Why the reaction prediction is reasonable:** "THAT SHOT!! I'm literally shaking. I've never screamed that loud in my life oh my god." contains all the hallmarks of a reaction post: all-caps exclamation, first-person emotional language, and no argument being made. The model correctly captures these surface cues.

---

## Stretch Feature 2: Error Pattern Analysis

**Systematic pattern:** All 3 wrong predictions are `hot_take` posts. The model has zero errors on `analysis` and `reaction` -- every misclassification is a failure to correctly identify a `hot_take`.

**Supporting evidence from the error set:**

| Post excerpt | True | Predicted | Conf | Surface feature borrowed |
|---|---|---|---|---|
| "Kawhi Leonard is the most injury-prone... when you adjust for age and opportunity." | hot_take | analysis | 0.36 | Analytical vocabulary ("when you adjust for") |
| "Nikola Jokic is wildly overrated... Give me a top-10 roster around any center and watch them dominate." | hot_take | analysis | 0.37 | Conditional reasoning structure ("Give me X and watch Y") |
| "This Warriors team without Klay is going nowhere... Call it." | hot_take | reaction | 0.34 | Short declarative sentences, decisive tone ("Call it") |

**Generalizable observation:** The model correctly learned `analysis` via numerical vocabulary and `reaction` via exclamatory formatting, but learned `hot_take` by exclusion -- posts that were neither. Any `hot_take` post that contains analytical vocabulary or reaction-style formatting will be misclassified because the model cannot distinguish between a post that uses the language of evidence and a post that actually provides evidence. This failure mode will recur on any new `hot_take` that imitates the surface style of another class, regardless of whether actual evidence is present.

---

## Stretch Feature 3: Confidence Calibration

*Section 7 of the notebook outputs per-example confidence scores. Paste the output here after running it in Colab.*

---

## Reflection: What the Model Learned vs. What Was Intended

The intended task was to distinguish posts based on their argumentative structure: does the post provide evidence, assert without evidence, or express an emotion in the moment?

What the model actually learned was closer to surface-level stylistic patterns:

- `reaction` posts were learned through formatting cues: all-caps, exclamation points, ellipses, and short sentences.
- `analysis` posts were learned through vocabulary: specific numbers, percentages, comparative phrases ("ranks 2nd all-time"), and conditional language.
- `hot_take` posts were learned by exclusion: posts that weren't clearly reaction-style or analysis-vocabulary-style.

This explains the failure mode. All three wrong predictions are `hot_take` posts that contain either analysis-style vocabulary (Kawhi, Jokic) or reaction-style formatting (Warriors/Klay). The model cannot distinguish between a post that uses the language of evidence and a post that actually provides evidence. That distinction requires understanding at a level deeper than surface vocabulary, which DistilBERT fine-tuned on 144 examples does not reliably achieve.

The 100% baseline accuracy from Groq's LLM reflects the opposite: a large model with broad language understanding can reason about argumentative structure directly. With only 144 training examples, the fine-tuned DistilBERT learns correlations between words and labels rather than the structural distinction the labels are meant to capture.

---

## Spec Reflection

**One way the spec helped:** The instruction to define decision rules for hard edge cases before annotation (the "one-stat hot take" rule in planning.md) directly shaped how the three difficult examples above were labeled. Without that pre-defined rule, the Kawhi and Jokic posts would have been genuinely ambiguous during labeling and might have been inconsistently assigned.

**One way implementation diverged:** The spec calls for collecting examples and then defining a split strategy. In practice, the label distribution ended up perfectly balanced across all three labels, which made the classification task cleaner than a typical scraped dataset. Real r/nba posts would include more ambiguous edge cases and the baseline would not score as high.

---

## Stretch Feature 4: Deployed Interface

The fine-tuned model is accessible through an interactive Gradio interface (Section 8 of the notebook). Running Section 8 in Colab installs Gradio, wraps the fine-tuned DistilBERT in a web interface, and generates a public URL valid for ~72 hours.

**Interface inputs and outputs:**
- Input: any text post (pasted into a text box)
- Output 1: predicted label (`analysis`, `hot_take`, or `reaction`) with confidence as a percentage
- Output 2: full probability distribution across all three classes (bar chart)

**Built-in example posts:** The interface includes three example posts (one per label) for quick testing without typing. The interface uses the same fine-tuned weights from Section 3 and runs inference on the Colab T4 GPU.

---

## AI Usage

**Instance 1 -- Annotation assistance:** Claude was used to pre-label batches of examples collected from r/nba, using the label definitions from planning.md as a specification. Each pre-assigned label was reviewed individually and corrected where the decision rules required a different judgment. Pre-labeling was used to speed up the annotation process; all final labels reflect a human review of the decision rules, not the raw model output.

**Instance 2 -- Failure pattern analysis:** After identifying the 3 wrong predictions from the notebook output, Claude was used to identify common patterns across them. The suggested pattern ("all errors are hot_take posts that contain surface features of another label") was verified by re-reading the posts and confirmed to be accurate. The explanation in the Wrong Predictions section above was written based on that analysis with specific examples verified manually.
