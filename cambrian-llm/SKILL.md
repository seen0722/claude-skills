---
name: cambrian-llm
description: Use when working on AI analysis features, modifying LLM client code, debugging Cambrian connection issues, changing LLM provider settings, or touching Cambrian-related files (llm_client.py, settings.py Cambrian sections, test_cambrian.py). Also trigger when the user mentions Cambrian, LLM provider switching, internal AI gateway, or asks about how AI analysis connects to the backend.
---

# Cambrian LLM Integration

Cambrian is Pegatron's internal LLM Gateway. CTS Insight calls it via the OpenAI Python SDK (it exposes an OpenAI-compatible API). This skill covers the integration logic and rules — for deployment steps, see `docs/CAMBRIAN_LLM_DEPLOYMENT.md`.

## API Endpoints

| Method | Endpoint | Auth | Purpose |
|--------|----------|------|---------|
| POST | `/v1/chat/completions` | Bearer token | Chat inference (structured JSON response) |
| GET | `/assistant/llm_model` | Bearer token | List available models (returns `llm_list` array) |
| GET | `/health` | None | Health check |

### Base URL Auto-Suffix

`CambrianLLMClient.__init__` automatically appends `/v1` to the stored base URL before passing it to the OpenAI SDK. This matters because:
- The database and UI store the **bare** URL: `https://api.cambrian.pegatroncorp.com`
- The client transforms it to `https://api.cambrian.pegatroncorp.com/v1` for chat completions
- The model listing endpoint (`/assistant/llm_model`) uses the **original** URL without `/v1`

If you add new Cambrian API calls, decide which base URL form you need — the transformed one (for OpenAI-compatible endpoints) or the original one (for Cambrian-specific endpoints).

## Authentication & Security

- **Bearer token** on all API endpoints (except `/health`)
- Token is **Fernet-encrypted** before storage in SQLite (`backend/utils/encryption.py`)
- Decrypted at runtime via `encryption.decrypt()` in `get_llm_client()`
- **SSL verification disabled** (`httpx.Client(verify=False)`) — Cambrian uses self-signed certificates on the internal network. If this changes, the `--verify-ssl` flag in `scripts/test_cambrian.py` and the `INTERNAL_LLM_VERIFY_SSL` env var are already in place.

## Available Models

| Model | Use Case | Speed |
|-------|----------|-------|
| `LLAMA 3.3 70B` | High-quality analysis (default) | Slower |
| `LLAMA 3.1 8B Instruct` | Fast responses | Fast |
| `Qwen 2.5` | Chinese-optimized | Medium |

The model list is dynamic — fetched from `GET /assistant/llm_model` (response key: `llm_list`, each item has `name` and `description`). The default fallback is `LLAMA 3.3 70B`, hardcoded in both `CambrianLLMClient.__init__` and `get_llm_client()`.

## Client Architecture

### Strategy Pattern

All LLM providers implement the abstract `LLMClient` class (`backend/analysis/llm_client.py`):

```
LLMClient (ABC)
├── OpenAILLMClient    — OpenAI API (gpt-4o-mini)
├── InternalLLMClient  — Ollama/vLLM (self-hosted)
├── CambrianLLMClient  — Cambrian Gateway (this skill)
└── MockLLMClient      — Fallback when no provider is configured
```

Each client implements `analyze_failure(failure_text) -> dict` and `analyze_submission(failures_text) -> dict`.

### Factory: `get_llm_client()`

The factory reads `Settings.llm_provider` from the database and returns the appropriate client:

```
provider == "cambrian" → CambrianLLMClient(url, decrypted_token, model)
provider == "internal" → InternalLLMClient(url, model)
provider == "openai"   → OpenAILLMClient(api_key)
fallback               → MockLLMClient()
```

Fallback behavior: if decryption fails, or URL/token is missing, or any exception occurs → `MockLLMClient()`. Environment variables are only consulted as a last resort for OpenAI.

### Response Format

Both methods use `response_format={"type": "json_object"}` to enforce structured JSON.

**`analyze_failure()` returns:**
`root_cause`, `solution`, `ai_summary`, `severity` (Critical/High/Medium/Low), `category`, `confidence_score` (1-5), `suggested_assignment`

**`analyze_submission()` returns:**
`executive_summary`, `top_risks` (list), `recommendations` (list), `severity_score` (0-100)

On API error, both methods return a structured error dict (not exceptions) that preserves the expected JSON schema so downstream code doesn't break.

### Adding a New LLM Provider

If you need to add a new provider:
1. Create a new class extending `LLMClient` in `backend/analysis/llm_client.py`
2. Add a branch in `get_llm_client()` for the new provider name
3. Add the provider option to the validation in `backend/routers/settings.py` (line ~218)
4. Add corresponding DB columns in `backend/database/models.py` if needed
5. Update the settings UI in `backend/static/app.js` to show the new provider's config fields

## Configuration

### Priority: UI Settings > Environment Variables

`get_llm_client()` reads from the database first. Environment variables serve only as fallback for OpenAI.

### Environment Variables

| Variable | Default | Description |
|----------|---------|-------------|
| `LLM_PROVIDER` | `openai` | `openai` \| `internal` \| `cambrian` |
| `CAMBRIAN_URL` | `https://api.cambrian.pegatroncorp.com` | Gateway base URL |
| `CAMBRIAN_TOKEN` | — | API token |
| `CAMBRIAN_MODEL` | `LLAMA 3.3 70B` | Model name |

### Database Fields (`Settings` model)

| Column | Type | Default | Notes |
|--------|------|---------|-------|
| `llm_provider` | String | `"openai"` | `openai` \| `internal` \| `cambrian` |
| `cambrian_url` | String | `"https://api.cambrian.pegatroncorp.com"` | Gateway base URL |
| `cambrian_token` | String | nullable | Fernet-encrypted |
| `cambrian_model` | String | `"LLAMA 3.3 70B"` | Selected model |

## Testing & Diagnostics

### CLI Test Script

```bash
python scripts/test_cambrian.py --token YOUR_TOKEN
# Optional: --url URL  --model "MODEL NAME"  --verify-ssl
```

Runs 3 checks: HTTP connectivity + model listing, OpenAI client init, LLM inference on all discovered models.

### API Endpoints

| Endpoint | Method | Purpose |
|----------|--------|---------|
| `/api/settings/test-llm-connection` | POST | Test current provider connection |
| `/api/settings/list-cambrian-models` | GET | Fetch available models (params: `token`, `url`) |

### Settings UI Flow

1. User selects **Cambrian** provider, enters token
2. **Test Connection** → `POST /api/settings/test-llm-connection`
3. **Refresh Models** → `GET /api/settings/list-cambrian-models`
4. Select model from dropdown → save via `POST /api/settings/llm`

## Key Files

| File | What's There |
|------|-------------|
| `backend/analysis/llm_client.py` | `CambrianLLMClient` (L221-296), `get_llm_client()` (L300-362), prompts |
| `backend/routers/settings.py` | Cambrian settings API, model listing, connection test |
| `backend/database/models.py` | `Settings` model with `cambrian_*` columns |
| `backend/utils/encryption.py` | Fernet encrypt/decrypt for tokens |
| `scripts/test_cambrian.py` | CLI test script |
| `docs/CAMBRIAN_LLM_DEPLOYMENT.md` | Deployment & operations guide |
