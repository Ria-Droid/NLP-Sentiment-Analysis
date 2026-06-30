# 🧠 NLP Emotion Classification using Naïve Bayes

A Natural Language Processing (NLP) project that classifies the emotion expressed in text using a Naïve Bayes machine learning classifier. This project demonstrates the complete NLP pipeline, including text preprocessing, feature extraction, model training, and evaluation using Python.

---

# 📖 Overview

Understanding human emotions from written text is an important task in Natural Language Processing (NLP). Emotion classification enables computers to recognize the emotional intent behind messages, making it valuable for applications such as chatbots, social media monitoring, customer feedback analysis, mental health support systems, and recommendation engines.

This project implements an emotion classification model that predicts the emotion expressed in a sentence based on the words it contains. Unlike traditional sentiment analysis, which typically classifies text as positive, negative, or neutral, this project identifies specific emotion categories learned from a labelled dataset.

The project follows a complete supervised machine learning workflow. Raw text is first cleaned and preprocessed before being converted into numerical features suitable for machine learning. A Naïve Bayes classifier is then trained on labelled examples, allowing it to learn statistical relationships between words and emotions. Once trained, the model predicts the most probable emotion for previously unseen text.

The model is evaluated using separate training, validation, and testing datasets to assess its ability to generalize and accurately classify emotions.

---

# 🚀 Features

* Text preprocessing and cleaning
* Tokenization
* Feature extraction
* Emotion classification using Naïve Bayes
* Supervised machine learning
* Training, validation, and testing pipeline
* Model evaluation and performance analysis

---

# ⚙️ Technologies Used

* Python
* Jupyter Notebook
* Pandas
* NumPy
* Scikit-learn
* Natural Language Processing (NLP)

---

# 🏗️ Project Structure

```text
nlp-emotion-classification/
│
├── notebook/
│   └── Comp316FinalCode.ipynb
│
├── src/
│   └── comp316finalcode.py
│
├── data/
│   ├── training.csv
│   ├── validation.csv
│   └── test.csv
│
├── report/
│   └── Comp316_Final_Report.pdf
└── LICENSE
```

---

# 🔄 Project Workflow

The project follows the standard Natural Language Processing pipeline:

1. Load the labelled emotion dataset.
2. Clean and preprocess the text by removing unnecessary characters and formatting.
3. Tokenize the text into individual words.
4. Convert the processed text into numerical features.
5. Train a Naïve Bayes classifier using the training dataset.
6. Validate the model using a validation dataset.
7. Evaluate performance using a separate testing dataset.
8. Predict the emotion of unseen text.

---

# 🧠 How the Model Classifies Emotions

The classifier learns from thousands of labelled text examples where each sentence is associated with an emotion.

During training, the Naïve Bayes algorithm calculates the probability that specific words occur within each emotion class. For example, words such as "excited", "celebrate", or "happy" may appear more frequently in one emotion category, while words such as "cry", "lonely", or "heartbroken" may appear more frequently in another.

When a new sentence is provided, the model analyses the words it contains and calculates the probability that the sentence belongs to each possible emotion. The emotion with the highest probability is selected as the model's prediction.

Although Naïve Bayes assumes that words are statistically independent, it remains an effective and computationally efficient algorithm for many text classification tasks.

---

# 📊 Model Evaluation

The model is evaluated using separate validation and testing datasets to measure its performance on previously unseen data.

Evaluation focuses on determining how accurately the classifier predicts the correct emotion and how well it generalizes beyond the training data.

---

# 💡 Applications

Emotion classification has many real-world applications, including:

* Customer feedback analysis
* Social media monitoring
* Chatbots and virtual assistants
* Mental health support systems
* Opinion mining
* Email and message categorization
* Human-computer interaction

---

# 🛠️ Skills Demonstrated

* Natural Language Processing (NLP)
* Machine Learning
* Text Classification
* Emotion Classification
* Data Preprocessing
* Feature Engineering
* Python Programming
* Data Analysis
* Model Evaluation
* Supervised Learning
* Probability-Based Classification

---

# 📄 Report

A detailed report explaining the methodology, implementation, experimental setup, and evaluation is included in the `report` directory.

---

# 👩‍💻 My Contribution

This project was completed as part of a university Natural Language Processing module.

My contributions included:

* Designing and implementing the NLP pipeline
* Cleaning and preprocessing textual data
* Implementing the Naïve Bayes emotion classifier
* Training and evaluating the model
* Analysing classification performance
* Documenting the methodology and results

---

# 🔮 Future Improvements

Potential enhancements include:

* TF-IDF feature extraction
* Word embeddings (Word2Vec or GloVe)
* Deep learning models (LSTM, GRU)
* Transformer-based models such as BERT
* Hyperparameter optimisation
* Interactive web application using Flask or Streamlit

---

# 📜 License

This repository is intended for educational and portfolio purposes.
