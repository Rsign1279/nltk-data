# NLTK data setup

How to download the NLTK data used by my NLP notebooks (data not redistributed).

The NLTK data files are third-party and are not copied into this repo. Download them from the official source:

```bash
pip install nltk
python -m nltk.downloader punkt punkt_tab averaged_perceptron_tagger averaged_perceptron_tagger_eng wordnet omw-1.4 stopwords
```

Source and licences: https://www.nltk.org/nltk_data/
