# Chapter 2: Your first server

**In this chapter:** the cinema gets its first MCP server. It has one tool, `check_showtimes`. First you test it without any AI. Then Claude uses it.

> [!NOTE]
> **How to read this chapter**
> - **First read: 2.1 to 2.5.** Build it, test it, connect it, repair it
> - **Later: 2.6 and 2.7.** Other libraries, and the Inspector in the terminal
> - **You need** Python and `uv`. For 2.3 you also need Node.js, and for 2.4 the Claude Desktop app
> - **You should know** `@tool` ([LangChain, Chapter 5](../langchain/05-tools.md)) and the words host, client and server (Chapter 1)

## 2.1 A server in a few lines

> [!IMPORTANT]
> **🎤 "How do you build an MCP server in Python?"**
>
> *"I use FastMCP. I create a server object, write a normal Python function, and put `@mcp.tool` on top. FastMCP reads the function's name, its docstring and its types, and makes a tool description out of them. Then `mcp.run()` starts the server."*

You already know this function from LangChain. There, one line on top made it a tool for **your** agent. Here, one line makes it a tool for **every** AI app:

| In LangChain | In an MCP server |
|---|---|
| `@tool` | `@mcp.tool` |
| Only your agent can use it | Any app that speaks MCP can use it |

**Step 1: make a folder and install FastMCP.** Type this in the terminal:

```bash
uv init --bare cinema
cd cinema
uv add fastmcp
uv run fastmcp version
```

```output
FastMCP version: 4.2.12
MCP version: 2.4.1
Python version: 3.13.18
```

*Shortened: the lines about the computer are left out. Your numbers may be newer.*

**Step 2: write the server.** Save this as `server.py` in the folder:

```python
from fastmcp import FastMCP

mcp = FastMCP("Cinema")

SHOWS = {"Dune": "7:00 PM, 9:30 PM", "Inside Out": "4:00 PM"}


@mcp.tool
def check_showtimes(movie_title: str) -> str:
    """Get tonight's showtimes for one movie."""
    return SHOWS.get(movie_title, f"{movie_title} is not showing tonight.")


if __name__ == "__main__":
    mcp.run()
```

That is a complete MCP server. **What does each part do?**

| Part | What it does |
|---|---|
| `FastMCP("Cinema")` | Creates the server and gives it a name |
| `@mcp.tool` | "Offer this function to AI apps" |
| `movie_title: str` | Tells the model: I need one text |
| The docstring | Tells the model what the tool is for |
| `mcp.run()` | Starts the server and waits for messages |

> [!WARNING]
> **Don't be surprised: `uv run server.py` seems to hang.** You see a banner, and then nothing happens. That is right. The server is waiting for an app to talk to it. Stop it with `Ctrl+C`.

**Picture this.** A waiter stands ready in an empty restaurant. Nothing is broken. There is just no guest yet. In 2.2, you are the first guest.

## 2.2 Does it work? Test it without AI

> [!IMPORTANT]
> **🎤 "Your tool doesn't work in the AI app. Where do you look first?"**
>
> *"I take the model out. I list the tools and call the tool myself, in the terminal or in the Inspector. If it fails there, the server is the problem. If it works, I look at the descriptions and at the app."*

**Step 1: ask which tools there are.**

```bash
uv run fastmcp list server.py
```

```output
Tools (1)

  check_showtimes(movie_title: str) -> str
    Get tonight's showtimes for one movie.
```

You didn't start the server yourself. The command starts it, asks, and stops it again. Above this output you also see a line such as `Starting MCP server 'Cinema'`. It is only a message from the server.

**Step 2: call the tool.**

```bash
uv run fastmcp call server.py check_showtimes movie_title=Dune
```

```output
{
  "result": "7:00 PM, 9:30 PM"
}
```

**Step 3: try to break it.** First a movie that isn't on, then a call without the movie:

```bash
uv run fastmcp call server.py check_showtimes movie_title=Barbie
```

```output
{
  "result": "Barbie is not showing tonight."
}
```

```bash
uv run fastmcp call server.py check_showtimes
```

```output
Error: Missing required arguments: movie_title

  check_showtimes(movie_title: str) -> str
```

**What happened?** You never wrote a check for a missing title. FastMCP knows from `movie_title: str` that the title is needed.

**What does the model see?** Exactly what you wrote, in a form that a program can read:

```bash
uv run fastmcp list server.py --input-schema
```

```output
Tools (1)

  check_showtimes(movie_title: str) -> str
    Get tonight's showtimes for one movie.
    Input: {"type": "object", "additionalProperties": false, "properties": 
{"movie_title": {"type": "string"}}, "required": ["movie_title"]}
```

