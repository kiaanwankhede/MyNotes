# Chapter 7: How do I put it online?

*You learn to turn your server into a web service, to pack it, to find out why it fails online, to run several copies of it, and to change it without breaking anything for the people who use it.*

> [!NOTE]
> **How to read this chapter**
> - You need [6.1](06-real-server.md) (the server with a database) and [3.3](03-one-tool-call.md) (old and new versions)
> - If you have little time, read 7.1, 7.2 up to step 4 and the table in step 5, the list in 7.3, and the start of 7.4. Read 7.5 before you change a tool that others already use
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
> - But then I also need a login, limits for each user ([6.6](06-real-server.md)), and a server that stays up, because one mistake hits everybody.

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

**The second line is the most important one.** A local server may do what its user may do. An online server has *its own* rights: it sees the orders of all customers. So the question "may this person see this order?" doesn't answer itself any more. Your code must ask it at each call.

**Is stdio always local and HTTP always online?** stdio is always local. HTTP can be both: in 7.2 the server first runs over HTTP on your own laptop. "Online" means that others can reach it.

**So which one?** That depends on where the data is and how many people need it. My advice:

- **Files and programs on the user's computer:** local. An online server can't see them
- **Company data for a team:** online
- **One person tries something out:** local. It is the fastest way
- **Secret company data:** online, but with an address that works only inside the company network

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

And one small rule from the same page: Claude connects only to the normal HTTPS port, 443. An address such as `https://example.com:8443/mcp` doesn't work.

Ask where the client runs before you choose a place for your server.

**How the example fits.** The printed guide is the local server: always there, but the updates are slow. The information desk is the online server. "Closed for everybody" is the price of the one place.

**The limit.** Online isn't "better". Each online server is one more thing that somebody has to watch, pay for and protect. If three colleagues use a tool once a week, a local server in a shared repository may be enough.

## 7.2 How do I run it as a web service?

> [!IMPORTANT]
> **🎤 "How do you deploy an MCP server?"**
>
> As a normal web service in a container.
>
> - I create a web app from the server and run it with uvicorn.
> - It gets its keys from outside, never inside the image.
> - It has one address that says "I'm alive" and one that says "I'm ready to work".
> - I switch on the check of Host and Origin, against DNS rebinding, because FastMCP leaves it off for a web app.
> - A reverse proxy in front does HTTPS.
> - And before real data goes in, it needs a login.

**The problem.** `mcp.run()` without anything else uses stdio, and that is for one computer. For the network, some things are missing: a fixed address, a way for others to see that the server is alive, a safe place for passwords, and a check of who is knocking.

**An everyday example.** You bake cakes at home, and the neighbours come to your kitchen. Now you open a real shop. The cakes stay the same. But you need an address, a sign that says "open", a safe for the money, and somebody at the door who looks at who comes in.

**Now the technical part.** This is what we want at the end:

```mermaid
%%{init: {"themeVariables": {"fontSize": "17px"}, "flowchart": {"nodeSpacing": 18, "rankSpacing": 32, "padding": 8}}}%%
flowchart TD
    A["App"] -->|HTTPS| P["Reverse proxy<br/><i>from the provider</i>"]
    P -->|HTTP| K["<b>Container, you build it</b><br/>uvicorn receives the requests<br/>web.py and server.py"]
    K --> D[("Database<br/><i>from the provider</i>")]
```

Four words for this picture:

- **uvicorn:** a program that runs Python web apps. It comes with FastMCP
- **Container:** a package with your code, Python and all libraries. **Docker** is the best-known program for it. The finished package, before you start it, is called an **image**
- **Reverse proxy:** a program that stands in front, speaks HTTPS with the world and passes each request on. nginx is a well-known one
- **Provider:** a cloud service, or a team in your company. You give it the image, and it usually brings the proxy and the database

**Do you need all that?** For a first test, step 1 is enough. For real users, you need all of it, but the provider does a large part. **Kubernetes**, a system that runs many containers, is a question for the provider or your company. You don't need it for MCP.

### Step 1: from the script to a web app

We take the server from [6.1](06-real-server.md), with `server.py` and `orders.py`. Both stay as they are. So the server still runs locally, and its tests still work. The web part gets a file of its own, `web.py`:

```python
import os
import psycopg
from starlette.responses import (
    JSONResponse)
from server import mcp

@mcp.custom_route(
    "/health", methods=["GET"])
async def health(request):
    return JSONResponse(
        {"status": "ok"})

@mcp.custom_route(
    "/ready", methods=["GET"])
def ready(request):
    with psycopg.connect(
        os.environ["SHOP_DB"],
        connect_timeout=2,
    ) as db:
        db.execute("select 1")
    return JSONResponse(
        {"status": "ready"})

app = mcp.http_app(
    stateless_http=True,
    host_origin_protection=True,
    allowed_hosts=[
        os.environ["PUBLIC_HOST"]],
)
```

