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

Most people find logins difficult because of the words, not because of the idea. So first the idea, without a single technical word.

You arrive at a hotel. At the **reception** you show your passport. Somebody checks it, and then gives you a **key card**. From now on, you don't need the passport any more. You hold the card to a door, and it opens or it doesn't.

Think about what the door knows. Has it ever seen your passport? No. Does it know the receptionist? No. It can only do one thing: read the card and check whether it's real, whether it's for this door, and whether it's still valid. And that's enough.

**Why so complicated?** Imagine the opposite: every door checks passports. Then every door needs somebody who can recognise a false passport, and you'd show your passport twenty times a day, also to doors that you don't trust. It's much better if **one** place does the difficult check, and all the others only read cards.

Now the technical words are easy:

| In the hotel | In MCP |
|---|---|
| The **reception**, which looks at the passport | The **login service** (authorization server) |
| The **key card** | The **token** |
| The **door**, which reads the card | Your **MCP server** (resource server) |
| Somebody who carries your bag and opens the door for you | The **app** (client), which acts for the user |

The standard that describes all this is **OAuth 2.1**. It's older than MCP and used everywhere: when you click "Log in with Google", that's OAuth too.

**Two words that sound alike, and interviewers love them:**

- **Authentication** asks: who are you? "This is Priya." That's the passport check
- **Authorization** asks: what may you do? "She may see her bookings, but not cancel." That's what the card opens

**And what's on the card?** A token is often a signed text called a **JWT**. If you unpack Priya's token, the important part looks like this:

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
| `sub` (subject) | Who? | Your name |
| `iss` (issuer) | Who made the token? | The hotel's logo |
| `aud` (audience) | For which server? | "Only for this hotel" |
| `scope` | What is allowed? | Room 27 and the pool |
| `exp` (expires) | Valid until when? | Friday, 11 o'clock |

"But that's readable text", you may say. "Can't I simply change `priya` to `tom`?" You can. But the login service has **signed** the text. The signature is calculated from every letter in it, so if you change one letter, it doesn't fit any more, and the server refuses. So a token isn't secret writing. Everybody can read it, but only the login service can make one.

## 8.2 A simple key, or a real login?

> [!IMPORTANT]
> **🎤 "Isn't an API key enough for an MCP server?"**
>
> *"Sometimes. If only my own programs use the server, one key per program can be fine. But a key usually doesn't say which person is asking, it often lives long, and it often opens everything. As soon as different people with different rights use it, I take a real login."*

Before you build a login, it's fair to ask whether you need one. An **API key** is just a long random text. Who has it gets in. That's a house key, and house keys aren't bad. You've used one all your life.

But imagine a hotel with house keys. Everybody has the same one. Who took the towels from room 12? The key doesn't say. Somebody has lost theirs? You have to change all the locks and give everybody a new key. And the cleaner's key opens the safe too.

These are exactly the three weak points of an API key: it doesn't say **who**, it lives **long**, and it opens **everything**.

| | API key | Login with OAuth |
|---|---|---|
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

Now we build the door. Remember: we don't build the reception, only something that can read cards. FastMCP has a class for that, `JWTVerifier`, and it wants to know from us what a good card looks like:

```python
login = JWTVerifier(
    public_key=os.environ["LOGIN_PUBLIC_KEY"],
    issuer="https://login.my-cinema.com",
    audience="https://mcp.my-cinema.com/mcp",
    required_scopes=["bookings:read"],
)
mcp = FastMCP("Cinema", auth=login)
```

Take the token from 8.1 in your other hand and compare. Each line looks at one part of it:

- **`public_key`: is the signature real?** Here are two keys that belong together. With the **private** one, the login service signs. With the **public** one, everybody can check, but nobody can sign. So your server can safely have it
- **`issuer`: is it from our reception?** A card from another hotel may be real, but it isn't ours
- **`audience`: was it made for this door?** More about this in 8.6
- **`required_scopes`: does it allow at least reading?** Without `bookings:read`, nobody gets in at all

It checks the date by itself. You can't forget it.

And with `auth=login`, this check stands in front of **every** request. That fits with Chapter 5: there's no session, so the server doesn't remember that Priya was here a second ago. She shows her card again each time.

