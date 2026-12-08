# Chapter 6: Deployment and building a client

*Ship a server so anyone can connect, then write the client yourself and see the whole loop with no app in between.*

**Builds on:** [Chapter 4](04-operation-transports-and-shutdown.md) (transports), [Chapter 5](05-building-mcp-servers.md) (TimeTrack and mounting rules).

## 6.1 From "works on my machine" to "anyone can use it"

- A working local server only helps the machine it runs on
- Getting further needs two decisions: **which transport**, and **where it runs**

| | Local STDIO | Remote HTTP |
|---|---|---|
| Runs | On your machine, as a sub-process | Somewhere else, reachable over the internet |
| Speed | Fast, no network hop | A real network round trip on every call |
| Who can use it | Only whatever launched it | Many clients, from anywhere, at once |
| Where the power lives | Split across each person running it | Centralised: one server can be powerful and serve everyone |
| Typical use | A personal tool | A team or company tool |

- This is why most serious **shared** servers run over HTTP. The transports themselves are in [Chapter 4](04-operation-transports-and-shutdown.md), 4.7 to 4.11

```mermaid
flowchart LR
    D["Local: STDIO<br/>works on my machine"] --> H["HTTP transport<br/>same file"]
    H --> C["Deploy<br/>(Prefect Horizon, a container, a VPS)"]
    C --> U["Public URL /mcp"]
    U --> H1["Claude / ChatGPT connector"]
    U --> H2["VS Code / Cursor"]
    U --> H3["Your own client (6.7)"]
```

## 6.2 The same file, two transports

```bash
uv run fastmcp run main.py          # the MCP server object only, over STDIO
uv run uvicorn main:app --reload    # the whole application: website, REST API and MCP, over HTTP
```

- `fastmcp run main.py` starts **just the MCP server object** (`mcp`)
- `uvicorn main:app` starts **the FastAPI app** that has the website, the REST API and the mounted MCP server together. The MCP endpoint is `/mcp`
- *Checked on `fastmcp` 4.1.4 with the TimeTrack `main.py`:*
  - `fastmcp run main.py` answered an `initialize` request over STDIO
  - `fastmcp run main.py --transport http --port 8766` served `/mcp` (HTTP 200) and **no website** (`/` gave 404). The website only exists when you run the FastAPI app
  - So a FastMCP server alone can already be served over HTTP, with one flag. FastAPI is needed only when you also want a website and REST routes

## 6.3 The code, and what to know about it

- The full `main.py` is in [Chapter 5](05-building-mcp-servers.md), 5.8: tools, a resource, a prompt, `http_app(path="/")`, `FastAPI(lifespan=...)` and the `/mcp` mount
- The class repeated the two rules: **`path="/"`** and **`lifespan` at construction** (both checked in Chapter 5)
- **Where the database lives:** the deployed version reads its file path from an **environment variable**, with a fallback

```python
import os
from pathlib import Path

DB_PATH = Path(os.environ.get("TIMETRACK_DB_PATH", "/tmp/timetrack.db"))
```

- ✅ *Verified:* with no variable the file was `/tmp/timetrack.db`. With `TIMETRACK_DB_PATH` set, it used that path
- Small guardrails in `database.py` (class): `log_time` rejects hours of zero or less, and `get_project_summary` uses a real `GROUP BY`. A tool exposed to an AI will sometimes receive bad input

## 6.4 Deploying to Prefect Horizon

**Horizon** is the hosting platform FastMCP's documentation points to. It was called **FastMCP Cloud** before, and is built by Prefect, the company behind FastMCP. ✅ *Verified:* the banner printed by `fastmcp` 4.1.4 links to `horizon.prefect.io`.

The class free-tier note (class 20, not verified): **one developer, up to 200 MCP servers, one-hour log retention.** Code changes deploy automatically through the GitHub connection.

