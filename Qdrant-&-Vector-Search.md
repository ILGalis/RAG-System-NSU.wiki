## Collection contract

Collection: `rag_chunks_v1`. Named vector `dense`: 2560 dimensions, Cosine,
for `Qwen/Qwen3-Embedding-4B`. Named sparse vector `lexical`:
Qdrant IDF modifier. Tests may explicitly select smaller dense dimensions.
`ensure_collection()` creates missing collections and rejects incompatible dense
size/distance or missing/incompatible sparse configuration without deleting data.
It does not identify embedding model changes of equal dimension: use a new
collection and reindex when changing either encoder, tokenizer, or configuration.

Payload fields:

| Field | Type | Meaning |
| --- | --- | --- |
| schema_version | integer | Payload contract version, currently 1 |
| space_id | non-empty string | Mandatory retrieval scope |
| document_id | non-empty string | Backend document reference |
| text | string | Original chunk text |
| source_name | string | Original source filename/reference |
| chunk_index | non-negative integer | Stable ordinal within a document |
| page_numbers | integer array | Parser page references |
| start_char, end_char | integers | Half-open offsets in parsed document text |
| metadata | object | Original DocumentChunk metadata, nested to protect scope |

Point ID is UUID5 of a JSON tuple `(space_id, document_id, chunk_index)`.
Retrying an upsert overwrites the same point, including both vectors and payload.
Documents in different spaces and documents sharing a chunk index stay distinct.
The complete submitted batch is validated before its single upsert call, using
`wait=True`. This is not a transaction across ingestion requests. Caller should
submit bounded batches appropriate to available memory.

Upsert is incremental: reingesting a shorter document does **not** delete old
higher-index chunks. Document replacement/deletion lifecycle is not implemented.
Use fresh document/version identifiers until a scoped replacement workflow exists.

## Backend integration agreement

`space_id` and `document_id` currently accept strings only. Agree with Backend A
on canonical encoding of its UUID/integer identifiers before connecting APIs.
Do not silently mix integer IDs, padded strings, or alternate UUID spellings.
Synthetic identifiers in tests are independent of PostgreSQL and Backend routes.

The caller must authorize space membership before invoking retrieval. Mandatory
space filtering prevents accidental cross-space retrieval; it is not authentication.
No unscoped search API is exposed. Dense queries and **both hybrid prefetches**
carry an exact `space_id` filter, as does the final query.

For a deployed server, provision keyword payload indexes on `space_id` and
`document_id` as part of deployment. Local in-memory tests do not validate index
performance, server networking, concurrent collection creation or deployment sizing.
Collection initialization should have a single deployment owner.

## Usage

```python
from qdrant_client import QdrantClient
from app.rag.chunking import DocumentChunk
from app.rag.embeddings import EmbeddedChunk
from app.rag.vector_store import VectorStore

client = QdrantClient(":memory:")  # Production: QdrantClient(url=...)
try:
    store = VectorStore(client)  # dimension=2560 by default
    store.ensure_collection()
    # Synthetic vector for demonstration; no model is loaded.
    vector = [1.0] + [0.0] * 2559
    chunk = DocumentChunk("Quantum mechanics", "lecture.txt", 0,
                          start_char=0, end_char=17)
    store.upsert([EmbeddedChunk(chunk, vector)],
                 space_id="test-course", document_id="test-document")
    dense_hits = store.search(vector, space_id="test-course")
    hybrid_hits = store.search(vector, space_id="test-course",
                               query_text="Quantum", limit=5, candidate_limit=50)
finally:
    client.close()
```

For real ingestion use `embed_chunks(chunks, backend)` and for queries use
`backend.embed_text(query)`. The storage module does not construct a model backend.
Returned `SearchHit` contains point ID, score, space/document references and a
reconstructed `DocumentChunk`, suitable for a later reranker and citation assembly.

## Hybrid implementation and boundaries

Hybrid query uses Qdrant Query API dense/lexical prefetch and server-side reciprocal
rank fusion (RRF). `candidate_limit` controls each branch's candidate budget; it
must be at least the requested final limit. Dense scores and fused RRF scores are
not interchangeable confidence values.

The dependency-free lexical encoder uses casefolded Unicode word tokens, stable
32-bit SHA256-derived token indices, binary query weights, and BM25 TF saturation
with k1=1.2, b=0.75, **fixed** average length=200 tokens. Qdrant supplies IDF.
This is a BM25-style baseline, not exact corpus-trained BM25: hashed tokens can
collide, there is no stemming, and IDF statistics cover the whole collection,
not the filtered space. Filters still isolate returned content, but other spaces
can affect lexical scoring statistics. Tokenless hybrid queries are rejected.

