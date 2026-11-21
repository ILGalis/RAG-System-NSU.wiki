

The internal Python entry point is `RAGService.ask(question, space_id=...)`. The caller must verify the user's access to the space before invoking the service. The result contains `answer`, `found`, and `sources`. Each source includes a citation reference, point and document IDs, filename, page numbers, chunk offsets, and a verified quote.

Provider failures raise `LLMError` or a more specific subtype. The web chat is not wired to this service yet.

## Backend integration contract

`app.rag.integration.RAGApplication` provides synchronous
`ingest_document(path, space_id=..., document_id=...)` and
`ask(question, space_id=...)` entry points. Backend owns authentication,
membership checks, trusted upload paths, and document lifecycle. Space and
document IDs must be non-blank strings in a canonical representation.

Construct one application per worker with a shared embedding backend,
initialized VectorStore, and LLM provider. The application serializes its
model and storage calls for the 8 GB development machine. Backend should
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
