# Chapter 8: Who is asking, and what may they do?

*You learn how a user logs in to an MCP server, how your server checks the proof of the login, how you limit what each person can do, and what to do when no person is there.*

> [!NOTE]
> **How to read this chapter**
> - You need [5.4](05-besides-tools.md) (a tool asks the user, also with a link), [6.5](06-real-server.md) (`user_id()`) and [7.2](07-online.md) (the server as a web app)
> - If you have little time, read 8.1, 8.2, 8.4 and 8.5. These four come up most often in interviews about MCP and security
> - 8.3 is for the day when you connect a real login server. 8.6 is for you if you sell to companies. You can skip 8.9 at first
> - It's long. Good places for a break are after 8.2, 8.4 and 8.7
> - The standard behind all this is **OAuth**. You don't have to know it. We build it up from zero
> - The people in this chapter: **Anna and Ben are customers** of our shop. They ask about their own orders. **Mia and Tom are employees**. They appear when the data belongs to the company

## 8.1 When do I need a login?

> [!IMPORTANT]
> **🎤 "Does an MCP server need authentication?"**
>
> - A local server over stdio usually doesn't have its own login. It runs with the rights of the user who starts it, and it takes its keys from the environment.
> - A server on the network needs one as soon as the data isn't public. For that, MCP uses OAuth.
> - And I separate two questions: authentication says who you are, and authorization says what you may do. A valid login alone doesn't mean that this user may see this order.

**The problem.** Our order server is online. The tool `order_status` gives the status of *each* order to *everybody* who knows the address. Now we want to change that. But what exactly has to be checked? **Two things: who is this person, and what may this person do?**

**An everyday example.** You go to the theatre. At the entrance they look at your ticket. That is the first check: you belong here today. Inside there is a door with the sign "Stage". Your ticket is real, but you still don't get through this door. For that you need to be on the list of the actors. That is the second check. And the first one can't replace it.

**Now the technical part.** The two checks have names that sound almost the same:

1. **Authentication:** who are you?
2. **Authorization:** what may you do?

**1. Authentication** is the login. At the end, the server knows: this is Anna.

- For a server on the network, MCP describes one way for it, and it is built on the standard **OAuth**.
- The login itself usually doesn't happen in your server. A special **login server** does it, for example Microsoft Entra, Okta, Auth0 or Keycloak. In the texts about OAuth it is called the **authorization server**.
- Most companies already have one. It is the page where you also sign in to your mail.
- (Strictly speaking, OAuth is about *access*: what may this app do for you? The part about *who you are* is an addition to it with the name **OpenID Connect**. Most login servers do both, and in this chapter I simply say "login".)
- MCP builds on the version **OAuth 2.1**. It is a cleaned-up OAuth 2.0: the unsafe old ways are gone, and the protection PKCE (8.2) belongs to it. In an interview, name this version.

**2. Authorization** is the decision about each action. Anna may see her own orders. She may not see those of Ben. She may not pay back 5,000 euros. No login server can decide that alone, because it doesn't know which order belongs to whom. Your code must do it.

Why is this so important? Because the first check is the one that people build, and the second is the one that they forget. Then every customer who has logged in sees every order.

### When do I need which?

You need the check of rights wherever not everybody may do everything. Whether you need a login depends on where the server runs and whose data it shows:

| Your server | Login |
|---|---|
| Local, over stdio | Usually none. The specification says: take the keys from the environment |
| Online, only public data | You can leave it out. But limit how often somebody may call |
| Online, data of a company or of a person | Yes, always |

For local servers there is a trap in FastMCP: over stdio, the checks for rights that you will see in 8.5 are **skipped**. The documentation says so. The reason is simple: there is no login, so there is nothing to check. So don't believe that a tool is protected locally because there is a check in the code.

### Can't I just use an API key?

You can. In the simplest form, *one* long secret goes to everybody who may use the server, and the client sends it in a header. For a small server inside a team this may be enough. But look at what is missing:

- **Everybody looks the same.** Your server knows "somebody with the key", but not who. So it can't show "my orders", and the log doesn't name a person
- **It is hard to take back.** If one person leaves, all others need a new key
- **It usually lives long.** If it stands in a config file that somebody uploads by mistake, a stranger can use it for months

"Then I give each person their own key!" That solves the first two points. But now you must create, store and block all these keys yourself, and the user copies a secret into a config file. That is the work of a login server, only worse.

With OAuth, each user has their own proof, it ends after a short time, and it carries only certain rights.

**How the example fits.** The ticket at the entrance is the authentication. The list at the stage door is the authorization. An API key would be one single ticket that the whole town uses together.

**The limit.** A login doesn't protect you against the *model*. If Anna is logged in and the model misunderstands her, it acts with Anna's rights. That is why small rights, limits and questions to the user are still needed ([5.4](05-besides-tools.md), 8.5).

## 8.2 What happens when a user logs in?

> [!IMPORTANT]
> **🎤 "Explain the authorization flow in MCP."**
>
> - The client calls the server without a token and gets a 401.
> - The 401 tells it where to find a small document, the Protected Resource Metadata, and this document names the login server.
> - The client opens the browser there. The user signs in and agrees.
> - The browser comes back to the client with a short code.
> - The client exchanges the code for an access token, and it proves with PKCE that it started the login itself.
> - From then on it sends the token with each request. The MCP server never sees the password.

**The problem.** Anna uses your server in Claude Code. Your server must know that it is Anna. The simplest idea: the app asks for her password and sends it to your server. But then the app and your server both know the password of her account. If one of them is bad, everything is lost.

**An everyday example.** At a swimming pool, you go to the cash desk yourself and show your membership card. You get a wristband: valid today, only for the pool, not for the sauna. From then on you show only the wristband. The lifeguard doesn't want to see your card, and couldn't do anything with it.

**Now the technical part.** The wristband is called an **access token**. It is a long text that the client sends with each request. Four parties take part:

| Party | In our example | In the standard |
|---|---|---|
| The user | Anna, with her browser | Resource owner |
| The app | Claude Code | Client |
| The login server | `login.shop.example` | Authorization server |
| Your MCP server | `mcp.shop.example` | Resource server |

I built this with a real login server, Keycloak, and wrote down each step. In the outputs I replaced my local addresses with these names and shortened them.

```mermaid
%%{init: {"sequence": {"diagramMarginX": 4, "actorMargin": 8, "width": 58, "messageFontSize": 16, "actorFontSize": 16, "noteFontSize": 15, "mirrorActors": false}}}%%
sequenceDiagram
    participant L as Login<br/>server
    participant B as Browser
    participant A as App
    participant M as MCP<br/>server
    A->>M: 1 call
    M-->>A: 2 no: 401
    A->>M: 3 where?
    M-->>A: 3 there
    A->>B: 4 link
    B->>L: 4 sign in
    L-->>B: 5 code
    B-->>A: 5 code
    A->>L: 6 code
    L-->>A: 6 token
    A->>M: 7 token
```

*The seven steps. Only steps 1, 2, 3 and 7 touch your MCP server. And look at the browser: the code passes through it, but the token doesn't.*

### Steps 1 to 3: where do I log in?

Your server tells the app where. At first, the client doesn't know anything. It simply calls, and your server refuses:

```output
HTTP/1.1 401 Unauthorized
www-authenticate: Bearer
  scope="orders:read",
  resource_metadata=
   "https://mcp.shop.example/
    .well-known/
    oauth-protected-resource/mcp"
```

**401** means: "I don't know who you are." The header says two more things. `scope` names the right that is needed. We come to that in 8.5. `resource_metadata` is the address of a small document. The client opens it, and no login is needed for that:

```json
{
  "resource":
    "https://mcp.shop.example/mcp",
  "authorization_servers": [
    "https://login.shop.example"
  ],
  "scopes_supported": ["orders:read"]
}
```

This document has an official name: **Protected Resource Metadata**. So your server says: "I am `mcp.shop.example/mcp`, and for the login, please go to `login.shop.example`." The login server has a document like this, too, the *Authorization Server Metadata*. The client opens it next. From it, it learns the addresses for signing in and for getting a token.

This is clever, because the user has entered only *one* address, that of the MCP server. The client finds everything else by itself.

### Step 4: the browser

The client opens the browser with a long link to the login server. These are the important parts:

```output
client_id      = my-app
redirect_uri   = http://localhost:9777/
                 callback
scope          = orders:read
resource       = https://mcp.shop
                 .example/mcp
state          = YW3iGBIXNDE
code_challenge = (a fingerprint)
```

- **`client_id`**: which app is asking? How the login server knows it is in 8.3
- **`redirect_uri`**: where should the browser go afterwards? Here the app listens on the user's own computer for a moment
- **`resource`**: for which MCP server is the token? (The official name is *Resource Indicator*.) This will be important in 8.4
- **`state`** and **`code_challenge`**: two protections, in a moment

Now Anna sees the login page of the shop, types her password *there*, and perhaps confirms on her phone. Then comes a page that asks whether she agrees: "Grant access to my-app: orders:read".

### Steps 5 and 6: first a code, then the token

After "Yes", the login server sends the browser back to the app. In the address stands a **code**:

```output
http://localhost:9777/callback
  ?state=YW3iGBIXNDE
  &iss=https://login.shop.example
  &code=19e1492b-…
```

Why not the token at once? Because this address goes through the browser. It can stand in the history, or another program on the computer can read it. So here comes only a code. It works once and for a short time. The app then sends it *directly* to the login server and gets the real thing:

```output
access_token   eyJhbGciOiJSUzI1NiIs…
expires_in     120
refresh_token  eyJhbGciOiJIUzUxMiIs…
scope          orders:read
```

In my test the token lived for 120 seconds, because I had set it so.

- Each login server has its own normal value. With Microsoft Entra it is 60 to 90 minutes.
- When it is over, the app usually doesn't bother Anna. It sends the **refresh token** to the login server and gets a new pair.
- Your MCP server never sees the refresh token.
- (Not every login server gives one. Then Anna must log in again.)

### What if somebody steals the code?

Then the code alone is worth nothing. This protection is called **PKCE** (people say "pixy"), and interviewers like this question. Think of a cloakroom where you choose a secret word when you hand in your coat. Whoever finds your ticket on the floor still doesn't know the word:

1. Before the login, the app makes up a long random text and keeps it. That is the secret word, the *verifier*
2. It sends only a fingerprint (a hash) of it to the login server. That is the `code_challenge` in the link. Nobody can calculate the text from the fingerprint
3. When it exchanges the code, it shows the text itself. The login server calculates the fingerprint and compares

A thief has the code, but not the text. I tried it, with a stolen code and an invented text:

```output
400 invalid_grant
PKCE verification failed: Code mismatch
```

In MCP, PKCE is a must for the client. And if the login server doesn't say that it supports it, the client must stop.

### And what do `state` and `iss` protect?

`state` protects you from a login that somebody else started, and `iss` from an answer of the wrong login server. PKCE protects *your* code from a thief. **`state`** protects you from a *foreign* code. The attack goes like this:

1. Ben starts a login in the app, but stops before the last step. Now he has a fresh code for *his own* account
2. He sends Anna a link: the return address of the app, with *his* code in it. She clicks
3. Without protection, Anna's app takes the code and is now logged in as *Ben*, and Anna doesn't notice. What she saves from now on, for example a delivery address, lands in Ben's account

