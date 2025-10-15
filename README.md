## MCP Demo with Groq Inferencing

Simple interactive chat app using `mcp-use` with the Airbnb and DuckDuckGo MCP servers and `langchain_groq` for LLM responses. Includes conversation memory and a CLI loop.

### Requirements
- Python 3.12+
- `uv` (Python package manager)
- Node.js 18+ (Playwright MCP is disabled in this config; not required)
- A Groq API key

### Quickstart
1) Install Python deps
```bash
uv sync
```
2) Create environment file
```bash
cp .env.example .env
```
Set `GROQ_API_KEY` in `.env`.

3) Run the chat app
```bash
uv run app.py
```

### MCP Servers Config
Configured in `browser_mcp.json`:
- `airbnb` via `@openbnb/mcp-server-airbnb`
- `duckduckgo-search` via `duckduckgo-mcp-server`

Playwright MCP was removed to avoid a Node version compatibility error.

### Files
- `app.py`: Interactive loop using `MCPAgent` with memory.
- `browser_mcp.json`: MCP servers configuration.
- `pyproject.toml`: Python project metadata and dependencies.
- `.env.example`: Template for environment variables.

### Troubleshooting
- If MCP servers fail to start, clear npx cache and retry:
```bash
rm -rf ~/.npm/_npx/*
```
- Ensure `GROQ_API_KEY` is set before running.

### License
MIT
