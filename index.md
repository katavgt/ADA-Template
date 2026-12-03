---
layout: story
sections:
  - id: data
    title: The data
  - id: attack
    number: 1
    title: After the attack
  - id: enemies
    number: 2
    title: Shared enemies
  - id: prediction
    number: 3
    title: Predicting escalation
  - id: discovery
    number: 4
    title: Finding your community
  - id: conclusion
    title: What we learned
  - id: team
    title: Team
---

<p class="lead" id="intro">Reddit is not one community but tens of thousands of them, and they constantly talk <em>about</em> each other. A post in one subreddit links to a thread in another to praise it, to quote it, or to mock it. Between 2014 and 2017, almost one in ten of these cross-community links was hostile.</p>

So what happens after one community attacks another? Does the target strike back, ignore it, or keep talking as if nothing happened? And when two communities share the same enemy, do they become allies?

We followed **858,488 hyperlinks between 67,180 subreddits** over three and a half years to answer four questions:

<ol class="questions">
  <li><a href="#attack"><strong>After the attack.</strong></a> What follows a first hostile link between two communities: escalation, silence, or renewed exchange?</li>
  <li><a href="#enemies"><strong>Shared enemies.</strong></a> Does attacking the same target bring two communities together?</li>
  <li><a href="#prediction"><strong>Predicting escalation.</strong></a> Can we tell in advance which attacks will be answered with hostility?</li>
  <li><a href="#discovery"><strong>Finding your community.</strong></a> Can audience similarity and the network help users discover subreddits?</li>
</ol>

All results describe **associations in observed hyperlinks**, not causal effects. A reverse link is not proof of a deliberate reply, and silence in the hyperlink network does not mean silence on Reddit.

<h2 id="data">The data</h2>

### A map of who talks about whom

