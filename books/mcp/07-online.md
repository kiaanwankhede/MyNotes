# Chapter 7: How do I put it online?

*You learn to turn your server into a web service, to pack it, to find out why it fails online, to run several copies of it, and to change it without breaking anything for the people who use it.*

> [!NOTE]
> **How to read this chapter**
> - You need [2.1](02-first-server.md) (the small server), [3.3](03-one-tool-call.md) (old and new versions) and [6.5](06-real-server.md) (where a server keeps its data)
> - If you have little time, read 7.1, 7.2 up to "From the image to the public address", the list at the end of 7.3, and 7.4. Read 7.5 before you change a tool that others already use
> - 7.2 is the longest section. After step 3 is a good place for a break
> - Parts with "Only if …" in the heading are for special cases. Skip them if you don't have the case
> - **Until the login from Chapter 8 is there, use only invented data.** A server without a login is open to everybody who can reach its address

## 7.1 Local or online?

> [!IMPORTANT]
> **🎤 "Do you run an MCP server locally or remotely?"**
>
> It depends on what it works with.
>
> - If it needs the user's own files or programs, it runs locally, over stdio, one process for each app.
> - If many people need the same company data, it runs as a web service over Streamable HTTP.
> - Then there is one place for updates, keys and logs.
> - But then I also need a login, limits for each user, and a server that stays up, because one mistake hits everybody.

**The problem.** Your order server works on your laptop. Now 40 people in the support team want it. You could send the Python file to all of them. Each person needs Python, the packages, an entry in the config and the password for the database. Next week you repair a mistake. How many of the 40 have the new version on Friday?

**An everyday example.** A town prints a guide with the opening hours of all its offices, and every family gets one. The guide is always at hand. But when an office changes its hours, thousands of guides are wrong, and nobody can call them back.

The other way is one information desk with a phone number. A change is made in one place, and everybody hears it with the next call.

But if the desk is closed, *nobody* gets an answer. And somebody has to pay the person at the desk.

**Now the technical part.** The tool function is the same in both cases. Four things differ:

| | Local (stdio) | Online (HTTP) |
|---|---|---|
| **1. Who starts it?** | The app, on the user's computer | You, once, and it keeps running |
| **2. With whose rights?** | The rights of the user's own account | The rights of the server, so you must check who is asking |
| **3. How does an update arrive?** | On each computer | In one place |
| **4. Who is hit by a mistake?** | One user | Everybody |

Now each of them in detail.

**1. Who starts it?** With stdio, the app starts your program and stops it again. You saw it in [2.3](02-first-server.md). Two apps mean two processes. Online, the server usually runs already when a question comes, day and night. That is why this chapter talks about health checks and restarts.

**2. With whose rights?** A local server may do what the user may do: read their files, use their keys.

- That is practical for a tool that works with files.
- It is also dangerous, because a bad server has the same rights ([Chapter 9](README.md) comes back to this).
- An online server has *its own* rights. It sees all orders of all customers.
- The question "may this person see this order?" doesn't answer itself any more. Your code must ask it at each call.

**3. How does an update arrive?** Locally, you can only offer a new version. Online, you change it once. But that has another side: you can also *break* it once, for all. How to avoid that is in 7.5.

**4. Who is hit by a mistake?** If a local tool hangs, one person waits. Online, one slow tool can block all of them ([6.3](06-real-server.md)).

**So which one?** That depends on where the data is and how many people need it. My advice:

- **Files and programs on the user's computer:** local. An online server can't see them
- **Company data for a team:** online
- **One person tries something out:** local. It is the fastest way
- **A company network in between:** also online, but with an address that works only inside the company

The last point has a trap. **Where does the client run?** Not always on the user's computer:

- **Claude Code and Cursor** normally run on the user's computer. (Both also have cloud versions.) They can reach an address inside the company network
- **A custom connector in Claude** is different. The help page says that Claude connects "from Anthropic's cloud infrastructure, rather than from your local device". So a server behind the firewall, the wall around the company network, can't be reached, "even if you can reach them from your own machine"

```mermaid
%%{init: {"themeVariables": {"fontSize": "17px"}, "flowchart": {"nodeSpacing": 18, "rankSpacing": 32, "padding": 8}}}%%
flowchart TD
    C["Claude Code on<br/>your computer"] -->|works| S["Server inside<br/>the company network"]
    K["Custom connector<br/>in Claude"] --> A["Anthropic's<br/>cloud"]
    A -->|from outside| F["Firewall"]
    F --x|blocked| S
```

For the second case you don't have to open the server to the whole world.

- The firewall can let in only the addresses of Anthropic, and the help page links them.
- That isn't a login: other customers of Claude come from the same addresses. The login from Chapter 8 is still needed.
- Or the company uses a tunnel, a protected connection between the two sides. (The page offers tunnels for Enterprise plans.)

Ask this question before you choose a place for your server.

**How the example fits.** The printed guide is the local server: always there, but the updates are slow. The information desk is the online server. "Closed for everybody" is the price of the one place.

**The limit.** Online isn't "better". Each online server is one more thing that somebody has to watch, pay for and protect. If three colleagues use a tool once a week, a local server in a shared repository may be enough.

## 7.2 How do I run it as a web service?

> [!IMPORTANT]
> **🎤 "How do you deploy an MCP server?"**
>
> As a normal web service in a container.
>
> - I create a web app from the server and run it with uvicorn.
> - It gets its keys from outside, never inside the image, and it has a health check.
> - I switch on the check of Host and Origin, against DNS rebinding, because FastMCP leaves it off for a web app.
> - A reverse proxy in front does HTTPS.
> - And before real data goes in, it needs a login.

**The problem.** `mcp.run()` without anything else uses stdio, and that is for one computer. For the network, some things are missing: a fixed address, a way for others to see that the server is alive, a safe place for passwords, and a check of who is knocking.

**An everyday example.** You bake cakes at home, and the neighbours come to your kitchen. Now you open a real shop. The cakes stay the same. But you need an address, a sign that says "open", a safe for the money, and somebody at the door who looks at who comes in.

**Now the technical part.** We go through it in five steps.

### Step 1: from the script to a web app

```python
from fastmcp import FastMCP

mcp = FastMCP("shop")
ORDERS = {"A17": "paid"}

@mcp.tool
def order_status(order_id: str) -> str:
    """Find the status of one order."""
    return ORDERS[order_id]

app = mcp.http_app(stateless_http=True)
```

Only the last line is new. `http_app()` turns the MCP server into a normal Python web app. (`stateless_http=True` is explained in 7.4. Take it as "always" for now.) A program called **uvicorn** runs such apps. It comes with FastMCP. `--port` is the number of the door: one computer can run many services, and each one listens at its own number.

```bash
uvicorn server:app --port 8000
```

`server:app` means: in the file `server.py`, take the variable `app`. The address for clients is now `http://localhost:8000/mcp`. **The `/mcp` at the end belongs to it.** If you forget it, you get "Not Found".

You can also write `mcp.run(transport="http")` and start the file with Python. The FastMCP page recommends that for internal tools and simple cases. With `http_app()` you have more control, and other web programs can use the app as well.

### Step 2: a sign that says "open"

A program that watches your server needs a simple question that it can ask every few seconds. This is called a **health check**:

```python
from starlette.responses import (
    JSONResponse)

@mcp.custom_route(
    "/health", methods=["GET"])
async def health(request):
    return JSONResponse(
        {"status": "ok"})
```

```output
GET /health  ->  {"status":"ok"}
```

(Starlette is the web library under FastMCP. It is already installed.) This address isn't a tool. The model never sees it. It also needs no login, even if the rest of the server has one. So don't put any secrets into the answer.

