# Chapter 8: Login and rights

**In this chapter:** the cinema's server is online, so everybody could reach it. Now it asks "Who are you?" and "What may you do?". Priya sees only her own bookings, and only somebody with the right to cancel can cancel.

> [!NOTE]
> **How to read this chapter**
> - **First read: 8.1 to 8.8.** The idea of the login, a working example, and the typical mistakes
> - **Later: 8.9 to 8.12.** Programs without a person, big companies
> - **Before an interview, also read 8.10.** The whole login step by step is a typical question
> - **Only for online servers.** A local server (stdio) has no login. It gets its keys from the settings
> - **You don't build the login page yourself.** A login service does that, such as Microsoft Entra, Auth0 or Keycloak

## 8.1 Login: the hotel key card

> [!IMPORTANT]
> **🎤 "How does login work in MCP?"**
>
> *"With OAuth 2.1. There are three roles. The app is the client. The authorization server is the login service: it checks who the user is and gives out a token. My MCP server is the resource server. It never sees the password. It only checks the token on every request, and then decides what this user may do."*

**Picture this.** You check in at a hotel:

| In the hotel | In MCP |
|---|---|
| The **reception** looks at your passport and gives you a card | The **login service** (authorization server) |
| The **key card**: valid until Friday, room 27 and the pool | The **token** |
| The **door** reads the card. It never sees your passport | Your **MCP server** (resource server) |
| **You**, or somebody who carries your bag | The **app** (client), which acts for the user |

**Two words that sound alike:**

| Word | Question | Example |
|---|---|---|
| **Authentication** | Who are you? | "This is Priya" |
| **Authorization** | What may you do? | "She may see her bookings, but not cancel" |

**What is in a token?** Often it's a signed text called a JWT. For Priya, the important part looks like this:

```json
{
  "sub": "priya",
  "iss": "https://login.my-cinema.com",
  "aud": "https://mcp.my-cinema.com/mcp",
  "scope": "bookings:read",
  "exp": 1798801200
}
```

| Field | Meaning | On the key card |
|---|---|---|
| `sub` | Who? | Your name |
| `iss` | Who made the token? | The hotel's logo |
| `aud` | For which server? | "Only for this hotel" |
| `scope` | What is allowed? | Room 27 and the pool |
| `exp` | Valid until when? | Friday, 11 o'clock |

A signature protects it all. If somebody changes one letter, the check fails.

## 8.2 A simple key, or a real login?

> [!IMPORTANT]
> **🎤 "Isn't an API key enough for an MCP server?"**
>
> *"Sometimes. If only my own programs use the server, one key per program can be fine. But a key usually doesn't say which person is asking, it often lives long, and it often opens everything. As soon as different people with different rights use it, I take a real login."*

| | API key | Login with OAuth |
|---|---|---|
| Like | A house key | A hotel key card |
| Says who the person is? | Usually not | Yes |
| Valid for | Until somebody changes it | Often about an hour |
| Rights | Often everything | Exactly what's needed |
| Effort | Small | Larger |
| Good for | Internal programs, tests | Real users, several customers |

**What do others do?** A study in 2026 looked at 7,973 remote servers. About 30% used OAuth, 29% used a key, and **41% used nothing at all**. So "no login" is common. That doesn't make it a good idea.

## 8.3 The cinema gets a login

> [!IMPORTANT]
> **🎤 "What does your server check in a token?"**
>
> *"Four things: is the signature real, does it come from my login service, was it made for my server, and is it still valid? Then I look at the scopes to see what is allowed. A library does the checks, but I have to configure them."*

**The heart of it is this check:**

```python
login = JWTVerifier(
    public_key=os.environ["LOGIN_PUBLIC_KEY"],
    issuer="https://login.my-cinema.com",
    audience="https://mcp.my-cinema.com/mcp",
    required_scopes=["bookings:read"],
)
mcp = FastMCP("Cinema", auth=login)
```

**The four lines in `JWTVerifier`:**

| Line | It checks |
|---|---|
| `public_key` | Is the signature real? The key is public, it can only check, not sign |
| `issuer` | Does the token come from **our** login service? |
| `audience` | Was it made for **this** server? |
| `required_scopes` | Does it allow at least `bookings:read`? |

It always checks the date too.

