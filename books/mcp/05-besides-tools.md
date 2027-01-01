# Chapter 5: What can a server do besides tools?

*You learn to offer data and ready-made prompts, to ask the user a question in the middle of a tool, and to judge which newer and older parts of MCP you need.*

> [!NOTE]
> **How to read this chapter**
> - You need Chapters 1 to 4, above all the messages from [3.1](03-one-tool-call.md) and the safe repeat from [4.7](04-good-tools.md)
> - The chapter has six sections. The longest and most important one is 5.4: a tool that asks the user
> - If you have little time, read 5.1 and 5.4. Read 5.5 and 5.6 before an interview: old answers are common there

## 5.1 Tool, resource or prompt?

> [!IMPORTANT]
> **🎤 "What can an MCP server offer, and who decides about each part?"**
>
> Three things: tools, resources and prompts. The difference is who decides.
>
> - The model decides to call a tool.
> - The app decides which resource goes into the conversation.
> - And the user picks a prompt, for example with a slash command.
> - In practice I put everything important into tools, because not every app reads resources or shows prompts.

**The problem.** Your shop has return rules. The assistant needs them often. Do you write a tool `get_return_rules`? Or is this one of those "resources"? And the text that your support team pastes into the chat every morning, is that a prompt? All three are possible, and all three would somehow work. **The best choice depends on who should start it: the model, the app or the user.**

**An everyday example.** Think of a team meeting. A new colleague sits in it and is supposed to help.

- During the talk, the colleague decides: "I'll check the stock in the warehouse." Nobody ordered this step. They found it useful
- The person who runs the meeting lays a folder with papers on the table. The colleague didn't ask for it. It is just there
- You say to the colleague: "Today we use the agenda for complaints." You picked it from a list of ready agendas

**Now the technical part.** The specification describes the three parts by asking who is in control:

- **Tool:** the **model** decides. It sees the list of tools and asks for a call. You know this from Chapters 1 to 4
- **Resource:** the **app** decides. A resource is data to read. The app can show a list to the user, search in it, or put something into the conversation by its own rules
- **Prompt:** the **user** decides. A prompt is a ready-made message with a few blanks to fill in. Many people know the form: you type `/` and pick a command

"Decides" means: who starts it. It doesn't mean who wrote it. You, the author of the server, write all three.

There is a second difference. A tool may change something: cancel an order, send an email. A resource only gives data. Reading it should not change anything.

Three questions help you to choose:

1. **Does it do something, or does the model have to work out the inputs?** Then it is a tool
2. **Is it a text or data with a fixed address, and would a person want to attach it to a chat?** Then it can be a resource
3. **Is it an instruction that people type again and again?** Then it can be a prompt

For our shop:

- `cancel_order`: a tool, because it changes something
- The return rules: a resource. *And* a tool, as you will see in a moment
- "Answer a complaint about order A17 politely": a prompt

**How the example fits.** The check in the warehouse is the tool call: the colleague is the model, and it was their own idea. The folder is the resource: the app puts it on the table. The agenda is the prompt: you pick it. The example is weak at one point: a model can't walk to the warehouse. It only asks for the call, and the app carries it out ([1.2](01-what-is-mcp.md)).

**The limit.** The specification says who *should* be in control. It doesn't force an app to build it like this. Claude Code is a good example: the user can attach a resource with `@`, and in addition the app gives the model tools to list and read resources. So there, the model can decide, too.

And many apps don't use everything. The analytics company Amplitude writes about its own server: "only one in ten users is on a client that reads resources." Those are the numbers of one company, but the lesson is useful: **what the model must know in every app belongs in a tool.** Resources and prompts come on top.

The servers are not further along. On 30 November 2026, a project called Serverdex asked the online servers from the official registry, a public list of MCP servers. 10,139 answered: 99.97 % said tools, 45 % resources, 39 % prompts. The real numbers are probably lower, because a server can announce something that it doesn't have (you saw it in [3.2](03-one-tool-call.md)).

## 5.2 How do I offer data to read?

> [!IMPORTANT]
> **🎤 "What is a resource, and what do you do when the data gets old?"**
>
> A resource is data that a server offers under a fixed address, a URI.
>
> - The client can list the addresses and read one.
> - Two things help against old data. The server says how long an answer may be kept.
> - And a client can listen for a message that a resource has changed. That message contains only the address, so the client reads again.
> - For important facts, my tool checks the data again when it acts.

**The problem.** Last week, the shop changed its return time from 30 to 14 days. The assistant still tells customers "30 days". Your file is correct. But the app read it yesterday and works with its copy.

**An everyday example.** You take a photo of the timetable at your bus stop. The photo is handy: no walk to the stop each time. In December the times change, and your photo doesn't know it. Two things would help. On the timetable stands "valid until 12 December". Or the bus company sends you a message: "Line 7 has a new timetable." Then you still have to look at the new one yourself.

**Now the technical part.** First we offer the data. The function carries `@mcp.resource` and an address:

```python
RULES = "Return within 30 days."

@mcp.resource(
    "shop://return-rules",
    mime_type="text/markdown",
)
def return_rules() -> str:
    """The return rules of the shop."""
    return RULES
```

- **`shop://return-rules`** is the address, a **URI**. It looks like a web address, but no browser can open it. `shop` is a name that I made up. The specification says that `https://` should be used only if the client can load the page from the web by itself. For everything else you take another name, and your own is fine
- **`mime_type`** says what kind of data it is. Here: text with Markdown
- **The function runs only when somebody reads** the address, not when the server starts

The client asks with `resources/list` what there is. The answer for our resource:

```output
{
  "name": "return_rules",
  "uri": "shop://return-rules",
  "description":
    "The return rules of the shop.",
  "mimeType": "text/markdown"
}
```

(I left out a technical field of FastMCP.) You see only the label, not the content. The content comes when the client sends `resources/read` with the address. This is the important part of the answer:

```output
"ttlMs": 0,
"cacheScope": "private",
"contents": [
  {
    "uri": "shop://return-rules",
    "mimeType": "text/markdown",
    "text": "Return within 30 days."
  }
]
```

`contents` is a list, because one address can bring several parts. Pictures and other files are possible, too: then `blob` stands there instead of `text`, with the file written as letters (base64). The first two lines are about old data. We come to them in a moment.

### One address for many products

You don't want to write one function for each of your 5,000 products. So you put a blank into the address:

