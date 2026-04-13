# 🎬 Sentiment Analysis with Neural Networks (IMDB Reviews)

## 📌 Overview
This project builds a deep learning model to classify IMDB movie reviews as **positive** or **negative** using Natural Language Processing (NLP) techniques.  
A **Recurrent Neural Network (RNN)** with a Bidirectional LSTM architecture was implemented to analyze text data and predict sentiment.

---

## ❓ Problem Statement
Can a neural network accurately classify the sentiment of movie reviews, and how well does it generalize to unseen data?

---

## 🧠 Model Architecture
The model was designed using the following layers:

- **Embedding Layer** (100 dimensions)
- **Bidirectional LSTM** (128 units)
- **Dropout Layer** (prevents overfitting)
- **Dense Layer** (64 neurons, ReLU activation)
- **Output Layer** (Sigmoid activation for binary classification)

---

## ⚙️ Data Processing Pipeline
To prepare the text data for modeling, the following steps were performed:

- Removed unusual characters and non-ASCII text
- Converted all text to lowercase
- Removed punctuation and stopwords
- Tokenized text into sequences
- Applied padding to standardize input length (max length = 50)
- Split dataset:
  - 70% Training
  - 15% Validation
  - 15% Testing

---

## 📊 Results
- **Test Accuracy:** ~75%
- Model demonstrates solid performance in classifying sentiment on unseen data
- Early stopping and dropout were used to prevent overfitting

---

## 📈 Key Insights
- Text preprocessing significantly improves model performance
- RNNs (LSTM) are effective for sequential text data
- Overfitting must be controlled using techniques like dropout and early stopping
- Some reviews may be ambiguous (neutral sentiment), limiting model accuracy

---

## 🛠️ Tools & Technologies
- Python
- TensorFlow / Keras
- Pandas, NumPy
- Matplotlib, Seaborn

---

## Author
- GitHub: https://github.com/raghem
- LinkedIn: https://www.linkedin/in/raghemahamud