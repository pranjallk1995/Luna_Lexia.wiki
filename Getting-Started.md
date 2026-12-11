## Quickstart

On one machine you need no `.env`. Clone Lexia beside [Luna Sentia](https://github.com/pranjallk1995/Luna_Sentia),
which runs its database, models, and sign-in, then start both:

```sh
git clone https://github.com/pranjallk1995/Luna_Sentia.git
git clone https://github.com/pranjallk1995/Luna_Lexia.git
./Luna_Sentia/luna.sh start lexia
```

`start` pulls the release images, starts Sentia and waits until it is healthy, then starts
Lexia. Once both are up, it deletes the images their new ones replaced. Open
<http://localhost:18501> and sign in as Sentia's owner with one click. To run your
local code instead, use `./Luna_Sentia/luna.sh start --build lexia`. Before giving Lexia a
public address, set your own secrets as described in [Start](https://github.com/pranjallk1995/Luna_Lexia/wiki/Getting-Started#start). Every option of
`luna.sh` is in [Start everything](https://github.com/pranjallk1995/Luna_Sentia/wiki/Getting-Started#start-everything).

<p align="center">
  <a href="https://github.com/pranjallk1995/Luna_Sentia/blob/main/assets/luna-sh-demo.mp4"><img src="https://raw.githubusercontent.com/pranjallk1995/Luna_Sentia/main/assets/luna-sh-demo.webp" alt="A terminal running luna.sh: starting Sentia and every app, showing one app's containers, stopping and starting Lumia alone, listing every app's containers, then watching Lumia while a saved file syncs and restarts its UI" width="900"></a>
</p>

<p align="center"><em>Start everything, check one app, stop and start it alone, list every app, then
develop with <code>--watch</code>. Select it for the sharper video.</em></p>

## Releases

Each release is on the [Releases page](https://github.com/pranjallk1995/Luna_Lexia/releases), with what changed and how to
upgrade. The `docker-compose.yaml` on `main` names the images of the latest release, so
`git pull`, then `./Luna_Sentia/luna.sh start`, updates to it. When a release needs a newer
Luna Sentia, its notes say so: upgrade Sentia first. The release of every Luna app is
listed in [Luna Sentia's Releases](https://github.com/pranjallk1995/Luna_Sentia#releases).

## Start

Start [Luna Sentia](https://github.com/pranjallk1995/Luna_Sentia) first and wait until it is healthy. Sentia runs
the Neo4j graph that holds Lexia's data (Lexia signs in as its own user, `lunalexia`), serves the models,
and creates the shared `luna_sentia_network` every Luna app joins. Lexia has no
database of its own: started before Sentia is healthy, it cannot reach its
data and keeps restarting until it can.

```sh
cd ../Luna_Sentia
docker compose up -d --wait postgres graph ollama adminer
docker compose run --rm postgres-init
docker compose run --rm graph-init      # creates Lexia's graph user, lunalexia
docker compose ps                       # postgres, graph and ollama must show (healthy)
```

See [Is Sentia healthy?](https://github.com/pranjallk1995/Luna_Sentia/wiki/Getting-Started#is-sentia-healthy) if they do not.
Or start Sentia and every app in order with `../luna.sh start` (Lexia is part
of the default app list).

A fresh clone needs no `.env`: `luna.sh start` runs Lexia with localhost defaults, where only Luna Sentia's owner may use it and the UI-to-backend token is `lunalexia-dev-token-for-localhost-only`. Set your own values before giving it a public (https) address; `luna.sh start` refuses a public app that still uses the default token. Changing the token later disconnects Google Drive, as described below.

To change them, create a private `.env` from `.env.example`:

```dotenv
# Lexia's user on Sentia's graph; must equal LUNALEXIA_GRAPH_PASSWORD in Luna_Sentia/.env
GRAPH_PASSWORD=replace-with-a-private-graph-password
DOCUMENT_MODEL=huihui_ai/qwen3-vl-abliterated:8b-instruct
PAGE_IMAGES_WITH_TEXT=true
DOCLING_DEVICE=auto
LUNALEXIA_PUBLIC_BASE_URL=
LUNALEXIA_API_TOKEN=replace-with-a-random-value-of-at-least-32-characters
LUNALEXIA_ALLOWED_EMAILS=*
MCP_PUBLIC_URL=http://localhost:18001
```

`LUNALEXIA_API_TOKEN` is a shared secret between the UI, the MCP server, and
peer apps such as Fiora. Generate it with `openssl rand -hex 32`.
`LUNALEXIA_PUBLIC_BASE_URL` is optional: without it documents have no
`public_url`, and ZIP download and upload links are unavailable; set it (here or
with the `set_public_base_url` tool) to the public HTTPS origin of the MCP server
to enable them.

### Sign-in

Lexia signs people in through Luna Sentia's single sign-on: one Google sign-in at
Sentia opens every Luna app, and **Sign out** in any app signs out of all of them.
Lexia's UI needs no Google client of its own. Set in `.env`:

- `LUNA_SSO_URL`: Sentia's public sign-on address (`SENTIA_AUTH_PUBLIC_URL` in
  Sentia's `.env`), for example `https://auth.lunaapps.fyi`.
- `LUNA_SSO_INTERNAL_URL`: `http://luna-sentia-auth:8000`, where Lexia checks
  sessions over `luna_sentia_network`.
- `LUNALEXIA_ALLOWED_EMAILS`: who may use Lexia among the people with a Luna account: blank
  (the default) for Sentia's owner only, `*` for everyone, or a comma-separated list. The owner always may. Checked after Sentia confirms who is signed in.

Sentia's auth service must be healthy before Lexia can sign anyone in; see
[Single sign-on](https://github.com/pranjallk1995/Luna_Sentia/wiki/Architecture#single-sign-on) for its setup.

Start Luna Lexia:

```sh
docker compose up --build
```

The first build downloads PyTorch for CUDA 13.0 and Docling's layout, table, and
OCR models, and LibreOffice for Word and Excel files, into the image (about
12.3 GB), so uploads never wait on downloads and
parsing works without internet access.

- UI: <http://127.0.0.1:18501>
- Service health: <http://127.0.0.1:18001/health>
- MCP endpoint: <http://127.0.0.1:18001/mcp> (clients sign in; see Connecting an MCP client)

| Setting | Default |
| --- | --- |
| Graph | Luna Sentia's Neo4j, `bolt://luna-sentia-graph:7687` (`GRAPH_URL`) |
| Username | `lunalexia` (`GRAPH_USER`) |
| Password | `lunalexia-dev` (`GRAPH_PASSWORD`) |

Analysis takes about 10–40 seconds per document, almost all of it the two model
calls to Sentia; Docling parses a page in well under a second on the GPU. Explore the graph in
[Neo4j Browser in Luna Sentia](https://github.com/pranjallk1995/Luna_Sentia/wiki/Operations#graph-ui) at
<http://localhost:19474>; every node carries the person it belongs to as `user`, for example
`MATCH (d:Document {user: 'owner'}) RETURN d.title, d.doc_type`.

### Upgrading from Lexia 2.x

Lexia 2.x kept its data in Sentia's PostgreSQL (`lunalexia`). Upgrade Sentia first (it brings the graph), then copy
the data into the graph once, from the running MCP container (PostgreSQL is only read; document IDs, and so public
links, are kept, and current embeddings are copied rather than made again):

```sh
docker exec <luna_lexia_mcp container> sh -c 'pip install -q "psycopg[binary]" && \
  POSTGRES_URL=postgresql://lunalexia:<LUNALEXIA_DB_PASSWORD>@luna-sentia-db:5432/lunalexia \
  PYTHONPATH=/workspace/mcp python scripts/postgres_to_graph.py'
```

A person who already has documents in the graph is skipped; `--fresh` empties the graph first.

### Documents from Luna Socia

`LUNALEXIA_COMPANION_TOKEN` (at least 32 characters, e.g. from `openssl rand -hex 32`) lets Luna Socia add the
documents the owner sends in its chat, and nothing else: it cannot list, read or change Lexia's documents. Set the
same value in `Luna_Socia/.env`; blank turns the route off. Socia sends `POST /api/companion/documents` with the
file as `content_base64`, an optional `name`, and `hidden` (true unless the owner asked for the library). A hidden
document goes straight into the hidden documents and is answered with its name, title and type only, never a link.
The same document already on that side (identical, or the same PDF saved again) comes back as `"duplicate"`.

### GPU parsing (optional)

A GPU is not required: without one, Docling parses on the CPU. The MCP service is
given the GPU (`gpus: all`), and Docling runs its layout,
table, and OCR models there. `DOCLING_DEVICE` selects the device: `auto` (the
default) uses a CUDA GPU when one is visible and the CPU otherwise, while `cuda`
or `cpu` force one. On an RTX 5070, a scanned page takes about 0.4 s instead of
2 s on the CPU and a text PDF about 15 times less. Docling's loaded models keep
about 0.5 GB of GPU memory, and a scanned document briefly needs about 1.1 GB more.
On a machine without an NVIDIA GPU, remove `gpus: all` from the `mcp` service;
parsing then runs on the CPU.

Docling gives way to the GPU's other users: Sentia's Ollama,
[Luna Visia](https://github.com/pranjallk1995/Luna_Visia)'s SigLIP 2, and
[Luna Vibia](https://github.com/pranjallk1995/Luna_Vibia)'s CLAP. It reads a document
on the CPU whenever the GPU has less than 2 GB free (`DOCLING_GPU_MIN_FREE_MB` in
`mcp/app/core/config.py`), and reads it again on the CPU if the GPU runs out of
memory partway. After every document it releases its working memory, so only its
models stay on the GPU.

### Model and context

`DOCUMENT_MODEL` (`huihui_ai/qwen3-vl-abliterated:8b-instruct`) must be listed in Sentia's `SENTIA_MODELS`.
Use the `-instruct` tag: plain `qwen3-vl:8b` is the thinking variant, which
reasons at length before every reply and ignores Lexia's JSON schema while it does.
Lexia asks Ollama for a 16,384-token context per request (`context_tokens` in
`mcp/app/core/config.py`) and sends at most 24,000 characters of document text.
With `PAGE_IMAGES_WITH_TEXT=true` (the default), images of the first three pages
go beside that text, so the model sees which label each value is printed under;
set it to `false` for faster, text-only analysis. Visia and Fiora use the same
model, so Ollama keeps one model loaded for all three apps.

A PAN, TAN, GSTIN, or IFSC that does not have its official format is sent back
to the model once to be re-read; if it is still malformed, the document keeps it
and is flagged for review.

Before changing `DOCUMENT_MODEL`, compare the new model with the current one on
every stored document: [`model_evaluations/`](https://github.com/pranjallk1995/Luna_Lexia/blob/main/model_evaluations/README.md) runs both
without writing to the database and scores grounding in the text, filled fields,
identifier formats, review flags, crashes and time. The full list of checks is in
Sentia's [Changing a model](https://github.com/pranjallk1995/Luna_Sentia/wiki/Architecture#changing-a-model).

### Long statements

One reply cannot hold a statement with many rows: a mutual fund capital gains
report with 88 trades needs about 12,000 tokens, beyond both the reply limit and
the context. Capital gains, bank, credit card, and tax statements and invoices
name their row list (`ROWS_FIELD`). When a document has more than
`EXTRACTION_ROWS_PER_CALL` (25) rows, the summary fields are read from the text
with the rows left out (plus the page images), then the rows are read 25 at a
time with their column header and merged. Rows come from Docling's tables or,
when it finds more of them, from the PDF's text layer, since Docling can merge
the rows of a dense table while a text layer prints one line per row. Any
amount the model returns that is not printed in its row (a per-unit gain it
worked out, say) is cleared, and capital gains statements are flagged when
their rows do not add up to the printed total (or to short- plus long-term
gains when no total is printed).

### Overlapping parsing with the model

Ollama runs one Qwen3-VL request at a time, so Lexia keeps the model busy
instead: re-analysis and bulk imports prepare the next document (download,
Docling, page images) on a background thread while the current one waits on the
model (`DocumentPipeline.prefetch`). Drive downloads still run one at a time,
because the Drive client is not thread-safe.

### Google Drive import

Drive import needs a Google OAuth client, set as `GOOGLE_CLIENT_ID` and
`GOOGLE_CLIENT_SECRET` in `.env`; Sentia's sign-on client works. In Google Cloud,
on that client's project:
1. Enable the **Google Drive API**.
2. Add `<MCP_PUBLIC_URL>/api/drive/callback` to the client's redirect URIs.
3. Set the consent screen to **In production** (in *Testing*, Google expires the token after 7 days).

Then choose **Upload → Google Drive → Connect Google Drive**. If Google later ends the
sign-in, Lexia says so and offers **Reconnect Google Drive**; your documents stay. Changing
`LUNALEXIA_API_TOKEN` disconnects Drive.

### Gmail import

Gmail import loads every attachment of the mails a search finds, such as all your ICICI
credit card statements. It uses the same Google client as Drive, with a separate sign-in
that asks only for `gmail.readonly`. On that client's project:

1. Enable the **Gmail API**, and add the `gmail.readonly` scope to the consent screen.
2. Add `<MCP_PUBLIC_URL>/api/gmail/callback` to the client's redirect URIs.

Then choose **Upload → Gmail → Connect Gmail**, type a
[Gmail search](https://support.google.com/mail/answer/7190) such as
`from:icicibank.com "credit card" statement`, check it with **Preview**, and choose
**Import all**. Only PDFs, images, and Word and Excel files that were attached are imported, not images embedded in
the mail, and a statement sent only as a link is not found. Files imported before are skipped.

A locked PDF is tried with, in order: the password you gave, your saved passwords (below),
any password that already opened a file in this job, and what the local model works out from that mail. Banks usually
give a rule rather than the password, so add the details it needs, such as your name, date of
birth, and card's last digits. Each candidate is also tried in upper and lower case, and the
model is only asked when the mail mentions a password. Files still locked are reported as `needs_password`; import again with
better details, or enter the password on the job.

Your details and the job's passwords stay in memory for the length of the job. They are not
stored or logged, so a job a restart cuts off reports its remaining locked files as
`needs_password`. Mail is untrusted, so the model has no tools and its answers are only tried against that one PDF:
a mail that fools it just leaves the PDF locked. Everything runs on Luna Sentia's local model.

### Saved passwords for locked PDFs

Banks and employers lock each month's statement or payslip with the same password. Save it
once under **Upload → Saved passwords** (a label such as "HDFC card statement", the password,
and the document type it opens), or ask ChatGPT or Claude to save it with
`save_document_password`. From then on, every locked PDF you upload or import is tried with the
saved passwords before you are asked for one:

1. the password given with the upload, if any;
2. the saved passwords for the document type the upload names (`doc_type`, such as
   `credit_card_statement` when you tell ChatGPT it is your card statement);
3. every other saved password, the ones that opened a PDF lately first.

The reply names the saved password that worked (`opened_with_saved_password`), never the
password. When none opens it, the upload fails saying how many were tried, so the assistant
or the page asks you for it and can save it for next time. Passwords are stored encrypted in
your own database schema, with the key Lexia derives from its API token (like the Google
sign-ins), and are listed only by label; a new API token makes them unreadable, so save them
again after changing it.

On that page, each saved password can be shown (it closes by itself after a minute), edited
(label, document type, or a new password; an empty password keeps the old one), or deleted.
Each of these asks for your Luna PIN, the same one that unlocks hidden documents. The UI
gateway checks it with Luna Sentia every time, so Sentia's lockout after wrong guesses applies,
and confirming one does not unlock hidden documents. The MCP tools never return a password.

### How bulk imports run and resume

Drive folder imports, Gmail searches, and bulk uploads become background jobs in
`mcp/app/services/imports.py`, run one at a time because Docling and the model
share the GPU (the next file is downloaded and parsed while the current one is
analyzed; see [Overlapping parsing with the model](https://github.com/pranjallk1995/Luna_Lexia/wiki/Getting-Started#overlapping-parsing-with-the-model)). Each file is inspected (skipped if it was imported before and is
unchanged, or is not a PDF, image, or Word or Excel file), downloaded, uploaded through the normal
analysis pipeline, and recorded in `import_items` with its outcome and its
position in the job.

Resuming needs no extra machinery, because the database already holds the state:
- `import_jobs.request` stores what the job was asked to do. Once a Drive folder
  is listed, its file list replaces the request, so the folder is never listed twice.
- `import_items` records every finished file by position.

On startup, every job still `queued`, `listing`, or `running` is queued again,
oldest first. It skips each recorded position and starts over only the file that
was in progress; if that file's upload had already finished, duplicate detection
(by content hash) stops a second copy.

While a job runs, `import_jobs.current_item` and `current_started_at` name the
file in progress, so the UI and `get_import_job` can show it and how long it has
taken. When a job finishes, its stored request (which may hold Base64 uploads)
is cut down to the items of its `failed` files, or cleared if none failed; a
folder whose listing failed keeps its request. `retry_import_job` (or **Retry**
in the UI) queues those as a new job with their original type and password, and
marks the old job retried so it is not queued twice. Jobs that finished before
this keep only their recorded Drive file IDs and URLs, which are retried
without a forced type.

