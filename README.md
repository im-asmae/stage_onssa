# ONSSA Agricultural Intelligence Assistant

**An AI-powered assistant for querying Morocco's agricultural reference documentation using Retrieval-Augmented Generation (RAG).**

The ONSSA Agricultural Intelligence Assistant is a web-based application designed to make agricultural information easier to access through natural language questions.

The project uses the agricultural reference document published by Morocco's National Office for Food Safety (ONSSA) as its knowledge source. By combining document processing, semantic search, vector embeddings, and Large Language Models (LLMs), the assistant retrieves relevant information and generates context-aware answers.

---

## Project Overview

Agricultural reference documents contain extensive technical information that can be time-consuming to search manually.

This project explores how Generative AI and Retrieval-Augmented Generation can simplify access to this information.

Users can ask questions about agricultural crops and associated pests. The system retrieves relevant information from the indexed ONSSA reference document and uses the retrieved context to generate an answer.

### Key Features

- Natural language question answering.
- Agricultural information retrieval from the ONSSA reference.
- Crop and information-section detection.
- Semantic search using vector embeddings.
- Metadata-based filtering and relevance reranking.
- Context-aware response generation using an LLM.
- Web interface for interacting with the assistant.

---

## System Architecture

The system is organized into two main phases.

### Phase 1 — Document Preparation and Indexing

The ONSSA PDF reference document is processed and transformed into searchable vector representations.

1. **PDF Extraction:** Text extraction and document processing using PyMuPDF.
2. **Document Structuring:** Organizing the extracted content into chunks enriched with metadata such as crop, family, and section.
3. **Embedding Generation:** Creating vector representations using the BGE-M3 embedding model.
4. **Vector Indexing:** Storing document vectors and associated metadata in ChromaDB.

### Phase 2 — User Query Processing

Each user question follows a retrieval and generation pipeline.

1. **Web Interface:** Users submit natural language questions through a Flask application.
2. **Retrieval and Reranking:** The system performs semantic retrieval, metadata filtering, and relevance reranking.
3. **Response Generation:** Qwen 2.5 7B generates an answer using the retrieved context through Ollama.
4. **Response Display:** The generated answer is returned and displayed in the web interface.

![ONSSA Assistant System Architecture](docs/images/architecture.webp)

---

## Application Screenshots

### 1. Web Interface

The application provides a simple interface where users can submit questions about agricultural information.

![ONSSA Assistant Web Interface](docs/images/interface.webp)

### 2. Example of a Generated Response

Example question: _"Quels ravageurs sont associés au blé ?"_

The assistant identifies the crop and the relevant information section, then presents the retrieved agricultural information in a structured response.

![Example of an ONSSA Assistant Response](docs/images/example-answer.webp)

---

## Technology Stack

| Category             | Technologies        |
| -------------------- | ------------------- |
| Programming Language | Python              |
| Web Framework        | Flask               |
| RAG Architecture     | Custom RAG Pipeline |
| Embedding Model      | BGE-M3              |
| Vector Database      | ChromaDB            |
| Large Language Model | Qwen 2.5 7B         |
| LLM Runtime          | Ollama              |
| PDF Processing       | PyMuPDF             |
| Frontend             | HTML, CSS           |

---

## Project Structure

```text
stage_onssa/
│
├── code/
│   ├── app.py
│   │
│   ├── parser/
│   │   ├── extractor.py
│   │   ├── classifier.py
│   │   ├── parser.py
│   │   ├── chunk_builder.py
│   │   ├── chunk_exporter.py
│   │   └── tests/
│   │
│   ├── rag/
│   │   ├── embedder.py
│   │   ├── retriever.py
│   │   ├── vector_store.py
│   │   ├── context_builder.py
│   │   ├── llm.py
│   │   ├── pipeline.py
│   │   └── tests/
│   │
│   ├── chroma_db/
│   ├── templates/
│   └── static/
│
├── data/
│   └── referentiel_onssa.pdf
│
├── docs/
│   └── images/
│       ├── architecture.webp
│       ├── interface.webp
│       └── example-answer.webp
│
├── requirements.txt
└── README.md
```

---

## Getting Started

### Prerequisites

- Python environment.
- Ollama installed and running.
- Qwen 2.5 7B model available through Ollama.
- Project dependencies installed.
- Existing ChromaDB index.

### 1. Clone the Repository

```bash
git clone https://github.com/im-asmae/stage_onssa.git
cd stage_onssa
```

### 2. Create a Virtual Environment

```bash
python -m venv venv
```

Activate it on Windows:

```powershell
venv\Scripts\activate
```

Or on Linux/macOS:

```bash
source venv/bin/activate
```

### 3. Install Dependencies

```bash
pip install -r requirements.txt
```

### 4. Configure Ollama

Install Ollama, then download the required model:

```bash
ollama pull qwen2.5:7b
```

Make sure Ollama is running before launching the application.

### 5. Run the Application

From the repository root:

```bash
cd code
python app.py
```

Open the local URL displayed by Flask in your browser.

> **Data note:** The ONSSA source PDF is not included in the public repository. The application uses the existing ChromaDB index stored in `code/chroma_db/`. The source PDF is required if the document-processing and indexing pipeline needs to be run again.

---

## Evaluation Results

The prototype was evaluated using 15 functional test scenarios.

| Metric                      |        Result |
| --------------------------- | ------------: |
| Strict test success rate    |        86.67% |
| Average keyword coverage    |        90.38% |
| Cross-culture contamination |             0 |
| Average response time       | 90.46 seconds |

These figures reflect the evaluation results obtained in the tested local environment. They are indicative of the prototype's behavior and are not production-level performance guarantees.

---

## Project Context

Developed as part of an internship within the Information Systems Department (DSI), this project explores the application of Generative AI to agricultural information retrieval in Morocco.

**Main areas of interest:**

- Generative Artificial Intelligence
- Large Language Models (LLMs)
- Retrieval-Augmented Generation (RAG)
- Semantic Search
- Vector Databases
- Agricultural Knowledge Retrieval

---

## Author

**Asmae IMELLAL**

AI Engineering Student — ENIAD

Interested in Generative AI, LLMs, RAG Systems, AI Agents, and Data Science.

- [GitHub](https://github.com/im-asmae)
- [LinkedIn](https://linkedin.com/in/asmae-imellal)

---

_An academic internship project exploring AI-assisted access to agricultural knowledge in Morocco._
