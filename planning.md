# planning.md — League of Legends Post Classifier

## 1. Community

**Chosen community:** r/leagueoflegends

r/leagueoflegends is one of the largest gaming subreddits (~7M members), with
hundreds of text posts daily covering patch analysis, pro play, balance debates,
and in-game reactions. The discourse is unusually varied in quality: the same
topic (e.g. a champion's win rate) can generate a careful statistical argument,
a confident unsubstantiated claim, or a pure emotional response — sometimes in
back-to-back posts.

**Why it's a strong fit for classification:**
- High volume: 200+ text posts per day, making data collection straightforward
- Clear variance in post quality that community members themselves debate ("is
  this cope or actual analysis?")
- Three distinct discourse modes (reasoned argument, hot opinion, emotional
  reaction) all appear frequently and are distinguishable with a consistent rule
- Domain knowledge is not required to apply the labels — the distinctions are
  structural (does it cite evidence? is it event-triggered?) rather than
  game-knowledge-dependent

---

## 2. Labels

### `analysis`
**Definition:** The post makes a specific, verifiable claim supported by
evidence — win rates, patch notes, match statistics, or game mechanics. The
reasoning is the structural point of the post; a reader could fact-check the
evidence independently.

**Examples:**
- "Jinx has a 54.2% win rate on Patch 14.11. The Q cooldown buff reduced her
  power spike timing by roughly 2 levels, letting her outscale assassins she
  previously couldn't survive against in the mid-game."
- "T1 leads the summer split in first dragon rate (73%) and first tower rate
  (68%). These aren't flukes — their early macro has been consistent across
  8 of their last 10 games."

---

### `hot_take`
**Definition:** A bold, confident opinion about balance, players, or the meta
stated without meaningful supporting evidence. The opinion is the structural
point of the post; it asserts rather than argues.

**Examples:**
- "Riot has completely lost the plot on mage balance. They've been either broken
  or gutted for three years and the design team clearly doesn't play the role."
- "Faker is overrated. He wins because he plays on the best-resourced team in
  the world, not because he's individually better than any other top-5 mid
  laner."

---

### `reaction`
**Definition:** An immediate emotional response to a specific, identifiable
recent event — a patch drop, match result, roster change, or developer post.
Minimal argument; the post is expressing a feeling in the moment, not building
a case.

**Examples:**
- "I can't believe we lost Worlds in a single teamfight like that. Five years
  of T1 rebuilding and it ends on a Baron misplay."
- "They nerfed my champion AGAIN without touching any of the actual broken
  picks. I genuinely don't understand what game these devs are playing."

---

## 3. Hard Edge Cases

### Primary edge case: stat-decorated hot takes

> *"Zed has a 51% win rate — he's clearly overtuned and needs an immediate
> nerf."*

This cites a stat (`analysis` signal) but uses it decoratively to assert a
conclusion that the evidence doesn't independently support (`hot_take` signal).
A 51% win rate is not, by itself, evidence of being "overtuned" — that
conclusion requires comparison to baseline, role context, and skill-floor
adjustments.

**Decision rule:** Remove the opinion framing. Does the remaining evidence
independently support the claim? If yes → `analysis`. If the conclusion still
has to be *asserted* on top of the evidence (the stat alone doesn't get you
there) → `hot_take`.

### Secondary edge case: reaction posts that include reasoning

> *"After watching the Worlds finals last night, I genuinely think Riot needs
> to redesign objective bounties — they saved two lost games and that's not
> good design."*

This is event-triggered (`reaction` signal) but makes a design argument
(`hot_take` signal).

**Decision rule:** Is the event the *content* of the post, or just the
*occasion* for a broader claim? If the post is primarily expressing how the
event felt — it's `reaction`. If the post is using the event as evidence for a
general argument — it's `hot_take` (or `analysis` if evidence is cited). The
post above is primarily making a design claim → `hot_take`.

---

## 4. Data Collection Plan

**Source:** r/leagueoflegends, collected via the Reddit API (PRAW) or manual
scraping of the `/new` and `/top` feeds filtered to text posts only (no image
or link posts).

**Target distribution:** 200 labeled examples total
- `analysis`: ~60 posts (30%) — less common in the wild; may need to
  specifically search patch discussion threads
- `hot_take`: ~80 posts (40%) — the most common post type; limit collection
  to avoid over-representation
- `reaction`: ~60 posts (30%) — easiest to find after major events (patch day,
  Worlds, LCS results)

**Collection strategy:**
- Scrape from: weekly patch discussion threads, post-match threads, "change my
  view" style posts, and the general feed
- Filter to text posts with at least 3 sentences (too-short posts often can't
  be reliably classified)
- Collect across at least 3 different weeks to avoid event-driven skew

**If a label is underrepresented after 200 examples:**
- `analysis` underrepresented: search specifically for posts mentioning
  specific numbers, "according to u.gg/lolalytics", or patch note references
- `reaction` underrepresented: pull from post-match or post-patch threads
  sorted by `new` (early comments are more reactive)
- `hot_take` underrepresented: search for posts containing phrases like
  "unpopular opinion," "am I the only one," or "change my mind"

---

## 5. Evaluation Metrics

**Primary metrics: per-class F1 + macro F1**

Accuracy alone is misleading here because the class distribution is uneven
(hot_take is ~40% of posts). A model that always predicts `hot_take` would
score 40% accuracy — which sounds poor but beats a random baseline. Per-class
F1 separates precision and recall for each label, making it possible to see
whether the model is actually distinguishing `analysis` from `hot_take` or
just collapsing rare classes into common ones.

Macro F1 (unweighted average across classes) is the single-number summary
because it penalizes the model equally for failing on any class, regardless
of that class's frequency.

**Secondary metric: confusion matrix inspection**

The confusion matrix reveals *which* errors are being made. The most
informative errors for this task are `analysis` ↔ `hot_take` confusions (the
decision boundary we spent the most time defining). If the model fails here,
it's a labeling consistency problem, not a modeling problem.

**Why not weighted F1?** Weighted F1 would let a strong majority-class
performance mask poor minority-class performance — exactly the failure mode
we'd miss with accuracy.

---

## 6. Definition of Success

**Minimum viable:** Macro F1 ≥ 0.70 across all three labels on the held-out
test set. At this threshold, the model is outperforming a majority-class
baseline by a meaningful margin and is correctly distinguishing the harder
`analysis`/`hot_take` boundary more than it fails.

**Deployment-ready:** Macro F1 ≥ 0.78, with no individual class F1 below 0.65.
At this level, the model is reliable enough to use as a pre-labeling tool or
a lightweight community feed filter.

**Hard ceiling check:** If `analysis` F1 < 0.60, the model hasn't learned the
most important distinction and is not useful regardless of overall score.

---

## 7. AI Tool Plan

### Label stress-testing (before annotation)
Before annotating any examples, prompt Claude with the three label definitions
and the two edge case rules, then ask it to generate 8–10 posts that sit at
the boundary between `hot_take` and `analysis`. If any generated posts are
difficult to classify using the decision rules, the definitions need
tightening. Do this until every generated ambiguous post can be confidently
assigned with the existing rules.

*What to check:* Can every generated borderline post be resolved by applying
the "remove the opinion framing" test? If not, add a third decision rule before
proceeding.

### Annotation assistance (during annotation)
Use Claude to pre-label batches of 20–30 posts before reviewing them manually.
Prompt format: provide all three label definitions, both decision rules, and
the post text; ask for a label and a one-sentence rationale.

Pre-labeled examples will be tracked in a separate column (`ai_prelabel`) in
the annotation spreadsheet. All final labels are human-reviewed and may
override the AI pre-label. The AI pre-label column will be disclosed in the
project's AI Usage section and will not be used as ground truth.

### Failure analysis (after model evaluation)
After initial model evaluation, export all wrong predictions to a separate file
and prompt Claude with the full list. Ask it to identify 2–3 structural
patterns in the errors (e.g., "posts citing a single stat are being labeled
`analysis` when the reasoning doesn't support the claim").

*Verification step:* For each pattern Claude identifies, manually check 5
examples to confirm the pattern is real before acting on it. Do not adjust
label definitions based on AI-identified patterns alone — only act if the
pattern is confirmed by manual review.

---

*Last updated: Milestone 2*