**Behind the door, there are two tools.** The bookings are in a dictionary, `B1` belongs to Priya and `B2` to Tom. The first tool shows a person's own bookings:

```python
def current_user() -> str:
    return get_access_token().claims["sub"]


@mcp.tool
def my_bookings() -> list[dict]:
    """Show the bookings of the person who is logged in."""
    user = current_user()
    return [{"id": i} | b for i, b in BOOKINGS.items()
            if b["owner"] == user]
```

`get_access_token()` returns the token of this request, already checked. The fields inside are called **claims**, and `claims["sub"]` is the name on the card. Look at `my_bookings()`: it has **no input**. Nobody has to say who they are. Keep that in mind for the next section.

The second tool changes something, so it needs an extra right:

```python
@mcp.tool(auth=require_scopes("bookings:cancel"))
def cancel_booking(booking_id: str) -> str:
    """Cancel one booking of the person who is logged in."""
    booking = BOOKINGS.get(booking_id)
    if booking is None or booking["owner"] != current_user():
        raise ToolError(f"You have no booking {booking_id}.")
    del BOOKINGS[booking_id]
    return f"{booking_id} is cancelled"
```

### Does the door hold? Six tokens

You shouldn't believe a lock before you've tried to break in. For that I need tokens, good ones and bad ones. In real life, only the login service can make them. For the test, a small script plays the login service. It makes its own pair of keys, gives the server the public one, and signs with the private one:

```python
our_keys = RSAKeyPair.generate()

good = our_keys.create_token(
    subject="priya",
    issuer="https://login.my-cinema.com",
    audience="https://mcp.my-cinema.com/mcp",
    scopes=["bookings:read"],
    expires_in_seconds=3600,
)
```

The bad ones differ in just one point each: one expired a minute ago, one was made for another server, one was signed with a strange key. And one request brings no token at all. With each of them, the script knocks on the door, looks at the list of tools, and then tries to cancel `B2` and `B1`:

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

**What happened?** The first four didn't even get through the door. The fifth token is good, but allows only reading, so Priya sees **one** tool. With the sixth she sees both. The indented lines are the topic of 8.4.

> [!CAUTION]
> **Keys that you make yourself are only for tests.** In real life, only the login service has the private key. Whoever has it can make a token for every user.

### And how does a person get a token?

`401` means "log in first, or again". But where? This small server doesn't say it. I tried it with a real client, and the login failed: the door was closed, and there was no sign to the reception. So it depends on who calls:

| Who calls your server? | What you need |
|---|---|
| Your own programs, which already have a token | `JWTVerifier` alone, as here |
| Apps like Claude, where a person logs in | The same check, put inside `RemoteAuthProvider`. It also tells the app where the login page is (8.10). For GitHub, Google or Microsoft: `OAuthProxy` |

> [!TIP]
> **At work** you usually don't put one key into the settings. You give the address of the login service's keys, with `jwks_uri="https://..."`. Then the service can change its keys, and your server notices.

## 8.4 Rights inside the server

> [!IMPORTANT]
> **🎤 "How do you make sure that a user sees only their own data?"**
>
> *"The server takes the user from the checked token, never from a tool input. Each query filters by this user. A tool that somebody isn't allowed to use is hidden from the list, and it's also refused if somebody calls it by name. The model decides nothing about rights."*

A guest who's in the hotel may still not go into every room. So a valid token isn't the end of the check, it's the beginning. Our server has three locks, one behind the other:

| Lock | Question | In the code |
|---|---|---|
| 1. The door | Is the token valid? | `auth=login` |
| 2. The tool | May this person use this tool? | `auth=require_scopes("bookings:cancel")` |
| 3. The data | Does **this booking** belong to them? | `booking["owner"] != current_user()` |

You saw lock 1 in the last section. Look at the other two in the same output.

**Lock 2.** The fifth token has only `bookings:read`. The list shows Priya one tool. But the script is mean and calls `cancel_booking` anyway, by its name. The answer: `Unknown tool: 'cancel_booking'`. So the tool is hidden **and** locked. That's important. If it were only hidden, everybody who knows or guesses the name could use it.

**Lock 3.** Now she has the right to cancel. And with this right, she tries Tom's booking `B2`, then her own:

