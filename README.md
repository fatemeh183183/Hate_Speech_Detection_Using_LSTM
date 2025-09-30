Hate Speech Detection using LSTM

This project implements a Deep Learning model with LSTM (Long Short-Term Memory) networks for detecting hate speech, offensive language, and neutral tweets.
The dataset is preprocessed, tokenized, and balanced before being fed into the LSTM-based classification model.
⚙️ Steps in the Notebook
1. Data Preprocessing

Load dataset (labeled_data.csv) containing tweets labeled as:

0 → Hate Speech

1 → Offensive Language

2 → Neither

Drop unnecessary columns

Clean text: remove symbols, numbers, and special characters

Lemmatization using spaCy

Stopword removal

2. Text Representation

Convert tweets into one-hot encoded vectors

Define vocabulary size and sequence padding

Prepare data for LSTM input

3. Handling Class Imbalance

Applied SMOTE (Synthetic Minority Over-sampling Technique) to balance classes

4. Model Architecture

Implemented using Keras Sequential API:

Embedding Layer → converts words into dense vectors
5. Training & Evaluation

Train-test split (80–20)

Optimized with categorical crossentropy loss and Adam optimizer

Evaluation metrics: Accuracy, Classification Report, Confusion Matrix
📊 Results

The model classifies tweets into hate speech, offensive, or neutral.

Performance measured using precision, recall, F1-score, and accuracy.

LSTM Layers → stacked for sequential learning

Dense Output Layer with softmax activation (3 classes)
