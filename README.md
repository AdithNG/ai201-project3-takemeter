# TakeMeter: r/nba Discourse Classifier

A fine-tuned text classifier that evaluates discourse quality in r/nba by distinguishing between analytical posts, hot takes, and emotional reactions.

**Demo video:** [https://www.loom.com/share/ee6d4faf155b464eb7460194a1846f4d](https://www.loom.com/share/ee6d4faf155b464eb7460194a1846f4d)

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
| Fine-tuned DistilBERT | 0.968 |

The fine-tuned model scored lower than the baseline by 3.2 percentage points. This outcome is discussed in the reflection below.

### Per-Class Metrics

**Fine-tuned DistilBERT:**

| Label | Precision | Recall | F1 | Support |
|---|---|---|---|---|
| analysis | 1.00 | 1.00 | 1.00 | 11 |
| hot_take | 0.91 | 1.00 | 0.95 | 10 |
| reaction | 1.00 | 0.90 | 0.95 | 10 |
| macro avg | 0.97 | 0.97 | 0.97 | 31 |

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
| True: hot_take | 0 | 10 | 0 |
| True: reaction | 0 | 1 | 9 |

1 error total: 1 `reaction` post misclassified as `hot_take`. The model classified every `analysis` and `hot_take` post correctly. `reaction` had the lowest recall (0.90) due to this single misclassification.

### Wrong Predictions

DistilBERT fine-tuning without a fixed random seed is non-deterministic: different training runs produce slightly different model weights and different errors. The predictions below document all errors observed across two training runs of the same notebook. The current notebook outputs reflect the second run (accuracy 0.968, 1 error); the first run produced accuracy 0.903 with 3 errors. Both error sets are analyzed because they reveal complementary failure modes.

**Wrong prediction 1 (Run 2):**

> "I feel bad for the other fan base but also I don't because WE WON AND IT WAS AMAZING."

- True label: `reaction` | Predicted: `hot_take` | Confidence: 0.38
- **Analysis:** The post is clearly a reaction to a specific game outcome ("WE WON"), but the opening phrasing -- "I feel bad for the other fan base but also I don't" -- mimics the dismissive, contrarian tone common in `hot_take` posts. The model appears to have weighted the opinionated opening more than the celebratory all-caps closing. A reaction post that contains even one sentence structured like a bold opinion is enough to shift the prediction.

**Wrong prediction 2 (Run 1):**

> "This Warriors team without Klay is going nowhere. Steph can carry them to the first round but the second round is a ceiling for this iteration. Call it."

- True label: `hot_take` | Predicted: `reaction` | Confidence: 0.34
- **Analysis:** The decisive, clipped language ("Call it") and short punchy sentences resemble the formatting of reaction posts in the training set. The model likely associated this surface style with `reaction` rather than recognizing that no specific event is being reacted to -- the post is making a prediction, not expressing a feeling.

**Wrong prediction 3 (Run 1):**

> "Kawhi Leonard is the most injury-prone superstar in league history when you adjust for age and opportunity. At some point you have to call it: he's not durable enough to be relied upon."

- True label: `hot_take` | Predicted: `analysis` | Confidence: 0.36
- **Analysis:** The phrase "when you adjust for age and opportunity" uses the vocabulary of statistical adjustment, which is strongly associated with `analysis` in the training set. The model appears to have learned that phrases invoking adjustment or comparison signal analysis, even when no actual data is cited. The post sounds like analysis but contains no verifiable claim.

**Wrong prediction 4 (Run 1):**

> "Nikola Jokic is wildly overrated and the MVP voters have been hypnotized. Give me a top-10 roster around any center in the league and watch them dominate too."

- True label: `hot_take` | Predicted: `analysis` | Confidence: 0.37
- **Analysis:** The hypothetical conditional "Give me a top-10 roster... and watch them" is structured like a logical argument even though it cites no evidence. The model appears to have learned that conditional sentence structure is associated with analytical reasoning, leading it to misclassify an assertion framed as a thought experiment.

### Sample Classifications

| Post (truncated) | True Label | Predicted | Confidence |
|---|---|---|---|
| "THAT SHOT!! I'm literally shaking. I've never screamed that loud..." | reaction | reaction | 0.40 |
| "The NBA was infinitely better in the 90s. Today's players couldn't survive a week..." | hot_take | hot_take | 0.38 |
| "The Celtics' defensive rating of 108.4 this season ranks 2nd all-time..." | analysis | analysis | 0.39 |
| "I feel bad for the other fan base but also I don't because WE WON AND IT WAS AMAZING." | reaction | hot_take | 0.38 |

The model classified all 11 `analysis` posts and all 10 `hot_take` posts correctly. The single error is a `reaction` post whose opening sentence ("I feel bad... but also I don't") reads like a dismissal, which the model associated with `hot_take` phrasing.

**Why the correct reaction predictions are reasonable:** "THAT SHOT!! I'm literally shaking. I've never screamed that loud in my life oh my god." contains all the hallmarks of a `reaction` post: all-caps exclamation, first-person emotional language, and no argument being made. The model reliably captures these surface cues across all 9 other reaction posts it classified correctly.

---

## Stretch Feature 2: Error Pattern Analysis

**Systematic pattern:** Across both training runs, the model's errors concentrate at the boundaries between labels -- posts that contain surface features of a different class than their true label.

**Supporting evidence from the full error set (all 4 errors across both runs):**

| Post (excerpt) | True | Predicted | Conf | Borrowed surface feature |
|---|---|---|---|---|
| "I feel bad for the other fan base but also I don't because WE WON..." | reaction | hot_take | 0.38 | Contrarian opening ("but also I don't") mimics hot_take dismissal |
| "This Warriors team without Klay is going nowhere... Call it." | hot_take | reaction | 0.34 | Short declarative sentences, decisive tone resembles reaction style |
| "Kawhi Leonard is the most injury-prone... when you adjust for age and opportunity." | hot_take | analysis | 0.36 | Analytical vocabulary ("when you adjust for") without actual data |
| "Nikola Jokic is wildly overrated... Give me a top-10 roster and watch them dominate." | hot_take | analysis | 0.37 | Conditional reasoning structure ("Give me X and watch Y") |

**Generalizable observation:** Every error involves a post that borrowed surface features from a label it does not belong to. The model learned each label through surface-level style signals (exclamatory formatting for `reaction`, numerical vocabulary for `analysis`, assertive tone for `hot_take`), and any post that borrows another label's signals -- whether a reaction post with an opinionated sentence, or a hot_take that uses analytical phrasing -- risks being misclassified. This failure mode is predictable: it will recur on any post where the surface style conflicts with the actual argumentative structure.

---

## Stretch Feature 3: Confidence Calibration

Section 7 of the notebook outputs confidence scores for all 31 test predictions.

**Summary:**
- All 31 predictions fall in a narrow confidence range: 0.343 -- 0.412
- Mean confidence on correct predictions (30): **0.379**
- Mean confidence on wrong prediction (1): **0.384**

**Accuracy by confidence bucket:**

| Confidence range | N | Correct | Accuracy |
|---|---|---|---|
| 0.0 -- 0.5 | 31 | 30 | 0.968 |

**Finding:** Confidence is not a reliable uncertainty signal on this model. All predictions -- correct and incorrect -- cluster in the same 0.34--0.41 range. The single wrong prediction (confidence 0.384) has slightly *higher* confidence than the mean for correct predictions (0.379), meaning the model was marginally more confident when it was wrong. The model's softmax output stays near uniform (max probability rarely exceeds 0.41 for a 3-class problem), indicating the model learned the task but never became sharply confident. Confidence scores from this model cannot be used to flag low-confidence predictions as likely errors.

---

## Reflection: What the Model Learned vs. What Was Intended

The intended task was to distinguish posts based on their argumentative structure: does the post provide evidence, assert without evidence, or express an emotion in the moment?

The model performed well overall (96.8%, 1 error in 31 predictions), and the patterns it learned largely aligned with the intended distinctions:

- `reaction` posts were learned through formatting cues: all-caps, exclamation points, first-person emotional language, and references to a specific event just witnessed.
- `analysis` posts were learned through vocabulary: specific numbers, percentages, comparative phrases ("ranks 2nd all-time"), and historical references.
- `hot_take` posts were learned through assertive, declarative phrasing without supporting evidence.

The single failure reveals where the surface-pattern approach breaks down: a `reaction` post that opens with a contrarian opinion ("I feel bad for the other fan base but also I don't") was predicted as `hot_take`. The model weighted the opinionated phrasing of the opening sentence more than the celebratory all-caps context. The intended distinction -- is this person reacting to an event or asserting a position? -- requires understanding the whole-post context, not just the most opinion-flavored sentence.

The 100% baseline accuracy from Groq's LLM reflects this: a large model with broad language understanding can interpret the full post context and recognize that "WE WON AND IT WAS AMAZING" is the dominant signal. DistilBERT fine-tuned on 144 examples learned strong enough correlations to get 30/31 right but failed on the one post where surface-level opinion cues conflicted with the overall emotional context.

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

**Instance 2 -- Failure pattern analysis:** After identifying the wrong prediction from the notebook output, Claude was used to analyze why the model misclassified it. The suggested explanation (contrarian phrasing in the opening sentence triggering the hot_take prediction despite a celebratory overall context) was verified by re-reading the post and confirmed to be a plausible account of the failure. The explanation in the Wrong Predictions section above was written based on that analysis.