**Behind this door there are two tools:** `my_bookings` shows the user's own bookings. `cancel_booking` also needs the scope `bookings:cancel`.

<details><summary>Show the whole server</summary>

```python
import os

from fastmcp import FastMCP
from fastmcp.exceptions import ToolError
from fastmcp.server.auth import require_scopes
from fastmcp.server.auth.providers.jwt import JWTVerifier
from fastmcp.server.dependencies import get_access_token

BOOKINGS = {
    "B1": {"owner": "priya", "movie": "Dune", "seats": 2},
    "B2": {"owner": "tom", "movie": "Inside Out", "seats": 4},
}

login = JWTVerifier(
    public_key=os.environ["LOGIN_PUBLIC_KEY"],
    issuer="https://login.my-cinema.com",
    audience="https://mcp.my-cinema.com/mcp",
    required_scopes=["bookings:read"],
)
mcp = FastMCP("Cinema", auth=login)


def current_user() -> str:
    return get_access_token().claims["sub"]


@mcp.tool
def my_bookings() -> list[dict]:
    """Show the bookings of the person who is logged in."""
    user = current_user()
    return [{"id": i} | b for i, b in BOOKINGS.items() if b["owner"] == user]


@mcp.tool(auth=require_scopes("bookings:cancel"))
def cancel_booking(booking_id: str) -> str:
    """Cancel one booking of the person who is logged in."""
    booking = BOOKINGS.get(booking_id)
    if booking is None or booking["owner"] != current_user():
        raise ToolError(f"You have no booking {booking_id}.")
    del BOOKINGS[booking_id]
    return f"{booking_id} is cancelled"


if __name__ == "__main__":
    mcp.run(transport="http", host="127.0.0.1", port=8010)
```

</details>

**Does it work? I tried six tokens.** In real life, a login service makes them. For the test, a small script plays the login service:

1. It makes a **pair of keys**. The private key signs tokens, the public key only checks them
2. It starts the server and hands it the public key as `LOGIN_PUBLIC_KEY`
3. It makes six tokens and tries each one

<details><summary>Show the test script</summary>

```python
import asyncio
import os
import subprocess
import sys
import time

import httpx2
from fastmcp import Client
from fastmcp.server.auth.providers.jwt import RSAKeyPair

URL = "http://127.0.0.1:8010/mcp"
ISSUER = "https://login.my-cinema.com"
AUDIENCE = "https://mcp.my-cinema.com/mcp"
READ, CANCEL = "bookings:read", "bookings:cancel"

our_keys = RSAKeyPair.generate()
strange_keys = RSAKeyPair.generate()


def token(keys=our_keys, audience=AUDIENCE, scopes=(READ,), seconds=3600):
    return keys.create_token(
        subject="priya", issuer=ISSUER, audience=audience,
        scopes=list(scopes), expires_in_seconds=seconds,
    )


TOKENS = {
    "no token": None,
    "expired": token(seconds=-60),
    "for another server": token(audience="https://other.com/mcp"),
    "strange key": token(keys=strange_keys),
    "priya, read": token(),
    "priya, read and cancel": token(scopes=(READ, CANCEL)),
}


async def main():
    for name, value in TOKENS.items():
        headers = {"Authorization": f"Bearer {value}"} if value else {}
        if httpx2.post(URL, headers=headers).status_code == 401:
            print(f"{name}: refused, 401")
            continue
        async with Client(URL, auth=value) as client:
            print(f"{name}: {[t.name for t in await client.list_tools()]}")
            for booking_id in ("B2", "B1"):
                result = await client.call_tool(
                    "cancel_booking", {"booking_id": booking_id}, raise_on_error=False
                )
                print(f"  cancel {booking_id}: {result.content[0].text}")


server = subprocess.Popen(
    [sys.executable, "server.py"],
    env={**os.environ, "LOGIN_PUBLIC_KEY": our_keys.public_key},
)
try:
    time.sleep(4)  # wait until the server is ready
    asyncio.run(main())
finally:
    server.terminate()
```

</details>

```output
no token: refused, 401
expired: refused, 401
for another server: refused, 401
strange key: refused, 401
priya, read: ['my_bookings']
  cancel B2: Unknown tool: 'cancel_booking'
  cancel B1: Unknown tool: 'cancel_booking'
priya, read and cancel: ['my_bookings', 'cancel_booking']
  cancel B2: You have no booking B2.
  cancel B1: B1 is cancelled
```

