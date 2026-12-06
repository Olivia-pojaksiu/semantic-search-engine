# Semantic Search Engine

A search engine that finds text by **meaning**, not just exact words. For example, the query "what are the side effects of this medication" finds posts about medicines and side effects, even though they do not use those exact words.

## How it works

1. A pre-trained model (`all-MiniLM-L6-v2`) turns every post into an **embedding**, a list of 384 numbers that captures its meaning.
2. The search query is turned into an embedding in the same way.
3. **Cosine similarity** scores how close the query is to every post.
4. The posts are sorted by score, and the top 3 are shown.
5. If even the best score is below a threshold, the engine says "No good match found" instead of showing weak results.

## Two versions

| | v1 | v2 |
|---|---|---|
| Notebook | `semantic_search_engine.ipynb` | `semantic_search_engine_v2.ipynb` |
| Data | 1000 posts, 4 topics | 17,886 posts, all 20 topics |
| Hardware | CPU | Colab T4 GPU (batch encoding) |
| Threshold | 0.3 | 0.45 |

## Dataset

Forum posts from the 20 Newsgroups dataset (built into scikit-learn). Empty and very short posts (50 characters or less) were removed.

## What I learned: tuning the threshold

In v1, the query "how to bake a chocolate cake" scored 0.22, so a threshold of 0.3 correctly rejected it. In v2, with 20 topics, the same query scored 0.39 against loosely related food posts, so the old threshold let it through. I raised the threshold to 0.45, and the cake query was rejected again while real matches still worked. The lesson: a threshold must be re-tuned when the data changes.

## Example results (v2)

| Query | Best score | Result |
|---|---|---|
| what are the side effects of this medication | 0.53 | Posts about medicines and side effects |
| how to bake a chocolate cake | 0.39 | No good match found (below 0.45) |

## Tools used

Python, sentence-transformers, scikit-learn, Google Colab

## Files

- `semantic_search_engine.ipynb`: v1, the first version
- `semantic_search_engine_v2.ipynb`: v2, the bigger version