The file has two parts:

- **`/health` and `/ready`** are two small web addresses for the program that watches your server. They are no tools, and the model never sees them
- **`app`** is the MCP server as a normal web app. `stateless_http=True` is for several copies, and 7.4 explains it. The last two settings are the person at the door (step 2)

Then you start it. `--port` is the number of the door: one computer can run many services, and each one listens at its own number.

```bash
export SHOP_DB=...
export PUBLIC_HOST=mcp.shop.example
uvicorn web:app --port 8000
```

(In PowerShell you write `$env:SHOP_DB = "..."`.) `web:app` means: in the file `web.py`, take the variable `app`. The address for clients is now `http://localhost:8000/mcp`. **The `/mcp` at the end belongs to it.** If you forget it, you get "Not Found".

(`mcp.run(transport="http")` works, too. The FastMCP page recommends it for internal tools and simple cases. With `http_app()` you have more control.)

**Why two addresses for the watcher?** Because there are two questions. I stopped the database while the server was running:

```output
/health   200   {"status":"ok"}
/ready    500   Internal Server Error
```

When the database was back, `/ready` answered with 200 again, without a restart. So each address has its own job:

- **`/health` asks: is the process stuck?** If yes, it must be restarted. So don't ask the database here: a restart of your server doesn't repair a dead database. Kubernetes calls this *liveness*
- **`/ready` asks: can it work right now?** If no, it gets no requests for a moment, and nothing is restarted. Kubernetes calls this *readiness*

(The 500 is enough for the watcher. It only looks whether the status means success. If your provider asks for only one address, give it `/health`. And `/ready` tests the database, not the pool: if all ten connections are busy, it still says yes.)

And a *new* copy? Without a database it gives up after ten seconds, because of `pool.wait` from 6.1. That is right: old copies stay, and no broken new one joins them.

Neither address asks for a login, so don't put any secrets into the answers.

### Step 2: who sent you? The check of Host and Origin

The first idea is: my server runs only on my laptop, at `localhost`, so nobody else can reach it. That is wrong. A web page in *your* browser may be able to. The trick is called **DNS rebinding**:

1. You open the page `evil.example` in your browser
2. Then its owner changes the address book of the internet (the DNS). The name `evil.example` now points to `127.0.0.1`, and that is your own computer
3. The page sends a request to `evil.example`. For the browser, this is still the same page, so it is allowed. But the request arrives at your local MCP server

```mermaid
%%{init: {"sequence": {"diagramMarginX": 4, "actorMargin": 12, "width": 92, "messageFontSize": 17, "actorFontSize": 17, "noteFontSize": 16, "mirrorActors": false}}}%%
sequenceDiagram
    participant E as evil.example
    participant B as Browser
    participant S as Local server
    B->>E: open page
    E-->>B: page
    Note over E: name now means<br/>127.0.0.1
    B->>S: Host:<br/>evil.example
    S-->>B: status of A17
```

The last arrow is the damage: without a check, your own server gives its data to the foreign page. The same trick can reach servers inside a company network, through the browser of an employee.

What gives the attacker away? The *name* in the request. **`Host`** says which name was called, and **`Origin`** says which web page sent the request. The server compares both with a list. The specification says that a server *must* check `Origin` and refuse a wrong one with the status 403.

FastMCP can do it. But look at when:

| How you start it | Is the check on? |
|---|---|
| `mcp.run(transport="http")` on `localhost` | Yes |
| `mcp.run(…)` with another address, such as `0.0.0.0` | **No** |
| `mcp.http_app()` | **No** |

That is why `host_origin_protection=True` stands in our code. The right name comes from outside, in the variable `PUBLIC_HOST`. For my test it was `mcp.shop.example`. `localhost` is always allowed. I sent the same request with and without the check:

```output
                       off    on
Host: mcp.shop.example 200    200
Host: evil.example     200    421
Origin: evil.example   200    403
```

(200 means "fine", 421 "wrong name", 403 "forbidden". In the last line, `Host` was right. I shortened the web address.)

> [!WARNING]
> **This check isn't a login.** It stops web pages that misuse somebody's browser. A normal program can write any `Host` it likes, or send no `Origin` at all, and then it is let in. The login comes in Chapter 8.

**The container restarts again and again?** Then look here first. The list counts for `/health` and `/ready`, too. If the watcher calls your server by another name, for example the name of a service in the network, it gets 421. It thinks that the server is dead and restarts it, for ever. So add this name to the list.

### Step 3: pack it