- *Web-checked 2026-11-15 (FastMCP's docs):* Horizon is now called **FastMCP Gateway** ("formerly Horizon"). It "includes a free personal tier for FastMCP users" and is "free for personal projects"
- A deployed server still gets a URL like `https://your-server-name.fastmcp.app/mcp`. The exact free-tier limits are on Prefect's pricing page, which could not be read from here

**The steps:**

1. **Make a clean, separate repository** with only the server
   - `main.py`, `database.py`, `pyproject.toml`, `uv.lock`
   - The platform builds from exactly what is in the repo, so scratch files and notes do not belong
   - `pyproject.toml` lists the libraries. `uv.lock` pins the exact versions. Together they let the platform rebuild your environment
2. **Add a `.gitignore`:** virtual environment, local database files, caches, editor folders
3. **Connect the repo to Horizon.** Sign in with GitHub and pick the repository. Dependencies are found from `pyproject.toml`
4. **Configure and deploy:** name the server and set the **entry point to `main.py:mcp`**
   - Point at the **`mcp` object**, not the whole `app`
   - Optional check before deploying: `fastmcp inspect main.py:mcp`. ✅ *Verified:* it printed 4 tools, 1 prompt and 1 resource for TimeTrack
   - Horizon installs the libraries and starts the server. Logs are visible during the build
5. **Get the URL:** `https://your-project-name.fastmcp.app/mcp`. Paste it into any host's connector settings (Claude Desktop, Claude on the web, ChatGPT, Cursor)

**Two things to know:**

- **Local and hosted databases are completely separate files.** Data you add locally never appears on the server, and the reverse. The database is created fresh where the server runs
- **Horizon is built for the MCP piece.** Check whether a website's static files deploy with it. If not, a general host such as Vercel or Railway can run the whole application. The class resources list a deployed demo and its repository. Neither was opened for these notes

*None of the Horizon steps were run here.*

> [!IMPORTANT]
> **🏭 In production: before a server goes public**
> - **Auth on**, TLS only, secrets from the platform's secret store, never in the repo
> - **Health check and logs:** one structured log line per tool call (tool, duration, outcome, caller), no tokens or personal data
> - **Limits:** rate limits per caller, timeouts per tool, a maximum result size
> - **Versioning:** additive changes only to tool names and schemas; announce removals ([Chapter 8](08-interview-questions.md), 8.6)
>
> *Added by Claude.*

**What the live run showed** (class 21, 19 Sep):

- Horizon built the repository from `pyproject.toml` and `uv.lock` and showed the build logs. Each push to GitHub started a new deployment
- The `.gitignore` kept out the virtual environment, `.db` files, scratch `.txt` files and the editor's `.claude` folder. The server created a fresh database when it started
  - So **every deployment reset the data**. The class watched new entries vanish after a push
- **ChatMCP**, Horizon's own chat, tests a server before you connect a host. The FastMCP docs: it "is designed for testing, not as a daily work environment"
- A second server, the calculator in 6.6, deployed from the same repository with its own entry point (`dummy.py:mcp`)
- **The sign-in gate:** added to Claude as a custom connector, the Horizon URL asked the user to sign in to Horizon and to be a member of the owner's organisation
  - The FastMCP docs: "When enabled, only authenticated users in your organization can connect." In class, turning it off needed a paid plan (class observation, not checked)
  - That is why the class moved the whole app to Vercel

### The whole app on Vercel (class 21)

Horizon runs only the MCP server. A general host runs the whole FastAPI app: the website, the REST API and `/mcp`.

1. Import the GitHub repository into a new Vercel project. Vercel recognised it as a FastAPI app
2. Deploy. The website, the API and the MCP endpoint went live together on one URL
3. **Settings → Deployment Protection: turn off Vercel Authentication** for the project. While it is on, a connector cannot reach `/mcp` without a Vercel login
4. Add `https://<your-project>.vercel.app/mcp` as a custom connector. Students then logged hours from their own assistants, and the entries showed on the website

- **Make the database path writable** (class 22): with a fixed path the deployed app could read entries but not log time. Read the path from an environment variable (6.3)
- **The data still reset on every redeploy**, because the file lives on the deployment. The class homework: a hosted database and asynchronous database calls (6.8)
- **Horizon or a general host?** Horizon for an MCP server on its own; a general host when the website and API ship with it (class)
- 🔒 With protection off and no login in the server, anyone with the URL can read and write the data. Add authentication before real use ([Chapter 5](05-building-mcp-servers.md), 5.10)
- *Not run here, and not web-checked: Vercel's documentation was blocked from this machine. The steps are the class's*

## 6.5 Connect a host to the deployed server

```json
{
  "mcpServers": {
    "timetrack": { "url": "https://your-project-name.fastmcp.app/mcp" }
  }
}
```

- Class demonstration: ask "what projects exist?", ask the AI to log 10 hours against a new project, then list projects again. The new project appears at once
- **Anyone with the URL can connect** and log their own hours through their own AI assistant. All of it writes to the **same shared, hosted database**
- A public time-tracking server for a real company needs **access control**. The class planned authentication as a next step ([Chapter 5](05-building-mcp-servers.md), 5.10)
- If a client does not follow redirects, use the URL with a trailing slash ([Chapter 4](04-operation-transports-and-shutdown.md), 4.14)

### Check a deployed server with `curl`

A browser cannot talk to `/mcp`. The class checked the server by hand with `curl` (class 21):

```bash
URL=http://127.0.0.1:8000/mcp        # or your deployed https://.../mcp
H1="Content-Type: application/json"; H2="Accept: application/json, text/event-stream"

curl -si -X POST "$URL" -H "$H1" -H "$H2" -d '{"jsonrpc":"2.0","id":1,"method":"initialize",
  "params":{"protocolVersion":"2025-11-25","capabilities":{},"clientInfo":{"name":"curl","version":"1"}}}'
# copy the mcp-session-id header from the reply into SID
curl -s -X POST "$URL" -H "$H1" -H "$H2" -H "mcp-session-id: $SID" \
  -d '{"jsonrpc":"2.0","method":"notifications/initialized"}'
curl -s -X POST "$URL" -H "$H1" -H "$H2" -H "mcp-session-id: $SID" \
  -d '{"jsonrpc":"2.0","id":2,"method":"tools/list"}'
```

✅ *Verified (`fastmcp` 4.2.0, a local HTTP server): `initialize` gave 200 with `text/event-stream` and an `mcp-session-id`; `initialized` gave 202; `tools/list` listed the tools.*

- The class skipped the `initialized` notice and `tools/list` still worked. ✅ This server is lenient; send it anyway, as the specification asks ([Chapter 3](03-lifecycle-json-rpc-and-capability-negotiation.md), 3.7)
- **A browser visit shows an error, and that is expected.** ✅ A GET with no `Accept` header got 400 "Bad Request: Missing session ID", the error the class saw. With `Accept: text/html`, 406

## 6.6 MCP does not need an API underneath

A bare-bones second server, deployed the same way:

```python
from fastmcp import FastMCP

mcp = FastMCP("Calculator")

@mcp.tool
def add(a: float, b: float) -> float:
    """Add two numbers."""
    return a + b

if __name__ == "__main__":
    mcp.run()
```

- No API, no database. "What is 5 plus 3?" becomes a `tools/call` to `add`
- **An MCP server is just a server.** What it does inside is up to you
- ✅ *Verified:* a client called `add` on this server and got the result back. A bad argument (`"x"`) came back as a tool error flagged `is_error`
- **Call shared functions, not your own API over HTTP.** On Horizon only the MCP server runs, so a tool that called the app's REST API would fail there. TimeTrack's tools call the database functions directly (class 21)

## 6.7 Why build your own client?

- Until now clients were taken for granted. Claude Desktop and VS Code **are** MCP clients. They do the handshake, discovery and tool calls for you
- **Harness engineering:** you have a raw model (an API key, no chat app) and a capable MCP server. Neither can do anything for the other
  - The model does not know the server exists. The server cannot decide anything
  - **Something in the middle must connect them.** Building that layer yourself is harness engineering
- Every chat app is a harness around a raw model. Claude Desktop and ChatGPT just build and hide it for you

```mermaid
sequenceDiagram
    participant U as User
    participant C as Your client (harness)
    participant M as Model API
    participant S as MCP server
    C->>S: list_tools()
    U->>C: question
    C->>M: question + tools (provider format)
    M-->>C: tool_use: name, arguments
    C->>S: call_tool(name, arguments)
    S-->>C: result
    C->>M: history + tool result
    M-->>C: final text
    C-->>U: answer
```

**The loop (class diagram, as steps):**

```
client → server : list_tools()
client → model  : the user message + the tools, formatted for the provider
model  → client : "call log_time with these arguments"   (tool_use)
client → server : call_tool("log_time", args)             ← the CLIENT calls it
server → client : result
client → model  : the result, appended to the messages
model  → client : the final answer (stop reason is not tool_use)  → loop ends
```

- **The model never calls the tool. The client does.** The model only says which tool it wants
- This is the same agentic loop built earlier in the course. MCP only standardises how the **tool list and the tool call** travel between client and server
- Framework "MCP adapters" (LangChain's, for example) wrap exactly this pattern in a few lines, as `create_agent()` wraps the raw loop. That is in [Langchain, Chapter 12](../langchain/12-mcp-in-langchain.md)

### The class code

```python
from fastmcp import Client
from anthropic import Anthropic

anthropic_client = Anthropic()

async def run_agent(user_message: str):
    async with Client("main.py") as mcp_client:
        mcp_tools = await mcp_client.list_tools()
        anthropic_tools = [
            {"name": t.name, "description": t.description, "input_schema": t.inputSchema}
            for t in mcp_tools
        ]
        messages = [{"role": "user", "content": user_message}]
        while True:
            response = anthropic_client.messages.create(
                model="claude-sonnet-4-6", messages=messages, tools=anthropic_tools)
            if response.stop_reason != "tool_use":
                return response.content
            for block in response.content:
                if block.type == "tool_use":
                    result = await mcp_client.call_tool(block.name, block.input)
                    messages.append({"role": "assistant", "content": response.content})
                    messages.append({"role": "user", "content": [
                        {"type": "tool_result", "tool_use_id": block.id, "content": str(result)}]})
```

*Not run against the real Anthropic API (no key here). Run with a stand-in for the model and a real FastMCP client and server. Two problems showed up:*

1. **Two tool calls in one model turn break the message order.** The class code appends the assistant message **inside** the loop over blocks, and one user message per result
   - ✅ *Verified:* with a model turn that asked for two tools, the messages became `user, assistant, user, assistant, user`
   - The model provider's tool-use format expects **one** assistant message followed by **one** user message holding **all** the `tool_result` blocks. Check the current API documentation. This was not tested against the live API
2. **`str(result)` sends a repr to the model.** ✅ *Verified:* it produced `CallToolResult(content=[TextContent(type='text', text='8.0', ...`. Send the text instead

### A corrected loop

✅ *Verified with a stand-in model that asks for two tools in one turn, then answers:*

```python
async def run_agent(anthropic_client, mcp_client, user_message: str, model: str):
    mcp_tools = await mcp_client.list_tools()
    tools = [{"name": t.name, "description": t.description, "input_schema": t.inputSchema}
             for t in mcp_tools]
    messages = [{"role": "user", "content": user_message}]
    while True:
        response = anthropic_client.messages.create(model=model, messages=messages, tools=tools)
        if response.stop_reason != "tool_use":
            return response.content
        messages.append({"role": "assistant", "content": response.content})   # once per model turn
        results = []
        for block in response.content:
            if block.type == "tool_use":
                out = await mcp_client.call_tool(block.name, block.input, raise_on_error=False)
                text = "".join(c.text for c in out.content if getattr(c, "type", "") == "text")
                results.append({"type": "tool_result", "tool_use_id": block.id,
                                "content": text, "is_error": out.is_error})
        messages.append({"role": "user", "content": results})                  # all results together
```

- The messages the model saw on its second turn were `user`, `assistant` (two blocks), `user` (two results)
- With `raise_on_error=False`, a bad argument came back as a result with `is_error` true and a readable message. The loop can pass that to the model instead of crashing
- The class passed `Client("main.py")`. ✅ *Verified:* a string path prints a deprecation warning in `fastmcp` 4.1.4. Use `StdioTransport` or a `Path`
- The model name in the class code is the class's choice. Use a current model name from the provider's documentation. Keep the API key in an environment variable, never in code

**Seen live** (class 22, the class loop with a real model and the TimeTrack server):

- "List every project, then give me the summary of the first one": two tool calls in a row, `list_projects` then `get_project_summary`, then the answer
- "hi": **no tool call**. The reply still listed what it could do, because **the tool list goes with every request**. That is also why every connected tool costs tokens
- The loop does not care which provider it uses. Swap the model client and keep the tool-use check (class)

## 6.8 Where this leaves you

- **Host** = the app plus its built-in client. **Client** = the harness that connects the model to a server. **Server** = tools, resources and prompts over a shared protocol
- Each piece stops being mysterious once you have built it by hand once
- **Two honest gaps in the class project:** the database is a local SQLite file, not a production database, and database calls are **synchronous**
  - Class claim: "two requests cannot genuinely run at the same time"
  - *Checked, and different:* three calls at once to a tool that blocks for one second took about **1.0 second** whether the tool was `def` or `async def`. `fastmcp` 4.1.4 ran the synchronous tools concurrently. Calls to one SQLite file can still collide on writes. That was not tested

## 6.9 FAQ from class 21

- **A Postgres MCP server runs on my laptop and reaches a remote database. Is it local?** Yes. "Local" means where the **MCP server process** runs, not where the data is
- **Where do the tools in a Postgres MCP server come from?** From whoever built it, such as the vendor or the community. You get functions like `execute` and `list_tables` for free
- **Always use MCP, or sometimes a plain tool?** A plain tool suits a narrow, fixed action (one email channel). MCP earns its place when a **broad surface** must be supported without hand-building dozens of tools
- **One setup that reaches Postgres, Oracle and a mainframe?** Two options: one custom server with all of them wired in, or an **MCP gateway** that puts several servers behind one entry point
- **How to stop an AI from changing data on a production database?** A common pattern is an **environment variable** such as `READ_ONLY=true`, read at start-up, that decides which tools are registered. Write tools are never exposed
  - ✅ *Verified:* with the variable unset the server listed `list_rows` and `delete_row`. With `READ_ONLY=true` it listed only `list_rows`
- **`uv` against `uvx`?** `uv` works inside your project. `uvx` runs a tool in an isolated temporary environment, like `npx`. Use `uvx` for a one-off run. ✅ *Verified:* both commands exist on this machine. Behaviour not tested
- **Does a hosting platform care whether my server calls an AI model?** No. A call to a model provider is just another API call
- **State at three levels (one call, one thread, the whole app)?** Application state lives as long as the process. Session state ties to a session id. **Thread state is the hardest** and has no free built-in mechanism, so you design it in

## 6.9b Self-hosting: a container with a health check (*added by Claude*)

When a managed platform isn't an option (company cloud, data residency), the server is just an ASGI web app.

```python
# app.py
from fastmcp import FastMCP
from starlette.requests import Request
from starlette.responses import JSONResponse

mcp = FastMCP("orders")
# ... @mcp.tool functions ...

@mcp.custom_route("/health", methods=["GET"])
async def health(request: Request) -> JSONResponse:
    return JSONResponse({"status": "ok"})          # for the load balancer / Kubernetes probe

app = mcp.http_app(path="/mcp")                     # MCP endpoint at /mcp
```

```dockerfile
FROM python:3.13-slim
WORKDIR /app
COPY --from=ghcr.io/astral-sh/uv:latest /uv /usr/local/bin/uv
COPY pyproject.toml uv.lock ./
RUN uv sync --locked --no-dev
COPY . .
EXPOSE 8000
CMD ["uv", "run", "uvicorn", "app:app", "--host", "0.0.0.0", "--port", "8000"]
```

- `0.0.0.0` is right **inside a container** (the platform controls exposure); put TLS and authentication in front (gateway or the spec's OAuth flow, see 4.13)
- More than one replica with stateful sessions needs sticky sessions or stateless HTTP mode ([Chapter 8](08-interview-questions.md), 8.4)
- Keys come from the platform's secret store as environment variables, never baked into the image

✅ *Verified on `fastmcp` 4.1.6: `GET /health` on `mcp.http_app()` returned `200 {"status": "ok"}` (Starlette test client). The Dockerfile was not built here.*

## 6.9c Someone else's MCP server: tools churn, and four questions before you connect (*moved from the SAP AI book*)

**Tools churn: MCP as the example**
- Many APIs gained an MCP wrapper in 2025 and 2026. Then the field debated MCP against plain command-line tools: MCP tool descriptions use tokens and can bloat the context
- In March 2026 AWS deprecated more than a dozen of its own MCP servers, pointing users to consolidated servers, official third-party servers or agent skills instead
- SAP's agent architecture still relies on MCP (the new Joule Studio reaches every tool through MCP servers). Learn the concept; expect the servers to change

**Judging a community MCP server before you point it at real data**
- Example: an open-source **SAP Datasphere MCP server** (community project, MIT licence, not SAP's). It lets Claude Desktop or Cursor list spaces, read schemas and query data
- Ask four questions:
  - Who maintains it, and is it official?
  - How does it authenticate? (This one uses an OAuth client for a technical user)
  - Which write operations does it allow, and does it ask for consent first?
  - Does the pattern fit the vendor's API terms? SAP's API Policy allows an outside AI agent to execute API calls only through SAP-endorsed pathways ([SAP AI book, chapter 1](../sap-ai/sap-ai-landscape.md), 1.7)

> [!CAUTION]
> **🔒 Security**
> - Never paste client secrets or service keys into an AI tool's config that syncs to the cloud or a repository. Keep them in a local `.env` that is git-ignored
> - Give MCP servers a technical user with read-only rights unless writes are truly needed (the `READ_ONLY` pattern in 6.9)
>
> *Added by Claude*

## 6.10 Added by Claude, not from the sources

Items marked *checked* were run with `fastmcp` 4.1.4. Check current documentation for deployment details.

- **Measuring concurrency yourself.** The class has `scripts/concurrency_showcase.py`, a dev-only script that fires N `log_time` calls one after another, then N at once, then reads every write back. It prints a speedup and flags lost writes
  - ✅ *verified* against the class server run locally (N = 8): sequential 0.49 s, concurrent 0.22 s, speedup 2.22x, and **all 8 writes persisted**
  - The script says "largely serializing" when the speedup is below half of N. With calls this fast (about 60 ms each, each opening its own client) setup cost dominates, so the verdict is a rough hint locally and means more against a slow remote server
  - Its default URL is a Vercel deployment (`time-track-server-iota`). It was not reachable from my environment
- **Hosted disks may be temporary.** The class default path is `/tmp/timetrack.db`. On many platforms a restart clears that folder. Treat SQLite on a hosted disk as a demo, and use a managed database for real data. This is general practice, not from the class
- **Never commit secrets.** Keep API keys in environment variables. Add `.env` to `.gitignore`. Rotate a key that was ever committed
- **Add authentication before sharing a public URL.** Anyone with the URL can write to the shared database
- **Test the client loop with a stand-in model.** ✅ *Verified:* it needs no API key and shows message order problems at once
- **Handle tool errors in the loop.** ✅ *Verified:* `raise_on_error=False` returns an error result the model can read
- **Pin the MCP library versions** in `pyproject.toml` and `uv.lock`, and expect behaviour differences between major versions. Several things in these notes changed between FastMCP 3 and 4

## 6.11 Interview corner

**What interviewers listen for:** the model never calls the server, your client (harness) does; one server file can serve STDIO and HTTP; and what a server needs before it is public

### 🟢 Basic

<details class="qa"><summary>1. When do you choose STDIO and when HTTP?</summary>

- STDIO for a personal tool on one machine. HTTP for a shared, hosted server
- *Stronger answer:* HTTP has a network round trip but centralises power and serves many clients

</details>

<details class="qa"><summary>2. What does <code>fastmcp run main.py</code> start, and what does <code>uvicorn main:app</code> start?</summary>

- The first starts only the MCP server object. The second starts the whole app: website, REST and the mounted MCP server

</details>

<details class="qa"><summary>3. Walk me through deploying an MCP server.</summary>

- Clean repo with `main.py`, `database.py`, `pyproject.toml`, `uv.lock`. `.gitignore` for the environment and local data. Connect to the platform. Entry point `main.py:mcp`. Get a URL ending in `/mcp`
- *Stronger answer:* the hosted database is a separate file from your local one

</details>

### 🟡 Intermediate

<details class="qa"><summary>4. Why would you build your own MCP client?</summary>

- A raw model and a server cannot work together alone. The client is the harness that discovers tools, sends them to the model, runs the calls and feeds back the results

</details>

<details class="qa"><summary>5. Who calls the tool, the model or the client?</summary>

- The client. The model only names the tool and arguments

</details>

<details class="qa"><summary>6. How do you stop a model from writing to a production database?</summary>

- Do not register write tools, driven by an environment variable. Then the option never exists

</details>

<details class="qa"><summary>7. Auto-convert or hand-write the tools?</summary>

- Convert for speed, hand-write for control, better descriptions and prompts: see [Chapter 5](05-building-mcp-servers.md), 5.9 and 5.12

</details>

<details class="qa"><summary>8. How would you serve several databases behind one MCP entry point?</summary>

- A custom server over all of them, or an MCP gateway in front of several servers

</details>

### 🔴 Senior

<details class="qa"><summary>9. Your deployed MCP server is slow for some users and down for others. How do you investigate?</summary>

- Look at per-tool latency and error logs, then at the platform health and the downstream API
- *Stronger answer:* trace each call (client → server → downstream), check timeouts and rate limits, add a health endpoint and alerts, and roll back the last change if it correlates

</details>

<details class="qa"><summary>10. When would you build your own MCP client instead of using Claude Desktop?</summary>

- When the agent runs inside your product, on a server, or with a model the desktop apps do not offer
- *Stronger answer:* you then own the loop: tool filtering, approvals, retries, cost limits and tracing, the same harness concerns as [LLM Ch 2](../llm/02-the-agentic-loop-in-pure-python.md)

</details>

<details class="qa"><summary>11. Your server works in the hosting platform's own test chat, but a Claude connector cannot reach it. What do you check?</summary>

- The platform's own sign-in gate: Horizon's free tier asked connector users to sign in and join the owner's organisation, and Vercel's Deployment Protection asks for a Vercel login (class 21)
- Public reachability: a custom connector is reached from Anthropic's cloud, so the URL must be on the public internet ([Chapter 5](05-building-mcp-servers.md), 5.6)
- The path: the URL ends in `/mcp`, with a trailing slash if the client does not follow redirects
- *Stronger answer:* test from outside with `curl` (6.5), then replace the platform's gate with your own authentication, so access is a deliberate choice, not a hosting default

</details>

<details class="qa"><summary>12. Your deployed server loses its data on every deploy. Why, and what is the fix?</summary>

- The database is a SQLite file on the deployment's own disk, created and seeded when the server starts. A new deployment starts with a new disk
- Fix: a hosted database, reached through a connection string in an environment variable (the class homework)
- *Stronger answer:* keep seeding out of production, run schema migrations at deploy time, use an async driver so a slow query does not block other calls, and back the database up

</details>

> [!TIP]
> **🧩 Design question**
> - *"Ship an internal MCP server that 50 teams will use from different hosts."*
> - Talk about: HTTP transport behind SSO-based OAuth, one container image, health checks, structured logs and metrics, rate limits per team, versioned tool contracts, a changelog, and a staging server for hosts to test against

## Cheat sheet

```python
from fastmcp import Client
async with Client("http://127.0.0.1:8000/mcp") as c:     # remote: a URL
    tools = await c.list_tools()                          # give these to the model
    r = await c.call_tool("log_hours", {"employee": "Asha", "project": "X", "hours": 2})
    r.data                                                # {'employee': 'Asha', 'project': 'X', 'hours': 2.0}
```

| Step | Who does it |
|---|---|
| List tools | your client |
| Choose a tool | the model |
| Call the tool | your client |
| Run the tool | the server |
| Write the answer | the model |

## Recap

- Local STDIO is fast and private. Remote HTTP centralises and serves many. Most shared servers run over HTTP
- `fastmcp run main.py` serves the MCP object. `uvicorn main:app` serves the whole app. A FastMCP server can also run over HTTP alone
- Deploy: clean repo, `.gitignore`, connect to Horizon, entry point `main.py:mcp`, URL ending in `/mcp`. Hosted and local databases are separate
- Hosts connect with a URL. Anyone with it can use the server, so add access control
- MCP needs no API underneath
- Your own client is a **harness**: discover tools, send to the model, the **client** runs the tool, feed the result back, loop
- Fix the class loop: one assistant message per turn, all results in one user message, send text not a repr
- Read-only mode: do not register write tools. Gateways put several servers behind one entry point
- Hosting platforms add their own gates: Horizon's organisation sign-in, Vercel's Deployment Protection. A connector must reach the URL without them, or with your own auth
- A file database on the deployment resets on every deploy. Use a hosted database for real data
- Check any deployed server with three `curl` calls: `initialize`, `initialized`, `tools/list`

## Practice

1. Run TimeTrack both ways: `fastmcp run main.py` and `uvicorn main:app`. Say what each one starts
2. Run `fastmcp run main.py --transport http` and post an `initialize` request to `/mcp`
3. Prepare a clean repo for TimeTrack with a proper `.gitignore`. Run `fastmcp inspect main.py:mcp`
4. Deploy to Horizon (free tier). Paste the URL into a host and log an entry
5. Build the corrected client loop against a calculator server. First use a stand-in model, then a real one
6. Make the stand-in ask for two tools in one turn and check the message order
7. Add a `READ_ONLY` switch to a server with a write tool and check both modes
8. Draw the host, client and server picture, and mark where the harness sits
9. Check a running server with the three `curl` calls in 6.5. Then send a GET with no `Accept` header and read the error
10. Deploy the whole app to Vercel, or any host that runs FastAPI. Turn protection off and connect a host to `/mcp`
11. Push a change and check whether your data survived. Then move the database to a hosted one

## How this chapter was checked

- **2026 review:** the diagrams, the production box, the graded interview and the cheat sheet were added (Added by Claude). The cheat-sheet client ran against the Chapter 5 cheat-sheet server over HTTP with `fastmcp` 4.1.4; nothing was deployed
- Run with `fastmcp` 4.1.4 and `mcp` 2.3.0: the TimeTrack `main.py` with `fastmcp run` (STDIO and HTTP); `fastmcp inspect`; the environment-variable database path; the calculator server and a bad argument; the class client loop and the corrected loop, both with a stand-in for the Anthropic client and a real FastMCP client and server; message order with two tool calls; the read-only switch; and three concurrent calls to a synchronous and an asynchronous tool
- **Not run:** Prefect Horizon, any deployed URL, Claude Desktop, the real Anthropic API, Vercel, Railway, a gateway, `uvx`, authentication
- The class transcripts are the source for everything not marked *checked*. Where the class and the test disagree (the concurrency claim in 6.8), both are shown
- *Added 2026-11-15:* the 6.4 note on the new name, FastMCP Gateway, was web-checked against FastMCP's documentation, read from its GitHub source. Nothing new was run
- *Class 21 and 22 recordings (19–20 Sep), added 2026-11-15, `fastmcp` 4.2.0:*
  - 6.5: the `curl` calls against a local FastMCP HTTP server. `initialize` gave 200, `text/event-stream` and an `mcp-session-id`; `initialized` gave 202; `tools/list` listed the tools, and also worked without `initialized`
  - 6.5: a GET with no `Accept` header gave 400 "Missing session ID"; with `Accept: text/html`, 406
  - Web-checked 2026-11-15 from FastMCP's docs source: the Gateway's organisation-only authentication and ChatMCP
  - Not run, and not web-checked: Horizon, Vercel (its documentation was blocked from this machine), any deployed URL, a real model in the loop. The 6.4 and 6.7 additions are class observations

## Sources and further reading

- Live-Class-2026, `classes_transcription_summary/21 - 19 Sep - MCP Deployment.md` (deployment, the client, FAQ)
- Live-Class-2026, `classes_transcription_summary/20 - 13 Sep - MCP - The Time Tracker Project.md` (the Horizon free-tier note, auto-conversion)
- Sections marked *checked* and 6.10 are from testing
- GitHub, awslabs/mcp, *Deprecated MCP servers* (discussion 2615): https://github.com/awslabs/mcp/discussions/2615 (6.9c)
- GitHub, *SAP Datasphere MCP server* (community project): https://github.com/MarioDeFelipe/sap-datasphere-mcp (6.9c)
- FastMCP docs: [FastMCP Gateway](https://gofastmcp.com/deployment/fastmcp-gateway) (formerly Horizon), web-checked 2026-11-15. The class 20 recording (13 Sep) repeated the free-tier note
- Class recording transcripts, uploaded by you: 19 Sep 2026 (class 21, teaching part 00:00–03:04) and 20 Sep 2026 (class 22, teaching part 00:00–03:05). The doubt sessions after them were left out
  - Class 21: the Horizon run and its sign-in gate, the Vercel deployment, the `curl` check, the shared-functions point
  - Class 22: the read-only database path on Vercel, and the loop run with a real model
- Added by Claude: interview questions 11–12
- *Moved here 2026-12-08* (6.9c) from the SAP AI book's removed chapter *SAP AI certifications, roles and staying current*. Read in full by a reading helper on 20 Nov 2026: the AWS MCP deprecation notice (GitHub discussion #2615) and the SAP Datasphere MCP server README. The security box is Added by Claude

Previous: [Chapter 5, Building MCP servers](05-building-mcp-servers.md) · Next: [Chapter 7, Legacy vs modern MCP](07-legacy-vs-modern-mcp.md)
