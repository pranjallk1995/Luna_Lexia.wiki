## MCP tools

### Web UI

- `get_ui_link` - the link to open this app's web UI, to give the user; they sign in with their Luna account.
- **Web UI:** the **Sort** menu beside the search box orders the library by similarity (the default), when documents were added, their own date, title, file name, type, file size, or page count; the browser remembers the choice.

### Browse and read

- **Web UI:** the **Sort** menu beside the search box orders the library by similarity (the default), when documents were added, their own date, title, file name, type, file size, or page count; the browser remembers the choice.
- `sort_documents` - arrange the library: `order="similarity"` saves an order where neighbors are about alike things, by the cosine similarity of the mean of each document's passage embeddings, and new documents are slotted in beside their closest match; `order="newest"` clears it.
- `list_documents` - visible documents in the saved order or newest first, filterable by `doc_types` and `financial_year`, with `include_preview` for a sheet of first pages.
- `search_documents` - full-text search over filenames, titles, issuers, summaries, tags, and the parsed page text (including OCR), with tag, type, and year filters.
- `get_document` - one document's complete record: extracted details, key facts, review flags, confidence, and file properties.
- `list_document_data` - extracted details for many documents at once (up to 100), for tax filing and financial tracking.
- `read_document_text` - parsed Markdown of a page range, for details the schema does not cover.
- `list_document_types` - every type and its JSON schema.
- `get_vault_stats` - counts by type and financial year, documents needing review, failed extractions, sizes, formats, and top tags.
- `view_document` - one page rendered as an image (`page` is 1-based).
- `fetch_documents` - a numbered sheet of first pages for up to 20 documents, or `delivery="zip"` for a 24-hour download link to up to 200 originals.
- `get_document_url` - the public URL of one document.

### Add and change

- `upload_document` - add a PDF, PNG, JPEG, WebP, or Word or Excel file (stored as a PDF) from a chat attachment (`file`), `document_url`, or `content_base64`, with an optional `password` for protected PDFs and an optional `doc_type`. Names are corrected and deduplicated like Visia's.
- `check_document_exists` - whether a document is already stored, from the same one source as `upload_document`.
  `same` lists stored documents that are this one: the `identical file`, or the `same text, saved again` (a PDF
  downloaded again, whose bytes differ by a timestamp or an ID but whose text layer matches); `exists` is true when
  there is any. A scan or photo matches only an identical file. Only visible documents are checked.
- `add_document` - add a small document from Base64.
- `create_upload_link` - single-use HTTPS link for agents with a shell; accepts a `password` form field or query parameter.
- `save_document_password` / `list_document_passwords` / `forget_document_password` - the passwords tried on every locked PDF (see [Saved passwords](https://github.com/pranjallk1995/Luna_Lexia/wiki/Getting-Started#saved-passwords-for-locked-pdfs)); listed by label, never shown.
- `replace_document` - replace a document's file and re-analyze it.
- `reextract_document` - classify and extract again, optionally forcing a `doc_type`.
- `update_document_metadata` / `update_documents_metadata` - edit titles, summaries, and tags; correct `extracted` fields (validated against the type's schema, with key facts and review flags recomputed); `mark_reviewed=true` clears review flags once a person confirms the details.
- `rename_document` / `rename_documents` - rename while keeping the immutable ID and public URL.
- `set_favorite_documents`, `remove_document`, `remove_documents` (up to 100 at once, each reported on its own), `set_public_base_url`.

### Re-analysis after a model or schema change

Each record remembers the model (`analysis_model`) and `SCHEMA_VERSION` that
produced it. After changing `DOCUMENT_MODEL` or a schema, bring older records
up to date in the background:

- `preview_reanalysis` - the documents a run would analyze and why: not indexed, file changed, analyzed by another model, or an older schema version; narrow with `names` and `doc_types`, or add `include_current=true` to redo current ones too.
- `start_reanalysis` - run that selection one document at a time (about a minute each), keeping each document's stored type. Titles, summaries, tags, details, and review flags are replaced; favorites, hidden status, and public URLs are kept.
- `get_reanalysis_status` - done and remaining counts, the document in progress, failures, and documents whose new analysis has review flags.
- `stop_reanalysis` - stop after the document in progress.

A run keeps no state of its own: selection is by model and schema version, so
starting again after a stop or restart continues with the documents still left.

### Lab tests

- `list_lab_tests` - every test in the person's health reports with its panel, how many reports have it, `about` (what it measures, shown in Luna Vita when the test is opened), and `source`: `model` (the local model wrote it on upload), `assistant`, or null when none exists yet; `missing_only=true` lists only those without one.
- `explain_lab_tests` - save up to 200 `{"test_name", "about"}` explanations, one or two plain sentences each on what the test measures and why it is checked, with no ranges, advice, or reading of results. They replace the model's, and the model never overwrites them.

### Semantic search and answers

- `semantic_search_documents` - the passages that best answer a question, with document, title, page, cosine `similarity`, fused `score`, and which rankings matched; `mode` is `hybrid` (default), `semantic`, or `keyword`; filter by `doc_types` and `financial_year`.
- `ask_documents` - an answer from the local model using only the best passages, citing them as `[n]`, with the numbered `sources`.
- `get_semantic_index_status` - embedding model, documents indexed and pending, passage count, the similarity measure, and the last embedding error.
- `reindex_semantic_search` - embed some or all documents again (not needed after uploads or edits).

### Bulk import

- `google_drive_status` - whether Drive is configured and connected, and the connected account.
- `list_drive_folders` - subfolders of My Drive or of a `parent_id`.
- `import_drive_folder` - import a folder given as a link, ID, or exact name, optionally `recursive` and with a forced `doc_type`; returns a job.
- `gmail_status` - whether Gmail is configured and connected, and the connected account.
- `preview_gmail_import` - the first attachments a Gmail search finds, without importing them.
- `import_gmail` - import every attachment a Gmail search finds, with an optional forced `doc_type`, `password`, and `password_details` for locked PDFs; returns a job.
- `upload_documents` - bulk upload; each item has exactly one of `drive_file_id`, `gmail_attachment`, `document_url`, `content_base64`, or `file`, plus an optional `password` (use it to retry Drive or Gmail files reported as `needs_password`).
- `get_import_job` / `list_import_jobs` - progress, the file in progress, counts per outcome, and each file's result.
- `retry_import_job` - queue a finished job's failed files (or a folder whose listing failed) as a new job, once.

Hidden documents are never reachable through MCP tools. In the web UI they wait for
your [hidden-items PIN](https://github.com/pranjallk1995/Luna_Sentia/wiki/Architecture#hidden-items-pin): it unlocks them until you leave the tab or stay idle for 10 minutes,
and while they are locked their pages, thumbnails, and files are refused too.

**Select** picks many documents across pages and searches: click, shift-click a range,
or **Select all**. A bar then favorites, unfavorites, hides, restores, or deletes them
together, or edits them together: add and remove tags, find and replace text in
summaries, give them all one summary, or mark the ones that need review as reviewed.
Documents that could not be changed are reported and stay selected. These requests send
at most 100 documents each to `POST /api/documents/delete`, `/api/documents/metadata`,
`/api/hidden/delete`, and `/api/hidden/documents/metadata`, and each document is applied
on its own: results come back under `removed` or `updated`, and per-document errors
under `failed`.

