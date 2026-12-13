## How a document is processed

```text
Upload (UI, MCP tool, upload link, or HTTP API)
  -> convert    a Word or Excel file becomes a PDF (LibreOffice), stored as that PDF
  -> unlock     a password-protected PDF is opened with its password, or a saved one, and stored unlocked
  -> Docling    text layer, OCR for scanned pages, tables as Markdown, one entry per page
  -> classify   Pydantic AI agent: doc_type, title, summary, tags, confidence
  -> extract    Pydantic AI agent with the doc_type's schema as constrained JSON output
  -> validate   Pydantic schema checks (retried with the errors fed back to the model),
                then business rules that produce review flags
  -> store      file in the document volume; the document, its pages and its details as linked facts in the graph
```

Parsing through tagging runs in `mcp/app/services/pipeline.py`. When
extraction from the parsed text fails, or the document has no readable text,
extraction is tried from page images; a document read that way is flagged for
review.

- **LibreOffice** (headless, in the backend image) converts Word (DOCX, DOC)
  and Excel (XLSX, XLS) files to PDF, the way Drive exports Google Docs and
  Sheets, so they are previewed, read, and shown to the model like any PDF.
  Each sheet becomes one page, so wide sheets are not split. The file is
  stored as `<name>.pdf`; the conversion is reproducible, so uploading the same
  file again is reported as a duplicate. Password-protected Word and Excel
  files are refused with a request to save them without the password.
- **Docling** turns PDFs and photos into Markdown page by page, so scans become
  text (RapidOCR) and every page stays citable. If Docling fails, the PDF's own
  text layer is used so an upload is never lost. Docling pads table cells to
  align columns and repeats merged cells in every column they span; Lexia
  strips both, which shrank a Form 16 from 152,852 to 23,621 characters, so all
  its pages now fit in the text the model reads. Docling runs in its own process,
  which exits after `GPU_MODEL_IDLE_SECONDS` (120) unused, so the GPU is fully free
  again for Luna Sentia's resident chat model.
- **Pydantic AI** runs two agents on Luna Sentia's model. A schema violation is
  sent back to the model with the validation errors for another attempt.
  Lexia talks to Ollama's native `/api/chat` endpoint through a small adapter
  (`mcp/app/integrations/ollama.py`): Ollama's OpenAI-compatible endpoint
  ignores per-request options and would cap every request at a 4,096-token
  context, too small for a multi-page Form 16.
- **Review flags** come from business rules, not model retries, because asking a
  small model to make printed numbers agree invites it to invent them. Flagged
  documents carry the `needs review` tag until the details are corrected or
  marked reviewed.

Fields are nullable: a value that is not printed stays `null` and is never
guessed. Validators accept the formats Indian documents print (`1,23,456.00`,
`31/03/2025`, `FY 2024-2025`, masked PANs) and normalize them. Dates are copied
from the document as printed and parsed by the schema, which proved far more
reliable than asking a 7B model to reformat them.

## Document types

