# Document Processing

## 1. Overview

The document processing layer extracts text from educational materials
and converts it into a unified representation for subsequent RAG
components.

Supported formats:

-   **PDF** --- text extraction with page number preservation.
-   **DOCX** --- text extraction from paragraphs and tables.
-   **TXT** --- plain text extraction with encoding fallback.

All parsers return a common `ParsedDocument` object. Parsed documents
can then be split into smaller chunks for downstream retrieval and
question answering.

## 2. Architecture

The document processing layer consists of format-specific parsers,
shared data structures, and a chunking module.

  -----------------------------------------------------------------------
  File                                Responsibility
  ----------------------------------- -----------------------------------
  `base.py`                           Defines common document data
                                      structures and the parser
                                      interface.

  `pdf.py`                            Extracts text from PDF files and
                                      preserves page boundaries.

  `docx.py`                           Extracts text from Word paragraphs
                                      and tables.

  `txt.py`                            Reads text files using supported
                                      encoding fallbacks.

  `chunking.py`                       Splits parsed documents into
                                      overlapping text chunks and
                                      preserves source references.
  -----------------------------------------------------------------------

Parser implementation directory: `app/rag/parsers/`.

Chunking implementation: `app/rag/chunking.py`.

## 3. Unified Document Representation

The shared data structures are defined in `app/rag/parsers/base.py`.

### ParsedDocument

`ParsedDocument` is the common representation returned by all parsers.

  -----------------------------------------------------------------------
  Field                   Type                    Description
  ----------------------- ----------------------- -----------------------
  `text`                  `str`                   Extracted document
                                                  text.

  `source_name`           `str`                   Original file name.

  `file_type`             `str`                   Source format: PDF,
                                                  DOCX, or TXT.

  `pages`                 `list[ParsedPage]`      Page-level text when
                                                  page boundaries are
                                                  available.

  `metadata`              `dict[str, str]`        Additional document
                                                  information.
  -----------------------------------------------------------------------

### ParsedPage

`ParsedPage` stores the page number, starting at 1, and the text
extracted from that page. Page-level information can support source page
references in RAG answers and document chunks.

### DocumentParser

`DocumentParser` is a Python `Protocol` defining the common parser
interface. Its `parse` method accepts a file path and returns a
`ParsedDocument`.

## 4. Format-Specific Processing

### PDF

**Implementation:** `app/rag/parsers/pdf.py`\
**Library:** PyMuPDF (`pymupdf`)

The PDF parser validates the file path and extension, rejects encrypted
PDFs, extracts text from each page, and preserves page numbers.
Non-empty page text is combined into the full document text. The total
page count is stored in metadata.

OCR for scanned PDFs is not implemented.

### DOCX

**Implementation:** `app/rag/parsers/docx.py`\
**Library:** `python-docx`

The DOCX parser validates the file path and extension, opens the Word
document, and extracts non-empty paragraphs and table contents. Table
cell values are joined into readable text. Paragraph and table counts
are stored in metadata.

Images, embedded objects, and OCR are not processed.

### TXT

**Implementation:** `app/rag/parsers/txt.py`\
**Standard library:** `pathlib`

The TXT parser validates the file path and extension, reads the file as
bytes, and attempts decoding in the following order:

1.  `utf-8-sig`
2.  `cp1251`
3.  `cp1252`

Leading and trailing whitespace is removed, and the selected encoding is
stored in metadata.

Different encodings may decode the same byte sequence differently.
Therefore, successful decoding does not always guarantee correct
character interpretation.

## 5. Document Chunking

**Implementation:** `app/rag/chunking.py`\
**Main function:** `chunk_document()`\
**Data model:** `DocumentChunk`

### Purpose

Document chunking splits a parsed document into smaller text segments
that can be processed independently by downstream RAG components. Chunks
retain references to their original source so retrieved information can
be traced back to the document.

### Chunking Parameters

The `chunk_document()` function accepts the following parameters:

  ------------------------------------------------------------------------
  Parameter                                  Default Description
  --------------------- ---------------------------- ---------------------
  `document`                                Required The parsed document
                                                     to split.

  `chunk_size`                                `1000` Target maximum chunk
                                                     size in characters.

  `overlap`                                    `150` Target overlap
                                                     between consecutive
                                                     chunks in characters.
  ------------------------------------------------------------------------

