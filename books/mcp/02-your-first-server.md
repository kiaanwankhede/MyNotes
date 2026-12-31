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

In Chapter 1, I said that MCP is only an agreement about messages. So in theory you could write a server that reads these messages, understands them and answers them, all by hand. Nobody does that. A library handles the messages, and you write only what is special about your cinema. The library in this book is **FastMCP**.

**First we need a folder with FastMCP in it.** `uv` creates the project and installs the package:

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

You see two versions. The first is FastMCP, the second is the official MCP package that FastMCP uses inside. Section 2.6 explains how they belong together.

**Now the server.** Read it once from top to bottom. I'm sure that you understand most of it already:

```python
from fastmcp import FastMCP

mcp = FastMCP("Cinema")

SHOWS = {"Dune": "7:00 PM, 9:30 PM", "Inside Out": "4:00 PM"}


@mcp.tool
def check_showtimes(movie_title: str) -> str:
    """Get tonight's showtimes for one movie."""
    no_show = f"{movie_title} is not showing tonight."
    return SHOWS.get(movie_title, no_show)


if __name__ == "__main__":
    mcp.run()
```

That's a complete MCP server. Let's go through it like a teacher with a pointer.

**`mcp = FastMCP("Cinema")`** creates the server object. At this moment it's an empty box with a label. Nothing is running yet.

**`@mcp.tool`** puts your function into the box. In LangChain you wrote `@tool`, and the function became a tool for **your** agent. Here you write `@mcp.tool`, and it becomes a tool for **every** app that speaks MCP. The function itself is the same.

But what does this line really do? It **reads** your function and writes down three things:

| FastMCP reads | And makes from it |
|---|---|
| The name `check_showtimes` | The tool's name |
| The docstring | The description, which tells the model what the tool is for |
| `movie_title: str` | The input: one text, and it's required |

So the type and the docstring aren't decoration here. In a normal program you could leave them out and everything would still work. In an MCP server they are the only things that the model gets to know about your tool.

**`mcp.run()`** starts the server, and now it waits for messages.

**And that leads to the first surprise.** When you type `uv run server.py`, you see a banner, and then... nothing. No result, no new line. Many people think that it hangs and look for the mistake.

There is none. Think of a waiter in an empty restaurant. The waiter stands there, ready, and does nothing, because there's no guest. Your server does exactly that: it waits for an app that asks something. Stop it with `Ctrl+C`. In the next section, you are the first guest.

## 2.2 Does it work? Test it without AI

> [!IMPORTANT]
> **🎤 "Your tool doesn't work in the AI app. Where do you look first?"**
>
> *"I take the model out. I list the tools and call the tool myself, in the terminal or in the Inspector. If it fails there, the server is the problem. If it works, I look at the descriptions and at the app."*

You could connect the server to Claude now and ask about Dune. Why don't we? Imagine that the answer is wrong. Whose fault is it? Perhaps your function has a bug. Perhaps the model chose the wrong tool. Perhaps the app couldn't start the server. You'd have three suspects at once.

So we do what every electrician does: test one part at a time. We leave the model out and play the app ourselves. Remember the nine steps from 1.4? The app does two things with a server: it **asks for the tools**, and it **calls one**. FastMCP has a command for each.

**First: which tools are there?**

```bash
uv run fastmcp list server.py
```

```output
Tools (1)

  check_showtimes(movie_title: str) -> str
    Get tonight's showtimes for one movie.
```

These were steps 1 and 2. Notice that you didn't start the server yourself. The command started `server.py` as a second program, sent it the question, printed the answer, and stopped it again. Claude will do the same later.

**Second: call it.**

```bash
uv run fastmcp call server.py check_showtimes movie_title=Dune
```

```output
{
  "result": "7:00 PM, 9:30 PM"
}
```

Steps 5, 6 and 7. The tool works. Now let's be nasty, because a test that only tries the good case isn't worth much. A movie that isn't on:

```bash
uv run fastmcp call server.py check_showtimes movie_title=Barbie
```

