# AGENTS.md

## Cursor Cloud specific instructions

KnowHub is a Python 3.12 CLI/library that compiles documents into a cross-confirmed knowledge graph. There is no server or GUI — the "application" is the `knowhub_cli.py` command-line tool. Dependencies are installed into a virtualenv at `venv/` by the startup update script.

Always invoke Python through the venv: `./venv/bin/python` (or activate with `source venv/bin/activate`). The `venv/`, `build/`, and `.env` paths are gitignored.

### Run the app (hello world, no API keys)
The `demo` LLM client returns canned output from two synthetic models, so the full compile → cross-confirm → export flow runs with zero credentials:

```bash
./venv/bin/python knowhub_cli.py examples/demo/prompt-customization.txt \
    --llm demo --export json --export cypher --export okf --out build/demo --verbose
```

Outputs land in `build/demo/` (`artifact.json`, `graph.cypher`, `okf/`). See `README.md` for the full CLI reference.

### Test
```bash
./venv/bin/python -m unittest discover tests
```
Tests use `StaticLLMClient` and need no network or API keys.

### Lint / build
There is no configured linter, formatter, or build step in this repo — do not assume one exists.

### Non-obvious gotchas
- `requirements.txt` is a fully pinned flat list (includes `streamlit`, `langchain`, `pandas`, etc.); install it as-is rather than cherry-picking. Not every listed package is exercised by the core CLI.
- The `unstructured` parser (`--parser unstructured`) imports `unstructured.partition.*` lazily inside `parse()`, and `unstructured` is NOT in `requirements.txt`. Use the default `plain-text` parser unless you separately install `unstructured`.
- Real extraction backends need credentials/services that are not required for the demo or tests: `--llm anthropic:*` needs `ANTHROPIC_API_KEY`; `--llm ollama:*` needs a running Ollama server; the Neo4j loader in `ingest/` needs `NEO4J_URI`/`NEO4J_USERNAME`/`NEO4J_PASSWORD`. Put these in `.env` (see `.env.example`, currently empty).
- Trustworthy runs require ≥2 LLM clients (`--min-support 2`); single-LLM runs are for testing only.
