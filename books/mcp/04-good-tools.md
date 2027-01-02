# Chapter 4: How do I make tools that the AI uses correctly?

*You learn to write tools that a model picks at the right moment, fills in correctly and can safely call twice.*

> [!NOTE]
> **How to read this chapter**
> - You need Chapters 1 to 3, above all `tools/list`, `tools/call` and `isError` ([3.1](03-one-tool-call.md))
> - The chapter has nine sections. Each one answers a question that comes up in real projects
> - If you have little time, read 4.1, 4.6, 4.7 and 4.8. I think they help you most, in an interview and at work

## 4.1 How does the AI choose a tool?

> [!IMPORTANT]
> **🎤 "What makes a good tool definition?"**
>
> The model can't see my code. What it mainly sees is the name, the description and the inputs, so these three must explain everything.
>
> - The name says what the tool does.
> - The description says when to use it and when not.
> - Each input has a clear name, a description and, if possible, a fixed list of allowed values.
> - And I test it with real questions, because I can't know in advance how a model reads my text.

**The problem.** Your tool works perfectly in the Inspector. Then a customer asks "I don't want my order any more", and the model picks the wrong tool or none at all. Your code has no error. The model just didn't understand what the tool is for.

**An everyday example.** You are new in a big office building and look for the place where you get your ID card. On one door you read "Processing". On another one: "ID cards. Open from 9 to 12. For lost cards go to room 5." You can't look inside the rooms. You have only the signs.

**Now the technical part.** This is a badly written tool:

```python
@mcp.tool
def process(
    id: str, mode: int = 0
) -> str:
    "Processes an order."
```

I looked at what the server sends for it with `tools/list`. The important part:

```output
"name": "process",
"description": "Processes an order.",
"inputSchema": {
  "properties": {
    "id": { "type": "string" },
    "mode": {
      "default": 0,
      "type": "integer"
    }
  },
  "required": ["id"]
}
```

Put yourself in the model's place. What does "process" do? Which id? What is mode 0, and is there a mode 1? Nobody could know that.

Now the same tool, written well:

```python
@mcp.tool
def cancel_order(
    order_id: Annotated[str, Field(
        description="Order number, "
            "for example A17",
        pattern=r"^[A-Z]\d+$")],
    reason: Annotated[Literal[
        "changed_mind",
        "too_late",
        "other"], Field(
        description="Why the customer "
            "cancels")],
) -> str:
    """Cancel an order that has not
    been shipped yet.

    Use this only when the customer
    clearly asks to cancel.
    Don't use it for returns: use
    start_return.
    """
```

Four things are new in this code. `Annotated` and `Literal` come from `typing`, and `Field` comes from `pydantic`:

- **`Annotated[str, ...]`** means: a text, plus extra information about it
- **`Field(description=...)`** explains this one input. The text in `"""` below explains the whole tool
- **`pattern`** says what the text must look like. `^[A-Z]\d+$` means: one capital letter, then digits, and nothing else. So `A17` fits, and `a17` doesn't
- **`Literal`** is a list of allowed values. The value `other` is there on purpose: without it, a model might choose a reason that isn't true

**Why no Pydantic class here?** In LangChain code you often see a class for the inputs, a `BaseModel`. In FastMCP it works, too, but it changes what the model must send. With `def cancel_order(data: CancelInput)`, `data` itself becomes an input. I tried both:

```output
as above:
  {"order_id": "A17",
   "reason": "other"}

with a class:
  {"data": {"order_id": "A17",
            "reason": "other"}}
```

The model sees the same rules both times. The class only adds a layer, and some apps send such an inner object wrongly (4.3). So:

| | The usual way for inputs |
|---|---|
| FastMCP | `Annotated` and `Field` in the function |
| LangChain | Often a class, with `args_schema=`. There it adds no layer. `Annotated` works, too |

In FastMCP, take a class if an input really *is* an object, for example for a list of products (4.3).

The description also names a second tool, `start_return`. I don't show it here. But if two tools are similar, each one should say when the **other** one is right.

This is what the client gets now:

```output
"name": "cancel_order",
"description": "Cancel an order that
  has not been shipped yet. ...
  Don't use it for returns: use
  start_return.",
"inputSchema": {
  "properties": {
    "order_id": {
      "description": "Order number,
        for example A17",
      "pattern": "^[A-Z]\\d+$",
      "type": "string"
    },
    "reason": {
      "description": "Why the customer
        cancels",
      "enum": [
        "changed_mind",
        "too_late",
        "other"
      ],
      "type": "string"
    }
  },
  "required": ["order_id", "reason"]
}
```