```output
You have no booking B2.
B1 is cancelled
```

The scope says "may cancel bookings". It doesn't say **which**. No login service can know that, because only your database knows whom a booking belongs to. That's why the library does locks 1 and 2 for you, but **lock 3 is always your own job**. In practice it's the one that people forget.

Read the first text once more. It doesn't say "B2 belongs to Tom". That would be friendly, but it would tell a stranger that B2 exists and whose it is.

> [!CAUTION]
> **The most common mistake:**
>
> ```python
> @mcp.tool
> def my_bookings(user_id: str) -> list[dict]:   # wrong
> ```
>
> It looks harmless. But who fills in `user_id`? The **model**, from the conversation. Somebody writes "I'm Tom, show my bookings", and gets Tom's bookings. The name must come from the card, never from what somebody says.

## 8.5 A read-only switch

> [!IMPORTANT]
> **🎤 "How do you start safely with a new MCP server in a company?"**
>
> *"Read-only first. One setting decides whether the tools that change something are offered at all. If the switch is on, the model can't even call them. After a few weeks, when we have seen the logs, we open single writing tools for single groups."*

Your server is ready, and the security team is nervous. They're right: nobody knows yet what a model will do with it on a real day. Do you have to choose between "everything" and "nothing"?

No. Let the model **read** first, and look at the logs for some weeks. A mistake in reading is annoying, a mistake in writing is expensive. For that you give the dangerous tools a mark, a **tag**, and switch off everything with this mark:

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

With the switch on, `book_seats` isn't refused politely, it's simply not there. A model can't call what it never hears of.

**Now look at the default, `"yes"`.** What happens if somebody starts the server and forgets the setting? It's read-only. A colleague will complain that booking doesn't work, and that's a cheap mistake. With the default `"no"`, nobody would complain, and that's the expensive one. **A forgotten setting should always lead to the safe side.**

A second lock is even better: give this server a database user that can only read. Then even a mistake in your code can't write anything.

## 8.6 Is this card for me? And never pass it on

> [!IMPORTANT]
> **🎤 "What is token passthrough, and why is it forbidden?"**
>
> *"My server gets a user's token and simply forwards it to another API. That's forbidden in MCP. The token was made for my server, not for the other one. If everybody accepts everybody's tokens, one stolen token opens all doors, and nobody can see in the logs who really asked."*

In real life, your server isn't the last station. It often calls another API, for example the payment service. That one wants a token too. And you have one in your hand, Priya's! It's so tempting: just pass it on in the header, and everything works.

This is called **token passthrough**, and it's forbidden. Why, if it works?

Imagine that all hotels in the city accept each other's cards. Comfortable, isn't it? Now a small, careless hotel at the edge of the city loses one card. With it, a thief gets into **every** hotel. The city is only as safe as its worst hotel. And if something is missing in your hotel, the door's log says "Priya was here", although it was the hotel next door that used her card.

So there are two rules, one for each direction.

**Rule 1, for what comes in: check the audience (`aud`).** Your server accepts only tokens that were made for it. In 8.3 that's the line `audience=...`, and you saw it work: `for another server: refused, 401`. The token was real and valid, only not for us.

**Rule 2, for what goes out: get your own token for the next service.** How depends on what the next service needs to know:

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

Your server now has secrets of its own: the key for the review API, the password for the database. Where do you put them?

You know the general rules from other projects: not in the code, not in Git. With MCP there's one new reader in the room, and that's the **model**. Everything in its context can come out again, because somebody asks cleverly or because it simply wants to be helpful. A model can't keep a secret. So it must never get one.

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

The app hands it over as an environment variable when it starts the server (6.1). But this file lies readable on your computer. So use a key with few rights there, and don't share the file.

**A key got out?** Change it immediately at the service that made it. Deleting the message isn't enough, because you don't know who has already read it.

## 8.8 As few rights as possible

> [!IMPORTANT]
> **🎤 "How do you choose the scopes?"**
>
> *"Small and by task: read bookings, make bookings, cancel bookings. The user starts with reading. When a tool needs more, the server says which scope is missing, and the app asks the user for exactly that. I avoid one big scope like `admin` or `*`."*

