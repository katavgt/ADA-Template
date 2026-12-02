---
layout: default
---

# About this project

This data story is the project of **group 66** for [Applied Data Analysis (CS-401)](https://epfl-ada.github.io/) at EPFL, 2026.

## Team

| Chapter | Team members |
|---|---|
| 1. After the attack | Eloi, Katharina, Aurélien |
| 2. Shared enemies | Margaux, Maud |
| 3. Predicting escalation | Aurélien, Margaux, Katharina |
| 4. Finding your community | Eloi, Maud |

## Data

- [Reddit Hyperlink Network](https://snap.stanford.edu/data/soc-RedditHyperlinks.html) (SNAP, Stanford): subreddit-to-subreddit hyperlinks, 2014–2017, with sentiment labels and text features.
- [Reddit Embeddings](https://snap.stanford.edu/data/web-RedditEmbeddings.html) (SNAP, Stanford): 300-dimensional subreddit vectors learned from user activity.

## Methods in short

- **Preprocessing:** we merge the body and title files, split the 86 text features into columns, and always compare shares rather than counts, because Reddit grows over the period.
- **Chapter 1:** 30-day reverse-link rates, stratified on prior interactions and target activity; 90-day trajectories after the first hostile link of each directed pair.
- **Chapter 2:** snapshot design (exposure before the cutoff, outcome over the next 90 days), standardisation on activity and number of shared targets, and a shuffled-sign null model.
- **Chapter 3:** regularised logistic regressions on features available at the time of the attack, chronological train/validation/test split, average precision with paired bootstrap intervals, and permutation importance.
- **Chapter 4:** cosine similarity between audience embeddings, with hyperlink counts as context.

## Limitations

- The sentiment label is a classifier's prediction, not ground truth.
- A reverse link is not proof of a deliberate reply, and silence in the hyperlink network does not mean silence on Reddit.
- Embeddings cover active communities better, and they are learned over the same period as the conflicts.
- Pairs share communities, so observations are not independent and the confidence intervals are too narrow.
- All results are descriptive associations, not causal effects.

## Code

The analysis code and notebook are in the project repository.

## Use of AI

We used generative AI tools to help with coding, debugging and writing. The team reviewed and edited all code, results and text.
