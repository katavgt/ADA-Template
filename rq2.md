---
layout: default
---

# 2. Shared enemies

*Does hostility towards the same third community bring two communities together?*

## The experiment

We take a snapshot of the network on **1 January 2016** and look at pairs of communities A and B that have **never linked to each other**:

```text
Before 2016                                 Next 90 days
A ──(−)──> C <──(−)── B                     does a first A → B or B → A link appear?
```

We compare three groups:

- **Shared negative target:** A and B both attacked the same community C.
- **Shared non-negative target only** (main reference): A and B both linked neutrally to the same C, and both are hostile elsewhere. So the two groups differ mainly in the *sign* of what they share.
- **Random pairs** from the same pool of communities.

To avoid giant hubs dominating, we keep targets with 2 to 100 distinct attackers.

## A small raw difference…

| Group | Unlinked pairs | Connect within 90 days |
|---|---:|---:|
| Shared negative target | 115,850 | **1.02%** |
| … also sharing a non-negative target | 29,808 | 2.67% |
| … sharing only negative targets | 86,042 | 0.45% |
| Shared non-negative target only | 159,924 | 0.89% |
| Random pairs | 10,000 | 0.04% |

Pairs with a common enemy connect slightly more often than the reference group (ratio 1.14). Random pairs almost never connect, but that is because they share no targets at all.

The hint is already in the table: pairs that share *both* a negative and a non-negative target connect six times more often than pairs sharing only hostility. **Overall overlap seems to matter more than the shared enemy.**

## …that disappears at equal overlap

| Comparison | Shared negative | Reference | Ratio |
|---|---:|---:|---:|
| Raw | 1.02% | 0.89% | 1.14 |
| Same activity | 1.02% | 0.77% | 1.33 |
| Same activity **and** same number of shared targets | 1.02% | 1.09% | **0.94** |

Once we compare pairs that are equally active and share the same number of targets, a common enemy brings **no extra chance** of connecting. The result holds at three snapshot dates (mid-2015, 2016, mid-2016), with ratios between 0.92 and 0.95.

A shuffled-sign null model (50 random reassignments of which links are negative) never reaches the observed 1.02%. So real hostility does single out a special set of pairs: mostly meta and commentary communities that link to the same places in general.

## More enemies in common, closer ties?

| Shared negative targets | 1 | 2 | 3–5 | 6+ |
|---|---:|---:|---:|---:|
| Connect within 90 days | 0.78% | 2.55% | 2.95% | 4.56% |

The more enemies two communities share, the more likely they are to connect. But this is exactly what a larger overall overlap would also produce, so it cannot separate the two explanations.

## The enemy of my enemy…

When pairs with a shared enemy do connect, their **first link is hostile in 19.9% of cases**, compared with 8.8% in the reference group and 9.6% across all links. The pairs that connect most are communities like `drama`, `circlebroke2`, `shitpost` and `bestof`, and they often meet by attacking each other.

## Takeaway

> Sharing an enemy is a marker of overlap, not a recipe for alliance. When "allies" finally meet, they are twice as likely as usual to start with hostility.

**Next steps:** match pairs on audience similarity, include the most targeted hubs, and test signed triads (structural balance) directly.

[← After the attack](rq1) · [Next: Predicting escalation →](rq3)