```output
{
  "result": "Barbie is not showing tonight."
}
```

And a call without any movie:

```bash
uv run fastmcp call server.py check_showtimes
```

```output
Error: Missing required arguments: movie_title

  check_showtimes(movie_title: str) -> str
```

**Stop here for a second.** You never wrote a check for a missing title. Who found the mistake? FastMCP did, because you wrote `movie_title: str` without a default value. From that it knows: this input must be there. The call never reached your function.

**How does FastMCP pass this knowledge on to the model?** Ask for the list again, this time with the inputs:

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

The part after `Input:` is a **JSON Schema**, a standard way to describe data. Read it like a form: there's one field, `movie_title`. It's a text (`string`). It's required. And no other fields are allowed (`additionalProperties: false`).

This is **everything** that the model gets: name, docstring, schema. It never sees your Python code. If your docstring is vague, the model is as helpless as a new colleague with an unlabelled button. Chapter 4 is all about that.

**One last way to test: from Python.** Later your own programs will use the server too, so here is the same in code:

```python
import asyncio
from pathlib import Path

from fastmcp import Client


async def main():
    async with Client(Path("server.py")) as client:
        tools = await client.list_tools()
        print("Tools:", [tool.name for tool in tools])

        dune = {"movie_title": "Dune"}
        result = await client.call_tool("check_showtimes", dune)
        print("Answer:", result.data)


asyncio.run(main())
```

```output
Tools: ['check_showtimes']
Answer: 7:00 PM, 9:30 PM
```

Do you recognise the class? This `Client` is the **client** from Chapter 1, the phone line to exactly one server. `async with` picks up the phone and hangs up at the end. `list_tools` is step 1, and `call_tool` is step 5.

## 2.3 The Inspector: see your server in the browser

> [!IMPORTANT]
> **🎤 "What is the MCP Inspector?"**
>
> *"It's the official test tool for MCP servers. It opens in the browser and shows all tools of a server. I can fill in the inputs, run a tool, and see the result and the messages, without any AI model."*

The terminal is quick, but it shows you only what you ask for. Sometimes you want to **look around**: all tools at once, their inputs, the raw messages. For that there's the Inspector.

I called us electricians before, so let me stay with that. You don't plug an expensive TV into a socket to find out whether it works. You take a small tester. The Inspector is this tester, and Claude is the TV. In the words of Chapter 1: the Inspector is a **host without a model**. Where the model would choose a tool, you choose it with the mouse.

Type this in your `cinema` folder:

```bash
npx @modelcontextprotocol/inspector uv run server.py
```

Read the command in two halves. `npx @modelcontextprotocol/inspector` starts the Inspector. Everything after it, `uv run server.py`, is the command that the Inspector uses to start **your server**. Keep this idea in mind, because Claude needs exactly the same information in the next section.

A page opens in your browser. Then:

1. Switch the server on. The dot becomes green
2. Click **Tools**, and then **Check Showtimes**
3. Type `Dune` into `movie_title`
4. Click **Execute Tool**

![The Inspector after a call: the tool on the left, the input and the result on the right](images/inspector-tool.png)

**Look at the form in the middle.** Nobody drew it. The Inspector read the JSON Schema from 2.2 and built a field for each input. `movie_title` has a red star, because the schema says `required`. So when a field is missing or has a strange name here, you know that your function's inputs aren't described well, and the model has the same problem.

> [!TIP]
> **Which one do I take?** The terminal is faster for a quick check. The Inspector is better when you want to see everything at once, or try many inputs.

## 2.4 Connect it to Claude

> [!IMPORTANT]
> **🎤 "How does Claude Desktop find your local server?"**
>
> *"There is a settings file with a list of servers. For each one it says which command starts it. When Claude Desktop starts, it runs these commands, asks each server for its tools, and offers them to the model."*

The tool works, so now the real guest may come. Here is a thought that confuses many beginners: "I'll start my server, and then Claude connects to it." For a local server, it's the other way round. **You don't start the server. Claude does.**

