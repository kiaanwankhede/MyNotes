# Chapter 2: How do I build my first server and connect it?

*You write a small server, try it without an AI, connect it to a real app, and learn where to look when nothing happens.*

> [!NOTE]
> **How to read this chapter**
> - The example is the online shop from Chapter 1. Its server has one tool that finds the status of an order
> - You don't need to run the code. The outputs come from real runs. Where I shortened one, the text says so
> - You need to know from Chapter 1 what a host, a client and a server are ([1.2](01-what-is-mcp.md))
> - The commands are for the PowerShell terminal on Windows. Where macOS and Linux differ, the text says so
> - I ran them in their Linux form. I couldn't test Windows or Claude Desktop. For these, the text follows the official pages

## 2.1 How do I write a small server?

> [!IMPORTANT]
> **🎤 "How do you build an MCP server in Python?"**
>
> I write a normal function and put `@mcp.tool` above it.
>
> - FastMCP makes the tool from it: the name comes from the function's name, the description from the docstring, and the inputs from the parameters and their type hints.
> - Then `mcp.run()` starts the server.
> - By default the transport is stdio: the app starts my program, writes messages to its standard input and reads the answers from its standard output.
> - I install a fixed version, because the libraries still change a lot.

**The problem.** In Chapter 1 you saw a server with a few lines of code. Three questions stayed open.

- What do you install?
- What does each line do?
- And how can an app talk to a program that has no window and no web address?

**In short: you install one Python package, FastMCP. The lines put your function on the list of a server. And the app starts your program itself and talks to it through its input and output.**

### Step 1: install

Make a folder for the server, for example `C:\shop`. Open PowerShell in this folder and type:

```bash
python -m venv .venv
.venv\Scripts\activate
pip install fastmcp==4.2.12
```

- **Line 1** creates a **virtual environment** in the folder `.venv`. That is a separate place for the Python packages of this one project, so that other projects can't disturb it
- **Line 2** switches it on, but only for this terminal window. You then see `(.venv)` at the start of the line. In a new window you need this line again. On macOS and Linux it is `source .venv/bin/activate`
- **Line 3** installs FastMCP. You need Python 3.11 or newer

(If PowerShell answers that running scripts is disabled, the Python documentation gives this line to allow it for your user: `Set-ExecutionPolicy -ExecutionPolicy RemoteSigned -Scope CurrentUser`.)

**Why the exact version, `==4.2.12`?** Without it you get the newest version of the day. The makers of FastMCP say that even a small step, such as from 4.1 to 4.2, can contain changes that break your code. They recommend an exact version for real projects. You saw in [1.7](01-what-is-mcp.md) what happens otherwise: the first line of an old example fails.

Now check what you have:

```bash
fastmcp version
```

```output
FastMCP version:   4.2.12
MCP version:        2.4.1
Python version:   3.13.18
```

(I left out two lines and some spaces.) "MCP version" is the version of the official Python package that FastMCP uses inside. It is not the version of the protocol. The protocol versions have a date as a name.

### Step 2: write the server

This is the whole file `shop_server.py`:

```python
from fastmcp import FastMCP

mcp = FastMCP("Shop")
ORDERS = {
    "A17": "shipped on 12 May",
    "B42": "waiting for payment",
}

@mcp.tool
def order_status(order_id: str) -> str:
    """Find the status of one order."""
    return ORDERS.get(
        order_id, "order not found")

if __name__ == "__main__":
    mcp.run()
```

Let us go through it slowly:

- **`FastMCP("Shop")`** creates a server. "Shop" is the name that it tells the apps
- **`ORDERS`** is our data. In a real shop this is a database or an API
- **`@mcp.tool`** puts the function on the list of tools. Such a line with `@` above a function is called a **decorator**
- **`order_id: str`** is the input. The type hint `str` says that it is a text. It is required, because it has no default value
- **`"""Find the status of one order."""`** is the docstring. It becomes the description that the AI model reads
- **`mcp.run()`** starts the server. It waits for messages

**The type hint and the docstring do real work here.** In a normal Python program they are mostly notes for people. Here FastMCP reads them and builds the tool from them. This command starts the server, asks it for its list of tools and stops it again:

```bash
fastmcp list shop_server.py
```

```output
Tools (1)

  order_status(order_id: str) -> str
    Find the status of one order.
```

(I left out the log lines at the start.) The name, the input and the description are there, and you didn't write any MCP message yourself. Chapter 4 shows how to write a description that the AI understands well.

(`if __name__ == "__main__":` is normal Python. The line below it runs only if you start this file directly, and not if another program imports it. `fastmcp` imports your file. When I left this line out, `fastmcp call` failed.)

### Step 3: how do the app and the server talk?

Through the input and the output of your program. The app writes a message into the input and reads the answer from the output. So no window and no web address are needed.

If you start the file yourself with `python shop_server.py`, you see a banner with the name FastMCP, and then nothing more happens. **It isn't broken.** It waits for messages, and you haven't sent any. Stop it with Ctrl+C. If that isn't enough, press Enter, too. A long error text at the end is normal here.

