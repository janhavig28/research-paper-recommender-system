# Research Paper Recommender

A recommendation system that suggests relevant research papers based on a text query. Built using a hybrid approach combining keyword matching and semantic search.

## What it does

Given a query like "deep learning for image classification", the system searches through a corpus of ~127K ArXiv CS papers and returns the most relevant ones, ranked by similarity.

## How it works

The system combines two approaches:

1. **TF-IDF (keyword matching)** — finds papers that share important words with the query. Good for catching specific terms, dataset names, or acronyms.
2. **Sentence embeddings (semantic search)** — uses the `all-MiniLM-L6-v2` model to understand the meaning of the query, not just the words. Good for catching conceptually related papers even when the wording is different.

The final ranking is a weighted combination of both scores. FAISS is used to make the embedding search fast even across thousands of papers.

## Dataset

ArXiv CS Papers dataset (~200K papers, filtered to papers from 2019 onwards), covering a wide range of computer science subfields.

## Tech stack

- Python
- scikit-learn (TF-IDF)
- sentence-transformers (embeddings)
- FAISS (similarity search)
- pandas, numpy

## Status

The core recommendation pipeline (TF-IDF + embeddings + FAISS) is complete and working. 

**Planned:** A simple Streamlit interface for interactive querying — not yet built.

## Example

```
Query: "convolutional neural networks for defect detection in manufacturing"

1. Deep Learning based Defect classification and detection in SEM images: A Mask R-CNN approach
2. Auto-Classifier: A Robust Defect Detector Based on an AutoML Head
3. A Lightweight Reconstruction Network for Surface Defect Inspection
...
```