On your laptop there is the right Python and the right packages. On the server, maybe not. So you build an image. The recipe is a file called `Dockerfile`:

```docker
# a small Linux with Python
FROM python:3.13-slim
WORKDIR /app
# the libraries
COPY requirements.txt .
RUN pip install --no-cache-dir \
    -r requirements.txt
# your code
COPY *.py .
# not as administrator
RUN useradd --create-home shop
USER shop
# the command at the start
CMD ["uvicorn", "web:app", \
     "--host", "0.0.0.0", \
     "--port", "8000"]
```

And `requirements.txt` has the exact versions:

```text
fastmcp==4.2.12
psycopg[binary,pool]==3.3.11
```

`build` makes the image and calls it `shop:1`, and `run` starts it. `-e` hands in an environment variable:

```bash
docker build -t shop:1 .
docker run \
  -p 127.0.0.1:8000:8000 \
  -e PUBLIC_HOST=mcp.shop.example \
  -e SHOP_DB=... shop:1
```

(In `-p`, the first 8000 is the door of your computer, and the second one is the door of the container. Here, `SHOP_DB` needs the address of the database as the *container* sees it. `localhost` would be the container itself.)

Then I called the tool from outside the container:

```bash
fastmcp call \
  http://localhost:8000/mcp \
  order_status order_id=A17
```

It answered `paid`. Five things in these files are there for a reason:

- **`--host 0.0.0.0`** is the most important one. It means "listen on all addresses". Without it, uvicorn listens on `127.0.0.1`, "only this computer", and inside a container that is the container itself. My request then ended with `Connection reset by peer`, although the log said that the server was running
- **`127.0.0.1:` in front of the ports** is for the test on your laptop. Without it, Docker opens the door for your whole network
- **`USER shop`:** without it, your program runs as the administrator (`root`) of the container. If somebody breaks in, they should have as few rights as possible
- **The exact versions:** without them, the image that you build in March has other packages than the one from January, and nobody changed your code. (The packages that *these* packages need can still change. A lock file, for example from the tool `uv`, fixes all of them)
- **`CMD [ … ]` with brackets** starts uvicorn directly, so it hears the signal "please stop". With a shell in between, the signal didn't arrive in my test. Docker waited ten seconds and then cut off the running calls

**And the worker from [6.4](06-real-server.md)?** It is a second container from the *same* image, only with another command:

```bash
docker run -d \
  --restart unless-stopped \
  -e SHOP_DB=... \
  shop:1 python worker.py
```

`-d` means "in the background". With `--restart unless-stopped`, Docker starts it again when it has crashed. I let mine crash on purpose, and Docker started it again. An update also stops the worker, perhaps in the middle of a report. Another worker takes that job again later, as in 6.4.

### Step 4: a safe place for keys

You know the rule from [2.3](02-first-server.md): keys come from outside, as environment variables. `SHOP_DB` is such a key, because the password is in it. With containers there is a new way to do it wrong. An image consists of **layers**, one for each command. Nothing disappears from a layer. I tried two mistakes:

```docker
ENV API_KEY=sk-test-secret
COPY .env /x/
RUN rm -rf /x
```

The first line can be read with `docker history`. And the file `.env`? The last line deletes it. But it is still in the layer before. I unpacked the image, and there it was:

```output
ENV API_KEY=sk-test-secret
API_KEY=sk-file
```

So whoever can download the image has your keys. The right way:

- **When it starts:** give the key at `docker run` or, better, let your cloud provider or Kubernetes hand it in from its store for secrets
- **A file `.dockerignore`** with the lines `**/.env*`, `**/.git` and `**/.venv`. Then a careless `COPY . .` doesn't take them along
- **A key that was in an image is no longer a secret.** Make a new one and switch off the old one. A new image alone doesn't help
- **Stop at once if a key is missing.** `os.environ["SHOP_DB"]` does that: my container ended directly with `KeyError: 'SHOP_DB'`. A server that starts without its key and fails only at the first customer is worse

### Step 5: to the public address

Up to here, everything has happened on your laptop. The rest is the same as for any other web service, and most companies already have a path for it:

| You | The provider |
|---|---|
| Upload the image to a store for images, a *registry* | Starts it, and starts it again after a crash |
| Name the port, the keys, `/health` and `/ready` | Asks these addresses every few seconds |
| Choose a name, such as `mcp.shop.example`, and put it into `PUBLIC_HOST` | Connects the name with your container |
| Nothing | HTTPS, with the proxy |

- **First a test version** with invented data. Test it from outside (7.3). Then the *same* image goes to production, only with other keys and another name
- **Changes to the tables** are a step of their own, once, before the new version starts. If each copy did it at its start, they would get in each other's way
- **For the next version,** a CI does it for you: run the tests ([6.7](06-real-server.md)), build the image with a new number, upload it, start the test version