Normally you don't start it yourself. **The app starts it.** This is the standard way for a server on your own computer, and it is called **stdio**, short for "standard input and output".

**An everyday example.** Think of an expert who works in a closed room. The door has two slots.

Through the first slot, somebody pushes a question in on a piece of paper. Through the second slot, the expert pushes the answer out. The expert also has a notebook on the desk, for notes that are not answers.

The important rule: **only answers go through the second slot.** If the expert pushes a shopping list through it, the person outside will try to read it as an answer.

**Now the technical part.** A program that is started in a terminal, or by another program like here, has three such channels:

| Channel | In the example | What MCP uses it for |
|---|---|---|
| **stdin**, standard input | The first slot | The app writes its messages here |
| **stdout**, standard output | The second slot | The server writes its MCP messages here, mostly answers, **and nothing else** |
| **stderr**, standard error | The notebook | Notes for people: what the server is doing, warnings, errors |

**And the banner that you saw at the start?** It goes to stderr, so it is allowed. I checked: on stdout, FastMCP writes only messages.

You know stdout already, perhaps without the name: `print()` normally writes there. That is why a simple `print()` in a server can cause trouble. Section 2.4 shows it.

```mermaid
%%{init: {"sequence": {"diagramMarginX": 4, "actorMargin": 60, "width": 130, "messageFontSize": 17, "actorFontSize": 17, "noteFontSize": 16, "mirrorActors": false}}}%%
sequenceDiagram
    participant A as App
    participant S as Your server
    A->>S: starts the program
    A->>S: stdin: "which tools?"
    S-->>A: stdout: order_status
    A->>S: stdin: "call it with A17"
    S-->>A: stdout: shipped on 12 May
    A->>S: closes stdin
    Note over S: stops
```

*The app starts the server, talks to it and ends it.*

Each message is **one line** of JSON. I sent such a line to our server by hand. This is the answer, in a shortened form and with line breaks so that you can read it:

```output
{
  "jsonrpc": "2.0",
  "id": 2,
  "result": {
    "content": [
      {
        "type": "text",
        "text": "shipped on 12 May"
      }
    ],
    "isError": false
  }
}
```

It is the result that you know from 1.2. Chapter 3 goes through the complete messages. For now, three facts about stdio are enough:

- **There is no address and no port.** The two programs are connected directly
- **Each app starts its own copy.** If Claude Desktop and Cursor both use your shop server, two copies are running. Something that one copy keeps in memory is not known to the other one
- **The server lives as long as the app needs it.** The app ends it by closing its stdin

**How the example fits.** The expert is the server, and the person at the door is the client in the app. The two slots are stdin and stdout, and the notebook is stderr.

**The limit.** stdio works only if the app and the server are on the same computer. If the whole support team wants to use one server, it needs to run on the network with the other standard way, Streamable HTTP. (Such a way to carry messages is called a **transport**. stdio is one, Streamable HTTP is the other.) The function `order_status` stays the same. Chapter 7 shows it.

## 2.2 How do I try it without an AI?

> [!IMPORTANT]
> **🎤 "How do you test an MCP server?"**
>
> First without an AI.
>
> - With the MCP Inspector I see the list of tools, call each one with good and bad inputs, and look at the exact result. That tells me that the server works.
> - It doesn't tell me that a model will choose the right tool. For this I test in the real app, with the questions that users really ask.

**The problem.** Suppose you connect the server to an AI app at once, and the answer is wrong. What is the reason? You can't tell yet. Maybe the server didn't start. Maybe the tool has a bug. Maybe the model chose another tool, or none. These are four suspects at the same time. It is easier to check the server alone first.

**An everyday example.** The shop gets a new phone number for customers. Before you print it on the bills, you call it yourself. Does it ring? Does the right person answer? If yes, the line works. But this doesn't tell you whether customers will find the number on the bill, and whether they will understand when to call it.

**Now the technical part.** The official tool for the "test call" is the **MCP Inspector**.

- It is a client without an AI: **you** take the place of the model and choose the tool and the inputs. It runs in your browser.
- It needs **Node.js**, a program that runs JavaScript outside the browser. Type `node --version` to see if you have it. If not, you get it from nodejs.org.
- (You can also skip the Inspector: "The same test in the terminal" below needs only FastMCP.)

You start it like this, in the folder with the active environment:

```bash
npx `
  @modelcontextprotocol/inspector `
  python shop_server.py
```

