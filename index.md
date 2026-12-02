---
layout: default
---

# Shared Interests, Shared Enemies
## How negative interactions shape relationships between Reddit communities

Reddit is not one community but tens of thousands of them, and they constantly talk *about* each other. A post in one subreddit links to a thread in another to praise it, to quote it, or to mock it. Between 2014 and 2017, almost one in ten of these cross-community links was hostile.

So what happens after one community attacks another? Does the target strike back, ignore it, or keep talking as if nothing happened? And when two communities share the same enemy, do they become allies?

We followed **858,488 hyperlinks between 67,180 subreddits** over three and a half years to find out.

---

### The story in four questions

| | Question | Short answer (so far) |
|---|---|---|
| [**1. After the attack**](rq1) | What follows a first hostile link between two communities? | Mostly **nothing**. Retaliation is rare, and it is concentrated among communities that already know each other. |
| [**2. Shared enemies**](rq2) | Does attacking the same target bring communities together? | Not really. Pairs with a common enemy connect slightly more often, but that is explained by how much they overlap overall. When they do connect, the first link is often **hostile**. |
| [**3. Predicting escalation**](rq3) | Can we tell in advance which attacks will be answered with hostility? | Partly. The **relationship history** is a strong signal. The **tone** of the attack adds almost nothing. |
| [**4. Finding your community**](rq4) | Can audience similarity and the network help users discover subreddits? | A working prototype suggests similar communities (`aww` → `cats`, `dogpictures`). Its evaluation is still to come. |

---

### Three things to remember

1. **Hostility usually goes unanswered.** In 69% of cases, the two communities do not link to each other again within 90 days of a first hostile link.
2. **Retaliation happens between acquaintances.** Pairs with more than ten earlier links answer back with hostility in 14% of cases, compared with 0.4% for strangers.
3. **The enemy of my enemy is not obviously my friend.** When two communities with a common target connect, their first link is negative twice as often as usual (19.9% vs 8.8%).

---

### How to read this site

Start with [The data](data) to see what a "hostile link" means here and what its limits are. Then follow the four chapters in order: each one builds on the previous.

All results describe **associations in observed hyperlinks**, not causal effects. A reverse link is not proof of a deliberate reply, and silence in the hyperlink network does not mean silence on Reddit.

> **Work in progress.** The prediction results (chapter 3) are validation results. The final numbers will come from a held-out test period once the models are frozen.
