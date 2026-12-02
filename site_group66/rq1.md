---
layout: default
---

# 1. After the attack

*How do negative interactions shape the relationship between two communities? When does hostility escalate, persist, or give way to renewed engagement?*

## Does hostility call for hostility?

For every link A → B, we look at the next 30 days: does B post a negative link to A?

| Starting link A → B | Followed by B → A (−) within 30 days | Followed by any B → A link |
|---|---|---|
| negative (−) | **1.71%** | 6.85% |
| neutral / positive (+) | 0.98% | 10.70% |

A hostile link is followed by a hostile reply slightly more often (+0.84 percentage points after comparing links with similar earlier interactions and target activity). But it is followed by **fewer** reverse links overall. Hostility seems to close the conversation more often than it starts a fight.

![Delay of reverse links]({{ site.baseurl }}/assets/img/rq1_response_delay.png)

## Five possible endings

We then follow **31,750 directed pairs** from their first observed hostile link over 90 days and sort what happens into five outcomes:

| Outcome | What we observe | Share |
|---|---|---:|
| Silence | No more links between A and B, although B keeps linking elsewhere | **59.7%** |
| Renewed exchange | Neutral/positive links in either direction, with no hostile reply | 26.5% |
| Target inactive | No more links, and no observed outgoing link from B at all | 8.9% |
| Repeated attack | Only further hostile links from A | 2.9% |
| Retaliation | At least one hostile link from B back to A | **1.9%** |

The most frequent sequence after the first attack is simply… nothing. When something does happen, it is usually A linking to B again, not B answering.

## History changes everything

![Outcomes by prior interactions]({{ site.baseurl }}/assets/img/rq1_outcomes_by_history.png)

The picture flips once two communities already know each other:

- **Strangers** (no earlier link): 73% silence, 0.4% retaliation.
- **Old acquaintances** (11+ earlier links): 9% silence, 75% renewed exchange, and **14% retaliation**.

Familiar pairs keep talking, in both tones. Part of this effect may come from activity: busy communities link more of everything.

## Shared audiences, sharper replies

![Audience similarity by outcome]({{ site.baseurl }}/assets/img/rq1_similarity_by_outcome.png)

Pairs where B retaliates have the **most similar audiences** (median cosine similarity 0.62), compared with 0.49 for renewed exchanges and 0.38 for silence. Sharing users does not make communities friendlier. It makes them more likely to notice each other, and to answer back.

## Takeaway

> A first hostile link usually ends the conversation. Hostile replies are rare, and they come from communities that already have a history together and share an audience.

**Next steps:** survival models and a multinomial regression to separate history, activity and audience similarity, and sensitivity checks on the follow-up window.

[← The data](data) · [Next: Shared enemies →](rq2)