```python
@mcp.resource(
    "shop://products/{product_id}",
    mime_type="application/json",
)
def product(product_id: str) -> str:
    """Name and price of a product."""
    p = PRODUCTS.get(product_id)
    if p is None:
        raise ResourceError(
            f"No {product_id} here.")
    return json.dumps(p)
```

`ResourceError` is for resources what `ToolError` is for tools ([4.6](04-good-tools.md)): the client gets exactly this text. It comes from `fastmcp.exceptions`.

This is a **resource template**. If the client reads `shop://products/P2`, the function gets `product_id="P2"` and answers:

```output
{"name": "Headphones", "price": 120.0}
```

Two things surprise people here:

- **The template is not in `resources/list`.** It has its own list, `resources/templates/list`. So a client doesn't see 5,000 products. It sees one address with a blank and must know from somewhere that `P2` exists, for example from a tool. In [4.4](04-good-tools.md) a tool returned a `resource_link`. That is the elegant way: the tool finds the product and hands over the address
- **The value in the blank comes from outside.** Treat it like any input. If your function opens a file with it, somebody can try `../secret`. FastMCP refuses such values by default, before your function runs. In my test, the client got only `Resource not found` and the address that it had asked for. But this check looks only at the value. If you open files, also check that the final path is inside your folder. And whether *this user* may see *this product* is something your function must check itself. How you know the user is a topic for Chapter 8

### Resource or search?

For many texts, build a search tool.

- A client can list resources and read one of them by its address. The protocol has no request such as "find the text that fits this question".
- So 20,000 wiki pages as resources help a model little when it is looking for an answer, unless the app builds its own search over them. You can't count on that.
- The search tool finds the few texts that fit and returns them, or links to them.

### Old data

**Help number one: say how long the answer is good.** That is `ttlMs` in the answer above, the time in milliseconds. `0` means: treat this as old at once. FastMCP sends 0 if you say nothing. For data that changes rarely, you set a time for the whole server, in seconds:

```python
mcp = FastMCP("Shop", cache_ttl=300)
```

Now an answer says `"ttlMs": 300000`, five minutes. **`cacheScope`** says for whom the copy is good. `private` means: only for the same login. `public` means: a program in between may give the same copy to everybody. Never write `public` on data that belongs to one customer.

Careful, this time is no promise: you may change the rules after one minute, and then a client has the old text for up to four more minutes. And it is no order: a client may ask earlier. When I tested the client of FastMCP, it read a resource fresh each time, although the server allowed two seconds. It can keep the *lists*, if you switch that on.

**Help number two: send a message.** A client can say: "Tell me when this address changes." For this it opens a request that stays open, `subscriptions/listen`, and names the addresses. Your part is one line in the function that saves the new rules:

```python
async def save_rules(text: str):
    global RULES
    RULES = text
    await mcp.notify_resource_updated(
        "shop://return-rules")
```

I tried it. My client listened. First I changed the text without the last line, then with it:

```output
changed, but no message sent:
  nothing arrives
after notify_resource_updated:
  ResourceUpdated(
    uri='shop://return-rules')
client reads again:
  Return within 14 days.
```

The first two lines are the trap: **FastMCP doesn't notice that your data changed.** You must send the message. If another program changes them, your server learns nothing about it. Then the server must look from time to time itself, or you choose a short `ttlMs`. And look at what arrives: only the address, not the new text. The client has to read again.

If the connection breaks, the messages of that time are gone. So a client should read again after every new connection.

Two small things for later. The same open request can also tell a client that a *list* has changed, for example because there is a new prompt. And in 3.2 you saw `"subscribe": true` in what the server can do. Today it means: this server can send update messages. The old request `resources/subscribe`, from before July 2026, is gone.

**How the example fits.** The timetable at the stop is the resource, your photo is the copy in the app. "Valid until" is `ttlMs`. The message about line 7 is the update message: it says *that* something changed, not *what*. One difference: a printed "valid until" is normally kept. A `ttlMs` is only a good guess.

**The limit.** Even a perfect resource doesn't change a chat that is already running.

- What the model has read stands in the conversation. If the app doesn't put in the new text, the model goes on with the old one.
- So for facts that decide about money, such as a price or a return time, don't trust the conversation. Let the *tool* check them again when it acts.
- A tool `start_return` looks at the current rules itself.

And as you know from 5.1: not every app reads resources. My advice is to write the data once and offer it twice:

```python
@mcp.tool
def get_return_rules() -> str:
    """Get the return rules of the
    shop: time limit, exceptions."""
    return RULES
```

Amplitude does the same with its instructions: one way as a resource, and one through a normal tool.

## 5.3 How do I offer ready-made prompts?

> [!IMPORTANT]
> **🎤 "What is an MCP prompt, and when do you use one?"**
>
> A prompt is a ready-made message with blanks that the server offers and the user picks, in some apps as a slash command.
>
> - I use it for tasks that a team does again and again in the same way.
> - The client sends the values, the server returns the finished text, and the app puts it into the conversation.
> - It is only text: it can't force the model to follow it. So rules that must hold belong in the tools.

**The problem.** Ten people in your support team answer complaints. Each of them writes other instructions to the AI. One forgets to say "don't promise a refund", and the draft promises one. You want one good text that all use, and you want to improve it in one place.

**An everyday example.** A washing machine has programs: "Wool", "Sport", "Quick". The maker thought about water, time and speed. You turn the knob, perhaps set the temperature, and press start. You didn't invent the program, but *you* chose it. The machine doesn't start "Wool" by itself.

**Now the technical part.** A prompt is a function that returns text:

```python
@mcp.prompt
def answer_complaint(
    order_id: str,
    tone: str = "friendly",
) -> str:
    """Draft a reply to a complaint
    about one order."""
    return (
        f"Look up order {order_id}. "
        "Read the return rules. "
        f"Then draft a {tone} reply. "
        "Don't promise a refund. "
        "Show me the draft and "
        "send nothing."
    )
```

With `prompts/list`, the client sees the name, the description and the blanks:

```output
{
  "name": "answer_complaint",
  "description": "Draft a reply to a
    complaint about one order.",
  "arguments": [
    { "name": "order_id",
      "required": true },
    { "name": "tone",
      "required": false }
  ]
}
```

(Shortened by one technical field. The real description contains a line break, written as `\n`, because my docstring has two lines.) `tone` isn't required, because it has a default value. Now a user picks the prompt and fills in the blanks. The client sends `prompts/get` with the values, and the server answers with a finished message:

```output
"messages": [
  {
    "role": "user",
    "content": {
      "type": "text",
      "text": "Look up order A17.
        Read the return rules. Then
        draft a formal reply. Don't
        promise a refund. Show me the
        draft and send nothing."
    }
  }
]
```

(I broke the long text so that it fits here.)

Look at `"role": "user"`. The text goes into the conversation as if the user had typed it. Nothing has happened yet: no order was looked up. Only now the model reads the text and starts to call tools.

In Claude Code, a prompt becomes a command. If the server is called `shop`, the user types:

```text
/mcp__shop__answer_complaint A17 formal
```

The values come after the name, with spaces between them.

### Suggestions while typing

Which tones exist? The user can't know. For this there are suggestions, in MCP called **completion**. The app sends what the user has typed so far, and the server answers with values that fit:

```python
TONES = ["friendly", "formal", "short"]

@mcp.completion
def suggest(ref, argument, context):
    if argument.name == "tone":
        return [
            t for t in TONES
            if t.startswith(
                argument.value)
        ]
    return None
```

When I sent the letter `f`, this came back:

```output
{ "values": ["friendly", "formal"] }
```

A server has one such function in FastMCP, for all prompts and templates. `ref` says which one is meant, and `context` carries the values that are already filled in. Suggest only what this user may see: a list of order numbers tells something about your customers.

A suggestion is no check. The user can still type `angry`. If only three values are allowed, your prompt function must refuse the others. And don't expect too much: in the count from 5.1, only 1.5 % of the servers offered suggestions.

**How the example fits.** You are the maker of the machine and write the program. The user turns the knob. The temperature is the argument `tone`. One thing is different, and it matters: a washing machine follows its program exactly. A model reads the text and *usually* follows it.

**The limit.** What does a prompt guarantee? Only that everybody who picks it starts with the same text. "Don't promise a refund" in a prompt is a request, not a lock. If a refund needs a yes, build the check into the refund tool. In addition, the user can change the text or not use the prompt at all.

Some apps show only tools. Then your prompts are invisible. So it helps to know all the places where an instruction can stand:

- **How to use one tool:** in its description ([4.1](04-good-tools.md)). This is the safest place, because the model needs it for every call
- **How the tools work together:** in the server's `instructions` ([3.2](03-one-tool-call.md)). Not every app shows them to the model, so put in only what helps, not what is necessary
- **A task that a user starts:** in a prompt
- **A long instruction with files:** in a **skill**, see 5.6. Only some apps can do that
- **A rule that must hold:** in the code of the tool

Before you write ten prompts, look at which app your users really have and try one prompt there.

## 5.4 How can a tool ask the user something?

> [!IMPORTANT]
> **🎤 "How does elicitation work in the current version of MCP?"**
>
> Elicitation means that a tool asks the user for something.
>
> - The tool doesn't wait. It returns `input_required` with a question.
> - The app asks the user and calls the same tool again, with the answer. The specification calls this multi round-trip requests.
> - The function runs again from the top, so I must not change anything before I ask.
> - And only an accept counts: decline and cancel mean no.
>
> **If they ask further:**
>
> - What the tool must remember travels through the client as `requestState`, so it must be protected.
> - And for passwords I send a link to a web page, never a form.

**The problem.** The user writes: "Cancel my order." The model calls `cancel_order("A17")`. But the order costs 120 euros, and perhaps the user meant another one. You want a clear yes from a person before something is lost. A sentence such as "Ask the user first" in the description isn't enough: the model can forget it. The question must come from your code.

**"But the app already asks!"** Yes, many apps do. In [2.3](02-first-server.md) you saw the window *may I run this tool?* That is something else:

- **The window belongs to the app.** The app decides whether it appears, and the user can often switch it off. It shows the name of the tool and the inputs, here `A17`
- **The question belongs to your tool.** It comes from your code, and it can say what only the server knows: this order costs 120 euros

So a user may see both. For a harmless tool the window is enough. For something expensive I want the question, because I don't know what the app does. In your own agent there may be no window at all.

**An everyday example.** You bring a chair back to a very large furniture shop. There are ten service desks.

At desk 3, the clerk looks at your chair and says: "You get 120 euros back, but only as a voucher. Is that all right? Please think about it."

You get a slip with a stamp: *chair, 120 euros, voucher, valid today*. The clerk doesn't wait for you and forgets you at once. You drink a coffee, and then you go to desk 8 with the chair, the slip and your answer.

The clerk there has never seen you. But the slip has everything, and the stamp shows that nobody changed the numbers.

**Now the technical part.** The name for this is **elicitation**: a tool asks the user for something. In the version from July 2026, one question needs two calls:

```mermaid
sequenceDiagram
    participant A as App
    participant S as Server
    Note over A: model picks the tool
    A->>S: cancel_order A17
    S->>A: question + state
    Note over A: user says yes
    A->>S: same call + yes + state
    S->>A: A17 is cancelled
```

*The model asks for the first call. The second one comes from the app alone.*

1. The app calls the tool. The tool finds out that it needs an answer. It **ends** with the result `input_required`. The question is in it
2. The app shows the question to the user
3. The app calls **the same tool with the same inputs again**, and adds the answer
4. The function runs **from the top**, finds the answer and goes on

The specification calls this pattern **multi round-trip requests**, short MRTR. "Multi", because a tool may ask again. Then there is a third call, and so on.

Between the two calls, nothing waits in your server. No open connection, no stopped function. That is why another copy of your server can take the second call. What the copies must share for this is a topic for Chapter 7. Before July 2026 it was different: the first call stayed open, and the function really waited in the middle, in one process.

Tools are not alone here. A prompt and a resource may ask the user in the same way.

### The tool

First the tool itself. It uses two small helpers, `ask` and `said_yes`. You see them right after it:

```python
@mcp.tool
async def cancel_order(
    order_id: str, ctx: Context
) -> str | InputRequiredResult:
    """Cancel an open order.
    Asks the user before it cancels."""
    order = ORDERS.get(order_id)
    if order is None:
        raise ToolError(
            f"No order {order_id}. Ask "
            "the user for the number.")
    if order["status"] != "open":
        status = order["status"]
        return f"Already {status}."

    total = str(order["total"])
    question = (
        f"Cancel {order_id} for "
        f"{total} euros?"
    )

    if ctx.request_state is None:
        return ask(question, total)
    if not said_yes(ctx):
        return (
            "Not cancelled. The user "
            "didn't say yes. Don't try "
            "again on your own."
        )
    if ctx.request_state != total:
        new = "The total changed. "
        new += question
        return ask(new, total)

    order["status"] = "cancelled"
    return f"{order_id} is cancelled."
```