The initial configuration uses a target size of 1,000 characters and an
overlap of 150 characters. These values are initial heuristics and may
be tuned during later retrieval evaluation.

The function raises `ValueError` when `chunk_size` is not positive or
when `overlap` is negative or greater than or equal to `chunk_size`.

Empty or whitespace-only documents produce an empty list of chunks. A
short, non-empty document produces a single chunk.

### Splitting Strategy

The current implementation follows these rules:

1.  Start with a text range up to the configured `chunk_size`.
2.  Prefer a paragraph boundary (`\n\n`) when a suitable boundary is
    available.
3.  Otherwise, prefer a sentence boundary when possible.
4.  If no suitable boundary is found, use the configured size limit.
5.  Move the next chunk's starting position backwards to create overlap,
    adjusting the position to avoid splitting a word where possible.

The overlap helps preserve context between neighboring chunks. Chunk
boundaries may vary depending on the text structure.

### DocumentChunk

Each generated `DocumentChunk` contains the following fields:

  -----------------------------------------------------------------------
  Field                   Type                    Description
  ----------------------- ----------------------- -----------------------
  `text`                  `str`                   The text contained in
                                                  the chunk.

  `source_name`           `str`                   The original document
                                                  name.

  `chunk_index`           `int`                   Sequential, zero-based
                                                  index of the chunk.

  `page_numbers`          `list[int]`             PDF page numbers
                                                  intersecting the chunk,
                                                  when page information
                                                  is available.

  `start_char`            `int`                   Start offset in the
                                                  original document text,
                                                  inclusive.

  `end_char`              `int`                   End offset in the
                                                  original document text,
                                                  exclusive.

  `metadata`              `dict[str, str]`        Additional chunk
                                                  information, currently
                                                  including `file_type`.
  -----------------------------------------------------------------------

Character offsets use Python string indexing. The intended invariant is:

`document.text[chunk.start_char:chunk.end_char] == chunk.text`

The `page_numbers` field allows a chunk spanning multiple PDF pages to
reference all corresponding pages. For DOCX and TXT files, page
references may be unavailable.

### Limitations

-   Chunk sizes and overlap are measured in characters, not tokens.
-   OCR for scanned documents is not implemented by the parsers.
-   Page references depend on the page-level information supplied by the
    parser.
-   Chunking parameters have not yet been tuned through
    retrieval-quality benchmarks.

## 6. Error Handling

  -----------------------------------------------------------------------
  Condition                           Behavior
  ----------------------------------- -----------------------------------
  File does not exist                 Raises `FileNotFoundError`.

  File extension does not match the   Raises `ValueError`.
  parser                              

  PDF is encrypted                    Raises `ValueError`.

  DOCX cannot be opened               Raises `ValueError`.

  TXT cannot be decoded using the     Raises `ValueError`.
  supported encodings                 

  `chunk_size` is not positive        Raises `ValueError`.

  `overlap` is negative or greater    Raises `ValueError`.
  than or equal to `chunk_size`       
  -----------------------------------------------------------------------

## 7. Automated Tests

Automated document processing and chunking tests are located in the root
`tests/` directory.

  -----------------------------------------------------------------------
  Test file                           Coverage
  ----------------------------------- -----------------------------------
  `test_pdf_parser.py`                PDF text extraction, page numbers,
                                      missing files, and invalid
                                      extensions.

  `test_docx_parser.py`               Paragraphs, tables, metadata,
                                      missing files, and invalid
                                      extensions.

  `test_txt_parser.py`                UTF-8 text, CP1251 decoding,
                                      missing files, and invalid
                                      extensions.

  `test_parsers.py`                   Consistency of the unified document
                                      representation across parsers.

  `test_chunking.py`                  Empty and short documents,
                                      splitting, parameter validation,
                                      offsets, sequential indices, text
                                      coverage, and PDF page references.
  -----------------------------------------------------------------------

Run the complete test suite from the project root:

``` bash
python -m pytest -q
```

All tests should pass before changes are merged.