| `doc_type` | Examples | Key details extracted | Business rules |
| --- | --- | --- | --- |
| `payslip` | Monthly salary slip | Employer, employee, PAN, UAN, pay period, earnings and deduction lines, gross, deductions, TDS, PF, net pay | Gross − deductions = net pay; lines add up to totals; valid PAN |
| `form_16` | Form 16 Part A and B | Employer TAN/PAN, employee PAN, AY/FY, regime, quarterly TDS, salary under 17(1)–(3), section 10 exemptions, standard deduction, Chapter VI-A deductions, taxable income, tax, cess, net tax payable | Quarterly TDS = total; salary head and tax computations add up; AY follows FY; employee PAN present |
| `tax_statement` | Form 26AS, AIS, TIS, yearly tax computation sheets | TDS entries by deductor and section, TCS, advance and self-assessment tax, reported salary, interest, dividends; computed income and tax | TDS entries add up to the total |
| `itr_acknowledgement` | ITR-V, return summary | ITR form, AY, acknowledgement number, filing date and section, income, tax paid, refund or balance | Not both a refund and tax due |
| `bank_statement` | Savings or current account statement | Bank, holder, account (last 4), IFSC, period, opening and closing balance, totals, interest, up to 100 transactions | Opening + credits − debits = closing; running balance per transaction; dates within the period |
| `credit_card_statement` | Card bill | Issuer, card (last 4), statement and due dates, total and minimum due, credit limit, up to 100 transactions | Minimum due ≤ total due; due date after statement date |
| `invoice` | Invoices, receipts, utility and telecom bills | Vendor and GSTIN, invoice number and date, category, line items, CGST/SGST/IGST, total, payment status | Subtotal − discount + tax = total; GST parts = total tax; lines = subtotal |
| `rent_receipt` | HRA rent receipts | Landlord and PAN, tenant, address, period, monthly rent, amount | Landlord PAN required above ₹1,00,000 annual rent |
| `investment_proof` | 80C/80D/80G proofs: insurance, ELSS, PPF, NPS, tuition, donations | Kind, section, provider, policy or account, payment date, amount, eligible deduction | — |
| `loan_statement` | Loan agreements, sanction letters, repayment schedules, interest certificates | Lender, borrowers, loan type, agreement date, amount, rate, tenure, EMI and its first and last dates, principal and interest paid, outstanding | EMIs × tenure cover the loan amount |
| `capital_gains_statement` | Broker, AMC, CAMS, or KFintech gains statement | FY, short- and long-term gains, entries by security | Short + long term = total gain |
| `identity_document` | PAN, Aadhaar, passport, licence, voter ID | Holder, number, date of birth, issue and expiry dates | Not expired |
| `offer_letter` | Job offers | Employer, designation, location, offer and joining dates, annual CTC, fixed and variable pay, bonuses, stock grant, CTC components, probation, notice period | Components add up to the CTC; joining after the offer |
| `employment_letter` | Appointment, experience, relieving, service certificate, resignation, promotion, increment letters | Letter kind, employer, employee and ID, designation, employment dates, reason, revised CTC, signatory | — |
| `resume` | Resumes and CVs | Name, contact details, headline, experience years, roles (employer, title, months), education, skills, certifications, links | — |
| `educational_certificate` | Degrees, marksheets, transcripts, SSC/HSC certificates, leaving certificates, hall tickets, score cards | Kind, holder, institution, board or university, program, semester, seat number, result, CGPA, percentage, issue date | Percentage within 0–100; CGPA within its scale; a degree has no semester |
| `recognition` | Awards, appreciation, recommendations, course certificates | Kind, title, recipient, organization, author, date, period | — |
| `rental_agreement` | Lease or leave-and-licence agreements | Landlord and PAN, tenants, address, term, lock-in, rent, maintenance, deposit, escalation, registration | Landlord PAN required above ₹1,00,000 annual rent |
| `insurance_policy` | Health, life, motor, home, travel policy schedules | Kind, insurer, policy number, policyholder, insured, nominee, period, sum insured, IDV, vehicle, premium and GST | Premium + GST = total; policy not lapsed; a policy naming a vehicle is a motor policy |
| `vehicle_registration` | Vehicle RC | Registration number, owner, class, maker, model, fuel, chassis and engine numbers, validity, RTO, financier | Registration not expired |
| `bank_account_proof` | Cancelled cheques, cheque books, passbook front pages, bank letters | Bank, holder, account (last 4), type, IFSC, MICR, branch | Valid IFSC |
| `provident_fund_document` | UAN card, PF Form 11 and Form 2, EPS and gratuity forms, PF passbook | Kind, member, UAN, PF account, establishment, joining date, nominees and shares, balances | Nominee shares total 100%; passbooks show a balance |
| `legal_document` | Legal notices, NDAs, contracts, affidavits, powers of attorney, court orders | Kind, parties, advocate, date, reference, subject, demands, deadline, amount claimed, effective dates | — |
| `health_report` | Lab test reports: blood tests, full-body check-ups, lipid, thyroid, liver, kidney, vitamin, hormone, and urine panels | Lab, patient, age, gender, patient ID, package, samples, collection and report dates, status, every result (panel, test, value or text, unit, printed range and its limits, printed flag, method, an earlier value it prints), pending tests | Up to 250 results, read in batches; a test printed in the doctor summary and again on its page is one row; results present; report after collection; a printed flag agrees with its range; a range's lower limit below its upper |
| `consultation_summary` | Doctor's visit summaries (outpatient, follow-up, teleconsultation) and prescriptions | Hospital, doctor, specialty, date, visit type, patient ID, complaints, diagnoses, history, vitals (heart rate, blood pressure, temperature, breathing rate, SpO2, height, weight, BMI), each medicine (name, drug, strength, form, dose schedule such as 0-0-0-1, frequency, timing, route, duration, start date), tests ordered now and for the next visit, advice, follow-up | Blood pressure in the right order; BMI matches height and weight; follow-up after the visit; SpO2 plausible. The patient's phone and address are not extracted |
| `medical_record` | Medical and fitness certificates, discharge summaries, hospital bills | Kind, patient, provider, doctor, date, purpose, findings, fitness, amount paid | — |
| `other` | Anything else, such as onboarding and verification forms and cover letters | Issuer, recipient, date, reference, key amounts and dates | — |

