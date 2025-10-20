# Movie-Recommendation-System

A simple content-based recommender system for movies, implemented in Python using scikit-learn's TF-IDF vectorizer and cosine similarity. It suggests similar movies based on combined features like genres, keywords, overview, cast, crew, and director. The system uses fuzzy matching (difflib) to handle misspelled inputs.

The dataset is based on the TMDB 5000 Movie Dataset, which includes details on ~4800 movies.

## Overview
- **movierec.ipynb**: Jupyter notebook that loads movie data, preprocesses features, computes similarity, and recommends movies based on user input.
- Key Techniques:
  - Feature combination (genres + keywords + cast + crew + director).
  - TF-IDF vectorization for text features.
  - Cosine similarity for ranking recommendations.
  - Difflib for finding close title matches.

Example: Input "titanix" suggests "Titanic" and similar movies like "The Dilemma", "Revolutionary Road", etc.

## Prerequisites
- Python 3.x
- Libraries: `numpy`, `pandas`, `scikit-learn`, `difflib` (built-in)
- Dataset: 'movies.csv' (TMDB 5000 Movie Dataset)
