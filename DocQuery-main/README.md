# DocQuery – AI-Powered Document Intelligence

An intelligent document Q&A platform that allows users to upload PDF files and retrieve accurate, context-aware answers using Retrieval-Augmented Generation (RAG).

DocQuery combines **FastAPI, Google Gemini, PostgreSQL, and pgvector** to transform static documents into searchable knowledge sources, with answers supported by relevant document references.

![Python](https://img.shields.io/badge/Python-3.x-3776AB?style=for-the-badge&logo=python&logoColor=white)
![FastAPI](https://img.shields.io/badge/FastAPI-Backend-009688?style=for-the-badge&logo=fastapi&logoColor=white)
![Gemini](https://img.shields.io/badge/Gemini-AI%20Integration-4285F4?style=for-the-badge&logo=google&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-Database-4169E1?style=for-the-badge&logo=postgresql&logoColor=white)
![pgvector](https://img.shields.io/badge/pgvector-Vector%20Database-336791?style=for-the-badge)
![Docker](https://img.shields.io/badge/Docker-Containerization-2496ED?style=for-the-badge&logo=docker&logoColor=white)
![AWS](https://img.shields.io/badge/AWS-EC2-FF9900?style=for-the-badge&logo=amazonaws&logoColor=white)

---

## Contents

- [What is DocQuery?](#what-is-docquery)
- [Features](#features)
- [System Architecture](#system-architecture)
- [RAG Pipeline](#rag-pipeline)
- [Technology Choices](#technology-choices)
- [Directory Layout](#directory-layout)
- [Installation and Setup](#installation-and-setup)
- [API Endpoints](#api-endpoints)
- [Testing](#testing)
- [Cloud Deployment](#cloud-deployment)
- [Security Considerations](#security-considerations)
- [Known Limitations and Future Enhancements](#known-limitations-and-future-enhancements)
- [Developer](#developer)

---

## What is DocQuery?

Searching through lengthy PDF documents manually can be time-consuming, especially when users need answers to specific questions.

DocQuery addresses this problem by implementing a RAG-based workflow. Documents are processed into smaller text segments, converted into vector representations, and stored in a PostgreSQL database using pgvector.

When a user submits a question, the system identifies the most relevant segments and provides them to Google Gemini as context for generating an answer.

Unlike a basic chatbot, DocQuery also returns references to the original document, including the filename, page number, and chunk index, making it easier to verify the generated response.

## Features

- **PDF Processing:** Upload PDF documents directly through the web interface.
- **Text Extraction:** Extract document content page by page using PyMuPDF.
- **Intelligent Chunking:** Divide extracted content into sentence-based chunks with overlap.
- **Vector Embeddings:** Generate semantic representations using Google's Gemini embedding model.
- **Semantic Retrieval:** Find relevant document sections using pgvector and cosine distance.
- **AI-Powered Responses:** Generate context-based answers using Gemini.
- **Source References:** Display the document name, page number, and chunk index associated with retrieved content.
- **Containerized Database:** Run PostgreSQL with pgvector using Docker Compose.
- **Cloud Hosting:** Deploy the application on AWS EC2 with Nginx and systemd.

## System Architecture

### Application Architecture

```text
                 USER
                   |
                   v
            Web Interface
             HTML/CSS/JS
                   |
                   v
             FastAPI Server
                   |
          +--------+--------+
          |                 |
          v                 v
     PostgreSQL         Google Gemini
      + pgvector          API
          |                 |
          |            Embeddings
          |            LLM Responses
          |                 |
          +--------+--------+
                   |
                   v
             Final Answer
             + References
```

### Deployment Architecture

The application is hosted on an AWS EC2 Ubuntu instance.

```text
                 Internet
                    |
                    v
                AWS EC2
                    |
              +-----+-----+
              |           |
              v           v
            Nginx      systemd
              |           |
              v           v
          Frontend     Uvicorn
                          |
                          v
                     FastAPI App
                          |
                 +--------+--------+
                 |                 |
                 v                 v
             PostgreSQL       Gemini API
             + pgvector
              (Docker)
```

## RAG Pipeline

DocQuery operates through two major stages: document indexing and question processing.

### 1. Document Indexing

| Stage | Implementation |
|---|---|
| File Upload | The frontend sends the selected PDF to the FastAPI `/upload` endpoint. |
| Validation | The backend validates and temporarily stores the uploaded file. |
| Text Extraction | PyMuPDF extracts text from individual PDF pages while retaining page information. |
| Chunk Generation | Extracted text is divided into sentence-based segments of up to 1000 characters, with one sentence carried over between consecutive chunks. |
| Embedding Creation | Gemini's `gemini-embedding-2` model converts each chunk into a 3072-dimensional vector. |
| Persistence | Text, embeddings, filenames, page numbers, and chunk indices are saved in PostgreSQL using pgvector. |

### 2. Question Processing

| Stage | Implementation |
|---|---|
| Query Input | The user submits a natural-language question through the frontend. |
| Query Embedding | The same Gemini embedding model converts the question into a vector. |
| Vector Search | pgvector calculates cosine distance to identify semantically similar chunks. |
| Retrieval | The three most relevant chunks (Top-K = 3) are selected. |
| Context Preparation | Retrieved passages are combined with their document metadata. |
| Prompt Construction | A RAG prompt instructs Gemini to answer using the supplied context rather than unsupported information. |
| Response Generation | Gemini generates the final response using the retrieved passages. |
| Citation Generation | The API returns source information alongside the answer. |

### Sample Output

```text
Question:
What role is mentioned in the document?

Answer:
The role mentioned in the document is
"Ace Frontier Engineer".

Sources:
- Student Brochure_2027 Cognizant Ace Team program.pdf
- Page: 3
- Chunk: 0
```

## Technology Choices

| Component | Technology | Purpose |
|---|---|---|
| Programming Language | Python | Application logic |
| Backend Framework | FastAPI | REST API development |
| LLM | Google Gemini | Context-based answer generation |
| Embedding Model | Gemini Embedding 2 | Semantic vector generation |
| Database | PostgreSQL | Persistent data storage |
| Vector Extension | pgvector | Similarity-based retrieval |
| PDF Parser | PyMuPDF | PDF text extraction |
| Database Connector | psycopg | PostgreSQL communication |
| Frontend | HTML, CSS, JavaScript | User interface |
| Containerization | Docker | Database environment |
| Web Server | Nginx | Frontend serving and reverse proxy |
| Process Management | systemd | Backend process management |
| Cloud Platform | AWS EC2 | Application hosting |

## Directory Layout

```text
DocQuery/
│
├── app/
│   ├── api/
│   │   └── routes/
│   │       ├── health.py
│   │       ├── documents.py
│   │       └── chat.py
│   │
│   ├── db/
│   │   └── schema.sql
│   │
│   ├── models/
│   │   └── schemas.py
│   │
│   ├── rag/
│   │   ├── embeddings
│   │   ├── retrieval
│   │   ├── context
│   │   ├── prompt
│   │   └── service
│   │
│   ├── services/
│   │   ├── database
│   │   ├── document_loader
│   │   ├── chunker
│   │   ├── ingestion
│   │   └── llm
│   │
│   └── main.py
│
├── frontend/
│   └── index.html
│
├── tests/
│
├── docker-compose.yml
├── requirements.txt
└── .env
```

## Installation and Setup

### Requirements

Make sure the following tools are installed:

- Python 3.x
- Docker and Docker Compose
- Git
- Google Gemini API key

### Step 1: Get the Source Code

```bash
git clone https://github.com/Raghav-RB/DocQuery.git
cd DocQuery
```

Create a virtual environment:

```bash
python -m venv venv
```

Activate it:

```bash
# Linux / macOS
source venv/bin/activate

# Windows
venv\Scripts\activate
```

Install dependencies:

```bash
pip install -r requirements.txt
pip install python-multipart
```

### Step 2: Configure Environment Variables

Create a `.env` file in the root directory:

```env
GEMINI_API_KEY=your_gemini_api_key

DATABASE_HOST=127.0.0.1
DATABASE_PORT=5433
DATABASE_NAME=docquery
DATABASE_USER=docquery
DATABASE_PASSWORD=docquery_password
```

Keep API keys and database credentials private. Do not commit the `.env` file to GitHub.

### Step 3: Start PostgreSQL

Launch the database container:

```bash
docker compose up -d
```

Initialize the database schema:

```bash
docker compose exec -T postgres psql -U docquery -d docquery < app/db/schema.sql
```

The PostgreSQL container uses port `5432` internally and exposes port `5433` on the host machine.

### Step 4: Start the Backend

From the project root:

```bash
uvicorn app.main:app --reload
```

Backend URL: http://127.0.0.1:8000

FastAPI Swagger Documentation: http://127.0.0.1:8000/docs

### Step 5: Launch the Frontend

Open another terminal:

```bash
cd frontend
python -m http.server 5500
```

Visit http://127.0.0.1:5500 to access the application.

### Using the Application

1. Select a PDF document from your system.
2. Upload the document and wait for the processing confirmation.
3. Enter a question related to the uploaded content.
4. Submit the question to retrieve an AI-generated response.
5. Review the answer and its corresponding document references.

## API Endpoints

### Health Check

Checks whether the backend service is running.

```http
GET /health
```

### Upload PDF

Uploads and processes a document.

```http
POST /upload
Content-Type: multipart/form-data
```

Request field:

```text
file = <PDF file>
```

Example response:

```json
{
  "message": "Document uploaded and ingested successfully",
  "filename": "example.pdf"
}
```

### Ask a Question

Accepts a question and returns a context-based answer.

```http
POST /ask
Content-Type: application/json
```

Request:

```json
{
  "question": "What is this document about?"
}
```

Response:

```json
{
  "question": "What is this document about?",
  "answer": "Generated answer based on the retrieved document context.",
  "sources": [
    {
      "filename": "example.pdf",
      "page": 3,
      "chunk_index": 0
    }
  ]
}
```

## Testing

The test suite covers the primary components of the document Q&A workflow:

- PDF text extraction and page handling.
- Sentence-based text chunking.
- Embedding generation.
- Vector similarity retrieval.
- Context preparation and prompt construction.
- LLM response generation.
- API functionality for document upload and question answering.
- End-to-end browser workflow.

## Cloud Deployment

DocQuery is deployed on an Ubuntu-based AWS EC2 instance.

| Service | Responsibility |
|---|---|
| AWS EC2 | Provides the application hosting environment |
| Nginx | Serves the frontend and handles incoming web requests |
| Uvicorn | Runs the FastAPI application |
| systemd | Manages the backend service lifecycle |
| Docker | Hosts PostgreSQL with pgvector |
| Gemini API | Handles embedding generation and response generation |

**Production Demo:** http://13.232.134.110/

## Security Considerations

The current deployment is intended for demonstration and learning purposes.

- API credentials are maintained through environment variables.
- SSH access is restricted to trusted IP addresses.
- PostgreSQL is not directly exposed to the public internet.
- The current deployment uses HTTP rather than HTTPS.
- Avoid uploading confidential or sensitive documents to the public instance.

## Known Limitations and Future Enhancements

### Current Limitations

- PDF is currently the only supported document format.
- Retrieval is based on vector similarity with a fixed Top-K value of 3.
- Authentication and authorization are not implemented.
- HTTPS is not configured in the current deployment.
- Generated answers depend on extraction and retrieval quality and may still contain inaccuracies.

### Planned Enhancements

- Add authentication and user-level document access.
- Configure HTTPS and a custom domain.
- Introduce support for DOCX, TXT, and other document formats.
- Implement hybrid retrieval combining keyword and semantic search.
- Experiment with reranking to improve retrieval relevance.
- Integrate RAG evaluation and monitoring tools.
- Improve error handling, logging, and deployment scalability.

## Developer

**Anurag Gupta**

GitHub: [@AnuragGupta](https://github.com/AnuragGupta)

## License

This project is distributed under the MIT License. See the `LICENSE` file for details.