Changing lexical configuration requires full reindexing. Before claiming full
architecture readiness, evaluate a production BM25/sparse encoder on representative
Russian/English questions, decide on per-space statistics, and implement/evaluate
an actual reranker after fusion. **No reranker or retrieval-quality benchmark is
included in the storage component.** Functional tests establish correctness, not answer quality.

Official Query API reference:
https://qdrant.tech/documentation/hybrid-queries/

## Independent verification (Python 3.12)

```sh
python3.12 -m venv .venv
.venv/bin/python -m pip install -r requirements-rag.txt
.venv/bin/python -m pytest rag_tests -q
.venv/bin/python -m pytest --noconftest tests/test_chunking.py tests/test_embeddings.py -q
.venv/bin/ruff check app/rag/vector_store.py rag_tests
```

The separate RAG dependency file avoids modifying the existing UTF-16 Backend
requirements file. `--noconftest` is intentional for the existing pure RAG unit
tests: their parent conftest imports Backend and truncates PostgreSQL after tests.
The new `rag_tests` directory is independent of that fixture. No Docker, PostgreSQL,
FastAPI, MLX installation or model download is needed for these checks.
Pinned client: qdrant-client 1.15.1. Server Query API requires Qdrant >=1.10;
remote server compatibility has not been exercised. Existing Compose is unchanged.

## Question retrieval

Qdrant stores named cosine dense vectors (2,560 dimensions by default) and sparse lexical vectors with BM25-style term weights and Qdrant IDF. Reciprocal rank fusion combines the dense and sparse candidate lists. The exact `space_id` filter applies to each branch and the final query. Questions without lexical tokens use scoped dense search.

The retrieval service rejects results from outside the requested space. A separate reranker is planned. Evaluate it on labeled course questions against the current RRF baseline before selecting a model.

## Standalone sparse search and optional reranking

VectorStore.search_sparse exposes the existing BM25-style hashed lexical
encoder and Qdrant IDF independently of dense embeddings. Exact space_id
filtering applies to every query. This baseline uses a fixed reference
length of 200 tokens and global collection IDF.

Retriever optionally accepts CrossEncoderReranker, using
cross-encoder/mmarco-mMiniLMv2-L12-H384-v1 on CPU. It scores up to 50 scoped
RRF candidates before selecting the final five. The model loads lazily
once per instance. The optional sentence-transformers dependency and model
weights are needed only for real reranking. The default retrieval path
continues to use RRF until measured results justify enabling the reranker.

The evaluation runner saves hybrid candidates in its local JSON report.
rag_eval.reranking scores that report in a separate process, allowing the
embedding process to exit first. The report includes reranker latency,
configuration and sentence-transformers version. First-call latency includes
model loading. The study-guide run measured sparse Recall@5 of 0.92 and hybrid Recall@5
of 1.00. CPU MiniLM reranking reduced Recall@5 to 0.96 and increased median
search plus reranking to 1.80 seconds. Hybrid RRF remains the default.
See Testing & Evaluation for the full comparison and limitations.

## Embedding migration safety

New points carry embedding_model=Qwen/Qwen3-Embedding-4B. Collection
initialization, writes and searches reject points with a missing or different
embedding_model label. Existing MLX points must be reindexed before this
collection can be used by the new backend. This check preserves the collection
name used by Backend deletion code and leaves old data intact.

The label identifies the expected model. Callers are responsible for using
the documented original Qwen encoder with matching settings for documents
and queries. It does not detect arbitrary external writers that mislabel
vectors or all possible same-model configuration changes.

## Source identity and original-model migration

The canonical chunk identity is the Qdrant point UUID, deterministically
derived from [space_id, document_id, chunk_index]. Returned point identity
is checked against the payload. Equal filenames, repeated text and overlapping
chunks do not merge document identities. Source text, original filename,
available page coverage, offsets and metadata remain associated with the
same point. Missing or invalid page and identity metadata causes safe failure.

app.rag.reindex.reindex_space reconstructs chunks from a scoped source index,
embeds them with the original Qwen backend, and writes them to a different
collection. It preserves the same point IDs and metadata and verifies source
and target fingerprints. Its CLI is rag_eval.reindex, with explicit URL,
source/target collection names and space_id. It leaves the source intact.
No collection activation or Backend configuration changes occur in this
operation. A partially written target can be retried when its records still
match the source.

The existing collection guard rejects legacy model labels. The live Qdrant
index was unavailable from the agent session during implementation, so
migration of deployed data is not confirmed. Local original-model
inference and in-memory ingestion/search passed the user's smoke check.