`ctx` is the **context** of this call. FastMCP hands it in. The model doesn't see it: in the input schema there is only `order_id`. I kept the tool short: the `reason` and the pattern for the order number from [4.1](04-good-tools.md) are missing here. And `async` isn't necessary in this tool. Chapter 6 explains when you need it.

Read the function twice, once for each call.

**First call.** The order exists and is open. `ctx.request_state` is `None`, so nobody has been asked yet. The tool ends with the question and keeps the total, 120, as the state.

**Second call.** Everything runs from the top. The order is looked up again.

- Now there is a state, so the tool looks at the answer.
- If it wasn't a yes, nothing is cancelled, and the text tells the model not to try again. Without this sentence, the model might call the tool once more, and the user gets the same question.
- If it was a yes and the total is still 120, the order is cancelled.

**And a third call?** Perhaps somebody adds a product to the order while the user is thinking. Then the user has said yes to 120 euros, but the order costs 150 now. A yes to the old amount isn't a yes to the new one. So the tool asks again, with the new total as the state.

### The question

The first helper builds the question. It looks long, but it is only a form in a box in a box:

```python
from fastmcp import FastMCP, Context
from mcp.types import (
    ElicitRequest,
    ElicitRequestFormParams,
    InputRequiredResult,
)

def ask(message, total):
    sure = {
        "type": "boolean",
        "title": "Yes, cancel it",
    }
    form = ElicitRequestFormParams(
        message=message,
        requested_schema={
            "type": "object",
            "properties": {
                "sure": sure
            },
            "required": ["sure"],
        },
    )
    return InputRequiredResult(
        result_type="input_required",
        input_requests={
            f"confirm-{total}":
            ElicitRequest(params=form)
        },
        request_state=total,
    )
```

- **`message`** is the sentence that the user reads
- **`requested_schema`** describes the form. Here it has one field, a yes/no box. A form can only be simple: text, numbers, yes/no and lists to choose from. No objects inside objects
- **`confirm-120`** is a name that I give to the question. The answer comes back under the same name. Why is the amount in the name? So that a yes to 120 euros can never be taken as a yes to 150. In a moment you see that this matters
- **`request_state`** is the slip from the furniture shop: what the tool wants to know again in the second call. Here it is the total. FastMCP encrypts it on the way out and decrypts it on the way in, so the tool simply reads `120`

You need more than one answer? Put several questions into `input_requests`. If the second question depends on the first answer, ask one after the other, and write the earlier answer into the state.

### The answer

The second helper looks at the answer:

```python
def accepted(ctx, name):
    answers = ctx.input_responses or {}
    a = answers.get(name)
    if a and a.action == "accept":
        return a
    return None

def said_yes(ctx):
    old = ctx.request_state
    a = accepted(ctx, f"confirm-{old}")
    if a is None:
        return False
    values = a.content or {}
    return values.get("sure") is True
```

Why so much for a yes? Because there are three actions, and only one of them can be a yes:

- **`accept`:** the user sent the form. The values are in `content`. But perhaps the user sent it without a tick in the box "Yes, cancel it"
- **`decline`:** the user refused, for example with a button "Decline"
- **`cancel`:** the user closed the window without a decision. Careful with the word: it means that the *question* was cancelled, not the order

Only `accept` *with* the tick counts.

### What goes over the line

This is the answer of the server to the first call:

```output
"resultType": "input_required",
"inputRequests": {
  "confirm-120": {
    "method": "elicitation/create",
    "params": {
      "message":
        "Cancel A17 for 120 euros?",
      "mode": "form",
      "requestedSchema": { … }
    }
  }
},
"requestState": "v1.COWR_bOQqGj29…"
```

(I left out the schema, which is the one from above, and most of the long state.) `elicitation/create` looks like a request from the server. But it is only a part of the answer: the server says what it needs, and the client decides what to do.

The second call has a new `id` and the same tool with the same inputs:

```output
"name": "cancel_order",
"arguments": { "order_id": "A17" },
"inputResponses": {
  "confirm-120": {
    "action": "accept",
    "content": { "sure": true }
  }
},
"requestState": "v1.COWR_bOQqGj29…"
```

Two fields are new: `inputResponses` with the answer, and `requestState`, which comes back exactly as it was. The model did nothing for this second call. The *app* sends it. The model sees one tool call and one result.

I played all the cases with a test client:

```output
yes            A17 is cancelled.   2
box empty      Not cancelled. …    2
decline        Not cancelled. …    2
cancel         Not cancelled. …    2
total changed  A17 is cancelled.   3
```

The number at the end says how often the function ran. In the last case, the user was asked twice: "Cancel A17 for 120 euros?" and then "The total changed. Cancel A17 for 150 euros?"

**That is the core of this section.** The rest shows what can go wrong, and how to ask for a payment. If you are tired, this is a good place for a break.

### The same tool in a LangChain agent

Perhaps you know `interrupt()` from LangGraph, which pauses an agent until a person answers. In LangChain, the `MCPAdapter` turns the question of a tool into such a pause. I tried it with our tool: the agent stopped, I gave the yes, and the order was cancelled.

But there is a trap. When the agent goes on, the adapter doesn't send the second call. It starts **from the first call again**, gets the question once more, and then gives your stored answer to it. If the order costs 150 euros by then, the question is a new one, but the answer is the old yes.

My first version of the tool had the simple name `confirm` for each question. The user had seen 120 euros, the total became 150 during the pause, and the order was cancelled without a new question. With the amount in the name, the same test ended differently: the adapter found no answer for `confirm-150` and stopped with an error. Nothing was cancelled. So put what the user agrees to into the name of the question.

Chapter 10 comes back to MCP in your own agent.

### Mistake 1: something happens before the question

"Runs from the top" is the sentence to remember. I built a wrong tool that sends an email first and asks then. One call by the model, one yes from the user:

```output
test client:      2 emails
LangChain agent:  3 emails
```

The third one comes from the restart that you just saw.

So before the question, only read and check. Everything with an effect comes after the yes.

- And because a client can repeat the second call, too, the rules from [4.7](04-good-tools.md) still hold. Our tool has a simple protection: it looks at the status, and a cancelled order isn't open any more.
- In a real database, both checks (still open? still the same total?) and the change must be one step, so that nothing can come in between.
- For payments you need the table from 4.7.

