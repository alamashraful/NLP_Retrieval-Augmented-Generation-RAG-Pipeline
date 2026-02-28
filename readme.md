# NLP Course Project

## Fine-Tuning Transformers & Building a GDPR RAG System

---

## Overview

This repository contains coursework implementations based on:

**Speech and Language Processing (3rd ed. draft)**
Dan Jurafsky & James H. Martin

The project progresses from foundational NLP tasks to building a complete Retrieval-Augmented Generation (RAG) system.

Assignments 1–5 are completed.
Assignment 6 and the Final Project are currently in progress.

---

# Project Structure

```
.
├── assignment1/
├── assignment2/
├── assignment3/
├── assignment4/
├── assignment5/
├── assignment6/        # Retriever (Vector DB + Chunking)
├── final_project/      # End-to-End RAG System
├── data/
└── README.md
```

---

# 📚 Assignments Summary

---

## Assignment 1–4

Various NLP preprocessing, modeling, and analytical tasks based on textbook chapters.

---

## Assignment 5

### Fine-Tuning DistilBERT for Sequence Classification

**Objective:**
Gain hands-on experience with Transformer architecture and the Trainer API.

### Dataset

* EURLEX dataset (via Hugging Face `lex_glue`)
* Converted from multi-label to binary classification
* Positive class: Legal code `100282`

### Model

* `DistilBERT`
* Hugging Face `transformers` library
* Trainer API

### Results

| Metric    | Score |
| --------- | ----- |
| Accuracy  | 0.918 |
| Precision | 0.927 |
| Recall    | 0.809 |
| F1 Score  | 0.864 |

### Confusion Matrix

```
[[3301,   98],
 [ 300, 1301]]
```

This assignment serves as foundational experience for the **Generator component** of the final RAG system.

---

## Assignment 6 (Ongoing)

### Document Chunking & Vector Search

**Goal:**
Implement the Retriever component of a RAG system.

### Corpus

Privacy policies from:

* Google
* Apple
* Meta (Facebook)
* Microsoft
* Amazon

### Pipeline

1. PDF text extraction
2. Token-based chunking

   * 200 tokens
   * 500 tokens
3. Embedding generation

   * Sentence-Transformers (`all-MiniLM-L6-v2`)
4. Vector database storage

   * ChromaDB
5. Similarity-based retrieval

### Experimental Focus

Compare retrieval accuracy between:

* 200-token chunk size
* 500-token chunk size

---

# Final Project (In Progress)

## Title:

**GDPR Policy Query System: A Retrieval-Augmented Generation (RAG) Approach**

### Problem

Privacy policies are legally dense and difficult for users to understand.

### Solution

Build a system where:

1. User asks a question (e.g., *“How is my location data used?”*)
2. Retriever finds the most relevant policy clause
3. LLM generates a natural-language summary

### Architecture

```
User Query
     ↓
Vector Search (Retriever)
     ↓
Top-k Relevant Chunks
     ↓
LLM (Generator)
     ↓
Natural Language Answer
```

### Experimental Evaluation

* Compare chunk sizes (200 vs 500 tokens)
* Measure:

  * Top-1 Retrieval Accuracy
  * Top-3 Retrieval Accuracy

---

# Technologies Used

* Python
* Hugging Face Transformers
* Hugging Face Datasets
* Sentence-Transformers
* ChromaDB
* PyPDF
* PyTorch
* Jupyter Notebook / Google Colab

---

# Local System Configuration

* 24GB RAM
* NVIDIA GTX 1050 GPU

---

# How to Run

## Install Dependencies

```bash
pip install transformers
pip install datasets
pip install sentence-transformers
pip install chromadb
pip install pypdf
pip install tiktoken
```

## Run Assignment 6

```bash
cd assignment6
jupyter notebook
```

Follow notebook steps:

* Extract PDFs
* Generate chunks
* Create embeddings
* Store in ChromaDB
* Run retrieval queries

---

# Current Status

| Component       | Status         |
| --------------- | -------------- |
| Assignments 1–4 | ✅ Complete     |
| Assignment 5    | ✅ Complete     |
| Assignment 6    | 🚧 In Progress |
| Final Project   | 🚧 In Progress |

---

# Research Contributions

* Transformer fine-tuning for legal text classification
* Binary reduction of multi-label legal dataset
* Empirical study of chunk-size impact on retrieval performance
* Development of end-to-end GDPR RAG system

---

# Future Work

* Integrate LLM API for generation
* Full RAG evaluation
* Human evaluation of answer quality
* Error analysis of retrieval failures
