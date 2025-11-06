📘 Chat with PDF (RAG-based Application using Gemini + FAISS)
🚀 Overview

Chat with PDF is an intelligent Retrieval-Augmented Generation (RAG) system that allows users to interact with any PDF file using natural language.
It leverages Google’s Gemini model for understanding and generating answers, and FAISS (Facebook AI Similarity Search) for vector-based semantic search across document embeddings.

Simply upload your PDF, ask any question, and get context-aware responses directly sourced from the document.

🧠 Tech Stack

LLM: Gemini API (Google Generative AI)

Vector Database: FAISS

Embeddings: Gemini / Sentence Transformers

Backend: Python (FastAPI / Flask)

Frontend: Streamlit

PDF Parsing: PyMuPDF / pdfplumber

Data Handling: Pandas, NumPy

⚙️ Features

📄 Upload and parse multiple PDF files

🧩 Chunk text intelligently for embedding

🔍 Store and retrieve document embeddings using FAISS

💬 Ask natural language questions about the document

🧠 Retrieve accurate, source-backed answers from context (RAG)

🌐 Interactive chat interface built with Streamlit

🏗️ System Architecture
                ┌──────────────────┐
                │     User UI      │  ← Streamlit Chat Interface
                └────────┬─────────┘
                         │
                         ▼
                ┌──────────────────┐
                │  Query Processor │
                └────────┬─────────┘
                         │
     ┌───────────────────┴───────────────────┐
     │                                       │
     ▼                                       ▼
┌───────────────┐                    ┌────────────────┐
│  FAISS Vector │ ← Embedding Index → │ Gemini Model   │
│   Database    │                    │  (LLM via API) │
└───────────────┘                    └────────────────┘
     │
     ▼
     
┌───────────────────────┐
│  PDF Text + Metadata  │
└───────────────────────┘
🧩 How It Works

PDF Upload: User uploads a PDF file.

Text Extraction: PDF text is extracted and split into chunks.

Embeddings Creation: Each chunk is converted into embeddings using Gemini or Sentence Transformers.

Vector Storage: The embeddings are stored in FAISS for efficient similarity search.

Query Handling: User enters a question → The system finds the most relevant chunks from FAISS.

RAG Response: The retrieved context is passed to Gemini for a final, grounded response.