I haven't done these steps with a real provider for this chapter. The names of the buttons differ from provider to provider.

**And how do the 40 people connect?** With the address, instead of a command. For Claude Code:

```bash
claude mcp add \
  --transport http \
  shop https://mcp.shop.example/mcp
```

Other apps have a field for the address, or a config file with an entry `"url"` in place of `"command"` ([2.3](02-first-server.md)). How your own agent connects is in Chapter 10.

**How the example fits.** The address on the door is `https://…/mcp`. The sign "open" is the health check. The safe is the store for secrets, and the check in step 2 is the person at the door who asks: "Who sent you?" But this person doesn't ask for a passport. That is the login, and it is still missing.

**The limit.** A running container isn't yet a good service. Somebody has to see that it is slow, or that errors increase. Logs and numbers for that are a topic for Chapter 11.

### Only if you already have a FastAPI app

FastAPI is a popular Python library for web APIs. You can hang the MCP server into such an app. That is called **mounting**:

```python
from fastapi import FastAPI
from web import app as mcp_app

app = FastAPI(
    lifespan=mcp_app.lifespan)
app.mount("/", mcp_app)
```

- **`lifespan=` is easy to forget.** FastAPI doesn't run the start code of a mounted app. Then the app starts without a complaint, and the first MCP call fails. In the log you find `Task group is not initialized`
- **Mount at the end of the file:** `"/"` catches everything that no line above it has taken
- Since version 0.169, FastAPI also has MCP built in, with `app.mcp()`

> [!WARNING]
> **The login of your FastAPI app doesn't protect the tools.** I built an app in which *every* request needs a login, and I didn't log in. `/orders/A17` answered with 401, "Unauthorized". The tool on the same app answered `paid`. The MCP part needs its own login (Chapter 8).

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

1. **In the container.** `docker exec` runs a command inside a container that is already running. The small Python image has no `curl`, but it has Python and the library `httpx2` from FastMCP:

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

If the client works from outside and the app still doesn't, the problem is in the app or in the login.

### The list

This is for looking things up. "First suspects" are those that I would expect after a new start. That is my guess, not a count.

| What you see | Look here first |
|---|---|
| Connection refused, reset (first suspect) | `--host 0.0.0.0`, the port |
| Could not resolve host | The name (DNS) |
| SSL certificate problem | The certificate: expired, or for another name |
| 301, 307 | Slash at the end, `https://` |
| 400 with `Missing session ID` | `stateless_http=True` is missing. With `curl`: you have arrived |
| Another 400 | Perhaps a proxy removes MCP headers ([3.4](03-one-tool-call.md)) |
| 401 | The login (Chapter 8) |
| 403 with `Forbidden Origin` | `allowed_origins` |
| Another 403 | Rights (Chapter 8), or a firewall |
| 404 (first suspect) | `/mcp` in the address |
| 404 with `Session not found` | Several copies (7.4) |
| 413 | Too big: over 4 MB for FastMCP, over 1 MB for nginx |
| 421 (first suspect) | `allowed_hosts`, and the `Host` line in the proxy |
| 502 (first suspect) | Does the server run? Port? `0.0.0.0`? |
| 503 | Often: no healthy copy. Look at `/ready` |
| 504, or the answer breaks off | The time limit of the proxy |
| All progress at the end | Buffering in the proxy |
| Container restarts again and again | 421 for `/health` (7.2, step 2) |
| Only the first call is slow | The service switches off unused containers (*cold start*) |
| Only a web page can't call it | CORS, a rule of browsers |

This is the path, with the errors that are typical for each station:

```mermaid
%%{init: {"themeVariables": {"fontSize": "16px"}, "flowchart": {"nodeSpacing": 18, "rankSpacing": 32, "padding": 8}}}%%
flowchart TD
    A[App] --> D["Name and HTTPS<br/><i>could not resolve, certificate</i>"]
    D --> P["Proxy<br/><i>502, 504, 413</i>"]
    P --> H["Check of Host and Origin<br/><i>421, 403</i>"]
    H --> S["MCP server<br/><i>405 with curl: arrived</i>"]
```

Now the cases that need more than one line.

### 502 or "connection refused": nobody is there

Both mean that nobody listens at this door: the server doesn't run, the port is wrong, or it listens only on `127.0.0.1` in its container (7.2, step 3). The difference is only who notices it. Without a proxy, *you* get "connection refused" or "reset". With a proxy, *the proxy* gets that error, and you see its 502.

And if it works for you, but not in the Claude app? Then the request comes from Anthropic's cloud and can't get into your company network (7.1).

### 421: the wrong name

That is the check from 7.2, step 2. After the switch to a new domain, everything is refused, because the new name isn't in `allowed_hosts`.