**Should the health check also test the database?** Not if a failed check restarts your server. Two different questions hide here:

- **"Is the process stuck?"** If yes, it should be restarted. Kubernetes, a common system for running containers (step 4), calls this *liveness*. Don't ask the database here. If the database is down for a minute, all your copies would be restarted again and again, and that repairs nothing
- **"Can it take work right now?"** If no, it should get no requests for a moment. Kubernetes calls this *readiness*. Here a question to the database makes sense

If you have only one address, keep it simple, as above.

### Step 3: the check that you must switch on

The first idea is: my server runs only on my laptop, at `localhost`, so nobody else can reach it. That is wrong. A web page in *your* browser may be able to.

The trick is called **DNS rebinding**, and it goes like this:

1. You open the page `evil.example` in your browser
2. The page loads. Then its owner changes the address book of the internet (the DNS), so that the name `evil.example` now points to `127.0.0.1`. That is your own computer
3. The page sends a request to `evil.example`. For the browser, this is still the same page, so it is allowed. But the request arrives at your local MCP server

```mermaid
%%{init: {"sequence": {"diagramMarginX": 4, "actorMargin": 20, "width": 110, "messageFontSize": 17, "actorFontSize": 17, "noteFontSize": 16, "mirrorActors": false}}}%%
sequenceDiagram
    participant E as evil.example
    participant B as Browser
    participant S as Local server
    B->>E: open page
    E-->>B: page
    Note over E: name now means<br/>127.0.0.1
    B->>S: Host: evil.example
    S-->>B: status of A17
```

The last arrow is the damage: without a check, your own server gives its data to the foreign page.

