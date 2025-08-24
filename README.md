# Arabic News Classification: Traditional & Deep Learning Approaches

This repository contains code and resources for Arabic news classification using a variety of Natural Language Processing (NLP) techniques. The project explores and compares traditional machine learning models and deep learning architectures with different feature extraction methods, including Bag-of-Words, TF-IDF, Word2Vec, and BERT embeddings.

## Table of Contents

- [Project Overview](#project-overview)
- [Files Included](#files-included)
- [Data](#data)
- [Requirements](#requirements)
- [Usage](#usage)
- [Results](#results)
- [Acknowledgements](#acknowledgements)
- [Author](#author)

---

## Project Overview

The goal of this project is to classify Arabic news articles into categories such as economics, politics, sport, and tech. The project systematically compares the performance of various feature extraction methods and classification models, including:

- **Traditional Models:** Naive Bayes, Decision Tree
- **Deep Learning Models:** LSTM, RNN
- **Feature Extraction:** Bag-of-Words, TF-IDF, Word2Vec (Wikipedia & Twitter), BERT (AraBERT)

## Files Included

- `NLP_News_Classification.ipynb`Main notebook: Preprocessing, feature extraction (BoW, TF-IDF), and classification using traditional and neural models.
- `NLP_News_Classification(Word2Vec).ipynb`Word2Vec notebook: Uses pretrained Word2Vec embeddings (Wikipedia and Twitter) with traditional and neural models.
- `NLP_News_Classification(BERT).ipynb`BERT notebook: Uses AraBERT for contextual embeddings, with both fine-tuning and feature-based approaches.
- `News_train.xlsx`Training dataset of Arabic news articles.
- `News_test.xlsx`
  Test dataset of Arabic news articles.

## Data

The datasets (`News_train.xlsx` and `News_test.xlsx`) contain Arabic news articles and their corresponding categories. Each file includes:

- `News`: The news article text (in Arabic)
- `Type`: The category label (e.g., economics, politics, sport, tech)

## Requirements

- Python 3.7+
- Jupyter Notebook
- pandas, numpy, scikit-learn, nltk, gensim
- tensorflow, keras
- torch, transformers
- matplotlib

You can install the required packages using:

```bash
pip install pandas numpy scikit-learn nltk gensim tensorflow keras torch transformers matplotlib
```

Some notebooks may require downloading pretrained models (Word2Vec, AraBERT) and NLTK resources.

## Usage

1. **Clone the repository and navigate to the project folder:**

   ```bash
   git clone https://github.com/yourusername/arabic-news-classification.git
   cd arabic-news-classification
   ```
2. **Place the data files (`News_train.xlsx`, `News_test.xlsx`) in the project directory.**
3. **Open the notebooks in Jupyter Notebook or JupyterLab:**

   ```bash
   jupyter notebook
   ```
4. **Run the notebooks in the following order for a comprehensive comparison:**

   - `NLP_News_Classification.ipynb`
   - `NLP_News_Classification(Word2Vec).ipynb`
   - `NLP_News_Classification(BERT).ipynb`
5. **Follow the instructions in each notebook to download any required pretrained models.**

## Results

Each notebook outputs accuracy scores and classification reports for the models and feature extraction methods used. The results provide a comparative analysis of traditional and deep learning approaches for Arabic news classification.

Performance plots and tables are included in the notebooks for easy comparison.

## Acknowledgements

- [AraBERT](https://github.com/aub-mind/arabert) by AUB MIND Lab
- [AraVec](https://github.com/bakrianoo/aravec) for pretrained Arabic Word2Vec models
- NLTK, scikit-learn, TensorFlow, PyTorch, HuggingFace Transformers

---

## Authro

Yousif Al Eshari
