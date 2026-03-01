
# Multimodal PDF Copilot

An AI-powered Chrome extension that transforms static PDFs into interactive intelligent documents.

## Features
- Semantic PDF question answering
- Page-specific retrieval
- Image understanding (BLIP)
- Equation solving (SymPy)
- RAG architecture using FAISS

## Tech Stack
Python, FastAPI, FAISS, Sentence Transformers, BLIP, SymPy, Streamlit

## How to Run
1. pip install -r requirements.txt
2. python -m uvicorn backend.main:app --reload
3. streamlit run frontend/frontend.py