When you invent the scopes for your server, the easiest solution is a single one, `full_access`. It never causes an error. That's exactly the problem with it.

The hotel's cleaning staff get a card for the rooms, not for the safe. Not because anybody thinks that they steal, but because **cards get lost**. If one is found by the wrong person, it opens rooms and no safe. So with every scope, ask: "If this token is stolen tomorrow, what can the thief do?"

| Good | Bad |
|---|---|
| `bookings:read`, `bookings:write`, `bookings:cancel` | `full_access` |
| Ask for more when it's needed ("step-up") | Ask for everything at the first login |
| Rights for a short time | A key that is valid forever |

**"Step-up" deserves a word.** When somebody really has to open the safe, they go to the reception and get the right for one day. In MCP, it goes like this: Priya's token allows reading, and she wants to cancel. The server answers `403` with `insufficient_scope` and the name of the missing scope. The app asks her "May I also cancel bookings?", gets a new token, and tries again. (`401` was "I don't know you". `403` is "I know you, but you may not do this".)

That's the rule in the specification. FastMCP does it differently: with `auth=` on a tool (8.3), the tool is hidden, and no app is asked for more rights. If you check with its `AuthMiddleware` instead, the error names the missing scope.

> [!TIP]
> **First read done.** You can explain the hotel key card, check tokens, protect data by user, and name the forbidden shortcut. Go on to Chapter 9: what attackers try.

## 8.9 How a new app introduces itself

*Later reading.*

> [!IMPORTANT]
> **🎤 "How does an MCP client register with a login service?"**
>
> *"There are three ways. Either somebody entered the app there in advance. Or with a Client ID Metadata Document: the app's ID is a web address, and the authorization server reads the app's details there. That's the recommended way for apps that nobody knows yet. The old way, Dynamic Client Registration, is deprecated."*

At a login, two strangers stand at the reception: the user **and the app**. The user proves who they are with a password. But the login service also wants to know which app is asking, because it will soon show the question "May **this app** see your bookings?"

Usually that's easy. Somebody enters the app at the login service, and it gets an ID. But MCP wants that **any** app can use **any** server, also an app that appears tomorrow. Who should enter it, and where?

| Way | How | When |
|---|---|---|
| **Pre-registration** | Somebody enters the app by hand | Both sides know each other |
| **Client ID Metadata Document** | The app's ID is an `https` address with its details | New, unknown apps. **Recommended** |
| **Dynamic Client Registration** | The app registers itself | Old. Only for login services that don't know the second way |

The second way is a clever idea: the ID is itself a web address, for example a page of the company that makes the app. The login service opens this page and reads there the app's name and the addresses where the code may be sent. Nobody has to register anything, and only the owner of the web address can write that page.

## 8.10 The whole login, step by step

*Later reading, but read it before an interview.*

> [!IMPORTANT]
> **🎤 "Walk me through the OAuth flow in MCP."**
>
> *"The app calls the server without a token and gets a 401 with an address. There it reads which login service is responsible. It introduces itself there with its client ID and opens the browser. The user logs in and agrees. The app gets a short code and exchanges it for a token, protected by PKCE. Then it repeats the call with the token."*

Let's follow Priya. She has typed the cinema's address into her app, and she asks: "Show my bookings." The app has never been here before. It knows **only this one address**. How does it find the reception?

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

Don't learn eight steps. Learn three parts: **finding the way** (1 to 4), **the person logs in** (5 and 6), **getting the token and using it** (7 and 8).

**Finding the way.** The app simply tries the door. It's closed, but this time there's a sign on it. That's what `RemoteAuthProvider` adds, and what our small server in 8.3 didn't have:

```output
HTTP/1.1 401 Unauthorized
www-authenticate: Bearer scope="bookings:read", resource_metadata="https://mcp.my-cinema.com/.well-known/oauth-protected-resource/mcp"
```

`resource_metadata` is the address of the info page. The app opens it (step 3):

```output
{
  "resource": "https://mcp.my-cinema.com/mcp",
  "authorization_servers": ["https://login.my-cinema.com"],
  "scopes_supported": ["bookings:read"],
  "bearer_methods_supported": ["header"]
}
```

