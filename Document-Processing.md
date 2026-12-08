
## 1. Overview

The document processing layer extracts text from educational materials and converts it into a unified representation for subsequent RAG components.

Supported formats:

- **PDF** — text extraction with page number preservation.
- **DOCX** — text extraction from paragraphs and tables.
- **TXT** — plain text extraction with encoding fallback.
- **PPTX** — slide text, grouped shapes and tables with slide references.
- **Markdown (.md)** — UTF-8 source text with headings, lists and code fences preserved.

All parsers return a common `ParsedDocument` object. Parsed documents can then be split into smaller chunks for downstream retrieval and question answering.

## 2. Architecture

The document processing layer consists of format-specific parsers, shared data structures, and a chunking module.

| File | Responsibility |
|---|---|
| `base.py` | Defines common document data structures and the parser interface. |
| `pdf.py` | Extracts text from PDF files and preserves page boundaries. |
| `docx.py` | Extracts text from Word paragraphs and tables. |
| `txt.py` | Reads text files using supported encoding fallbacks. |
| `pptx.py` | Extracts slide text, grouped shapes and table rows. |
| `markdown.py` | Reads Markdown source without rendering or stripping structure. |
| `errors.py` | Provides common parser errors and safe path validation. |
| `chunking.py` | Splits parsed documents into overlapping text chunks and preserves source references. |

Parser implementation directory: `app/rag/parsers/`.

Chunking implementation: `app/rag/chunking.py`.

## 3. Unified Document Representation

The shared data structures are defined in `app/rag/parsers/base.py`.

### ParsedDocument

`ParsedDocument` is the common representation returned by all parsers.

| Field | Type | Description |
|---|---|---|
| `text` | `str` | Extracted document text. |
| `source_name` | `str` | Original file name. |
| `file_type` | `str` | Canonical format: pdf, docx, txt, pptx or md. |
| `pages` | `list[ParsedPage]` | Page- or slide-level text when available. |
| `metadata` | `dict[str, str]` | Additional document information. |

### ParsedPage

`ParsedPage` stores the page number, starting at 1, and the text extracted from that page. Page-level information can support source page references in RAG answers and document chunks.

For PPTX, each ParsedPage represents an actual slide. Original slide numbers,
including gaps caused by empty slides, are preserved. metadata.reference_kind
is slide. DOCX, TXT and Markdown do not invent page references.

### DocumentParser

`DocumentParser` is a Python `Protocol` defining the common parser interface. Its `parse` method accepts a file path and returns a `ParsedDocument`.

## 4. Format-Specific Processing

### PDF

**Implementation:** `app/rag/parsers/pdf.py`  
**Library:** PyMuPDF (`pymupdf`)

The PDF parser validates the file path and extension, rejects encrypted PDFs, extracts text from each page, and preserves page numbers. Non-empty page text is combined into the full document text. The total page count is stored in metadata.

OCR for scanned PDFs is not implemented.

### DOCX

**Implementation:** `app/rag/parsers/docx.py`  
**Library:** `python-docx`

The DOCX parser validates the file path and extension, opens the Word document, and extracts non-empty paragraphs and table contents. Table cell values are joined into readable text. Paragraph and table counts are stored in metadata.

Images, embedded objects, and OCR are not processed.

### TXT

**Implementation:** `app/rag/parsers/txt.py`  
**Standard library:** `pathlib`

The TXT parser validates the file path and extension, reads the file as bytes, and attempts decoding in the following order:

1. `utf-8-sig`
2. `cp1251`
3. `cp1252`

Leading and trailing whitespace is removed, and the selected encoding is stored in metadata.

Different encodings may decode the same byte sequence differently. Therefore, successful decoding does not always guarantee correct character interpretation.

### PPTX

**Implementation** `app/rag/parsers/pptx.py`

Uses python-pptx 1.x. Slides are processed in presentation order. Text boxes
and placeholders are read in shape-tree order, including nested groups.
This follows drawing order and does not infer a visual reading order for
complex layouts. Table rows use cell separators, and merged continuation
cells are skipped. Blank slides remain in pages with their original numbers.
Non-empty slide text is joined with two newlines, matching chunker semantics.

Metadata contains slide_count and reference_kind=slide. Images, chart data,
SmartArt internals, embedded objects, notes and text inherited only from
masters/layouts are outside the current extraction scope. OCR and rendering
are separate future capabilities.

### Markdown

**Implementation** `app/rag/parsers/markdown.py`

Reads UTF-8 with optional BOM. Source syntax, indentation, line endings,
headings, lists, links and fenced code remain intact. Links and code are
treated as text. No rendering, execution or remote content loading occurs.
Invalid UTF-8 and NUL-containing input raise DocumentParseError.

Character offsets refer to decoded Markdown source, excluding an optional
UTF-8 BOM. They identify original syntax rather than rendered HTML. General
character-based chunking may split a long code fence or list across chunks.

## 5. Document Chunking

**Implementation:** `app/rag/chunking.py`  
**Main function:** `chunk_document()`  
**Data model:** `DocumentChunk`

### Purpose

Document chunking splits a parsed document into smaller text segments that can be processed independently by downstream RAG components. Chunks retain references to their original source so retrieved information can be traced back to the document.

### Chunking Parameters

The `chunk_document()` function accepts the following parameters:

