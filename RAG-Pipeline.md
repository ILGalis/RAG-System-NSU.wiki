## Embeddings

The current backend is QwenEmbeddingBackend from app/rag/embeddings.py.
It loads the original Qwen/Qwen3-Embedding-4B weights using Sentence
Transformers and PyTorch. Output vectors have 2,560 dimensions and are
L2-normalized. Quantized MLX inference has been replaced.

embed(texts) encodes document passages with an empty prompt.
embed_text(question) uses the model's supplied query prompt, following the
official Qwen retrieval example. Sentence Transformers supplies the model's
pooling. Inputs are validated before loading the model. Empty batches return
an empty list. Loading and inference failures raise EmbeddingError.

The model loads once per backend instance. Reuse that instance in a worker.
Default batch size is 1 and maximum input length is 512 tokens. Longer inputs
are truncated. Automatic device selection tries CUDA, MPS and CPU in that
order. Accelerators use FP16 weights; CPU uses FP32 weights. Neither path uses
integer quantization. The original-model smoke check passed on the local Mac with 24 GB RAM.

The runtime dependencies are listed separately in requirements-embeddings.txt.
Ordinary tests mock the inference runtime. The explicit
rag_eval.embedding_smoke check loads the real model and checks its output,
in-memory Qdrant ingestion, retrieval and space isolation.

The MLXEmbeddingBackend import remains as a compatibility alias for Backend
callers. It constructs QwenEmbeddingBackend and loads the original model.
Participant A should replace that import and reuse a shared instance rather
than constructing a model per document.

Stored MLX vectors require reindexing with the original model. Historical
retrieval and answer scores describe the earlier MLX index. Model comparison
is outside the requested migration.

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

## Deterministic source validation

The answer service copies retrieval results before generation and checks
space, source identity, page metadata and chunk offsets. Conflicting metadata
for the same point is rejected. Repeated identical retrieval hits are
deduplicated; equal text from different documents retains separate references.
The database adapter verifies the point UUID against space_id, document_id
and chunk_index before returning a source.

Generated quotations must match the actual excerpt sent to the model, including
the 2,000-character context limit. Whitespace variation is matched back to
the original substring. Case changes, punctuation changes, fabricated text
and invalid references are rejected. Quotes are limited to 240 characters
before and after recovery. Quotes repeated under one reference are combined
when the original covering span fits 240 characters. Otherwise they remain
separate verified fragments in quote and supporting_quotes within one source
record. The length limit applies to each fragment.

Quote offsets are calculated from the original chunk. Legacy unspecified
chunk offsets produce null absolute quote offsets. The source's page numbers
retain chunk-level coverage. The service normalizes model abstention to the
standard empty-source response and rejects found=true without valid evidence.

## Grounding policy and limitations

The existing prompt permits synthesis and reasoning supported by the
retrieved material. Citation validation establishes source provenance and
does not prove logical entailment of every sentence. This update adds no
blanket prohibition on derived answers. Review whether multi-passage
conclusions and exercise hints follow from the available theory. A complete
exercise solution requiring external information is unsupported by this
policy. Semantic errors, including contradictions accompanied by genuine
quotes, require answer-quality review. The ordinary regression suite uses
fake providers and cannot establish the real model's semantic accuracy.

## Source quote selection

The context now includes quote_options generated deterministically from
the actual excerpts. Each option has an ID, its source ref and a short
verbatim quote. DeepSeek synthesizes the answer and selects one quote_id per
cited ref. The service checks the ID and its document association and
constructs the source object from trusted metadata and the original text.
Options are bounded to 240 characters. Unrecognized or reassigned option IDs
are rejected. This duplicates some excerpt text in the model input and can
increase input token usage.

Legacy free-text quote completions still undergo the same deterministic
validation. Selecting a genuine quote does not prove that the generated claim
follows from it. In particular, contradictory yes/no answers remain an
answer-quality risk requiring live review.

Quote options prefer sentence and paragraph boundaries, so a complete
definition shorter than the quote limit remains selectable as a single
option. Sentences longer than the limit use smaller original fragments.
Model selection still needs review for whether the chosen text supports
the complete answer.

The prompt additionally asks for a complete factual conclusion and a check
that yes/no wording agrees with it. This is an instruction to the generator;
it does not provide a deterministic semantic guarantee.

## Expanded ingestion formats

RAGApplication.ingest_document supports PDF, DOCX, TXT, PPTX and Markdown.
Each parser returns the same ParsedDocument representation for chunking and
the existing Qwen3-Embedding-4B backend. PPTX slides reuse ParsedPage with
actual slide numbers. Chunk metadata and serialized sources identify slide
references through reference_kind=slide; PDF references use page and files
without page data use null. Source page_numbers describe all pages/slides
covered by the chunk, while quote offsets identify the exact text span.

Markdown retains its source syntax and character positions. Its citations
refer to raw decoded text. Empty input and image-only content are rejected at
ingestion before embeddings. Malformed files have a shared safe parser error
with chained developer diagnostics. Backend upload acceptance for the new
extensions requires Participant A's changes listed in Document Processing.