The model gets the name, the docstring and this list of inputs. **It never sees your Python code.** So these words decide whether it uses your tool well. Chapter 4 is all about that.

**The same from Python.** Later your own programs will use the server too. Save this as `try_it.py`:

```python
import asyncio
from pathlib import Path

from fastmcp import Client


async def main():
    async with Client(Path("server.py")) as client:
        tools = await client.list_tools()
        print("Tools:", [tool.name for tool in tools])

        result = await client.call_tool("check_showtimes", {"movie_title": "Dune"})
        print("Answer:", result.data)


asyncio.run(main())
```

```output
Tools: ['check_showtimes']
Answer: 7:00 PM, 9:30 PM
```

This `Client` is the **client** from Chapter 1: the phone line to exactly one server. `list_tools` and `call_tool` are steps 1 and 5 of the table in 1.4.

## 2.3 The Inspector: see your server in the browser

> [!IMPORTANT]
> **🎤 "What is the MCP Inspector?"**
>
> *"It's the official test tool for MCP servers. It opens in the browser and shows all tools of a server. I can fill in the inputs, run a tool, and see the result and the messages, without any AI model."*

**Picture this.** An electrician doesn't plug in the expensive TV to test a socket. They use a small tester. The Inspector is that tester, and Claude is the TV.

Type this in your `cinema` folder:

```bash
npx @modelcontextprotocol/inspector uv run server.py
```

A page opens in your browser. Then:

1. Switch the server on. The dot becomes green
2. Click **Tools**, and then **Check Showtimes**
3. Type `Dune` into `movie_title`
4. Click **Execute Tool**

![The Inspector after a call: the tool on the left, the input and the result on the right](images/inspector-tool.png)

**What happened?** The Inspector built this form from your function. `movie_title` has a red star, because the tool can't run without it.

> [!TIP]
> **Which one do I take?** The terminal is faster for a quick check. The Inspector is better when you want to see everything at once, or try many inputs.

## 2.4 Connect it to Claude

> [!IMPORTANT]
> **🎤 "How does Claude Desktop find your local server?"**
>
> *"There is a settings file with a list of servers. For each one it says which command starts it. When Claude Desktop starts, it runs these commands, asks each server for its tools, and offers them to the model."*

Now the real guest comes. **You don't start the server. Claude does.**

**Step 1: put the server on Claude's list.** Run this in your `cinema` folder:

```bash
uv run fastmcp install claude-desktop server.py --project .
```

```output
Successfully installed 'Cinema' in Claude Desktop
```

**Step 2: look at what it wrote.** In Claude Desktop, open **Settings → Developer → Edit Config**. On Windows, the main part looks like this:

```json
{
  "mcpServers": {
    "Cinema": {
      "command": "uv",
      "args": [
        "run",
        "--project",
        "C:\\Users\\you\\cinema",
        "--with", "fastmcp",
        "fastmcp", "run",
        "C:\\Users\\you\\cinema\\server.py"
      ]
    }
  }
}
```

| Part | What it means |
|---|---|
| `mcpServers` | The list of all your servers |
| `"Cinema"` | The name that you see in Claude |
| `command` and `args` | The command that starts the server, cut into pieces |
| `--project` | "Use the packages of this folder" |
| The paths | Always the **full** path. In this file, Windows needs `\\` instead of `\` |

*The command also writes some empty fields. They are left out here.*

You could type this by hand too. Every server that you connect later, also other people's, gets an entry like this one.

**Step 3: close Claude Desktop completely and open it again.** It reads the file only when it starts. On Windows, closing the window may not be enough: also quit it in the corner next to the clock.

**Step 4: ask.** Click the **plus** below the chat and look under **Connectors**: your server should be there. Then type:

> When is Dune on tonight? Use the cinema.

Claude asks whether it may use `check_showtimes`. If you allow it, it calls your function and answers with 7:00 PM and 9:30 PM.

> [!WARNING]
> **Think before you click "always allow".** This server only reads. For a tool that books or deletes something, let Claude ask you every time.

**Do you use Claude Code?** Then one line in the terminal is enough:

```bash
claude mcp add cinema -- uv run --project C:\Users\you\cinema C:\Users\you\cinema\server.py
claude mcp list
```

```output
cinema: uv run --project C:\Users\you\cinema C:\Users\you\cinema\server.py - √ Connected
```

**Good to know:** this works only in the folder where you typed it. Write `--scope user` after `add`, and it works in every folder. VS Code can use your server too: [this page](https://code.visualstudio.com/docs/agent-customization/mcp-servers) shows how.

## 2.5 "Server disconnected": find the mistake

> [!IMPORTANT]
> **🎤 "Your server works in the Inspector, but Claude shows 'disconnected'. What do you do?"**
>
> *"Then the code is fine, and the start is the problem. I take the exact command from the settings file and run it in a terminal. Usually I see the reason at once: a wrong path, or a missing package. Then I look into Claude's log files. And I make sure that nothing else writes to standard output, because the messages travel there."*

Sooner or later, everybody sees this message. **The best trick:** copy the command from the settings file and run it yourself. Claude hides the error, but the terminal shows it.

**An example.** The server uses `pandas`, but nobody installed it:

```bash
uv run server.py
```

```output
Traceback (most recent call last):
  File "server.py", line 1, in <module>
    import pandas
