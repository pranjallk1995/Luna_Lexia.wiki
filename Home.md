![Docker required](https://img.shields.io/badge/Docker-required-2496ED?logo=docker&logoColor=white)
![Docker Compose v2](https://img.shields.io/badge/Docker_Compose-v2-2496ED?logo=docker&logoColor=white)
![Python 3.12](https://img.shields.io/badge/Python-3.12-3776AB?logo=python&logoColor=white)
![Luna Sentia required](https://img.shields.io/badge/Luna_Sentia-required-111111?logo=ollama&logoColor=white)
![PostgreSQL in Luna Sentia](https://img.shields.io/badge/PostgreSQL-in_Luna_Sentia-4169E1?logo=postgresql&logoColor=white)
![Docling included](https://img.shields.io/badge/Docling-included-5A3FC0)
![NVIDIA GPU optional](https://img.shields.io/badge/NVIDIA_GPU-optional-76B900?logo=nvidia&logoColor=white)
![Status: usable](https://img.shields.io/badge/Status-usable-2EA043)

## Store, read, and search your financial documents with LLMs

> **Work in progress:** Luna Lexia is a local-first and desktop-first document store under active development.

Luna Lexia is the document counterpart of [Luna Visia](https://github.com/pranjallk1995/Luna_Visia):
a private vault for payslips, Form 16s, bank statements, tax proofs, and other
personal finance documents. Every upload is read with
[Docling](https://github.com/docling-project/docling) (text, OCR, tables), which
ships inside Lexia's image with its models, so there is nothing to install; it uses
an NVIDIA GPU when there is one and the CPU otherwise. Each document is then
classified by a local model served by [Luna Sentia](https://github.com/pranjallk1995/Luna_Sentia),
and its type-specific details are extracted into validated Pydantic schemas.
Business rules then check the details, such as net pay against gross pay minus
deductions, and flag anything that needs a person to review it.

The extracted details are what [Luna Fiora](https://github.com/pranjallk1995/Luna_Fiora)
needs to prepare tax-filing supporting documents and track finances, in the
same way Luna Vita uses Luna Visia. MCP tools let any assistant list, search,
read, download, upload, rename, correct, and delete documents.

<p align="center">
  <img src="https://github.com/pranjallk1995/Luna_Lexia/raw/main/docs/assets/luna-lexia-gallery.png" alt="Luna Lexia's document gallery with type, financial-year, and review tags" width="900">
</p>

The Streamlit interface lets you upload, search, view, favorite, hide, and
correct documents; each card shows the document type, financial year, size, and
tags, and anything that needs review is flagged.

<p align="center">
  <img src="https://github.com/pranjallk1995/Luna_Lexia/raw/main/docs/assets/luna-lexia-chatgpt-mcp.png" alt="ChatGPT using Luna Lexia's MCP tools to copy a landlord's PAN into every rental agreement, beside the document in Lexia (names, identifiers, amounts, dates, places, and addresses blurred)" width="900">
</p>

Any assistant connected over MCP works on the same library. Here ChatGPT, asked
to copy the owner's PAN from one rental agreement into the others, corrects the
extracted details of all five agreements; their review warnings clear, and the
original PDFs are untouched. Personal details in the screenshot are blurred.

> **Requires Luna Sentia, running and healthy:** Luna Lexia keeps its data in Luna Sentia's PostgreSQL (`luna-sentia-db`) and joins Sentia's `luna_sentia_network`; it has no database of its own. Start [Luna Sentia](https://github.com/pranjallk1995/Luna_Sentia) first and wait until its `postgres` and `ollama` services report healthy, as described under [Start](https://github.com/pranjallk1995/Luna_Lexia/wiki/Getting-Started#start). Sentia also serves the model: Lexia uses `qwen3-vl:8b-instruct` by default, which Sentia pulls with its other models.

## Web UI

The Streamlit UI mirrors Visia: grid and list galleries with search,
favorites, sign-in-gated hidden documents, downloads, renames, and deletion.
Cards show the top of the first page, the document type, financial year, page
count, and a `needs review` badge. The document dialog shows the pages beside
the editable title, summary, and tags; review flags with a **Mark reviewed**
button; an editable table of extracted fields; and re-extraction with a chosen
type. The upload dialog accepts many files at once with a PDF password and an
optional document type, and its **Google Drive** tab connects Drive, imports a
folder, follows recent jobs (refreshing every few seconds with a progress bar,
elapsed time, and the file being read), retries failed files, and retries
locked PDFs with a password. It accepts PDFs, photos, and Word and Excel files.

## In this wiki

- [Getting Started](https://github.com/pranjallk1995/Luna_Lexia/wiki/Getting-Started)
- [Architecture](https://github.com/pranjallk1995/Luna_Lexia/wiki/Architecture)
- [MCP tools](https://github.com/pranjallk1995/Luna_Lexia/wiki/MCP-Tools)
- [Development](https://github.com/pranjallk1995/Luna_Lexia/wiki/Development)
