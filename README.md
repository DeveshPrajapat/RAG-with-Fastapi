# RAG with FastAPI

A simple Retrieval-Augmented Generation (RAG) application built using **FastAPI, LangChain, HuggingFace Embeddings, and Google Gemini**.

This project allows users to ask questions about PDF documents and receive AI-generated answers based on the relevant context retrieved from the document.

## Features

- PDF document loading using PyPDFLoader.
- Text splitting using RecursiveCharacterTextSplitter.
- Text embeddings using HuggingFace.
- In-memory vector storage.
- Semantic search using a Retriever.
- Context-based answers using Google Gemini.
- REST API development using FastAPI.
- Request and response validation using Pydantic.
- Interactive API documentation using Swagger UI.

## Tech Stack

| Technology | Purpose |
|---|---|
| Python | Programming language |
| FastAPI | Backend API |
| LangChain | RAG pipeline |
| PyPDF | PDF processing |
| HuggingFace | Text embeddings |
| InMemoryVectorStore | Vector storage |
| Google Gemini | LLM |
| Pydantic | Data validation |
| Uvicorn | ASGI server |

## Project Structure

```text
RAG-with-Fastapi/
│
├── data/
│   └── sample.pdf
│
├── main.py
├── requirements.txt
├── .gitignore
└── README.md
```

## Installation and Setup

### 1. Clone the repository

```bash
git clone https://github.com/DeveshPrajapat/RAG-with-Fastapi.git
```

### 2. Navigate to project directory

```bash
cd RAG-with-Fastapi
```

### 3. Create virtual environment

```bash
python -m venv project
```

### 4. Activate virtual environment

**Windows PowerShell:**

```powershell
.\project\Scripts\Activate.ps1
```

### 5. Install dependencies

```bash
pip install -r requirements.txt
```

### 6. Configure environment variables

Create a `.env` file in the root directory:

```env
GOOGLE_API_KEY=your_google_api_key
```

Never upload your `.env` file to GitHub.

### 7. Run the application

```bash
uvicorn main:app --reload
```

## API Documentation

After starting the server, open:

**Swagger UI:**

http://127.0.0.1:8000/docs

**API Endpoint:**

```text
POST /ask
```

### Sample Request

```json
{
  "question": "What is this document about?"
}
```

### Sample Response

```json
{
  "status": "success",
  "result": "Answer generated from the PDF context."
}
```

## RAG Architecture

```text
PDF Document
     |
     v
PyPDFLoader
     |
     v
Text Splitting
     |
     v
HuggingFace Embeddings
     |
     v
InMemoryVectorStore
     |
     v
Retriever
     |
     v
Relevant Context
     |
     v
Prompt Template
     |
     v
Google Gemini
     |
     v
StrOutputParser
     |
     v
FastAPI Response
```

## Author

**Devesh Prajapat**

GitHub: https://github.com/DeveshPrajapat

---

⭐ If you find this project useful, consider giving it a star!
