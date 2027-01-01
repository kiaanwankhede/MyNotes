# Chapter 4: How do I make tools that the AI uses correctly?

*You learn to write tools that a model picks at the right moment, fills in correctly and can safely call twice.*

> [!NOTE]
> **How to read this chapter**
> - You need Chapters 1 to 3, above all `tools/list`, `tools/call` and `isError` ([3.1](03-one-tool-call.md))
> - The chapter has nine short sections. Each one answers a question that comes up in real projects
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

`Annotated` and `Field` add information to an input. `Literal` is a list of allowed values. The value `other` is there on purpose: without it, a model might choose a reason that isn't true. This is what the client gets now:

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

(In both outputs I left out some fields and broke long texts into lines.)

**A checklist for each tool:**

- **Name:** a verb and a thing, such as `cancel_order`. Use only letters, digits, `_` and `-`. MCP also allows a dot, but the Claude API, for example, doesn't accept one
- **What it does,** in the first sentence
- **When to use it and when not,** above all if you have a similar tool
- **What comes back,** if the name doesn't make it clear
- **Inputs with clear names:** `order_id`, not `id`. With one example

**Does the model see anything else?** That depends on the app. Some also give it the `instructions` of the server (3.2) or the description of the result (4.4). The marks from 4.9 are mainly for the app. So don't hide anything important there.

**Does this really help?** Mostly yes, but not always. Here are two results from others, which I read but didn't repeat:

- The company Neon tests its MCP server with fixed questions. For two of its tools, the share of passed tests rose from about 60% to 100%. They say that they changed only the descriptions
- A study looked at 856 tools and found a weakness in 97.1% of the descriptions. On the whole, better descriptions helped. But in 16.67% of the cases the results got **worse**

So longer is not always better. Change one thing, test with real questions, compare.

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

**The problem.** Your company already has an API. A library can turn it into an MCP server with a few lines. It looks like a gift. Then the agent has 80 tools, picks the wrong ones and gets slow.

**An everyday example.** You want to renew your passport. In office A, one desk does everything. In office B you go to room 1 for a number, to room 2 with the number for a form, and to room 3 with the form. Each room works correctly. But you make all the steps, and at each door you can go wrong.

**Now the technical part.** I described a small shop API with seven endpoints and let FastMCP generate the server:

```python
mcp = FastMCP.from_openapi(
    openapi_spec=spec, client=client)
```

`spec` is the description of the API in the OpenAPI format. The result has seven tools, one for each endpoint:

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

(Name and description of each tool. My API description had no explaining texts, so FastMCP could only write the address there.)

Two things are bad here:

1. **The question "Where are Mira's orders?" needs at least three calls:** find the customer, list the orders, look at the shipments. After each call the model must read the result and choose the next step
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

(I tested this with a small invented `api` object. The output is the data part of the answer.) Three steps, one call. The order of the steps is in your code. You test it once, and the model can't mix it up. (My example is short. With many orders you also need a limit, see 4.5.)

**Careful: this tool is for employees in the service team.** Whoever may use it can look up every customer. A tool for customers must not have the input `email`. It takes the customer from the login (4.3).

**How many tools are too many?** The MCP specification gives no number.

- An example from practice: GitHub cut the standard tools of Copilot in VS Code from 40 to 13 and improved how the other tools are found. In their tests, these changes together raised the success rate by 2 to 5 percentage points, and the answers came faster.

If you really need many tools, there are two ways out.

- The server offers groups that the user can switch on and off in the settings.
- Or the agent first gets only a search tool and loads the others when it needs them (Chapter 10).

### One general SQL tool, or narrow tools?

In most cases, narrow tools. You may be asked this in an interview, so you should know both sides. You could give the agent a single tool, `run_sql(query)`. It could then try to answer every question about your data.

- **Narrow tools,** such as `customer_orders`: easy to check, easy to limit, hard to misuse. But they answer only questions that you thought of before
- **A general SQL tool:** answers questions that nobody planned. But the model can write a wrong or very expensive query, or read data that it shouldn't see. If the account may write, it can also change data