ModuleNotFoundError: No module named 'pandas'
```

Claude would only say that the connection was closed. Here you see the real reason.

**The usual mistakes:**

| What you see | Usual reason | What to do |
|---|---|---|
| Connection closed | The path is wrong | Use the full path, starting with `C:\` |
| Connection closed | A package is missing. Perhaps `--project` isn't in the command | Add it, as in 2.4 |
| Connection closed | There's a typo in the code | Run the command in the terminal |
| `uv` isn't found | Claude doesn't know where `uv` is | Write the full path of `uv` into `command` |
| Works in the terminal, but not in Claude: a key is missing | Claude's server may not see the keys from your terminal | Put them under `env` in the settings file (8.7) |
| A file isn't found, or your data is gone | Claude starts the server in another folder | Use full paths, as in 7.1 |
| Connected, but no tools | `@mcp.tool` is missing | Put it above the function |
| Nothing changed | Claude still has the old settings | Quit Claude completely and start it again |

**Still stuck?** Claude writes log files. On Windows:

```powershell
type "$env:AppData\Claude\logs\mcp*.log"
```

**And the famous `print` problem?** A local server talks to the app through **standard output**. That is the same place where `print` writes. So your `print` can land in the middle of the conversation.

**Picture this.** Two people talk on the phone, and somebody else shouts into the line. A patient listener ignores it. Another one hangs up.

I put two `print` lines into the server and looked at what came out:

| Where the `print` is | Where the text landed |
|---|---|
| Inside the tool | **Not** in the conversation. FastMCP moves it to the error output (`stderr`) |
| At the top of the file | **In** the conversation, before the first message |

The test client ignored the extra line, but not every app does. **So don't use `print` in a local server.** Use logging, which writes to `stderr`, a second output next to the normal one:

```python
import logging

logger = logging.getLogger(__name__)
logger.warning("Somebody asked for %s", "Dune")
```

```output
Somebody asked for Dune
```

You see it in the terminal, or in Claude's log file. The conversation stays clean.

> [!TIP]
> **First read done.** You have built a server, tested it without AI, connected it to Claude, and you know how to repair it. Go on to Chapter 3: tools, resources and prompts.

## 2.6 Which library should I use?

*Later reading.*

> [!IMPORTANT]
> **🎤 "FastMCP or the official SDK?"**
>
> *"Both speak the same protocol, so an app sees no difference. The official Python SDK is the base. FastMCP builds on it and adds extras, such as a command line, login helpers and easier testing. For a new Python server, I start with FastMCP."*

The same server with the official SDK. Three lines are different: the import, the server object, and `@mcp.tool()` with brackets.

```python
from mcp.server import MCPServer

mcp = MCPServer("Cinema")

SHOWS = {"Dune": "7:00 PM, 9:30 PM", "Inside Out": "4:00 PM"}


@mcp.tool()
def check_showtimes(movie_title: str) -> str:
    """Get tonight's showtimes for one movie."""
    return SHOWS.get(movie_title, f"{movie_title} is not showing tonight.")


if __name__ == "__main__":
    mcp.run()