There is a second reason that is harder to find: **the proxy changes the name.** By default, nginx doesn't send the name from the client. It sends the name from its own config. I had named my server there `shopserver`, and the result was:

```output
client:  Server returned an error
         response
curl:    421 Misdirected Request
```

The client doesn't tell you the number. That is why you need `curl`. The repair is in the config of nginx:

```nginx
location / {
  proxy_pass http://shopserver;
  proxy_set_header Host $http_host;
  proxy_set_header
    X-Forwarded-Proto $scheme;
}
```

- **`Host`** passes on the original name. After that, the tool answered. Write this line even if you see no error: otherwise nginx may send a name that is always allowed, and the check tests nothing any more. In a test, even `evil.example` came through
- **`X-Forwarded-Proto`** says whether the request came in with `https`. Between proxy and server it is only HTTP, so your server can't see that itself. uvicorn believes this line only from its own computer and from addresses that you name in the variable `FORWARDED_ALLOW_IPS`. Put the address of the proxy there, in my test `172.17.0.1`. Without that, a redirect of your server points to `http://`

### 301 or 307: please go somewhere else

With a redirect, the server says: "Not here, go to this other address." It happens with a slash too many (`/mcp/`), or with `http://` in place of `https://`. A browser follows quietly, but not every MCP client does. The FastMCP client follows a 307 within the same server, for example from `/mcp/` to `/mcp`. It doesn't follow the common 301. And the first request has then already travelled without encryption.

So write the final address into the config, with `https://` and without a slash at the end.

### 504: the proxy has waited too long

Every proxy has a time limit. nginx waits 60 seconds by default, but it counts only the *silence*. FastMCP sends a small sign of life after about 15 seconds without a word, and then nginx starts to count again. A tool that worked for 24 seconds came through an nginx that waits only 20.

So you see this problem above all in two cases:

- **The limit is below 15 seconds.** Keep it clearly above
- **The service counts the *whole* request.** Then signs of life don't help. Google's Cloud Run, for example, stops a request after 5 minutes by default. For such long work, use a job ID ([6.4](06-real-server.md))

And the client has a limit of its own. Even progress messages don't always stop its clock ([6.4](06-real-server.md)).

(If the answer has already begun, you see no 504. It simply breaks off, because the status 200 is already sent.)

### Everything arrives at the end

The tool sends progress messages, "1 of 4", "2 of 4". On the laptop you see them one by one. Online, nothing happens for a long time, and then all of them come at once. The reason is called **buffering**: the proxy collects the answer and passes it on when it is complete.

FastMCP sends a header against it, `X-Accel-Buffering: no`. nginx understands it. I also told an nginx to ignore it:

```output
               1    2    3    4   end
header heard  1.1  2.1  3.1  4.1  4.1
not heard     4.1  4.1  4.1  4.1  4.1
```

(Seconds after the start.) So with nginx and FastMCP, I needed no extra line. The FastMCP page still recommends `proxy_buffering off`, and that does no harm. Other proxies may not know this header. Then look for a setting with the word "buffering".

### A web page can't call it

If JavaScript *in a browser* calls your server directly, the browser first asks: "May this page do that?" This rule is called **CORS**. You need the address of your page in `allowed_origins`, and a CORS setting, for which the FastMCP page has an example. You don't need this for Claude or ChatGPT in a browser: there the cloud behind it calls your server.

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
> - If a tool asks the user something, all copies need the same key for `requestState`. Otherwise the answer fails at another copy.
> - And before a copy stops, it gets no new calls and finishes the running ones.

**The problem.** Do you need several copies at all? For a small team, often not. You need them if one copy is too slow, or if the server must not be away during an update. So you start two copies. Suddenly some calls fail, and when you try again, they work. Such mistakes are hard to find, because each copy alone is fine.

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

### Only for old clients: the session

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

You may read the tip to use *sticky sessions*: the load balancer sends the same client always to the same copy. Don't rely on it. It often works with cookies, small notes that a browser keeps, and the FastMCP page warns that many MCP clients don't send them back. And the session still dies with its copy.

**uvicorn's `--workers 4` makes copies, too:** four processes in one container, each with its own memory. So everything in this section also counts for them. (They only share the name with the worker from 6.4, the program for long jobs.)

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

The user clicks "Yes, cancel it", and gets an error. But not always: if the answer happens to come back to the same copy, everything works. The repair is one more setting in your `FastMCP(…)`. All others, such as `lifespan`, stay:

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

`keys` is a list, so that you can change the key without a break. The first one encrypts, and *all* of them can decrypt. The rule is: every copy must be able to *read* a new key before one copy *writes* with it. So you go in three steps, each one on *all* copies before the next one begins:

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