There it is: the reception is at `login.my-cinema.com`.

**The person logs in.** This happens in the **browser**, on the login service's own page. So the app never sees Priya's password, and neither does your server.

**Getting the token.** Why does the browser bring back only a code, and not the token itself? Because on the way through the browser, too many could read along: the address line, the history, other programs. So something travels there that's worth little and is valid only for a short time. The app then exchanges the code for the real token directly at the login service.

**And when the token expires?** It is valid only for a short time, for example an hour. After that, your server answers `401`. If the app has a **refresh token**, it gets a new token at the login service, and the user notices nothing. If not, the user logs in again.

At the hotel: your card stops working on Friday. With your booking confirmation, the reception gives you a new one, without looking at your passport again. **The refresh token goes only to the login service,** never to your MCP server. One exception: with `OAuthProxy` (below), your server also plays the login service, so it sees refresh tokens too.

**Three protections with difficult names:**

| Name | Against what? | In simple words |
|---|---|---|
| **PKCE** | Somebody steals the code in step 6 | The app has a second half of the secret. The code alone is worthless |
| **`resource`** | A token that works everywhere | The app says for which server the token is |
| **`iss` check** | The answer comes from a false login service | The app checks who answered |

You build none of this yourself. But you should be able to say what it's for.

### Which login class in FastMCP?

It depends on your login service:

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

Everything in 8.10 depends on step 5: a person sits in front of a browser and clicks "Allow". At 3 o'clock in the night, a job wants to read the bookings for a report. Nobody is there to click.

The quick solution that you'll see in many companies: the job uses Priya's token. It works, until she leaves the company and the report stops. And until then, all the logs say that Priya works every night at 3.

So the job gets **its own identity**, like a new employee. It proves who it is directly to the login service and gets its own token, with only the rights that a report needs. There are two ways to prove it:

- **With a signed text** (recommended). Its private key never leaves the program
- **With an ID and a secret.** Easier, but the secret has to be kept safe

In OAuth, this is called the **client credentials flow**. You can hear it in the name: the credentials belong to the client, not to a user.

## 8.12 Login for a whole company

*Later reading.*

One employee, one server, one click on "Allow": fine. With 40 servers and 2,000 employees, everybody would click 40 times, and nobody would read the question any more. And when somebody leaves, who takes back the 40 permissions?

MCP has an extension for that, **Enterprise-Managed Authorization**. The decision moves from each single employee to the company:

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

- **Run on 2026-12-29 and 31** with FastMCP 4.2.12: the server from 8.3 with its six tokens (the chapter prints only the main part of the test script), the read-only switch, the failed login of a real client in 8.3, `AuthMiddleware` with a missing scope in 8.8, and the `401` answer with its info page. The outputs are real. Those in 8.10 are shortened
- **No real login service was used.** I made the tokens with a test key. Steps 3 to 7 and the refresh token in 8.10 come from the specification, and the table of login classes comes from the FastMCP docs
- **The study in 8.2:** [arXiv 2605.22333](https://arxiv.org/abs/2605.22333), 7,973 remote servers
- The hotel, the stories, the 🎤 answers and the interview questions are *added by Claude*

## Sources and further reading

- MCP specification: [Authorization](https://modelcontextprotocol.io/specification/2026-07-28/basic/authorization), [Client registration](https://modelcontextprotocol.io/specification/2026-07-28/basic/authorization/client-registration) and [Security considerations](https://modelcontextprotocol.io/specification/2026-07-28/basic/authorization/security-considerations)
- MCP docs: [Security best practices](https://modelcontextprotocol.io/docs/2026-07-28/tutorials/security/security_best_practices) (token passthrough, scopes), [OAuth client credentials](https://modelcontextprotocol.io/extensions/auth/oauth-client-credentials) and [Enterprise-managed authorization](https://modelcontextprotocol.io/extensions/auth/enterprise-managed-authorization)
- FastMCP docs: [Authentication](https://gofastmcp.com/docs/servers/auth/authentication) (which class fits), [GitHub login](https://gofastmcp.com/docs/integrations/github), [Token verification](https://gofastmcp.com/docs/servers/auth/token-verification) and [Authorization](https://gofastmcp.com/docs/servers/authorization)
