# DanDi Bot

**A market research interface connecting a Flutter application to Python AI workflows.**

Built by [Daniel Dornelles Avramidis](https://github.com/danielzoa), an independent developer from Brazil.

[Run locally](#run-locally) · [Architecture](docs/ARCHITECTURE_FOR_AI.md) · [Web deployment](docs/CLOUDFLARE_PAGES.md) · [Contributing](CONTRIBUTING.md) · [Português](#em-português)

## What the project explores

DanDi Bot brings market browsing, a simulated portfolio, financial chat, and agent analysis into one interface. The Flutter frontend connects to a FastAPI bridge, a lightweight financial chat graph, and the separate [TradingAgents](https://github.com/TauricResearch/TradingAgents) framework.

The project includes mock data and fallback responses. A working interface or an `ok` health response does not establish that live quotes or a model-backed analysis are available.

## Main components

| Component | Responsibility |
|---|---|
| Flutter application | Screens, market browsing, chat, simulated portfolio, local history |
| `api_server.py` | FastAPI bridge, analysis jobs, news, diagnostics |
| `financial_chat_graph.py` | Financial chat with analyst roles and synthesis |
| TradingAgents | Upstream multi-agent research and debate framework |
| `brazil_*_service.py`, `brapi_fundamentals_service.py` | Brazilian market context and supporting data |

The standard analysis screen and the full TradingAgents workflow use different paths. See [the architecture reference](docs/ARCHITECTURE_FOR_AI.md) before changing their behavior.

## Run locally

### 1. Get the source

```bash
git clone https://github.com/danielzoa/dandi-bot.git
cd dandi-bot
```

Use a Flutter SDK compatible with `pubspec.yaml`, Python compatible with the selected backend dependencies, and Git.

### 2. Explore the frontend

```bash
flutter pub get
flutter run -d chrome
```

For Windows desktop development on Windows:

```bash
flutter run -d windows
```

Mock and fallback paths are included. Live market data depends on external services, and model-backed features require provider configuration.

### 3. Start the Python backend

From the repository root:

```bash
python -m venv .venv
```

Activate it:

```powershell
# Windows PowerShell
.\.venv\Scripts\Activate.ps1
```

```bash
# macOS / Linux
source .venv/bin/activate
```

Then install the tracked backend dependencies and start the tracked bridge:

```bash
python -m pip install -r backend_requirements.txt
python -m uvicorn api_server:app --host 127.0.0.1 --port 8000
```

The dependency file installs TradingAgents from its upstream Git repository. That upstream version can change independently of this project.

- Health: http://127.0.0.1:8000/api/health
- Interactive API documentation: http://127.0.0.1:8000/docs
- Diagnostics: http://127.0.0.1:8000/api/diagnostics

Check both backend reachability and provider configuration before describing a feature as connected. The health endpoint also exposes whether TradingAgents imported successfully.

`SETUP_BACKEND.bat` is an alternative Windows setup flow that clones TradingAgents separately and copies bridge files into that directory. The tracked root files remain the source of truth.

### 4. Configure provider-backed features

For lightweight financial chat, configure `GOOGLE_API_KEY` or `GEMINI_API_KEY` in the backend environment or a local `.env` before startup. Other TradingAgents workflows use the credentials required by the selected upstream provider.

Keep API credentials out of Git, screenshots, and browser build variables. Provider requests may incur charges under your own API plan; local mock responses do not establish that a provider is connected.

For a frontend targeting a specific backend:

```bash
flutter run -d chrome --dart-define=DANDI_BACKEND_URL=http://127.0.0.1:8000
```

The repository's documented web destination is [dandi-bot.pages.dev](https://dandi-bot.pages.dev/). Availability and connected-provider behavior must be verified separately.

## Development checks

From the repository root, with the respective dependencies installed:

```bash
flutter analyze
flutter test
python -m unittest discover -s python_tests
```

These are validation commands, not a claim that this checkout has passed them.

For builds and hosting configuration, see [Cloudflare Pages notes](docs/CLOUDFLARE_PAGES.md). The Python backend requires a separate Python runtime; a static frontend deployment alone does not host FastAPI.

## Repository map

| Path | Purpose |
|---|---|
| `lib/screens/` | User-facing screens |
| `lib/services/` | State, APIs, market data, storage, and fallback logic |
| `lib/models/` | Shared domain models |
| `lib/mock/` | Local demonstration data |
| `api_server.py` | Tracked backend entry point |
| `python_tests/` and `test/` | Python and Flutter tests |
| `functions/` | Web edge integrations |
| `docs/` | Architecture and deployment references |

## Next improvements

- Add real screenshots with their connected or demo mode identified.
- Record a reproducible setup and test result for a specific commit.
- Document live-data sources and timestamps in demonstration material.
- Review the Windows setup script against the root-based backend flow.
- Resolve the existing license documentation gap.

## License and credits

The existing project README declared **MIT License**. A standalone license text is not currently included; this documentation update does not change the licensing terms or establish licensing completeness. Upstream dependencies retain their own licenses.

Credits: [TradingAgents](https://github.com/TauricResearch/TradingAgents), Flutter, FastAPI, and the libraries listed in the dependency manifests.

## Em português

DanDi Bot reúne consulta de mercados, carteira simulada, chat financeiro e fluxos de análise com agentes. O projeto usa Flutter no frontend e FastAPI no backend, com integração ao TradingAgents.

A interface inclui dados e respostas de demonstração quando serviços estão indisponíveis. As instruções acima distinguem a exploração do frontend, a conexão do backend e os recursos que dependem de provedores externos. O foco é pesquisa e simulação.
