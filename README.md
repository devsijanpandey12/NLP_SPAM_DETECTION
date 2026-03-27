#  Email/SMS Spam Classifier

A simple **NLP-based Spam Detection Web App** built using **Streamlit**, **NLTK**, and **Machine Learning**.
It classifies messages as **Spam** or **Not Spam** in real time.

---

##  Features

* Text preprocessing (lowercase, tokenization, stopword removal, stemming)
* TF-IDF vectorization
* Trained ML model for classification
* Interactive web UI using Streamlit
* Fast prediction

---

##  How It Works

1. User inputs a message
2. Text is cleaned using NLP techniques:

   * Tokenization
   * Removing stopwords & punctuation
   * Stemming
3. Converted into numerical format using TF-IDF
4. Model predicts:

   * `1 → Spam`
   * `0 → Not Spam`

---

##  Project Structure

```
├── app.py               # Streamlit app
├── model.pkl           # Trained ML model
├── vectorizer.pkl      # TF-IDF vectorizer
├── README.md           # Project documentation
```

---

##  Installation

```bash
git clone https://github.com/your-username/spam-classifier.git
cd spam-classifier

pip install -r requirements.txt
```

---

##  Run the App

```bash
streamlit run app.py
```

---

##  Example

Input:

```
Congratulations! You have won a free ticket. Call now!
```

Output:

```
Spam
```

---

##  Tech Stack

* Python
* Streamlit
* NLTK
* Scikit-learn
* Pickle

---

##  Notes

* Make sure `model.pkl` and `vectorizer.pkl` are in the same directory as `app.py`
* NLTK resources may need to be downloaded:

```python
import nltk
nltk.download('punkt')
nltk.download('stopwords')
```

---