Every type also gets generic checks: `*_from` dates before `*_to` dates, PAN,
TAN, GSTIN, and IFSC formats, and the type's key amount being present (for
types where every such document has one). Identity, education, career, legal,
medical, health report, consultation, vehicle, PF, and bank-proof documents are not given a financial year
from their dates, so a 2017 marksheet is not tagged `fy 2017-18`. The
full JSON schema of each type is available from `list_document_types` and
`GET /api/document-types`. Schemas live in `mcp/app/core/schemas.py`; bump
`SCHEMA_VERSION` after changing one so `start_reanalysis` re-extracts older
records.

Each record also stores indexed key facts: `financial_year` (the Indian
April–March year, from the document's own FY, its AY minus one, or its date),
`document_date`, `issuer`, and `primary_amount` (net pay, total TDS, closing
balance, invoice total, and so on). Every document is tagged with its type and
`fy 2024-25`-style year.

## Luna Fiora integration

Fiora reads Lexia over the shared Docker network with the private
`LUNALEXIA_API_TOKEN`, the same way Vita reads Visia's catalog. Document metadata
holds PANs and salaries, so **every metadata route requires the token and names
the person** whose documents to read:

```sh
curl -H "Authorization: Bearer $LUNALEXIA_API_TOKEN" -H "X-Luna-User: <user id>" \
  "http://luna-lexia-mcp:8000/api/metadata?doc_type=payslip&doc_type=form_16&financial_year=2024-25"
```

| Route | Purpose |
| --- | --- |
| `GET /api/metadata?doc_type=…&financial_year=…` | Visible documents with their `extracted` details and `review_flags` (repeat `doc_type` for several) |
| `GET /api/document-types` | Every type with its field schema |
| `GET /api/documents/{name}` | One document's full record and file properties |
| `GET /api/documents/{name}/text?first_page=&last_page=` | Parsed Markdown per page |
| `GET /api/public/documents/{document_id}` | The original file, by immutable ID (open, unguessable link) |

Treat documents with `review_flags` as unconfirmed, and read `null` fields as
"not printed", not zero. Store the immutable `document_id` (or `public_url`)
rather than the filename when linking a Fiora record to its supporting document.

## Luna Vita integration

Luna Vita's **Health reports** page and its `get_health_reports` and `get_lab_test_trend`
tools show the person's lab reports: each result against the range its report prints, how
it moved since the last report, and the PDF itself. Upload a lab report here (or import it
from Gmail or Drive); it is read as a `health_report`, and Vita shows it at once. Nothing is
copied into Vita: it reads Lexia over the shared network with `LUNALEXIA_API_TOKEN`, like
Fiora, and only these three routes:

| Route | Purpose |
| --- | --- |
| `GET /api/metadata?doc_type=health_report` | The person's visible health reports with their `extracted` results and `review_flags` |
| `GET /api/public/documents/{document_id}` | A report's PDF, which Vita's backend passes to its own page |
| `GET /api/lab-tests` | What each of the person's tests measures, by test key, which Vita shows when a test is opened |

Opening a test in Vita says what it measures. When a health report is stored, the local
model (`DOCUMENT_MODEL`) writes one or two plain sentences for each test it has not explained
before: what the test measures and why it is checked, with no ranges, advice, or reading of
anyone's results. Only test names reach the model. It runs in the background, so uploads
never wait for it, and on start for reports stored earlier. Tests match across reports by
their key, as Vita matches them. An assistant can review them with `list_lab_tests` and
write better ones with `explain_lab_tests`; the model never overwrites an assistant's.

Set the same `LUNALEXIA_API_TOKEN` in `Luna_Vita/.env` as here. Upgrading from 2.2 or earlier: lab
reports stored before 2.3.0 are `medical_record`s; re-extract each with `doc_type`
`health_report` (or run `start_reanalysis`, since `SCHEMA_VERSION` is now 3) so Vita sees them.

## Luna ecosystem

![Luna ecosystem architecture](https://github.com/pranjallk1995/Luna_Lexia/raw/main/docs/luna-ecosystem.svg)

<!-- luna-models:start -->
**Which app uses which model.** All of them run on Luna Sentia, which keeps Socia's chat model on the GPU and lets the others visit; see its [Models](https://github.com/pranjallk1995/Luna_Sentia/wiki/Architecture#models) and [Changing a model](https://github.com/pranjallk1995/Luna_Sentia/wiki/Architecture#changing-a-model).

| Model | Served by | Used by | Before changing it |
| --- | --- | --- | --- |
| `huihui_ai/qwen3-vl-abliterated:8b-instruct` (Qwen3-VL 8B, uncensored) | Ollama, at 16k context for every app; in Socia's chat model's place while Luna looks at a photo | Lexia (`DOCUMENT_MODEL`), Visia (`VISION_MODEL`), Vibia (`CAPTION_MODEL`), Fiora (`OLLAMA_MODEL`), Socia's photo replies (`LUNASOCIA_VISION_MODEL`) | `model_checks/check_model.py`, then Lexia's, Visia's and Vibia's `model_evaluations/` and Socia's cat game |
| `huihui_ai/qwen3-abliterated:8b` (Qwen3 8B, uncensored) | Ollama, resident at `SENTIA_RESIDENT_CONTEXT` | Socia's chat (`LUNASOCIA_CHAT_MODEL`) | `model_checks/check_model.py --context 8192`, then Socia's `model_evaluations/` |
| `qwen3-embedding:0.6b` (Qwen3-Embedding 0.6B) | Ollama, resident beside Socia's chat model (1 GB, at 4k) | Lexia's semantic search and Scientia's search (`EMBEDDING_MODEL` in each); what Socia remembers by herself, and the lines of her memory a message is about (`LUNASOCIA_EMBED_MODEL`) | Re-embed with Lexia's `reindex_semantic_search`; train Socia's neurons again (her notebook 03, Part B) |
| Qwen-Image 2.1 Turbo (4-bit text encoder, int8 diffusion model) | Sentia's imagegen (diffusers), GPU, one picture at a time | Socia's pictures of Luna; pictures drawn on request in Vita (food), Vibia (covers), Visia (new images) and Scientia (entries) | A few pictures by hand |
| SigLIP 2 (`google/siglip2-base-patch16-224`) | Visia itself, GPU only | Visia's meaning search | Pinned in Visia's image; `backfill_metadata` re-embeds |
| CLAP (`laion/clap-htsat-unfused`) | Vibia itself, GPU or CPU | Vibia's listening and search | Pinned in Vibia's image; every track is heard again |
| Docling (layout, tables, OCR) | Lexia itself, GPU or CPU | Lexia's page reading | Pinned in Lexia's image |
| Whisper `large-v3-turbo`, Kokoro 82M | Socia itself, GPU (about 1.5 GB, and 0.2 GB for CUDA, loaded at start) or CPU | Socia's voice messages and Luna's voice (`LUNASOCIA_STT_MODEL`, `LUNASOCIA_TTS_VOICE`, `LUNASOCIA_VOICE_DEVICE`) | Listen to a few replies; downloaded on first use |
| InsightFace `buffalo_l` (SCRFD, ArcFace) | Socia itself, GPU (about 0.4 GB, loaded with the vision model for a photo) or CPU | Whose faces are in a photo, Luna's or the owner's, told to her vision model | Socia's `model_evaluations/self_recognition.py`; non-commercial licence |
<!-- luna-models:end -->

Every Luna app but Luna Socia is a React UI plus a FastMCP service on Luna Sentia's
`luna_sentia_network`; Socia, the owner's chat with Luna, is one service with no MCP
server of its own. Each app's data lives in Sentia's PostgreSQL (Lexia's documents and their extracted details in
Sentia's Neo4j graph), people sign in through Sentia's
`auth`, and model calls go through Sentia's model monitor, which times each one, samples
the GPU and keeps Socia's chat model resident, to its Ollama. Socia's pictures come from
Sentia's image service (Qwen-Image 2.1 with diffusers), which takes turns with Ollama on the GPU. Visia's SigLIP 2, Vibia's CLAP
and Lexia's Docling run inside those apps instead, each in a process that exits when idle.
Orange lines are Visia image URLs that other apps use: food images for Vita, room images
for Lumia, and cover art for Vibia. The rose line is lab reports: Vita reads the health reports Lexia stores,
with their results and PDFs, for its Health reports page. Grey dashed lines are planned: links into Fiora (tax
details from Lexia, transaction image and icon URLs from Visia). Luna Unia is the one home
for the other apps, on port 42069: it checks which Luna stacks are running and opens each
one with the shared sign-in. Luna Scientia keeps
chapters of AI conversations: a LangGraph workflow asks the assistant for each part over MCP, and
Sentia's embedding model makes them searchable by meaning. The purple line is the mood and beats of the track Vibia
plays, which Lumia's lights follow. The green line is Socia using the other apps' MCP tools (Scientia's not yet)
and Sentia's, as the owner: it signs in to them with OAuth like any MCP client, so Luna can
play music, dim the lights or find a photo from the chat.

## Semantic search and answers (RAG)

Lexia keeps an embedding index of every document in Luna Sentia's Neo4j graph
(a vector index on its passages), so assistants can retrieve the passages that answer a question
rather than whole documents.

```text
document -> passages -> embeddings (Sentia's EMBEDDING_MODEL) -> (:Passage) nodes (Neo4j vector index, HNSW)
question -> embedding + full-text query -> cosine similarity and text rank -> fused ranking -> passages
                                                                      ask_documents -> local model -> cited answer
```

- **Passages.** Each document gets one *overview* passage (title, type, issuer,
  financial year, summary, and every extracted field) plus each page's parsed
  text in windows of about 1,200 characters overlapping by 200, cut at line
  breaks, with table padding removed. Each passage is embedded with a line
  naming its document and page, so it keeps its context.
- **Embeddings.** `EMBEDDING_MODEL` (`qwen3-embedding:0.6b`, 1,024 dimensions,
  pulled by Sentia) turns passages into unit-length vectors. Questions are
  embedded with a one-line retrieval instruction, as the model expects.
- **Indexing.** A background worker embeds any document whose title, summary,
  extracted details, or text changed, within about 10 seconds of an upload or
  edit; uploads never wait for it. Changing `EMBEDDING_DIMENSIONS` rebuilds the
  index.
- **Similarity.** Passages are compared by **cosine similarity**, served by Neo4j's
  **HNSW** approximate-nearest-neighbour vector index (`passage_embedding`, cosine), which
  scores `(1 + cos) / 2`; Lexia reports the cosine itself. Type and year filters, and hidden
  documents, are applied to the passages it returns.
- **Hybrid ranking.** The default `hybrid` mode also ranks passages with
  Neo4j full-text search (the `passage_text` Lucene index with the English analyzer, matching any word of the
  question), then fuses both lists with **Reciprocal Rank Fusion**: a passage
  scores `1 / (60 + rank)` in each list it appears in, and the sums decide the
  order. Meaning-based matching finds "tax deducted" in a Form 16; the text side
  keeps exact identifiers such as a PAN or policy number.
- **Answers.** `ask_documents` gives the best passages, numbered, to the local
  `DOCUMENT_MODEL` and asks for an answer that cites them as `[n]`, names the
  document and period of each figure, and says when the answer is not there.
  `cited` reports whether it did. A 7B model can still misread tables, so an
  assistant that can read passages itself should prefer
  `semantic_search_documents`.
- **Privacy.** Hidden documents are never searched, and everything, embedding
  and answering included, runs locally in Luna Sentia.

## Models

| Part | Model | Where it runs | Before changing it |
| --- | --- | --- | --- |
| Document analysis, statement rows, cited answers, and password hints from emails | `DOCUMENT_MODEL` (default `huihui_ai/qwen3-vl-abliterated:8b-instruct`), 16k context | Sentia's Ollama, on the GPU | Compare it on every stored document with [`model_evaluations/`](https://github.com/pranjallk1995/Luna_Lexia/blob/main/model_evaluations/README.md) |
| Semantic search | `EMBEDDING_MODEL` (default `qwen3-embedding:0.6b`) | Sentia's Ollama | Re-embed every document with `reindex_semantic_search` |
| Reading pages | Docling's layout, table-structure and OCR (RapidOCR) models | Here, on the GPU when there is room, otherwise the CPU | Pinned in the image; compare with `model_evaluations/` like a code change |

Every model served by Sentia must be in its `SENTIA_MODELS`; Sentia's
[Changing a model](https://github.com/pranjallk1995/Luna_Sentia/wiki/Architecture#changing-a-model) lists every check to run first.

## The model outside Ollama

Besides the models it calls through Ollama, Luna Lexia runs one of its own, inside its
backend: Docling, whose layout, table-structure, and OCR models read each document's pages before Qwen3-VL sees them. It uses the GPU while there is room and moves to the CPU when the GPU is short. Semantic search embeds through Ollama (`qwen3-embedding`), so the monitor already times that part.

Its calls never pass through [Luna Sentia's model monitor](https://github.com/pranjallk1995/Luna_Sentia/wiki/Architecture#model-monitor), so the app counts them itself: whether the model is
loaded and on which device, its calls, failures, and busy time since the app started,
and the GPU memory this process holds (from torch, since WSL cannot split VRAM by
process). `GET /api/models` reports them, for the owner only, and the monitor's **Inside
the apps** card asks every ten seconds.

## Users and separate storage

Each person signs in with Google and has their own space in Luna Lexia: their nodes in Luna Sentia's graph, each carrying their id as `user` (with a `(:User {id})` node for their settings), and the folder `u_<id>` in the `luna_lexia_document_data` volume. It is created the first time they use the app. The owner adds, disables, and deletes people at Luna Sentia's `/admin`, and can hide this app from everyone else there; see [Users and separate storage](https://github.com/pranjallk1995/Luna_Sentia/wiki/Architecture#users-and-separate-storage).

### Connecting an MCP client

Add `https://<your lexia MCP host>/mcp` to your client, such as Claude or ChatGPT, as a custom connector using OAuth. The client signs you in with Google and shows an approval page; check the return address, then allow it. Its tools then act only on your data. A request without a valid token gets 401.

Each person connects their own Google Drive and Gmail, and import jobs, re-analysis, and semantic search run separately for each. Drive and Gmail access need Google's approval: while the Google client's consent screen is in Testing, add each person as a test user. Deleting someone removes their documents, public links, and stored Drive and Gmail tokens here; they revoke the access itself in their Google account.

In the code, `mcp/app/core/tenancy.py` holds who the current request or job acts for, `Graph.tenants` in `mcp/app/data/graph.py` marks and removes each person's data in the graph, every query names the person as `$user`, and `mcp/app/transport/luna_mcp.py` checks connector tokens and the private token on `/api/` routes. Code that does not say who it acts for raises `NoUserError` rather than reading anyone's data.

## Telling copies apart

A PDF downloaded twice (a statement fetched again, a report re-exported) usually differs in its bytes, by a
timestamp or an ID in its metadata, while its text is the same. Each document keeps the fingerprint of its text
layer (`text_fingerprint`): a SHA-256 of its words with case and spacing evened out, from 200 characters of text up
(`core/copies.py`). A new document matching a stored one by bytes or by fingerprint is the same document:
`check_document_exists` says so, and the companion route does not store it again. A scan or photo has no text
layer, so only identical bytes count for it. Re-reading a document never moves it between visible and hidden.

## Data model

### Graph diagram

Every person's data is in Luna Sentia's Neo4j graph (`luna-sentia-graph`), where Lexia signs in as `lunalexia`.
Neo4j Community holds one database, so every node carries the person it belongs to as `user`, and every query
names it. A document's extracted details are not a JSON column but facts: the details are a node labelled
`Fact` and its schema class, and each row inside them (a card transaction, a pay line, a lab result) is a node of
its own, linked to shared nodes such as the counterparty or the lab test, so questions across documents are short
queries. The API still returns the same extracted JSON (`mcp/app/data/facts.py` converts both ways).

```mermaid
flowchart LR
    Document -- PAGE --> Page
    Document -- PASSAGE --> Passage
    Document -- ISSUED_BY --> Organization
    Document -- IN_YEAR --> FinancialYear
    Document -- DETAILS --> Details["Fact: the document's details"]
    Details -- TRANSACTIONS --> CardTransaction["Fact: CardTransaction"]
    CardTransaction -- WITH --> Counterparty
    Details -- "EARNINGS, DEDUCTIONS" --> LineItem["Fact: LineItem"]
    Details -- COMPONENTS --> SalaryComponent["Fact: SalaryComponent"]
    Details -- ENTRIES --> CapitalGainEntry["Fact: CapitalGainEntry"]
    Details -- QUARTERLY_TDS --> TDSQuarter["Fact: TDSQuarter"]
    Details -- CHAPTER_VIA_DEDUCTIONS --> SectionDeduction["Fact: SectionDeduction"]
    Details -- RESULTS --> LabResult["Fact: LabResult"]
    LabResult -- OF_TEST --> LabTest
    Details -- MEDICATIONS --> Medication["Fact: Medication"]
    ImportJob -- ITEM --> ImportItem
```

| Node | Holds |
| --- | --- |
| `Document` | Name, title, summary, type, tags, financial year, date, issuer, flags, hidden and favorite, the model and schema version that read it, and its full-text search fields |
| `Page`, `Passage` | Each page's parsed text; each passage's text and embedding, for semantic search |
| `Fact` | Extracted details and their rows, labelled with their schema class |
| `Counterparty`, `Organization`, `FinancialYear`, `LabTest` | Shared by every document of one person: who a payment was with, who issued a document, a year, a test with its explanation |
| `SavedPassword`, `Connection` | PDF passwords and Drive and Gmail tokens, encrypted |
| `ImportJob`, `ImportItem` | Drive and Gmail imports and the files in them |
| `User` | Who has data here, and their settings (public base URL, counters) |

Uniqueness is per person (for example `(user, name)` on `Document`, `(user, key)` on `Counterparty`); indexes and
the full-text and vector indexes are created when the backend starts (`mcp/app/data/graph.py`).

For example, the payees one person pays most often:

```cypher
MATCH (t:CardTransaction {user: 'owner'})-[:WITH]->(c:Counterparty)
RETURN c.name, count(t) AS payments, sum(t.amount) AS total ORDER BY payments DESC LIMIT 10
```
