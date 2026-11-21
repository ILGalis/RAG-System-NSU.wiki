# Testing & Evaluation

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
PRs targeting dev. Its remote execution is pending user-managed GitHub
configuration. Requirements now include PyMuPDF, used by the existing PDF
parser. Fresh dependency installation has not been verified in this session.

The extended retrieval report includes dense, sparse and hybrid metrics,
plus saved hybrid candidates. A separate reranking command adds the fourth
mode. The study-guide comparison across all four modes remains pending.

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
one guide and one labeled passage per question. Reranking results are pending.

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