So put the times in the right order. If your longest call takes 30 seconds, then for example:

| Who | Time |
|---|---|
| Your longest call | 30 s |
| uvicorn still takes new calls, `--timeout-lame-duck` | 5 s |
| After that, uvicorn waits for running calls, `--timeout-graceful-shutdown` | 35 s |
| Docker, `docker stop -t` | 45 s |

(The client must wait longer than your longest call, too. That is its own setting, see [10.2](10-own-agent.md). The 20 seconds in the example there would be too short here.)

Why does uvicorn need a limit at all? Some clients keep a line open to hear about changes ([3.2](03-one-tool-call.md)). uvicorn would wait for them, too.

**An update without a break** then goes like this:

1. A new copy starts. When `/ready` says yes, it gets calls
2. The old copy gets the signal to stop, and the load balancer sends it no new calls. It may need some seconds to notice. Normally, uvicorn refuses new calls at once, and they would fail. With `--timeout-lame-duck 5` it still takes them for five seconds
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

Now we can solve the problem from the beginning: `order_id` should become `order_number`, and `amount` in euros should become `amount_cents`, because with whole euros nobody can pay back 20.50. If you change this *in* the old tool, each old call fails. So you make a **new tool** with the new inputs. The old one stays as it is and calls the new one:

```python
@mcp.tool
def refund_cents(
    order_number: str,
    amount_cents: int,
) -> str:
    """Pay back a part of an order.
    The amount is in cents."""
    return do_refund(
        order_number, amount_cents)

@mcp.tool
def refund(
    order_id: str, amount: int
) -> str:
    """Old. Use refund_cents instead."""
    return refund_cents(
        order_id, amount * 100)
```