**My advice:** narrow tools for customers and for everything that changes data. A SQL tool only for analysis, for your own employees, and with a database account that can only read, and only what it needs. Section 6.2 shows how to do that.

### And documents?

For documents, one search tool is enough. If users ask about handbooks or contracts, you don't need a tool for each document. One tool, `search_handbook(question)`, finds the right passages and returns them **with their source**. Behind it is the search that you know from RAG.

**How the example fits.** Office B is the generated server. Office A is the tool for a task. The rooms are still there, but somebody else goes through them.

**The limit.** Don't go too far in the other direction. My advice: a good size is one task that a user would name in one sentence. Opinions differ about one tool with an input such as `action="cancel"` or `action="refund"`. Anthropic recommends this for steps that belong closely together, because the model then has fewer tools to choose from. I would never put harmless and dangerous steps into the same tool (4.9).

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

**An everyday example.** A paper form at a doctor's. On one form it says "Tell us about your complaints". On the other one there are boxes to tick, a field with eight small spaces for the date of birth, and "maximum 3". The second form comes back filled in correctly much more often.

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

**FastMCP forgives small mistakes.** I sent `limit="5"`, a text and not a number. It arrived in the function as the number 5. If you don't want that, there is the setting `strict_input_validation=True`.

### Nested inputs are the difficult case

Here the address is an object inside the input:

```python
class Address(BaseModel):
    street: str
    city: str

@mcp.tool
def change_address(
    order_id: str, address: Address
) -> str:
```

If the client sends a real object, all is well. But some clients or models send the object **as a text**. There are public error reports about this, for example for the app Cursor. I did the same on purpose:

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

(Shortened.) Look at `input_type=str`: everything is there, but it came as a text.

**The simplest cure is to have no nesting:**

```python
@mcp.tool
def change_address(
    order_id: str,
    street: str,
    city: str,
) -> str:
```

Three simple fields. There is no object left that could arrive as a text.

**And if you need a list,** for example an order with several items? A list of simple values, such as `list[str]`, is easy. If each item needs a number and an amount, you can't avoid an object. Then keep it one level deep and test it.

### Four more rules

- **Say the format.** For a date, use the type `date`, and write "for example 2026-12-31". When I sent "yesterday", FastMCP refused it
- **Give default values.** What the model leaves out, it can't fill in wrongly
- **Don't ask the model for what you know already.** Who the user is comes from the login (Chapter 8) and never from an input. Otherwise the model could write any name there
- **Look at the real result.** An input that can be a date or nothing (`date | None` in Python) becomes two alternatives in the schema (`anyOf`). A developer reported that this failed in Claude Desktop with a list. So test with the app that your users have

**How the example fits.** The schema is the form. `Literal` gives the boxes to tick, and `le=50` is "maximum 3". The check at the counter happens before the doctor sees the form.

**The limit.** The schema checks the form, not the truth. `A99` has the right form and may still not exist. And the order may belong to another customer. Your code must check both.

**And later?** Then be careful with changes, because a live tool has users. A new input with a default value usually breaks nothing. If you rename an input or make a new one required, old descriptions and saved prompts no longer fit. Then it is better to build a new tool next to the old one and to remove the old one later.

## 4.4 What should a tool give back?

> [!IMPORTANT]
> **🎤 "How does structured output work in MCP?"**
>
> A result can have two parts.
>
> - `content` is a list of parts such as text or pictures, mostly for the model.
> - `structuredContent` is data for programs, and an output schema describes its form.
> - If I return data, I put the same facts into both parts, because I don't know which part a client gives to the model.
> - In FastMCP, a return type at my function is enough for both.

**The problem.** You return a table with nice data. The program shows it correctly, but the model answers "I found an order", without any details. It never saw the data.

**Now the technical part.** Give your function a precise return type:

```python
@dataclass
class Order:
    order_id: str
    status: str
    total: float

@mcp.tool
def get_order(order_id: str) -> Order:
    """Get one order."""
    return Order(
        order_id, "shipped", 49.9)
```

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

(I broke the text into lines and left out `isError` and `resultType`.) The same data twice: once as text, once as data. The return type also becomes the **output schema**. It stands in `tools/list`, so a program knows before the first call that `total` is a number.