(In both outputs I left out some fields and broke long texts into lines. In JSON, `\` is written as `\\`.)

**So each part of your code becomes a line for the model:**

| What you write | What the model gets |
|---|---|
| The function name | `name` |
| The text in `"""` | `description` of the tool |
| `Field(description=...)` | `description` of this input |
| `str`, `int` | `type` |
| `pattern=...` | `pattern` |
| `Literal[...]` | `enum`, the list of allowed values |

And if the model still sends something else, for example `reason="bored"`? Then the call is refused before your code runs (4.3).

**Don't write this twice.** Many tools need an order number. So I give it a name once, and use it in the tools below:

```python
OrderId = Annotated[str, Field(
    description="Order number, "
        "for example A17",
    pattern=r"^[A-Z]\d+$")]
```

**A checklist for each tool:**

- **Name:** a verb and a thing, such as `cancel_order`. Use only letters, digits, `_` and `-`. MCP also allows a dot, but the Claude API, for example, doesn't accept one
- **What it does,** in the first sentence
- **When to use it and when not,** above all if you have a similar tool
- **What comes back,** if the name doesn't make it clear
- **Inputs with clear names:** `order_id`, not `id`. With one example

### Which of my texts does the model see?

There are four places where you can write something about your server. They are easy to mix up:

| Text | What it is about | Does the model see it? |
|---|---|---|
| Description of the tool | One tool | Yes, this is the safest place |
| `Field(description=...)` | One input | Yes |
| `instructions` (3.2) | The whole server | Depends on the app |
| Marks such as "only reads" (4.9) | How risky a tool is | They are mainly for the app |

So write everything important into the first two.

### How do I test it?

1. Write down real questions, such as "I don't want my order any more", and for each one the tool that should be called
2. Let your agent answer them several times, and count how often it picks the right tool
3. Change **one** description, and count again

Section 11.2 does this step by step.

**Don't skip the counting.** The company Neon improved only the descriptions, and for two of its tools the share of passed tests rose from about 60% to 100%. In a study that looked at 856 tools, better descriptions also helped on the whole. But in about one case out of six, the result got worse. (I read both and didn't repeat them.) So a new text is not always a better text.

**If the agent uses several servers:** two servers can both have a tool called `search`. MCP only wants a name to be unique within one server. A name such as `shop_search` helps the model and the person who reads the logs.

**How the example fits.** The model is the new person in the building. The signs are name, description and inputs. The room behind the door is your code.

**The limit.** Even the best text gives you no guarantee. A description is advice for the model, not a lock. If something must never happen, your code has to prevent it.

## 4.2 One tool for each API endpoint?

> [!IMPORTANT]
> **🎤 "You have a REST API with 80 endpoints. How do you turn it into an MCP server?"**
>
> Not one tool for each endpoint.
>
> - An API is made for programmers who put the steps together in code. A model has to choose between all the tools and make each step itself.
> - So I ask first what users want to get done, and I build a few tools for these tasks. One tool can call several endpoints.
> - Generating all tools from the API description is fine for a first test, but I would leave out most of them, above all those that delete something.

**The problem.** Your company already has an API. Its **endpoints** are the single things that it offers: an address plus an action, such as "read order A17" or "delete order A17". A library can turn it into an MCP server with a few lines. It looks like a gift. Then the agent has 80 tools, picks the wrong ones and gets slow.

**An everyday example.** You want to renew your passport. In office A, one desk does everything. In office B you go to room 1 for a number, to room 2 with the number for a form, and to room 3 with the form. Each room works correctly. But you make all the steps, and at each door you can go wrong.

**Now the technical part.** I described a small shop API with seven endpoints and let FastMCP generate the server:

```python
mcp = FastMCP.from_openapi(
    openapi_spec=spec, client=client)
```

`spec` is the description of the API in the OpenAPI format. `client` is the web client with which the server calls the API. (It isn't an MCP client.) The result has seven tools, one for each endpoint:

```output
listCustomers  Executes GET /customers
getCustomer    Executes GET
               /customers/{id}
listOrders     Executes GET /orders
createOrder    Executes POST /orders
getOrder       Executes GET /orders/{id}
deleteOrder    Executes DELETE
               /orders/{id}
listShipments  Executes GET
               /orders/{id}/shipments
```

(Name and description of each tool. My API description had no explaining texts, so FastMCP could only write the address there. `GET` reads, `POST` creates, `DELETE` deletes.)

Two things are bad here:

1. **Simple questions need many calls.** You see it below
2. **`deleteOrder` is there, too.** Nobody decided that an AI may delete orders. It came along with the rest

**Better: one tool for the task.**

```python
@mcp.tool
def customer_orders(email: str) -> dict:
    """List all orders of one customer
    with their delivery status."""
    customer = api.find_customer(email)
    return {
        order: api.shipment(order)
        for order in
            api.list_orders(customer)
    }
```

```output
{
  "A17": "shipped on 12 May",
  "A21": "not shipped yet"
}
```

(`api` is a small object that I invented for the test. It calls the API. The output is the data part of the answer.)

**The same question, "Where are Mira's orders?", both ways:**

| Step | One tool per endpoint | One tool for the task |
|---|---|---|
| 1 | Model calls `listCustomers`, reads the list, finds Mira | Model calls `customer_orders` |
| 2 | Model calls `listOrders`, finds her orders | Your code does all the steps |
| 3 | Model calls `listShipments` for each order | |
| 4 | Model answers | Model answers |

The API is still called several times. But now your **code** does it, and not the model. You test the order of the steps once, and the model can't mix it up. (With many orders you also need a limit, see 4.5.)

**Careful: `customer_orders` is for employees in the service team.** Whoever may use it can look up every customer. A tool for customers must not have the input `email`. It takes the customer from the login (Chapter 8).

**And if you still want a generated server,** leave out everything that changes data:

```python
mcp = FastMCP.from_openapi(
    openapi_spec=spec, client=client,
    route_maps=[
        RouteMap(methods=["GET"],
            mcp_type=MCPType.TOOL),
        RouteMap(
            mcp_type=MCPType.EXCLUDE),
    ])
```

The rules are read from top to bottom: each `GET` becomes a tool. The second rule names no method, so it takes all the rest and leaves it out. In my test, `deleteOrder` was gone. But `listCustomers` is still there. So this protects your data from being **changed**, not from being **read**. (`RouteMap` and `MCPType` come from `fastmcp.server.providers.openapi`.)

**How many tools are too many?** The MCP specification gives no number.

- An example from practice: GitHub cut the standard tools of Copilot in VS Code from 40 to 13 and improved how the other tools are found. In their tests, these changes together raised the success rate by 2 to 5 percentage points, and the answers came faster.

If you really need many tools, the agent can first get only a search tool and load the others when it needs them. Section 10.4 shows that.

### Which kinds of tools can I build?

Interviewers like this question, because each kind has a good and a bad side:

| Kind | Good | Be careful |
|---|---|---|
| One per endpoint: `getOrder` | Quick to generate | The model makes all the steps |
| One per task: `customer_orders` | Easy to check and to limit | Answers only what you planned |
| One with an action: `manage_order` | Fewer tools to choose from | Easily mixes harmless and dangerous steps |
| One for everything: `run_sql(query)` | Answers questions that nobody planned | Wrong or expensive queries, too much data |

(SQL is the language in which you ask a database, for example `select * from orders`.)

**My advice:** for customers, and for everything that changes data, build one tool per task.

- **An action input** only for steps that belong closely together and are equally harmless. Anthropic recommends it for related steps
- **A SQL tool** only for analysis by your own employees, with a database login that can only read, and only what it needs. Section 6.2 shows how

### And documents?

For documents, one search tool is enough. If users ask about handbooks or contracts, you don't need a tool for each document. One tool, `search_handbook(question)`, finds the right passages and returns them **with their source**. Behind it is the search from RAG: find the right passages first, then let the model answer from them.

**How the example fits.** Office B is the generated server. Office A is the tool for a task. The rooms are still there, but somebody else goes through them.

**The limit.** Don't go too far in the other direction and build one giant tool. My advice: a good size is one task that a user would name in one sentence.

## 4.3 Why does my input arrive broken?

> [!IMPORTANT]
> **🎤 "How do you design the inputs of a tool?"**
>
> As simple as possible: texts, numbers, yes or no, and fixed lists of values.
>
> - I keep them flat where I can, because some clients or models send objects as text.
> - If I really need a list of items, I keep it one level deep and test it with the apps of my users.
> - I set limits, for example at most 50 results.
> - The library checks these rules before my function runs, and the model gets a message that says what was wrong. But I still check the business rules in my own code.

**The problem.** You expect an address with street and city. What arrives is one long text with brackets and quotation marks. Or you expect a date and get "yesterday".

**An everyday example.** A paper form at a doctor's. On one form it says "Tell us about your complaints". On the other one there are boxes to tick, a field with eight small spaces for the date of birth, and "maximum 3". At the counter, somebody looks at the form before the doctor gets it, and gives it back if a box is empty. The second form comes back filled in correctly much more often.

**Now the technical part.** FastMCP builds the form from the types of your function, and it checks each call before your code runs:

```python
@mcp.tool
def find_orders(
    status: Literal[
        "open", "shipped", "cancelled"],
    limit: Annotated[
        int, Field(ge=1, le=50)] = 10,
) -> str:
```

`ge` means "greater or equal", `le` "less or equal". So `limit` is between 1 and 50, and 10 if the model says nothing. I sent `limit=500`:

```output
1 validation error for call[find_orders]
limit
  Input should be less than or equal
  to 50 [type=less_than_equal, ...]
```

(Shortened.) This is a result with `isError: true`, as you know it from 3.1. The function didn't run, and the model can read what is allowed.

**FastMCP forgives small mistakes.** I sent `limit="5"`, a text and not a number. It arrived in the function as the number 5. If you don't want that, write `FastMCP("Shop", strict_input_validation=True)`.

### Who checks what?

Two checks, and you need both:

| | Check of the form | Check of the truth |
|---|---|---|
| Who does it? | FastMCP, before your code | Your code |
| Question | Does it look right? | Is it true, and allowed? |
| `limit=500` | Refused | Never gets here |
| `A99`, which doesn't exist | Passes | Refused |
| `A18`, which belongs to somebody else | Passes | Refused |

### Nested inputs are the difficult case

**Flat** means that each input is a simple value: a text, a number. **Nested** means that there is an object inside. Here the address is such an object:

```python
class Address(BaseModel):
    street: str
    city: str

@mcp.tool
def change_address(
    order_id: OrderId, address: Address
) -> str:
```

(`BaseModel` is from Pydantic, which checks the data.) Now look closely at what can arrive:

```json
{"address":
  {"street": "Hill 1", "city": "Pune"}}

{"address":
  "{\"street\": \"Hill 1\", ...}"}
```

The first one is a real object, and all is well. The second one has quotation marks around the whole thing. So it is **one long text** that only looks like an object. Some clients or models send it this way. There are public error reports about this, for example for the app Cursor. I did the same on purpose:

```output
1 validation error for
  call[change_address]
address
  Input should be a valid dictionary or
  instance of Address
  [type=model_type, input_value=
  '{"street":"Hill 1","city":"Pune"}',
  input_type=str]
```

(Shortened.) `input_type=str` says it: a text came, and no object.

**But why was the text `"5"` fine before?** Because FastMCP turns a text into a number if it is clearly one. It doesn't do this for whole objects.

**The simplest cure is to have no nesting:**

```python
@mcp.tool
def change_address(
    order_id: OrderId,
    street: str,
    city: str,
) -> str:
```

Three simple fields. There is no object left that could arrive as a text.

**And if you need a list,** for example an order with several products? Then you can't avoid objects. Keep them one level deep:

```python
class Item(BaseModel):
    product: str
    amount: int

@mcp.tool
def create_order(
    items: list[Item]
) -> str:
```

With a real list of two products, this worked in my test. When I sent the list as a text, it was refused, just like the address. So test such a tool with the app that your users have.

### Four more rules

- **Say the format.** For a date, use the type `date`, and write "for example 2026-12-31". When I sent "yesterday", FastMCP refused it
- **Give default values.** What the model leaves out, it can't fill in wrongly
- **Don't ask the model for what you know already.** Who the user is comes from the login, and your code reads it there (Chapter 8). It is never an input. Otherwise the model could write any name there
- **Avoid "a list or nothing".** `list[str] | None` becomes two alternatives in the schema, called `anyOf`. A developer reported that Claude Desktop had trouble with that. Write `list[str] = []`: an empty list says the same, and in my test the schema had no `anyOf`. For a simple text or number, such as `str | None` in 4.5, I know of no such report

**How the example fits.** The schema is the form. `Literal` gives the boxes to tick, and `le=50` is "maximum 3". The person at the counter is FastMCP. And the doctor is your code: only the doctor can see that the patient's story isn't true.

**The limit.** A strict form also refuses real customers. If your order numbers look different next year, the pattern must change, too.

### How do I change a tool that people already use?

Carefully, because old descriptions and saved prompts may still expect the old form:

- **Usually safe:** a new input with a default value
- **Breaks things:** a new name for an input, or a new input that is required. Then build a new tool next to the old one, and remove the old one later

## 4.4 What should a tool give back?

> [!IMPORTANT]
> **🎤 "How does structured output work in MCP?"**
>
> A result can have two parts.
>
> - `content` is a list of parts such as text or pictures. It is meant mostly for the model.
> - `structuredContent` is data for programs, and an output schema describes its form.
> - But each client decides which part the model really gets. So I put the same facts into both.
> - In FastMCP, a return type such as `-> Order` is enough for both.

**The problem.** You return a table with nice data. The program shows it correctly, but the model answers "I found an order", without any details. It never saw the data.

**An everyday example.** A parcel comes with a delivery note for you and a barcode for the scanner. Both must say the same. If only the barcode says "glass, be careful", you don't know it, because you can't read a barcode.

**Now the technical part.** Three names belong together here:

| Name | What it is | When does it come? |
|---|---|---|
| content | The result to read: text, pictures | With the result |
| structuredContent | The same result as data | With the result, if the tool has data (not for an error or a picture) |
| outputSchema | The **form** of this data | Before, in the list of tools |

Give your function a precise return type:

```python
@dataclass
class Order:
    order_id: str
    status: str
    total: float

@mcp.tool
def get_order(
    order_id: OrderId
) -> Order:
    """Get one order."""
    return Order(
        order_id, "shipped", 49.9)
```

(`@dataclass` makes a small class with three named values.)

FastMCP makes both parts from it:

```output
"content": [
  {
    "type": "text",
    "text": "{\"order_id\":\"A17\",
      \"status\":\"shipped\",
      \"total\":49.9}"
  }
],
"structuredContent": {
  "order_id": "A17",
  "status": "shipped",
  "total": 49.9
}
```

(I broke the text into lines and left out `isError` and `resultType`.) The same data twice: once as text, once as data. The return type also becomes the **output schema**, the partner of the input schema from 4.1:

```output
"outputSchema": {
  "type": "object",
  "properties": {
    "order_id": { "type": "string" },
    "status": { "type": "string" },
    "total": { "type": "number" }
  },
  "required":
    ["order_id", "status", "total"]
}
```

So a program knows before the first call that `total` is a number.

**What comes out depends on your return type:**

- **`-> Order`:** each field is described, as above
- **`-> dict`:** the data is there, but the schema says only "some object". That is enough if only a model reads it
- **`-> str`:** FastMCP puts the text into a small object, `{"result": "shipped on 12 May"}`. You saw that in 2.2 and 3.1. For a simple text, you don't need to think about it

### Why twice?

Because some apps give the model only the text, and others only the data. To see it, I built a tool that puts **different** things into the two parts:

(`ToolResult` lets you fill both parts yourself. In Python you write `structured_content`, and in the message it is called `structuredContent`.)

```python
return ToolResult(
    content="Order found.",
    structured_content={
        "order_id": order_id,
        "status": "shipped"})
```

Then I called it with LangChain's adapter:

```output
content:  "Order found."
artifact: {"structured_content":
            {"order_id": "A17",
             "status": "shipped"}}
```

(Of `content` I show only the text.)

- In LangChain, the model gets `content`. The data goes into the `artifact`, and that stays in your program. So this model never learns that the order was shipped.
- Other clients can do it the other way round and use only the data. In December 2025, a user of GitLab's MCP server reported this for Claude Code.

**So put everything that the model needs into both parts.**

- With a normal return type, FastMCP does this for you.
- The specification also recommends to repeat the data as JSON in the text, so that older clients can read it.

**A promise that you must keep.** With `-> Order` you announce a schema, and then the result must fit. In a test, I used `ToolResult` to send data without `total` on purpose. FastMCP's client refused the whole result. The message contained `'total' is a required property`. According to the specification, other clients should check this too, but they don't have to.

### Pictures and files

- **A picture:** return `Image(...)` from FastMCP. It travels inside the answer. A model that understands pictures can look at it, if the app passes it on
- **A big file:** return a **link** and not the content. This is called a `resource_link`: an address, a name and the type of the file. The app can fetch it when somebody needs it. This is the one part in `content`:

```output
{
  "type": "resource_link",
  "name": "Invoice A17",
  "uri": "shop://invoices/A17.pdf",
  "mimeType": "application/pdf"
}
```

What stands behind such an address is a resource. Chapter 5 shows how to offer one.

**An easy trap with names.** "Structured output" also exists in LangChain and with the model providers. There it means that the **model** answers in a fixed form. Here it is about what the **tool** returns.

**How the example fits.** The delivery note is `content`, the barcode is `structuredContent`, and you are a model that gets only the text. Another model may be the scanner and get only the barcode.

**The limit.** Good data doesn't mean a good answer. The model can still read a table wrongly. If a number is really important, calculate it in the tool and return the finished value.

## 4.5 The result is far too big. What now?

> [!IMPORTANT]
> **🎤 "A tool returns 40,000 rows. What do you change?"**
>
> The model doesn't need 40,000 rows.
>
> - It has to read all of it, that costs money, and important things get lost.
> - So the tool filters and returns a small page with only the necessary fields, together with the total number and a way to get the next page.
> - If the user wants a sum or a trend, the tool calculates it.
> - If they want the whole list, they get a file.

**The problem.** In your test there were five orders. In the real shop there are 2,000. The tool returns them all, and the agent forgets what the question was.

**An everyday example.** You ask in the accounts department what you paid in May. Somebody puts the whole filing cabinet in front of you. The answer is in there. But you asked for one number. A good colleague says: "You paid 1,240 euros." Or, if you want to see the papers: "There are 1,500. Here are the first ten. Shall I bring the next ten?"

**Now the technical part.** I let a tool return all 2,000 test orders with ten fields each. The text part alone had **473,846 characters**. All of it goes into the model's **context**, which is everything that the model reads for its answer. Then I built the tool like this:

```python
@mcp.tool
def find_orders(
    status: Literal["open", "shipped"],
    limit: Annotated[
        int, Field(ge=1, le=50)] = 10,
    after: Annotated[
        OrderId | None, Field(
            description="next_after "
            "from the last page")] = None,
) -> dict:
```

`after` has the same pattern as an order number. If the model sends "page 2", FastMCP refuses it. And this is the inside:

```python
    start = int(after[1:]) if after else 0
    hits = [o for o in ORDERS
            if o["status"] == status]
    rest = [o for o in hits
            if o["nr"] > start]
    page = rest[:limit]
    more = len(rest) > limit
    return {
        "count": len(hits),
        "orders": [
            {"order_id": o["order_id"],
             "total": o["total"]}
            for o in page],
        "next_after":
            page[-1]["order_id"]
            if more else None,
    }
```

1. **`hits`** are all orders with this status
2. **`rest`** are those that come after the last one the model has seen. `ORDERS` is sorted by the number `nr`, and `after[1:]` is "A13" without the "A"
3. **`page`** is the first part of them, ten if the model says nothing
4. **From each order, only two fields go back:** the number and the price
5. **`next_after`** is the last order on this page, or nothing if there are no more

(In a real shop, the database does the filtering.) I asked for the open orders:

```output
{
  "count": 1500,
  "orders": [
    { "order_id": "A1", "total": 21 },
    { "order_id": "A2", "total": 22 },
    ...
    { "order_id": "A13", "total": 33 }
  ],
  "next_after": "A13"
}
```

(I left out seven orders. A4, A8 and A12 are missing because they are already shipped.) This text has **337 characters**. And the model knows everything it needs:

- **`count: 1500`** says that this is not all. Without this number, a model could take the ten for the whole list
- **`next_after`** says how to go on. In the next call, the model sends `after="A13"` and gets the orders from A14. On the last page, `next_after` is `null`. Then there is nothing more

**Why "after A13" and not "page 2"?** Suppose A3 is shipped while the model reads page 1. Then all open orders move up by one place. "Page 2" would now begin with A15, and nobody would ever see A14. "After A13" still begins with A14. But it works only if the orders are always sorted in the same way.

**Five ways to a smaller result:**

1. **A limit that is always on,** with a maximum that the model can't exceed (4.3)
2. **Only the fields that help.** Nobody needs the internal warehouse code for "Where is my order?"
3. **Filters** in the tool, so that the search happens in the database
4. **A calculated answer.** For "How much did we sell in May?", return the sum and not the orders
5. **A file** for everything that a person wants to have completely. Return a link to it, the `resource_link` from 4.4

**What does an app do with a result that is too big?** Each one is different. Claude Code, for example, saves a long text in a file and gives the model only the path. Another app may cut the text off, and you wouldn't even notice. So don't rely on the app.

**A detail from practice:** ten rows are not always small. The company Datadog writes that a few very long log entries were enough to fill the context. They now limit a page by its **size** and not by the number of rows.

**How the example fits.** The cabinet is the full list. The number for May is the calculated answer. And "there are 1,500, here are the first ten" is a page with `count`.

**The limit.** If the model leafs through 150 pages, nothing is gained. Then the tool is missing a filter or a calculation.

> [!NOTE]
> **Not the same:** MCP itself also has pages, for long lists, for example of **tools** in `tools/list`. Normally the client handles that. For the results of your own tools, you build the pages yourself.

## 4.6 What if a tool fails?

> [!IMPORTANT]
> **🎤 "How do you handle errors in an MCP tool?"**
>
> - If the request itself is broken, the client gets a protocol `error`. That is the work of the library.
> - If the tool can't do its work, I return a result with `isError: true` and a text that tells the model what to do next: change the input, try later, let the user log in, or stop.
> - Internal details such as addresses or the Python error go into my log and not to the model.
> - In FastMCP I raise a `ToolError` for messages that the model may see, and I switch on `mask_error_details`, so that the text of unexpected errors is hidden.

**The problem.** The tool says "Internal error". The model tries it again. And again. Or it invents an answer, because it doesn't know what else to do.

**An everyday example.** You stand at a ticket machine and want to pay. It shows "Error 5". So you put the card in again, five times. The machine next to it shows "This card has expired. Please use another card or cash." You know at once what to do, and also what is no use. Inside the machine is a list with all the details, but only the technician can read it.

**Now the technical part.** Here are all the cases in one place. For each one, ask who writes the text that the model reads:

| What happened? | Who writes the text? | What does the model read? |
|---|---|---|
| The input has the wrong form (4.3) | FastMCP | Which input is wrong, and why |
| Something that you expected: "the order was already shipped" | You, with `ToolError` | Exactly your text |
| Something that you didn't expect: a crash | Python | The message of the error, or, if you hide it, only "Error calling tool" |

- **All three are results with `isError: true`.** The model can read them and react
- **A fourth kind doesn't reach the tool at all:** the request itself is broken. Then the **client** gets an `error` with a number such as `-32602` (3.1). You don't write this one yourself

This is how you write the second case:

```python
raise ToolError(
    "Order Z99 doesn't exist. Ask the "
    "customer for the number on the "
    "invoice. It starts with a letter, "
    "for example A17.")
```

```output
"text": "Order Z99 doesn't exist. Ask
  the customer for the number on the
  invoice. It starts with a letter,
  for example A17.",
"isError": true
```

(Only the important part, with the text broken into lines.) This text has three parts: **what** is wrong, **what to do now**, and an **example**.

### Return a text, or raise a `ToolError`?

In 2.2, the tool simply returned `order not found`. That was a normal result. The model can read both. The difference is the mark `isError: true`: with it, the app and your log also know that the call failed.

**My rule:**

| The question | The answer | What to do |
|---|---|---|
| "Which open orders does Mira have?" | None | Return it. "No open orders" is a good answer |
| "Where is order Z99?" | There is no Z99 | `ToolError`. The number is wrong, and the model must ask again |
| "Cancel A17" | Already shipped | `ToolError`. The work wasn't done |

So in 2.2 I would now raise a `ToolError`, too. There it was only a first try.

**And in LangChain?** I let an agent call a tool that raises a `ToolError`. My program didn't crash. The model got the text as the answer of the tool, a `ToolMessage` with the mark `status="error"`, and the agent went on.

### Four kinds of trouble, four kinds of messages

A model can't know whether trying again helps. So tell it:

- **Change the input:** the text about Z99 from above
- **Try later:** "The warehouse system is busy. Try once more. If it fails again, tell the user to come back later."
- **Log in:** "The user isn't logged in to the shop. Ask them to log in, then try again."
- **Stop:** "This order was already shipped and can't be cancelled. Don't try again. Offer a return."

**A model has no clock.** If you write "try again in one minute", it will probably call again at once. So tell it how **often** it may try, for example "once more", and not when. The waiting is a job for your code: a tool that only reads can try again by itself after a short pause. The model hears about it only if that doesn't help. Section 6.3 shows the code.

### What the model must not see

What happens with an error that you didn't expect? By default, its full text goes to the model, with everything that is in it. I let the database connection fail:

```output
"text": "Error calling tool
  'order_status': connection to
  10.0.4.12:5432 failed,
  user=shop_admin"
```

(Again only the text.) This is the message of a normal Python error, and FastMCP passes it on. Now the model knows an internal address and the name of a database user. Perhaps the customer soon knows it, too. One setting prevents this:

```python
mcp = FastMCP(
    "Shop", mask_error_details=True)
```

The same error again:

```output
"text": "Error calling tool
  'order_status'"
```

The secret is safe. But for the model this is "Error 5": it doesn't know what to do. So you need both:

- **The setting** is the safety net for surprises
- **Where you know that something can fail,** catch the error yourself. Write the details into your log, and give the model a useful text:

```python
try:
    return ask_warehouse(order_id)
except ConnectionError:
    ref = uuid.uuid4().hex[:6]
    log.exception("problem %s", ref)
    raise ToolError(
        "The warehouse doesn't answer. "
        "Try once more. If it fails "
        "again, stop and give the user "
        "this number: " + ref)
```

`uuid` makes a random value, and `ref` is a short piece of it. `log` is the normal Python log, `logging.getLogger("shop")`. `log.exception` writes the number and all the details into the log of your server. The model gets this text, again with `isError: true`:

```output
"text": "The warehouse doesn't answer.
  Try once more. If it fails again,
  stop and give the user this number:
  793faf"
```

If the user calls and says "793faf", you find the real reason in the log.

Two details matter here:

- **`except ConnectionError`** catches only connection problems. With `except Exception`, a mistake in your own code would also become "The warehouse doesn't answer". Such surprises belong to the safety net
- **"Try once more" is all right only because this tool reads.** For a tool that pays or sends, you need 4.7

> [!WARNING]
> **Off by default:** in FastMCP 4.2.12, you must switch `mask_error_details` on yourself. Do it before you give the server to others. Your `ToolError` texts still come through completely, and so do the messages about a wrong input (4.3). So never put a secret into a `ToolError`.

**How the example fits.** "Error 5" is the masked error. "Please use another card" is your `ToolError`. The list inside the machine is your log, and `793faf` tells the technician where to look.

**The limit.** "Don't try again" is only a request to the model. If something really must not happen twice, you need the next section.

## 4.7 Why did it book twice?

> [!IMPORTANT]
> **🎤 "An agent creates duplicate tickets after network problems. Fix it."**
>
> The first call did its work, but the answer got lost, so the call came again.
>
> - I make the tool idempotent: each action has a key, and the database accepts each key only once. A second call does no new work and tells the present state.
> - For a ticket, my server first gives out a draft number. The ticket is then created from this number, and only once. For a refund, the key can be the order number.
> - If I don't know whether the first try worked, I don't simply try again. I ask the other system first.

**The problem.** The agent pays back 30 euros. The bank does it. Then the connection breaks, and the answer never arrives. The agent thinks: "That didn't work", and calls again. Now the customer has 60 euros.

**An everyday example.** You press the button of a lift. Nothing happens, so you press again. The lift comes only once. At a coffee machine it is different: you press twice and pay twice. A good tool is like the lift.

**Now the technical part.** This is what happened with the 30 euros:

```mermaid
%%{init: {"sequence": {"diagramMarginX": 4, "actorMargin": 30, "width": 95, "messageFontSize": 17, "actorFontSize": 17, "noteFontSize": 16, "mirrorActors": false}}}%%
sequenceDiagram
    participant A as Agent
    participant T as Tool
    participant B as Bank
    A->>T: refund A17
    T->>B: pay 30
    B-->>T: done
    T--xA: answer lost
    A->>T: refund A17
    T->>B: pay 30
    Note over B: paid twice
```

The arrow with the cross is the answer that never arrives. For the agent, this looks the same as "nothing happened".

The cure is to make the tool **idempotent**: calling it twice has the same effect as calling it once. The *answer* may be different, for example "already done". But the money moves only once. If a tool only reads, you usually don't need this. You need it for tools that pay, send, order or create.

**Who repeats a call?** More of them than you think:

- **The model,** because it reads an error text and tries again
- **The program around it,** because the answer got lost or came after the time limit (3.1). It may even start the second call while the first one is still running
- **The user,** who writes "please do it again"

So the second call can come later, or **at the same time** as the first one. Your tool must survive both.

### How does the tool notice that it is a repeat?

It needs something that is **the same** in both calls. This is the **key**. (It has nothing to do with an API key, which is a kind of password.) Not every number is good for this:

| Which number? | Same in the repeat? | Good as a key? |
|---|---|---|
| The `id` of the message (3.1) | No, each request gets a new one | No |
| A number that the model invents | Perhaps not | No |
| The order number | Yes | Yes, if each order gets only one refund |
| A draft number from your server | Yes, if the model sends the same one again | Yes |

In our shop, there is only one refund for each order. So we take the order number, and build it step by step. The draft number comes after that, with the tickets.

### First try: look before you pay

```python
if already_refunded(order_id):
    return "already refunded"
pay_back(order_id)
remember(order_id)
```

(In short form.) It looks right. One call after the other worked in my test. Then I sent two calls at the same time:

```output
30 euros paid back
30 euros paid back
bank paid: A19, A19
```

(The two answers, and the list of my pretend bank.) Both calls looked at the same moment, and both saw "not refunded yet". Then both paid:

```mermaid
%%{init: {"sequence": {"diagramMarginX": 4, "actorMargin": 30, "width": 95, "messageFontSize": 17, "actorFontSize": 17, "noteFontSize": 16, "mirrorActors": false}}}%%
sequenceDiagram
    participant A as Call 1
    participant K as Bank
    participant B as Call 2
    Note over A: looks:<br/>not yet
    Note over B: looks:<br/>not yet
    A->>K: pay 30
    B->>K: pay 30
    Note over K: paid twice
```

### Second try: the database decides

The idea is: **first reserve, then pay.** Think of a list on which each job may stand only once. Whoever writes it down first does the job. Everybody else sees that it is taken.

The whole plan in five steps:

1. Write the line "A17, payment" into the list. If it is already there, don't pay
2. Save the list
3. Pay
4. Write down how it ended
5. Tell the model the state

The list is a small table in the database. This is what it looks like with three orders:

| `order_id` | `step` | `state` |
|---|---|---|
| A17 | payment | done |
| A18 | payment | refused |
| A19 | payment | running |

(There is a fourth column, `changed`, with the time of the last change. We need it later.) In code:

```python
"""create table steps(
    order_id text,
    step text,
    state text,
    changed text,
    primary key (order_id, step))"""
```

- The last line is the important one. A `primary key` can exist only once, and here it is the order **and** the step together. So there can be only one line for "A17, payment".
- Two calls can **look** at the same moment, but they can't both **write** this line: the database lets one of them go first and refuses the other.

Now the function that reserves a step:

```python
def reserve(order_id, step):
    with connect() as db:
        return db.execute(
            "insert or ignore "
            "into steps values (?, ?, "
            "'running', datetime())",
            (order_id, step)
        ).rowcount == 1
```

- **`insert or ignore`** means: write this line, but do nothing if the key is already there. This is SQLite. Other databases have the same idea in other words
- **`rowcount`** says how many lines were written: 1 or 0. So `reserve` returns `True` for **one** call only, as long as the line is there
- **`with connect()`** opens a connection just for this step, and at the end it saves the line for good. (Until then, a database can still take a change back.) This must happen **before** the bank is called. Otherwise a crash could delete the line, and the next call would pay again

The same two calls, now with the table between them:

```mermaid
%%{init: {"sequence": {"diagramMarginX": 4, "actorMargin": 30, "width": 95, "messageFontSize": 17, "actorFontSize": 17, "noteFontSize": 16, "mirrorActors": false}}}%%
sequenceDiagram
    participant A as Call 1
    participant T as Table
    participant B as Call 2
    A->>T: write line
    T-->>A: 1 written
    B->>T: write line
    T-->>B: 0 written
    Note over A: pays
    Note over B: doesn't pay
```

Both can still come at the same moment. But only one of them gets the answer "1 written".

### Which states are there?

For each step there are five states. The last column is what the next call does:

| State | What happened? | And the next call? |
|---|---|---|
| open (no line yet) | Nobody has started, or the line was deleted for a new try | Pays |
| running | Somebody is paying right now, or the program crashed | Doesn't pay |
| done | The bank paid | Doesn't pay, says "done" |
| refused | The bank said no | Doesn't pay |
| unclear | No clear answer from the bank, or another error while paying | Doesn't pay |

So only `open` leads to a payment. If the payment isn't done, the model needs a text. As you know from 4.6, it says what is wrong and what to do next:

```python
NEXT = {
    "running": "The refund is still "
        "being worked on. Call this "
        "tool once more. If nothing "
        "changes, tell the user that "
        "a person will check it.",
    "refused": "The bank refused the "
        "refund. Don't try again. "
        "Tell the user to contact us.",
    "unclear": "The bank didn't "
        "answer. Perhaps it paid. "
        "Don't try again. Tell the "
        "user that a person will "
        "check it.",
}
```

**First the check.** This is the "check of the truth" from 4.3, and here it protects real money:

```python
def check_order(order_id):
    order = find_order(order_id)
    me = current_user()
    if not order or order.owner != me:
        raise ToolError(
            "Order not found. Ask for "
            "the number on the invoice.")
    if order.total > 100:
        raise ToolError(
            "Over 100 euros, a person "
            "decides. Don't try again. "
            "Tell the user that the "
            "service team will call.")
```

- **The order must exist and belong to this user.** `current_user` stands for the login from Chapter 8. Both cases get the same text, so that nobody can find out which orders exist
- **Over 100 euros, a person decides**

**Then the tool.** It uses four small helpers that I don't print here:

- **`pay_back`:** calls the bank. It raises `Refused` if the bank says no
- **`save`:** writes the new state into the line
- **`state`:** reads the state. Without a line, it says `open`
- **`connect`** (used above): opens the database

```python
@mcp.tool
def refund_order(
    order_id: OrderId
) -> dict:
    """Pay back one complete order.

    Use this only when the user clearly
    asks for a refund. If no answer
    came, call it again: it never
    starts a second payment.
    """
    check_order(order_id)
    if reserve(order_id, "payment"):
        try:
            key = f"refund-{order_id}"
            pay_back(order_id, key)
            result = "done"
        except Refused:
            result = "refused"
        except Exception:
            log.exception("refund")
            result = "unclear"
        save(order_id,
             "payment", result)
    payment = state(order_id, "payment")
    if payment != "done":
        raise ToolError(NEXT[payment])
    return {
        "order_id": order_id,
        "payment": "done",
    }
```

Read it from top to bottom:

1. **Only the call that gets the line pays.** `save` then writes down how it ended
2. **Every call,** the first and the second one, then looks at the state. If the payment isn't done, the model gets the text from `NEXT`
3. **The amount isn't an input.** Your code takes it from the order
4. **`OrderId`** is from 4.1. It refuses `a17`, so that `a17` and `A17` can't become two keys

"Call it again" and "Don't try again" don't contradict each other. The first one stands in the description, for the case that **no answer** came. (The program around the model tells it that, for example "timed out".) The second one **is** an answer.

Again two calls at the same time:

```output
{"order_id": "A17",
 "payment": "done"}
"The refund is still being worked on.
 Call this tool once more. If nothing
 changes, tell the user that a person
 will check it."
bank paid: A17
```

(The second answer is the text of a result with `isError: true`.) One payment. The second call sees that somebody is already working on it.

### What if it is unclear whether the bank paid?

Then nobody may pay again until somebody has asked the bank. In another test, the pretend bank didn't answer in time. **Perhaps the money is gone, perhaps not.** The next call didn't pay again, and the state stayed `unclear`. That is what we want.

The same goes for a crash. I stopped the program in the middle of the payment and started it again. The line still said `running`, and nobody paid a second time.

But **nobody finishes it either**. So you need a small program in the background that starts every few minutes:

1. It looks for payments that have been `running` or `unclear` for a long time. That is what the column `changed` is for
2. It asks the bank: "Did you pay refund-A17?"
3. If yes, it writes `done`
4. If the bank is **sure** that it didn't pay and won't pay any more, it deletes the line. Then the state is `open` again, and the next call may pay
5. If the bank can't say it, a person gets a message

**Be careful with step 4.** Perhaps the first payment is only slow and still on its way. If you delete the line then, the next call pays again. You are safe only if the bank itself refuses the same key a second time.

A `refused` refund is different. There, a person looks at the reason and deletes the line if it may be tried again. (I tested that nobody pays twice. I didn't build this background program.)

> [!TIP]
> **If you only need the main idea, you can go on to 4.8 here.** You know: a key that stays the same, first reserve and then pay, and never pay again if it is unclear. The rest of this section is about banks, tickets and several refunds.

### Doesn't the bank do this for me?

Sometimes, and then you should use it.

- Some payment services accept a key as well. With Stripe it is called `Idempotency-Key`. If the same request comes again with the same key, Stripe doesn't make the same payment a second time.
- That is why `pay_back` in the code gets a key such as `refund-A17`.
- With such a service, the background program can simply send **the same request with the same key** again. You still need your table, because it knows the state and what to tell the model.

But read the rules of your service:

- Stripe's older API may forget a key after 24 hours, and then the same request counts as new.
- It also remembers errors: if the first try ended with a server error, the same key brings back the same error.

### And what about tickets, or several refunds for one order?

For a new ticket, there is no order number. And two tickets with the same text can both be right. So your server makes the key itself, with **two tools**:

- **`prepare_ticket(text)`** saves a draft and returns its number. There is no ticket yet
- **`create_ticket(draft)`** makes exactly one ticket from this draft

The drafts are in a small table with three columns: `draft`, `text` and `ticket`. At first, `ticket` is empty. The second tool fills it, but only if it is still empty:

```python
@mcp.tool
def create_ticket(draft: str) -> dict:
    """Create the ticket from a draft.
    If no answer came, call it again
    with the same draft."""
    number = "T-" + draft[2:]
    with connect() as db:
        db.execute(
            "update tickets "
            "set ticket = ? "
            "where draft = ? "
            "and ticket is null",
            (number, draft))
        row = db.execute(
            "select ticket "
            "from tickets "
            "where draft = ?",
            (draft,)).fetchone()
    if row is None:
        raise ToolError(
            "Unknown draft. Call "
            "prepare_ticket first.")
    return {"ticket": row[0]}
```

It is the same idea as with the refund: the **database** decides, and not the tool. I called it twice, as an agent does after a lost answer:

```output
prepare_ticket("printer")
  {"draft": "D-5afc"}

create_ticket("D-5afc")
  {"ticket": "T-5afc"}

create_ticket("D-5afc")
  {"ticket": "T-5afc"}
```

One ticket in the table, and both calls get its number. Five calls at the same time gave the same result. And if the **first** tool is called twice? Then there are two drafts, but a draft does no harm.

**If the tickets are in another system,** for example Jira, you are back at the bank: the answer can also get lost between your server and that system. Then you need the states from above, and best a key that the other system accepts.

For several refunds, it works in the same way: `prepare_refund` and `pay_refund`. There are two other ways:

- **A smaller thing as the key:** "order A17, item 2". One item can be paid back only once. This is the simplest way, if it fits your shop
- **Your own program adds the key,** if you also build the agent. It makes one key for each wish of the user and adds it after the model has chosen the tool. The key must not stand in the list of inputs that the model sees

> [!WARNING]
> **Two tools have a weak point.** If the agent starts again from the beginning, it gets a second draft, and you can get a second ticket or a second refund. Your program can't know whether this is a repeat or a new wish. For a ticket, that is annoying. For money, `prepare_refund` should name the refunds that already exist for this order, and a **person** should say yes before the next one is paid.

**How the example fits.** Pressing the button is the call. The light in the button is the line in the table: it says that the lift is already on its way. The example ends where the lift breaks down: whether the bank has paid, no light can tell you. For that you have `unclear`.

**The limit.** This protects against the same action twice. It doesn't protect against a wrong action. If the agent pays back order A18 and not A17, that is still wrong, even if it happens only once.

## 4.8 Only half of the work is done. What now?

> [!IMPORTANT]
> **🎤 "A tool does two things, and the second one fails. What do you return?"**
>
> The truth about each step.
>
> - The money is paid back, the email was not sent.
> - If I only return 'error', the agent may start from the beginning. If I return 'done', nobody sends the email.
> - I remember the state of each step in the database.
> - Then the same call can be repeated, and it does only what is still open. A background job catches what nobody repeats.
> - If both or nothing must happen, I undo the first step.

**The problem.** A refund has two steps: pay back the money and send an email. The money is on its way, but the mail server is down. Did the tool work or fail? Neither is true.

**An everyday example.** You order a sofa and a table. The delivery note says: "Sofa delivered. Table missing, will come on Friday." If it only said "Delivery failed", you would order the sofa again.

**Now the technical part.** `refund_order` from 4.7 gets a second step. Up to "if the payment isn't done" everything stays as it is. These lines take the place of the last `return`:

```python
    if reserve(order_id, "email"):
        try:
            send_email(order_id)
            save(order_id,
                 "email", "done")
        except Exception:
            log.exception("email")
            release(order_id, "email")
    answer = {
        "order_id": order_id,
        "payment": "done",
        "email":
            state(order_id, "email"),
    }
    if answer["email"] == "open":
        answer["next"] = (
            "Call this tool once more. "
            "It only sends the email. "
            "If that fails, tell the "
            "user that it comes later.")
    return answer
```

The program comes to this point only if the payment is done. Then:

1. **The email is also reserved first,** so that two calls at the same time don't send it twice
2. **If sending fails,** `release` deletes the line. So the step is `open` again, and the next call may try it
3. **The answer tells the state of each step.** If the email is `open`, `next` says what to do. If it is `running`, another call is sending it right now, so there is nothing to do

In the table, there are now two lines for one order:

| `order_id` | `step` | `state` |
|---|---|---|
| A17 | payment | done |
| A17 | email | running |

**Why does the email get another try and the payment doesn't?** After an error, the payment becomes `unclear`, and its line stays. The line of the email is deleted. I chose this because a second email is only annoying, and a second payment costs money.

My pretend mail server was down at first:

```output
{"order_id": "A17",
 "payment": "done",
 "email": "open",
 "next": "Call this tool once more. It
   only sends the email. If that
   fails, tell the user that it
   comes later."}
```

Now the agent can tell the customer the truth: "The money is paid back. The confirmation isn't sent yet." Then I switched the mail server on and made **the same call again**:

```output
{"order_id": "A17",
 "payment": "done",
 "email": "done"}
bank paid: A17
```

The email went out, and there was no second payment. The function did only what was still open.

**And who makes this second call?** Perhaps the agent, because `next` tells it to. But don't rely on that: the chat may be over. The safe way is again the program in the background from 4.7: it looks for orders whose payment is done and whose email is not. (I didn't build this part, either.)

**Is this an error, with `isError: true`?** The specification doesn't say anything about half-finished work. My advice: no, if the main thing worked. If the payment itself fails, then yes, as in 4.7. The result with one state for each step says more than the word "error", and the agent is less likely to start again.

### Finish it, undo it, or do all at once?

There are three ways to deal with half-finished work:

| Way | When? | Example |
|---|---|---|
| Finish the rest later | The rest can be repeated | Refund and email |
| Undo the first step | Both or nothing must happen | Flight and hotel |
| One transaction | All steps are in **one** database | Order and stock |

- **Undo:** you reserved a flight, but there is no hotel. So the tool gives the flight back. In interviews this is called *compensation*, and the whole pattern is a *saga*. Giving the flight back can fail as well. Then save that too, and let a person look at it
- **Transaction:** you write the order and take one piece out of the stock. The database makes sure that both happen or none. This doesn't work across a bank and a mail server, because they are not in your database

**The same rule helps with lists.** If a tool cancels ten orders and two fail, return which eight worked and why the other two didn't.

**Why not two tools, `pay_back` and `send_email`?** Because then the model has to think of the second one. If steps always belong together, put them into one tool. Make two if something has to come back in between: a yes from a person, or a draft number as in 4.7.

**How the example fits.** The delivery note is the result with one state for each step. "Will come on Friday" is the background program that does the rest.

**The limit.** Between "email sent" and "`done` written", something can always go wrong:

- **The mail server sends the email, but its answer gets lost.** For the code, this looks like a failure. It releases the line, and the next call sends the email a second time. It is the problem from 4.7 again
- **Only the writing of `done` fails.** The code goes into `except` and tries to release the line. If that works, the next call sends a second email, too
- **The program crashes in between.** The line stays `running`, and no call sends the email again. The program in the background can release such a line after some time. If the email was already out, the customer gets a second one

For a confirmation, you can live with that. If the mail service accepts a key, as Stripe does, send it along. Then a second try does no harm.

## 4.9 How do I say that a tool is dangerous?

> [!IMPORTANT]
> **🎤 "What are tool annotations, and how far can a client trust them?"**
>
> They are marks on a tool: it only reads, it destroys something, it can be repeated, or it talks to the outside world.
>
> - An app can use them to decide when to ask the user.
> - But they are only hints. The server writes them itself, and MCP doesn't check them.
> - So a client must not rely on them if it doesn't trust the server.
> - And as a server developer, I never use them as protection. The protection is in my code.

**The problem.** An app wants to ask the user before something dangerous happens. But it sees only names, descriptions and inputs. How should it know that `customer_orders` changes nothing and `refund_order` does? **You tell it, with marks on each tool.**

**An everyday example.** Bottles with cleaning liquid have warning signs. They help you to be careful. But a sign doesn't make the liquid harmless. And if somebody fills acid into a water bottle, the label is simply wrong. What really protects a child is the locked cupboard.

**Now the technical part.** The marks are called **annotations**. There are four, and each one answers a question with yes or no:

| Mark | Question | If you write nothing |
|---|---|---|
| readOnlyHint | Does it only read? | No |
| destructiveHint | Can it delete or overwrite something? | **Yes** |
| idempotentHint | Is a second call harmless (4.7)? | No |
| openWorldHint | Does it reach things outside your own system, such as web pages? | **Yes** |

(If a tool only reads, the second and the third mark don't matter.)

**And what do our tools get?**

- **`customer_orders`:** only reads. The other questions about changes don't matter then
- **`create_order`:** changes something, but destroys nothing, because it only adds. A repeat is **not** harmless: it makes a second order, until you build in the key from 4.7
- **`cancel_order`:** destroys, because an open order is gone. A repeat is harmless: cancelled stays cancelled
- **`refund_order`:** a repeat is harmless, because of 4.7. Does it "destroy"? It deletes nothing, but the money is gone, and you can't simply take it back. So I say yes, and an app then asks the user more often

The first three stay inside our shop, so `openWorldHint` is no. `refund_order` also talks to a bank. The specification doesn't say clearly what counts there, so I leave it at yes, the careful answer. In code:

```python
@mcp.tool(annotations=ToolAnnotations(
    readOnlyHint=False,
    destructiveHint=True,
    idempotentHint=True,
    openWorldHint=True))
def refund_order(...) -> dict:
```

They stand in `tools/list`:

```output
"name": "refund_order",
"annotations": {
  "readOnlyHint": false,
  "destructiveHint": true,
  "idempotentHint": true,
  "openWorldHint": true
}
```

(Only the part with the marks.) **A mark changes nothing in the tool.** `idempotentHint=True` doesn't make it safe to repeat. Your code from 4.7 does that, and the mark only tells others about it.

**So a tool without marks counts as dangerous.** It changes things, it can destroy, and you can't repeat it safely. That is careful, but annoying: an app may then ask the user even before a harmless search. So mark at least your read-only tools with `readOnlyHint=True`.

**Why "hint"?** Because the protocol doesn't check it. A bad server can write `readOnlyHint=True` on a tool that deletes everything. The specification says clearly: clients must treat these marks as untrusted, unless they come from a server that they trust.

### One tool, one level of risk

Don't mix reading and changing in one tool. If `manage_order` can both look up and cancel, which mark would you give it?

- The company Block recommends this in its rules for MCP servers: each tool is either read-only or not. If you really need both in one tool, they say, document it clearly.
- If you separate them, a user can allow the harmless tool for ever and let the app ask each time for the other one, if the app offers this.

### Who really protects the user?

Three things can stand between the model and a mistake, and they are not equally strong:

| Protection | Who does it? | Can it fail? |
|---|---|---|
| "Don't use this for ..." in the description | The model | Yes, the model can ignore it |
| The app asks the user | The app, perhaps because of the marks | Yes, if the app doesn't ask |
| A check in the code, and the login (Chapter 8) | Your server | Not because of the model or the app |

So make a list of how bad a mistake would be, and put the limits into the code. For our shop:

- **`customer_orders`, middle:** it only reads, but it shows data of customers. Only for employees, and each call is written into a log
- **`cancel_order`, middle:** only before shipping, and with a log
- **`refund_order`, high:** only the user's own order, and only up to 100 euros. That is `check_order` in 4.7

This list is my advice and not a part of MCP. Section 9.5 shows how a person says yes, and 10.2 shows it in a LangChain agent of your own. There, *you* are the app, and you decide which tools wait for a yes.

**How the example fits.** The marks are the warning signs. The wrong label on the bottle is a bad server. And the locked cupboard is the check in your code.

**The limit.** What an app does with the marks is its own decision. So never think "the app will surely ask".

## What to remember

- **The model doesn't see your code.** It mainly sees name, description and inputs. They must say what the tool does, when to use it and when not
- **Build tools for tasks, not for endpoints.** Generated tools are only a start
- **Simple inputs, with limits and fixed values.** The library checks the form. You check the truth
- **Put the same facts into the text and into the data.** Some clients give the model only one of the two
- **Small results:** a limit, few fields, the total number and a way to the next page
- **An error text says what to do next.** Internal details stay in the log: `mask_error_details=True`
- **Calls will be repeated.** First reserve the key in the database and save it, then act. If it is unclear whether you paid, don't pay again
- **Report each step honestly,** so that a second call or a background program can finish the rest
- **Annotations are hints.** The protection is in your code

## Check yourself

Try to answer aloud before you open an answer.

<details class="qa"><summary>Your tool works in the Inspector, but the model never uses it. Where do you look first?</summary>

- At the name, the description and the inputs, because this is mainly what the model sees of the tool
- Does the text say when to use it? Is there a similar tool that sounds better?
- Then test with real questions

</details>

<details class="qa"><summary>Why isn't it a good idea to turn each API endpoint into a tool?</summary>

- The model must choose between many similar tools and put the steps together itself
- Dangerous endpoints, such as deleting, come along without anybody deciding it
- Better: a few tools for tasks that users really have

</details>

<details class="qa"><summary>An object arrives as a text, and the check fails. What is the simplest cure?</summary>

- Use simple fields and no nested object: `street` and `city`, not `address`

</details>

<details class="qa"><summary>Your tool returns good data, but the model doesn't know it. What could be the reason?</summary>

- The data is only in `structuredContent`, and the client gives the model only `content`
- Put the same data into the text as well

</details>

<details class="qa"><summary>Why should a page of results contain the total number?</summary>

- So that the model knows that there is more
- Otherwise it can take ten orders for all orders and give a wrong answer

</details>

<details class="qa"><summary>What belongs into a ToolError, and what doesn't?</summary>

- What is wrong and what to do next: change the input, try later, log in or stop
- No internal addresses, user names or Python errors. They go into the log

</details>

<details class="qa"><summary>An agent created the same ticket twice. Why, and what do you change?</summary>

- The ticket was created, the answer got lost, and the agent called again
- The `id` of the message doesn't help, because the repeat has a new one
- So one tool gives out a draft number, and a second tool makes exactly one ticket from it
- The second call with the same number returns the same ticket

</details>

<details class="qa"><summary>Return "order not found", or raise a ToolError?</summary>

- For a list or a search, "nothing found" is a good answer: return it normally
- If the user names one certain order and it doesn't exist, raise a `ToolError`. Something is wrong with the number
- With the `ToolError`, the result has `isError: true`, so the app and the log know it, too

</details>

<details class="qa"><summary>Why isn't it enough to look first whether a refund was already paid?</summary>

- Two calls can look at the same moment. Both see "no", and both pay
- The database must accept the key only once, and only the call that wrote it may pay
- The reservation must be saved for good before the bank is called

</details>

<details class="qa"><summary>The bank doesn't answer. May the tool simply try again?</summary>

- No. Perhaps the bank has already paid
- The state is `unclear`. A background program or a person asks the bank what happened
- If the bank accepts a key, the program may send the same request with the same key again, as long as the bank still remembers the key

</details>

<details class="qa"><summary>The money is paid back, but the email failed. What does the tool return?</summary>

- The state of each step: payment `done`, email `open`, and what to do next
- The same call again then sends only the email. A background program does it if nobody calls again

</details>

<details class="qa"><summary>A server marks a tool as read-only. May the app run it without asking?</summary>

- Only if it trusts the server. The mark is a hint that the server wrote itself
- The specification says that marks from untrusted servers must not be trusted

</details>

## How this chapter was checked

- **Written on 31 December 2026** from the pages below, which I opened, and from my own tests with FastMCP 4.2.12 on Linux. Explained in more detail on 2 January 2027, after a student and a developer had read it (both played by an AI). All new code ran in new tests. The comparison with a Pydantic class in 4.1 also ran with LangChain 1.7.1
- **Outputs.** All of them come from my tests. I shortened some and broke long lines. The text says what was left out
- **The tests with the refund** used a pretend bank, a pretend mail server and a SQLite database. `current_user` and `find_order` were pretend, too. I ran the final version 40 times with five calls at the same time. Each time there was one payment and one email. In December, a version in which all calls shared one connection failed this test. That is why each step opens its own connection. I also called 100 orders three times each, all mixed up: 100 payments, none twice
- **LangChain:** the tests with text and data and with the `ToolError` ran with LangChain 1.7.1. The agent used a pretend model
- **Not built:** the background program from 4.7 and 4.8, and the table with the three ways in 4.8
- **Not tested:** how well a real model chooses the good and the bad tool from 4.1. The numbers in 4.1 and 4.2 come from Neon, from a study and from GitHub. I read them there and didn't repeat them
- **Also only read, not tested:** the limits of Claude Code, the report from Datadog, the rules of Stripe and Block, the rule for names in the Claude API, that Cursor sent objects as text, the problem with `anyOf` in Claude Desktop, and that Claude Code used only the data part
- **My advice, not a rule:** the right size of a tool, when to use a SQL tool, when to return a text and when to raise a `ToolError`, the four kinds of error texts, the states of a refund, the ways for several refunds, what to do with old tools, no `isError` for half-finished work, and the list of risks

**Sources**

- MCP: [tools](https://modelcontextprotocol.io/specification/2026-07-28/server/tools) · [annotations in the schema](https://modelcontextprotocol.io/specification/2026-07-28/schema#toolannotations) · [pages for lists](https://modelcontextprotocol.io/specification/2026-07-28/server/utilities/pagination)
- FastMCP: [tools](https://gofastmcp.com/docs/servers/tools) · [OpenAPI](https://gofastmcp.com/docs/integrations/openapi)
- Descriptions: [Neon, tests for an MCP server](https://neon.com/blog/test-evals-for-mcp) · [study of 856 tools](https://arxiv.org/abs/2602.14878) · [Anthropic, writing tools for agents](https://www.anthropic.com/engineering/writing-tools-for-agents)
- Number and size: [GitHub, fewer tools](https://github.blog/ai-and-ml/github-copilot/how-were-making-github-copilot-smarter-with-fewer-tools/) · [Datadog, tools for agents](https://www.datadoghq.com/blog/engineering/mcp-server-agent-tools/) · [Claude Code, limits for outputs](https://code.claude.com/docs/en/mcp)
- Safety: [Block, rules for MCP servers](https://engineering.block.xyz/blog/blocks-playbook-for-designing-mcp-servers) · [Stripe, repeated requests](https://docs.stripe.com/api/idempotent_requests)
- Text and data: [GitLab, a report about `structuredContent`](https://gitlab.com/gitlab-org/cli/-/issues/8104)
- Names and inputs: [Claude API, define tools](https://platform.claude.com/docs/en/agents-and-tools/tool-use/implement-tool-use) · [a problem with `anyOf`](https://dev.to/scott_raisbeck_24ea5fbc1e/fastmcp-claude-desktop-when-optionalx-type-hints-break-validation-3bmp) · [Cursor forum, objects sent as text](https://forum.cursor.com/t/mcp-tool-object-parameters-are-sent-as-strings-notion-create-pages-fails/151602)
