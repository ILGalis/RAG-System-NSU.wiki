
## Offline verification

Install `requirements-rag.txt` and run `python -m pytest rag_tests`. The
suite passed 38 tests after the citation whitespace change. It uses in-memory
Qdrant, fake embeddings, and mocked HTTP responses. Coverage includes space
isolation, citation validation, the OpenRouter request contract, and the
evaluation report and metrics.

## Study guide benchmark

The benchmark uses one Russian-language NSU mathematics study guide. Of the
30 questions, 25 have one labeled reference passage and five are outside the
guide's scope. A chunk is relevant when it fully covers the labeled passage
in the same document. The same passage counts once even when chunks overlap.
Some equations are missing from the parsed DOCX, which limits the conclusions
about formula-heavy questions.

| Retrieval mode | Recall@5 | MRR@5 | nDCG@5 | Median search |
| --- | ---: | ---: | ---: | ---: |
| Dense | 0.960 | 0.813 | 0.851 | 3.9 ms |
| Hybrid RRF | 1.000 | 0.895 | 0.921 | 8.1 ms |

Recall@5 is the fraction of answerable questions with a match in the top five.
MRR@5 averages the reciprocal rank of the first match. With one reference
passage per question, nDCG@5 averages its logarithmic rank discount. Missing
matches score zero for all three metrics. The default chunker produced 53
chunks, and hybrid search used up to 50 candidates per branch in local
in-memory Qdrant. Median query embedding time was 158 ms and is excluded
from search timing. Sparse-only retrieval and a reranker were not measured.

## Answer quality and citation experiment

DeepSeek V4.1 Flash ran through OpenRouter with the same top-five hybrid
retrieval in both runs. Reviewers compare the response to the reference
answer and check whether the quoted passage supports the claims. Exercise
questions expect hints grounded in the guide.

| Measure | Baseline | Whitespace-aware citation matching |
| --- | ---: | ---: |
| Correct on the main question | 18/25 | 21/25 |
| Rejected by citation validation | 5/25 | 4/25 |
| Correct abstention | 5/5 | 5/5 |

The experiment allows different whitespace runs in a requested quote and
returns the original substring from the cited excerpt. The offline
regression test checks this exact behavior. Separate live generations can
vary. The before-and-after comparison does not isolate the effect of
whitespace normalization. Some accepted quotes supported the main answer
while leaving additional claims unsupported by that quote. Remaining
rejections involved quote length, a duplicate reference, and a text mismatch.

## Reproduction

Run `python -m rag_eval.retrieval` and `python -m rag_eval.answers` with
`--source` pointing to the original DOCX and `--dataset` pointing to
`rag_eval/datasets/week7_study_guide.json`. The runners check both the file
and parsed-text fingerprints. The retrieval runner uses no LLM, while the
answer runner requires `OPENROUTER_API_KEY` and can make up to 30 billable
requests. See `rag_eval/datasets/README.md` for the command examples.

## Robustness and integration checks

The tested working copy passed 53 autonomous RAG tests and 51 existing
parser, chunking and embedding regression tests. Ruff passed for app/rag,
rag_eval and rag_tests. The added tests cover standalone sparse isolation,
idempotent ingestion, empty inputs/documents, safe Backend error mapping,
reranking order and invalid scores, and rejection of cross-space candidates
before scoring. Model loading and paid calls are mocked.

A local GitHub Actions definition performs dependency installation, Ruff,
RAG tests, independent parser/embedding regressions, and import checks for
PRs targeting dev. The published commit 1e1cb29 passed both GitHub checks, rag and
test-backend. The RAG workflow successfully installed its dependencies and ran
Ruff, autonomous tests and import checks. Requirements include PyMuPDF,
used by the PDF parser.

The extended retrieval report includes dense, sparse and hybrid metrics,
plus saved hybrid candidates. A separate reranking command adds the fourth
mode. Measurements across all four modes are recorded in the sections below.

## Standalone sparse retrieval measurement

All three modes completed the same 25 answerable questions using 53 chunks.
The encoder and source fingerprints match the earlier study-guide baseline.

