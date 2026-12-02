---
layout: default
---

# The data

## A map of who talks about whom

We use the [Reddit Hyperlink Network](https://snap.stanford.edu/data/soc-RedditHyperlinks.html) from Stanford SNAP. Each row is a post in a **source** subreddit that links to a **target** subreddit, with a timestamp and a sentiment label:

- **(−) negative:** the post is hostile towards the target community;
- **(+) neutral or positive:** everything else. This is *not* the same as friendly.

The label comes from a classifier, so it is a prediction, not ground truth. Each post also comes with 86 text features (length, VADER sentiment scores, LIWC word categories such as *anger* or *we*).

| | |
|---|---|
| Hyperlinks | 858,488 (body 286,561 · title 571,927) |
| Subreddits | 67,180 |
| Directed pairs A → B | 339,643 |
| Period | 31 Dec 2013 – 30 Apr 2017 |
| Share negative | **9.6%** (title 10.7%, body 7.4%) |

The data is clean: no missing values, duplicates or self-links. The body and title files do not overlap, so we merge them and keep every link.

## Reddit grows, hostility does not

![Monthly links and negative share]({{ site.baseurl }}/assets/img/monthly_activity.png)

The number of links roughly doubles between 2014 and 2017, but the **share** of negative links stays around 9–10%. Because Reddit grows so much, we always compare shares rather than raw counts.

## A few loud communities

![Degree distributions]({{ site.baseurl }}/assets/img/degree_ccdf.png)

Most subreddits have only one or two links, while a few have thousands. Hostility is just as uneven:

- **Main senders of negative links:** meta and commentary communities such as `subredditdrama` (8,987 negative links), `bestof` and `drama`.
- **Main targets:** large general subreddits such as `askreddit` (3,366), `worldnews`, `news` and `pics`.

Activity therefore has to be taken into account in every comparison. A big community will link back more often simply because it links more.

## What does a hostile post look like?

![Standardized mean differences between negative and non-negative posts]({{ site.baseurl }}/assets/img/text_smd.png)

Compared with other posts, negative posts contain more negative emotion, anger and swear words, and have a lower overall sentiment. The differences concern **tone**, not basic text properties like length. The label measures hostility *towards the target*, so it agrees only partly with general sentiment: polite criticism and irony still count as negative.

## A second dataset: who shares an audience?

We also use the [SNAP subreddit embeddings](https://snap.stanford.edu/data/web-RedditEmbeddings.html): one 300-dimensional vector per subreddit, learned from which users post where. Two subreddits with similar vectors (high cosine similarity) **share an audience**. That does not necessarily mean they share opinions.

![Embedding coverage]({{ site.baseurl }}/assets/img/embedding_coverage.png)

Only 47% of subreddits have a vector, but the missing ones are tiny. Both endpoints are covered for 90% of links and 93% of negative links. The flip side is a bias towards large, active communities.