*The server's own log lines are left out.*

**What happened?** The first four tokens don't even get through the door. The fifth shows Priya one tool, the sixth shows her both. The indented lines come in 8.4.

> [!CAUTION]
> **Keys that you make yourself are only for tests.** In real life, only the login service has the private key. Whoever has it can make a token for every user.

**`401` means "log in first (again)".** But where? This small server doesn't say. I tried it with a real client, and its login failed. So choose by who calls:

| Who calls your server? | What you need |
|---|---|
| Your own programs, which already have a token | `JWTVerifier` alone, as here |
| Apps like Claude, where a person logs in | The same check, put inside `RemoteAuthProvider`. It also tells the app where the login page is (8.10). For GitHub, Google or Microsoft: `OAuthProxy` |

> [!TIP]
> **At work** you usually don't put one key into the settings (which login class fits is in 8.10). You give the address of the login service's keys, with `jwks_uri="https://..."`. Then the service can change its keys, and your server notices.

## 8.4 Rights inside the server

> [!IMPORTANT]
> **🎤 "How do you make sure that a user sees only their own data?"**
>
> *"The server takes the user from the checked token, never from a tool input. Each query filters by this user. A tool that somebody isn't allowed to use is hidden from the list, and it's also refused if somebody calls it by name. The model decides nothing about rights."*

**There are three locks, one after the other:**

| Lock | Question | In the code |
|---|---|---|
| 1. The door | Is the token valid? | `auth=login` |
| 2. The tool | May this person use this tool? | `auth=require_scopes("bookings:cancel")` |
| 3. The data | Does **this booking** belong to them? | `booking["owner"] != current_user()` |

**Lock 2: Priya only has `bookings:read`,** but calls the hidden tool by its name. In the output of 8.3, she gets `Unknown tool: 'cancel_booking'`. So it's hidden **and** locked. Hiding alone wouldn't be enough.

**Lock 3: now she may cancel,** but tries it with Tom's booking `B2`, and then with her own `B1`:

```output
You have no booking B2.
B1 is cancelled
```

**Look at the first text.** It doesn't say "B2 belongs to Tom". That would already give something away.

> [!CAUTION]
> **The most common mistake:**
>
> ```python
> @mcp.tool
> def my_bookings(user_id: str) -> list[dict]:      # wrong
> ```
>
> Here the **model** fills in who is asking. Somebody writes "I'm Tom", and gets Tom's bookings. The user must come from the token.

## 8.5 A read-only switch

> [!IMPORTANT]
> **🎤 "How do you start safely with a new MCP server in a company?"**
>
> *"Read-only first. One setting decides whether the tools that change something are offered at all. If the switch is on, the model can't even call them. After a few weeks, when we have seen the logs, we open single writing tools for single groups."*

```python
import os

from fastmcp import FastMCP

mcp = FastMCP("Cinema")
READ_ONLY = os.environ.get("READ_ONLY", "yes") != "no"


@mcp.tool
def find_showtimes(movie_title: str) -> str:
    """Find tonight's showtimes for one movie."""
    return "7:00 PM"


@mcp.tool(tags={"write"})
def book_seats(movie_title: str, time: str, seats: int) -> str:
    """Book seats for one show tonight."""
    return "Booked"


if READ_ONLY:
    mcp.disable(tags={"write"})
```

The list of tools with the switch on, and then off:

```output
['find_showtimes']
['find_showtimes', 'book_seats']
```

**Notice the default: "yes".** If somebody forgets the setting, the server is careful, not open.

A second lock is even better: give this server a database user that can only read.

## 8.6 Is this card for me? And never pass it on

> [!IMPORTANT]
> **🎤 "What is token passthrough, and why is it forbidden?"**
>
> *"My server gets a user's token and simply forwards it to another API. That's forbidden in MCP. The token was made for my server, not for the other one. If everybody accepts everybody's tokens, one stolen token opens all doors, and nobody can see in the logs who really asked."*

**Picture this.** You give your hotel card to a taxi driver, so that they can "quickly get something" from the hotel next door. A good hotel next door says: "This isn't our card."