| Mode | Recall@5 | MRR@5 | nDCG@5 | Median search |
| --- | ---: | ---: | ---: | ---: |
| Dense | 0.960 | 0.813 | 0.851 | 3.72 ms |
| Sparse BM25-style | 0.920 | 0.728 | 0.776 | 1.27 ms |
| Hybrid RRF | 1.000 | 0.895 | 0.921 | 9.46 ms |

Dense missed guide-009. Sparse missed guide-015 and guide-019. Hybrid covered
every labeled passage in the first five results. Each hybrid record saves
50 candidates for the separate reranking experiment. Median question
embedding time was 130 ms, excluded from search times. These scores describe
one guide and one labeled passage per question. The reranking comparison is recorded below.

## Reranking comparison

The saved 50 hybrid candidates per question were scored on CPU using
cross-encoder/mmarco-mMiniLMv2-L12-H384-v1 with sentence-transformers 6.3.0,
batch size 4 and a 512-token input limit.

| Mode | Recall@5 | MRR@5 | nDCG@5 | Median search plus reranking |
| --- | ---: | ---: | ---: | ---: |
| Hybrid RRF | 1.000 | 0.895 | 0.921 | 9.46 ms |
| Hybrid plus MiniLM | 0.960 | 0.887 | 0.905 | 1803.02 ms |

Reranking improved the first relevant rank for guide-013 and guide-022,
worsened it for guide-019 and guide-020, and moved guide-009 outside the
first five. The exact rank beyond five is not recorded. The remaining
20 questions kept the same first relevant rank. The first inference took
approximately 211 seconds including lazy model loading. Other questions
took approximately 1.7 to 1.9 seconds for reranking.

The measured configuration reduced top-five coverage and increased latency.
Keep hybrid RRF as the default. The optional reranker remains available for
further evaluation. These conclusions apply to this small study-guide dataset,
this model, its truncation limit and 50-candidate budget.

## Answer prompt experiment

A full 30-question run tested an instruction to answer briefly, avoid
additional facts from memory, and provide a source-supported hint when an
exercise solution is absent. Main-question correctness fell from 21/25 in
the preceding run to 17/25. Two responses contradicted the expected answer
(guide-007 and guide-016). Citation validation rejected six responses:
three overlength quotes, two duplicate references, and one text mismatch.
All five out-of-scope questions received the expected abstention.

The previous prompt was restored because this experiment did not support
keeping the change. Both runs generated fresh responses, so the measured
difference does not isolate the causal effect of wording. The remaining
failures require further work on citation generation and semantic grounding.
All 53 autonomous RAG tests passed after restoring the prompt.

## Original Qwen backend migration

The migration passed 109 autonomous tests across rag_tests and the existing
parser, chunking and embedding test modules. Ruff passed for the RAG and
evaluation modules and the updated embedding tests. The tests mock PyTorch
and Sentence Transformers, cover CPU and accelerator dtype selection, query
and document prompts, batch order, lazy model reuse, invalid outputs, and
legacy collection rejection. No model weights are downloaded by these tests.

The explicit original-model smoke check passed on the user's Mac with 24 GB RAM.
It returned dimension 2560, L2 norm 1.0000573201871616, the expected document
and successful space isolation. Migration of deployed documents remains pending.
Historical model scores are retained as historical results.

## Source integrity regressions

The current working copy passed 147 autonomous tests covering RAG and the
independent parser/chunking/embedding modules. Ruff passed for app/rag,
rag_eval, rag_tests and tests/test_embeddings.py. Dependency deprecation
warnings from PyMuPDF's bindings remain visible. The tests download no model
weights and make no paid calls.

Source coverage includes multiple documents with equal text, multiple
supporting passages, PDF chunks spanning pages, missing page information,
original upload names, malformed or mismatched IDs, duplicate citations,
whitespace recovery, unsupported questions, empty context, invalid response
fields, context truncation and cross-space isolation. It also checks that
external mutation cannot change captured source metadata during generation.

Migration tests cover preservation of point IDs and metadata, a scoped target,
idempotent retries, partial failures and detection of concurrent source changes.
The source collection remains intact and target activation is explicit.

The answer evaluation runner now serializes sources through to_dict(), including
chunk_id and exact quote offsets, and records the embedding model, generation
model and source fingerprint per row. The full original-model answer run and targeted follow-up
are recorded below. Historical MLX evaluation numbers do not establish the quality
of the new encoder or the source-validation changes.