(Chrome now asks the user before a web page may reach the local network. Don't rely on it: not every browser does that, and users click "Allow".)

What gives the attacker away? The *name* in the request. It is still the one that the browser believes in. There are two headers for it. **`Host`** says which name was called. **`Origin`** says which web page sent the request. So the server compares both with a list.

The specification says that a server *must* check `Origin` and refuse a wrong one with the status 403. FastMCP can do it. But look at when:

| How you start it | Is the check on? |
|---|---|
| `mcp.run(transport="http")` on `localhost` | Yes |
| `mcp.run(…)` with another address, such as `0.0.0.0` | **No** |
| `mcp.http_app()` | **No** |

The documentation gives the reason: existing servers behind other web programs would otherwise stop working. So for a web app, you switch it on yourself. This `app` replaces the one from step 1:

```python
import os

app = mcp.http_app(
    stateless_http=True,
    host_origin_protection=True,
    allowed_hosts=[
        os.environ["PUBLIC_HOST"]],
)
```

The name comes from outside, in the variable `PUBLIC_HOST`. So the same code can run under a test name and under the real name. For my test it was `mcp.shop.example`. `localhost` is always allowed, so you can still try the server on your own computer.

I sent the same request to both versions, with different names:

```output
                       off    on
Host: mcp.shop.example 200    200
Host: evil.example     200    421
Origin: evil.example   200    403
```

(200 means "fine", 421 "wrong name", 403 "forbidden". In the last line, `Host` was right. I shortened the web address.) In the column "off", the server answered the evil page with the status of A17.

And programs that send no `Origin` at all, such as `curl`? They are let in. Only an `Origin` that is there *and* wrong is refused. It is a header that browsers send.

**Does a server on the internet need this, too?** Yes, switch it on everywhere. The story above is about a laptop. But the same trick can also reach servers inside a company network, through the browser of an employee, above all those without HTTPS. And the rule in the specification makes no exception.

If a web page of your own should call the server directly from the browser, its address goes into a second list, `allowed_origins`. It also needs CORS (7.3).

> [!WARNING]
> **This check isn't a login.** It stops web pages that misuse somebody's browser. A normal program can write any `Host` it likes. Whoever knows the address can still call your tools. The login comes in Chapter 8. Until then: only invented data.

**A trap with the health check.** The list counts for `/health`, too. If the watcher calls the container by its own internal address, that works, because FastMCP also allows the address at which the request arrives. But with another name, for example the name of a service in the network, the answer was 421. Then the watcher thinks that the server is dead and restarts it, for ever. So add this name to the list.

The complete `server.py` is now: the server and the tool from step 1, the route from step 2, and at the end the `app` from step 3.

### Step 4: pack it

On your laptop there is the right Python and the right packages. On the server, maybe not. A **container** is a package that has everything inside: your code, Python and all libraries. **Docker** is the best-known program for it. The recipe is a file called `Dockerfile`, and the finished package is called an **image**:

```docker
FROM python:3.13-slim
WORKDIR /app
COPY requirements.txt .
RUN pip install --no-cache-dir \
    -r requirements.txt
COPY server.py .
RUN useradd --create-home shop
USER shop
CMD ["uvicorn", "server:app", \
     "--host", "0.0.0.0", \
     "--port", "8000"]
```

In `requirements.txt` stands `fastmcp==4.2.12`, with the exact version. Then:

```bash
docker build -t shop:1 .
docker run \
  -p 127.0.0.1:8000:8000 \
  -e PUBLIC_HOST=mcp.shop.example \
  -e SHOP_API_KEY=... shop:1
```

What the lines do, from top to bottom: take a small Linux with Python 3.13. Work in the folder `/app`. Copy the list of packages into it and install them. Copy the server. Create a user and switch to it. And `CMD` is the command that runs when the container starts.

In the second block, `build` makes the image and calls it `shop:1`, and `run` starts it. `-e` gives it an environment variable. `-p` connects a door of your computer with a door of the container. (`SHOP_API_KEY` is the key from [2.3](02-first-server.md). The small server here doesn't need it, but yours probably needs one.)

Then I called the server in the container from outside:

```bash
fastmcp call \
  http://localhost:8000/mcp \
  order_status order_id=A17
```

It answered `paid`. Five things are there for a reason:

- **`--host 0.0.0.0`** is the most important one. It means "listen on all addresses". Without it, uvicorn listens on `127.0.0.1`, and that means "only from this computer". Inside a container, "this computer" is the container itself. So nobody outside gets in. Without this line, my request ended with `Connection reset by peer`, although the log said that the server was running
- **`127.0.0.1:` in front of the ports** in `docker run` is for the test on your laptop. Without it, Docker opens the door for your whole network, and your server has no login yet
- **`USER shop`**: without it, your program runs as the administrator (`root`) of the container. If somebody breaks in, they should have as few rights as possible
- **`fastmcp==4.2.12`**: without the number, the image that you build in March has other packages than the one from January. And nobody changed your code. (This fixes only FastMCP. The packages that FastMCP needs can still change. A lock file, for example from the tool `uv`, fixes all of them)
- **`CMD [ … ]` with brackets**: this form starts uvicorn directly. Then it hears the signal "please stop". I compared it with a version that starts a shell first, and the shell starts uvicorn: with brackets, the container stopped after 0.7 seconds. With the shell in between, it took 10.2 seconds. The shell didn't pass the signal on. After ten seconds, Docker pulls the plug, and running calls are cut off

### Step 5: a safe place for keys

You know the rule from [2.3](02-first-server.md): keys come from outside, as environment variables. With containers there is a new way to do it wrong. An image consists of **layers**, one for each command. Nothing disappears from a layer. I tried two mistakes:

```docker
ENV SHOP_API_KEY=sk-test-secret
COPY .env /x/
RUN rm -rf /x
```

The first line can be read with `docker history`. And the file `.env`? The last line deletes it. But it is still in the layer before. I unpacked the image, and there it was:

```output
ENV SHOP_API_KEY=sk-test-secret
SHOP_API_KEY=sk-file
```

So whoever can download the image has your keys. The right way:

- **When it starts:** give the key at `docker run` or, better, let your cloud provider or Kubernetes hand it in from its store for secrets
- **A file `.dockerignore`** with the lines `**/.env*`, `**/.git` and `**/.venv`. Then a careless `COPY . .` doesn't take them along. (Without `**/`, a line counts only for the top folder. And without the last star, a file `.env.local` still gets in. I tried it)
- **A key that was in an image is no longer a secret.** Make a new one and switch off the old one. A new image alone doesn't help
- **Stop at once if a key is missing.** With `os.environ["SHOP_API_KEY"]`, my container ended directly with `KeyError: 'SHOP_API_KEY'`. That is good. A server that starts without its key and fails only at the first customer is worse

### From the image to the public address

Up to here, everything has happened on your laptop. The rest of the way is the same as for any other web service, and most companies already have a path for it:

1. **Upload the image** to a store for images, a *registry*. Your provider or your company has one
2. **Start it there,** first as a test version with invented data. The provider asks for the image, the port (8000), the keys and the address of the health check
3. **Give it a name,** such as `mcp.shop.example`. The same name goes into `PUBLIC_HOST`
4. **HTTPS.** Your server speaks plain HTTP, and on the internet nobody on the way should be able to read along. Usually you don't build HTTPS into the server. A second program stands in front, takes the HTTPS connection and passes the request on. It is called a **reverse proxy**. nginx is a well-known one. Many cloud providers bring this along
5. **Test from outside** with `curl` and with a client (7.3)
6. **The same image goes to production.** Only the keys and the name are different

I haven't done these steps with a real provider for this chapter. The names of the buttons differ from provider to provider.

**And how do the 40 people connect?** With the address, instead of a command. For Claude Code:

```bash
claude mcp add \
  --transport http \
  shop https://mcp.shop.example/mcp
```

Other apps have a field for the address, or a config such as this one for Cursor:

```json
{
  "mcpServers": {
    "shop": {
      "url":
      "https://mcp.shop.example/mcp"
    }
  }
}
```

How your own agent connects is in Chapter 10.

**How the example fits.** The address on the door is `https://…/mcp`. The sign "open" is the health check. The safe is the store for secrets, and the check in step 3 is the person at the door who asks: "Who sent you?" But this person doesn't ask for a passport. That is the login, and it is still missing.

**The limit.** A running container isn't yet a good service. Somebody has to see that it is slow, or that errors increase. Logs and numbers for that are a topic for Chapter 11.

### Only if you already have a FastAPI app

FastAPI is a popular Python library for web APIs. Since version 0.169 it has MCP built in, and it uses FastMCP for it:

```python
from fastapi import FastAPI

app = FastAPI()
mcp = app.mcp()

@app.get("/orders/{order_id}")
def read_order(order_id: str):
    return {"status": "paid"}

@mcp.tool
def order_status(order_id: str) -> str:
    """Find the status of one order."""
    return "paid"
```

(You need `pip install "fastapi[standard,mcp]"`.) The website uses `/orders/A17`, and the AI apps use `/mcp`. It already runs without sessions, and the check from step 3 is on. If your address is refused with 421, set the variable `FASTAPI_PUBLIC_URL`. And:

> [!WARNING]
> **The login of your FastAPI app doesn't protect the tools.** I built an app in which *every* request needs a login, and I didn't log in. `/orders/A17` answered with 401, "Unauthorized". The tool on the same app answered `paid`. The FastMCP page says it clearly: the checks that you hang on FastAPI (its "dependencies") don't run for MCP requests. The MCP part needs its own login (Chapter 8).

With an older FastAPI, or if your MCP server lives in another file, you **mount** it. That means: you hang one web app into another.

```python
from fastapi import FastAPI
from server import mcp

mcp_app = mcp.http_app(
    path="/mcp",
    stateless_http=True,
    host_origin_protection=True,
    allowed_hosts=["api.shop.example"],
)
app = FastAPI(
    lifespan=mcp_app.lifespan)
app.mount("/", mcp_app)
```

Two things are easy to forget here.

- **The check from step 3** is off again, because you call `http_app()` yourself.
- And **`lifespan=`**, the code that runs at the start ([6.1](06-real-server.md)). FastAPI doesn't start it for a mounted app. Then the app starts without a complaint, and the first MCP call fails. In the log you find `Task group is not initialized`.
- Mount at the end of the file: `"/"` catches everything that no line above it has taken.

## 7.3 It works on my laptop and fails online. Why?

> [!IMPORTANT]
> **🎤 "Your MCP server works locally, but not behind the proxy. How do you find the reason?"**
>
> I follow the request station by station and look at the HTTP status, because the message in the client often says very little.
>
> - First I call the server inside its container, then through the proxy, then from outside. The first place where it fails shows me where to look.
> - For example, 421 means that the server doesn't accept the host name. That is typical after a new domain.
> - And 502 means that the proxy can't reach my server, often because it listens only on localhost.

**The problem.** The app says: "Server returned an error response". That is all. On the laptop everything was fine. Between the app and your code there are now several stations: DNS, HTTPS, a proxy, the container. Each one can say no, and the app shows you only a short sentence.

**An everyday example.** A parcel doesn't arrive. You don't walk through the whole city and look for it. You open the tracking page: "left the sender", "arrived at the centre", and then nothing. So the trouble is between the last station that has seen it and the next one.

**Now the technical part.** Your tracking page is the HTTP status, a number with three digits. You see it with `curl`, a small program for web requests. Windows and macOS bring it along, and on some Linux systems you install it. The easiest test is to open the address *without* a proper MCP message:

```bash
curl -i https://mcp.shop.example/mcp
```

```output
HTTP/1.1 405 Method Not Allowed
```

(I called my own test server, and I shortened the output.) **Here, an error is good news.** 405 means: "wrong kind of request". `curl` sends a GET, but MCP wants a POST. So your request has travelled the whole way and reached the MCP server. (A server without `stateless_http=True` answers with 400 and `Missing session ID`. Same good news.)

After that comes a real test with an MCP client. FastMCP has one for the terminal:

```bash
fastmcp list \
  https://mcp.shop.example/mcp
```

**Where do you test?** Go from the inside to the outside:

1. **In the container.** The small Python image has no `curl`, but it has Python and the library `httpx2` from FastMCP:

```bash
docker exec CONTAINER python -c "
import httpx2
u = 'http://localhost:8000/mcp'
print(httpx2.get(u))"
```

```output
<Response [405 Method Not Allowed]>
```

(`docker ps` shows the name of the container, and `docker logs` shows what your server has written.)

2. **On the computer with the container,** with `curl` and the port
3. **From outside,** with the public address

The first place where it fails is your place. If only step 1 works, think of `0.0.0.0`. If steps 1 and 2 work, the reason lies in the proxy, in the name or in HTTPS.

If the client works from outside and the app still doesn't, the problem is in the app or in the login. Otherwise look at the status. The list at the end of this section is for looking things up. Here come the reasons. This is the path, with the errors that are typical for each station:

```mermaid
%%{init: {"themeVariables": {"fontSize": "16px"}, "flowchart": {"nodeSpacing": 18, "rankSpacing": 32, "padding": 8}}}%%
flowchart TD
    A[App] --> D["Name and HTTPS<br/><i>could not resolve, certificate</i>"]
    D --> P["Proxy<br/><i>502, 504, 413</i>"]
    P --> H["Check of Host and Origin<br/><i>421, 403</i>"]
    H --> S["MCP server<br/><i>405 with curl: arrived</i>"]
```

(The size limit, 413, can also come from FastMCP.)

### Nobody answers

- **"Connection refused" or "reset":** nobody listens at this door. The server doesn't run, the port is wrong, or it listens on `127.0.0.1` in the container (7.2, step 4)
- **"Could not resolve host":** the name isn't known yet, or it has a typing mistake. A new name can take a while until everybody knows it
- **"SSL certificate problem":** HTTPS doesn't fit. The certificate has expired, belongs to another name, or your company has made it itself and the client doesn't know that
- **It works for you and not in the Claude app:** the request comes from Anthropic's cloud and can't get into your company network (7.1)

### 404: nothing there

There are two kinds.

- In the first, the *path* is wrong: `/mcp` is missing, or the proxy cuts something off or adds something.
- In the second, the answer is an MCP message. It contains `"jsonrpc"`, for example with `Session not found`. Then you *have* reached the MCP server, and the reason is a session (7.4) or a method that it doesn't know ([3.4](03-one-tool-call.md)).
- (FastAPI also sends JSON for a wrong path: `{"detail":"Not Found"}`. That is the first kind.)

### 400: the request arrived damaged

The new version sends headers such as `Mcp-Method`, and they must fit the message ([3.4](03-one-tool-call.md)). If a program in between removes or changes `Mcp-Method`, the server refuses with 400. Read the text in the answer, it names the header. With `Missing session ID` there are two possible reasons ([3.3](03-one-tool-call.md)): an old client has sent no session, or the header with the version got lost on the way.

### 421 or 403: the wrong name

That is the check from 7.2, step 3.

- **403** with the text `Forbidden Origin` means a wrong `Origin`: a web page sends the request, and its address isn't in `allowed_origins`.
- **421** means a wrong `Host`. After the switch to a new domain, everything is refused, because the new name isn't in `allowed_hosts`.

There is a second reason that is harder to find: **the proxy changes the name.** By default, nginx doesn't send the name from the client.

- It sends the name from its own config.

I had named my server there `shopserver`, and the result was:

```output
client:  Server returned an error
         response
curl:    421 Misdirected Request
```

The client doesn't tell you the number. That is why you need `curl`. The repair is one line in the config of nginx, beside the line `proxy_pass`. It passes on the original name:

```nginx
location / {
  proxy_pass http://shopserver;
  proxy_set_header Host $http_host;
}
```

After that, the tool answered.

Write this line even if you see no error. If nginx calls the server as `http://127.0.0.1:8000`, this address becomes the name, and it is always allowed. So everything works, but the check of `Host` tests nothing any more. In a test, even `evil.example` came through.

### 301 or 307: please go somewhere else

With a redirect, the server says: "Not here, go to this other address." A browser follows quietly. An MCP client is more careful, because it carries data and later also a login.

- **A slash too many.** `/mcp/` isn't `/mcp`. FastMCP answers with 307 and the address without the slash. My FastMCP client followed it. But don't rely on it with every client
- **HTTP instead of HTTPS.** Many servers send you from `http://` to `https://`. Whether the client follows depends on the number: the FastMCP client did it with 307 and 308, but not with the common 301. And never to *another* host name. Then it says "Redirect to … not followed; use that URL as the endpoint". There is a second reason to avoid this: the first request has already travelled without encryption, later with your login in it. So write the final address into the config, with `https://` and without a slash at the end

**Only if the redirect points from `https://` back to `http://`:** the proxy speaks HTTPS with the client, but plain HTTP with your server. So your server believes that the whole world is HTTP, and it writes that into its redirect:

```output
location: http://mcp.shop.example/mcp
```

The proxy can say how the request really came in, with the header `X-Forwarded-Proto: https`. But not everybody should be believed. By default, uvicorn trusts this header only from the same computer. A proxy in front of a container is another computer. So you tell uvicorn whom to trust, with the environment variable `FORWARDED_ALLOW_IPS` and the address of the proxy. After that, it was right:

```output
location: https://mcp.shop.example/mcp
```

In my test I used `*`, "believe everybody". That is acceptable only if nobody can reach the container without going through the proxy.

### 413: too big

FastMCP refuses requests over 4 MB. (nginx has its own limit, 1 MB if you don't change it.) For a tool, this happens if somebody sends a file as text. I would rather send a link to the file than raise the limit. But then the server may open only links to your own file store, never any address (Chapter 9).

### 502 or 504: the proxy gives up

- **502:** the proxy can't reach your server. It isn't running, the port in the proxy is wrong, or the server listens only on `127.0.0.1` in its container. In my test, the last two both gave 502. This is the same mistake as "connection reset" above. Only this time the *proxy* gets the error, and you see its 502
- **504:** the proxy has waited too long for the first word of your server

nginx waits 60 seconds by default. But it counts only the *silence*. After about 15 seconds without a word, FastMCP starts to send small signs of life, and nginx starts to count again. I let a tool work for 24 seconds behind an nginx that waits only 20 seconds. It worked. With a limit of 3 seconds, the call failed.

So when do you see a problem at all? In these three cases:

- **The limit is below 15 seconds.** Keep it clearly above
- **The service counts the *whole* request,** and signs of life don't help. Google's Cloud Run, for example, stops a request after 5 minutes by default. For such long work, use a job number ([6.4](06-real-server.md))
- **The answer has already begun.** Then the status 200 is already sent, and it can't become a 504 any more. The answer simply breaks off. With old clients this is the normal case, because there the server sends the 200 at once and works after that. Look into the log of the proxy

### Everything arrives at the end

The tool sends progress messages, "1 of 4", "2 of 4". On the laptop you see them one by one. Online, nothing happens for a long time, and then all of them come at once. The reason is called **buffering**: the proxy collects the answer and passes it on when it is complete. For a web page, this is good. For progress, it isn't.

FastMCP sends a header against it, `X-Accel-Buffering: no`, as the specification recommends. nginx understands it. I tried it with nginx in its normal state, and with an nginx that was told to ignore this header:

```output
               1    2    3    4   end
normal        1.1  2.1  3.1  4.1  4.1
ignored       4.1  4.1  4.1  4.1  4.1
```

(Seconds after the start.) So with a plain nginx and FastMCP, you need no extra line. Other proxies may not know this header. Then look for a setting with the word "buffering". The FastMCP page recommends to write `proxy_buffering off` into nginx in any case. That does no harm.

### It works everywhere, only not in a web page

If JavaScript *in a browser* calls your server directly, the browser first asks: "May this page do that?" This rule is called **CORS**.

- A FastMCP server without an extra setting answered this question with 405, and with the check from 7.2 it was 403. Both times the browser stops.
- So you need two settings: the address of your page in `allowed_origins`, and CORS.
- The FastMCP page has an example for CORS. Write the address of your page there, not the `*` from the example.

Most servers don't need this. If somebody uses Claude or ChatGPT in a browser, not the browser calls your server, but the cloud behind it.

### The first call is slow

Some cloud services switch your container off if nobody uses it. That saves money. The next request must wait until the container has started. This is called a **cold start**. Google's Cloud Run, for example, removes instances without work, and a setting for a minimum number keeps some of them ready. If the first user every morning complains, look here.

### The list

| What you see | Look here first |
|---|---|
| Could not resolve host | The name (DNS) |
| SSL certificate problem | The certificate |
| Connection refused, reset | `--host 0.0.0.0`, the port |
| 400 | MCP headers, session |
| 404 | `/mcp` in the address. With `"jsonrpc"` in the answer: the session |
| 421 | `allowed_hosts`, and the `Host` line in the proxy |
| 403 with `Forbidden Origin` | `allowed_origins` |
| Another 403 | Rights (Chapter 8), or a firewall |
| 301, 307 | Slash at the end, `https://` |
| 401 | The login (Chapter 8) |
| 413 | Size limit of server and proxy |
| 502 | Does the server run? Port? `0.0.0.0`? |
| 503 | Often: no healthy copy. Look at the health check |
| 504, or the answer breaks off | The time limit of the proxy |
| "Session not found" | Several copies (7.4) |
| All progress at the end | Buffering |
| Only the first call is slow | Cold start |

**How the example fits.** The stations of the parcel are DNS, proxy, container and your code. The status number is the tracking page. 405 is the message "arrived at the last station, but the form is wrong".

**The limit.** The status tells you where, not always why. For a 500 you need the log of your own server. And some errors never show as a status: if the tool itself says "no order A99", the HTTP status is 200, because the *transport* worked ([3.4](03-one-tool-call.md)).

## 7.4 What happens with several copies of the server?

> [!IMPORTANT]
> **🎤 "How do you scale an MCP server?"**
>
> I run several copies behind a load balancer.
>
> - With the version of July 2026, every request stands alone, so any copy can answer.
> - Older clients still use sessions, so I switch on stateless mode for them. The price is that I can't ask their users a question in the middle of a call.
> - What must last between two calls is in a database, not in the memory of one copy.
> - And before a copy stops, it gets no new calls and finishes the running ones.

**The problem.** One copy of your server isn't enough. Either too many people use it, or you don't want it to be away during an update. So you start two copies. Suddenly some calls fail, and when you try again, they work. Such mistakes are hard to find, because each copy alone is fine.

**An everyday example.** A city library has three branches. You borrow a book in the north and return it in the south. That works, because all branches use the same catalogue. But suppose the lady in the north has written on a note in *her own drawer* that you may keep the book two weeks longer. In the south nobody knows about it, and you pay a fine.

**Now the technical part.** In front of the copies there is a **load balancer**. It gives each request to one of the copies, for example in turn. Often it is the same program as the reverse proxy.

```mermaid
flowchart TD
    C["Apps"] --> L["Load balancer"]
    L --> A["Copy A"]
    L --> B["Copy B"]
    A --> D[("Shared:<br/>database, keys")]
    B --> D
```

*Any copy can take any request. What must last is below, not in A or B.*

### Old clients: the session

I put two copies behind nginx and called the same tool four times:

```output
              normal       stateless
new client    4 of 4 ok    4 of 4 ok
old client    1 of 4 ok    4 of 4 ok
```

(The number for the old client is luck. In other runs it was 0 or 2 of 4.) You know the reason from [3.3](03-one-tool-call.md). A client from before July 2026 opens a session. Copy A keeps it in its memory. The second call goes to copy B, and B says: `Session not found`. New clients have no session, so they never had this problem.

`stateless_http=True` is the switch for the old ones: the server gives out no sessions at all, and every copy can answer. That is why it was in our code from the beginning.

**What do you lose with it?** For new clients, nothing. For old clients, above all two things:

- The server can't ask the user in the middle of a call ([5.4](05-besides-tools.md)). In the old version, the question needs the session. More on this in 7.6
- What your code has stored for this session with `ctx.set_state()` is gone in the next call. Such data belongs into a database anyway ([6.5](06-real-server.md))

You may read the tip to use *sticky sessions*: the load balancer sends the same client always to the same copy.

- It often recognises the client by a cookie, a small note that a browser keeps for a web page and sends along each time.
- The FastMCP page warns: many MCP clients, among them Cursor and Claude Code, don't send this cookie back. So it doesn't work reliably.
- And even if it works, the session dies with its copy.

**Several workers are copies, too.** uvicorn can start several processes in one container, with `--workers 4`. Each one has its own memory. So everything in this section also counts for them.

### New clients: is everything fine now?

Not quite. The *protocol* doesn't remember anything. But your *code* may. Look through your server for things that live in one copy:

| What | What goes wrong | Where it belongs |
|---|---|---|
| Carts, orders, jobs in a variable | Copy B doesn't know them | Database ([6.5](06-real-server.md)) |
| A file that a tool has written | It lies on the disk of copy A | Shared file store |
| A counter, "30 calls per minute" | Each copy counts alone, so 60 are possible | A shared counter, or accept it |
| Tasks | By default only in memory | Redis ([6.4](06-real-server.md)) |
| The key for `requestState` | Copy B can't read the state from A | The same key for all |
| "The tool list has changed" | Only the clients that listen at *this* copy hear it | A short time in `cache_ttl` (7.5) |

The line about the key needs a closer look, because it is easy to miss.

### The key that all copies need

When a tool asks the user something, the server sends its state along, encrypted. The client sends it back with the answer ([5.4](05-besides-tools.md)). Each FastMCP process makes its own key for this when it starts. With one copy you never notice. I tried it with two:

```output
own keys:     Invalid or expired
              requestState
same key:     A17 is cancelled.
```

The user clicks "Yes, cancel it", and gets an error. But not always: if the answer happens to come back to the same copy, everything works. The repair is one setting:

```python
import os
from fastmcp import FastMCP
from mcp.server.request_state import (
    RequestStateSecurity)

key = os.environ["REQUEST_STATE_KEY"]
mcp = FastMCP(
    "shop",
    request_state_security=
        RequestStateSecurity(
            keys=[key.encode()]),
)
```

The key needs at least 32 random bytes. You make one with this command and store it like a password:

```bash
python -c "import secrets
print(secrets.token_hex(32))"
```

`keys` is a list, so that you can change the key without a break. The first one encrypts, and *all* of them can decrypt. So you go in three steps, and each step must be done on *all* copies before the next one begins:

1. Add the new key at the end
2. Move it to the front
3. Wait at least ten minutes, because a state is valid that long. Then remove the old key

This also helps if you have only *one* copy. After each restart, a process with its own key can't read the states from before.

### When a copy stops

During an update, new copies start and old ones stop. What happens to a call that is running just then? If there is enough time, it is finished. If not, it breaks off. uvicorn gets the signal to stop, takes no new requests and waits for the running ones. I stopped a server in the middle of a call of six seconds:

```output
normal:           "ready" arrived
at most 2 s wait: Empty reply
```

In the second run I had set a limit with `--timeout-graceful-shutdown 2`. But there is always somebody with a limit. `docker stop` waits ten seconds and then pulls the plug.

So put the three times in the right order. In [6.4](06-real-server.md) I said that a call may take up to 30 seconds. Then, for example:

| Who | Time |
|---|---|
| Your longest call | 30 s |
| uvicorn, `--timeout-graceful-shutdown` | 35 s |
| Docker, `docker stop -t` | 40 s |

Why does uvicorn need a limit at all? Some clients keep a line open to hear about changes ([3.2](03-one-tool-call.md)). uvicorn would wait for them, too.

**An update without a break** then goes like this:

1. A new copy starts. When its readiness check is green, it gets calls
2. The load balancer sends no new calls to an old copy
3. The old copy finishes its running calls and stops
4. The same again for the next copy

Kubernetes and many cloud services do this for you, if the health check and the times are right. Calls that take longer than the limit still get lost. That has two results:

- **Long work doesn't belong into a call.** A job in a table survives the update ([6.4](06-real-server.md))
- **A lost answer doesn't mean that nothing happened.** The client can't pick up the broken answer again. It can only ask anew. But perhaps the refund was already done. So a repeat must be safe ([4.7](04-good-tools.md))

**How the example fits.** The branches are the copies, and the catalogue is the database. The note in the drawer is a variable in one process. And you, who carry the book from one branch to the other, are the client with its `requestState`.

**The limit.** More copies make things *faster* only if the server is the slow part. If the database is slow, ten copies only ask it ten times as much. My advice: first measure how many calls one copy manages, and add copies when the waiting time rises. And remember the sum from [6.1](06-real-server.md): each copy opens its own connections.

## 7.5 How do I change a tool without breaking users?

> [!IMPORTANT]
> **🎤 "How do you version MCP tools?"**
>
> - First I try to avoid it: I only add things, and a new input gets a default. That breaks nobody.
> - If I must rename something, I put a new tool beside the old one, watch in the log whether the old one is still called, and remove it later.
> - If the meaning changes, for example from euros to cents, it must become a new tool, because no error would show the mistake.
> - And clients may cache the tool list, so I keep the old tool at least that long.

**The problem.** You rename the input `order_id` to `order_number`, because it sounds nicer. On your laptop everything works. In the evening, the support team calls: the assistant only says "that didn't work".

For a model, a new name isn't a big thing. It reads the list and uses the new name. So who breaks? Everything that has the old name stored somewhere:

- **Apps that still have the old list,** in the middle of a conversation or in a cache
- **Fixed code** that calls your tool by its name, for example a nightly program
- **Permissions.** In Claude Code, a user can allow a tool by its name, such as `mcp__shop__refund`. With a new name, this permission is gone. It is worse the other way round: if somebody has *blocked* the old name, the new one isn't blocked
- **Other people's instructions,** such as "for refunds, always use `refund`"

**An everyday example.** A dentist gets a new phone number. From one day to the next, the old one is dead? Then patients hear only a tone, and nobody knows why. A good dentist keeps the old number for half a year, with a message: "Our new number is …". And when almost nobody calls the old one any more, it is switched off.

**Now the technical part.** First, what breaks and what doesn't? Only a new input with a default is harmless. Most other changes give an error, and one is worse than that. The tool is `refund(order_id, amount)`, with the amount in euros. I took a client that sends the old call, `order_id="A17"` and `amount=20`, and changed the server:

| Change on the server | The old call |
|---|---|
| New input *with* a default | Works |
| New input without a default | Error: `Missing required argument` |
| Input renamed | Error: missing, and `Unexpected keyword argument` |
| Tool renamed or removed | Error: `Unknown tool: 'refund'` |
| Unit changed, from euros to cents | **Works, and is wrong** |

The last line is the dangerous one. An error is unpleasant, but everybody sees it. With a changed meaning, nobody gets an error. The old call means 20 euros. The new server pays out 20 cents. Or the other way round, 100 times too much. **If the meaning changes, the name must change.**

### The new one beside the old one

Now we can solve the problem from the beginning: `order_id` should become `order_number`, and `amount` in euros should become `amount_cents`. If you change this *in* the old tool, each old call fails. So you make a **new tool** with the new inputs. The old one stays as it is and calls the new one:

```python
@mcp.tool
def refund_order(
    order_number: str,
    amount_cents: int,
) -> str:
    """Pay back a part of an order."""
    return pay_back(
        order_number, amount_cents)

@mcp.tool
def refund(
    order_id: str, amount: int
) -> str:
    """Old. Use refund_order instead."""
    return refund_order(
        order_id, amount * 100)
```

(`pay_back` is the function that does the work. It takes the order and the cents. And if you had a tool with this name in [4.7](04-good-tools.md), keep its protection against paying twice.)

An old call with 20 euros and a new call with 2000 cents gave the same result in my test. The work itself is in one place, and the old tool only translates.

After that, you do it in three steps:

1. **Add.** Both tools are there, as above
2. **Watch.** The log line from [6.6](06-real-server.md) shows whether somebody still calls `refund`. *Who* it is, you see only after the login (Chapter 8), when you write the user into the line
3. **Remove** the old one when nobody uses it any more, or on a date that you announced early

In between, the model sees two similar tools, and you know from [4.1](04-good-tools.md) that this isn't good. So step 2 shouldn't take a year.

Can't one tool take both names, with two optional inputs? Yes, but then the model sees two inputs for the same thing, and no input is required any more. For a new name of an input I prefer a new tool.

**The description is also a change.** For a normal program, a comment is only a comment. A model reads the description and decides with it. A better sentence can mean that the tool is suddenly called twice as often. So test a new description like new code ([4.1](04-good-tools.md)).

### Versions in FastMCP

FastMCP can keep two versions of a tool under the *same* name, with `@mcp.tool(version="1.0")` and `@mcp.tool(version="2.0")`. That looks like the solution. In my test, version 2.0 had one more input, `reason`. See what a client gets:

```output
list:             refund 2.0
call without a version:
  Missing required argument: reason
call with version="1.0":  works
```

(Shortened.) Everybody sees only the highest version, and a call without a version goes to the highest one. Only a client that asks for `1.0` gets it, and this is a special thing of FastMCP, not of MCP. Another client would have to add a special entry to `_meta`, and it only does that if somebody has built it in. So this alone doesn't protect your old users.

It is useful in another way: **two addresses from one code.** A filter in FastMCP, `VersionFilter`, makes a server that shows only certain versions. Then one address offers the old tools and another one the new ones, and each team moves when it is ready.

### First a few users, then all

You want to give the new version to a few people first. With web pages, you often send 10% of the requests to the new copies. I tried that with MCP. Copy A had the old tool `refund`, copy B the new `refund_order`, and the load balancer switched between them in turn:

```output
20 tries: 0 worked
10 x  Unknown tool: 'refund'
10 x  Unknown tool: 'refund_order'
```

Every time, the list came from one copy and the call went to the other one. That was half and half. With 10% new copies fewer calls fail, but some always do. So don't divide *requests*. **Divide users.** Give the new version its own address and let one team use it first. Or decide by the logged-in user who gets which tools.

The same happens for a short time in each normal update, when old and new copies run side by side.

- That is one more reason for step 1 above: if both tools are in the new version, only the calls to the *new* tool can still fail for a moment.
- And if you want to avoid even this, you first put out the version with the new tool switched off, and then switch it on in all copies at the same moment, for example with a value in the database. One copy after the other would bring the same error back.

### And if the new version is bad?

Then you want to go back, quickly. Think about it *before* the update:

- **Keep the old image.** `shop:1` still exists, so you start it again. That is one more reason to give each image a number
- **Or switch off only the new tool,** if the rest is fine
- **Some clients now have the *new* list.** They call `refund_order`, and the old version doesn't know it. This lasts as long as their cache
- **The data must still fit.** If the new version has renamed a column in the database, the old code finds nothing. So the same rule counts there: first add, and remove much later

### How long do clients keep the old list?

Up to the time that your server names. In [3.2](03-one-tool-call.md) you saw that the server says how long the tool list may be kept. In FastMCP you set it like this, in seconds:

```python
mcp = FastMCP(
    "shop",
    cache_ttl=300,
    cache_scope="private",
)
```

In the message it becomes `"ttlMs": 300000`. If you set nothing, it is `0`: please ask again each time. (Whether a client does so is its own decision. It *may* ask again.)

I tested what a cache does during a change. The client had the old list, and I renamed the tool:

```output
list from the cache:  refund
call refund:          Unknown tool
list after the time:  refund_order
```

So with 300 seconds, the change needs up to five minutes to arrive, if the client keeps to the rule.

- The time is only a hint. Some programs load the list once at the start and keep it much longer ([3.2](03-one-tool-call.md)).
- A server can also tell the clients that the list has changed, with `notify_tools_changed()` ([3.2](03-one-tool-call.md)). Claude Code, for example, then loads the list again.
- But not every client listens, and with several copies only the clients of *one* copy hear it.
- So don't rely on it.

**`cache_scope` is about safety.** There are two values:

- **`private`** (what FastMCP takes if you set only a time): the list is only for this user
- **`public`**: a proxy in between may keep the list and give it to *other* users

`public` is fine only if everybody sees exactly the same tools.

- **And both settings also count for resources and their content** ([5.2](05-besides-tools.md)). If one of your resources shows "my orders", then with `public` a proxy may show Anna's orders to Ben. So if in doubt, take `private`.
- Another example: suppose a manager also sees `approve_refund`. With `public`, a proxy may give the manager's list to everybody. The tool then still has to refuse the call, and it must do that anyway.

**A hidden tool is not a protected tool.**

### Three different versions

In a talk about versions, people often mix three things:

- **The version of the protocol,** such as `2026-07-28`. Client and server agree on it by themselves ([3.2](03-one-tool-call.md))
- **The version of your server and its tools.** That is this section
- **The versions of your libraries.** Fix them (7.2, step 4). And after an update of FastMCP, let your tests run before users notice something

**How the example fits.** The new phone number is the new tool. "Our new number is …" is the sentence in the old description. And to look who still calls the old number is your log.

**The limit.** You can only be careful with users that you know. If your server is public, somebody will still use the old name after a year. Then you need a date and a clear message, and after that you may remove it.

## 7.6 How do I support different apps?

> [!IMPORTANT]
> **🎤 "Not every client supports every MCP feature. How do you deal with that?"**
>
> I build the main way with tools only, because not every app supports the other parts.
>
> - Everything else is an extra with a plan B: if the app can't show a question to the user, the tool says so and does nothing dangerous.
> - For questions, I look at what the client declares, never at the name of the app.
> - And I test with the oldest client that I promise to support.

**The problem.** Your tool `cancel_order` asks the user before it cancels. In your app, that looks great. A colleague uses another app and gets an error. A third one has an app from last year that only knows the old protocol. A fourth one has an app that can start only local programs. It is always the same server.

**An everyday example.** You invite 60 people to a big birthday party. Most of them answer on the web page. But your aunt has no internet. So at the bottom of the invitation there is also a phone number. The party is the same for all. Only the way to say "I'm coming" differs. And you don't guess from the name who has internet. You offer both.

**Now the technical part.** The differences are of three kinds: the **features**, the **version** of the protocol, and the **way of connecting**. One after the other.

### Difference 1: the features

| You want | If the app can't do it |
|---|---|
| Resource ([5.2](05-besides-tools.md)) | A tool that returns the same data |
| Prompt ([5.3](05-besides-tools.md)) | The steps in the tool description |
| A question to the user ([5.4](05-besides-tools.md)) | Do nothing, and say where the user can do it |
| Progress ([6.4](06-real-server.md)) | It is simply not shown. Nothing to do |
| Tasks ([6.4](06-real-server.md)) | Two normal tools with a job number |
| Apps, a small page in the chat ([5.6](05-besides-tools.md)) | The same facts as text |

How do you find out what an app can do? Some things the app tells you, and for the others you must look into its documentation and try:

- **Questions, Tasks and Apps** are declared by the client. New clients do that in each request ([3.2](03-one-tool-call.md)), old ones once at the start. Your code can look there
- **Resources, prompts and progress** are *not* declared. The server can't see whether the app shows them. Here only the documentation of the app helps, and a try

Don't check the *name* of the app. The app may learn the feature next month, and then your list is wrong. Also, anybody can write any name there.

The third line is the most important one. The plan B for a question must never be "then I do it without asking". You saw the reason in [5.4](05-besides-tools.md).

### Difference 2: the version of the protocol

In [3.3](03-one-tool-call.md) you saw who understands whom. FastMCP speaks the old and the new version. For normal tools, you don't have to do anything. I called my server with a client library that knows only the old version, and it worked.

Two things are different. In FastMCP, Tasks work only for new clients, and an old client simply gets the normal long call ([6.4](06-real-server.md)). And the question to the user works in a different way in each version. In the new one, the tool returns `InputRequiredResult` and is called again. In the old one, it writes `await ctx.elicit(…)` and waits in the middle. A small helper decides:

```python
NEW = "2026-07-28"

def way_to_ask(ctx):
    s = ctx.session
    caps = s.client_capabilities
    if not (caps and caps.elicitation):
        return "none"
    e = caps.elicitation
    if e.url and not e.form:
        return "none"  # only links
    rc = ctx.request_context
    if rc.protocol_version >= NEW:
        return "new"
    return "old"
```

(Versions are dates in the form year-month-day. So you can compare them as text.) It takes the place of `can_ask` from [5.4](05-besides-tools.md). `ask` and `said_yes` stay as they are. Here is the whole tool. It is long, but most of it you know:

```python
def find_open(order_id):
    order = ORDERS.get(order_id)
    if order is None:
        raise ToolError(
            f"No order {order_id}.")
    if order["status"] != "open":
        raise ToolError(
            "The order isn't open.")
    return order, str(order["total"])

@mcp.tool
async def cancel_order(
    order_id: str, ctx: Context
) -> str | InputRequiredResult:
    """Cancel an open order.
    Asks the user first."""
    order, total = find_open(order_id)
    question = (f"Cancel {order_id} "
                f"for {total} euros?")
    way = way_to_ask(ctx)

    if way == "none":
        return (
            "This app can't ask the "
            "user. Nothing was "
            "cancelled. They can do "
            "it at shop.example.")

    if way == "new":
        if ctx.request_state is None:
            return ask(question, total)
        yes = said_yes(ctx)
        asked = ctx.request_state
    else:
        r = await ctx.elicit(
            question,
            response_type=bool)
        yes = (r.action == "accept"
               and r.data is True)
        asked = total

    if not yes:
        return (
            "Not cancelled. Don't "
            "try again on your own.")
    order, now = find_open(order_id)
    if now != asked:
        return (
            "The total changed. "
            "Nothing was cancelled.")
    order["status"] = "cancelled"
    return f"{order_id} is cancelled."
```

- **`none`:** no question is possible, so nothing happens, and the text says where the user can do it
- **`new`:** the two calls from 5.4. The total comes back in the state
- **`old`** (the `else`): `ctx.elicit()` waits in the middle until the user has answered

After that, both ways meet. **The order is fetched again,** and that is important: while the user was thinking, somebody may have changed or shipped it. A yes to 120 euros isn't a yes to 150. (In 5.4 the tool asked again in this case. Here it simply stops, so that the code stays shorter.)

I called it with new and old clients, over HTTP:

```output
             normal       stateless
new client   asks         asks
old client   asks         asks nothing
app without
 questions   asks nothing asks nothing
```

"Asks nothing" means: the text "This app can't ask the user", and the order stays open. I also tried it with a user who says no, who closes the window and who forgets the tick, and with an order that changed while the question was open. Nothing was cancelled each time.

Look at the second line. The same old client *can* ask, but in stateless mode it doesn't get the question. Without a session, the server doesn't know what this client can do, and it couldn't send the question either. So you have to choose for the old clients: **several copies, or questions in the middle.** I would take several copies, because the tool has its plan B. Our helper does the right thing by itself.

### Difference 3: the way of connecting

- **The app speaks only the old SSE.** Before March 2025, there was another way over the network, with two addresses. It is called HTTP+SSE, and it is deprecated. The specification says that new programs shouldn't use it. Offer it only if an important user can't do anything else
- **The app can start only local programs.** Then you need a **bridge**: a small local program that speaks stdio with the app and HTTP with your server. FastMCP has one. In the config of the app it looks like a local server:

```json
{
  "mcpServers": {
    "shop": {
      "command": "uvx",
      "args": [
        "fastmcp-remote==4.2.12",
        "https://mcp.shop.example/mcp"
      ]
    }
  }
}
```

I started the bridge directly (without `uvx`, a tool that loads and starts Python programs) and called the tool through it with an old client. The answer was `paid`. The older, well-known program for the same job is `mcp-remote`.

### What do you promise?

Only what you have tested. "Works with every app" is a promise that you can't test. My advice: write down two or three apps that you support, with the features that work in each. Try these before each release. For all others you say: the tools should work, the rest may be missing.

**How the example fits.** The web page of the party is the full feature, for example the question in the chat. The phone number is plan B. And "don't guess from the name" is the rule not to check the name of the app.

**The limit.** What an app *declares* and how well it does it are two things. An app can say "I can show questions" and show them badly. Only a try in the real app tells you that ([6.7](06-real-server.md), level 4).

## What to remember

- **Local** for the user's own files, **online** for shared company data. Online means one place for updates, and also one place for mistakes
- **A web service** needs `http_app()`, uvicorn, a health check, a container with fixed versions, and keys from outside
- **Switch on the check for `Host` and `Origin`.** In FastMCP it is off for `http_app()`. It isn't a login
- **`0.0.0.0` inside the container,** otherwise nobody gets in
- **Look at the HTTP status with `curl`.** The app often hides it. 405 for a simple request means: you have arrived. 502 means: the proxy doesn't reach the server
- **Several copies:** `stateless_http=True` for old clients, data in a database, and the same `requestState` key for all
- **Change by adding.** New tool beside the old one, watch, then remove. If the meaning changes, the name must change. Keep a way back
- **Divide users, not requests,** when you try out a new version
- **Tools are the base, the rest needs a plan B.** Never do something dangerous only because the app couldn't ask

## Check yourself

<details class="qa">
<summary>1. The team wants to use your server in the Claude app. It runs in the company network, and with Claude Code it works. Why not in the Claude app?</summary>

Claude Code runs on the user's computer and reaches the company network. For a custom connector in the Claude app, the connection comes from Anthropic's cloud. It can't get in from outside. You need an address that is reachable from there, or a tunnel (7.1).

</details>

<details class="qa">
<summary>2. The container is running, the log says "Uvicorn running on http://127.0.0.1:8000", and nobody can reach it. What is wrong?</summary>

`127.0.0.1` inside a container means "only from inside this container". Start uvicorn with `--host 0.0.0.0` (7.2).

</details>

<details class="qa">
<summary>3. "Our server runs only on localhost, so we need no protection." What do you say?</summary>

A web page in the user's own browser may be able to reach it, with DNS rebinding. So the server must check `Origin`, and `Host` as well. With `mcp.run()` on localhost, FastMCP does it. With `http_app()` you must switch it on (7.2).

</details>

<details class="qa">
<summary>4. After moving to a new domain, every call fails with "Server returned an error response". What do you do first?</summary>

Look with `curl -i`. After a new domain there are three usual reasons: the name isn't known yet, the certificate doesn't fit, or 421, the new name is missing in `allowed_hosts` (or the proxy passes on another name) (7.3).

</details>

<details class="qa">
<summary>5. With one copy everything is fine. With two copies, users get an error after they have clicked "Yes, cancel it". Why?</summary>

Each copy has made its own key for `requestState`. The question came from copy A, and the answer went to copy B, which can't read it. Give all copies the same key (7.4).

</details>

<details class="qa">
<summary>6. You change amount from euros to cents. All tests are green, and no client gets an error. Why is this still the worst change of all?</summary>

Old calls still work, but they mean something else. Nobody gets a message, and the amounts are wrong by a factor of 100. A new meaning needs a new tool, with `amount_cents`. The old one stays for a while and multiplies by 100 (7.5).

</details>

<details class="qa">
<summary>7. You send 10% of the requests to a new version with a renamed tool. Why do calls fail?</summary>

The list can come from an old copy and the call can go to a new one, or the other way round. Divide users and not requests, for example with a second address (7.5).

</details>

<details class="qa">
<summary>8. A colleague suggests: "If the app is called Claude, we ask the user, otherwise we just do it." What are the two mistakes?</summary>

The name says nothing reliable about what the app can do. The client declares that itself. And "just do it" is the wrong plan B for something dangerous. Then the tool does nothing and says where the user can do it (7.6).

</details>

## How this chapter was checked

- **Written on 31 December 2026** from the pages below, which I opened, and from my own tests with FastMCP 4.2.12, uvicorn, nginx 1.24, Docker 29.9 and FastAPI 0.170 on Linux
- **Outputs.** All of them come from my tests. I shortened some, broke long lines and put several runs into one table. Instead of `mcp.shop.example`, my servers ran on local ports, and I set the name in the header
- **Tested in 7.2:** the check for `Host` and `Origin` in the three ways to start and in a mounted app, the health check with the container's own address and with another name, the container with and without `0.0.0.0`, both ways to stop, the keys in the layers, a missing key, FastAPI with its built-in MCP part, and a mounted server with and without `lifespan`
- **Tested in 7.3:** the check from inside the container, the status numbers in the text except 503, a wrong name and a wrong certificate, the redirects, the header for HTTPS in a container, silent calls and progress behind nginx
- **Tested in 7.4:** two copies with new and old clients, `requestState` with own keys and with the same key, stopping during a call and with a client that listens for changes
- **Tested in 7.5 and 7.6:** all changes in the table, the old tool that calls the new one, versions, `VersionFilter`, the cache, 20 tries with mixed copies, the tool with both ways to ask (five kinds of users, old and new, with and without sessions, and an order that changes meanwhile), an old client library, and the bridge
- **Only read, not tested:** Kubernetes, the update without a break, Cloud Run, the way to a real cloud provider, the message about a changed list with several copies, the connection from the Claude app, CORS with a real browser, DNS rebinding with a real page (I only sent its headers), and changing the key step by step
- **My advice, not a rule:** when to use which kind in 7.1, one simple health check, the order of steps to a public address, a new tool for a renamed input, the three steps of a change, the way back, dividing users, and the list of apps that you promise

### Sources

- FastMCP: [running on the web](https://gofastmcp.com/docs/deployment/http) · [FastAPI](https://gofastmcp.com/docs/integrations/fastapi) · [versions](https://gofastmcp.com/docs/servers/versioning) · [server settings, with the cache](https://gofastmcp.com/docs/servers/server) · [questions to the user, with several copies](https://gofastmcp.com/docs/servers/elicitation) · [tools, with the message about changes](https://gofastmcp.com/docs/servers/tools) · [the bridge](https://gofastmcp.com/docs/clients/fastmcp-remote)
- MCP: [Streamable HTTP](https://modelcontextprotocol.io/specification/2026-07-28/basic/transports/streamable-http) · [versions, old and new](https://modelcontextprotocol.io/specification/2026-07-28/basic/versioning) · [caching](https://modelcontextprotocol.io/specification/2026-07-28/server/utilities/caching) · [deprecated parts](https://modelcontextprotocol.io/specification/2026-07-28/deprecated)
- Containers: [Docker, good practice](https://docs.docker.com/build/building/best-practices/) · [Docker, secrets](https://docs.docker.com/build/building/secrets/) · [Docker, open ports](https://docs.docker.com/engine/network/port-publishing/) · [Kubernetes, liveness and readiness](https://kubernetes.io/docs/concepts/workloads/pods/probes/) · [Cloud Run, minimum instances](https://docs.cloud.google.com/run/docs/configuring/min-instances) · [Cloud Run, time limit](https://docs.cloud.google.com/run/docs/configuring/request-timeout)
- nginx and uvicorn: [proxy settings](https://nginx.org/en/docs/http/ngx_http_proxy_module.html) · [size limit](https://nginx.org/en/docs/http/ngx_http_core_module.html) · [uvicorn, settings](https://uvicorn.dev/settings/)
- Chrome: [asking before local network access](https://developer.chrome.com/blog/local-network-access)
- Apps: [Claude, custom connectors](https://support.claude.com/en/articles/11175166-get-started-with-custom-connectors-using-remote-mcp) · [Claude Code, MCP](https://code.claude.com/docs/en/mcp)
