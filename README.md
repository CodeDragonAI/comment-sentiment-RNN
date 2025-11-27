# Twitter Entity Sentiment Analysis with LSTM

# Project Overview
This project implements a deep learning model using **TensorFlow/Keras** to perform sentiment analysis on the [Twitter Entity Sentiment Analysis dataset](https://www.kaggle.com/datasets/jp797498e/twitter-entity-sentiment-analysis).  
The model classifies tweets into sentiment categories (Positive, Negative, Neutral, Irrelevant) using an **LSTM neural network**.

---

# Requirements
Install dependencies via `requirements.txt`:

```txt
tensorflow
matplotlib
opendatasets
scikit-learn
pandas
numpy


# PROJECT WORKFLOW SUMMARY

- Dataset Acquisition
- Downloaded Kaggle dataset using opendatasets
- Loaded into Pandas DataFrame for inspection
- Data Cleaning & Preprocessing
- Dropped unnecessary columns and handled missing values
- Applied text cleaning (lowercasing, removing URLs, punctuation, emojis)
- Tokenized text and padded sequences
- Encoded labels with LabelEncoder and converted to one‑hot vectors
- Model Building
- Defined an LSTM‑based Sequential model with embedding, dense, and dropout layers
- Compiled with categorical crossentropy loss and Adam optimizer
- Training & Evaluation
- Trained for 10 epochs
- Visualized training loss and accuracy using Matplotlib
- Evaluated model on test set
- Prediction
- Tested model on custom input text
- Displayed predicted sentiment, confidence score, and probability distribution across all classes this add read me fil