```

Called by a client, it gives the same answer:

```output
7:00 PM, 9:30 PM
```

> [!WARNING]
> **Old examples on the internet.** Many start with `from mcp.server.fastmcp import FastMCP`. That was version 1 of the official SDK. In version 2, the class is called `MCPServer`.

**Not only Python.** There are official SDKs for ten languages, among them TypeScript, C#, Go, Java and Rust. The app doesn't notice which one you use.

> [!TIP]
> **Pin the version at work.** FastMCP says that even small updates can change things. `uv` helps you: it writes the exact versions into `uv.lock`. Put this file into Git too.

## 2.7 The Inspector in the terminal

*Later reading.*

The Inspector also works without a browser. That is useful for automatic checks, because a script can read the answer:

```bash
npx @modelcontextprotocol/inspector --cli uv run server.py --method tools/call --tool-name check_showtimes --tool-arg movie_title=Dune
```

```output
{
  "_meta": {
    "fastmcp": {
      "wrap_result": true
    }
  },
  "content": [
    {
      "type": "text",
      "text": "7:00 PM, 9:30 PM"
    }
  ],
  "structuredContent": {
    "result": "7:00 PM, 9:30 PM"
  },
  "isError": false
}
```

This is closer to the real message. The answer is there twice: as text for the model, and as data for programs. `isError` says whether the tool failed. Chapter 4 explains both.

The Inspector can also call a tool many times to see how fast your server is (**Load test** in the picture above).

## 2.8 Interview corner

**What interviewers listen for:** you have really built one, you test without a model first, and you can find out why a server doesn't start.

### 🟢 Basic

<details class="qa"><summary>1. What does the model know about your tool?</summary>

- Its name, its description and its inputs. FastMCP takes them from the function name, the docstring and the types
- *Stronger answer:* it never sees the code. So a vague docstring is a real bug, even when the function works

</details>

<details class="qa"><summary>2. Who starts a local MCP server?</summary>

- The host. Claude Desktop reads the command from its settings file and starts the program
- *Stronger answer:* that is why the full path matters. Claude doesn't start in your project folder

</details>

### 🟡 Intermediate

<details class="qa"><summary>3. Why is <code>print</code> dangerous in a local server?</summary>

- The messages travel through standard output, and `print` writes there too
- *Stronger answer:* some libraries protect you inside a tool, but not everywhere. I log to the error output instead

</details>

<details class="qa"><summary>4. The server is connected, but Claude never uses your tool. What do you check?</summary>

- First, whether the tool is on the list at all, with `fastmcp list`
- *Stronger answer:* then I read the name and the description like a stranger. If I can't tell when to use the tool, the model can't either

</details>

### 🔴 Senior

<details class="qa"><summary>5. A colleague sends you a line to paste into your settings file. What do you think about first?</summary>

- That line starts a program on my computer, with my rights. I check who made it and what it runs
- *Stronger answer:* I pin the version, give it only the folders and keys that it needs, and try it in a locked-in environment first

</details>

> [!TIP]
> **🧩 Practise aloud:** *"Your server works on your laptop, but on a colleague's laptop it says 'disconnected'."* Name your first three checks, in the right order.

## Recap

- **`@mcp.tool` on a function** makes it a tool for every AI app. `mcp.run()` starts the server
- **The model sees** the name, the docstring and the inputs. Never the code
- **Test without AI first:** `fastmcp list`, `fastmcp call`, or the Inspector
- **Claude Desktop starts the server itself.** The settings file holds the command, with the full path
- **"Disconnected"?** Run the command from the settings file in the terminal, and read the error
- **No `print` in a local server.** Use logging

## Practice

1. Build the server and run all commands from 2.2. Compare your output with the book
2. Add a second tool, `list_movies`, that returns all movies of tonight. Check it with `fastmcp list`
3. Connect the server to Claude and ask: "What can I watch tonight at 4?" Which tool does it use?
4. Remove `@mcp.tool` and look at the list again. Then put it back
5. Write a wrong path into the settings file, restart Claude, and find the message in the log

## How this chapter was checked

- **Run on 2026-12-28 and 29** with FastMCP 4.2.12, MCP SDK 2.4.1, Python 3.13 and Inspector 2.21.0, on Linux. All output blocks are real. Start-up messages of the server are left out, and in 2.4 and 2.5 the paths are changed to an example
- **Checked:** the command from the settings file was started the way an app starts it, and it answered. Claude Code connected to the server
- **Not checked:** Claude Desktop itself, and Windows. These steps come from the official pages below
- The stories, the 🎤 answers, the tables and the interview questions are *added by Claude*

## Sources and further reading

- MCP docs: [Connect to local servers](https://modelcontextprotocol.io/docs/2026-07-28/develop/connect-local-servers), [Debugging](https://modelcontextprotocol.io/docs/2026-07-28/tools/debugging), [Inspector](https://modelcontextprotocol.io/docs/2026-07-28/tools/inspector) and [SDKs](https://modelcontextprotocol.io/docs/2026-07-28/sdk)
- FastMCP docs: [Quickstart](https://gofastmcp.com/docs/getting-started/quickstart), [Installation](https://gofastmcp.com/docs/getting-started/installation) and [Claude Desktop](https://gofastmcp.com/docs/integrations/claude-desktop)