**Rule 1: check the audience (`aud`).** Your server accepts only tokens that were made for it. In 8.3, that's the line `audience=...`.

**Rule 2: get your own token for the next service.**

| Situation | What your server uses |
|---|---|
| The API behind it belongs to you, and rights don't depend on the user | Its own key for this API |
| The API must know which user it is | It exchanges the token at the login service for a **new** one, made for the API ("on behalf of", token exchange) |
| The user has an account at another company | The user logs in there once more, and your server keeps that token safe |

## 8.7 Where do keys live?

> [!IMPORTANT]
> **🎤 "Where do you store the secrets of an MCP server?"**
>
> *"In environment variables or, better, in a secret store. Never in the code, never in a tool's description, input or result, and never in a log. The model must not see a key, because everything it sees can come out again."*

| Place | OK? | Why |
|---|---|---|
| Secret store of the cloud | Yes, best | Rights, history, easy to change |
| Environment variable | Yes | Fine for small servers and local ones |
| In the code or in Git | **No** | Git never forgets |
| In a prompt or a tool input | **No** | The model sees it |
| In an error text or log | **No** | Many people can read logs |

**A local server gets its key in the app's settings:**

```json
"env": {
  "REVIEWS_KEY": "..."
}
```

This file is readable on your computer. So use a key with few rights there, and don't share the file.

**A key got out?** Change it immediately at the service that made it. Deleting the message isn't enough.

## 8.8 As few rights as possible

> [!IMPORTANT]
> **🎤 "How do you choose the scopes?"**
>
> *"Small and by task: read bookings, make bookings, cancel bookings. The user starts with reading. When a tool needs more, the server says which scope is missing, and the app asks the user for exactly that. I avoid one big scope like `admin` or `*`."*

**Picture this.** The hotel's cleaning staff get a card for the rooms, not for the safe. When somebody really has to open the safe, they get that right for one day.

| Good | Bad |
|---|---|
| `bookings:read`, `bookings:write`, `bookings:cancel` | `full_access` |
| Ask for more when it's needed ("step-up") | Ask for everything at the first login |
| Rights for a short time | A key that is valid forever |

**How asking for more works:** the server answers `403` with `insufficient_scope` and the name of the missing scope. The app asks the user, gets a new token, and tries again. That's the rule in the specification. FastMCP does it differently: with `auth=` on a tool (8.3), the tool is hidden, and no app is asked for more rights. If you check with its `AuthMiddleware` instead, the error names the missing scope.

> [!TIP]
> **First read done.** You can explain the hotel key card, check tokens, protect data by user, and name the forbidden shortcut. Go on to Chapter 9: what attackers try.

## 8.9 How a new app introduces itself

*Later reading.*

> [!IMPORTANT]
> **🎤 "How does an MCP client register with a login service?"**
>
> *"There are three ways. Either somebody entered the app there in advance. Or with a Client ID Metadata Document: the app's ID is a web address, and the authorization server reads the app's details there. That's the recommended way for apps that nobody knows yet. The old way, Dynamic Client Registration, is deprecated."*

**The problem:** a login service wants to know which app is asking. But any app may use an MCP server, also one that appears tomorrow.

| Way | How | When |
|---|---|---|
| **Pre-registration** | Somebody enters the app by hand | Both sides know each other |
| **Client ID Metadata Document** | The app's ID is an `https` address with its details | New, unknown apps. **Recommended** |
| **Dynamic Client Registration** | The app registers itself | Old. Only for login services that don't know the second way |

## 8.10 The whole login, step by step

*Later reading, but read it before an interview.*

> [!IMPORTANT]
> **🎤 "Walk me through the OAuth flow in MCP."**
>
> *"The app calls the server without a token and gets a 401 with an address. There it reads which login service is responsible. It introduces itself there with its client ID and opens the browser. The user logs in and agrees. The app gets a short code and exchanges it for a token, protected by PKCE. Then it repeats the call with the token."*

| Step | What happens |
|---|---|
| 1 | App → server: a call without a token |
| 2 | Server → app: `401`, and "read here how to log in" |
| 3 | App reads the server's info page: which login service, which scopes? |
| 4 | App reads the login service's info page: which addresses? |
| 5 | App introduces itself with its **client ID** (8.9) and opens the browser. The user logs in and says "Allow" |
| 6 | The browser brings back a **code** that is valid only for a short time |
| 7 | App → login service: the code. It gets the **token**, and often a **refresh token** |
| 8 | App → server: the first call again, now with the token |

