# book-recommendation-a# Book Recommendation Engine API

A real-time collaborative filtering recommendation system powered by **K-Nearest Neighbors (KNN)** with cosine similarity, optimized with SciPy sparse matrices and served via a **FastAPI** REST interface.

## Overview
Recommendation systems often suffer from high memory overhead when processing large, sparse user-item rating matrices. This project solves that bottleneck by transforming raw rating tables into Compressed Sparse Row (`CSR`) formats and serving low-latency book suggestions through an interactive REST API.

### Key Highlights
* **Collaborative Filtering Engine:** Implemented an item-based **K-Nearest Neighbors (KNN)** model utilizing **Cosine Similarity** to compute taste alignment across user reading histories.
* **Memory & Speed Optimization:** Converted dense user-item pivot tables into `scipy.sparse.csr_matrix` structures, drastically reducing RAM footprint and accelerating nearest-neighbor queries.
* **Production-Ready REST API:** Built responsive endpoints with **FastAPI** and **Pydantic** validation, complete with automatic OpenAPI/Swagger documentation.

## Tech Stack
* **Language:** Python 3.10+
* **API Framework:** FastAPI, Uvicorn, Pydantic
* **ML & Scientific Computing:** Scikit-Learn, SciPy (Sparse), Pandas, NumPy

## Project Structure

book-recommendation-api-knn/
├── app.py                  
├── Requirements      
└── README.md