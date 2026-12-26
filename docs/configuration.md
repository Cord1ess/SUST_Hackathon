# Configuration

[Back to the README](../README.md)

The service runs in rules-only mode with no configuration.

## Turn on the LLM

Copy the example settings and add an API key:

```bash
cp .env.example .env
```

```dotenv
LLM_API_KEY=your-key
```

Then restart the service. `.env` is ignored by Git.

The default provider is [Groq](https://console.groq.com). To use another OpenAI-compatible provider, change `LLM_BASE_URL`, `LLM_MODEL`, and `LLM_API_KEY`. [`.env.example`](../.env.example) lists some alternatives. Model names date from June 2026, so check that your provider still offers them.

## Environment variables

| Name | Default | Purpose |
|---|---|---|
| `LLM_API_KEY` | empty | Provider key. Rules-only mode is used if empty |
| `LLM_ENABLED` | `true` | Set to `false` to force rules-only mode |
| `LLM_BASE_URL` | `https://api.groq.com/openai/v1` | Provider endpoint |
| `LLM_MODEL` | `llama-3.3-70b-versatile` | Model name |
| `LLM_TIMEOUT_S` | `8` | Timeout in seconds before falling back to the rules |
| `PORT` | `8000` | Used by the Docker image only. For a local run, pass `--port` to `uvicorn` |

## Docker

```bash
docker build -t queuestorm .
docker run -p 8000:8000 queuestorm
```

To turn on the LLM in the container:

```bash
docker run -p 8000:8000 -e LLM_API_KEY=your-key queuestorm
```

## Python version

Use Python 3.11, which is also the version in the Docker image. The pinned `pydantic` release has no prebuilt package for Python 3.14.