**Step 2 looks like this in FastMCP** with `RemoteAuthProvider`:

```output
HTTP/1.1 401 Unauthorized
www-authenticate: Bearer scope="bookings:read", resource_metadata="https://mcp.my-cinema.com/.well-known/oauth-protected-resource/mcp"
```

**And the page from step 3:**

```output
{
  "resource": "https://mcp.my-cinema.com/mcp",
  "authorization_servers": ["https://login.my-cinema.com"],
  "scopes_supported": ["bookings:read"],
  "bearer_methods_supported": ["header"]
}
```

**And when the token expires?** It is valid only for a short time, for example an hour. After that, your server answers `401`. If the app has a **refresh token**, it gets a new token at the login service, and the user notices nothing. If not, the user logs in again.

At the hotel: your card stops working on Friday. With your booking confirmation, the reception gives you a new one, without looking at your passport again. **The refresh token goes only to the login service,** never to your MCP server. One exception: with `OAuthProxy` (below), your server also plays the login service, so it sees refresh tokens too.

**Three protections with difficult names:**

| Name | Against what? | In simple words |
|---|---|---|
| **PKCE** | Somebody steals the code in step 6 | The app has a second half of the secret. The code alone is worthless |
| **`resource`** | A token that works everywhere | The app says for which server the token is |
| **`iss` check** | The answer comes from a false login service | The app checks who answered |

You build none of this yourself. But you should be able to say what it's for.

**Which login class in FastMCP?** It depends on your login service:

| Your situation | Class |
|---|---|
| Your programs already have a signed token (JWT), and nobody has to log in | `JWTVerifier` alone, as in 8.3 |
| Your login service lets **new apps in by itself**, in the second or third way from 8.9 | `RemoteAuthProvider` |
| It doesn't, as with GitHub, Google and Microsoft. You enter **your server** there once, and your server lets the AI apps in | `OAuthProxy`, or a ready one such as `GitHubProvider` |
| Several kinds of login at once, for example people and programs | `MultiAuth` |
| You want to build a whole login service yourself | `OAuthProvider`. The docs advise against it |
| You only want to learn or test | `StaticTokenVerifier`, a fixed list of tokens |

**A real login service: GitHub.** You register your server on GitHub once and get an ID and a secret. Then this is all:

```python
import os

from fastmcp import FastMCP
from fastmcp.server.auth.providers.github import GitHubProvider

login = GitHubProvider(
    client_id=os.environ["GITHUB_CLIENT_ID"],
    client_secret=os.environ["GITHUB_CLIENT_SECRET"],
    base_url="http://localhost:8000",
)
mcp = FastMCP("Cinema", auth=login)
```

*This comes from the FastMCP docs. I started it with invented values, and it refused a call without a token with `401`. I didn't try a real login with GitHub.*

## 8.11 No person there

*Later reading.*

> [!IMPORTANT]
> **🎤 "How does a nightly job log in to an MCP server?"**
>
> *"With its own identity, not with the account of an employee. OAuth has the client credentials flow for that: the program proves itself to the login service and gets a token with few rights. In MCP that's an official extension."*

No browser opens, because nobody would be there to click. The program proves who it is in one of two ways:

- **With a signed text** (recommended). Its private key never leaves the program
- **With an ID and a secret.** Easier, but the secret has to be kept safe

**Why not simply use Priya's token?** She leaves the company, and the job stops. And all logs say that Priya works every night at 3 o'clock.

## 8.12 Login for a whole company

*Later reading.*

With 40 servers and 2,000 employees, nobody wants to say "Allow" 40 times. MCP has an extension for that: **Enterprise-Managed Authorization**.

- The employee logs in once, with the company account
- The company decides centrally who may use which server
- When somebody leaves, one click closes all doors

All three must support it: the app, the login service and the server.

## 8.13 Interview corner

**What interviewers listen for:** who gives out the token, who checks it, and that the user never comes from a tool input.

### 🟢 Basic

<details class="qa"><summary>1. What is the difference between authentication and authorization?</summary>

- Who are you, and what may you do?
- *Stronger answer:* in MCP, the login service does the first, and my server does the second, on every call