**Why twice?** Because some apps give the model only the text, and others only the data. To see it, I built a tool that puts different things into the two parts: the text "Order found.", and the status only in the data. Then I called it with LangChain's adapter:

```output
content:  "Order found."
artifact: {"structured_content":
            {"order_id": "A17",
             "status": "shipped"}}
```

(Of `content` I show only the text.) In LangChain, the model gets `content`.

- The `artifact` stays in your program. So the model never learns that the order was shipped.
- Other clients can do it the other way round and use only the data. In December 2025, a user of GitLab's MCP server reported this for Claude Code. You don't know them all.

**So put everything that the model needs into both parts.**

- With a normal return type, FastMCP does this for you.
- The specification also recommends to repeat the data as JSON in the text, so that older clients can read it.

**A promise that you must keep.** If you announce a schema, the result must fit. I left out `total` in a test. FastMCP's client refused the whole result. The message contained `'total' is a required property`. According to the specification, other clients should check this too, but they don't have to.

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

**An everyday example.** You ask in the accounts department what you paid in May. Somebody puts the whole filing cabinet in front of you. The answer is in there. But you asked for one number.

**Now the technical part.** I let a tool return all 2,000 test orders with ten fields each. The text part alone had **473,846 characters**. Then I built the tool like this:

```python
@mcp.tool
def find_orders(
    status: Literal["open", "shipped"],
    limit: Annotated[
        int, Field(ge=1, le=50)] = 10,
    after: str | None = None,
) -> dict:
```

The inside filters by status, takes the next orders after `after` (ten if the model says nothing), and returns only two fields for each: the number and the price. I asked for the open orders:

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

(I left out seven orders.) This text has **337 characters**. And the model knows everything it needs:

- **`count: 1500`** says that this is not all. Without this number, a model could take the ten for the whole list
- **`next_after`** says how to go on. In the next call, the model sends `after="A13"` and gets the orders from A14. On the last page, `next_after` is `null`. Then there is nothing more. This works only if the orders always come in the same fixed order

**Five tools for smaller results:**

1. **A limit that is always on,** with a maximum that the model can't exceed (4.3)
2. **Only the fields that help.** Nobody needs the internal warehouse code for "Where is my order?"
3. **Filters** in the tool, so that the search happens in the database
4. **A calculated answer.** For "How much did we sell in May?", return the sum and not the orders
5. **A file** for everything that a person wants to have completely

**What do the apps do with results that are too big?** Each one is different. Claude Code, for example, saves a text result in a file if it has more than 25,000 tokens or more than 50,000 characters. The model then gets only the path of the file. (Both limits can be changed.) Don't rely on that. Another app may cut the text off, and you wouldn't even notice.

**A detail from practice:** ten rows are not always small. The company Datadog writes that a few very long log entries were enough to fill the context. They now limit a page by its **size** and not by the number of rows.

**How the example fits.** The cabinet is the full list. The number for May is the calculated answer. And "there are 1,500 in total, shall I bring the next ten?" is a page.

**The limit.** If the model leafs through 150 pages, nothing is gained. Then the tool is missing a filter or a calculation.

> [!NOTE]
> **Not the same:** MCP itself also has pages, for long lists, for example of **tools** in `tools/list`. Normally the client handles that. For the results of your own tools, you build the pages yourself.

## 4.6 What if a tool fails?

> [!IMPORTANT]
> **🎤 "How do you handle errors in an MCP tool?"**
>
> - I return them as a result with `isError: true` and a text that tells the model what to do next: change the input, try later, let the user log in, or stop.
> - Internal details such as addresses or stack traces go into my log and not to the model.
> - In FastMCP I raise a `ToolError` for messages that the model may see, and I switch on `mask_error_details`, so that the text of unexpected errors is hidden.

**The problem.** The tool says "Internal error". The model tries it again. And again. Or it invents an answer, because it doesn't know what else to do.

**An everyday example.** You stand at a ticket machine and want to pay. It shows "Error 5". So you put the card in again, five times. The machine next to it shows "This card has expired. Please use another card or cash." You know at once what to do, and also what is no use.