### Mistake 2: trusting the state

The state goes through the user's app. Somebody could change it.

- In our tool that brings little, because it reads the total from the database and only compares.
- But imagine a refund tool that writes the amount into the state and pays out what comes back. Then somebody turns 120 into 1,200.
- The specification says: a server must treat it as if an attacker had written it. If it plays a role for rights or for your business logic, it must be protected, and a changed state must be refused.

FastMCP does this for you. It encrypts the state, and the result is the long text `v1.COWR…`. I tried to trick it:

- **I changed three letters:** refused
- **I used the state for another order:** refused. The state belongs to one tool with exactly these inputs
- **I waited longer than allowed:** refused. The normal time is 10 minutes
- **I sent the state to another server process:** refused, because each process makes its own key when it starts

The client always gets the same text, `Invalid or expired requestState`. The true reason stands only in the log of the server. This call has failed. Somebody must start again, the user or sometimes the model, and then the tool begins with the question.

So if your server runs online in several copies, all of them need the same key. FastMCP has the setting `request_state_security` for it, and with the same key my second process accepted the state. More on this in Chapter 7.

What the encryption doesn't do:

- **It doesn't make the state single-use.** Within ten minutes, the same yes can be sent twice. Your own check must catch that, as above
- **Without a login, it doesn't tie the state to a person.** Then the server doesn't know who is calling. With a login, FastMCP writes the user into the state, if the login says who the user is and not only which app is calling. In my test with two users, Ben sent the state that belonged to Anna, and the server refused it. The login is a topic for Chapter 8

There is one more trick. A client can send an answer to a question that you never asked: `inputResponses` in the very first call, with a yes in it. Our tool isn't fooled. It looks at the *state* first, and there is none. So it asks. If your tool looks only at the answers, it takes the invented yes.

### Mistake 3: a password in a form

A form goes through the app. The app sees every value and could write it into a log. So the specification says clearly: a server must not ask for passwords, API keys or payment data in a form. For this there is the second kind of question, the **URL mode**. The tool sends a link:

```python
from mcp.types import (
    ElicitRequestURLParams,
)

def pay_link(order_id):
    page = ElicitRequestURLParams(
        mode="url",
        message=f"Pay {order_id} "
                "on our web page.",
        url="https://shop.example"
            f"/pay/{order_id}",
    )
    return InputRequiredResult(
        result_type="input_required",
        input_requests={
            "pay": ElicitRequest(
                params=page)
        },
        request_state="link sent",
    )
```

You know the idea from the supermarket: you type your PIN into the card terminal. The cashier doesn't see it. They only learn whether the payment worked.

The app shows the full address and asks before it opens it. The user types the secret on your page, in the browser. The app and the model never see it.

One detail causes real errors. In URL mode, **`accept` means only "I agree to open the page"**. It doesn't mean "I have paid". So the tool must look into its own database, and it does that first:

```python
@mcp.tool
async def pay_order(
    order_id: str, ctx: Context
) -> str | InputRequiredResult:
    """Let the user pay an order
    on our web page."""
    if order_id not in ORDERS:
        raise ToolError(
            f"No order {order_id}.")
    if order_id in PAID:
        return f"{order_id} is paid."
    if ctx.request_state is None:
        return pay_link(order_id)
    if accepted(ctx, "pay") is None:
        return ("Not paid. The user "
                "didn't open the page.")
    return (
        f"{order_id} is not paid yet. "
        "Ask the user to pay on the "
        "page. When they say it is "
        "done, call this tool again."
    )
```

The first check isn't only for politeness: the order number goes into the link, and it comes from the model. Never put unchecked text into a link. (Whether the order belongs to *this* user must be checked, too. That needs a login, Chapter 8.)

`PAID` stands for your database. Your web page writes into it when the money has arrived. In my test, the user agreed to open the page, but hadn't paid yet. Follow the calls:

1. **The model calls `pay_order`.** A17 isn't paid, and there is no state. The user gets the link
2. **The app calls again**, because the user agreed. In my test this came at once, so the payment wasn't there yet, and the model got the text "A17 is not paid yet. …" Some apps wait until the user says that they are done. Then this call already finds the payment
3. **The user pays and writes "done".** Now the *model* calls the tool, as a completely new call without a state. The tool looks into the database first and says `A17 is paid.`

If the user writes "done" but hasn't paid, the new call sends the link once more. That is what we want.

### Whose link is it?

It belongs only to the person who asked in the chat, and your page must check that. The link must also contain no secrets or personal data, and it must not log anybody in. Why the check? Because there is an attack that you should know. Think of a page where a user connects their calendar to your server:

1. Ben starts the tool in *his* chat and gets a link
2. He doesn't open it. He sends it to Anna: "Can you quickly click here?"
3. Anna opens it, logs in and agrees
4. Your server thinks that the answer belongs to Ben's chat. Now Ben can read Anna's calendar

The protection: your page checks that the person in the browser is the same person who asked in the chat. Chapters 8 and 9 show how.

URL mode is *not* the login to your own MCP server. That login has its own way (Chapter 8).

### When the app can't ask

In [3.2](03-one-tool-call.md) you saw that the client says in each request what it can do. If `elicitation` is missing there, a server must not send a question. In FastMCP, my tool then failed with the error `-32021`, and nothing was cancelled:

```output
This request needs input the client
did not declare support for:
elicitation
```

That is safe, but not friendly. You can look first and say something useful. A small helper looks at what the client can do:

```python
def can_ask(ctx):
    s = ctx.session
    caps = s.client_capabilities
    return bool(
        caps and caps.elicitation)
```