## Original-model source validation run

The 30-question live run used Qwen/Qwen3-Embedding-4B and DeepSeek V4.1 Flash.
Of 25 answerable questions, 18 produced accepted responses. Manual review
found 17 main answers matching the reference and one contradictory yes/no
answer (guide-007). Seven responses were rejected: three overlength
quotations, two combined spans over the limit, and two text mismatches.
All five out-of-scope cases received the expected abstention.

All 27 returned citations were checked against the parsed DOCX, including
exact quote offsets, chunk UUID, filename, chunk offsets and missing page
metadata. These checks confirm provenance. The count of matching main
answers does not establish support for every additional claim.

After this run, generation was changed to select a server-provided quote_id
rather than reproduce the quotation text. Existing raw-quote parsing remains
supported. The updated suite passed 155 autonomous tests. Tests cover bounded
verbatim options, invalid IDs, cross-document option reassignment, and repeated
option IDs. Targeted and full live results are recorded below.

## Quote selection follow-up

The targeted live run covered guide-001, guide-007, guide-010, guide-011,
guide-015, guide-017, guide-018 and guide-022. All eight returned found=true
with no citation-validation errors, and their main answers matched the
references. This is a targeted subset and cannot be combined with earlier
results as a new full-dataset score. Some selected quotations ended inside
sentences and did not cover all additional claims.

Quote options were subsequently refined to prefer sentence and paragraph
boundaries. Long sentences still use bounded verbatim fragments. A regression
test checks that a complete short definition is not cut merely because it
follows another sentence. All 156 autonomous tests passed. The full live
run following the boundary change is recorded in the next section.

## Full quote-selection regression run

The complete 30-case original-model run produced 22 accepted responses to
the 25 answerable questions. Manual main-answer review found 21 matching
the reference and one contradictory opening in guide-007. Three responses
(guide-015, guide-017, guide-022) were rejected because the combined span of
individually verified quotations exceeded the limit. All five out-of-scope
questions received the expected abstention.

All 33 returned source records were independently checked against the
original parsed text, chunk IDs, source names, page coverage and offsets.
This establishes provenance without proving every additional generated claim.

The combined-span rejection was subsequently corrected by retaining separate
verified fragments under supporting_quotes. The generator prompt also asks
for consistency between yes/no wording and the factual conclusion. The 156
autonomous tests passed after these changes. The targeted live follow-up on
guide-007, guide-015, guide-017 and guide-022 passed all four cases.
Their main answers matched the references, and all six returned quote
fragments, including supporting_quotes, matched the original parsed text and
absolute offsets. This is a follow-up result, not a new full-dataset score.

## Presentation and Markdown parsing regressions

The working copy passed 196 autonomous tests across rag_tests and the
independent PDF/DOCX/TXT/parser/chunking/embedding test modules. Ruff passed
for app/rag, rag_eval and rag_tests. The existing PyMuPDF binding deprecation
warnings remain visible. No embedding model download, GPU or paid API was
required.

New cases cover actual generated PPTX packages with placeholders, nested
grouped text, table rows, merged cells, empty slides and original slide
numbers. Markdown tests cover BOM/UTF-8, CRLF preservation, headings, lists,
fenced code, links, empty input and decoding failures. Shared regressions
cover corrupt office/PDF content, encrypted PDF, file access failures, NUL
bytes, wrong extensions and missing files. In-memory Qdrant tests verify
both new formats through ingestion, retrieval, citations and space isolation.

The existing study guide's parsed-text SHA-256 was checked and remains
identical, preserving its evaluation evidence offsets. Empty DOCX table
documents no longer create false extractable content. The new dependency is
python-pptx>=1,<2, verified locally with version 1.0.2. CI installs it through
requirements-rag.txt and automatically collects the new rag_tests module.
Remote CI execution for this change is pending publication by the user.

Parsing follows shape-tree order within slides and general character-based
chunking for Markdown. OCR, slide rendering and geometry-aware reading order
are outside this verification. HTTP upload acceptance remains dependent on
Participant A and upload UI support on Participant C.
