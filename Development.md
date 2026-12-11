## Project structure

Lexia follows the shared Luna layout (see the Visia README):

- `mcp/app/core/` - configuration, `schemas.py` (document types, extraction schemas, business rules), and domain models.
- `mcp/app/data/` - the Neo4j graph (`graph.py`: connection, constraints, full-text and vector indexes), `facts.py` (extracted details to linked facts and back), repositories, and document storage.
- `mcp/app/integrations/` - `parsing.py` (Docling), `ollama.py` (native Ollama model for Pydantic AI), `extraction.py` (classification and extraction agents), and `remote.py` (SSRF-guarded document sources), `embeddings.py` (Sentia embeddings), `drive.py` (Google Drive sign-in and client), and `gmail.py` (Gmail sign-in and client).
- `mcp/app/services/` - use cases (`application.py`), semantic search and answers (`semantic.py`), PDF handling and previews (`documents.py`), ZIP downloads, upload links, and `imports.py` (bulk import jobs and their queue).
- `mcp/app/transport/` - MCP tools, HTTP routes, bearer authentication, and branding.
- `ui/` - the React app in `web/` and its Starlette gateway; `documents.py` renders pages with PDFium.

Run the backend tests in the built image:

```sh
docker compose build mcp
docker compose run --rm --no-deps mcp sh -c "cd tests && python -m unittest"
```

The tests use in-memory repositories, a parser that reads the PDF text layer,
and scripted model replies, so they need neither the graph, Docling's models,
nor Ollama.

## Development workflow

```sh
docker compose up --build --watch
```

UI changes sync into the running container; MCP changes sync and restart the
MCP service; requirement or Dockerfile changes rebuild.

The icons in `mcp/app/assets/` and `ui/assets/lunalexia_logo.png` are
placeholders drawn to match the Luna style; replace them with final artwork at
the same file names and sizes.

## Code quality

[Luna Sentia's SonarQube](https://github.com/pranjallk1995/Luna_Sentia/wiki/Operations#sonarqube-code-quality)
analyses this repository as the project `luna-lexia`: each night, and through GitHub Actions on every push to `main`
(`.github/workflows/sonar-scan.yml`, which calls Sentia's shared workflow). Each analysis runs the tests under coverage
in the app's own images first, so the dashboard shows test coverage beside bugs, vulnerabilities and code smells. Run
it by hand from the **Actions** tab, or locally with `./Luna_Sentia/luna.sh sonar lexia`.