So Claude needs to know only one thing: which command it should run. That's written in a settings file. FastMCP can write it for you:

```bash
uv run fastmcp install claude-desktop server.py --project .
```

```output
Successfully installed 'Cinema' in Claude Desktop
```

**Don't stop there. Look at what it wrote,** because sooner or later you'll have to repair such an entry by hand. In Claude Desktop, open **Settings → Developer → Edit Config**. On Windows, the main part looks like this:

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

*The command also writes some empty fields. They are left out here.*

It looks technical, but it's only one line for the terminal, cut into pieces. Put `command` and `args` together again, and you get:

```text
uv run --project C:\Users\you\cinema --with fastmcp fastmcp run C:\Users\you\cinema\server.py
```

Now read it as a sentence: "`uv`, use the packages of the folder `cinema`, and let FastMCP run the file `server.py`."

**Why are the paths so long?** Because Claude doesn't sit in your `cinema` folder. When you type `server.py` in the terminal, your computer looks in the folder where you are. Claude starts somewhere else and would find nothing. So a full path is a must. And in this file, Windows needs `\\` instead of `\`, because a single `\` has a special meaning in JSON.

Every server that you connect later, also other people's, gets an entry like this one, next to `"Cinema"`.

**Now close Claude Desktop completely and open it again.** It reads the file only when it starts. On Windows, closing the window may not be enough: also quit it in the corner next to the clock.

**What happens at this start?** Claude goes through the list, runs the command for each server, and asks each one: "Which tools do you have?" So your waiter from 2.1 finally has a guest.

Click the **plus** below the chat and look under **Connectors**: your server should be there. Then type:

> When is Dune on tonight? Use the cinema.

Claude asks whether it may use `check_showtimes`. That's the gap from 1.4, between the model's wish and the call. If you allow it, Claude calls your function and answers with 7:00 PM and 9:30 PM.

> [!WARNING]
> **Think before you click "always allow".** This server only reads. For a tool that books or deletes something, let Claude ask you every time.

**Do you use Claude Code?** The idea is the same: a name, and the command that starts the server. Everything after `--` is that command:

```bash
claude mcp add cinema -- uv run --project C:\Users\you\cinema C:\Users\you\cinema\server.py
claude mcp list
```

```output
cinema: uv run --project C:\Users\you\cinema C:\Users\you\cinema\server.py - √ Connected
```