We use the [Reddit Hyperlink Network](https://snap.stanford.edu/data/soc-RedditHyperlinks.html) from Stanford SNAP. Each row is a post in a **source** subreddit that links to a **target** subreddit, with a timestamp and a sentiment label:

- **negative (−):** the post is hostile towards the target community;
- **neutral or positive (+):** everything else. This is *not* the same as friendly.

The label comes from a classifier, so it is a prediction, not ground truth. Each post also comes with 86 text features: length, VADER sentiment scores, and LIWC word categories such as *anger* or *we*.

| | |
|---|---|
| Hyperlinks | 858,488 (body 286,561, title 571,927) |
| Subreddits | 67,180 |
| Directed pairs A → B | 339,643 |
| Period | 31 Dec 2013 to 30 Apr 2017 |
| Share negative | **9.6%** (title 10.7%, body 7.4%) |

The data is clean: no missing values, duplicates or self-links. Formally, we see it as a **directed, signed, temporal graph**: a set of links $$(A, B, t, s)$$, where community $$A$$ links to community $$B$$ at time $$t$$ with sign $$s \in \{-1, +1\}$$.

### Reddit grows, hostility does not

<figure class="wide">
  <img src="{{ site.baseurl }}/assets/img/monthly_activity.png" alt="Monthly number of links and monthly share of negative links, 2014 to 2017">
  <figcaption>Figure 1. Monthly number of links (top) and share of negative links (bottom). The first point is the partial month of December 2013.</figcaption>
</figure>

The number of links roughly doubles between 2014 and 2017, but the **share** of negative links stays around 9–10%. Because Reddit grows so much, we always compare shares rather than raw counts.

### A few loud communities

<figure class="narrow">
  <img src="{{ site.baseurl }}/assets/img/degree_ccdf.png" alt="Degree distributions of outgoing and incoming links on log-log axes">
  <figcaption>Figure 2. Share of subreddits with at least k outgoing or incoming links (log scales).</figcaption>
</figure>

Most subreddits have only one or two links, while a few have thousands. Hostility is just as uneven. The main senders of negative links are meta and commentary communities such as `subredditdrama` (8,987 negative links), `bestof` and `drama`. The main targets are large general subreddits such as `askreddit` (3,366), `worldnews`, `news` and `pics`. A big community links back more often simply because it links more, so activity has to be taken into account in every comparison.

### What does a hostile post look like?

<figure class="narrow">
  <img src="{{ site.baseurl }}/assets/img/text_smd.png" alt="Standardized mean differences of text features between negative and non-negative posts">
  <figcaption>Figure 3. Text features with the largest standardized mean differences between negative and non-negative posts.</figcaption>
</figure>

Negative posts contain more negative emotion, anger and swear words, and have a lower overall sentiment. The differences concern **tone**, not basic properties like length. The label measures hostility *towards the target*, so it agrees only partly with general sentiment: polite criticism and irony still count as negative.

<div class="method">
<details>
<summary>Method: standardized mean difference</summary>
<p>For each text feature \(j\), we compare negative and non-negative posts with</p>
\[\text{SMD}_j = \frac{\bar x_{j,\text{neg}} - \bar x_{j,\text{pos}}}{\sqrt{\left(s^2_{j,\text{neg}} + s^2_{j,\text{pos}}\right)/2}}\]
<p>where \(\bar x\) is a mean and \(s^2\) a variance in each group. A value with \(\lvert \text{SMD}_j \rvert > 0.1\) is usually considered non-negligible. Unlike a t-test, the SMD does not become "significant" just because we have 858,488 posts.</p>
</details>
</div>

### A second dataset: who shares an audience?

We also use the [SNAP subreddit embeddings](https://snap.stanford.edu/data/web-RedditEmbeddings.html): one 300-dimensional vector $$\mathbf v_A$$ per subreddit, learned from which users post where. We measure how much two communities share an audience with the **cosine similarity**:

$$\mathrm{sim}(A,B)=\frac{\mathbf v_A^\top\mathbf v_B}{\lVert\mathbf v_A\rVert\,\lVert\mathbf v_B\rVert}$$

A value close to 1 means the same users tend to post in both communities. That does not necessarily mean they share opinions. Only 47% of subreddits have a vector, but the missing ones are tiny: both endpoints are covered for 90% of links and 93% of negative links. The flip side is a bias towards large, active communities.

<figure class="wide">
  <img src="{{ site.baseurl }}/assets/img/embedding_coverage.png" alt="Embedding coverage by subreddit activity and by trajectory outcome">
  <figcaption>Figure 4. Share of subreddits with an embedding, by activity (left), and share of trajectories where both communities have one, by outcome (right).</figcaption>
</figure>

<header class="chapter" id="attack">
  <span class="chapter-num">1</span>
  <h2>After the attack</h2>
  <p class="chapter-q">How do negative interactions shape the relationship between two communities? When does hostility escalate, persist, or give way to renewed engagement?</p>
</header>

### Does hostility call for hostility?

For every link A → B, we look at the next 30 days: does B post a negative link back to A?

| Starting link A → B | B → A (−) within 30 days | Any B → A link within 30 days |
|---|---:|---:|
| negative (−) | **1.71%** | 6.85% |
| neutral or positive (+) | 0.98% | 10.70% |

Busy communities link back more often anyway, so we also compare links with a similar history and a similar target activity. After this adjustment, a hostile link is followed by a hostile reply **0.84 percentage points** more often. But it is followed by **fewer** reverse links overall: hostility seems to close the conversation more often than it starts a fight.

<figure class="narrow">
  <img src="{{ site.baseurl }}/assets/img/rq1_response_delay.png" alt="Share of links followed by a reverse link, by days after the link">
  <figcaption>Figure 5. Share of links followed by a reverse link of any sign, by number of days after the link.</figcaption>
</figure>

<div class="method">
<details>
<summary>Method: adjusted reverse-response rate</summary>
<p>For a link A → B at time \(t\), the outcome is whether B posts a negative link to A in \((t,\, t+30\text{ days}]\). We write \(p^{-}\) and \(p^{+}\) for the rate of this outcome after negative and after non-negative starting links.</p>
<p>We split links into strata \(s\) of earlier interactions in both directions and of target activity, and average the within-stratum differences, weighted by the number \(n^{-}_s\) of negative links in each stratum:</p>
\[\Delta_{\text{adj}} = \sum_s w_s \left(p^{-}_s - p^{+}_s\right), \qquad w_s = \frac{n^{-}_s}{\sum_{s'} n^{-}_{s'}}\]
<p>We find \(\Delta_{\text{adj}} = +0.84\) percentage points.</p>
</details>
</div>

### Five possible endings

We then follow **31,750 directed pairs** from their first observed hostile link over 90 days, after 180 days of observation, and sort what happens into five outcomes:

| Outcome | What we observe | Share |
|---|---|---:|
| Silence | No more links between A and B, although B keeps linking elsewhere | **59.7%** |
| Renewed exchange | Neutral or positive links in either direction, with no hostile reply | 26.5% |
| Target inactive | No more links, and no observed outgoing link from B at all | 8.9% |
| Repeated attack | Only further hostile links from A | 2.9% |
| Retaliation | At least one hostile link from B back to A | **1.9%** |

The most frequent sequence after the first attack is simply nothing (21,791 trajectories). When something does happen, it is usually A linking to B again, not B answering.

### History changes everything

<figure class="wide">
  <img src="{{ site.baseurl }}/assets/img/rq1_outcomes_by_history.png" alt="Outcome shares by number of earlier links between the two communities">
  <figcaption>Figure 6. Outcome within 90 days of the first negative link, by number of earlier links between the two communities.</figcaption>
</figure>

The picture flips once two communities already know each other. Between strangers, 73% of first attacks end in silence and only 0.4% in retaliation. Between old acquaintances with more than ten earlier links, only 9% end in silence, 75% in renewed exchange, and **14% in retaliation**. Familiar pairs keep talking, in both tones. Part of this effect may come from activity: busy communities link more of everything.

### Shared audiences, sharper replies

<figure class="narrow">
  <img src="{{ site.baseurl }}/assets/img/rq1_similarity_by_outcome.png" alt="Distribution of audience similarity by outcome">
  <figcaption>Figure 7. Audience similarity between A and B, by outcome, with random pairs as a reference.</figcaption>
</figure>

Pairs where B retaliates have the most similar audiences: a median cosine similarity of 0.62, compared with 0.52 for random pairs, 0.49 for renewed exchanges and 0.38 for silence. Sharing users does not make communities friendlier. It makes them more likely to notice each other, and to answer back.

> A first hostile link usually ends the conversation. Hostile replies are rare, and they come from communities that already have a history together and share an audience.

<header class="chapter" id="enemies">
  <span class="chapter-num">2</span>
  <h2>Shared enemies</h2>
  <p class="chapter-q">Does hostility towards the same third community bring two communities together?</p>
</header>

### The experiment

We take a snapshot of the network on **1 January 2016** and look at pairs of communities A and B that have **never linked to each other**. Then we watch the next 90 days:

```text
Before 2016                          Next 90 days
A ──(−)──> C <──(−)── B              does a first A → B or B → A link appear?
```

We compare three groups:

- **Shared negative target:** A and B both attacked the same community C.
- **Shared non-negative target only** (our reference): A and B both linked neutrally to the same C, and both are hostile elsewhere. The two groups differ mainly in the *sign* of what they share.
- **Random pairs** from the same pool of communities.

To keep giant hubs from dominating, we only use targets with 2 to 100 distinct attackers.

### A small raw difference…

| Group | Unlinked pairs | Connect within 90 days |
|---|---:|---:|
| Shared negative target | 115,850 | **1.02%** |
| … also sharing a non-negative target | 29,808 | 2.67% |
| … sharing only negative targets | 86,042 | 0.45% |
| Shared non-negative target only | 159,924 | 0.89% |
| Random pairs | 10,000 | 0.04% |

Pairs with a common enemy connect slightly more often than the reference group (ratio 1.14). But the table already holds a hint: pairs that share *both* a negative and a non-negative target connect six times more often than pairs sharing only hostility. **Overall overlap seems to matter more than the shared enemy.**

### …that disappears at equal overlap

<figure class="wide">
  <img src="{{ site.baseurl }}/assets/img/rq2_adjusted_comparison.svg" alt="Connection rates of shared-negative and reference pairs, raw and standardised">
  <figcaption>Figure 8. Share of pairs that connect within 90 days. The ratio compares the two groups. The grey band is the range of the shuffled-sign null model.</figcaption>
</figure>

Once we compare pairs that are equally active **and** share the same number of targets, the ratio falls to **0.94**: a common enemy brings no extra chance of connecting. The result holds at three snapshot dates (mid-2015, January 2016 and mid-2016), with ratios between 0.92 and 0.95.

A shuffled-sign null model never reaches the observed 1.02%. So real hostility does single out a special set of pairs: mostly meta and commentary communities that link to the same places in general.

<div class="method">
<details>
<summary>Method: standardisation and null model</summary>
<p>For each group \(G\) of unlinked pairs, the outcome is the share \(r_G\) of pairs whose first A–B link appears within 90 days of the snapshot.</p>
<p>Active pairs and pairs that share many targets connect more easily, whatever the sign. We split pairs into strata \(s\) of activity (and, in a second step, of number of shared targets), then reweight the reference group so it has the same mix of strata as the shared-negative group:</p>
\[r^{\text{std}}_{\text{ref}} = \sum_s \pi_s \, r_{\text{ref},s}, \qquad \pi_s = \frac{n_{\text{neg},s}}{\sum_{s'} n_{\text{neg},s'}}, \qquad \text{ratio} = \frac{r_{\text{neg}}}{r^{\text{std}}_{\text{ref}}}\]
<p>where \(n_{\text{neg},s}\) is the number of shared-negative pairs in stratum \(s\) and \(r_{\text{ref},s}\) the connection rate of reference pairs in that stratum.</p>
<p><strong>Null model.</strong> 50 times, we shuffle which of each community's outgoing edges are negative, keeping its targets and its number of negative edges fixed, and recompute the shared-negative rate. The shuffles give 0.72% to 0.81%, never the observed 1.02%.</p>
</details>
</div>

### More enemies in common, more new links

<figure class="wide">
  <img src="{{ site.baseurl }}/assets/img/rq2_dose_response.svg" alt="Connection rate by number of shared negative targets">
  <figcaption>Figure 9. Share of pairs that connect within 90 days, by number of shared negative targets, with 95% Wilson intervals. Pairs share communities, so they are not independent and these intervals are too narrow.</figcaption>
</figure>

The more enemies two communities share, the more likely they are to connect: from 0.78% with one shared enemy to 4.56% with six or more. But a larger overall overlap would produce exactly the same pattern, so this cannot separate the two explanations.

### The enemy of my enemy…

<figure class="narrow">
  <img src="{{ site.baseurl }}/assets/img/rq2_first_link_sign.svg" alt="Share of first new links that are negative, by group">
  <figcaption>Figure 10. Share of first new links that are negative, among pairs that connect within 90 days.</figcaption>
</figure>

When pairs with a shared enemy do connect, their **first link is hostile in 19.9% of cases**, compared with 8.8% in the reference group and 9.6% across all links. The pairs that connect most are communities like `drama`, `circlebroke2`, `shitpost` and `bestof`, and they often meet by attacking each other.

> Sharing an enemy is a marker of overlap, not a recipe for alliance. When "allies" finally meet, they are twice as likely as usual to start with hostility.

<header class="chapter" id="prediction">
  <span class="chapter-num">3</span>
  <h2>Predicting escalation</h2>
  <p class="chapter-q">At the moment A posts a hostile link to B, can we tell whether B will answer with hostility within 30 days?</p>
</header>

### A rare event

We use the first hostile link of each directed pair from chapter 1, and only information available **at that moment**. The split is chronological, so the model never learns from the future:

| Period | Events | Escalations |
|---|---:|---:|
| Train (until March 2016) | 19,606 | 159 (0.81%) |
| Validation (April to August 2016) | 5,628 | 71 (1.26%) |
| Test (October 2016 to March 2017) | 6,675 | *kept aside* |

Escalation happens in about 1 event out of 100. A model that always predicts "no escalation" would be 98.7% accurate and completely useless. We therefore measure **average precision (AP)**, which rewards placing real escalations at the top of the ranking. A constant score gets AP = 0.013.

We train logistic regressions that differ only in their inputs:

- **Basic history:** earlier A → B and B → A links, and B's overall activity.
- **Detailed history:** adds recent activity of A and B, earlier hostile replies, each community's share of negative links, and time since the last contact.
- **Network:** adds how many communities A and B link to and receive links from, and how many enemies they share.
- **Text:** adds 15 features describing the tone of the attack (anger, swearing, *we* and *they*, length).

### If you could only check 1% of attacks

<figure class="wide">
  <img src="{{ site.baseurl }}/assets/img/validation_top_one_percent.svg" alt="Escalations among the 56 highest-ranked validation events, by model">
  <figcaption>Figure 11. Among the 56 events each model ranks highest (top 1% of validation), how many really escalate.</figcaption>
</figure>

Imagine a moderator who can only review the 56 riskiest events. With detailed history, **24 of them** really escalate (precision 42.9%), and these 24 cover a third of all 71 escalations (recall 33.8%). Basic history finds only 8. The model is useful for prioritising, but far from perfect: 32 of its alerts are false, and 47 escalations are missed.

### History beats tone

<figure class="wide">
  <img src="{{ site.baseurl }}/assets/img/validation_model_comparison.svg" alt="Validation average precision by model with bootstrap intervals">
  <figcaption>Figure 12. Validation average precision with 95% bootstrap intervals. The dashed line is the constant-score baseline.</figcaption>
</figure>

| Model | Validation AP |
|---|---:|
| Constant score | 0.013 |
| Text only | 0.023 |
| Basic history | 0.103 |
| Basic history + text | 0.106 |
| Detailed history + network | 0.204 |
| **Detailed history** | **0.242** |

The tone of the attack alone barely beats chance, and adding it to history changes AP by only +0.003, an improvement whose bootstrap interval includes zero. Escalation does not follow the most aggressive messages: attacks that get a hostile reply are longer and use more *we* and *they*, but contain slightly *less* anger and swearing. More features is not always better either: network features beat basic history, but not detailed history.

What does the best model rely on? Shuffling whether **B has linked to A before** drops AP from 0.242 to about 0.05. Shuffling **B's activity in the last 30 days** drops it to about 0.08. This shows what the model uses, not what *causes* escalation.

<figure class="wide">
  <img src="{{ site.baseurl }}/assets/img/validation_precision_recall.svg" alt="Precision-recall curves on validation">
  <figcaption>Figure 13. Precision–recall curves on validation. Each point is a different alert threshold: catching nearly all escalations means accepting many false alerts.</figcaption>
</figure>

<div class="method">
<details>
<summary>Method: model, metric and feature importance</summary>
<p>For an event with preprocessed features \(z_1, \dots, z_p\), the model gives a risk score</p>
\[\hat y = \sigma\!\left(\beta_0 + \sum_{j=1}^{p} \beta_j z_j\right), \qquad \sigma(u) = \frac{1}{1 + e^{-u}}\]
<p>The coefficients are learned on the training period by minimising a class-weighted log-loss with an L2 penalty:</p>
\[\min_{\beta} \; \frac{1}{2}\lVert \beta \rVert^2 + C \sum_{i} w_{y_i}\Big[-y_i \log \hat y_i - (1 - y_i)\log(1 - \hat y_i)\Big]\]
<p>The weights \(w_y\) give the rare escalations more importance, and \(C\) is chosen on validation among 0.001, 0.01, 0.1, 1 and 10. Counts are transformed with \(\log(1+x)\) and features are standardised with training statistics only. Because of the class weights, \(\hat y\) is used to rank events, not as a calibrated probability.</p>
<p>If we raise an alert for every event above a threshold, precision is the share of alerts that are real escalations and recall the share of escalations that get an alert. Average precision summarises the whole precision–recall curve:</p>
\[\text{AP} = \sum_k \left(R_k - R_{k-1}\right) P_k\]
<p>where \(P_k\) and \(R_k\) are the precision and recall at the \(k\)-th threshold. AP = 0.242 does not mean that 24.2% of predictions are correct. Intervals come from 1,000 bootstrap resamples of the validation events; two models are compared on the same resamples (paired bootstrap).</p>
<p>The permutation importance of feature \(j\) is the drop in AP when that feature is shuffled across validation events, averaged over 10 shuffles: \(I_j = \text{AP} - \text{AP}_{j\text{ shuffled}}\).</p>
</details>
</div>

> Whether a hostile link gets a hostile reply depends much more on *who* is involved, and on their history together, than on *how* the attack is written.

<aside class="note"><p><strong>Status:</strong> these are validation results. Once the final feature sets are frozen, every model will be evaluated once on the October 2016 to March 2017 test period, and this section will be updated with those numbers.</p></aside>

<header class="chapter" id="discovery">
  <span class="chapter-num">4</span>
  <h2>Finding your community</h2>
  <p class="chapter-q">Can audience similarity and network information be combined to help users discover subreddits that match their interests?</p>
</header>

The first three chapters show that communities sharing an audience notice each other, for better or worse. We can turn the same signal around: if many users post in both A and B, someone who likes A might enjoy B.

Our prototype takes a community A and suggests the five communities with the most similar audiences:

$$\text{Rec}_5(A) = \underset{B \neq A}{\text{top-5}} \; \mathrm{sim}(A,B)$$

For each suggestion, it also shows how many hyperlinks connect A and B, and how many of them are hostile. That way, a user can see when two communities that share an audience actually dislike each other. A and B can be similar even if they never linked to each other.

| You like… | We suggest, among others… |
|---|---|
| `aww` | `cats`, `dogpictures` |
| `politics` | `politicaldiscussion` |
| `gaming` | `gtav` |

These suggestions look plausible, but plausibility is not evaluation: we have no data on what users actually liked. Next, we want to recommend communities from a sentence such as *"I like cats and photography"* using sentence embeddings, and to re-rank suggestions with hyperlink information. Text coverage is the main challenge: we have 258,681 post texts covering 27,856 communities, but only 6,676 of them have at least five texts.

<aside class="note"><p><strong>Status:</strong> recommending from a selected subreddit works. Recommending from free text is not implemented or evaluated yet.</p></aside>

<h2 id="conclusion">What we learned</h2>

**Hostility usually goes unanswered.** In about 69% of cases, the two communities do not link to each other again within 90 days of a first hostile link.

**Retaliation happens between acquaintances.** Pairs with more than ten earlier links answer back with hostility in 14% of cases, compared with 0.4% for strangers. History, not tone, is also what makes escalation predictable.

**The enemy of my enemy is not obviously my friend.** A common target does not make two communities more likely to connect once overlap is taken into account, and when they do connect, their first link is negative twice as often as usual.

### Limitations

- The sentiment label is a classifier's prediction, not ground truth.
- A reverse link is not proof of a deliberate reply, and silence in the hyperlink network does not mean silence on Reddit.
- Embeddings cover active communities better, and they are learned over the same period as the conflicts.
- Pairs share communities, so observations are not independent and the confidence intervals are too narrow.
- All results are descriptive associations, not causal effects.

We used generative AI tools to help with coding, debugging and writing. The team reviewed and edited all code, results and text.
