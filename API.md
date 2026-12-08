

The internal Python entry point is `RAGService.ask(question, space_id=...)`. The caller must verify the user's access to the space before invoking the service. The result contains `answer`, `found`, and `sources`. Each source includes a citation reference, point and document IDs, filename, page numbers, chunk offsets, and a verified quote.

Provider failures raise `LLMError` or a more specific subtype. The web chat is not wired to this service yet.

## Backend integration contract

`app.rag.integration.RAGApplication` provides synchronous
`ingest_document(path, space_id=..., document_id=..., source_name=None)` and
`ask(question, space_id=...)` entry points. Backend owns authentication,
membership checks, trusted upload paths, and document lifecycle. Space and
document IDs must be non-blank strings in a canonical representation.

Construct one application per worker with a shared embedding backend,
initialized VectorStore, and LLM provider. The application serializes its
model and storage calls to bound concurrent memory use. Backend should
run these blocking operations in a worker, outside its asynchronous event
loop. The caller owns and closes the Qdrant and HTTP clients. Collection
creation belongs to application startup.

Ingestion returns space ID, document ID, filename and point IDs. Parsing or
embedding failure occurs before writing any vectors. Retry with the same
document ID and identical content is idempotent. Use a new revision ID for
changed content. Replacing a document with fewer chunks and deleting stale
points require a separately scoped lifecycle implementation.

Answers preserve the existing answer/found/sources contract. An empty
authorized space produces found=false. Operational failures raise
RAGOperationError with a safe message, code and retryable flag. Codes include
invalid_input, unsupported_format, document_read_failed, empty_document,
embedding_failed, storage_failed, retrieval_failed, generation_failed,
generation_timeout, rate_limited and rag_failed. Retryability describes a
possible retry, with no automatic paid retries in the RAG layer.

Participant A still needs to wire these entry points to routes, authorize
each operation, map error codes to HTTP responses, and agree on upload and
document revision ownership. Participant C consumes those Backend responses.

## Original Qwen embedding runtime

Inject a shared QwenEmbeddingBackend into RAGApplication. The existing
EmbeddingBackend protocol, EmbeddedChunk and RAG response contract remain
available. The deprecated MLXEmbeddingBackend name is an alias for the
original model during Backend migration.

Participant A's ingestion currently constructs a backend for every document.
It should reuse one backend per worker. Coordinate full reindexing of every
stored document before using the original-model collection. Cleanup currently
targets rag_chunks_v1, so changing collection names also requires updating
Backend cleanup. The RAG migration keeps this name and rejects legacy vectors
instead of mixing indexes.

## Structured source response

Use RAGAnswer.to_dict() to produce an API-serializable object. The top-level
fields remain answer, found and sources. Every source contains the fields
below. Existing fields and the AnswerSource import from app.rag.answers
remain available.

| Field | Meaning |
| --- | --- |
| ref | Citation marker key, such as S1 |
| point_id | Existing Qdrant UUID for the chunk |
| chunk_id | Alias of point_id in to_dict() |
| document_id | Trusted Backend document reference encoded as a string |
| source_name | Original filename from the indexed metadata |
| page_numbers | Pages covered by the chunk; empty when unavailable |
| start_char, end_char | Original chunk offsets in parsed document text |
| quote | Original contiguous substring recovered from the source excerpt |
| quote_start_char, quote_end_char | Exact half-open offsets of quote, or null for legacy chunks with unknown offsets |
| supporting_quotes | Additional verified fragments from the same chunk, each with quote and absolute quote offsets |

Offsets count Python Unicode characters in parsed text. They do not identify
positions in the DOCX ZIP or PDF binary. Page coverage describes the whole
chunk, including when it spans pages. No page is inferred for TXT or DOCX.
If a quote occurs more than once in an excerpt, the first matching occurrence
is returned. source_name and all IDs come from retrieval metadata, even if
the generated JSON supplies different values.

An empty context or model abstention returns found=false, the standard
insufficient-context message and sources=[]. A found=true result requires
nonblank answer text, verified quotations and matching citation markers.
Malformed completions raise LLMError internally and generation_failed through
RAGApplication. Invalid retrieval identity raises RetrievalError internally
and retrieval_failed through RAGApplication.

When the saved upload path differs from its original name, pass the original
name as source_name to ingest_document. Each input ID must use the same
canonical representation as Backend's space_id_str/document_id_str helpers.

## Decisions for Backend integration

Participant A must agree on the following before activating the new index.

- Reuse one original Qwen backend per worker. The old MLX class name is a
  compatibility import and now loads the original PyTorch model.
- Pass original upload filenames explicitly when using renamed storage paths.
- Build a separate original-model collection using app.rag.reindex.reindex_space.
  The operation takes an authorized space_id, preserves the source collection,
  verifies IDs and metadata, and returns a fingerprint. Retries can resume
  matching partial data. A concurrent source change causes failure before
  reporting success. Target activation belongs to deployment.
- Update search/ingestion collection selection and Backend cleanup together.
  Existing cleanup targets rag_chunks_v1. RAG does not switch the live
  collection or delete the old data automatically.
- Coordinate source writes during migration and verify all required spaces
  before activating the target. Changed document revisions and deletion races
  remain Backend lifecycle responsibilities.
- Serialize answers with to_dict(), authorize downloads separately and escape
  text when rendering source names, answers and quotations.

## Provider completion contract

The internal generation prompt requests sources with ref and quote_id.
quote_id is a selector into the server-provided quote_options map and must
belong to the cited ref. RAG resolves this selector into the public source
quote and metadata. Existing provider completions containing a raw quote
are still accepted only after deterministic verification. Backend consumers
use the public serialized source fields and do not need to interpret quote_id.

Multiple selected quotations from one chunk are deduplicated. If a single
covering substring fits the 240-character limit, it becomes quote. Otherwise
quote retains the first selected fragment and supporting_quotes contains the
other fragments, each with its own verified offsets. No intervening text is
invented or silently substituted. This additive field is serialized by
to_dict(); consumers can display all fragments as evidence for the same ref.

## Page and slide references

Serialized AnswerSource includes the additive reference_kind field.
For PPTX it is slide, and page_numbers contains original slide numbers.
For other sources with page coverage it is page. Sources without page/slide
coverage use null and an empty page_numbers list. The field distinguishes
source labels; page_numbers retains its existing representation for API
compatibility. Source identity, quote offsets and supporting_quotes follow
the same contract across all supported formats.
