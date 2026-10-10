
# Document Processing

## 1. Overview

The document processing layer extracts text from educational materials and converts it into a unified representation for subsequent RAG components.

Supported formats:

- **PDF** — text extraction with page number preservation.
- **DOCX** — text extraction from paragraphs and tables.
- **TXT** — plain text extraction with encoding fallback.

All parsers return a common `ParsedDocument` object.

## 2. Architecture

The document processing layer consists of format-specific parsers and shared data structures.

| File | Responsibility |
|---|---|
| `base.py` | Defines common document data structures and the parser interface. |
| `pdf.py` | Extracts text from PDF files and preserves page boundaries. |
| `docx.py` | Extracts text from Word paragraphs and tables. |
| `txt.py` | Reads text files using supported encoding fallbacks. |

Implementation directory: `app/rag/parsers/`.

## 3. Unified Document Representation

The shared data structures are defined in `app/rag/parsers/base.py`.

### ParsedDocument

`ParsedDocument` is the common representation returned by all parsers.

| Field | Type | Description |
|---|---|---|
| `text` | `str` | Extracted document text. |
| `source_name` | `str` | Original file name. |
| `file_type` | `str` | Source format: PDF, DOCX, or TXT. |
| `pages` | `list[ParsedPage]` | Page-level text when page boundaries are available. |
| `metadata` | `dict[str, str]` | Additional document information. |

### ParsedPage

`ParsedPage` stores the page number, starting at 1, and the text extracted from that page. Page-level information can support source page references in future RAG answers.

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

## 5. Error Handling

| Condition | Behavior |
|---|---|
| File does not exist | Raises `FileNotFoundError`. |
| File extension does not match the parser | Raises `ValueError`. |
| PDF is encrypted | Raises `ValueError`. |
| DOCX cannot be opened | Raises `ValueError`. |
| TXT cannot be decoded using the supported encodings | Raises `ValueError`. |

## 6. Automated Tests

Automated document processing tests are located in the `tests/` directory.

| Test file | Coverage |
|---|---|
| `test_pdf_parser.py` | PDF text extraction, page numbers, missing files, and invalid extensions. |
| `test_docx_parser.py` | Paragraphs, tables, metadata, missing files, and invalid extensions. |
| `test_txt_parser.py` | UTF-8 text, CP1251 decoding, missing files, and invalid extensions. |
| `test_parsers.py` | Consistency of the unified document representation across all parsers. |

