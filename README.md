# MuseumLangID | Language identification

[View notebook](museum_language_id.ipynb) · [Open in Colab](https://colab.research.google.com/github/matteocasella98/museum-language-identification/blob/main/museum_language_id.ipynb)

Classify museum descriptions as Italian, English or German. A multinomial Naive Bayes baseline correctly classified **59 of 59** held-out descriptions. A random forest missed three English texts.

## Experiment

The [ProfessionAI dataset](https://raw.githubusercontent.com/Profession-AI/progetti-ml/refs/heads/main/Modello%20per%20l'identificazione%20della%20lingua%20dei%20testi%20di%20un%20museo/museo_descrizioni.csv) contains 294 descriptions, 98 per language. The notebook downloads the CSV over HTTPS and uses `Testo` as input and `Codice Lingua` as the label.

- Split the data by language with stratified sampling and seed 42. Keep 235 descriptions for training and 59 for evaluation.
- Apply the same cleaning function to training data and new text. Fit a TF-IDF vocabulary of words and word pairs on training data only.
- Compare both classifiers on the same features. Inspect per-language precision and recall in the notebook.

| Model | Correct | Test accuracy |
| --- | ---: | ---: |
| Multinomial Naive Bayes | 59/59 | 100% |
| Random forest | 56/59 | 94.92% |

## Try a new description

Replace one of the sample sentences in the final code cell and rerun it. The model always selects one of three languages. A perfect score on this small split says little about mixed-language captions, unseen languages or other museums. An independent collection would be a useful next evaluation.

## Run locally

From the repository directory, use Python 3 in a fresh virtual environment.

```bash
python -m pip install -r requirements.txt
python -m jupyterlab museum_language_id.ipynb
```

In Colab, run the cells in order. The original comments and examples are in Italian. The reported scores come from the saved notebook outputs. Package versions and remote data may change.

Matteo Casella · ProfessionAI coursework · AI Engineering track
