# Data Mining & Pattern Recognition Coursework

This repository contains a series of Python-based applications and research implementations developed as part of my coursework in **Data Mining** and **Pattern Recognition**. The primary focus of these projects was the application of Machine Learning algorithms to identify complex patterns and extract knowledge from large-scale datasets.

## Key Learning Objectives
Through these implementations, I gained proficiency in:
* **Advanced Python Libraries:** Data manipulation with `pandas` and `numpy`, and visualization with `matplotlib` and `plotly`.
* **Supervised & Unsupervised Learning:** Implementing classifiers (Naive Bayes), clustering (K-Means, Hierarchical), and deep learning models.
* **Feature Engineering:** Extracting and selecting the most relevant attributes from audio, text, and image data.
* **Distance & Similarity Metrics:** Applying Euclidean, Cosine, Pearson, and Jaccard metrics to determine relationships between data points.

---

## Project Implementations

### 1. Collaborative Recommender Systems
* **What was done:** Developed a music recommendation engine using Collaborative Filtering techniques.
* **Key Learnings:** Implemented both **User-based (UCF)** and **Item-based (ICF)** filtering. Learned to handle sparse data matrices and evaluated similarity using various metrics like Jaccard for binary "buy/listen" behavior.

### 2. Document Classification (NLP)
* **What was done:** Built a text classification system to categorize documents (e.g., RSS feeds or emails).
* **Key Learnings:** Developed a **Naive Bayes Classifier** from scratch. Gained experience in NLP preprocessing, including tokenization, lowercase transformation, and frequency analysis while handling the "zero-probability" problem via weighted probabilities.

### 3. Music Clustering & Feature Selection (Spotify API)
* **What was done:** Automated playlist generation by clustering tracks based on audio features extracted via the **Spotify API**.
* **Key Learnings:** Used a **Genetic Algorithm** for feature selection to identify the most descriptive audio characteristics (timbre, pitch, loudness). Applied **Hierarchical Clustering** (Agglomerative and Divisive) to group similar tracks into playlists.

### 4. Traffic Sign Recognition (Deep Learning)
* **What was done:** Designed and trained a **Convolutional Neural Network (CNN)** to identify German traffic signs.
* **Key Learnings:** Utilized **TensorFlow and Keras** for deep learning architecture. Applied image preprocessing techniques such as contrast enhancement (`equalize_adapthist`) and data augmentation to prevent overfitting and improve model robustness in varying lighting conditions.

---

## 🛠 Tech Stack
* **Language:** Python
* **Libraries:** Scikit-learn, TensorFlow, Keras, Pandas, NumPy, Scikit-image, Spotipy (Spotify API)
* **Environment:** Jupyter Notebooks