| Parameter | Default | Description |
|---|---:|---|
| `document` | Required | The parsed document to split. |
| `chunk_size` | `1000` | Target maximum chunk size in characters. |
| `overlap` | `150` | Target overlap between consecutive chunks in characters. |

The initial configuration uses a target size of 1,000 characters and an overlap of 150 characters. These values are initial heuristics and may be tuned during later retrieval evaluation.

The function raises `ValueError` when `chunk_size` is not positive or when `overlap` is negative or greater than or equal to `chunk_size`.

Empty or whitespace-only documents produce an empty list of chunks. A short, non-empty document produces a single chunk.

### Splitting Strategy

The current implementation follows these rules:

1. Start with a text range up to the configured `chunk_size`.
2. Prefer a paragraph boundary (`\n\n`) when a suitable boundary is available.
3. Otherwise, prefer a sentence boundary when possible.
4. If no suitable boundary is found, use the configured size limit.
5. Move the next chunk's starting position to create overlap, adjusting the position to avoid splitting a word where possible.

The overlap helps preserve context between neighboring chunks. Chunk boundaries may vary depending on the text structure.

### DocumentChunk

Each generated `DocumentChunk` contains the following fields:

| Field | Type | Description |
|---|---|---|
| `text` | `str` | The text contained in the chunk. |
| `source_name` | `str` | The original document name. |
| `chunk_index` | `int` | Sequential, zero-based index of the chunk. |
| `page_numbers` | `list[int]` | PDF page or PPTX slide numbers intersecting the chunk. |
| `start_char` | `int` | Start offset in the original document text, inclusive. |
| `end_char` | `int` | End offset in the original document text, exclusive. |
| `metadata` | `dict[str, str]` | Includes file_type and, for PPTX, reference_kind=slide. |

Character offsets use Python string indexing. They identify the chunk's range in the original document text; whitespace trimming can affect the exact range, so offset behavior is covered by tests.

The `page_numbers` field allows a chunk spanning multiple PDF pages to reference all corresponding pages. DOCX, TXT and Markdown leave this list empty. PPTX uses original slide numbers and the source response labels them with reference_kind=slide.

### Limitations

- Chunk sizes and overlap are measured in characters, not tokens.
- OCR for scanned documents is not implemented by the parsers.
- Page references depend on the page-level information supplied by the parser.
- Chunking parameters have not yet been tuned through retrieval-quality benchmarks.

## 6. Error Handling

Parsers return an empty ParsedDocument for a valid file without extractable
text. PDF pages and PPTX slides remain available even when blank. Chunking
returns no chunks, and RAGApplication rejects ingestion with empty_document
before calling the embedding model.

DocumentParseError extends ValueError to preserve existing exception handling.
It provides code and a safe message. The original exception is chained for
developer diagnostics. Missing files retain FileNotFoundError. Parser
messages omit full filesystem paths. RAGApplication maps read/parse failures
to its existing document_read_failed public error.

| Condition | Parser behavior |
| --- | --- |
| Missing file or non-file path | FileNotFoundError |
| Invalid path argument type | DocumentParseError, invalid_input |
| Wrong extension | DocumentParseError, unsupported_format |
| Corrupt office/PDF data or read failure | DocumentParseError, read_failed |
| Encrypted PDF | DocumentParseError, encrypted_document |
| Invalid Markdown UTF-8 | DocumentParseError, invalid_encoding |
| NUL bytes in TXT or Markdown | DocumentParseError, invalid_text |
| Unsupported format at RAG ingestion | RAGOperationError, unsupported_format |
| Empty or image-only extracted content at ingestion | RAGOperationError, empty_document |

TXT retains UTF-8, CP1251 and CP1252 fallbacks. Arbitrary binary content
without NUL bytes can sometimes decode as a legacy code page. Upload MIME
and content validation remain Backend responsibilities. DOCX blank table
rows are preserved in non-empty documents to avoid shifting existing
citation offsets. An entirely empty table document produces empty text.

## 7. Automated Tests

Existing parser/chunking regressions are in tests/. Expanded format and ingestion tests are in rag_tests/test_document_formats.py.

| Test file | Coverage |
|---|---|
| `test_pdf_parser.py` | PDF text extraction, page numbers, missing files, and invalid extensions. |
| `test_docx_parser.py` | Paragraphs, tables, metadata, missing files, and invalid extensions. |
| `test_txt_parser.py` | UTF-8 text, CP1251 decoding, missing files, and invalid extensions. |
| `test_parsers.py` | Consistency of the unified document representation across parsers. |
| `test_chunking.py` | Empty and short documents, splitting, parameter validation, offsets, sequential indices, text coverage, and PDF page references. |

Run the complete test suite from the project root:

```bash
python -m pytest -q
```

All tests should pass before changes are merged.


## Backend and Frontend integration

The RAGApplication parser map accepts .pptx and .md. HTTP upload and UI
support require coordination with Participants A and C.

Participant A needs to extend app/api/routes/document.py extension and MIME
validation, inspect Office ZIP members to distinguish word/ from ppt/, add
new parser selection in app/services/ingest.py, and migrate the documents
file_type database constraint. The current constraint accepts pdf/docx/txt.
PPTX uses application/vnd.openxmlformats-officedocument.presentationml.presentation.
Markdown MIME policy should account for text/markdown and permitted text/plain
uploads while retaining content validation and upload size restrictions.

Participant C needs to extend materials.js allowed extensions and the upload
input accept attribute, plus display slide labels using reference_kind.
The existing download authorization remains Backend-owned.
