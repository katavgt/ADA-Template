---
layout: default
---

# 4. Finding your community

*Can audience similarity and network information be combined to help users discover subreddits that match their interests?*

## From conflict to discovery

The first three chapters show that communities sharing an audience notice each other, for better or worse. We can turn the same signal around: if many users post in both A and B, someone who likes A might enjoy B.

## How the prototype works

```text
User picks a community A  →  rank every other community B by audience similarity  →  top 5 suggestions
```

For each suggestion, we also show how many hyperlinks connect A and B, and how many of them are hostile. That way, a user can see when two communities that share an audience actually dislike each other.

The arrow above describes the recommendation process, not a hyperlink: A and B can be similar even if they never linked to each other.

## Examples

| You like… | We suggest, among others… |
|---|---|
| `aww` | `cats`, `dogpictures` |
| `politics` | `politicaldiscussion` |
| `gaming` | `gtav` |

These suggestions look plausible, but plausibility is not evaluation. We have no data on what users actually liked.

## What comes next

- **Free-text queries.** Recommend communities from a sentence such as *"I like cats and photography"* using sentence embeddings. We have 258,681 post texts covering 27,856 communities, but only 6,676 of them have at least five texts. Coverage is the main challenge.
- **Network re-ranking.** Combine audience similarity with hyperlink connections and hostility history, then compare relevance and diversity with the similarity-only ranking.
- **Interactive demo** on this page.

> **Status:** recommending from a selected subreddit works. Recommending from free text is not implemented or evaluated yet.

[← Predicting escalation](rq3) · [About the project →](about)
