# Kazakh vs English sentence similarity: validating the Kazakh SICK dataset

AI Fundamentals lab, KBTU (Dec 2026), Alinur Ayazbay.

**Question.** Which English sentence relationships survive translation into Kazakh, and how do the translations change model scores?

## Method
- English and Kazakh versions of the SICK sentence pairs (train / trial / test), with checks for IDs and pairs repeated across splits.
- One Unicode-aware tokenizer for both languages (negation such as *жоқ / емес* and suffixes kept).
- TF-IDF, Word2Vec and FastText trained per language with identical settings, plus a frozen multilingual encoder (**e5-small**).
- Cosine similarity per pair; the F1-optimal cutoff is chosen on the trial split and applied once to test.
- Error analysis of pairs where one language is right and the other wrong.

## Key result

| Model | Same prediction in EN and KK | Cosine correlation EN-KK |
|---|---|---|
| TF-IDF | 70.0% | 0.705 |
| Word2Vec | 73.3% | 0.681 |
| FastText | 73.3% | 0.716 |
| **e5-small** | **88.1%** | **0.823** |

The multilingual encoder is far more consistent across languages. Error examples include passive voice, swapped roles and loose translations, where classical models see different words for the same meaning.

## Run
Put `Lab7_Train.csv`, `Lab7_Trial.csv` and `Lab7_Test.csv` (course files, not included) next to `lab7_kazakh_sick.ipynb`, set the config cell, then Run All (GPU recommended).