(`ctx.session` is only a name in FastMCP. The session from old MCP versions isn't coming back.) In `cancel_order`, the check goes into the first call, before the question:

```python
    if ctx.request_state is None:
        if not can_ask(ctx):
            return (
                "This app can't ask "
                "the user. Nothing was "
                "cancelled. They can "
                "cancel on the page "
                "shop.example/orders."
            )
        return ask(question, total)
```

Forms and links are two separate abilities, `form` and `url`. An app may have only one of them. So before you send a link, look at `caps.elicitation.url` as well. If you forget it, nothing bad happens: FastMCP refuses to send the question, with the error from above.

Which apps can ask? Claude Code and VS Code with Copilot, for example. Their pages say that they support both, forms and links. On some older connections, Claude Code offers only forms.

**Never go on without the yes** only because the app can't ask. This isn't a made-up danger. The MongoDB server says in its description: "If the client does not support elicitation, the tool will execute without confirmation." There it is documented, and you can decide with open eyes. In your own server, I would always choose no.

A tempting way around it is an input `confirmed: bool` that the model sets to true "after it has asked". But then the model says yes, not the user.

- A study from November 2026 tested this with a tool that deletes a note. The user had asked for the deletion, but the tool wanted a confirmation first.
- Six programs ran without a person who could answer. In five of them, the model simply set the field to true, and the note was gone.
- The sixth refused the call.

And old apps? The way with two calls needs the version from July 2026.

- With an old connection, our tool fails with a clear error, and nothing is cancelled. This happens even if the old app can ask, because it asks in the old way.
- You see it in the Inspector from Chapter 2, too: it starts in the old way, so for this tool it needs `--protocol-era modern` ([2.2](02-first-server.md)).
- FastMCP has another way for old connections, `await ctx.elicit(…)`. Chapter 7 is about different apps.

**How the example fits.** The furniture shop is the server, the desks are its copies. "Please think about it" is `input_required`. The slip is `requestState`, and the stamp is the encryption. That you bring the chair again to desk 8 is the second call with the same inputs. And "valid today" is the ten minutes. The difference: you can read your slip. The state from FastMCP can't be read by the client.

**The limit.** Your server gets "accept" and "sure: true". It doesn't get proof that a person clicked. In Claude Code, for example, a user can set up a small program (a hook) that answers such questions automatically. And a self-written client can send any answer it likes. For later questions, write into your own log which order it was, what was asked, which answer came and when, and with a login also who it was.

So elicitation protects an honest user against mistakes. It doesn't protect you against somebody who *wants* to cheat. For that you need rights: who may cancel which order, checked in the server at each call (Chapter 8). And if a *second* person must agree, for example a manager, a form in the chat is the wrong place. Chapter 9 shows approvals that wait.

Also ask rarely. Whoever has to click "yes" ten times a day doesn't read the eleventh question. Ask before things that are expensive or can't be undone, and put the facts into the question: *which* order, *how much*.

## 5.5 What are sampling, roots and logging?

> [!IMPORTANT]
> **🎤 "Explain sampling and roots."**
>
> - With sampling, a server could ask the client's model to write something, so the server didn't need its own API key.
> - With roots, the client told the server which folders matter.
> - Both are deprecated since the version of July 2026, together with the log messages to the client. They are still in the specification, but new servers shouldn't use them.
> - Instead, a server calls an LLM provider directly, gets paths as tool inputs or settings, and writes logs to stderr or with OpenTelemetry.

**The problem.** You read an article about MCP from 2025, and it praises sampling. You copy the code, and FastMCP 4 says that the function doesn't exist. Or an interviewer asks about it. You should know what it was, why you see it everywhere, and what is true today.

**An everyday example.** A painter comes to your flat. Three things are practical:

- They plug their machine into *your* socket. You pay for the electricity
- You tell them at the start: "Please only the kitchen and the hall"
- While they work, they call through the flat: "First coat is done!"

**Now the technical part.**

**Sampling: the server borrows the client's model.**

- Say your server has a tool that sums up a long complaint. For that it needs an LLM. With sampling, it sent the text to the client, the client asked *its* model, and the answer went back.
- The good part: no key and no bill for the server.
- The specification wanted a person to be able to look at such a request and refuse it.
- What to use now: your server calls an LLM provider directly, with its own key.
- Often there is a simpler way: return the data and let the model in the app do the summary. It reads the result anyway.

**Roots: the client names the folders.** An editor told the server: "The user is working in this folder." Important: it was only information. The protocol never stopped a server from reading other folders. What to use now: a path as a tool input, a resource address, or a setting when the server starts. For a real barrier, you need the operating system or a container.

**Logging: messages to the client.** The server could send lines such as "loading page 3" to the client. What to use now: a local server writes to **stderr**, the second output channel that you know from [2.1](02-first-server.md). For servers online there is **OpenTelemetry**, a common standard for logs and measurements. Chapter 11 comes back to it.

The state on 31 December 2026:

- All three are **deprecated** since the version 2026-07-28. That means: they still belong to the specification, but new programs should not use them, and old ones should change
- Why? The proposal gives three kinds of reasons: few programs used them, there are other ways, and they made work for everybody who builds a client or a server. The core of MCP should stay small
- They can be removed at the earliest in the first version that comes out on or after 28 July 2027. "Can" is the right word: the removal must be decided
- FastMCP 4 has removed the short functions `ctx.sample()` and `ctx.list_roots()`. A server could still ask for both with `input_required`, as in 5.4, but a new server shouldn't. `ctx.info()` for log messages still works, with a warning

**How the example fits.** Your socket is sampling: the server uses *your* model, and you pay. "Only the kitchen and the hall" is roots: a request, and no door is locked. The calls through the flat are logging. Today, the painter brings their own power, the rooms stand in the order, and notes go into their own work book.

**The limit.** "Deprecated" doesn't mean "dead tomorrow". Apps can support these features for years. The Azure server from Microsoft, for example, describes sampling as a help when a command was wrong. If you look after an old server, you don't have to panic. But plan the change, and don't build anything new on it.

Don't mix up two things that sound alike: **elicitation is not deprecated.** Sampling asks the client's *model*. Elicitation asks the *user*. For elicitation only the way changed: before, the server sent a request, and now the tool ends with `input_required`.

## 5.6 What are extensions?

> [!IMPORTANT]
> **🎤 "What are MCP extensions?"**
>
> Extensions are optional additions that don't belong to the core of MCP.
>
> - Each has a name, and it works only if both the client and the server announce it.
> - For example, with Apps a tool can show a small page in the chat, and with Tasks a long job returns an ID, and the client asks from time to time whether it is done. There are also Skills and Events.
> - Support differs a lot from app to app. So I check the app first, and my tool must also give a useful answer without the extension.

**The problem.** You see a demo: in the chat, a map appears, and one can click on it. You want that for your shop. You build it, and in your colleague's app there is only text. Did you make a mistake? Probably not. Their app doesn't know this addition.

**An everyday example.** Some phones can be charged without a cable, on a flat plate. It works only if the phone *and* the plate can do it. If one of them can't, you take the cable. So you always have a cable with you. Nobody would build a phone that can be charged *only* on the plate, as long as many people have none.

**Now the technical part.** An **extension** is an official or private addition to MCP. It has a name such as `io.modelcontextprotocol/tasks`. Client and server write this name into their capabilities, under `extensions`. Only if it stands on both sides, they use it. Otherwise it should go the normal way. If a server can't work without the extension at all, it may also refuse with an error.

Official extensions grow in three steps:

- **Experimental:** can change or disappear at any time
- **Beta:** you may really use it. Breaking changes should be rare and are written down
- **Stable:** changes only together with a new version of the protocol

These four you should know. There are more, for example two for logins (Chapter 8).

### Apps: a small page in the chat

*Name: `io.modelcontextprotocol/ui`. Stable.*

A tool points to a resource with an HTML page. The app shows this page in the chat, in a closed frame (a *sandbox*), so that it can't get at the rest of the app. In the page the user can sort, filter or click on a map, and the page can call tools again.

```python
PAGE = "ui://shop/sales.html"

@mcp.tool(
    app=AppConfig(resource_uri=PAGE))
def sales_by_month(year: int) -> str:
    """Show the sales of one year."""
    return "Jan 310, Feb 290"

@mcp.resource(PAGE)
def sales_page() -> str:
    return "<html>…</html>"
```

`AppConfig` comes from `fastmcp.apps`. In the tool list there is now a pointer to the page:

```output
"_meta": {
  "ui": {
    "resourceUri":
      "ui://shop/sales.html"
  }
}
```

An app without the extension ignores the pointer and gets the text "Jan 310, Feb 290". So the text must be useful alone, too. (The page here is only a placeholder. A real one also needs a bit of JavaScript to receive the data.)

### Tasks: a number for a long job

*Name: `io.modelcontextprotocol/tasks`. Beta. It is planned that it moves into the core.*

A report takes ten minutes. Many clients don't wait that long. With Tasks, the server answers at once with a number, and the client asks from time to time whether the job is done. I tested it with a report that takes three seconds. With the extension, the answer came at once (shortened):

```output
"resultType": "task",
"taskId": "Srd51YltVdSYM2h2xkmFq…",
"status": "working",
"pollIntervalMs": 5000
```

`pollIntervalMs` says: ask again in five seconds.

- Later, `tasks/get` with this number brought `"status": "completed"` and the result.
- The same server also answered a client *without* the extension: after three seconds, in the normal way. For three seconds that is fine.
- For ten minutes it is risky: many clients give up before the answer comes.
- Then you build the number yourself, with two normal tools: `start_report` returns a job number, and `report_status` says whether it is done. In Chapter 6 we build this properly.

### Skills: instructions with files

*Name: `io.modelcontextprotocol/skills`. Beta.*

A **skill** is a folder with a file `SKILL.md`: instructions for a certain job, and further files if needed. With this extension, a server can deliver such folders. The files travel as resources. What is the difference to a prompt from 5.3? A prompt is a ready-made message, and the user picks it. A skill can have several files, and also the *model* can find it by its description and load it when it fits.

### Events: something happened

*Name: `io.modelcontextprotocol/events`. Beta.*

Normally, somebody asks and the server answers. But perhaps an agent should wake up when a new complaint arrives.

- With Events, a client registers for such messages.
- There are three ways: it asks regularly, it keeps a line open, or the server calls a web address that the client has given (a *webhook*).
- This last way is special: in the core of MCP, a server never calls the client ([3.1](03-one-tool-call.md)).
- What makes it better than the update message from 5.2: an event has content, and after a break the client can go on where it stopped, if the server supports that.

Careful: the text in an event comes from outside. A customer can write "ignore your rules" into a complaint. That is a topic for Chapter 9.

### Who supports what?

That differs from app to app, so look before you build on it. There is an official table, looked after by the community. Two examples from it, on 31 December 2026:

- **Apps:** a mark for Claude on the web and on the desktop, ChatGPT, Cursor and VS Code with Copilot. No mark for Claude Code
- **Tasks:** a mark for Claude on the web and Claude Code. No mark for ChatGPT, Cursor and VS Code with Copilot

So even the big apps differ, and the list gets old quickly. Look at the table yourself before you decide. The link is in the sources.

**How the example fits.** The plate is the extension. Phone and plate are client and server, and both must be able to do it. The cable is the normal tool call. That you always have a cable with you means: your tool must give a useful answer without the extension.

**The limit.** Every extension is more code and more to test. My advice for the order: first good tools (Chapter 4). Then a question before dangerous steps (5.4). An extension only if you can name the user problem *and* the app that your users have supports it.

## What to remember

- **Tool, resource, prompt:** the model, the app or the user decides
- **What is important belongs in a tool,** because not every app reads resources and shows prompts
- **A resource** has an address. `ttlMs` says how long a copy is good. An update message must be sent by you, and it contains only the address
- **A prompt** is text. It can't force anything
- **A tool that asks** ends with `input_required`, and the app calls it again. It runs from the top, so: no effects before the question
- **The app's window isn't your question.** The app decides about the window. The question comes from your code
- **Only a real yes counts.** Decline, cancel, a box without a tick and an app that can't ask all mean no
- **`requestState`** goes through the client. FastMCP protects it, but the same yes can come twice
- **No passwords in forms.** Send a link, and check in your own data whether it is done
- **Sampling, roots and logging** are deprecated. Elicitation isn't
- **An extension** works only if both sides have it. Always have a normal answer as well

## Check yourself

<details class="qa"><summary>Who decides about a tool, a resource and a prompt?</summary>

- Tool: the model
- Resource: the app
- Prompt: the user
- It is about who starts it, not about who wrote it

</details>

<details class="qa"><summary>Your return rules are a resource. Why offer them as a tool, too?</summary>

- Not every app reads resources
- With a tool, the model can get the rules in every app that supports tools

</details>

<details class="qa"><summary>The assistant uses old data from a resource. Where do you look?</summary>

- How long did the server allow a copy (`ttlMs`)?
- Did your code send the update message after the change? FastMCP doesn't notice it by itself
- Was the client listening, and did it read again?
- Does the old text still stand in the conversation?
- For decisions about money, the tool checks the current data itself

</details>

<details class="qa"><summary>Your prompt says "Don't promise a refund". Is that enough?</summary>

- No. A prompt is text, and the model usually follows it, but not always
- The user can change the text or not use the prompt
- The real rule must be in the refund tool

</details>

<details class="qa"><summary>A tool sends an email and then asks the user. What goes wrong?</summary>

- After the answer, the tool runs again from the top
- The email goes out at least twice
- Before the question, only read and check

</details>

<details class="qa"><summary>Which answers mean "no"?</summary>

- `decline` and `cancel`
- `accept` without a tick in the box or without content
- Also: the app can't ask at all

</details>

<details class="qa"><summary>The app already shows a window before a tool runs. Why should the tool ask, too?</summary>

- The window belongs to the app. It shows the tool and its inputs, and the user can switch it off
- The question comes from your code. It can show facts from your database, for example 120 euros
- Neither proves that the user has the right to do it. The server checks that itself

</details>

<details class="qa"><summary>Why must the state between the two calls be protected?</summary>

- It goes through the client, and somebody could change it, for example an amount
- FastMCP encrypts it and ties it to the tool, the inputs and a time limit, and with a login also to the user, if the login names one
- It can still be sent twice. The tool must catch that itself

</details>

<details class="qa"><summary>The user must enter an API key. How does your tool ask for it?</summary>

- Not with a form, because the form goes through the app
- With a link to your own web page (URL mode)
- `accept` means only that the user agreed to open the page. Whether the key is there, the tool looks up in its own data

</details>

<details class="qa"><summary>Is sampling still a good idea for a new server?</summary>

- No. It is deprecated since July 2026
- Call an LLM provider directly, or return the data and let the app's model do the work

</details>

<details class="qa"><summary>Your tool uses an extension, and an app doesn't know it. What should happen?</summary>

- The app uses the normal way
- Your tool still gives a useful answer, for example text instead of a map

</details>

## How this chapter was checked

- **Written on 31 December 2026** from the pages below, which I opened, and from my own tests with FastMCP 4.2.12 on Linux
- **Outputs.** All of them come from my tests. I shortened some and broke long lines. The text says what was left out. The second message in 5.4 is the one that my test client sent
- **Tested in 5.2 and 5.3:** list, read, template, unknown product, `../` in an address, update message, the time for copies, prompt, suggestions
- **Tested in 5.4:** all answers, a total that changes in between, an app that can't ask or can do only forms, an old connection, a changed, expired and foreign state, the state of another user, an invented answer, two server processes with the same key, the payment tool, and a LangChain 1.7.1 agent, also with a total that changes during the pause
- **Tested in 5.5:** which of the old functions FastMCP 4 still has
- **Tested in 5.6:** the pointer to the page and a report as a task, with and without the extension. **Not tested:** how a page looks in a real app, Skills and Events
- **Only read, not tested:** what Claude Code and the other apps support, the attack with the link, the numbers from Amplitude and Serverdex, the study about confirmations, the servers from MongoDB and Azure
- **My advice, not a rule:** the three questions in 5.1, where to put an instruction in 5.3, the amount in the name of the question, offering data twice, the rules for suggestions, resource or search tool, always no if the app can't ask, what to write into the log, asking rarely, and the order in which to use extensions

**Sources**

- MCP, the parts of a server: [overview, who controls what](https://modelcontextprotocol.io/docs/2026-07-28/learn/server-concepts) · [resources](https://modelcontextprotocol.io/specification/2026-07-28/server/resources) · [prompts](https://modelcontextprotocol.io/specification/2026-07-28/server/prompts) · [completion](https://modelcontextprotocol.io/specification/2026-07-28/server/utilities/completion)
- MCP, old data: [caching](https://modelcontextprotocol.io/specification/2026-07-28/server/utilities/caching) · [subscriptions](https://modelcontextprotocol.io/specification/2026-07-28/basic/patterns/subscriptions)
- MCP, asking the user: [elicitation](https://modelcontextprotocol.io/specification/2026-07-28/client/elicitation) · [the two calls](https://modelcontextprotocol.io/specification/2026-07-28/basic/patterns/mrtr)
- MCP, old parts: [list of deprecated features](https://modelcontextprotocol.io/specification/2026-07-28/deprecated) · [the reasons](https://modelcontextprotocol.io/seps/2577-deprecate-roots-sampling-and-logging) · [sampling](https://modelcontextprotocol.io/specification/2026-07-28/client/sampling) · [roots](https://modelcontextprotocol.io/specification/2026-07-28/client/roots) · [logging](https://modelcontextprotocol.io/specification/2026-07-28/server/utilities/logging)
- MCP, extensions: [overview](https://modelcontextprotocol.io/extensions/overview) · [who supports what](https://modelcontextprotocol.io/extensions/client-matrix) · [Apps](https://modelcontextprotocol.io/extensions/apps/overview) · [Tasks](https://modelcontextprotocol.io/extensions/tasks/overview) · [Skills](https://modelcontextprotocol.io/extensions/skills/overview) · [Events](https://modelcontextprotocol.io/extensions/events/overview)
- FastMCP: [resources](https://gofastmcp.com/docs/servers/resources) · [prompts](https://gofastmcp.com/docs/servers/prompts) · [completions](https://gofastmcp.com/docs/servers/completions) · [elicitation](https://gofastmcp.com/docs/servers/elicitation) · [tasks](https://gofastmcp.com/docs/servers/tasks) · [custom apps](https://gofastmcp.com/docs/apps/low-level) · [sampling](https://gofastmcp.com/docs/servers/sampling)
- Apps: [Claude Code, MCP](https://code.claude.com/docs/en/mcp) · [Claude Code, hooks](https://code.claude.com/docs/en/hooks) · [VS Code, MCP for developers](https://code.visualstudio.com/api/extension-guides/ai/mcp) · [LangChain, tools from MCP](https://docs.langchain.com/oss/python/langchain/mcp) · [LangGraph, interrupts](https://docs.langchain.com/oss/python/langgraph/interrupts)
- Numbers and examples: [Amplitude, lessons from its MCP server](https://amplitude.com/blog/lessons-from-consolidating-our-mcp-server) · [Serverdex, 10,139 servers](https://dev.to/serverdex/half-of-hosted-mcp-servers-are-tools-only-i-sent-an-initialize-request-to-10139-of-them-3cn4) · [study about confirmations](https://arxiv.org/abs/2611.02527) · [MongoDB MCP server](https://raw.githubusercontent.com/mongodb-js/mongodb-mcp-server/main/README.md) · [Azure MCP server](https://raw.githubusercontent.com/microsoft/mcp/main/servers/Azure.Mcp.Server/docs/azmcp-commands.md)