**Now the technical part.** You know the two kinds of errors from 3.1. Here it is about the second kind, the one that the model can read. For that, FastMCP has `ToolError`:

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

### Four kinds of trouble, four kinds of messages

A model can't know whether trying again helps. So tell it:

- **Change the input:** "Order Z99 doesn't exist. Ask for the number on the invoice."
- **Try later:** "The warehouse system is busy. Try once more. If it fails again, tell the user to come back later."
- **Log in:** "The user isn't logged in to the shop. Ask them to log in, then try again."
- **Stop:** "This order was already shipped and can't be cancelled. Don't try again. Offer a return."

**A model has no clock.** If you write "try again in one minute", it will probably call again at once. So let your code do the waiting: for a tool that only reads, the tool itself can try again once or twice after a short pause. The model hears about it only if that doesn't help.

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

The secret is safe. But for the model this is "Error 5": it doesn't know what to do. So this setting is only the safety net. Where you know that something can fail, **catch the error, write the details into your log, and give the model a useful text**:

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

`ref` is a short random number. `log.exception` writes the number and all the details into the log of your server. The model gets this text, again with `isError: true`:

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

**How the example fits.** "Error 5" is the masked error. "Please use another card" is your `ToolError`. And the number `793faf` is what the technician needs.

**The limit.** "Don't try again" is only a request to the model. If something really must not happen twice, you need the next section.

## 4.7 Why did it book twice?

> [!IMPORTANT]
> **🎤 "An agent creates duplicate tickets after network problems. Fix it."**
>
> The first call did its work, but the answer got lost, so the call came again.
>
> - I make the tool idempotent: each action has a key, and the database accepts each key only once. A second call does no new work and tells the present state.
> - For a refund, the key can be the order number. For a ticket, my server first gives out a draft number.
> - If I don't know whether the first try worked, I don't simply try again. I ask the other system first.

**The problem.** The agent pays back 30 euros. The bank does it. Then the connection breaks, and the answer never arrives. The agent thinks: "That didn't work", and calls again. Now the customer has 60 euros.

**An everyday example.** You press the button of a lift. Nothing happens, so you press again. The lift comes only once. At a coffee machine it is different: you press twice and pay twice. A good tool is like the lift.

**Now the technical part.** The word for this is **idempotent**: calling it twice has the same effect as calling it once. Reading is usually harmless. The dangerous tools are those that pay, send, order or create.

**Who repeats a call?** More of them than you think:

- **The model,** because it reads an error text and tries again
- **The program around it,** because the answer got lost or came after the time limit (3.1). It may even start the second call while the first one is still running
- **The user,** who writes "please do it again"

So two calls can also run **at the same time**.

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

This list is a small table in the database. For each order and each step it has one line:

```python
"""create table steps(
    order_id text,
    step text,
    state text,
    changed text,
    primary key (order_id, step))"""
```

`changed` is the time of the last change. We need it later.

- But the last line is the important one: a `primary key` can exist only once. So there can be only one line for "A17, payment".
- Two calls can **look** at the same moment, but they can't both **write** this line: the database lets one of them go first and refuses the other.
- Here the order number is our key, because our shop allows only one refund for each order.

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
- **`with connect()`** opens a connection just for this step, and at the end it saves the line for good. This must happen **before** the bank is called. If the line isn't saved yet and the program crashes, it is gone, and the next call pays again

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

**What does the model have to read** if the payment isn't done? As you know from 4.6: what is wrong and what to do next. So we write one text for each case:

