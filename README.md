# TWCS Hybrid Embedding Project (Word2Vec • FastText • GloVe) with Multi-Channel TextCNN

This project implements **three embedding techniques**—**Word2Vec**, **FastText**, and **GloVe (100d)**—and a **Hybrid Multi-Channel TextCNN** model to classify customer support tweets as:

- **Inbound** (customer tweet)
- **Outbound** (brand/support reply)

It also includes **comparative plots** and a **Gradio UI** for real-time predictions.

---

## Project Title
**Hybrid Text Embedding Framework for Customer Support Tweet Classification**

---

## Dataset
**Customer Support on Twitter (TWCS)**

- TWCS CSV path:
  ```text
  /kaggle/input/customer-support-on-twitter/twcs/twcs.csv
GloVe path:

text
Copy code
/kaggle/input/glove6b100dtxt/glove.6B.100d.txt
Columns used:

text → tweet content

inbound → label (True/False)

Objective
Predict whether a tweet is:

Inbound (Customer Query)

Outbound (Brand Reply)

using:

Word2Vec embeddings

FastText embeddings

GloVe embeddings

Hybrid (multi-channel fusion of Word2Vec + FastText + GloVe)

Methodology
1) Data Preprocessing
Lowercasing

URL removal

Mention removal

Noise removal (punctuation/symbols)

Tokenization

Padding/truncation to a fixed length

2) Embeddings Implemented
Word2Vec (100d) trained on a sampled portion of TWCS

FastText (100d) trained on a sampled portion of TWCS

GloVe 6B (100d) loaded from pretrained vectors

3) Model Architecture
TextCNN for single embedding variants

Hybrid Multi-Channel TextCNN for combined embeddings:

Channel 1: Word2Vec embedding matrix

Channel 2: FastText embedding matrix

Channel 3: GloVe embedding matrix

Feature fusion via concatenation + dense layers

4) Model Variants
Word2Vec_TextCNN

FastText_TextCNN

GloVe_TextCNN

Hybrid_MultiChannel_TextCNN

Visualizations
The notebook generates multiple plots, including:

Composite PCA (Word2Vec vs FastText vs GloVe)

Composite t-SNE

ROC curves comparison across models

Confusion matrix of the best-performing model

Training/validation loss curves

Evaluation Metrics
Accuracy

Precision / Recall / F1-score

ROC-AUC

Confusion Matrix

Gradio UI (Frontend)
What to Input
Tweet Text (any customer support tweet)

Model Selection (dropdown):

Word2Vec_TextCNN

FastText_TextCNN

GloVe_TextCNN

Hybrid_MultiChannel_TextCNN

What You Get as Output
Prediction: Inbound vs Outbound

Inbound Probability: confidence score between 0 and 1

Example Input

text
Copy code
@AppleSupport I was charged twice for my subscription. Please assist.
Example Output

text
Copy code
Prediction: Inbound (Customer Tweet)
Inbound Probability: 0.92
Installation
bash
Copy code
pip install gensim tensorflow scikit-learn gradio pyarrow pandas numpy matplotlib
How to Run
Open the notebook in Kaggle (recommended) or locally

Ensure TWCS dataset is available

Ensure GloVe 6B 100d file is available

Run notebook cells in order

Launch the Gradio UI from the final cell

Outputs
Generated during execution:

Saved Word2Vec model: word2vec_100d.model

Saved FastText model: fasttext_100d.model

Converted GloVe file: glove.word2vec.txt

Best neural model: best_model.keras

Composite plots (displayed inside the notebook)

Live Gradio UI for predictions

Acknowledgment
Completed under the mentorship of Dr. Tanzila, with continuous guidance from our senior Imran Ashraf.

License
This repository is intended for educational and academic purposes.
Dataset usage follows Kaggle dataset terms and policies.