With `state` this fails. The app has sent a random value along at the beginning, and it accepts only an answer with exactly this value. Anna's app never started this login, so the value doesn't fit. (PKCE helps here, too: her app has no secret word that fits Ben's code. `state` is the second lock.)

**`iss`** says *which login server* has answered.

- An app often knows several, one for each MCP server, and one of them could be bad. If a code from the good one were sent to the bad one, it would be stolen.
- So the app remembers where it started the login and compares, before it uses the code.
- This check is new in the version from July 2026.
- It works only if the login server sends `iss`. The specification says that it *should*, not that it must.

For the login to your own MCP server, you build neither of them. They are the work of the client. Only when your server is itself the client of another service (8.7), `state` and PKCE are your job, too.

### Step 7: the call

```output
POST /mcp
Authorization: Bearer eyJhbGciOiJS…
```

"Bearer" means: whoever *carries* this token gets in. Like the wristband, nobody asks whether it is really yours. That is why it must travel only over HTTPS, must never stand in a web address, and should be valid only for a short time.

**How the example fits.** The cash desk is the login server, the membership card is the password, and the wristband is the access token. The lifeguard is your MCP server. The card stays with you all the time.

**The limit.** You don't write this flow yourself. The client brings its part, the login server brings its part. Your part is small: the 401, the document, and the check of the token. That is 8.4.

## 8.3 How does an app become known to the login server?

> [!IMPORTANT]
> **🎤 "How does an MCP client register with the authorization server?"**
>
> There are three ways.
>
> - If the app is known in advance, an admin registers it by hand and gives it an ID.
> - If it isn't, the app uses the address of a document as its ID, and the login server reads there who the app is. That is the Client ID Metadata Document, or CIMD, and it's the recommended way for unknown apps.
> - The old way is Dynamic Client Registration, DCR, where each app registers itself. It has been deprecated since July 2026, but you still meet it.
> - So I first look at what my login server can do.

**The problem.** In step 4, the app sent `client_id = my-app`. Where does this ID come from?

- In normal web projects, the developer goes to the login server once and registers the app.
- But MCP is different: *any* app should be able to use *any* server. The people who build Claude Code have never heard of your shop. So they can't have registered with your login server.

**The newest way needs no registration: the app's ID is a web address where it describes itself.** Two other ways exist beside it.

**An everyday example.** A visitor comes to the reception of a company. How do they know who it is?

- First possibility: a colleague has put the visitor on the list.
- Second: the visitor hands over a business card with a web address, and the reception looks at the page of this firm.
- Third: the visitor fills in a form at the desk, and the reception prints a new badge each time.

After a year the drawer is full of badges, and nobody knows whom they belong to.

**Now the technical part.** These are the three ways:

| | How | When |
|---|---|---|
| 1. By hand | An admin registers the app | You know the app |
| 2. Metadata document | The ID is a web address | You don't know the app |
| 3. Automatic registration | Each app registers itself | Only if nothing else works |

The specification asks clients to try them in this order.

**1. By hand (pre-registration).** An admin opens the page of the login server and creates an entry: name, allowed `redirect_uri`, allowed rights. The result is an ID.

- Sometimes there is a secret, too, a password for the *app*. It makes sense only if the app can keep it, for example on a web server. A program on your laptop can't really hide anything.
- The user or the admin enters both in the app.

In Claude Code it looks like this:

```bash
claude mcp add \
  --transport http \
  --client-id my-app \
  --callback-port 8080 \
  shop https://mcp.shop.example/mcp
```

This entry has no secret. If your login server insists on one, add `--client-secret`. Claude Code then asks for it, so it doesn't stand in the command. And the port is fixed here, because the login server knows only `http://localhost:8080/callback`.

**2. The metadata document** (in full: *Client ID Metadata Document*, **CIMD**). The app puts a small file on its own website. The *address* of the file is its ID:

```json
{
  "client_id":
   "https://app.example/client.json",
  "client_name": "Example App",
  "redirect_uris": [
   "http://localhost:3000/callback"
  ],
  "token_endpoint_auth_method": "none"
}
```

(The last line means: this app has no secret.)

The login server opens the address and checks two things: is the `client_id` in the file exactly this address? And does the `redirect_uri` from the request stand in the list? Nobody else can put a file on `app.example`. So the login server knows which website the app belongs to. Whether it wants to *trust* this website is another question. It can keep a list of allowed ones.

One weakness remains, and the specification names it: with `localhost`, any program on the computer can pretend to be the app. So the login page should show clearly where the browser goes next.

**3. Automatic registration** (*Dynamic Client Registration*, **DCR**). The app sends "Hello, I am Claude Code" to the login server and gets a new ID. That sounds easy. But the name can be invented, and each new connection can make one more entry. The Claude documentation warns servers with many users about exactly that. In the version from July 2026, DCR is **deprecated**: it still works, but new projects should use way 2.

You will see DCR for a long time, because older articles describe it, and because the specification keeps it for login servers that can't do way 2 yet. It is often limited. My Keycloak answered to a registration from outside:

```output
403 insufficient_scope
Policy 'Trusted Hosts' rejected request
```

### Which way can my login server do?

It says so itself. Look into the document of the *login server* (the second one in step 3). Two entries tell you:

- `"client_id_metadata_document_supported": true`: it can do way 2. (Claude also wants to see `"none"` in the list `token_endpoint_auth_methods_supported`. Otherwise it falls back to way 3.)
- `"registration_endpoint": "…"`: it can do way 3
- Neither: only by hand

### And if my login server can only do it by hand?

Then each app needs an entry. For three apps in a company, that is all right. If any app should be able to connect, FastMCP has a helper, the **OAuth proxy**. For the apps it looks like a modern login server. Behind it, it always uses the *one* entry that you made by hand.

This is practical, but it makes your server a part of the login, and there is a known attack on such helpers. Chapter 9 shows it. If you can do without the proxy, do without it.

(Does your company use Microsoft Entra? Then look at the box at the end of the chapter, after 8.10.)

**How the example fits.** The list at the reception is the entry by hand. The business card with a web address is the metadata document. The form at the desk is the automatic registration.

**The limit.** All three ways say which *app* is asking. They don't say that the app is good. The user still has to look at the page and ask themselves: did I start this?

## 8.4 How does my server check a token?

> [!IMPORTANT]
> **🎤 "How does your MCP server validate a token?"**
>
> At each request, I check four things: the signature with the public key of the login server, the issuer, the audience and the expiry time.
>
> - The audience is the one that people forget. It says for which server the token was made. Without that check, a token for another service would also open mine.
> - If the token is missing or bad, I answer 401. If a right is missing, the answer should be 403.
> - And because I check the token locally, a blocked user can still get in until it expires. So tokens must be short-lived.

**The problem.** A request comes with a long text in the header. Anybody can send a long text. How does your server know that it is real, without asking the login server each time? **It checks the signature of the token, and then three entries: who made it, for whom, and until when it is valid.**

**An everyday example.** In the train, the conductor looks at your ticket. They check four things. Is it printed on the real paper with the watermark? Does it come from this railway company? Is it for this train? Is it for today? They don't call the ticket office. The ticket itself tells them everything.

**Now the technical part.** Many login servers use a token with the form **JWT** (people say "jot"). Others give out only a random text; we come to that at the end. A JWT has three parts with dots between them: a head, the content, and a signature. The content can be read by *everybody*. Here is the one from my test:

```output
iss    https://login.shop.example
aud    https://mcp.shop.example/mcp
sub    b530a747-5192-42f3-a4b8-…
azp    my-app
scope  orders:read
exp    1798746375
```

These entries are the **claims**. `sub` is the user. It is usually not a name, but an ID that stays the same. `azp` is the app. And these are the four checks:

1. **Is it real?** The *signature* must be right
2. **From whom is it?** `iss`, the *issuer*, must be your login server
3. **Is it for me?** `aud`, the *audience*, must be your server
4. **Is it still valid?** `exp` is the time at which it ends, in seconds since 1970

**How does a signature work?** The login server has two keys that belong together.

- With the **private** one it signs. Nobody else has it.
- The **public** one is for everybody, and with it you can only *check*, not sign.
- If somebody changes one letter in the content, the signature doesn't fit any more, and without the private key they can't make a new one.
- So your server only needs the public key, and it gets that from an address of the login server.

It doesn't fetch the key at each request. FastMCP keeps it for an hour. In the head of the token stands a `kid`, the name of the key. When the login server gets new keys, a token comes with an unknown name, and FastMCP fetches the list again (at most every 30 seconds).

**What happens if you leave out one of the four?** Each time, somebody gets in who shouldn't:

| Without … | Who gets in? |
|---|---|
| the signature | Everybody. They write a token themselves: "I am Anna" |
| the issuer | People from a foreign company, if the provider signs for many companies |
| the audience | People with a real token for *another* service of your company |
| the expiry | Everybody who once finds an old token, for example in a log, for ever |

The second line needs a word. A big provider can sign for *all* its customers with the same keys. Microsoft has such a common list. If your server uses it, the signature is right for the employees of every company. Only `iss` tells you that this person comes from *yours*.

**Does `aud` come from the `resource` in step 4?** That is the idea. But not every login server does it. My Keycloak ignored `resource`, and I had to enter the address there by hand. (Keycloak 26.8 can do it only as an experiment that you must switch on.) So look into a real token once and see what stands in `aud`.

### The code

You don't write these checks yourself. You only say what is expected. This is the file `guard.py`:

```python
import os
from fastmcp import FastMCP
from fastmcp.server.auth import (
    RemoteAuthProvider)
from fastmcp.server.auth.providers \
    import jwt

ME = os.environ["MCP_URL"]
LOGIN = os.environ["LOGIN_URL"]

check = jwt.JWTVerifier(
    jwks_uri=os.environ["LOGIN_KEYS"],
    issuer=LOGIN,
    audience=f"{ME}/mcp",
    required_scopes=["orders:read"],
)
auth = RemoteAuthProvider(
    token_verifier=check,
    authorization_servers=[LOGIN],
    base_url=ME,
)
mcp = FastMCP("shop", auth=auth)
```

- **`JWTVerifier`** does the four checks. `jwks_uri` is the address with the public keys. You find it in the document of the login server, under this name
- **`LOGIN_URL`** must be exactly the `issuer` from this document, letter by letter
- **`algorithm`** isn't in the code. This is the method of signing. FastMCP expects `RS256`, the most common one. The document of the login server doesn't always name yours, but the head of a real token does (`alg`). If something else stands there, set it
- **`required_scopes`** are the rights that *every* call needs
- **`RemoteAuthProvider`** answers with the 401 and offers the small document from step 3
- **`MCP_URL`** is the address from outside, without `/mcp`: `https://mcp.shop.example`

For some login servers, FastMCP has a ready-made part, for example for Entra and Keycloak. Then you enter only a few values.

> [!WARNING]
> **Always set `audience`.** If you leave it out, `JWTVerifier` doesn't check it. Then a token that the same login server has made for another program can also open your server. Only `required_scopes` is left as a barrier. Nothing looks broken, because your own tokens work. The same is true for the ready-made part for Keycloak: without `audience`, it let a token in that wasn't made for my server.
>
> The same is true for `issuer`: if you leave it out, it isn't checked. And if a token has no `exp` at all, `JWTVerifier` accepts it. Normal login servers always write one. If your company makes tokens itself, check it.

### I tried to get in

I sent good and bad tokens. The left column is what I sent. The right one is what the *log* of the server said:

```output
no token         401
good             200
too old          401  token expired
for other server 401  audience mismatch
other login      401  issuer mismatch
own signature    401  (nothing)
one part changed 401  (nothing)
ID token         401  audience mismatch
```

"Other login" is a token with the right signature and a wrong `iss`. For each *bad* token, the client gets the same text: `invalid_token`. That is right, because a thief shouldn't learn what is missing. But for *you* it means: the reason stands in the log of your server, not in the app. For a bad signature, even the log says only `invalid_token`. Start the server with `FASTMCP_LOG_LEVEL=DEBUG`, and you also see `JWT signature/format invalid`.

What is the **ID token** in the last line? At a login there are sometimes two tokens.

- The ID token tells the *app* who has logged in.
- The access token is for the *server*.
- People often mix them up and send the wrong one. Usually the audience catches that, because the ID token is made for the *app*.
- With Entra, the app and the server can share one entry, and then `aud` is the same. So always set `required_scopes`, too: an ID token normally carries no rights.

### 401 or 403?

401 means "log in first", and 403 means "you are logged in, but you may not do this":

- **401:** I don't know you. The token is missing, too old or wrong. The client should log in, or get a new token
- **403** with `insufficient_scope`: I know you, but this right is missing. The answer names the right, and the client can ask the user for more

**The idea of the standard: start small.**

- At the first login, Anna's app gets only `orders:read`. When she wants a refund for the first time, the server says "for this you need `orders:refund`".
- The app opens the browser again, and Anna agrees to this one additional thing. This is called the **step-up flow**.
- If a token with few rights is stolen, less can happen.
- (The app must ask for the old rights *and* the new one, and it should stop after a few attempts.)

**What FastMCP 4.2.12 did in my test:**

- If a right from `required_scopes` was missing, I got **401** and not 403. (The FastMCP page says 403.)
- If a right for *one tool* was missing, there was no 403 either. The tool simply wasn't in the list (8.5). A call by hand gave a normal error text

So the app never learns that it could ask for more, and the user only hears "I can't do refunds".

**What to do:** let the app ask for both rights at the first login. Give `RemoteAuthProvider` one more line:

```python
    challenge_scopes=[
        "orders:read",
        "orders:refund"],
```

This is what the app *should ask for*. `required_scopes` is what everybody *must have*. Don't put `orders:refund` there, otherwise nobody without this right gets in at all.

(The FastMCP page describes this setting for another case, a right with a long and a short name. In my test it worked like this, too.)

This has a price: you give up "start small", and each token now carries the refund right. So the checks in 8.5 become more important, and tokens should be short-lived. If you don't want that, build two servers: one for reading and one for refunds.

### Why does a token work after somebody has left?

Because your server checks the token itself and doesn't ask the login server each time. An example: Tom leaves the company at noon, and the admin blocks his account. I did this in Keycloak:

```output
old token, after blocking:  works
new token with refresh:
  400  User disabled
```

This isn't a mistake. In the token stands "valid until 12:45", and nobody can change that afterwards. The conductor also doesn't know that you have given your ticket back.

What helps:

- **Short tokens.** Then the gap is short. With Entra, an access token lives 60 to 90 minutes by default
- **Ask the login server at each request** (*introspection*). FastMCP can do that, too. Then blocking works at once. The price: each call waits for the login server, and if it is down, so are you. If your login server gives out random texts instead of a JWT (*opaque tokens*), this is the normal way, because there is nothing in them to check
- **For dangerous tools, look into your own database:** is this person still active?

My advice: short tokens for everything, and the additional look for tools that move money.

**And if a token was stolen?** The same thing is true.

- End the login of this user at the login server, so that no new token comes.
- The stolen one works until its end, unless you ask the login server at each request.
- What limits the damage is what you did before: a short life, only your server in `aud`, few rights.
- And the refresh token? For an app without a secret, the login server must replace it at each use. So an old copy becomes worthless.

**How the example fits.** The watermark is the signature. The railway company is `iss`, the train is `aud`, and the date is `exp`.

**The limit.** After these checks you know who is calling. You don't know yet whether this person may see order A17. That is next.

## 8.5 How do I limit what each user can do?

> [!IMPORTANT]
> **🎤 "The user is logged in. How do you control what the tools may do for them?"**
>
> In three layers.
>
> - First the right: a scope limits what the app may do, and a role limits what the person may do.
> - Second, the data: the user ID comes from the token, never from the model, and each query looks only at records of this user.
> - Third, the values: my tool pays back up to 100 euros per order, and it counts what was already paid. Above that, a person must approve.
> - My server checks all this at each call. Hiding a tool isn't enough.
> - And I test that forbidden calls are refused: the wrong user, the missing right, the amount that is too high.

**The problem.** Anna has logged in and writes: "What is the status of B20?" The token is fine, all four checks are green. But B20 belongs to Ben. If your tool now simply looks into the database, Anna sees the order of another person.

This is one of the most common security mistakes in web programs in general, and it has nothing to do with AI. With an agent it only happens faster: the model tries ten numbers in ten seconds, without any bad intention.

**An everyday example.** Think of the keys in a school. A teacher's key opens the building and *their own* classroom. The chemistry teacher's key also opens the laboratory. And in the laboratory there is a cupboard: small bottles may be taken, for the large ones you need the signature of the head of the school. Three different limits, and none replaces the other.

**Now the technical part.** The three layers:

1. **The right** (scope): may this token use this *kind* of tool?
2. **The data:** does this record belong to this user?
3. **The value:** is this amount all right?

**Layer 1: the right.** A **scope** is a word in the token, such as `orders:refund`. The login server puts it in when the app asks for it and the user agrees. You decide which tools need it. I give the dangerous tools a mark, a *tag*, and make one rule for the mark:

```python
from fastmcp.server.auth import (
    restrict_tag)
from fastmcp.server.middleware import (
    AuthMiddleware)
from guard import mcp

mcp.add_middleware(AuthMiddleware(
    auth=restrict_tag(
        "refund",
        scopes=["orders:refund"])))
```

Middleware you know from [6.6](06-real-server.md): it runs before each tool. A new refund tool only needs the mark, and the rule applies.

- But if you *forget* the mark, this rule doesn't apply, and everybody who has logged in can call the tool. So write a test for each dangerous tool.
- (In 6.6 I said that business rules don't belong into middleware. This is an exception: the rule looks only at the token, not at the order.)

> **A scope limits the app, not the person.** In my Keycloak, *every* user could click "Yes" for `orders:refund`, and got it. For our shop that is fine, because customers get back only money for their own orders, and there is a limit. But if only the support team may do something, a scope isn't enough. Then the user needs a **role**, which an admin gives them. Either the login server gives this right only to people with the role, or your server looks for the role in the token.

So a tool for the support team looks like this:

```python
from fastmcp.server.auth import (
    require_roles)

support = require_roles(
    "support",
    extract=lambda claims:
        claims["realm_access"]["roles"])

@mcp.tool(auth=support)
def cancel_order(order_id: str) -> str:
    """Cancel an order of any
    customer."""
    return f"{order_id} cancelled"
```

`extract` says where the roles stand in the token. Each login server has its own place for them. This one is from Keycloak. Tom is in the support team, Anna is a customer:

```output
Anna  sees: order_status
      cancel_order: not authorized
Tom   sees: order_status, cancel_order
      cancel_order: B20 cancelled
```

(Shortened. A token without any roles was refused, too.)

**Layer 2: the data.**

```python
from fastmcp.exceptions import ToolError
from fastmcp.server import (
    dependencies as deps)

def user_id():
    token = deps.get_access_token()
    return token.claims["sub"]

def my_order(order_id):
    order = ORDERS.get(order_id)
    if order is None or not (
        order["owner"] == user_id()):
        raise ToolError(
            f"No order {order_id}.")
    return order

@mcp.tool
def order_status(order_id: str) -> str:
    """Find the status of one order."""
    return my_order(order_id)["status"]
```

Two things are important here:

- **The user comes from the token.** There is no input `user`. Otherwise the model could write any name there
- **"Doesn't exist" and "isn't yours" give the same text.** If the tool said "B20 belongs to somebody else", Anna would learn that B20 exists. With many tries, somebody could find all order numbers

All tools use `my_order`. So the check stands in *one* place, and nobody forgets it in tool number 21.

**Layer 3: the value.**

```python
LIMIT = 100

@mcp.tool(tags={"refund"})
def refund(
    order_id: str, amount: int
) -> str:
    """Pay back a part of an order,
    in euros."""
    order = my_order(order_id)
    done = order["back"]
    rest = order["total"] - done
    if not 0 < amount <= rest:
        raise ToolError("Wrong amount.")
    if done + amount > LIMIT:
        raise ToolError(
            f"Over {LIMIT} euros, a "
            "manager must approve it.")
    order["back"] += amount
    return f"{order_id}: {amount} euros"
```

Look at `done`. That is the sum that was already paid back for this order. A simpler check, `amount > LIMIT`, has a hole: the model gets "over 100 euros" for 110 and then tries 60 and 50. It doesn't want to cheat. It wants to do its task. So **a limit must count what has already happened**, not only the single call. 

And a real tool needs a *reason* for the refund, for example that the goods have come back. That is a rule of your shop. It stands in the same place.

**Check and change must be one step.** In my small tool, `ORDERS` is a table in memory. With a real database, two calls can come at the same moment: both read "0 paid so far", and both pay 60. I tried exactly that with SQLite, 200 times: in 179 cases both got through. So let the database check and change in *one* command:

```python
done = db.execute(
    "UPDATE orders "
    "SET back = back + :n "
    "WHERE id = :id "
    "AND owner = :who "
    "AND back + :n <= total "
    "AND back + :n <= :limit",
    {"n": amount, "id": order_id,
     "who": user_id(),
     "limit": LIMIT})
if done.rowcount == 0:
    raise ToolError("Not possible.")
```

Two calls with 60 euros, at the same time:

```output
paid, refused
```

(If an answer gets lost and the app sends the same refund *again*, you also need the key from [4.7](04-good-tools.md).)

This limit counts for *one order*. With three orders, 300 euros are possible. If that is too much, add a second limit in the same way: the sum for this customer today. And what happens above the limit, when a manager must decide? That is in Chapter 9.

**A second wall in the database.** Perhaps one day somebody writes a tool without `my_order`.

- Some databases can filter by themselves: only rows of this user, whatever the query says. This is called **row-level security** ([6.2](06-real-server.md)).
- But your server uses *one* account for all users, so the database doesn't know who is asking. You must tell it at the start of each transaction, with the user from the token.
- Be careful with shared connections: the next request may get a connection that still carries the last user.

### Does it hold?

Yes, in my test each layer stopped what it should. `ORDERS` contains A17 of Anna, 120 euros, and B20 of Ben. This is what Anna gets. "R" means that her token has the right `orders:refund`:

```output
   status A17      paid
   status B20      No order B20.
   status X99      No order X99.
   refund A17, 20  insufficient scope
          (required: orders:refund)
R  refund A17, 60  A17: 60 euros
R  refund A17, 50  Over 100 euros, a
          manager must approve it.
R  refund A17, -5  Wrong amount.
R  refund B20, 20  No order B20.
```

(Shortened.) Without the right, Anna's app also doesn't see `refund` in the list. That is pleasant, because the model doesn't try it. But the protection is the refusal of the *call*. A client can send a call for a tool that isn't in the list.

### Test that forbidden calls are refused

Most people test that Anna gets *her* order. Much more important is that she doesn't get the one of Ben. If this check disappears in an update, nobody complains: everything works, for everybody, and much too well.

For the test you need tokens, but no login server. FastMCP has a small helper that signs tokens itself:

```python
KEYS = jwt.RSAKeyPair.generate()

def token(user, *rights):
    return KEYS.create_token(
        subject=user,
        issuer="https://login.test",
        audience=
            "https://shop.test/mcp",
        scopes=list(rights))
```

In the test, the `JWTVerifier` gets `public_key=KEYS.public_key` instead of `jwks_uri`, and the two test addresses. The rest stays as it is, so the real checks run. Then a list of things that must not work:

```python
READ = "orders:read"
PAY = "orders:refund"
B20 = {"order_id": "B20"}
A17_110 = {"order_id": "A17",
           "amount": 110}

@pytest.mark.parametrize(
    "rights, tool, inputs, text", [
    ([READ], "order_status", B20,
     "No order"),
    ([READ], "refund", A17_110,
     "insufficient scope"),
    ([READ, PAY], "refund", A17_110,
     "manager"),
])
async def test_anna_must_not(
        rights, tool, inputs, text):
    async with Client(
            URL, auth=token(
                "anna", *rights)) as c:
        r = await c.call_tool(
            tool, inputs,
            raise_on_error=False)
    assert r.is_error
    assert text in r.content[0].text
```

And one test for the opposite, as in [6.7](06-real-server.md). Without it, a server that refuses *everything* would also be green:

```python
async def test_anna_may():
    async with Client(
            URL, auth=token(
                "anna", READ)) as c:
        r = await c.call_tool(
            "order_status",
            {"order_id": "A17"})
    assert r.data == "paid"
```

And one for the small steps:

```python
async def test_small_steps():
    texts = []
    async with Client(
            URL, auth=token("anna",
                READ, PAY)) as c:
        for n in (60, 50):
            r = await c.call_tool(
                "refund",
                {"order_id": "A17",
                 "amount": n},
                raise_on_error=False)
            texts.append(
                r.content[0].text)
    assert "60 euros" in texts[0]
    assert "manager" in texts[1]
```

`parametrize` runs the same test once for each line. The server must really run at `URL`, over HTTP. I start it at the beginning of the test file in a second thread, with `uvicorn`. The test inside one process from [6.7](06-real-server.md) goes past the login.

```output
5 passed
```

And now the most important step: I took the check for the owner out of `my_order` and ran the tests again.

```output
FAILED ...[rights0-order_status-...]
1 failed, 4 passed
```

Then I put it back and replaced the limit by the simple one, `amount > LIMIT`. Again one test failed: the one with the small steps.

A test that never fails proves nothing. So break the check once on purpose and look whether the test notices it.

### The technical account behind the server

One more point is often overlooked. Your server itself logs in to the database or to an API, usually with one **technical account** for all users. This account sees *everything*. So for the database, all users are the same person, and the only wall between Anna and Ben is your code.

That is why this account should have as few rights as possible ([6.2](06-real-server.md)). And if the database can check the user itself (row-level security), a second wall is good for very sensitive data.

**How the example fits.** The laboratory key is the scope. The own classroom is the check for the owner. The signature for large bottles is the limit on the value.

**The limit.** These checks stop what is *forbidden*. They don't stop what is allowed but unwanted. If Anna may pay back 60 euros, a tricked model may do it for her, too. Chapter 9 is about that.

## 8.6 One server for many customer companies. How do I keep them apart?

> [!IMPORTANT]
> **🎤 "How do you separate tenants in an MCP server?"**
>
> - The company comes only from the checked token, never from an input or from a header that the client can choose.
> - Each query to the database has the company in it.
> - And I include it in every key: cache, files, jobs, search index.
> - The database is what everybody thinks of. The cache is where it goes wrong, because the first customer fills it and the second one reads it.
> - And I test it with two companies that have the same order number.

**The problem.** Your order server is good, so you sell it. Now two companies use it, Acme and Bolt. Both have an order A17.

- In the last section, a mistake showed *one* customer the order of another.
- Here it shows one *company* the data of its competitor.

(The users are now employees of Acme and Bolt. We agree that everybody at Acme may see all orders of Acme.)

Such a customer, a company with its users, is called a **tenant**, and a server with several of them is *multi-tenant*.

**An everyday example.** Two houses stand side by side, and both have a flat number 12. A letter "To flat 12" can't be delivered. The house number belongs on *every* letter. And if the postman once puts a letter for flat 12 on the shelf without a house number, the next person who asks for "the letter for flat 12" gets it.

**Now the technical part.** There are two rules.

**Rule 1: the company comes from the checked token.** The login server knows for which company a user works, and it writes that into the token. The name of the claim is different everywhere. Entra calls it `tid`. In my test it is `company`:

```python
def company():
    token = deps.get_access_token()
    name = token.claims.get("company")
    if not name:
        raise ToolError(
            "No company in the login.")
    return name
```

If the claim is missing, the tool stops. It doesn't take a default. A default company would be a door for everybody whose token is incomplete.

What you should *not* use:

- **An input of the tool.** The model fills it in
- **A header** such as `X-Company`, or the web address alone (`acme.shop.example`). The client can choose both. You can compare it with the token, but the token decides
- **The mail address.** Microsoft warns about this for Entra: addresses aren't unique, and sometimes users can change them

If several login servers or several Entra companies may log in, check the pair: does this *issuer* belong to this company? And is this company a customer at all?

**Rule 2: the company belongs into every key.** In the database everybody thinks of it: `WHERE company = … AND id = …`. The mistake happens elsewhere. Here is a cache, so that the database isn't asked each time:

```python
CACHE = {}

@mcp.tool
def order_status(order_id: str) -> str:
    """Find the status of one order."""
    mine = company()
    if order_id not in CACHE:
        CACHE[order_id] = find(
            mine, order_id)
    return CACHE[order_id]
```

`find` is right. It asks the database with the company. And still I got this, one call after the other:

```output
Acme asks for A17:  paid
Bolt asks for A17:  paid
```

The A17 of Bolt has the status `sent`. Bolt got the answer that was made for Acme. The letter lay on the shelf without a house number. The repair is one line, used in all three places:

```python
key = (mine, order_id)
```

```output
Acme asks for A17:  paid
Bolt asks for A17:  sent
```

This is fine only because everybody at Acme may see all orders of Acme. If each person may see only their own, check the owner as in 8.5, and do it *after* the cache, so that it also holds for a saved answer.

(And one thing I left out: an entry must also get old. Here, A17 stays "paid" for ever.)

With a single test user, you never see this mistake. You also don't see it if the two companies have different order numbers. That is why my test has the *same* number in both.

Mixing up customers doesn't happen only to beginners. In June 2025, Asana, a tool for projects, found a mistake in its own MCP server: data of one customer could have been visible to users of other customers. Asana switched the server off and informed the customers. According to Asana, it was a mistake in the code and not an attack. What kind of mistake, the report doesn't say.

### Where else does the company belong?

Everywhere where you store or search something:

- **Files:** its own folder or storage for each company
- **Jobs** that run longer ([6.4](06-real-server.md)): the company stands in the table, and the worker reads it from there
- **Handles** such as a cart ([6.5](06-real-server.md)), and stored tokens of other services (8.7): saved with the company *and* the user
- **Search over texts** (RAG): each piece has the company, and the search filters by it. Filtering afterwards is too late, because then the best results may all belong to others
- **The log:** so that you can later say who saw what
- **The tool list:** if it differs from company to company, no shared cache may keep it (`private`, [7.5](07-online.md))

And one level stricter: a database for each company, or even a server for each company. That costs more, but a forgotten `WHERE` then doesn't open the door.

**How the example fits.** The house number is the company, the flat number is the order number, and the shelf is the cache.

**The limit.** Keeping companies apart doesn't replace 8.5. Within Acme, not everybody may do everything.

## 8.7 My server must call Salesforce for the user. How?

> [!IMPORTANT]
> **🎤 "Your MCP server calls another API for the user. Do you forward the token?"**
>
> Never.
>
> - The token from the client was made for my server, and the specification forbids passing it on.
> - I get a second token for the other service. If both trust the same login server, I use token exchange, which Microsoft calls on-behalf-of.
> - If the other service has its own login, like Salesforce, the user connects it once: my server sends a link, the user signs in there, and my server stores that token.
> - And I check that the person who opens the link is the one who asked in the chat.

**The problem.** Now a server for employees. The notes about customers are in Salesforce, a well-known program for sales teams. (Such programs are called **CRM**.) Your tool `customer_info` should read them, and only those that *Mia* may see there. You already have a token from Mia. Can't you simply send it on to Salesforce? **No, that is forbidden. Your server needs a second token, one that is made for Salesforce.**

**An everyday example.** You want a friend to collect a letter for you at the town hall. You don't give them your passport. With it they could do anything in your name, and the town hall couldn't see who was really there. You write a short letter: "My friend may collect *this one letter* for me." It names both people and only one task.

**Now the technical part.** Passing on a token is called **token passthrough**, and the specification says *must not*. There are three reasons:

1. **It is for the wrong address.** Its `aud` is your server. If Salesforce accepted it, Salesforce wouldn't check the audience
2. **It turns the protection around.** If all services accept each other's tokens, one bad server is enough. It takes Mia's token and goes everywhere with it
3. **Nobody can see who it was.** The log of the other service names Mia's app, although it was your server

So your server needs a **second token**. There are two ways, and they depend on one question: who does the login for the other service?

| The other service | Way |
|---|---|
| Trusts the *same* login server, for example an API of your own company | 1. Exchange |
| Has its *own* login (Salesforce, GitHub, Google) | 2. The user connects it once |

(A company can also set up Salesforce so that it trusts the login server of the company. Then a kind of exchange is possible there, too. Ask the admin first. It saves you way 2.)

### Way 1: exchange the token

Your server goes to the login server and says: "I am the MCP server. Here is the token that Mia sent me. Please give me one for our own CRM, in her name." This is called **token exchange**:

```mermaid
%%{init: {"sequence": {"diagramMarginX": 4, "actorMargin": 30, "width": 95, "messageFontSize": 17, "actorFontSize": 17, "noteFontSize": 16, "mirrorActors": false}}}%%
sequenceDiagram
    participant L as Login server
    participant M as MCP server
    participant C as CRM
    Note over M: token 1 from<br/>Mia arrives
    M->>L: token 1
    L-->>M: token 2
    M->>C: token 2
```

Token 1 is made for your server, and token 2 for the CRM. In both, the user is Mia. Token 1 never reaches the CRM. Now the code:

```python
import httpx2

KIND = "urn:ietf:params:oauth:"

async def crm_token():
    mine = deps.get_access_token().token
    me = ("mcp-server",
          os.environ["SERVER_SECRET"])
    form = {
        "grant_type": KIND +
            "grant-type:token-exchange",
        "subject_token": mine,
        "subject_token_type": KIND +
            "token-type:access_token",
        "scope": "crm:read",
    }
    async with httpx2.AsyncClient(
            auth=me) as web:
        r = await web.post(
            os.environ["TOKEN_URL"],
            data=form)
    r.raise_for_status()
    return r.json()["access_token"]
```

(`grant_type` says which kind of exchange this is. The long `urn:…` texts are fixed names from the standard. If the request fails, catch the error and return a short text, as in [4.6](04-good-tools.md).)

I tried it with Keycloak. Compare what comes in and what goes out:

```output
       comes in          goes out
sub    b530a747-…        b530a747-…
aud    …shop…/mcp,       crm.example
       mcp-server
azp    my-app            mcp-server
scope  orders:read       crm:read
```

The user is the same. Everything else is new: another audience, another right, and as the app stands your server. That is the letter for the friend.

An admin must allow this exchange in the login server. In my Keycloak, three things were necessary: a switch for the exchange at the entry of my server, the name of my server in `aud` of the incoming token, and the right `crm:read` at the entry of my server. This right also brings the new audience with it.

With Entra it is called **on-behalf-of** (OBO), and the form fields have other names. (More in the box after 8.10.)

### Way 2: the user connects the other service once

Salesforce has its own login. So Mia must sign in *there*, one time, and allow your server to read. For Salesforce, your server is then an app like any other, with the flow from 8.2:

```mermaid
flowchart TD
    A["Tool: no Salesforce<br/>token for Mia yet"] --> B["Link to a page<br/>of my server"]
    B --> C["My page: is this<br/>really Mia?"]
    C --> D["Salesforce: Mia signs<br/>in and agrees"]
    D --> E["Back to my server<br/>with a code"]
    E --> F["My server: code for token,<br/>saved for Mia"]
```

*Mia signs in at Salesforce (fourth box), and there your server also exchanges the code for the token (last box). Everything else is the work of your server. The third box, "is this really Mia?", is the check that people forget.*

**First the danger, then the code.** Why does the link go to a page of *your* server, and not directly to Salesforce? Because of the attack from [5.4](05-besides-tools.md). Step by step:

1. Tom starts the tool in *his* chat and gets the link
2. He sends it to Mia: "Can you quickly confirm this?"
3. Mia opens it, sees the real page of Salesforce, signs in and agrees
4. Your server stores the token under the person who started: Tom. Now Tom reads Salesforce with Mia's rights

```mermaid
%%{init: {"sequence": {"diagramMarginX": 4, "actorMargin": 30, "width": 95, "messageFontSize": 17, "actorFontSize": 17, "noteFontSize": 16, "mirrorActors": false}}}%%
sequenceDiagram
    participant T as Tom
    participant S as My server
    participant M as Mia
    T->>S: starts
    S-->>T: link
    Note over T: sends the link<br/>to Mia
    Note over M: signs in at<br/>Salesforce
    M->>S: code
    Note over S: saves it<br/>for Tom
```

Every page was real, and every password was right. It is like a contract that somebody else puts in front of you to sign: your signature, but *their* account number on it.

(In 8.2, Anna landed in Ben's account. Here it is the other way round: Tom gets into Mia's.)

Now the code. How does Mia get to the login page? With a link from the tool, the **URL mode** from [5.4](05-besides-tools.md). The tool first looks whether there is already a connection:

```python
@mcp.tool
async def customer_info(
    name: str, ctx: Context
) -> str | InputRequiredResult:
    """Read notes about a customer
    in Salesforce."""
    if user_id() in CRM_TOKENS:
        return await read_crm(name)
    if ctx.request_state is None:
        return ask_to_connect()
    return (
        "Salesforce isn't connected "
        "yet. Ask the user to finish "
        "the login, then try again.")
```

`CRM_TOKENS` stands for a table with the Salesforce tokens, and `read_crm` calls Salesforce with the token of this user. (I left out two things from 5.4. First look whether the app can open links at all, otherwise the call ends with an error. And look at the answer: if the user said no to the link, the tool should say so, and the model shouldn't ask again.)

The link goes to your own page. The `ticket` is a random text, and your server remembers who it belongs to:

```python
def ask_to_connect():
    ticket = secrets.token_urlsafe(32)
    TICKETS[ticket] = user_id()
    page = ElicitRequestURLParams(
        mode="url",
        message="Connect Salesforce",
        url=f"{ME}/connect?t={ticket}",
    )
    return InputRequiredResult(
        result_type="input_required",
        input_requests={
            "crm": ElicitRequest(
                params=page)},
        request_state="link sent",
    )
```

And this is the page. It first asks: who is in this browser?

```python
@mcp.custom_route(
    "/connect", methods=["GET"])
async def connect(request):
    t = request.query_params.get("t")
    asked = TICKETS.get(t)
    here = browser_user(request)
    if not asked or asked != here:
        return PlainTextResponse(
            "This link isn't for you.",
            status_code=403)
    del TICKETS[t]
    return RedirectResponse(
        salesforce_login(asked))
```

`browser_user` returns the person who is logged in *in the browser*. For that, your page has its own login, with the same login server as in 8.2, and a cookie afterwards. A route like this isn't protected by the login of the MCP part ([7.2](07-online.md)). So you must do it yourself. Both must use the same ID for the same person. (With Entra, `sub` isn't enough for that. See the box after 8.10.)

I sent the link from one user to another:

```output
Tom asks, Mia opens:
  403  This link isn't for you.
  Tom: Salesforce isn't connected yet.
Mia asks, Mia opens:
  307  to the login of Salesforce
  Mia: Miller: gold customer
```

(In my test, a cookie with the name stood for the login in the browser, and a small function stood for Salesforce.)

**And the way back?** I don't show this code, because it is the client side of 8.2 and a library should do it. But you should know the steps:

1. `salesforce_login` builds the link from step 4 in 8.2, with a new `state`, and remembers: this `state` belongs to Mia
2. Mia signs in at Salesforce. The browser comes back to a second page of your server, with a code and the `state`
3. This page checks: is the `state` known, and is Mia still the person in this browser?
4. Your server exchanges the code for the Salesforce token and saves it under Mia's ID

From then on, `customer_info` finds the token. When it gets old, your server uses the refresh token. And if Salesforce refuses one day, because Mia or an admin has taken back the access, delete the token and send the link again. In a real server, the tickets are in the database and end after a few minutes.

And a last rule: **you now store keys of other people.** Encrypt them, keep them apart for each user (and company), delete them when somebody disconnects, and never write them into a log or into the answer of a tool. The specification says that they must not go to the client.

### And the simple way: one account for all?

Many servers do it like this: one technical account for Salesforce, for all users. That is simple. But then Salesforce doesn't know who is asking, and *your* server must decide what Mia may see there. For data that everybody may see anyway, for example a product list, that is fine. For customer notes with fine rules, you would have to rebuild all the rules of Salesforce. Then way 1 or 2 is better.

**How the example fits.** The passport is Mia's token for your server. The letter is the second token: it names both, and it allows only one thing.

**The limit.** The check at the link needs a login in the browser. If your server has no web page, you need another way to find out who opens the link. Without one, don't offer the connection.

## 8.8 What if no person is there to log in?

> [!IMPORTANT]
> **🎤 "How does a nightly job authenticate to an MCP server?"**
>
> With client credentials.
>
> - The program has its own identity at the login server, with an ID and a secret or, better, a signed JWT. It exchanges that for a short token, without a browser.
> - It gets only the rights that this job needs.
> - I don't let it use the login of an employee, because then the job stops when the person leaves, and the log names the wrong person.
> - And my tools must know this case: there is no user behind the token, so 'my orders' is empty.

**The problem.** Each night at two, a program should ask your server for all open orders and write a report. The flow from 8.2 opens a browser. At two in the morning, nobody clicks "Yes".

**An everyday example.** The office is cleaned at night. The cleaning firm doesn't get the key of an employee. It gets *its own* key: it opens the offices, not the safe, and in the list stands "cleaning firm". If the contract ends, this key is taken back, and nobody else notices anything.

**Now the technical part.** For this, OAuth has a second flow, **client credentials**. It has only one step: the program sends its ID and its secret to the login server and gets a token. In MCP this is an extension ([5.6](05-besides-tools.md)), and FastMCP has it for the client:

```python
import asyncio, os
from fastmcp import Client
from fastmcp.client.auth import (
    ClientCredentialsOAuthProvider)

login = ClientCredentialsOAuthProvider(
    issuer="https://login.shop.example",
    client_id="nightly-report",
    client_secret=os.environ["SECRET"],
    scopes=["orders:read"],
)

async def main():
    async with Client(
        "https://mcp.shop.example/mcp",
        auth=login,
    ) as client:
        r = await client.call_tool(
            "who")
        print(r.data)

asyncio.run(main())
```

For the test, my server had a tool `who` that shows the token:

```output
{'sub': '0c756ca6-…',
 'scopes': ['orders:read'],
 'client': 'nightly-report'}
```

You need no code for getting a new token. The helper does it. But one line is important: **`issuer`**. The client learns from the MCP server where the login server is. If the MCP server is bad, or somebody has changed its answer, it could name a false one, and your program would send its secret there. With `issuer`, the program knows the right one:

```output
Authorization server metadata issuer
mismatch: … != …
```

The secret isn't sent in this case.

### Three rules for such accounts

- **One account for each job,** with few rights. Then you can switch off one job without stopping the others, and the log shows which one it was
- **No secret in the code.** In a CI system, take its store for secrets. Better still, and recommended by the extension: a **signed JWT** instead of a secret. The program has a private key (8.4), signs a small text "I am nightly-report" with it, and sends only this text. The key itself never leaves the program
- **Watch your tools.** In my test there was a `sub`, but it is the ID of the *program*. `my_order` from 8.5 finds nothing for it. If a job needs all orders, build a separate tool with a separate right, such as `orders:report`. Don't write "if it is a program, show everything" into the normal tool

And if an *agent* works at night for a certain person? Then the program account is the wrong thing, because it would have the rights of nobody or of everybody. The person logs in once, and the program keeps the refresh token in a safe place, as long as the login server allows it.

One detail for planning: Claude as an app doesn't support this flow. The page of Claude says so. It is meant for your own programs.

**How the example fits.** The key of the cleaning firm is the ID with the secret. "Opens the offices, not the safe" is the scope.

**The limit.** A secret of a program lives long. Whoever has it can work without anybody noticing. So change it regularly, and look in the log for calls at strange times.

## 8.9 How does a company control the login for all its servers?

> [!IMPORTANT]
> **🎤 "Employees use 20 MCP servers. Do they log in 20 times?"**
>
> Not necessarily.
>
> - There is an extension called Enterprise-Managed Authorization. The employee signs in once with the company account.
> - The client then asks the login server of the company for a signed proof for one MCP server. The company decides there whether this employee may use it. The client exchanges the proof for a token, without another page to click.
> - If somebody leaves, the company stops it in one place. But tokens that already exist work until they expire.

*You can skip this section at first. It is for you if you work in a large company or sell to one.*

**The problem.** In the normal flow, *each user* decides about *each server*. In a company with 2,000 people and 20 servers, that means 40,000 times "Yes, I agree". New employees click the whole first morning. And the security team can't say: "Only the finance team may use the invoice server."

**An everyday example.** In a large firm, there is one card for the building, the canteen and the car park. You don't sign up at each door. The personnel office decides in *one* system which doors your card opens. On your last day, one click is enough.

**Now the technical part.** The extension puts the decision into the company's login server (here called the **identity provider**, IdP). Four steps:

1. The employee signs in to the app with the company account, as every morning
2. The app asks the IdP: "I need access to the invoice server for Mia." The IdP looks at its rules. If Mia isn't in the finance team, it stops here
3. If yes, the IdP gives the app a signed proof: "This is Mia, for the invoice server." It has the bulky name *Identity Assertion JWT Authorization Grant*, in short **ID-JAG**
4. The app gives this proof to the login server of the MCP server and gets a normal token. (Often that is a second login server: the invoice server may come from another company, which has its own.) No browser, no page to agree

From there on, everything is as before. Your MCP server gets a token and checks it as in 8.4. So *your* code hardly changes. But the login server in front of your MCP server must accept such proofs, and the app must be able to ask for them.

**What does it bring?** Less work for the employees, and more control for the company:

- **For the employees:** one login instead of 20
- **For the security team:** one list of who may use which server, and one place where it is written down
- **When somebody leaves:** the IdP gives no more proofs

**How the example fits.** The card is the company login, and the personnel office is the IdP.

**The limit.** Not every app and not every login server can do it yet. In FastMCP it is marked as beta. And the last sentence of the interview answer is important: a token that already exists normally keeps working until it ends, exactly as in 8.4. So this doesn't replace short tokens.

## 8.10 The login fails. Where do I look?

> [!IMPORTANT]
> **🎤 "Users can't log in to your MCP server. How do you find the reason?"**
>
> I go through the flow in its order and look for the first step that doesn't happen.
>
> - First the server: does it answer with 401, and does its document name the right login server?
> - Then the login page: does it appear, and does the browser come back?
> - Then the token: does my server accept it?
> - If the user could sign in and it still fails at the end, it's usually the audience or the issuer.
> - The log of my server tells me that. The app doesn't.

**The problem.** The app says "Authorization failed". Four parties take part, and any of them can be the reason.

You know the method from [7.3](07-online.md): follow the way and find the last station that was still fine. The numbers here are the steps from 8.2. You can test the first three with `curl`.

**Steps 1 and 2: does the 401 come?**

```bash
curl -i -X POST \
  https://mcp.shop.example/mcp
```

You want to see `401` and the header `www-authenticate` with `resource_metadata`. If there is a 401 without this header, a proxy has perhaps removed it. Then the client must try the usual addresses of the document itself, so look whether they work (step 3).

200 or 400 is a bad sign: probably the login isn't switched on at all, and everybody gets in. (My server without a login answered 400, because this request is empty.) With other numbers, such as 404, 421 or 502, the request hasn't even come to the login. Then look into the table in [7.3](07-online.md).

**Step 3: do the two documents come?** First the one of your server. Open the address from the header:

```bash
curl https://mcp.shop.example/\
.well-known/oauth-protected-resource/\
mcp
```

- **404:** the proxy passes on only `/mcp`, or your app hangs under another path. In my test the address with `/mcp` at the end was right, and the one without it gave 404
- **`resource`** must be *exactly* the address that the users enter. `http` instead of `https`, or an inner name such as `localhost:8000`? Then `MCP_URL` (8.4) is wrong
- **`authorization_servers`** must be reachable for the app. For Claude in the browser, that means: from the internet. Claude takes only the first one in the list

Then the document of the login server. Take the address from `authorization_servers`:

```bash
curl https://login.shop.example/\
.well-known/oauth-authorization-server
```

- **404:** try `/.well-known/openid-configuration`. One of the two is enough
- **The address has a path,** as with Keycloak and Entra? Then the path belongs in it, too. For `https://login.example/realms/shop`, the first one ends with `/.well-known/oauth-authorization-server/realms/shop`. The second one is `/realms/shop/.well-known/openid-configuration`
- **`code_challenge_methods_supported`** must be there, with `S256`. That is the kind of fingerprint for PKCE. Without this entry, an MCP client must stop, even if everything else would work

**Step 4: the browser.**

- **The app says that it can't register,** and no page opens. The login server doesn't know the app, and neither the document (CIMD) nor the automatic way (DCR) works. Register it by hand (8.3)
- **The page shows an error.** Often `redirect_uri` doesn't fit. It must be in the entry exactly. Claude on the web uses `https://claude.ai/api/mcp/auth_callback`. Claude Code uses `localhost` with a changing port. Some login servers ignore the port there. For the others, fix it with `--callback-port`

**Steps 5 and 6: the user signed in, but the app gets no token.** Now look into the log of the *login server*:

- `invalid_grant`: the code is too old, was used twice, or PKCE doesn't fit
- `invalid_target`, or `AADSTS9010010` with Entra: it doesn't know the address of your MCP server
- A slow login server: Claude waits only ten seconds for an answer

**Step 7: the app has a token, and your server still says 401.** The user signs in, everything looks fine, and then the login page comes *again*, or the app only says that it failed. Look into the log of *your* server:

| In the log | Reason |
|---|---|
| audience mismatch | `aud` in the token isn't what your code expects |
| issuer mismatch | Often only a slash at the end, or another version of the login server |
| token expired | Now and then that is normal, and the app gets a new one. At *each* call: a wrong clock, or the app doesn't refresh |
| missing required scopes | The login server hasn't put the right into the token |
| only invalid token | Probably the signature. Start with `FASTMCP_LOG_LEVEL=DEBUG` |

For `audience mismatch`, the log of FastMCP shows both values, the one that came and the one that it expected. Often you see the mistake at once.

You may want to look into the token. It is easy, because everybody can read the content. But don't paste a real token into a web page. As long as it is valid, it is a key. This does it on your own computer:

```python
import base64, json

def show(token):
    part = token.split(".")[1] + "=="
    data = base64.urlsafe_b64decode(
        part)
    print(json.loads(data))
```

It only *reads* the token. It checks nothing. So never use it in your server.

**After the login: a tool is missing or refuses.** Then it isn't the login any more. It is a missing right (8.5). Look at the `scope` in the 401 from step 2: many apps ask only for the rights that stand there. If the right is missing there, add it to `challenge_scopes` (8.4). Then log out and in again in the app, because the old token still has the old rights.

**The limit.** Test with a normal account, not with your own admin account. An admin may agree to things that a normal user may not. Then the login works for you and for nobody else.

## To look up: Microsoft Entra

Read this only when you need it. Many companies have Entra, and many articles about it are out of date. This is what the pages say in December 2026. I read them. I didn't test them with a real Entra.

**How does an app become known (8.3)?** Best by hand. The other two ways work only partly or not at all:

- **By hand** always works, and Microsoft recommends it wherever it is possible
- **The metadata document** (CIMD) works as a *preview*. Microsoft doesn't recommend it for production yet. Claude, Claude Code and Codex are on the list of tested apps. But with the normal settings, a user can't agree to a right of *your* server in this way. An admin must allow it first
- **Automatic registration:** a Microsoft page about MCP servers says that Entra doesn't support it

**What is different in the token and in the check (8.4)?** Five things:

- **The address.** You must enter the full address of your MCP server, with `/mcp`, as "Application ID URI". That is the name of your server inside Entra. Otherwise the app gets no token, and the error is `AADSTS9010010` (this number comes from the Claude pages)
- **The version.** Microsoft's guide needs tokens of version 2.0. You must switch that on in the entry of your server
- **`aud`** isn't the address of your server. It is the ID of your entry, a long number with letters
- **Two addresses.** The one for the login (it ends with `/oauth21/2026-08`) is different from the `iss` in the token (it ends with `/v2.0`). So one `LOGIN_URL`, as in our `guard.py`, isn't enough
- **The rights** have a long name when the app asks for them, and a short one in the token

**And later?** Two more things are different:

- **Who is it (8.7)?** `sub` is different for each registered app. To find the same person again, take `tid` (the company) and `oid` (the ID of the person in this company) together
- **Programs without a person (8.8)** ask for `<address of your server>/.default`. Their rights are in the token under `roles`. (The rights of a user are under `scp`.) `required_scopes` doesn't look at `roles`, so you need your own check, for example with `require_roles`. **Don't leave it out:** Entra can also give a program a token *without any* rights. Then the signature, the issuer and the audience are right, and only your check stops it

FastMCP has two parts for Entra. `AzureProvider` is an OAuth proxy, with the danger from 8.3. `AzureJWTVerifier` only checks tokens, without a proxy. Then each app needs its own way to become known. Also the exchange from 8.7 has a ready-made part, `EntraOBOToken`, but it works only with `AzureProvider`. Such details change. Before you start, look at the page, and at its date.

## What to remember

- **Two questions:** who are you (authentication), and what may you do (authorization). The second one is your job
- **The flow:** 401, document, browser, code, token, call. The MCP server never sees the password
- **PKCE** makes a stolen code useless. **`state`** keeps a foreign login out. **`iss`** says which login server has answered
- **How an app becomes known:** by hand if you know it, a metadata document if you don't. Automatic registration is deprecated
- **Check four things:** signature, issuer, audience, expiry. Always set the audience
- **A blocked user** gets in until the token expires. So: short tokens
- **Three layers of limits:** the right, the data, the value. The user comes from the token, never from the model
- **A scope limits the app, not the person.** What a person may do is a role or a check in your database
- **Several companies:** the company comes from the token and belongs into every key, also in the cache
- **Never pass a token on.** Exchange it, or let the user connect the service. Check that the person at the link is the one who asked
- **Programs** get their own identity, with few rights
- **Test that forbidden calls are refused.** Break the check once and see whether the test notices

## Check yourself

<details class="qa">
<summary>1. All users must log in. Is the data of each customer safe now?</summary>

No. The login only says who somebody is. If the tool doesn't check whether the order belongs to this user, every customer who has logged in can read all orders (8.1, 8.5).

</details>

<details class="qa">
<summary>2. Why does the client first get a code and not the token at once?</summary>

The answer travels through the browser, and there it can be seen, for example in the history. The code alone is useless: it works once, for a short time, and only together with the PKCE text that the app has kept. The app then gets the token directly from the login server (8.2).

</details>

<details class="qa">
<summary>3. A colleague has left out the audience, and everything works. What is the danger?</summary>

The login server also makes tokens for other programs. Without the check, such a token can open your server, too. You notice nothing, because your own tokens work, too (8.4).

</details>

<details class="qa">
<summary>4. "Only the support team has the refund right, because we made a scope for it." Is that so?</summary>

Not by itself. A scope says what the *app* may do for the user. If every user can click "Yes" for it, everybody has it. The login server must give it only to people with the role, or your server must check the role (8.5).

</details>

<details class="qa">
<summary>5. An employee was blocked at noon, and at 12:20 they still call a tool. Is this a mistake?</summary>

No, if the server checks tokens itself. The token is valid until its time is over. Short tokens make the gap small. For dangerous tools, also look into your own database (8.4).

</details>

<details class="qa">
<summary>6. The limit for refunds is 100 euros. The model pays back 60 and then 50. What was forgotten?</summary>

The limit looks only at the single call. It must count what was already paid back for this order. And if somebody has many orders, a second limit for each customer and day helps (8.5).

</details>

<details class="qa">
<summary>7. Two companies use your server. One of them sees a status that is wrong. The query to the database is right. Where do you look?</summary>

In the cache. If the key is only the order number, the second company gets the answer of the first. The company belongs into the key. The same is true for files, jobs and the search (8.6).

</details>

<details class="qa">
<summary>8. "We have the user's token anyway. We just send it on to our CRM." What do you say?</summary>

No. The token was made for our server, and the specification forbids passing it on. If the CRM trusts the same login server, we exchange it for a second token. If the CRM has its own login, the user connects it once (8.7).

</details>

<details class="qa">
<summary>9. After the login, the login page appears again and again. What do you check first?</summary>

The log of the MCP server. The app has a token, but the server refuses it. Usually the audience or the issuer doesn't fit (8.10).

</details>

## How this chapter was checked

- **Written on 31 December 2026** from the pages below, which I opened, and from my own tests with FastMCP 4.2.12 and the login server Keycloak 26.8 on Linux
- **Outputs.** All of them come from my tests. I shortened many, broke long lines, and put several runs into one table. My servers ran on local addresses. In the text I replaced them with `shop.example` names
- **Tested in 8.2:** the whole login with a real login page, step by step, and the stolen code
- **Tested in 8.4:** all tokens in the table, a token without audience and one without `exp`, a blocked user, the right that is missing
- **Tested in 8.5 and 8.6:** all lines in the outputs, a normal user who agrees to the refund right, two refunds at the same time, a role in the token, the five tests with and without the check for the owner, both kinds of cache with two companies
- **Tested in 8.7 and 8.8:** the exchange with Keycloak, the link for the right and for the wrong person (with a cookie instead of a real browser login, and without Salesforce), the program account, a wrong `issuer`
- **Only read, not tested:** Microsoft Entra, Salesforce, the mistake at Asana, the metadata document (CIMD), the commands for Claude Code, the behaviour of the Claude app, the OAuth proxy, asking the login server at each request, signed JWT instead of a secret, and all of 8.9
- **My advice, not a rule:** when an API key is enough, short tokens plus an additional look for dangerous tools, a limit that counts earlier calls, one text for "doesn't exist" and "isn't yours", a separate tool for programs, and breaking the check once

### Sources

- MCP: [authorization](https://modelcontextprotocol.io/specification/2026-07-28/basic/authorization) · [how an app becomes known](https://modelcontextprotocol.io/specification/2026-07-28/basic/authorization/client-registration) · [security of the login](https://modelcontextprotocol.io/specification/2026-07-28/basic/authorization/security-considerations) · [good practice for security](https://modelcontextprotocol.io/docs/2026-07-28/tutorials/security/security_best_practices) · [questions with a link](https://modelcontextprotocol.io/specification/2026-07-28/client/elicitation) · [programs without a user](https://modelcontextprotocol.io/extensions/auth/oauth-client-credentials) · [login for a whole company](https://modelcontextprotocol.io/extensions/auth/enterprise-managed-authorization)
- FastMCP: [checking tokens](https://gofastmcp.com/docs/servers/auth/token-verification) · [with a login server](https://gofastmcp.com/docs/servers/auth/remote-oauth) · [rights](https://gofastmcp.com/docs/servers/authorization) · [OAuth proxy](https://gofastmcp.com/docs/servers/auth/oauth-proxy) · [Entra](https://gofastmcp.com/docs/integrations/azure) · [Keycloak](https://gofastmcp.com/docs/integrations/keycloak)
- Microsoft: [MCP server with Entra](https://learn.microsoft.com/en-us/entra/agent-id/secure-mcp-server-with-entra-id) · [metadata documents in Entra](https://learn.microsoft.com/en-us/entra/agent-id/client-id-metadata-documents) · [no automatic registration, App Service](https://learn.microsoft.com/en-us/azure/app-service/configure-authentication-mcp) · [how long a token lives](https://learn.microsoft.com/en-us/entra/identity-platform/access-tokens) · [which claims to trust](https://learn.microsoft.com/en-us/entra/identity-platform/claims-validation) · [what stands in a token](https://learn.microsoft.com/en-us/entra/identity-platform/access-token-claims-reference) · [on-behalf-of](https://learn.microsoft.com/en-us/entra/identity-platform/v2-oauth2-on-behalf-of-flow)
- Keycloak: [login for MCP](https://www.keycloak.org/securing-apps/mcp-authz-server) · [token exchange](https://www.keycloak.org/securing-apps/token-exchange)
- Salesforce: [exchanging a token from another login server](https://developer.salesforce.com/docs/atlas.en-us.apexcode.meta/apexcode/token_exchange_handler.htm)
- Asana: [report about the mistake, by UpGuard](https://www.upguard.com/blog/asana-discloses-data-exposure-bug-in-mcp-server)
- Claude: [login for connectors](https://claude.com/docs/connectors/building/authentication) · [finding errors](https://claude.com/docs/connectors/building/troubleshooting) · [Claude Code, MCP](https://code.claude.com/docs/en/mcp)