- The sign at the end of a line says that the command goes on in the next line. (On macOS and Linux, use `\` for this.)
- `npx` downloads the Inspector and runs it. (I used version 2.21.0. To get exactly this one, write `@2.21.0` behind the name.)
- The last line is the command that starts **your** server.

Then a page opens in the browser.

- On the card of your server, you click the switch to connect.
- Then you open **Tools**, choose `order_status`, type `A17` and click **Execute Tool**.

This is the whole page after that. I added the red numbers:

![The whole page of the MCP Inspector, with five numbered areas](images/inspector-window.png)

*A real call in the Inspector, version 2.21.0. The input is `A17`, and the answer is `shipped on 12 May`.*

**What do you see here?** On the left and in the middle you do what the model normally does: choose a tool and fill in the inputs. On the right you watch what the two programs say to each other. Here are the five areas:

- **1, the tabs:** what the server can offer. Besides **Tools** there are **Prompts** and **Resources**. Our server has none of these two; Chapter 5 explains them. **Servers** leads back to the switch
- **2, the list of tools:** we have only one
- **3, the form:** the Inspector doesn't see our code. It knows only what the server tells it: the name, the description and the inputs. From this it built the form. The red star means "required"
- **4, the answer:** **Result** is the text. Many apps give this text to the model. **Structured Output** is the same answer as JSON, so that programs can read it easily. FastMCP adds it because of `-> str`. Chapter 4 explains when you need it
- **5, the watching side:** the tab **Protocol** lists every message, the newest on top. You see our call, `tools/call`, and below it the questions that the Inspector asked when it connected. If you open a message, you see exactly what was sent and what came back

**When do you look at 5?** When an answer is not what you expected. Then you see whether the input was already wrong or only the answer. Be careful with the green **OK** there. It means only: an answer came. Whether the tool worked, you see inside the message: `"isError": true` means that it failed.

**If the page can't connect to the Inspector,** look at the address. The terminal prints a link with a long secret text at the end, the **token**. Open exactly this link. The Inspector can start programs on your computer, so it doesn't let every web page in.

### What if the server doesn't start?

Then the card turns red, and the reason is in the tab **Console**. I tried it with a server that needs a key, and I left the key out:

![A server that did not start: the red card and the Console](images/inspector-failed.png)

*Above: the card of the server. Below: the Console of the same attempt.*

The card says only **Connection closed**. That means: the program has ended. It doesn't say why. The **Console** shows what the program wrote to stderr (2.1), and there is the reason: `KeyError: 'SHOP_API_KEY'`. The key was missing. Section 2.4 comes back to this case.

So remember the order: red card, then Console. A missing package or a mistake in the code at the start shows up there in the same way.

### What else can the Inspector do?

You should know that these things exist. You open them when you need them:

- **Old or new protocol.** The small word **Legacy** in area 5 means that the Inspector uses the old way with a handshake, version `2025-11-25`, and not the current one from July 2026. That is not an error in your code. It is the default, and FastMCP 4 can do both. To see the new way, write `--protocol-era modern` before `python`
- **Call History.** Under the answer, the Inspector keeps your last calls. You can tick two and compare them: what was different in the input, and what in the answer?
- **Load test.** The button next to **Execute Tool** calls the tool many times and shows how many calls failed and how long they took. Each call is real. So don't do it with a tool that cancels orders or sends mails
- **Network.** For a server with a web address, this tab takes the place of the Console and shows the HTTP requests. It helps when a login or a proxy is in the way (Chapters 7 and 8)

### Try the bad cases, too

A tool that works with A17 is only half tested. These three calls belong to each tool:

| Input | What comes back | Good? |
|---|---|---|
| `order_id` = `A17` | `shipped on 12 May` | Yes |
| `order_id` = `Z99`, which doesn't exist | `order not found`, marked as a normal result | Yes, for now. Chapter 4 looks at errors |
| `order` = `A17`, a wrong name for the input | An error: `Missing required argument` | Yes. The function didn't run at all |

The form can't send the last row: as long as `order_id` is empty, the button **Execute Tool** stays grey.

- But in **Protocol**, each message has a button **Edit and replay** (the pencil). There you can change a call that you already made and send it again, also with a wrong name.
- FastMCP knows the inputs from the first line of your function and checks them **before** it calls it.
- A model can send wrong inputs, so you will be glad about this.

### The same test in the terminal

You don't always want to click. FastMCP can do the same call with one command:

```bash
fastmcp call shop_server.py `
  order_status order_id=A17
```

```output
{
  "result": "shipped on 12 May"
}
```

(I left out the log lines at the start.)

The Inspector has a mode for the terminal as well, with `--cli`. Such commands can run by themselves after each change of the code. Chapter 6 builds real tests.

### What a green result does not prove

This is the part that people forget. You called the tool **by its name**. A user doesn't do that. A user writes "Has my parcel left yet?", and then the model has to find out that `order_status` is the right tool.

| Question | Does the Inspector answer it? |
|---|---|
| Does the server start? | Yes, on this computer and from this folder |
| Are the tools on the list? | Yes |
| Does the tool give the right answer? | Yes, for the inputs that you tried |
| Will the model choose this tool? | **No** |
| Will the model fill in the right inputs? | **No** |
| Will my app find and start the server? | **No.** The app starts it in another way, see 2.3 |

**How the example fits.** The Inspector is your own test call. The model is the customer who reads the bill: the number works, but will the customer call it?

**The limit.** For the last three questions you need the real app and real questions. Section 2.3 connects it, and Chapter 11 shows how to measure whether the model chooses well.

## 2.3 How do I connect it to a real app?

> [!IMPORTANT]
> **🎤 "How does an app like Claude Desktop find your server?"**
>
> - For a local server there is a config file in JSON. It says which program to start, with which arguments, and which environment variables to pass.
> - The app doesn't start in my project folder, so I write full paths.
> - Keys belong in the environment variables and not in the code.
> - When the model wants to call a tool, the app can ask the user first, and that is an important protection.

**The problem.** The server works in your terminal. But Claude Desktop doesn't know that it exists. It also doesn't know where your Python is, in which folder the file lies, or which key the server needs.

**An everyday example.** You order a taxi to your home. "The second house after the bakery" is clear to you, because you know where you are standing. The driver starts somewhere else. The driver needs the **full address**: street, number, town. And if there is a gate, the driver needs the code, too.

**Now the technical part.** We use **Claude Desktop**, because it can start a local server on your computer. In the settings, open **Developer** and click **Edit Config**. (In newer versions, the local servers are under **Desktop app**, then **Manage** next to Extensions. If you don't find the button there, open the file yourself.) A file with the name `claude_desktop_config.json` opens. It lies here:

- **Windows:** `%APPDATA%\Claude\`
- **macOS:** `~/Library/Application Support/Claude/`

This goes into it. If the file has something in it already, don't delete that. Add only the part `mcpServers`, with a comma between the two parts:

```json
{
  "mcpServers": {
    "shop": {
      "command":
    "C:/shop/.venv/Scripts/python.exe",
      "args": [
        "C:/shop/shop_server.py"
      ]
    }
  }
}
```

- **`mcpServers`** is the list of all your servers. The name must be written exactly like this
- **`shop`** is a name that you choose. The app shows it
- **`command`** is the program to start. Here it is the Python **from our `.venv`**, because only this one has FastMCP
- **`args`** is what the program gets, one entry for each part. Here it is our file

It is like typing `python shop_server.py`, only with full addresses.

**Three details that often go wrong:**

- **Full paths.** You don't know in which folder the app starts your server. The official guide says to use absolute paths. That means paths that begin at the drive, such as `C:\`, or at `/` on macOS and Linux
- **`/` and not `\`.** Windows writes paths with `\`, but in JSON a single `\` has a special meaning. Then the file is broken, or the path is wrong. Write `/` or two backslashes, `\\`. The official guide allows both
- **No comments and no comma after the last entry.** JSON allows neither

On macOS and Linux, the Python is in `.venv/bin/python`, for example `/Users/you/shop/.venv/bin/python`.

Now **quit Claude Desktop completely** and start it again. To close the window is not enough. The official guide says that you need this after each change of the config file **and** after each change of your server's code. The old copy of your server keeps running until then.

After the restart, click the **+** next to the input field and then **Connectors**. Your server `shop` should be there. If it is not, go to 2.4.

(I tested such entries on Linux with other clients, and not with Claude Desktop itself. The clicks and the file name come from the official pages.)

**One more trap: files that your own code opens.** The same rule is true inside the server. `open("orders.csv")` looks in the folder where the app started, and there is no such file. In my test, the server stopped with `FileNotFoundError`. Start from the place of your own file:

```python
from pathlib import Path

HERE = Path(__file__).parent
FILE = HERE / "orders.csv"
```

### What happens when you ask a question?

Normally, the app first asks you for permission, and only then it runs the tool. You type: "Where is my order A17?" The model asks for the tool, and now the app shows a window: *may I run `order_status` from `shop`?* You see the inputs, and you can allow or refuse.

**Why does it ask?** Because the model can be wrong, and because a text that it reads can mislead it. To look up a status is harmless. To cancel an order is not. The specification says that there should always be a human who can refuse a tool call. It is a recommendation to the apps, and each app does it in its own way. Many also let you allow a tool permanently.

> [!TIP]
> **My advice:** allow tools permanently only if they just read something. For tools that change, send, pay or delete, let the app ask each time, and read the inputs before you click.

### Where do keys go?

Into an **environment variable**, and never into the code. That is a named value that a program gets when it is started. In real life, our server asks an API for the order, and the API wants a key. The server reads it like this:

```python
import os
import sys

KEY = os.environ.get("SHOP_API_KEY")
if not KEY:
    sys.exit("SHOP_API_KEY is missing")
```

In the config file, `env` gives the value to the server:

```json
{
  "mcpServers": {
    "shop": {
      "command": "...",
      "args": ["..."],
      "env": {
        "SHOP_API_KEY": "your-key"
      }
    }
  }
}
```

**"But I have set this variable on my computer already."** Don't rely on it. Some apps pass only a few variables on to a server, so your key doesn't arrive. I tested it with a variable that was set outside:

| Who started the server | What the server got |
|---|---|
| A client in Python with FastMCP | A handful of basic variables, such as `PATH`. **My variable was missing** |
| Claude Code, version 2.1.358 | All variables, mine too |

The official debugging page says it, too: a stdio server gets only a limited part of the variables. So write each variable that your server needs into `env`.

**The same thing happens when you test.** A key that I set in the terminal didn't reach the server in the Inspector or with `fastmcp call`. Section 2.4 shows a test that uses the config file with its key.

**And the second row is a warning.** Such an app gives a server **all** your variables. If you install a server from somebody else, it may be able to read every key in them.

**Why the `sys.exit` line?** Without a key, the server could start, show its tools, and fail only at the first question. It is better if it stops at once and says why. `sys.exit("...")` writes the text to stderr, the expert's notebook from 2.1, and ends the program.

**Is the key safe in the config file?** Only partly. It stands there as plain text. Never send this file to anybody, and never put it into Git. If a key was already pushed, delete it at the provider and make a new one, because it stays in the history of Git. For a team there are better ways:

- **Claude Code** and **Cursor** can read a project file that contains only the *name* of the variable. Each person sets the value on their own computer, and the app puts it into `env`. In Claude Code, the entry in `.mcp.json` looks like this: `"SHOP_API_KEY": "${SHOP_API_KEY}"`
- **Claude Desktop** can install a server as a **desktop extension**: a package with the ending `.mcpb`. A key that the package marks as sensitive is stored in the safe place of the operating system. This is also easier for colleagues who don't want to edit JSON

### Other apps, and your own agent

The idea is always the same: a program, its arguments, and its variables. The place differs:

| App | Where you add a local server |
|---|---|
| Claude Desktop | `claude_desktop_config.json` |
| Claude Code | The command `claude mcp add`, or `.mcp.json` in the project |
| Cursor | `.cursor/mcp.json` in the project, or in your home folder |
| VS Code | The command "MCP: Add Server" |
| ChatGPT, desktop app | Settings, **MCP servers**, **Add server**, then **STDIO** |
| ChatGPT in the browser | Can't start a program on your computer. It needs a server on the network |

Most of these files use the name `mcpServers`. An older format of VS Code uses `servers`. If you copy an entry and nothing happens, compare this word first.

**Claude Code** has a small trap. A server that you add with `claude mcp add` belongs only to the **project folder** where you are. In another project it seems to be gone. With `--scope user` it works in all your projects. With `--scope project` it goes into `.mcp.json`, which you can share with your team, and each person has to approve it first.

**Your own LangChain agent** can use the same entry. In 1.3 you gave `MCPAdapter` only a file. With a dictionary you can also give it the right Python and the key. `PYTHON` and `SERVER` are the two full paths, and `KEY` comes from an environment variable of your agent, not from the code:

```python
config = {"mcpServers": {"shop": {
    "command": PYTHON,
    "args": [SERVER],
    "env": {"SHOP_API_KEY": KEY},
}}}
async with MCPAdapter(config) as shop:
    tools = await shop.list_tools()
    print([tool.name for tool in tools])
```

```output
['order_status']
```

**One difference is important:** nobody asks for permission here. Claude Desktop has a window for that. In your own agent, the tool simply runs, unless you build the question yourself. [10.3](10-own-agent.md) shows how.

### What do `npx` and `uvx` mean as `command`?

**They are small starter programs: you give them the name of a package, they download it if it isn't there yet, and they run it straight away.** You see them in the README of many finished servers.

Why do you need them? Because an app must know which program it has to start, and there are two cases:

- **You wrote the server yourself.** The file is on your computer, so you give its path, as above
- **Somebody else wrote it.** You have no file, so there is no path to give. You know only the name of the package. `npx` or `uvx` does the rest

It is like a film. Your own server is a film that is saved on your laptop: you open the file. With `npx` and `uvx` you stream it: you say the title, and it is fetched and played.

In the config file, a finished server looks like this. `mcp-server-time` is a small server that tells the time:

```json
"time": {
  "command": "uvx",
  "args": ["mcp-server-time"]
}
```

Compare it with the entry of our shop: there is no path any more, only a name. When the app starts this server, three things happen:

1. The app runs `uvx mcp-server-time`
2. `uvx` looks whether the package is already saved on your computer. If not, it downloads it from PyPI, the public collection of Python packages
3. `uvx` starts the server. From here on, all is as with your own server: app and server talk over stdio

And when do you take which one? **You don't choose. It depends on the language in which the server was written,** and the README tells you:

| | `npx` | `uvx` |
|---|---|---|
| Server written in | JavaScript | Python |
| Downloads from | npm | PyPI |
| You install first | Node.js | uv |

With `npx` you often see `-y` as well. Normally, `npx` asks before it downloads something. `-y` means "yes, go on", because nobody can answer this question when an app starts the server.

Two things to watch:

- **You run somebody else's code, with your rights.** So check who made the package, and check each letter of its name. Wrong names that look right are a known trick
- **Without a version, you can get another one later.** At work, write it behind the name, for example `some-package@1.2.0`. This works with both

If somebody asks you about it in an interview: *"npx and uvx download a package and run it in one step, npx for JavaScript and uvx for Python. In an MCP config they start finished servers, so I give a package name instead of a path. At work I fix the version, because it is foreign code that runs with my rights."*

**How the example fits.** The config file is the note for the taxi driver. The full path is the full address, and the key in `env` is the code for the gate.

**The limit: a local server may do everything that you may do.** It runs under your user name. It can read your files and use the internet. MCP doesn't lock it in. For your own server that is fine. Before you connect somebody else's server, ask where it comes from, and write a fixed version into the command. Chapter 9 is about this.

## 2.4 My server does not show up. Where do I look?

> [!IMPORTANT]
> **🎤 "A local MCP server doesn't connect. How do you find the reason?"**
>
> - First I restart the app completely and read its log, because the server's own error message is often there.
> - If that isn't enough, I test the config entry outside the app, with the same command, the same paths and the same keys.
> - If it fails there, it's usually a wrong path, the wrong Python or a missing key.
> - If it works there, I ask what is different in the app: does it read another config file, does it find the program, and does my server print something to stdout?

**The problem.** The app often shows no useful message. The server is simply not there, or it says "disconnected". Then many people change five things at once, and in the end nobody knows what helped.

**An everyday example.** A lamp stays dark. You don't start by opening the wall. You take the lamp to another socket. If it is dark there, too, the problem is in the lamp. If it shines there, you look at the first socket next. One test has made the search much smaller.

**Now the technical part.** There are three steps: read, test outside, compare.

```mermaid
%%{init: {"themeVariables": {"fontSize": "17px"}, "flowchart": {"nodeSpacing": 18, "rankSpacing": 32, "padding": 8}}}%%
flowchart TD
    A["1. Restart the app,<br/>read the log"] -->|reason found| R[Repair it]
    A -->|nothing there| B["2. Test the entry<br/>outside the app"]
    B -->|fails| C["Read the line above<br/>Connection closed"]
    B -->|works| D["3. Compare the app<br/>and your test"]
```

### Step 1: restart the app and read the log

Quit the app completely and start it again. On Windows, also look at the small icons next to the clock. If the server is still missing, open the log. Claude Desktop writes two kinds of files:

- `mcp.log`: which servers it connected, and what went wrong
- `mcp-server-shop.log`: what **your** server wrote to stderr

You find them here:

- **macOS:** `~/Library/Logs/Claude`
- **Linux:** `~/.config/Claude/logs`
- **Windows:** the official pages don't agree. The MCP guide says `%APPDATA%\Claude\logs`, and Claude's own help page says `%LOCALAPPDATA%\Claude\logs`. Look in both. (These names with `%` stand for folders of your user. You can type them into the address line of the Explorer.)

**In Claude Code,** `claude mcp list` shows the state of each server. In my tests it only said "Connection closed" and not why. Then go on with step 2.

### Step 2: test the config entry without the app

In 2.1, `fastmcp list` got your Python file. It can also read a **config file**. Then it does what an app does: it takes `command`, `args` and `env` from the entry and starts the server with them. Use a terminal where `.venv` is active, and go to **another** folder first, because the app doesn't start in your folder either:

```bash
cd \
$dir = "$env:APPDATA\Claude"
fastmcp list `
  $dir\claude_desktop_config.json
```

(`cd \` goes to the top of the drive. `$dir` is the folder of the config file from 2.3. On macOS and Linux, write the full path of the file directly behind `fastmcp list`.) If the entry can start your server, you see the tool:

```output
Tools (1)

  order_status(order_id: str) -> str
    Find the status of one order.
```

(I left out the log lines at the start.) If not, you see the reason. I broke the entry on purpose, in five ways:

**1. The key is missing in `env`.** The first line comes from our own `sys.exit`:

```output
SHOP_API_KEY is missing
Error: Connection closed
```

**2. The entry says only `shop_server.py`,** without the full path. I was in the folder `/`, so Python looked for the file there:

```output
can't open file '//shop_server.py':
No such file or directory
Error: Connection closed
```

**3. It is the wrong Python,** one without FastMCP:

```output
ModuleNotFoundError:
No module named 'fastmcp'
Error: Connection closed
```

**4. The program doesn't exist.** I wrote `pyhton`:

```output
Error: Client failed to connect:
No such file or directory: 'pyhton'
```

**5. A single backslash in the JSON:**

```output
Error: Invalid JSON in ...:
Invalid \escape: line 1 column 37
```

(I shortened these messages and changed line breaks.)

Look at the first three. **"Connection closed" is not the reason.** It only says that the server program ended. The reason stands above it, and this text comes from **stderr**.

**If you have several servers in the file,** the command puts the server's name in front of each tool, such as `shop_order_status`. A broken server is then simply missing in the list, and its message stands above.

**"Why not just start my file with `python shop_server.py`?"** Because that tests something else. You are in the right folder, with the right Python. And the terminal doesn't know the `env` in your config file. So the test can fail although your config is right. It can also work although your config is wrong.

### Step 3: it works outside, but not in the app

Now you know that the paths, the Python and the keys are good. So look for what is different in the app:

1. **Does the app read this file?** See the part about Windows below
2. **Does the app find the program?** If `command` is only `python`, `npx` or `uv`, it may work in your terminal and not in the app. A terminal searches for programs in a list of folders. This list is the variable **PATH**. An app can have another list. The full path in `command` solves it
3. **Does your server print something to stdout?** One client may accept it, and another one may not

### The famous one: `print()`

You read this warning in many tutorials: "never use `print()` in a stdio server". The reason is the rule from 2.1: stdout belongs to the messages. The specification says that the server must not write anything there that is not a valid MCP message.

**Is it always a disaster?** No. I tried it with FastMCP 4.2.12 and three clients: the FastMCP client, the Inspector and Claude Code.

- **A `print()` inside the tool:** no harm. While the server is running, FastMCP sends such text to stderr
- **A normal `print()` before `mcp.run()`:** this text does go to stdout, but all three clients connected
- **The next one, also before `mcp.run()`:** it stopped the Inspector completely

```python
print("Loading orders... ",
      end="", flush=True)
mcp.run()
```

`end=""` means "no line break at the end", and `flush=True` means "send it at once". Programs do this to show that something is loading. Each MCP message is one line. So the first message now stands behind the text, in the same line:

```output
Loading orders... {"jsonrpc":"2.0", ...
```

The client expects JSON, but this line begins with "Loading". The Inspector waited 15 seconds for an answer that it could read, and then it gave up. The other two clients connected in spite of it. The FastMCP client reported an error first: `Invalid JSON`. So read what stands above the list in step 2, even if the list is there.

**What should you do?** Follow the simple rule: **no `print()` in a stdio server.** You don't know which client your users have, and in an older version or in another language nobody may catch the text for you. Write your notes with `logging`. Python sends them to stderr:

```python
import logging

logging.basicConfig(level=logging.INFO)
log = logging.getLogger("shop")

@mcp.tool
def order_status(order_id: str) -> str:
    """Find the status of one order."""
    log.info("looking for %s", order_id)
    return ORDERS.get(
        order_id, "order not found")
```

A call then writes this line to stderr. The answer goes to stdout as before:

```output
INFO:shop:looking for A17
```

The line with `basicConfig` is needed because Python normally shows only warnings and errors. **Be careful what you write into a log:** no keys, no passwords, no addresses of customers.

A library that you import can also print something at the start. If you can't find a `print()` in your own code, look there.

### The server is there, but the answer is wrong

This is another problem, and the log line helps here, too. Ask the app for order A17 and look for `looking for A17` in the log:

- **The line is not there.** Your function didn't run. The model didn't choose the tool, the user refused, or the input was wrong
- **The line is there.** Your function ran. Call it with the same input in the Inspector and look for the bug in your code

### Windows: you may be editing the wrong file

This one can cost hours, because there is no error message. Depending on how Claude Desktop was installed, Windows can keep a **second copy** of the config file for it. Then the button "Edit Config" opens one file, and the app reads the other one.

- **The normal place:** `%APPDATA%\Claude\`
- **The other copy, as users report it:** `%LOCALAPPDATA%\Packages\`, then a folder that begins with `Claude_`, then `LocalCache\Roaming\Claude\`

If the second file exists, put your entry there and restart the app completely. This comes from a public report from February 2026 that is still open. A comment there names yet another folder for newer versions. I couldn't test this. With a desktop extension (2.3) you avoid the problem, because you don't edit the file at all.

### The checklist

1. Did you quit the app completely after the last change, also after a change in the code?
2. What does the log say?
3. Does `fastmcp list` with the config file show the tool, from another folder?
4. Are all paths full paths, and is it the Python in `.venv`?
5. Are all keys in `env`?
6. Is it the file that the app really reads (Windows)?
7. Does anything print to stdout, also in a library?

**How the example fits.** The lamp is your config entry, and the other socket is `fastmcp list`. If the lamp shines there, look at the first socket: the app, its file and its PATH. But a lamp can also fit one socket and not another. That is the `print()` that only one client doesn't accept.

**The limit.** The list is for a server on your own computer. A server on the network has other problems: addresses, login, and proxies in between. Chapter 7 has its own list for that.

## What to remember

- **A tool is a function with `@mcp.tool`.** Its name, docstring and type hints become what the model sees
- **Install an exact version,** because the libraries change quickly
- **With stdio, the app starts your server.** stdin brings the questions, stdout the answers, and stderr takes your notes
- **The Inspector tests the server, not the model.** A green result doesn't mean that the model will choose the tool
- **The config file needs full paths,** and every key that the server needs goes into `env`
- **"Connection closed" is not the reason.** The reason is in stderr: in the log, or above this line in the terminal
- **Test the config entry itself,** and not only the file. Then paths and keys are tested, too
- **No `print()` in a stdio server.** Use `logging`

## Check yourself

Try to answer aloud before you open an answer.

<details class="qa"><summary>You start your server in the terminal, and nothing happens after the banner. Is it broken?</summary>

- No. It waits for messages on stdin
- Normally the app starts it and sends the messages
- Use the Inspector or `fastmcp call` to try it

</details>

<details class="qa"><summary>In the Inspector, your server turns red with "Connection closed". Where is the reason?</summary>

- In the Console tab. It shows what the program wrote to stderr before it ended
- Typical: a missing key or a package that isn't installed

</details>

<details class="qa"><summary>All tools are green in the Inspector, but in the chat the model never uses them. How can that be?</summary>

- In the Inspector, you chose the tool. In the chat, the model has to choose it
- It decides mainly with the name, the description and the inputs, so these may be unclear
- Also check that the app has really loaded the server

</details>

<details class="qa"><summary>Your server works in the terminal, but the app says "Connection closed". What do you check first?</summary>

- "Connection closed" only means that the program ended. The log or stderr has the reason
- If the log doesn't help, test the config entry with `fastmcp list` and the config file. This tests the paths, the Python and the key
- Common reasons: a path that isn't a full path, a Python without FastMCP, a key that is missing in `env`

</details>

<details class="qa"><summary>Your server needs a key. You have set it on your computer. Why can it still be missing?</summary>

- Some apps pass only a few variables on to a server
- So the key belongs into `env` in the config file
- The server should check it at the start and stop with a clear message

</details>

<details class="qa"><summary>Why is a print a risk in a stdio server, although it often works?</summary>

- stdout is the channel for the messages. Other text can destroy a message
- In the test, a print without a line break that was sent at once stopped one client, and two others went on
- You don't know which client your users have. `logging` writes to stderr, so it is safe

</details>

<details class="qa"><summary>You changed the code of a tool, but the app still does the old thing. Why?</summary>

- The app started your server earlier, and this old copy is still running
- Quit the app completely and start it again. To close the window is not enough

</details>

<details class="qa"><summary>A colleague wants to put the config file with the API key into Git. What do you say?</summary>

- No. The key stands there as plain text, and everybody with access to the repository could read it
- Put only the name of the variable into the shared file, and each person sets their own value
- If the key was already pushed, replace it with a new one

</details>

<details class="qa"><summary>Two apps on your laptop use the same stdio server. Do they share its memory?</summary>

- No. Each app starts its own copy
- If they must see the same data, keep it outside the program, for example in a database

</details>

## How this chapter was checked

- **Written on 31 December 2026** from the pages below, which I opened, and from my own tests. It is for protocol version `2026-07-28`
- **Code and outputs.** The Python code and the commands were run on Linux, with Python 3.13, FastMCP 4.2.12, the official package `mcp` 2.4.1, the Inspector 2.21.0, LangChain 1.7.1 and Claude Code 2.1.358. For the commands, I used the Linux form. The outputs are real. Where I shortened one or changed line breaks, the text says so, or you see three dots
- **The two pictures** are real screenshots from 1 January 2027. I added the red numbers, cut out the important part, and put the card and the Console of the same attempt together
- **`npx` and `uvx`:** I started one finished server with each of them on 1 January 2027, `mcp-server-time` and `@modelcontextprotocol/server-filesystem`, and both answered. The comparison with the film and the advice about versions are mine
- **Not tested:** Windows and Claude Desktop. The Windows commands and paths follow the official pages. The clicks in Claude Desktop come from the documentation and can change
- **From reports of users and not from official pages:** the second config file on Windows. The report shows that the problem exists, not how common it is
- **Only from my tests, not from a page:** that `fastmcp list` reads a config file, and what the three clients did with `print()`
- **My advice, not a rule:** the order of the steps in 2.4, and which tools to allow permanently

**Sources**

- FastMCP: [installation](https://gofastmcp.com/docs/getting-started/installation) · [Claude Desktop](https://gofastmcp.com/docs/integrations/claude-desktop) · [terminal commands](https://gofastmcp.com/docs/cli/client)
- MCP: [stdio](https://modelcontextprotocol.io/specification/2026-07-28/basic/transports/stdio) · [tools](https://modelcontextprotocol.io/specification/2026-07-28/server/tools) · [build a server](https://modelcontextprotocol.io/docs/2026-07-28/develop/build-server) · [connect a local server](https://modelcontextprotocol.io/docs/2026-07-28/develop/connect-local-servers) · [debugging](https://modelcontextprotocol.io/docs/2026-07-28/tools/debugging) · [security of local servers](https://modelcontextprotocol.io/docs/2026-07-28/tutorials/security/local-server-security)
- Inspector: [overview](https://modelcontextprotocol.io/docs/2026-07-28/tools/inspector) · [browser](https://modelcontextprotocol.io/docs/2026-07-28/tools/inspector/web) · [old and new protocol](https://modelcontextprotocol.io/docs/2026-07-28/tools/inspector/protocol-eras) · [load test](https://modelcontextprotocol.io/docs/2026-07-28/tools/inspector/load-testing)
- Apps: [Claude Desktop help](https://support.claude.com/en/articles/10949351-getting-started-with-local-mcp-servers-on-claude-desktop) · [Claude Code](https://code.claude.com/docs/en/mcp) · [Cursor](https://cursor.com/docs/mcp) (the page now uses the name Grok Build) · [ChatGPT](https://learn.chatgpt.com/docs/extend/mcp) · [VS Code](https://code.visualstudio.com/docs/agents/reference/mcp-configuration)
- Python: [virtual environments](https://docs.python.org/3/library/venv.html)
- Starters: [npx](https://docs.npmjs.com/cli/v11/commands/npx) · [uvx](https://docs.astral.sh/uv/concepts/tools/) · [mcp-server-time](https://pypi.org/project/mcp-server-time/)
- Reports: [Windows, wrong config file](https://github.com/anthropics/claude-code/issues/26073)
