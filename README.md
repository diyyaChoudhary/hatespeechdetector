# Hate Speech Classification Engine

A Python implementation of an automated natural language processing (NLP) pipeline designed to classify text datasets into specific toxic and non-toxic risk tiers.

---

## System Workflow

The architecture processes unstructured text sequences through a standardized ingestion and machine learning pipeline:

```mermaid
graph TD
    A[Raw Text Input] --> B[Regex & Stopword Filtering]
    B --> C[TF-IDF Vectorization]
    C --> D[Supervised ML Classifier]
    D --> E[Prediction Output]
    E --> F[Hate Speech]
    E --> G[Offensive Language]
    E --> H[Clean Text]
