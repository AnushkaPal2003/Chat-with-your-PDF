# 📄 Chat with PDF — RAG Application

An end-to-end **Retrieval-Augmented Generation (RAG)** application that enables users to interact with PDF documents using natural language queries. The system retrieves contextually relevant information from PDFs and generates accurate, grounded responses using an LLM.

---

## 🚀 Project Overview

This project solves the problem of extracting useful insights from large PDF documents by combining **semantic search + LLM generation**.

**Pipeline:**
PDF → Load → Chunk → Embeddings → Vector Store (ChromaDB) → Retrieval → LLM → Answer

---

## 🛠 Tech Stack

* **Document Loader** — LangChain (PyPDFLoader)
* **Text Splitting** — RecursiveCharacterTextSplitter
* **Embeddings** — SentenceTransformers (`all-MiniLM-L6-v2`)
* **Vector Database** — ChromaDB (Persistent Storage)
* **LLM** — LLaMA 3.1 (8B) via Groq API
* **Framework** — LangChain
* **Language** — Python

---

## ⚙️ Setup & Installation

```bash
git clone https://github.com/yourusername/chat-with-pdf.git
cd chat-with-pdf

python -m venv venv
venv\Scripts\activate

pip install -r requirements.txt
```

Create a `.env` file:

```
GROQ_API_KEY=your_api_key_here
```

Add PDF files to:

```
Data/pdf/
```

Run:

```
rag.ipynb
```

---

## 💬 Example Usage

```python
response("What is transfer learning?")
response("Explain feature extraction")
response("What is TensorFlow?")
```

---

## ✨ Key Features

* 📚 Supports multiple PDF documents
* 🔍 Semantic search using vector embeddings
* ⚡ Fast retrieval with ChromaDB
* 🤖 Context-aware responses using LLM
* 💾 Persistent vector storage


---

## 👩‍💻 Author

**Anushka Pal**
