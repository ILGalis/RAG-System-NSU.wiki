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
