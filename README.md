# 📚 DocCluster AI

**Drop in a pile of PDFs and DocCluster groups them by meaning, without any labels.**

DocCluster reads your PDFs, turns each one into a semantic embedding, picks the best number of topics automatically, and clusters the documents with K-Means. You get an interactive map of your documents, auto-generated keywords for each topic, and flags for documents that don't fit anywhere.

![Python](https://img.shields.io/badge/Python-3.10+-3776AB?logo=python&logoColor=white)
![Sentence Transformers](https://img.shields.io/badge/Sentence--Transformers-all--MiniLM--L6--v2-yellow)
![scikit-learn](https://img.shields.io/badge/scikit--learn-K--Means-F7931E?logo=scikitlearn&logoColor=white)
![Streamlit](https://img.shields.io/badge/Streamlit-app-FF4B4B?logo=streamlit&logoColor=white)

---

## ✨ What it does

1. **Ingest:** upload any number of PDFs. Text is extracted page by page with `pdfplumber`.
2. **Clean:** lowercasing, noise removal, stop-word removal and lemmatisation (NLTK).
3. **Embed:** each document becomes a 384-dimensional vector from `all-MiniLM-L6-v2`.
4. **Pick k automatically:** K-Means runs for every k from 2 to 10 (or up to one less than the number of documents) and the **silhouette score** recommends the best one. You can override it with a slider.
5. **Cluster and explain:** K-Means groups the documents, then each cluster is labelled with keywords.
6. **Visualise:** a 2-D PCA map with documents coloured by topic, ★ centroids and ✖ outliers, plus size charts and summary statistics.

## 🧠 Design decisions worth noting

**Long documents don't get cut off.** Transformer models only read a limited number of tokens, so a long PDF would normally be truncated. DocCluster splits each document into **400-word chunks with a 50-word overlap**, embeds every chunk, and combines them with a **weighted average** that gives extra weight to the introduction (2×) and conclusion (1.5×), where documents usually state their main point. Vectors are then L2-normalised so distances reflect cosine similarity.

**Cluster keywords mean something.** Instead of just listing the most frequent TF-IDF terms, DocCluster:
1. takes the top 30 TF-IDF candidate terms (unigrams and bigrams) for each cluster, then
2. **re-ranks them by cosine similarity to the cluster centroid** in embedding space,

so each topic's keywords describe what the cluster is *about*, not just what's common in it.

**Outlier detection.** A document is flagged when its distance to its cluster centre is more than **mean + 2σ**. These are often documents that belong to no topic, or that were mis-extracted.

## 🗂️ Project structure

```
doccluster-ai/
├── app.py             # Streamlit UI: the step-by-step pipeline
├── processor.py       # PDF text extraction, cleaning, lemmatisation
├── clustering.py      # Chunked embeddings, best-k search, K-Means, outliers, keywords
├── visualization.py   # Plotly silhouette chart + 2-D cluster map
└── requirements.txt
```

## 🚀 Run it locally

```bash
git clone https://github.com/mahnoorauf/doccluster-ai.git
cd doccluster-ai
pip install -r requirements.txt
streamlit run app.py
```

Then upload at least 3 PDFs. The embedding model (about 90 MB) downloads automatically on first run.

## 🛠️ Tech stack

Python · Sentence Transformers (`all-MiniLM-L6-v2`) · scikit-learn (K-Means, silhouette, PCA, TF-IDF) · NLTK · pdfplumber · Plotly · Streamlit

---

Built by **[Mahnoor Rauf](https://mahnoor-rauf.vercel.app)** as a Data Mining project at FAST-NUCES Lahore.
