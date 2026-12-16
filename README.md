# Master thesis: multi-task sentiment analysis (experiments)

Notebook `Master_Thesis_Eman_Hrustemović_.ipynb` with the experiments for my MSc thesis in Data Science at International Burch University (supervisor: Prof. Dr. Dželila Mehanović).

It is the working notebook behind the paper *Comparative Evaluation of Machine Learning and Transformer-Based Approaches for Multi-Task Sentiment Analysis on Amazon Food Reviews* (accepted for Springer conference proceedings, BHAAAS IAT 2026). A cleaner, documented version of the paper code is here: [sentiment-analysis-amazon-reviews](https://github.com/EmanHrustemovic/sentiment-analysis-amazon-reviews).

## Content

- Classical ML models compared with a fine-tuned DistilBERT
- Handling class imbalance (class weights, SMOTE)
- Statistical comparison of models and model explanation

## Data

Amazon Fine Food Reviews (Kaggle, 568,454 reviews). The dataset is not included; download it and adjust the path in the first cells.

## Running

Open the notebook in Jupyter or Google Colab and run the cells top to bottom. DistilBERT fine-tuning is slow on CPU; a GPU runtime is recommended.
