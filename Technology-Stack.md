NSU RAG uses a Python API and a browser interface. PostgreSQL stores application records, while Qdrant indexes course materials for search. The application computes embeddings locally and sends the question and selected excerpts to an external language model for answer generation.

## Application and storage

| Component | Technology | Role |
|---|---|---|
| Web interface | HTML, CSS, JavaScript, Fetch API | Course navigation, document management, chat and source previews |
| DOCX preview | Mammoth.js, DOMPurify | Convert Word content to HTML and sanitize it for display |
| REST API | Python, FastAPI, Pydantic, Uvicorn | Validate requests and serve application endpoints |
| Authentication | Argon2, session tokens, aiosmtplib | Hash passwords, authenticate requests and send verification emails |
| Relational database | PostgreSQL 16, SQLAlchemy, Psycopg, Alembic | Store users, spaces, memberships and document records, and manage schema migrations |
| Search index | Qdrant, qdrant-client | Store dense and sparse vectors with chunk text, identifiers and source metadata |
| Local infrastructure | Docker Compose | Run PostgreSQL and Qdrant with persistent volumes |

## Document processing

The RAG ingestion layer accepts the following formats. Web uploads also depend on API validation and the file types enabled in the interface.

| Format | Parser | Source references |
|---|---|---|
| PDF | PyMuPDF | Page numbers and text offsets |
| DOCX | python-docx | Paragraph and table text offsets |
| TXT, Markdown | Python text decoding | Character offsets in decoded text |
| PPTX | python-pptx | Slide numbers and text offsets |
| HTML, HTM | lxml | Offsets in extracted text |
| CSV | Python csv module | Logical record numbers and text offsets |
| XLSX | openpyxl | Worksheet names, row ranges and text offsets |

See [[Document Processing]] for extraction rules, limits and examples.

## Retrieval and answer generation

| Stage | Technology | Role |
|---|---|---|
| Local embeddings | Qwen/Qwen3-Embedding-4B, Sentence Transformers, Transformers, PyTorch | Encode questions and document chunks as 2,560-dimensional vectors |
| Hybrid retrieval | Qdrant cosine search and BM25-style sparse search | Find passages by meaning and by exact terms within the authorized space |
| Rank fusion | Reciprocal Rank Fusion (RRF) | Combine the two ranked lists into the default result order |
| Optional reranking | Sentence Transformers CrossEncoder, cross-encoder/mmarco-mMiniLMv2-L12-H384-v1 | Rescore candidate passages against the question on CPU when enabled |
| Answer generation | DeepSeek V4.1 Flash via OpenRouter, HTTPX | Generate an answer from retrieved excerpts or report insufficient evidence |

The embedding backend selects CUDA, Apple MPS or CPU in that order. It loads the original model weights using FP16 on accelerators and FP32 on CPU. The OpenRouter model ID is `deepseek/deepseek-v4.1-flash`.

The application supplies the authorized `space_id` for retrieval. The answer service checks citations against the retrieved excerpts and takes document names and locations from stored metadata. See [[RAG Pipeline]] and [[Qdrant & Vector Search]].

## Testing and dependencies

GitHub Actions runs pytest and Ruff with Python 3.12 for RAG checks and Python 3.13 for backend checks. Offline RAG tests use in-memory Qdrant and test doubles for embeddings and answer generation.

| Repository file | Purpose |
|---|---|
| `requirements.txt` | Backend dependencies |
| `requirements-rag.txt` | Document parsers, search client and offline test dependencies |
| `requirements-embeddings.txt` | Local model inference dependencies |
| `compose.yml` | Database services and volumes |

See [[Testing & Evaluation]] for quality checks and [[Deployment]] for environment configuration.