```python
NEXT = {
    "running": "The refund is still "
        "being worked on. Ask once "
        "more. If nothing changes, "
        "tell the user that a person "
        "will check it.",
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

And this is the tool, first half:

```python
@mcp.tool
def refund_order(order_id: str) -> dict:
    """Pay back one complete order and
    send a confirmation by email.

    Use this only when the user clearly
    asks for a refund. If the answer
    got lost, call it again: it never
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
```

Read it from top to bottom:

1. **`check_order`** stands for the checks from 4.3: does the order exist, and may this user do this? It must also see to it that `a17` and `A17` don't become two keys. The amount isn't an input. Your code takes it from the order
2. **Only the call that gets the line pays.** `save` then writes down how it ended
3. **Every call,** the first and the second one, looks at the state. If the payment isn't done, the model gets the text from `NEXT`

The email and the `return` come in 4.8. Again two calls at the same time:

```output
{"order_id": "A17",
 "payment": "done", ...}
"The refund is still being worked on.
 Ask once more. If nothing changes,
 tell the user that a person will
 check it."
bank paid: A17
```

(I left out the field for the email. The second answer is the text of a result with `isError: true`.) One payment. The second call sees that somebody is already working on it.

### What if it is unclear whether the bank paid?

Then nobody may pay again until somebody has asked the bank. In another test, the pretend bank didn't answer in time. **Perhaps the money is gone, perhaps not.** The next call didn't pay again, and the state stayed `unclear`. That is what we want.

The same goes for a crash. I stopped the program in the middle of the payment and started it again. The line still said `running`, and nobody paid a second time.

But **nobody finishes it either**. So you need a small program in the background, or a person. It looks for lines that have been `running` or `unclear` for a long time. That is what the column `changed` is for. Then it asks the bank what really happened, and corrects the line. In the same way, a person can set a refused refund free again.

**Isn't there an easier way?** Sometimes.

- Some payment services accept a key as well. With Stripe it is called `Idempotency-Key`. If the same request comes again with the same key, Stripe doesn't make the same payment a second time.
- That is why `pay_back` in the code gets a key such as `refund-A17`.
- With such a service, the background program can simply send **the same request with the same key** again.

But read the rules of your service:

- Stripe's older API may forget a key after 24 hours, and then the same request counts as new.
- It also remembers errors: if the first try ended with a server error, the same key brings back the same error.

### What if there can be several refunds?

Then the order number isn't enough as a key, because a second refund can be right. You have three ways:

- **A smaller thing as the key:** "order A17, item 2". One item can be paid back only once. This is the simplest way, if it fits your shop
- **The program around the model gives the key.** It makes one key for each wish of the user and sends it with each repeat. The model doesn't see it
- **Two tools.** `prepare_refund` pays nothing and returns a number, such as `R-ce84`. `pay_refund` pays exactly this number, and only once. If its answer gets lost, the agent repeats it with the same number

**Two tools have a weak point.** If the agent starts again from the beginning, it gets a second number, and the money could be paid twice.

- "First look for an open refund" doesn't help enough: the first one may already be paid. Your program can't know whether "10 euros for A17" is a repeat or a new wish.
- So if there is already a refund for this order, `prepare_refund` should name it, and a **person** should say yes before the next one is paid.

**Can the model invent the key itself?** Be careful with this. At the second try, it could simply invent a new one, and then the protection is gone. A key that your server gives out, or that comes from the thing itself, is safer.

**How the example fits.** Pressing the button is the call. The light in the button is the line in the table: it says that the lift is already on its way.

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

**Now the technical part.** This is the second half of the function from 4.7:

```python
    if reserve(order_id, "email"):
        try:
            send_email(order_id)
            save(order_id,
                 "email", "done")
        except Exception:
            log.exception("email")
            release(order_id, "email")
    return {
        "order_id": order_id,
        "payment": "done",
        "email":
            state(order_id, "email"),
    }
```

The program comes to this point only if the payment is done. `state` reads the state of a step and says `open` if there is no line yet. The email is also reserved first, so that two calls don't send it twice. If sending fails, `release` deletes the line. Then the step is open again, and the next call may try it.

**Why does the email get another try and the payment doesn't?** Because a second email is annoying, and a second payment costs money.

My pretend mail server was down at first:

```output
{"order_id": "A17",
 "payment": "done",
 "email": "open"}
```

Now the agent can tell the customer the truth: "The money is paid back. The confirmation isn't sent yet." Then I switched the mail server on and made **the same call again**:

```output
{"order_id": "A17",
 "payment": "done",
 "email": "done"}
bank paid: A17
```

The email went out, and there was no second payment. The function did only what was still open.

**And who makes this second call?** Perhaps the agent, if the result tells it to. But don't rely on that, because the chat may be over. The safe way is again the program in the background: every few minutes, it looks for orders whose payment is done and whose email is not.

**Is this an error, with `isError: true`?** The specification doesn't say anything about half-finished work. My advice: no, if the main thing worked. If the payment itself fails, then yes, as in 4.7. The result with one state for each step says more than the word "error", and the agent is less likely to start again.

**Which way for which case?** That depends on whether you can repeat the rest, and whether everything is in one database:

- **Finish the rest later:** if the rest can be repeated, such as an email
- **Undo the first step:** if both or nothing must happen. In interviews you hear the words *compensation* for this and *saga* for the whole pattern. You reserved a flight, but there is no hotel. So the tool gives the flight back. This can fail as well. Then save that too, and let a person look at it
- **One transaction:** if all steps are in **the same database**. Then the database itself makes sure that all of them happen or none. This doesn't work across a bank and a mail server

**The same rule helps with lists.** If a tool cancels ten orders and two fail, return which eight worked and why the other two didn't.

**Why not two tools, `pay_back` and `send_email`?** Because then the model has to think of the second one. If steps always belong together, put them into one tool. If a person should decide in between, make two.

**How the example fits.** The delivery note is the result with one state for each step. "Will come on Friday" is the background program that does the rest.

**The limit.** The mail server and your database don't share one memory. If the email goes out, but the program crashes before it writes `done`, the line says `running`, and nobody knows whether the customer got the email. If only the writing fails, the email may go out twice. For a confirmation, you can live with that. If the mail service accepts a key, as Stripe does, use it: then this gap closes, too.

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

**An everyday example.** Bottles with cleaning liquid have warning signs. They help you to be careful. But a sign doesn't make the liquid harmless. And if somebody fills acid into a water bottle, the label is simply wrong.

**Now the technical part.** The marks are called **annotations**:

```python
@mcp.tool(annotations=ToolAnnotations(
    readOnlyHint=False,
    destructiveHint=True,
    idempotentHint=True,
    openWorldHint=False))
def cancel_order(...) -> str:
```

They stand in `tools/list`:

```output
"name": "cancel_order",
"annotations": {
  "readOnlyHint": false,
  "destructiveHint": true,
  "idempotentHint": true,
  "openWorldHint": false
}
```

(Only the part with the marks.) What they mean, and what counts if you write nothing:

- **`readOnlyHint`:** the tool changes nothing. Without a mark: `false`
- **`destructiveHint`:** it can delete or overwrite something. Without a mark: `true`. It counts only if the tool isn't read-only
- **`idempotentHint`:** calling it twice does no more than calling it once with the same inputs (4.7). Without a mark: `false`. This one, too, counts only if the tool isn't read-only
- **`openWorldHint`:** it deals with the outside world, for example with web pages. Without a mark: `true`

**So a tool without marks counts as dangerous.** It changes things, it can destroy, and you can't repeat it safely. That is careful, but annoying: an app may then ask the user even before a harmless search. So mark at least your read-only tools with `readOnlyHint=True`.

**Why "hint"?** Because the protocol doesn't check it. Some companies look at servers before they put them into their list, but you can't count on that. A bad server can write `readOnlyHint=True` on a tool that deletes everything. The specification says clearly: clients must treat these marks as untrusted, unless they come from a server that they trust.

### One tool, one level of risk

Don't mix reading and changing in one tool. If `manage_order` can both look up and cancel, which mark would you give it?

- The company Block recommends this in its rules for MCP servers: each tool is either read-only or not. If you really need both in one tool, they say, document it clearly.
- If you separate them, a user can allow the harmless tool for ever and let the app ask each time for the other one, if the app offers this.

**My advice: make your own list as well.** The four marks don't say how bad a mistake would be. For each tool of our shop, I would write down:

- **`customer_orders`, middle:** it only reads, but it shows data of customers. Only for employees, and each call is written into a log
- **`cancel_order`, middle:** only before shipping, and with a log
- **`refund_order`, high:** up to 100 euros, above that a person decides (the short code in 4.7 doesn't have this limit yet)

This list is not a part of MCP. It is a plan for your code: the limits stand in the **server**, not only in the description. Section 9.5 shows how a person says yes.

**How the example fits.** The marks are the warning signs. The wrong label on the bottle is a bad server. And what really protects you is not the sign but the closed bottle: the check in your code.

**The limit.** What an app does with the marks is its own decision. Some ask the user, some don't. So never think "the app will surely ask".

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
- No internal addresses, user names or stack traces. They go into the log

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

- The state of each step: payment `done`, email `open`
- The same call again then sends only the email. A background program does it if nobody calls again

</details>

<details class="qa"><summary>A server marks a tool as read-only. May the app run it without asking?</summary>

- Only if it trusts the server. The mark is a hint that the server wrote itself
- The specification says that marks from untrusted servers must not be trusted

</details>

## How this chapter was checked

- **Written on 31 December 2026** from the pages below, which I opened, and from my own tests with FastMCP 4.2.12 on Linux
- **Outputs.** All of them come from my tests. I shortened some and broke long lines. The text says what was left out
- **The tests with the refund** used a pretend bank, a pretend mail server and a SQLite database. I ran the final version 40 times with five calls at the same time. Each time there was one payment and one email. An earlier version, in which all calls shared one connection, failed this test. That is why each step opens its own connection. I also called 100 orders three times each, all mixed up: 100 payments, none twice
- **LangChain:** the test with text and data ran with LangChain 1.7.1
- **Not tested:** how well a real model chooses the good and the bad tool from 4.1. The numbers in 4.1 and 4.2 come from Neon, from a study and from GitHub. I read them there and didn't repeat them
- **Also only read, not tested:** the limits of Claude Code, the report from Datadog, the rules of Stripe and Block, the rule for names in the Claude API, that Cursor sent objects as text, the problem with `anyOf` in Claude Desktop, and that Claude Code used only the data part
- **My advice, not a rule:** the right size of a tool, when to use a SQL tool, the four kinds of error texts, the states of a refund, the ways for several refunds, what to do with old tools, no `isError` for half-finished work, and the list of risks

**Sources**

- MCP: [tools](https://modelcontextprotocol.io/specification/2026-07-28/server/tools) · [annotations in the schema](https://modelcontextprotocol.io/specification/2026-07-28/schema#toolannotations) · [pages for lists](https://modelcontextprotocol.io/specification/2026-07-28/server/utilities/pagination)
- FastMCP: [tools](https://gofastmcp.com/docs/servers/tools) · [OpenAPI](https://gofastmcp.com/docs/integrations/openapi)
- Descriptions: [Neon, tests for an MCP server](https://neon.com/blog/test-evals-for-mcp) · [study of 856 tools](https://arxiv.org/abs/2602.14878) · [Anthropic, writing tools for agents](https://www.anthropic.com/engineering/writing-tools-for-agents)
- Number and size: [GitHub, fewer tools](https://github.blog/ai-and-ml/github-copilot/how-were-making-github-copilot-smarter-with-fewer-tools/) · [Datadog, tools for agents](https://www.datadoghq.com/blog/engineering/mcp-server-agent-tools/) · [Claude Code, limits for outputs](https://code.claude.com/docs/en/mcp)
- Safety: [Block, rules for MCP servers](https://engineering.block.xyz/blog/blocks-playbook-for-designing-mcp-servers) · [Stripe, repeated requests](https://docs.stripe.com/api/idempotent_requests)
- Text and data: [GitLab, a report about `structuredContent`](https://gitlab.com/gitlab-org/cli/-/issues/8104)
- Names and inputs: [Claude API, define tools](https://platform.claude.com/docs/en/agents-and-tools/tool-use/implement-tool-use) · [a problem with `anyOf`](https://dev.to/scott_raisbeck_24ea5fbc1e/fastmcp-claude-desktop-when-optionalx-type-hints-break-validation-3bmp) · [Cursor forum, objects sent as text](https://forum.cursor.com/t/mcp-tool-object-parameters-are-sent-as-strings-notion-create-pages-fails/151602)