</details>

<details class="qa"><summary>2. Does a stdio server need OAuth?</summary>

- No. It runs locally for one user and gets its keys from environment variables
- *Stronger answer:* the key should still have few rights, because the server could be attacked

</details>

### 🟡 Intermediate

<details class="qa"><summary>3. What does `aud` in a token protect against?</summary>

- Against a token that was made for another service. My server must refuse it
- *Stronger answer:* without this check, any service that gets a user's token could use it at my server

</details>

<details class="qa"><summary>4. Why isn't it enough to hide a tool from the list?</summary>

- Somebody can call it by its name anyway
- *Stronger answer:* check at three places: the token, the tool, and the single record

</details>

<details class="qa"><summary>5. The token expires in the middle of the work. What happens?</summary>

- The server answers `401`. The app gets a new token with its refresh token and repeats the call
- *Stronger answer:* so tokens can stay short-lived. A stolen one is soon worthless. My server only checks the date. It sees the refresh token only if it plays the login service itself, as with `OAuthProxy`

</details>

### 🔴 Senior

<details class="qa"><summary>6. Your MCP server must call another API in the user's name. How?</summary>

- Never forward the token. Exchange it at the login service for a new one, made for this API and with few rights
- *Stronger answer:* the logs of both systems then show the user and my server. If exchange isn't possible, the user connects the other account once, and I store that token encrypted

</details>

<details class="qa"><summary>7. A customer says: "Our MCP server has no login, but nobody knows the address." What do you answer?</summary>

- A secret address isn't protection. Addresses appear in logs, settings and messages
- *Stronger answer:* I suggest a quick step now (reachable only from the company network, read-only, one key per program), and a plan for the real login

</details>

## Recap

- **Hotel key card:** the login service gives out the token, your server only checks it
- **Check four things:** signature, issuer, audience, date. Then the scopes
- **Three locks:** the token, the tool, the single record
- **The user comes from the token,** never from a tool input
- **Never forward a token.** Get your own for the next service
- **Keys** belong in a secret store, never where the model or a log can see them
- **Start read-only,** and ask for more rights only when they're needed

## Practice

1. Explain the hotel key card aloud in one minute, with the three roles and the token
2. Look at `my_bookings`. What would you change so that a manager sees everything? Which scope would you invent?
3. Find the mistake: `def refund(user_id: str, amount: float)`
4. A tool returns the text "Error: key sk-123 is invalid". Name two mistakes
5. Draw the eight steps of the login on paper, without looking

## How this chapter was checked

- **Run on 2026-12-29** with FastMCP 4.2.12: the server and the test script from 8.3, copied out of this chapter, the read-only switch, the failed login of a real client in 8.3, `AuthMiddleware` with a missing scope in 8.8, and the `401` answer with its info page. The outputs are real. Those in 8.10 are shortened
- **No real login service was used.** I made the tokens with a test key. Steps 3 to 7 and the refresh token in 8.10 come from the specification, and the table of login classes comes from the FastMCP docs
- **The study in 8.2:** [arXiv 2605.22333](https://arxiv.org/abs/2605.22333), 7,973 remote servers
- The hotel, the stories, the 🎤 answers and the interview questions are *added by Claude*

## Sources and further reading

- MCP specification: [Authorization](https://modelcontextprotocol.io/specification/2026-07-28/basic/authorization), [Client registration](https://modelcontextprotocol.io/specification/2026-07-28/basic/authorization/client-registration) and [Security considerations](https://modelcontextprotocol.io/specification/2026-07-28/basic/authorization/security-considerations)
- MCP docs: [Security best practices](https://modelcontextprotocol.io/docs/2026-07-28/tutorials/security/security_best_practices) (token passthrough, scopes), [OAuth client credentials](https://modelcontextprotocol.io/extensions/auth/oauth-client-credentials) and [Enterprise-managed authorization](https://modelcontextprotocol.io/extensions/auth/enterprise-managed-authorization)
- FastMCP docs: [Authentication](https://gofastmcp.com/docs/servers/auth/authentication) (which class fits), [GitHub login](https://gofastmcp.com/docs/integrations/github), [Token verification](https://gofastmcp.com/docs/servers/auth/token-verification) and [Authorization](https://gofastmcp.com/docs/servers/authorization)
