## Embeddings

### Architecture

`ParsedDocument → DocumentChunk[] → EmbeddingBackend → embedding vectors`

`app/rag/embeddings.py` defines a framework-independent `EmbeddingBackend`
protocol with `embed_text(text)` and `embed(texts)`. Both return ordinary Python
lists of floats. `embed_chunks(chunks, backend)` pairs each vector with the
original `DocumentChunk` in an `EmbeddedChunk`; filenames, page numbers,
character offsets and metadata remain available through `.chunk`. Input order
is preserved. The chunking algorithm is unchanged.

### Local model and installation

The current model is `majentik/Qwen3-Embedding-4B-MLX-4bit`, a 4-bit MLX
conversion of Qwen3-Embedding-4B producing 2560-dimensional vectors. MLX was
selected to run the quantized model on Apple Silicon with 8 GB unified memory.
The original non-quantized model is deferred until more memory is available.

Use Python 3.12 on a Metal-capable Apple Silicon Mac and activate the project's
virtual environment. Install the optional backend separately:

```bash
python -m pip install 'mlx-embeddings==0.1.0'
```

The adapter was checked against that installed version. `mlx-lm` is not imported
by the embedding component. The first non-empty call may download model weights
from Hugging Face; network access and adequate disk space are required unless
the model is cached. Importing the component and running unit tests do not load
MLX or download weights. A headless or sandboxed session may lack Metal access.

### Configuration and use

```python
from app.rag.embeddings import EmbeddingConfig, MLXEmbeddingBackend

config = EmbeddingConfig(
    model_name="majentik/Qwen3-Embedding-4B-MLX-4bit",
    dimension=2560,
    batch_size=1,
    max_length=512,
)
backend = MLXEmbeddingBackend(config)
vector = backend.embed_text("Linear algebra studies vector spaces.")
vectors = backend.embed(["First text.", "Second text."])
```

`vector` has shape `(2560,)`; `vectors` has shape `(2, 2560)` as nested Python
lists. The model and tokenizer load lazily once per backend instance. Reuse the
instance rather than creating one per chunk. The adapter consumes MLX Qwen3's
`text_embeds`, which uses attention-mask-aware last-token pooling and L2
normalization. It checks row count, configured dimension, finite values and a
norm within 0.01 of 1.0, allowing quantization rounding.

```python
from app.rag.embeddings import embed_chunks

# chunks is the existing list returned by chunk_document(document).
embedded_chunks = embed_chunks(chunks, backend)
for item in embedded_chunks:
    vector = item.vector
    source_name = item.chunk.source_name
    page_numbers = item.chunk.page_numbers
```

No Qdrant storage calls are made. The Python vectors and associated chunk data
are used for document ingestion. EmbeddedChunk holds the original mutable
chunk object; callers should avoid changing its content after embedding.

### Input and error policy

- `embed` accepts a sequence of strings, not a bare string or generator.
- `embed_text` accepts one string and returns one vector.
- An empty batch returns `[]` without loading the model.
- Empty or whitespace-only strings are rejected with `ValueError`. No rows are
  silently dropped; the entire input is validated before inference.
- Non-string elements and invalid container types raise `TypeError`.
- Configuration requires a non-blank model name and positive integer sizes.
- Dependency, Metal and model-loading failures raise `EmbeddingError` with the
  original exception chained. A failed load can be retried on the same instance.
- Inference and invalid-output failures also raise `EmbeddingError`, identifying
  the starting input index of the failed batch. No partial result is returned.

### RAM and token limits

The default inference batch size is 1 for the current 8 GB machine. Larger input
lists are processed sequentially in bounded batches, with one shared model.
This limits simultaneous inference inputs, but is not a guarantee against an
out-of-memory error. All returned vectors accumulate in CPU-side Python lists.
The default tokenizer limit is 512 tokens; longer texts are truncated by MLX.
Character-based chunks do not guarantee a token limit. Review truncation and
retrieval quality on representative course materials before indexing them.
Use one backend sequentially in one worker; concurrent use is not coordinated.

### Query encoding and future replacement

The same interface can encode document text and caller-formatted queries.
The adapter does not add query instructions automatically. A future query
pipeline must apply and evaluate the model's recommended task-specific query
format consistently; retrieval quality has not yet been evaluated here.

To replace MLX with an original-model backend, implement `EmbeddingBackend`'s
methods, preserving input order, normalized outputs and the documented error
and input policy, then inject that backend into `embed_chunks` and other callers.
No parser or chunker rewrite is needed. A second backend is not implemented.

Regenerate stored document embeddings when changing model versions, weights,
quantization or incompatible encoding configurations. Even vectors of equal
dimension are not automatically compatible. Record the model/version and
encoding settings alongside the future index, and use a compatible model for
queries. Index persistence and compatibility enforcement belong to later work.

### Verification

Fast offline tests:

```bash
python -m pytest -q tests/test_embeddings.py
```

They fake MLX, cover single and batch inputs, ordering, model reuse, validation,
errors, chunk association and replacement with a fake backend. They do not
require a GPU or download the model.

Optional real-model demo (explicitly run on the local Mac):

```bash
python -m examples.embedding_demo
```

The project adapter was successfully run with the real model and returned
`(1, 2560)` with norm `1.0002030314805876`. The expanded demo also passed on
the local Mac: a single vector had dimension 2560, and two input chunks
produced two vectors while preserving their association with the source chunks.

## Retrieval and grounded answers

`RAGService.ask(question, space_id=...)` embeds the question using the same embedding backend as indexing. It retrieves up to five chunks from the caller-authorized space and sends the question and up to 2,000 characters per chunk to DeepSeek V4.1 Flash via OpenRouter.

The model synthesizes an answer in the language of the question. The service checks that citation markers match retrieved sources and that each short quote appears verbatim in the excerpt sent to the model. Document identifiers, filenames, pages, and chunk offsets come from stored metadata. Empty retrieval or model abstention yields `found=false` and an empty source list.

The prompt treats document instructions as untrusted data. Citation validation establishes provenance. A genuine quote can still accompany an unsupported claim, and prompt injection can still influence generation.

## Robustness and context selection

The Backend integration boundary validates input and distinguishes empty
documents, embedding/storage failures and generation errors. It returns
safe messages suitable for mapping to HTTP responses. Search rejects
cross-space hits before context construction or optional reranking.

A prompt experiment requesting concise answers and source-supported hints
was evaluated on the study guide. Main-question correctness fell from 21/25
to 17/25 in one paired comparison of separate generations, so the previous
prompt was restored. Additional prompt improvements need further evaluation.
Verbatim quotations tolerate only whitespace differences and are recovered
from the original chunk. Semantic entailment still requires evaluation.
