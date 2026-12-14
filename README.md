# 🎬 Movie Recommender System

A content-based movie recommendation web application built with Python that suggests similar movies based on a selected title using cosine similarity and precomputed feature vectors.

---

## 🚀 Features
* **Content-Based Recommendations:** Select any movie from the catalog to get top recommended titles with matching themes, genres, cast, and keywords.
* **Fast Inference:** Uses serialized dataset (`movies.pkl`) and precomputed similarity scores (`similarity.pkl`) via Git LFS for instant lookups.
* **Interactive Web Interface:** Built with Streamlit (`app.py`) for simple movie selection and visual recommendations.

---

## 🛠️ Tech Stack
* **Language:** Python
* **Data & ML:** Pandas, NumPy, Scikit-learn (Cosine Similarity)
* **Frontend / App:** Streamlit (`app.py`)
* **Storage:** Git LFS (for large `.pkl` model artifacts)

---

## 📂 Project Structure
```text
MOVIE_RECOMMENDER/
├── .gitattributes      # Git LFS tracking rules for .pkl files
├── app.py              # Main web application script
├── movies.pkl          # Serialized movie metadata dataset
├── requirement.txt     # Python package dependencies
└── similarity.pkl      # Precomputed cosine similarity matrix