(`do_refund` is the function that does the work. It takes the order and the cents, and I don't show it here. The tool `refund_order` in [4.7](04-good-tools.md) is another one: it pays back a complete order.)

**And the protection against paying twice?** In 4.7, the order number was enough as the key, because each order gets only one refund. Here two refunds of 20 euros for A17 can both be right. So you need a number for each single refund, as for the tickets in 4.7.

An old call with 20 euros and a new call with 2000 cents gave the same result in my test. The work itself is in one place, and the old tool only translates.

After that, you do it in three steps:

1. **Add.** Both tools are there, as above
2. **Watch.** The log line from [6.6](06-real-server.md) shows whether somebody still calls `refund`. *Who* it is, you see only after the login (Chapter 8), when you write the user into the line
3. **Remove** the old one when nobody uses it any more, or on a date that you announced early

In between, the model sees two similar tools, and you know from [4.1](04-good-tools.md) that this isn't good. So step 2 shouldn't take a year.

Can't one tool take both names, with two optional inputs? Yes, but then the model sees two inputs for the same thing, and no input is required any more. For a new name of an input I prefer a new tool.

**The description is also a change.** For a normal program, a comment is only a comment. A model reads the description and decides with it. A better sentence can mean that the tool is suddenly called twice as often. So test a new description like new code ([4.1](04-good-tools.md)).

**And the versions in FastMCP?** You can write `@mcp.tool(version="2.0")` and keep two versions under the same name. But a client sees only the highest one, and a call without a version goes there, too. So this alone doesn't protect your old users. It helps if you want **two addresses from one code**, one with the old tools and one with the new ones. The filter for that is called `VersionFilter`.

### First a few users, then all

You want to give the new version to a few people first. With web pages, you often send 10% of the requests to the new copies. I tried that with MCP. Copy A had the old tool `refund`, copy B the new `refund_cents`, and the load balancer switched between them in turn:

```output
20 tries: 0 worked
10 x  Unknown tool: 'refund'
10 x  Unknown tool: 'refund_cents'
```

Every time, the list came from one copy and the call went to the other one. That was half and half. With 10% new copies fewer calls fail, but some always do. So don't divide *requests*. **Divide users.** Give the new version its own address and let one team use it first. Or decide by the logged-in user who gets which tools.

The same happens for a short time in each normal update, when old and new copies run side by side.

- That is one more reason for step 1 above: if both tools are in the new version, only the calls to the *new* tool can still fail for a moment.
- And if you want to avoid even this, put out the version first *without* showing the new tool. When all copies have it, switch it on everywhere at once.

### And if the new version is bad?

Then you want to go back, quickly. Think about it *before* the update:

- **Keep the old image.** `shop:1` still exists, so you start it again. That is one more reason to give each image a number
- **Or switch off only the new tool,** if the rest is fine
- **Some clients now have the *new* list.** They call `refund_cents`, and the old version doesn't know it. This lasts as long as their cache
- **The data must still fit.** If the new version has renamed a column in the database, the old code finds nothing. So the same rule counts there: first add, and remove much later

### How long do clients keep the old list?

Up to the time that your server names ([3.2](03-one-tool-call.md)). In FastMCP you set it in seconds: `FastMCP("shop", cache_ttl=300)`. If you set nothing, the time is 0: please ask again each time.

I tested what a cache does during a change. The client had the old list, and I renamed the tool:

```output
list from the cache:  refund
call refund:          Unknown tool
list after the time:  refund_cents
```

So with 300 seconds, the change needs up to five minutes to arrive.

- **The time is only a hint.** Some programs load the list once at the start and keep it much longer
- **The server can also send a message** that the list has changed. But not every client listens, and with several copies only the clients of *one* copy hear it. So don't rely on it
- **Leave `cache_scope` at `private`.** With `public`, a proxy may keep the list for everybody. Don't use that if users see different tools: somebody gets the manager's list ([5.2](05-besides-tools.md))

### Three different versions

In a talk about versions, people often mix three things:

- **The version of the protocol,** such as `2026-07-28`. Client and server agree on it by themselves ([3.2](03-one-tool-call.md))
- **The version of your server and its tools.** That is this section
- **The versions of your libraries.** Fix them (7.2, step 3). And after an update of FastMCP, let your tests run before users notice something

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
| A resource ([5.2](05-besides-tools.md)) | A tool that returns the same data |
| A prompt ([5.3](05-besides-tools.md)) | The steps in the tool description |
| A question to the user ([5.4](05-besides-tools.md)) | Do nothing, and say where the user can do it |
| Progress ([6.4](06-real-server.md)) | It is simply not shown. Nothing to do |
| Tasks ([6.4](06-real-server.md)) | Two normal tools with a job ID |
| Apps, a small page in the chat ([5.6](05-besides-tools.md)) | The same facts as text |

How do you find out what an app can do? Some things the app tells you, and for the others you must look into its documentation and try:

- **Questions, Tasks and Apps** are declared by the client. New clients do that in each request ([3.2](03-one-tool-call.md)), old ones once at the start. Your code can look there
- **Resources, prompts and progress** are *not* declared. The server can't see whether the app shows them. Here only the documentation of the app helps, and a try

Don't check the *name* of the app. The app may learn the feature next month, and then your list is wrong. Also, anybody can write any name there.

The third line is the most important one. The plan B for a question must never be "then I do it without asking". You saw the reason in [5.4](05-besides-tools.md).

### Difference 2: the version of the protocol

In [3.3](03-one-tool-call.md) you saw who understands whom. FastMCP speaks the old and the new version. For normal tools, you don't have to do anything. I called my server with a client library that knows only the old version, and it worked.

Two things are different:

- **Tasks** work only for new clients. An old client simply gets the normal long call ([6.4](06-real-server.md))
- **A question to the user** works in a different way in each version. In the new one, the tool returns the question and is called again. In the old one, it writes `await ctx.elicit(…)` and waits in the middle

**Do you need both ways?** Only if old clients must be able to answer questions. Otherwise the tool from [5.4](05-besides-tools.md) is enough: for them it ends with an error, and nothing is cancelled. And even with both ways, an old client can't be asked in stateless mode:

```output
             normal       stateless
new client   is asked     is asked
old client   is asked     not asked
app without
 questions   not asked    not asked
```

"Not asked" means: the tool says "This app can't ask the user", and the order stays open. Why can't the old client be asked in stateless mode? Without a session, the server doesn't know what this client can do, and it couldn't send the question either.

So for old clients you must choose: **several copies, or questions in the middle.** I would take several copies, because the tool has its plan B.

**If you do need it,** you add two functions to the tool from 5.4. The first one finds the way:

```python
NEW = "2026-07-28"

def way_to_ask(ctx):
    if not can_ask(ctx):
        return "none"
    rc = ctx.request_context
    if rc.protocol_version >= NEW:
        return "new"
    return "old"
```

(Versions are dates in the form year-month-day. So you can compare them as text. `request_context` is the message that has just arrived.) The second one asks in the old way:

```python
async def ask_old(
    ctx, order_id, question, total
):
    r = await ctx.elicit(
        question, response_type=bool)
    if not (r.action == "accept"
            and r.data is True):
        return (
            "Not cancelled. Don't "
            "try again on your own.")
    order = find_open(order_id)
    if str(order["total"]) != total:
        return (
            "The total changed. "
            "Nothing was cancelled.")
    order["status"] = "cancelled"
    return f"{order_id} is cancelled."
```

And in `cancel_order`, two places change:

```python
    way = way_to_ask(ctx)
    if way == "none":
        return (...)  # as before

    # total and question: as before

    if way == "old":
        return await ask_old(
            ctx, order_id,
            question, total)
    # the rest stays as in 5.4
```

**In `ask_old`, the order is fetched again after the question,** and that is important: while the user was thinking, somebody may have changed or shipped it. A yes to 120 euros isn't a yes to 150. (Here the tool simply stops in this case. In 5.4 it asks again.)

**With a real database,** two things change. The check and the change must be one step, so that nothing comes in between ([5.4](05-besides-tools.md)). And this tool must be `async`, so a slow database call in it needs a library with `await`. Otherwise it blocks all others ([6.3](06-real-server.md)).

### Difference 3: the way of connecting

- **The app speaks only the old SSE.** This is the way over the network from before March 2025 ([3.4](03-one-tool-call.md)). Offer it only if an important user can't do anything else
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
- **A web service** needs `http_app()`, uvicorn, `/health` and `/ready`, a container with fixed versions, and keys from outside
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
- **Tested in 7.2:** the check for `Host` and `Origin` in the three ways to start, the health check with the container's own address and with another name, the container with and without `0.0.0.0`, both ways to stop, the keys in the layers, a missing key, and a mounted server with and without `lifespan`
- **Tested again on 2 January 2027:** the server from 6.1 with its database in a container (before I moved the web part into `web.py`; after that I ran `web.py` without a container), the tests from 6.7, a new call while a copy stops, with and without `--timeout-lame-duck`, `/health` and `/ready` with a stopped database, a worker that crashes, the block for nginx with HTTPS in front, the mounted FastAPI app, and the tool with both ways to ask (new and old clients, with and without sessions, an order that changes meanwhile)
- **Tested in 7.3:** the check from inside the container, the status numbers in the text except 503, a wrong name and a wrong certificate, the redirects, silent calls and progress behind nginx
- **Tested in 7.4:** two copies with new and old clients, `requestState` with own keys and with the same key, stopping during a call and with a client that listens for changes
- **Tested in 7.5 and 7.6:** all changes in the table, the old tool that calls the new one, versions, `VersionFilter`, the cache, 20 tries with mixed copies, an old client library, and the bridge. (There the new tool was called `refund_order`. I changed only the name)
- **Only read, not tested:** Kubernetes, the update without a break, Cloud Run, changes to the tables, the way to a real cloud provider, the message about a changed list with several copies, the connection from the Claude app, CORS with a real browser, DNS rebinding with a real page (I only sent its headers), and changing the key step by step
- **My advice, not a rule:** when to use which kind in 7.1, the two addresses for the watcher, the order of steps to a public address, a new tool for a renamed input, the three steps of a change, the way back, dividing users, and the list of apps that you promise

### Sources

- FastMCP: [running on the web](https://gofastmcp.com/docs/deployment/http) · [FastAPI](https://gofastmcp.com/docs/integrations/fastapi) · [versions](https://gofastmcp.com/docs/servers/versioning) · [server settings, with the cache](https://gofastmcp.com/docs/servers/server) · [questions to the user, with several copies](https://gofastmcp.com/docs/servers/elicitation) · [tools, with the message about changes](https://gofastmcp.com/docs/servers/tools) · [the bridge](https://gofastmcp.com/docs/clients/fastmcp-remote)
- MCP: [Streamable HTTP](https://modelcontextprotocol.io/specification/2026-07-28/basic/transports/streamable-http) · [versions, old and new](https://modelcontextprotocol.io/specification/2026-07-28/basic/versioning) · [caching](https://modelcontextprotocol.io/specification/2026-07-28/server/utilities/caching) · [deprecated parts](https://modelcontextprotocol.io/specification/2026-07-28/deprecated)
- Containers: [Docker, good practice](https://docs.docker.com/build/building/best-practices/) · [Docker, secrets](https://docs.docker.com/build/building/secrets/) · [Docker, open ports](https://docs.docker.com/engine/network/port-publishing/) · [Kubernetes, liveness and readiness](https://kubernetes.io/docs/concepts/workloads/pods/probes/) · [Cloud Run, minimum instances](https://docs.cloud.google.com/run/docs/configuring/min-instances) · [Cloud Run, time limit](https://docs.cloud.google.com/run/docs/configuring/request-timeout)
- nginx and uvicorn: [proxy settings](https://nginx.org/en/docs/http/ngx_http_proxy_module.html) · [size limit](https://nginx.org/en/docs/http/ngx_http_core_module.html) · [uvicorn, settings](https://uvicorn.dev/settings/)
- Chrome: [asking before local network access](https://developer.chrome.com/blog/local-network-access)
- Apps: [Claude, custom connectors](https://support.claude.com/en/articles/11175166-get-started-with-custom-connectors-using-remote-mcp) · [Claude Code, MCP](https://code.claude.com/docs/en/mcp)
