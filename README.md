# Compliance QA Pipeline using Azure OpenAI & Azure AI Search

A Retrieval-Augmented Generation (RAG) application that answers questions from enterprise documents using **Azure OpenAI** and **Azure AI Search**. The system indexes documents into Azure AI Search, retrieves relevant context based on user queries, and generates accurate, context-aware responses using Azure OpenAI models.

## Features

* 🔍 Semantic document search using Azure AI Search
* 🤖 AI-powered question answering with Azure OpenAI
* 📄 Automatic document indexing
* 🧠 Embedding generation for efficient retrieval
* ⚡ Fast and scalable Retrieval-Augmented Generation (RAG) pipeline
* ☁️ Azure Functions integration for deployment
* 🔐 Environment variable-based configuration

---

## Project Structure

```text
project/
│── azure_functions/          # Azure Function App
│── backend/
│   ├── data/                 # Documents to be indexed
│   └── scripts/
│       └── index_documents.py
│── .env                      # Azure credentials (not committed)
│── .gitignore
│── main.py                   # Application entry point
│── pyproject.toml
│── uv.lock
│── Dockerfile
│── README.md
```

---

## Tech Stack

* Python 3.12+
* Azure OpenAI
* Azure AI Search
* Azure Functions
* Docker
* uv (Python package manager)

---

## Installation

### 1. Clone the repository

```bash
git clone https://github.com/SushantOjha03/complianceqapipeline.git
cd complianceqapipeline
```

### 2. Create a virtual environment

Windows

```bash
python -m venv .venv
.venv\Scripts\activate
```

Linux / macOS

```bash
python3 -m venv .venv
source .venv/bin/activate
```

---

### 3. Install dependencies

Using **uv** (recommended)

```bash
uv sync
```

or with pip

```bash
pip install -e .
```

---

## Environment Variables

Create a `.env` file in the project root and configure the following variables:

```env
AZURE_OPENAI_ENDPOINT=
AZURE_OPENAI_API_KEY=
AZURE_OPENAI_API_VERSION=

AZURE_OPENAI_EMBEDDING_DEPLOYMENT=

AZURE_SEARCH_ENDPOINT=
AZURE_SEARCH_API_KEY=
AZURE_SEARCH_INDEX_NAME=
```

---

## Index Documents

To upload documents into Azure AI Search, run:

```bash
python backend/scripts/index_documents.py
```

---

## Run the Application

```bash
python main.py
```

---

## Docker

Build the Docker image:

```bash
docker build -t compliance-qna .
```

Run the container:

```bash
docker run -p 8000:8000 compliance-qna
```

---

## Future Improvements

* Support multiple document formats (PDF, DOCX, TXT)
* Conversation memory
* Authentication & user management
* Streaming responses
* Multi-document comparison
* Citation and source highlighting

---

## Repository

```text
https://github.com/SushantOjha03/complianceqapipeline
```

---

## Author

**Sushant Ojha**

* GitHub: https://github.com/SushantOjha03
* B.Tech Mechanical Engineering, NIT Rourkela

---

## License

This project is intended for educational and learning purposes.
