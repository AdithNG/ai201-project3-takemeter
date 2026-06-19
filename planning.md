# TakeMeter -- Planning Document
## AI201 Project 3

---

## 1. Community

**Chosen community:** r/nba (Reddit)

r/nba is one of the largest sports communities on Reddit, with millions of members posting daily reactions, arguments, stats, and opinions about NBA games, players, and history. The discourse is extremely varied in quality. The same thread can contain a rigorous statistical breakdown and a pure emotional outburst posted seconds apart. This variation makes it an ideal fit for a classification task: the signal differences between post types are real, consistent, and meaningful to community members.

The distinction between these post types matters to people who actually participate in r/nba. Regulars routinely call out "hot takes with no evidence" vs. "actually well-reasoned posts," and game threads are understood to be reaction spaces rather than analysis spaces. The community itself already implicitly uses these categories; this project makes them explicit and measurable.

---

## 2. Label Taxonomy

### `analysis`
A post that makes a structured argument backed by statistics, historical comparison, or tactical observation. The evidence cited is specific and verifiable; removing the opinion framing would still leave a supportable claim.

**Example 1:**
> "LeBron's true shooting percentage this postseason is 63.4%, ranking 3rd all-time for players with 200+ playoff attempts. His clutch-time efficiency (last 5 min, within 5 pts) is actually higher than his regular season average, so the 'disappears in big moments' narrative isn't supported by the data."

**Example 2:**
> "Teams up 3-1 in the Finals win the series 94% of the time historically. GSW's defensive rating against pick-and-roll is 8 pts better than league average this year. The matchup data heavily favors them regardless of narrative."

---

### `hot_take`
A bold, confident opinion stated without meaningful supporting evidence. The claim may or may not be true, but the post asserts rather than argues. Framing is often provocative or absolute.

**Example 1:**
> "Jokic is the most overrated MVP in 20 years. You literally cannot win a title with a center who can't guard anyone."

**Example 2:**
> "The league was more entertaining before the three-point revolution. We traded real basketball for a glorified game of horse and everyone just accepts it."

---

### `reaction`
An immediate emotional response to a specific in-progress or just-completed event. Little to no argument is being made; the post is expressing a feeling in the moment. Common in game threads and breaking news comments.

**Example 1:**
> "HOLY MOLY THAT BUZZER BEATER!! Greatest game I've ever watched, I'm shaking rn no cap."

**Example 2:**
> "Bro just said exactly what I was thinking. Twitter is losing its mind and rightfully so. I can't believe what I just witnessed."

---

## 3. Hard Edge Cases

**The one-stat hot take:** A post that cites a single statistic but uses it as ammunition for a bold accusation rather than as part of a reasoned argument. For example:
> "LeBron is overrated. His win rate against top-seeded opponents in the playoffs is below .500."

This could be `analysis` (cites a real stat) or `hot_take` (accusatory framing, cherry-picked stat, no broader argument).

**Decision rule:** If removing the opinion framing still leaves a verifiable, multi-step argument, label it `analysis`. If the statistic is decorative, selected for rhetorical effect rather than as part of a chain of reasoning, label it `hot_take`. A single cherry-picked stat with no supporting argument goes to `hot_take`.

**The mild reaction:** A post that reacts to an event but adds a small opinion ("That was insane, he might be top 5 all-time"). If the opinion is throwaway and the post is primarily expressing a feeling, it stays `reaction`. If the opinion is the main point with the event as context, label it `hot_take`.

**Decision rule:** Ask "is this post primarily expressing a feeling, or making a claim?" Feeling goes to `reaction`. A claim, even if emotional in tone, goes to `hot_take`.

---

## 4. Data Collection Plan

**Source:** r/nba posts and comments sourced from Reddit. Top posts from the past year across game threads, discussion threads, and weekly hot takes megathreads. Also drawing from comment sections under trade news and injury reports, which tend to produce a natural mix of all three label types.

**Target distribution:**
- `analysis`: ~70 examples
- `hot_take`: ~70 examples
- `reaction`: ~70 examples
- **Total: ~210 examples** (buffer above the 200 minimum)

**If a label is underrepresented:** Actively seek posts from contexts that naturally produce that type. For `reaction`, game threads and breaking news comment sections are the best source. For `analysis`, post-game discussion threads and stat-focused posts work well. For `hot_take`, weekly debate and discussion threads are ideal. Will not proceed past 200 examples until all labels are above 55 examples (at least 25% of total).

**Labeling process:** Each example is read in full before labeling. Edge cases are logged in the Hard Edge Cases section above as they are encountered. No bulk-skim labeling.

---

## 5. Evaluation Metrics

**Primary metrics:**
- **Overall accuracy**: easy to interpret and directly comparable between baseline and fine-tuned model
- **Per-class F1**: the most important metric for this task; harmonic mean of precision and recall for each label. Accuracy alone is misleading if the model learns to predict the majority class
- **Confusion matrix**: identifies which specific label pairs the model confuses and in which direction; more diagnostic than any single number

**Why F1 over accuracy alone:** If `hot_take` accounts for 50% of the test set, a model that predicts `hot_take` for everything achieves 50% accuracy while being completely useless. Per-class F1 catches this. A model with 80% accuracy but 0.0 F1 on `reaction` has not learned the task.

**Why confusion matrix:** The off-diagonal cells reveal directionality, specifically whether the model confuses `hot_take` into `analysis` more than the reverse. This is actionable for understanding what boundary the model failed to learn.

---

## 6. Definition of Success

A classifier is **genuinely useful** for deployment in a community moderation or post-quality tool if:
- Fine-tuned model accuracy exceeds the zero-shot baseline by at least **10 percentage points**
- Per-class F1 >= **0.70** for all three labels
- No single label has F1 < **0.60** (a score that low means the model has essentially failed to learn that category)

**Acceptable for submission:** Fine-tuned model accuracy >= **0.75** overall with all per-class F1 scores above 0.60. If the fine-tuned model does not beat the baseline at all, that is a signal to investigate before writing up, not an acceptable result without explanation.

---

## AI Tool Plan

**Label stress-testing:** Before annotating 200 examples, ask Claude to generate 10 posts that sit at the boundary between `hot_take` and `analysis` using the label definitions above. If any of those posts are genuinely unclassifiable under the current definitions, tighten the decision rule before annotation begins.

**Annotation assistance:** Use an LLM (Claude) to pre-label batches of 30-50 examples by providing the label definitions and unlabeled posts. Every pre-assigned label will be reviewed and corrected before finalizing. Pre-labeling is used to accelerate the process, not to replace judgment. All AI-assisted annotation will be disclosed in the README.

**Failure analysis:** After running the fine-tuned model evaluation, paste the list of misclassified examples into Claude and ask it to identify common patterns: similar post length, sarcasm, a specific confused label pair, short or low-information posts. Verify any identified patterns manually by re-reading the examples before including them in the evaluation report.

---

## Hard Annotation Decisions Log

*(Updated during Milestone 3 as difficult examples are encountered)*

| # | Post excerpt | Labels considered | Decision | Reason |
|---|---|---|---|---|
| - | - | - | - | *(to be filled during annotation)* |