This works only in the folder where you typed it. Write `--scope user` after `add`, and it works in every folder. VS Code can use your server too: [this page](https://code.visualstudio.com/docs/agent-customization/mcp-servers) shows how.

## 2.5 "Server disconnected": find the mistake

> [!IMPORTANT]
> **🎤 "Your server works in the Inspector, but Claude shows 'disconnected'. What do you do?"**
>
> *"Then the code is fine, and the start is the problem. I take the exact command from the settings file and run it in a terminal. Usually I see the reason at once: a wrong path, or a missing package. Then I look into Claude's log files. And I make sure that nothing else writes to standard output, because the messages travel there."*

Sooner or later, everybody sees this message. It tells you almost nothing, so let's think about what it can mean.

From 2.4 you know that Claude **starts** your server as a program. "Disconnected" means: this program ended, or it never started. Python did print a reason, but it printed it to a place that you don't see. So the best trick follows by itself: **do what Claude does, but where you can watch.** Copy the command from the settings file and run it in a terminal.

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

Claude would only say that the connection was closed. Here you read the real reason in the last line.

**The usual mistakes,** and nearly all of them come from one fact: Claude's surroundings aren't the same as your terminal's.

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

**Still stuck?** Claude writes log files, and there you find what your server printed. On Windows:

```powershell
type "$env:AppData\Claude\logs\mcp*.log"
```

### The famous `print` problem

There's one more reason, and interviewers love it. To understand it, you must know **where** the messages between Claude and your server travel.

Every program has three standard channels: one for input (`stdin`), one for normal output (`stdout`) and one for errors (`stderr`). When Claude starts your server, it writes its messages into the server's **input** and reads the answers from the server's **normal output**. No network, just these two channels.

And where does Python's `print` write? Into the normal output as well. So imagine two people on the phone, and a third one shouts "Somebody asked for Dune!" into the line. The app expects a message in a fixed format and gets a sentence. A patient app ignores it. Another one hangs up.

I put two `print` lines into the server and looked at what came out:

| Where the `print` is | Where the text landed |
|---|---|
| Inside the tool | **Not** in the conversation. FastMCP moves it to `stderr` |
| At the top of the file | **In** the conversation, before the first message |

So FastMCP protects you inside a tool, but not everywhere, and a package that you import may print something too. The clean solution: **no `print` in a local server.** Use logging, because it writes to `stderr`, the third channel, which the conversation doesn't use:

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

When you look for examples on the internet, you'll find two packages, `fastmcp` and `mcp`. Which one is right? Both. `mcp` is the **official SDK**: it knows the messages and offers a simple server. `fastmcp` sits on top of it and adds what you need around it. The commands `fastmcp list` and `fastmcp call` from 2.2 were such extras.

Here is the same server with the official SDK. Try to find the three lines that are different:

```python
from mcp.server import MCPServer

mcp = MCPServer("Cinema")

SHOWS = {"Dune": "7:00 PM, 9:30 PM", "Inside Out": "4:00 PM"}


@mcp.tool()
def check_showtimes(movie_title: str) -> str:
    """Get tonight's showtimes for one movie."""
    no_show = f"{movie_title} is not showing tonight."
    return SHOWS.get(movie_title, no_show)


if __name__ == "__main__":
    mcp.run()
```

It's the import, the server object, and `@mcp.tool()` with brackets. Called by a client, it gives the same answer:

```output
7:00 PM, 9:30 PM
```

And that's the point of a protocol: Claude can't tell which library you used. There are official SDKs for ten languages, among them TypeScript, C#, Go, Java and Rust, and the app doesn't notice the difference there either.

> [!WARNING]
> **Old examples on the internet.** Many start with `from mcp.server.fastmcp import FastMCP`. That was version 1 of the official SDK. In version 2, the class is called `MCPServer`.

> [!TIP]
> **Pin the version at work.** FastMCP says that even small updates can change things. `uv` helps you: it writes the exact versions into `uv.lock`. Put this file into Git too.

## 2.7 The Inspector in the terminal

*Later reading.*

The Inspector from 2.3 also works without a browser. Why would you want that? Because a script can't click. If you want an automatic check before each release, a program has to run the tool and read the answer:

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

`fastmcp call` showed you a tidy version. This one is closer to the real message, and you can already discover something in it: the answer is there **twice**. `content` holds it as text for the model, and `structuredContent` as data for programs. `isError` says whether the tool failed. Chapter 4 explains all three.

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

- **Run on 2026-12-28, 29 and 31** with FastMCP 4.2.12, MCP SDK 2.4.1, Python 3.13 and Inspector 2.21.0, on Linux. All output blocks are real. Start-up messages of the server are left out, and in 2.4 and 2.5 the paths are changed to an example
- **Checked:** the command from the settings file was started the way an app starts it, and it answered. Claude Code connected to the server
- **Not checked:** Claude Desktop itself, and Windows. These steps come from the official pages below
- The explanations, the stories, the 🎤 answers, the tables and the interview questions are *added by Claude*

## Sources and further reading

- MCP docs: [Connect to local servers](https://modelcontextprotocol.io/docs/2026-07-28/develop/connect-local-servers), [Debugging](https://modelcontextprotocol.io/docs/2026-07-28/tools/debugging), [Inspector](https://modelcontextprotocol.io/docs/2026-07-28/tools/inspector) and [SDKs](https://modelcontextprotocol.io/docs/2026-07-28/sdk)
- FastMCP docs: [Quickstart](https://gofastmcp.com/docs/getting-started/quickstart), [Installation](https://gofastmcp.com/docs/getting-started/installation) and [Claude Desktop](https://gofastmcp.com/docs/integrations/claude-desktop)
