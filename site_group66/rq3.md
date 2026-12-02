---
layout: default
---

# 3. Predicting escalation

*At the moment A posts a hostile link to B, can we tell whether B will answer with hostility?*

## The task

```text
Starting event                       Next 30 days
A → B (−)                 →          Is there any B → A (−)?
                                      yes: escalation = 1
                                      no:  escalation = 0
```

We use the first hostile link of each directed pair (the chapter 1 cohort) and only information available **at that moment**. The split is chronological, so the model never learns from the future:

| Period | Events | Escalations |
|---|---:|---:|
| Train (until March 2016) | 19,606 | 159 (0.81%) |
| Validation (April – August 2016) | 5,628 | 71 (1.26%) |
| Test (October 2016 – March 2017) | 6,675 | *kept aside* |

Escalation is rare: about 1 event in 100. A model that always predicts "no escalation" would be 98.7% accurate and completely useless. We therefore measure **average precision (AP)**, which rewards placing real escalations at the top of the ranking. A constant score gets AP = 0.013.

## What the model knows

All models are regularised logistic regressions. They differ only in their inputs:

- **Basic history:** earlier A → B and B → A links, B's overall activity.
- **Detailed history:** adds recent activity of A and B, earlier hostile replies, each community's share of negative links, and time since the last contact.
- **+ network:** adds how many communities A and B link to and receive links from, and how many enemies they share.
- **+ text:** adds 15 features describing the tone of the attack (anger, swearing, *we* vs *they*, length…).

## If you could only check 1% of attacks…

![Top 1% of ranked events]({{ site.baseurl }}/assets/img/validation_top_one_percent.svg)

Imagine a moderator who can only review the 56 riskiest events. With detailed history, **24 of them** really escalate (42.9% precision), and these 24 cover a third of all 71 escalations. Basic history finds only 8.

The model is useful for prioritising, but far from perfect: 32 of its alerts are false, and 47 escalations are missed.

## Comparing the models

![Average precision by model]({{ site.baseurl }}/assets/img/validation_model_comparison.svg)

| Model | Validation AP |
|---|---:|
| Constant score | 0.013 |
| Text only | 0.023 |
| Basic history | 0.103 |
| Basic history + text | 0.106 |
| Detailed history + network | 0.204 |
| **Detailed history** | **0.242** |

Three lessons:

1. **History is the signal.** The tone of the attack alone barely beats chance. Adding it to history changes AP by +0.003, an improvement whose bootstrap interval includes zero.
2. **Escalation does not follow the most aggressive messages.** Attacks that get a hostile reply are longer and use more *we* and *they*, but contain slightly *less* anger and swearing.
3. **More features is not always better.** Network features beat basic history but not detailed history.

## What drives the predictions?

Shuffling one feature at a time shows what the detailed-history model relies on:

- **Has B linked to A before?** Shuffling it drops AP from 0.242 to about 0.05.
- **How active was B in the last 30 days?** Shuffling it drops AP to about 0.08.
- B's overall activity and B's past share of negative links help too.

## Precision or recall?

![Precision-recall curves]({{ site.baseurl }}/assets/img/validation_precision_recall.svg)

Every point on these curves is a different alert threshold. Catching nearly all escalations means accepting many false alerts. Detailed history gives higher precision than basic history at most recall levels.

## Takeaway

> Whether a hostile link gets a hostile reply depends much more on *who* is involved, and on their history together, than on *how* the attack is written.

> **Status:** these are validation results. Once the final feature sets are frozen, every model will be evaluated **once** on the October 2016 – March 2017 test period, and this page will be updated with those numbers.

[← Shared enemies](rq2) · [Next: Finding your community →](rq4)
