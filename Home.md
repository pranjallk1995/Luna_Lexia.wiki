![Docker required](https://img.shields.io/badge/Docker-required-2496ED?logo=docker&logoColor=white)
![Docker Compose v2](https://img.shields.io/badge/Docker_Compose-v2-2496ED?logo=docker&logoColor=white)
![Python 3.12](https://img.shields.io/badge/Python-3.12-3776AB?logo=python&logoColor=white)
![Luna Sentia required](https://img.shields.io/badge/Luna_Sentia-required-111111?logo=ollama&logoColor=white)
![PostgreSQL in Luna Sentia](https://img.shields.io/badge/PostgreSQL-in_Luna_Sentia-4169E1?logo=postgresql&logoColor=white)
![Docling included](https://img.shields.io/badge/Docling-included-5A3FC0)
![NVIDIA GPU optional](https://img.shields.io/badge/NVIDIA_GPU-optional-76B900?logo=nvidia&logoColor=white)
![Status: v1.5](https://img.shields.io/badge/Status-v1.5-2EA043)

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
  <img src="https://github.com/pranjallk1995/Luna_Lexia/raw/main/docs/assets/luna-lexia-upload-gmail.png" alt="ChatGPT showing live Luna Lexia statistics beside Lexia's upload dialog, with tabs for this device, Google Drive, and Gmail (document previews, tags, and chat names blurred)" width="900">
</p>

The React interface lets you upload, search, view, favorite, hide, and
correct documents; each card shows the document type, financial year, size, and
tags, and anything that needs review is flagged. Documents can come from this
device, a Google Drive folder, or a Gmail search, which brings in matching
attachments in bulk; see [Gmail import](https://github.com/pranjallk1995/Luna_Lexia/wiki/Getting-Started#gmail-import). Document previews, tags, and
chat names in the screenshot are blurred.

<p align="center">
  <img src="https://github.com/pranjallk1995/Luna_Lexia/raw/main/docs/assets/luna-lexia-document-details.png" alt="An identity document open in Lexia, with its type, issuer, and extracted details beside it (all personal details covered)" width="900">
</p>

Opening a document shows it beside everything Lexia read from it: its title,
summary, tags, type, issuer, and each extracted field, all of which can be
corrected. Every personal detail in the screenshot is covered.

<p align="center">
  <img src="https://github.com/pranjallk1995/Luna_Lexia/raw/main/docs/assets/luna-lexia-llm-analytics.png" alt="ChatGPT building a report of income against credit card spending for the financial year from payslips and statements in Luna Lexia, beside the document gallery (amounts, document previews, tags, and chat names blurred)" width="900">
</p>

Any assistant connected over MCP works on the same library, and because every
document's details are structured, it can analyze across them. Asked for income
against credit card spending this financial year, ChatGPT finds the payslips and
card statements in Lexia and builds a monthly report across both cards, and flags
that its card figures still need checking against individual transactions. It can
correct them too: asked to copy the owner's PAN from one rental agreement into the
others, ChatGPT corrects the extracted details of all five agreements, and the
original PDFs are untouched. Amounts, document previews, tags, and chat names in
the screenshot are blurred.

> **Requires Luna Sentia, running and healthy:** Luna Lexia keeps its data in Luna Sentia's PostgreSQL (`luna-sentia-db`) and joins Sentia's `luna_sentia_network`; it has no database of its own. Start [Luna Sentia](https://github.com/pranjallk1995/Luna_Sentia) first and wait until its `postgres` and `ollama` services report healthy, as described under [Start](https://github.com/pranjallk1995/Luna_Lexia/wiki/Getting-Started#start). Sentia also serves the model: Lexia uses `huihui_ai/qwen3-vl-abliterated:8b-instruct` by default, which Sentia pulls with its other models.

## Web UI

The React UI mirrors Visia: grid and list galleries with search,
favorites, hidden documents behind your [hidden-items PIN](https://github.com/pranjallk1995/Luna_Sentia#hidden-items-pin), downloads, renames, and deletion.
Cards show the top of the first page, the document type, financial year, page
count, and a `needs review` badge. The document dialog shows the pages beside
the editable title, summary, and tags; review flags with a **Mark reviewed**
button; an editable table of extracted fields; and re-extraction with a chosen
type. The upload dialog accepts many files at once with a PDF password and an
optional document type, and its **Google Drive** tab connects Drive, imports a
folder, follows recent jobs (refreshing every few seconds with a progress bar,
elapsed time, and the file being read), retries failed files, and retries
locked PDFs with a password. Its **Gmail** tab connects Gmail, previews a search,
and imports what it finds, with recent jobs shown the same way. Its **Saved passwords** item keeps the
passwords of locked PDFs (a card statement's, a payslip's), tried by themselves on every locked upload
or import. It accepts PDFs, photos, and Word and Excel files.

**Select** picks many documents across pages and searches: click, shift-click a range,
or **Select all**. A bar then favorites, unfavorites, hides, restores, or deletes them
together, or edits them together: add and remove tags, find and replace text in
summaries, give them all one summary, or mark the ones that need review as reviewed.
Documents that could not be changed are reported and stay selected. These requests send
at most 100 documents each to `POST /api/documents/delete`, `/api/documents/metadata`,
`/api/hidden/delete`, and `/api/hidden/documents/metadata`, and each document is applied
on its own: results come back under `removed` or `updated`, and per-document errors
under `failed`.

## In this wiki

- [Getting Started](https://github.com/pranjallk1995/Luna_Lexia/wiki/Getting-Started)
- [Architecture](https://github.com/pranjallk1995/Luna_Lexia/wiki/Architecture)
- [MCP tools](https://github.com/pranjallk1995/Luna_Lexia/wiki/MCP-Tools)
- [Development](https://github.com/pranjallk1995/Luna_Lexia/wiki/Development)
