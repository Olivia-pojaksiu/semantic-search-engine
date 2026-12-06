# Semantic Search Engine

A search engine that finds text by **meaning**, not just exact words. For example, the query "who won the championship game" finds hockey posts even though the word "hockey" is never typed.

## How it works

1. A pre-trained model (`all-MiniLM-L6-v2`) turns every post into an **embedding**, a list of 384 numbers that captures its meaning.
2. The search query is turned into an embedding in the same way.
3. **Cosine similarity** scores how close the query is to every post.
4. The posts are sorted by score, and the top 3 are shown.
5. If even the best score is below 0.3, the engine says "No good match found" instead of showing weak results.

## Dataset

1000 forum posts from the 20 Newsgroups dataset (built into scikit-learn), taken from 4 topics: space, hockey, computer graphics and cars.

## Example results

| Query | Best score | Result |
|---|---|---|
| rocket launch to the moon | 0.53 | Post about a moon base and space spending |
| who won the championship game | 0.61 | Hockey game results |
| how to bake a chocolate cake | 0.22 | No good match found |

## Tools used

Python, sentence-transformers, scikit-learn, Google Colab

## Files

- `semantic_search_engine.ipynb`: the full notebook with code and outputs
