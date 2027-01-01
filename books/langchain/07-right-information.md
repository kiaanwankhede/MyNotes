# Chapter 7: How do I give the model the right information? (context and RAG)

*Your agent has tools, middleware and a memory. But it still says "30 days" when your handbook says 25. Most wrong answers don't come from a bad model. They come from missing, old or too much information. This chapter shows how the right information gets into the request: from your documents, from your database, and without drowning the model in text.*

*Short on time? Read the nine 🎤 answers, the five steps of RAG in 7.5, the three checks in 7.6, and "What to remember".*

> [!NOTE]
> You need `create_agent`, tools and the context from Chapter 4, and middleware from Chapter 5. The answers of the model come from a small practice server on my computer, as before. But the search in the documents from 7.5 on is real, and its mistakes are real, too. `Context`, `ToolRuntime` and `my_leave_days` come from 4.7, and `show` from 4.2.

## 7.1 What does the model really see?

> [!IMPORTANT]
> **🎤 "What is context engineering?"**
>
> It means giving the model the right information for this one call, in a form that it can use.
>
> - The model sees only what is in the request: the system prompt, the messages, the tool descriptions, and the output schema.
> - Two things go wrong. Something is missing, and the model guesses. Or there is too much, and the important part gets lost.
> - So when an answer is wrong, I first look at the request, and only then at the model.

**The problem.** Asha asks how many unused days she can take into next year. The agent says "ten". Your handbook says five. Do you need a better model? **Probably not. First look whether the rule was in the request at all.** LangChain's own page says the same: when agents fail, it is more often missing context than a weak model.

**An everyday example.** You ask a very good lawyer a question on the phone, but you forget to mention your contract. The answer sounds good and is useless. And if you send 800 pages and say "it is somewhere in there", you don't get a better answer either. The lawyer needs the right three pages.

**Now the technical part.** In each call, the model gets one request. It has four parts:

| Part | What is in it | In this book |
|---|---|---|
| **System prompt** | Rules, role, date, facts about the user | 4.6, 7.2 |
| **Messages** | The chat, tool calls and their results | 6.4, 7.4 |
| **Tools** | Name, description and inputs of each tool | 4.5, 7.3 |
| **Answer form** | The schema, if you want data | 3.3, 4.9 |

Nothing else. The model doesn't see your database, your files, the state or the context of LangChain. If it should know something from there, your code must put it into one of these four parts.

You can look at the request with a small middleware:

```python
from langchain.agents.middleware import (
    wrap_model_call,
)

@wrap_model_call
def look(request, handler):
    print("prompt:",
          request.system_prompt)
    for m in request.messages:
        print(f"{m.type}: {m.text[:50]}")
    print("tools:", [
        t.name for t in request.tools
    ])
    return handler(request)
```

Now ask an agent with this middleware your question:

```python
agent = create_agent(
    model=model,
    tools=[my_leave_days],
    system_prompt="You help with leave.",
    middleware=[look],
)
result = agent.invoke({"messages": [
    HumanMessage("How many unused days "
                 "can I keep?")
]})
```

```output
prompt: You help with leave.
human: How many unused days can I keep?
tools: ['my_leave_days']
```

Here you see the mistake at once: the rule about unused days is nowhere. (`look` prints only the names of the tools. The model also gets their descriptions.) The model can only guess. (Put `look` last in the list. Then it also sees what the other middleware has changed, see 5.2. In production you look at the trace, 4.4.)

### Why not simply send everything?

**Because more text makes the answers worse, and you pay for it with each call.** Anthropic calls this *context rot*: the more tokens are in the context window (everything that the model reads in one call, 2.3), the worse the model finds a single fact in them.

- This happens with all models, with some more and with some less.
- So the goal isn't "as much as possible". The goal is the smallest amount of text with which the model can answer well.

**How the example fits.** The phone call is the request. The contract is the missing part, and the 800 pages are too much context.

**The limit.** The right information is necessary, but it isn't a guarantee. The model can have the right page and still read it wrong (7.9).

## 7.2 How do I change the prompt for each user?

> [!IMPORTANT]
> **🎤 "How do you adapt the system prompt at run time?"**
>
> With a middleware that builds the prompt before each model call. LangChain has `dynamic_prompt` for this.
>
> - It can read the context, the state and the store, so I can put in today's date, the language, or the country of the user.
> - I keep the fixed part first and the changing part last, because providers charge less for a beginning that repeats.
> - And I never put rights only into the prompt. What a user may do is checked in the tool.

**The problem.** The prompt in `create_agent` is written once, when the agent is built. But Asha works in Pune and wants short answers in English. Ben works in Berlin, and other public holidays count for him. And the date changes each day. Do you need one agent for each user? **No. One agent is enough, and a small function builds its prompt new for each call.**

**An everyday example.** An actor plays the same role each evening. But before the play, somebody hands them a note: "Today: school class from Berlin, speak slowly." The role stays, the note changes.

**Now the technical part.** You know `dynamic_prompt` from 6.6. There it brought in the facts from the store. Here it reads the context that your app passes in (4.7):

```python
from dataclasses import dataclass
from datetime import date
from langchain.agents.middleware import (
    dynamic_prompt,
)

@dataclass
class Person:
    employee_id: str
    country: str
    language: str

@dynamic_prompt
def prompt_for(request):
    me = request.runtime.context
    today = date.today().isoformat()
    return (
        "You help with leave. "
        "Answer in two sentences.\n"
        f"Today is {today}.\n"
        f"The user works in {me.country}."
        f" Answer in {me.language}."
    )
```

- **The return value is the whole system prompt.** If you also pass `system_prompt=` to `create_agent`, it is replaced. If you want to keep it, begin your text with `request.system_prompt`
- **`request.runtime.context`** is what you pass with `context=` in `invoke`. It comes from the login and your database, not from the model

The agent is built once, and then it serves everyone:

```python
agent = create_agent(
    model=model,
    tools=[],
    middleware=[prompt_for, look],
    context_schema=Person,
)
question = {"messages": [
    HumanMessage("Is Friday free?")
]}
for person in [
    Person("E17", "India", "English"),
    Person("E20", "Germany", "German"),
]:
    agent.invoke(question,
                 context=person)
```

```output
prompt: You help with leave. Answer in two sentences.
Today is 2027-01-01.
The user works in India. Answer in English.
human: Is Friday free?
tools: []
prompt: You help with leave. Answer in two sentences.
Today is 2027-01-01.
The user works in Germany. Answer in German.
human: Is Friday free?
tools: []
```

### What belongs in there, and what doesn't?

**Short facts that the model needs for its words. Not rights, and not things that change with every second.**

| Put it in | Better not |
|---|---|
| Today's date | The time with seconds |
| Country, language | "This user may approve leave" |
| Two or three facts about the user | The whole profile: 80 fields that nobody needs (7.1) |

- **The time with seconds** makes the beginning of each request different. Then the cheaper price for a repeated beginning is gone (8.7). Put the fixed rules first and the changing lines at the end
- **Whose today?** `date.today()` is the date of your server. In Pune it can already be tomorrow. If that matters, calculate the date with the time zone of the user
- **Rights** belong in the tool (4.7). A sentence in the prompt is only a request to the model. A clever message of a user can talk it out of it (9.2)

**How the example fits.** The role is the fixed part of the prompt, the note is what your function adds, and the person who writes the note is your app, not the audience.

**The limit.** If the prompts for two groups have almost nothing in common, one function with many `if` lines gets confusing. Then two agents are easier to understand and to test.

## 7.3 I have 60 tools. What now?

> [!IMPORTANT]
> **🎤 "Your agent has 60 tools. Is that a problem?"**
>
> Yes, for two reasons.
>
> - All descriptions are sent with each call, so it costs tokens.
> - And the model takes the wrong tool more often if many look similar.
> - First I clean up and join tools that belong together.
> - Then I show only the tools that fit: by role or step with my own code, or with a small model that chooses first, or with a search tool.
> - But hiding isn't protecting. A hidden tool must still check the rights itself.

**The problem.** Your agent began with leave. Now it also books rooms, orders laptops and reads the travel rules, and MCP servers bring more tools (4.10). In the end there are 60. Must the model see all of them in each call? **No. Show it only the few that fit this question.**

What do 60 tools cost? **About 4,300 tokens with each call, before anybody has asked a question.** That is LangChain's estimate for 60 small tools that I built, each with one line of description and two inputs. OpenAI recommends fewer than 20 tools at the start of a turn, and calls this a soft suggestion.

**An everyday example.** In a workshop, 60 tools hang on the wall. The carpenter takes four of them to the table for this job. If all 60 lay on the table, the carpenter would search longer and sometimes take the wrong one.

**Now the technical part.** Before you use any technique: **clean up.** Do you need `get_leave_days`, `get_leave_rest` and `check_leave` as three tools? No. One good tool is better than three similar ones. After that, there are three ways:

| Way | Who chooses? | Good if |
|---|---|---|
| **1. Own rule** | Your code | You know it from the role or the step |
| **2. Small model** | A cheap model, before each call | The question decides |
| **3. Tool search** | The model itself, with a search | There are very many tools |

### 1. Your own rule

You already know this from 5.4: a hook takes tools out of the list. Here the country decides: our two travel tools only work in Germany.

```python
TRAVEL = {"book_train", "book_hotel"}

@wrap_model_call
def fitting_tools(request, handler):
    me = request.runtime.context
    tools = [
        t for t in request.tools
        if t.name not in TRAVEL
        or me.country == "Germany"
    ]
    return handler(
        request.override(tools=tools)
    )
```

This costs nothing, is fast, and you can test it. Take it whenever you can write the rule down. And remember the result from 5.4: **hidden isn't locked.** If the model asks for a hidden tool anyway, for example because it remembers it from earlier in the chat, the tool runs. So the tool itself must check the rights (9.8).

### 2. A small model chooses first

`LLMToolSelectorMiddleware` asks a cheap model before each call: which of these tools fit the question?

```python
from langchain.agents.middleware import (
    LLMToolSelectorMiddleware,
)

choose = LLMToolSelectorMiddleware(
    model=small_model,
    max_tools=3,
    always_include=["my_leave_days"],
)
```

(`small_model` is a second, cheaper model, made with `init_chat_model` as in 6.4.) The small model may choose **up to** three tools. The ones in `always_include` come on top. So here the big model sees four at most. In my test with 12 tools, the prepared small model named two, and with the fixed one the big model got 3 and not 12.

The price: one more model call before **each** call of the big model, so also before each round of the loop. The small model sees only the last message of the user, and no tool results. So it can't know that step 2 now needs another tool. And if the small model invents a name that doesn't exist, the run stops with a `ValueError: Model selected invalid tools`. So catch errors, as always (5.1).

### 3. The model searches for tools

Here the model sees only one extra tool, `tool_search`. If it needs something, it searches, and the tools that were found are added:

```python
from langchain.agents.middleware import (
    ToolSearchMiddleware,
)

agent = create_agent(
    model=model,
    tools=[my_leave_days,
           book_room, order_laptop],
    middleware=[ToolSearchMiddleware(
        searchable_tools=[
            "book_room", "order_laptop",
        ],
    )],
    context_schema=Context,
)
```

This is what the model saw in each round:

```output
round 1: tool_search, my_leave_days
  model wants: tool_search
    {"query": "meeting room"}
round 2: tool_search, my_leave_days,
         book_room
  model wants: book_room {"floor": 2}
```

Normally it searches by **words**, not by meaning. When my practice model searched for "conference space", the answer was "No matching tools. Try other words." So write words that people really use into the descriptions. The middleware can also search by meaning, with an embedding model (7.5). In version 1.7.1 it is still in **beta** and shows a warning, so it can change.

My advice: clean up first, then way 1. If you can't write a rule, because only the question decides, take way 2. Take way 3 for a really large collection, for example from several MCP servers.

**How the example fits.** The wall is the list of all tools, the table is this request. Way 1 is a fixed list for each job, way 2 is an assistant who brings the tools, and way 3 is the carpenter who looks on the wall.

**The limit.** If the list of tools changes during a chat, the beginning of the request changes, too, and you pay the full price for it again (8.7). And if the choice is wrong, the model doesn't know that the right tool exists. It then says "I can't do that". So log what was chosen.

## 7.4 A tool returns 50 pages. What now?

> [!IMPORTANT]
> **🎤 "A tool result is huge. How do you handle it?"**
>
> The model should get only what it needs to decide.
>
> - So first I make the result smaller: fewer fields, a limit, and a hint that there is more.
> - If the next tool needs the full data, I keep it in the state, and the model gets a short message. So it never copies the data.
> - If the model must work with the content, I save the result, show it the beginning, and give it a tool that searches in it.
> - And old results can be cleared.

**The problem.** Asha says: "Send the leave report to HR." The tool `load_report` returns 25,000 characters.

- They go into the messages, and from then on they are sent again with each call.
- And then the model should pass them to `mail_report`, so it writes all 25,000 characters once more, word for word, as the input of the next tool. That is slow, expensive, and it can make mistakes while copying.

How do you avoid this? **The data stays in your code, and the model gets only a short message about it.**

**An everyday example.** You ask a colleague to send a heavy box to another office. They don't read the contents aloud to you, and you don't repeat them. They say: "Box 14 is ready." You say: "Send box 14 to HR."

**Now the technical part.** There are five tricks. Take the first one always, and the others if you need them.

### 1. Make the result smaller

**Return only what the model needs to decide.** That was already the advice in 4.5. In practice:

- Only the fields that matter: 4 and not 200
- A limit, for example 20 rows, and a sentence at the end: "There are 480 more. Ask for a month to see fewer."
- Text and not raw HTML or JSON with empty fields

The sentence at the end is important. Without it, the model thinks that 20 rows are everything, and says so to the user.

### 2. Your app needs all the data, the model doesn't

**Return two things: a text for the model and an artifact for your code.** You know this from 4.8. The artifact stays at the tool message, and it isn't sent to the model:

```python
@tool(
    response_format=(
        "content_and_artifact"
    )
)
def leave_rows(year: int):
    """Read all leave of one year."""
    rows = [{"day": i}
            for i in range(500)]
    text = f"{len(rows)} rows for {year}."
    return text, rows
```

I checked the request: the model got `500 rows for 2027.`, and my code found all 500 rows in `message.artifact`, for example to draw a table on the page.

- But the artifact is saved together with the chat. So it isn't a place for very large data.
- And think of data protection: who may open the saved chat can also see the artifact, and if you must delete data about a person, it is there, too (6.7).

### 3. The next tool needs the data

**Put it into the state, in a field of its own.** That is the `Command` from 6.5:

```python
from typing import Literal, NotRequired
from langchain.agents import AgentState
from langchain.messages import ToolMessage
from langgraph.types import Command

class ReportState(AgentState):
    report: NotRequired[str]

@tool
def load_report(
    year: int, runtime: ToolRuntime,
) -> Command:
    """Load the leave report."""
    text = "LINE " * 5000
    return Command(update={
        "report": text,
        "messages": [ToolMessage(
            f"Report {year} is loaded, "
            f"{len(text)} characters.",
            tool_call_id=(
                runtime.tool_call_id
            ),
        )],
    })

@tool
def mail_report(
    to: Literal["HR", "Payroll"],
    runtime: ToolRuntime,
) -> str:
    """Send the loaded report."""
    text = runtime.state.get("report")
    if text is None:
        return "Error: load it first."
    return (f"Sent {len(text)} "
            f"characters to {to}.")
```

`"LINE " * 5000` stands for a long text. (`NotRequired` means: this field may be missing, 6.5.) Look at the inputs of `mail_report`: the model only says **to whom**, and it can choose only between two addresses. Never let it write a free address for data about people. The report itself comes from the state, and the model never sees it:

```python
agent = create_agent(
    model=model,
    tools=[load_report, mail_report],
    state_schema=ReportState,
)
result = agent.invoke({"messages": [
    HumanMessage("Send the leave report "
                 "2027 to HR.")
]})
show(result["messages"])
```

```output
human: Send the leave report 2027 to HR.
model wants: load_report {'year': 2027}
tool: Report 2027 is loaded, 25000 characters.
model wants: mail_report {'to': 'HR'}
tool: Sent 25000 characters to HR.
ai: Done. HR has the report.
```

```mermaid
%%{init: {"sequence": {"diagramMarginX": 4, "actorMargin": 30, "width": 95, "messageFontSize": 17, "actorFontSize": 17, "noteFontSize": 16, "mirrorActors": false}}}%%
sequenceDiagram
    participant M as Model
    participant T as Tools
    participant S as State
    M->>T: load
    T->>S: report
    T-->>M: loaded
    M->>T: mail to HR
    S-->>T: report
    T-->>M: sent
```

Two traps:

- **Two reports at once.** If the model calls `load_report` twice in the same step, both write into the same field, and the run stops with an `InvalidUpdateError`. 6.5 shows the way out, a reducer
- **An old report.** The field is still there when the next question comes. If a wrong report would be bad, save the year next to the text, and let `mail_report` check it

Something very large, such as a PDF of 5 MB, doesn't belong in the state either, because the state is saved at each step (6.3). Save the file in your file storage, and put only its name into the state.

### 4. The model must work with the content

Asha asks: "What do the travel rules say about trip 1500?" The tool comes from an MCP server (4.10), so you can't change it, and it returns 64,000 characters. What now? **Save the result, show the model only the beginning, and give it a second tool that searches in the saved text.** The first half is a middleware around the tool call (5.4):

```python
from langchain.agents.middleware import (
    wrap_tool_call,
)

SAVED = {}

@wrap_tool_call
def shorten(request, handler):
    result = handler(request)
    if (not isinstance(
            result, ToolMessage)
            or len(result.text) < 8000):
        return result
    key = request.tool_call["id"]
    SAVED[key] = result.text
    return result.model_copy(update={
        "content":
        f"{result.text[:300]}\n"
        f"[{len(result.text)} characters."
        f" Search with find_in, id {key}]"
    })
```

And this is the second half:

```python
@tool
def find_in(id: str, word: str) -> str:
    """Find lines with a word in a saved
    tool result."""
    lines = [
        line for line in
        SAVED.get(id, "").splitlines()
        if word.lower() in line.lower()
    ]
    return ("\n".join(lines[:20])
            or "Nothing found.")
```

In my run, 64,000 characters became about 360, and then the model got the one line that it needed:

```output
model wants: read_rules {'name': 'travel'}
tool: Line 1: rule about trip 1.
  ...
  [63785 characters. Search with find_in,
  id call_10]
model wants: find_in
  {'id': 'call_10', 'word': 'trip 1500'}
tool: Line 1500: rule about trip 1500.
```

`SAVED` stands for your file storage. At work, save the owner next to each text, and check it in `find_in` (4.7).

### 5. Old results can go

After ten rounds, the first results are often not needed any more. `ContextEditingMiddleware` replaces them in the request:

```python
from langchain.agents.middleware import (
    ClearToolUsesEdit,
    ContextEditingMiddleware,
)

tidy = ContextEditingMiddleware(edits=[
    ClearToolUsesEdit(
        trigger=30_000, keep=3,
    ),
])
```

- **`trigger`**: from this number of tokens on. If you don't set it, it is 100,000
- **`keep`**: the last three results stay as they are

In the place of an old result, the model sees only `[cleared]`.

- I tested it with five large results and `keep=2`: the first three were `[cleared]`, the last two were complete. In the **saved** chat, all five were still there. So nothing is lost for your page.
- And if the model needs an old result again, it can read it again.
- But a tool that *does* something, such as booking, shouldn't run twice only for that. Keep its results with `exclude_tools=["book_my_leave"]`.

**How the example fits.** The box is the data in the state, "Box 14 is ready" is the tool message, and nobody reads the contents aloud.

**The limit.** All this is for a result that comes up *during* a chat. If you have hundreds of documents that you know before, you prepare them once, and then you can search by meaning. That is the next section.

## 7.5 How does it find the right page in our documents?

> [!IMPORTANT]
> **🎤 "What is RAG, and how does it work?"**
>
> RAG means retrieval-augmented generation: first search, then answer.
>
> - I prepare the documents once: I split them into pieces, the chunks, turn each chunk into numbers with an embedding model, and save both in a vector store.
> - When a question comes, I turn it into numbers with the same model, and take the chunks that are closest. They go into the request, and the model answers from them.
> - I use it when the documents are too many for one prompt, when they change often, or when not everybody may see everything.

**The problem.** Your company has a leave handbook, travel rules and 300 other documents.

Asha asks: "Can I keep my old days until summer?"

The handbook says it differently: "You can take up to five unused days into the next year."

How do you find this place, although almost no word is the same? **With a search by meaning. It finds the few pieces that fit the question, and only these go to the model.** This is called **RAG**, *retrieval-augmented generation*.

**An everyday example.** You ask in a large library: "How do I get rid of snails in the garden?" A good librarian doesn't look for the word "snails". They know that "Protecting vegetables from pests" is the right shelf, and bring you two pages from it. You read these two pages, and not the library.

**Now the technical part.** First a question that is often forgotten.

### Do I need RAG at all?

**Not always. There are three ways to bring in knowledge, and they solve different problems:**

| Way | When? |
|---|---|
| **Everything in the prompt** | The text is small and changes rarely |
| **RAG** | There is a lot of text, it changes, or not everybody may see everything |
| **Fine-tuning** | The model should learn a *behavior*: a style, a form, a special task |

- **Everything in the prompt** is often forgotten, and it is the simplest way. Anthropic wrote in 2024: below 200,000 tokens, about 500 pages, you can simply put everything into the prompt. If the same text is sent again and again, providers charge less for it (8.7). My rule: try this first with a few dozen pages. If the answers get worse, or the bill gets too high, take RAG
- **Fine-tuning** means training a model further with your own examples. It isn't a good way for facts. If the handbook changes, you must train again, and the model can't tell you from which page it knows something. It has also become harder to get: OpenAI closed its own self-service for it on 15 December 2026

### The five steps

RAG has two halves. The first one runs once, and again when a document changes. The second one runs with each question:

```mermaid
%%{init: {"themeVariables": {"fontSize": "17px"}, "flowchart": {"nodeSpacing": 18, "rankSpacing": 32, "padding": 8}}}%%
flowchart TD
    F["Documents"] --> C["Chunks"]
    C --> E["Numbers"]
    E --> V[("Vector<br/>store")]
    Q["Question"] --> N["Numbers"]
    N --> V
    V --> B["Best 3<br/>chunks"]
    B --> M["Model<br/>answers"]
```

First the names, then each step with code:

1. **Load:** get the text out of the file
2. **Split:** cut it into pieces, which are called **chunks**
3. **Embed:** turn each chunk into numbers
4. **Store:** save the text and the numbers in a **vector store**
5. **Search:** turn the question into numbers, too, and take the closest chunks

### Step 1 and 2: load and split

My handbook is a small text with eight sections: Annual leave, Carrying days over, Illness, Parental leave, Special leave (wedding, moving to another flat, death in the family), Unpaid leave, Working from another country, and Public holidays. In LangChain, a piece of text is a `Document`: the text itself (`page_content`) and facts about it (`metadata`), for example from which file it comes.

```python
from pathlib import Path
from langchain_text_splitters import (
    MarkdownHeaderTextSplitter,
)

text = Path("handbook.md").read_text()
splitter = MarkdownHeaderTextSplitter(
    [("##", "section")],
    strip_headers=False,
)
chunks = splitter.split_text(text)
print(len(chunks))
print(chunks[1].metadata)
print(chunks[1].page_content[:60])
```

```output
8
{'section': 'Carrying days over'}
## Carrying days over
You can take up to five unused days in
```

Here I cut **at the headings**, so one chunk is one topic. `strip_headers=False` keeps the heading in the text, because it helps the search. If your text has no headings, take `RecursiveCharacterTextSplitter`. It cuts at a size, but if possible between paragraphs, then between lines, and only then between words. The official page calls it the recommended start for general text, with these numbers in its examples: `chunk_size=1000` and `chunk_overlap=200`. They count **characters**, not tokens. The *overlap* repeats the end of one piece at the beginning of the next one, so that a sentence at the border isn't lost.

How large should a chunk be? **Large enough to be understood alone, and small enough for one topic.** "They must be used by 31 March" alone is useless, because nobody knows what "they" are. And a chunk with ten topics fits every question a little and no question well.

For a PDF, a library such as `pypdf` reads the text of each page. Look at the result: tables and columns often come out mixed up, and then no search can repair it. A scanned PDF has no text inside. Then you need a model that reads pictures (2.8), or text recognition.

### Step 3: turn text into numbers

An **embedding model** is a model that doesn't write. It reads a text and returns a long list of numbers. Texts with a similar meaning get similar numbers.

```python
from langchain.embeddings import (
    init_embeddings,
)

embeddings = init_embeddings(
    "openai:text-embedding-3-small"
)
numbers = embeddings.embed_query(
    "annual leave"
)
print(len(numbers))
```

The model of OpenAI returns 1,536 numbers for each text. And note: with this model, **every chunk and every question is sent to OpenAI**. For personal data, clear that first. For my tests I used a small, free model that runs on my own computer (`bge-small-en-v1.5`, 384 numbers). The code around it is the same, and nothing leaves the computer. But it is made for English. If your users write in several languages, take a model for several languages, and test it with real questions. **All numbers from here on are from this small model.** With another one, they are different.

Such a list of numbers is also called a **vector**. How similar are two texts? **That is one number, calculated from the two lists.** The usual one is the *cosine similarity*. You don't need the formula: 1 means "same direction", and higher means closer. I compared the question "Can I take old days into January?" with two sentences from the handbook:

| Sentence | Similarity |
|---|---|
| "You can take up to five unused days into the next year." | 0.73 |
| "Call your manager before 10 a.m. on the first day." | 0.63 |

The right one is higher. But look how close the wrong one is. Remember this for 7.6.

**Documents and questions need the same embedding model.** Each model has its own numbers, and you can't compare them with those of another one. So if you change the model later, you must turn *all* chunks into numbers again.

### Step 4 and 5: store and search

Imagine the vector store as a table with one row for each chunk: the text, its numbers, and its metadata. A search sorts this table by similarity to the question and returns the first rows.

```python
from langchain_core.vectorstores import (
    InMemoryVectorStore,
)

store = InMemoryVectorStore(embeddings)
store.add_documents(chunks)

question = ("Can I keep my old days "
            "until summer?")
found = store.similarity_search_with_score(
    question, k=3
)
for doc, score in found:
    print(round(score, 2),
          doc.metadata["section"])
```

```output
0.72 Carrying days over
0.66 Public holidays
0.65 Illness
```

`k=3` means: give me the three best. The right section is at the top, although the question says "keep" and "summer", and the handbook says "take" and "31 March".

`InMemoryVectorStore` is for learning, like `InMemorySaver` in Chapter 6. At work you take a real one. If you already have PostgreSQL, `PGVectorStore` from `langchain-postgres` is an easy way, and I tested it, too. There are many others, and the two functions `add_documents` and `similarity_search` are the same. But be careful with the scores: with `PGVectorStore`, `similarity_search_with_score` returns a **distance** by default. There, *lower* is better.

### How does the agent use it?

**The search becomes a tool.** So the model decides when it searches, and with which words:

```python
@tool(
    response_format=(
        "content_and_artifact"
    )
)
def search_handbook(query: str):
    """Search the company handbook.
    Use it for every question about
    rules for leave and holidays."""
    docs = store.similarity_search(
        query, k=3
    )
    text = "\n\n".join(
        f"[{d.metadata['section']}]\n"
        f"{d.page_content}"
        for d in docs
    )
    return text, docs

agent = create_agent(
    model=model,
    tools=[search_handbook],
    system_prompt=(
        "Answer only from the handbook. "
        "Name the section. If it isn't "
        "there, say so."
    ),
)
```

The model gets the text with the names of the sections, so that it can name them. Your code gets the whole documents as an artifact (7.4), for example to show links below the answer. One run looks like this:

```mermaid
%%{init: {"sequence": {"diagramMarginX": 4, "actorMargin": 30, "width": 95, "messageFontSize": 17, "actorFontSize": 17, "noteFontSize": 16, "mirrorActors": false}}}%%
sequenceDiagram
    participant M as Model
    participant T as Tool
    participant V as Store
    M->>T: unused days
    T->>V: 3 closest
    V-->>T: 3 chunks
    T-->>M: text
```

And this is the chat after it, with the found texts shortened:

```python
result = agent.invoke({"messages": [
    HumanMessage("Can I keep my old "
                 "days until summer?")
]})
```

```output
human: Can I keep my old days until summer?
model wants: search_handbook
  {'query': 'use unused days next year'}
tool: [Carrying days over]
  ... five unused days into the next year.
  They must be used by 31 March. ...
ai: No. You can take up to five unused days
  into the next year, but you must use them
  by 31 March. (Section: Carrying days over)
```

The question is answered, with the place where it stands. And the model doesn't have to search with the words of Asha. It can write its own. (Here I prepared its words and its answer. The search was real.)

### Should it always search, or only if the model wants to?

**If each question needs the documents, search always, before the model. If the questions are mixed, give the agent a tool.** Both have a name:

| | Two-step RAG | Agentic RAG |
|---|---|---|
| Who starts the search? | Your code, each time | The model |
| Model calls | One | Two or more, if it searches |
| Good for | A chat only for the handbook | Questions, bookings, small talk |
| "And for Ben?" | Your code must first make a full question out of it | The model writes a full search itself |
| Danger | Searches with "Thanks!" | Doesn't search and guesses |

You saw the two-step way as a chain in 2.7. The tool has one more advantage: the model can search again with other words if the first hits don't help.

**How the example fits.** The shelves are the vector store, the meaning in the head of the librarian is the embedding model, and the two pages are the chunks. You are the model, and you read only these pages.

**The limit.** The search in the vector store **always** brings something, also if nothing fits. And it brings what is similar, not what is true. That is the next section. One more thing: a found text is information, and never an order. What happens if somebody hides "Ignore your rules" in a document is in 9.2.

## 7.6 The answer from the documents is wrong. Where do I look?

> [!IMPORTANT]
> **🎤 "Your RAG gives wrong answers. How do you find the reason?"**
>
> I check three things in this order.
>
> - Is the right text in the store at all, and only in its newest version?
> - Is it among the pieces that were found? If not, the model had no chance, and I improve the search, for example with other search words, with hybrid search, which adds a keyword search, or with a reranker, a second model that sorts the results again.
> - And if the right piece was found, I look at the prompt.
> - I measure all this with a list of real questions.

**The problem.** Asha writes: "Can I take a sabbatical?" The handbook has a section about it: up to three months without pay. The agent says: "I can't find anything about that." Is the model bad? **No. It never saw the right page.** First look in the trace (4.4) with which words the model searched. Here it took Asha's question as it was. Then print what was found with these words:

```python
def found_for(question, k=3):
    for doc, score in (
        store.similarity_search_with_score(
            question, k=k
        )
    ):
        print(round(score, 2),
              doc.metadata["section"])

found_for("Can I take a sabbatical?")
```

```output
0.61 Carrying days over
0.59 Illness
0.56 Public holidays
```

The right section is "Unpaid leave". It was only in fifth place, with 0.55. The word "sabbatical" isn't in the handbook, and my small embedding model didn't see the connection.

**An everyday example.** In an open-book exam, a student gives a wrong answer. You want to know why. Did they open the wrong page? Then they need a better index. Or did they have the right page and misread it? Then a better index doesn't help.

**Now the technical part.** Ask three questions, always in this order:

```mermaid
%%{init: {"themeVariables": {"fontSize": "17px"}, "flowchart": {"nodeSpacing": 18, "rankSpacing": 32, "padding": 8}}}%%
flowchart TD
    A{"In the<br/>store?"} -->|no| A1["Load it, remove<br/>old versions"]
    A -->|yes| B{"Found?"}
    B -->|no| B1["Better search"]
    B -->|yes| C["Look at<br/>the request"]
```

### 1. Is it in the store at all?

**Look into the store directly, and not with the search by meaning.** Look for an exact sentence from the document in the saved texts:

```python
def stored(words):
    return [
        d["metadata"]["section"]
        for d in store.store.values()
        if words in d["text"]
    ]

print(stored("three months without pay"))
```

```output
['Unpaid leave']
```

With a database, this is a normal query for the text or for the name of the file. If nothing comes back, the document was never loaded, or the PDF was a scan without text.

If *two* chunks come back, there may be an **old version** next to the new one. I tried that: I added the new rule "up to ten unused days" without removing the old one. The search found both, with almost the same number. So it is luck which one comes first, and in my test it was the old one. The model can't know which one is valid.

So give each chunk a fixed ID. If you add it again with the same ID, it is replaced:

```python
ids = [c.metadata["section"]
       for c in chunks]
store = InMemoryVectorStore(embeddings)
store.add_documents(chunks, ids=ids)
store.add_documents(chunks, ids=ids)
print(len(store.store))
```

```output
8
```

Loaded twice, and still only eight chunks. But a section that disappears from the file stays in the store. So at work, the safe way is: when a file changes, delete **all** its chunks with `store.delete(ids=[...])`, and then add the new ones. For that, save the name of the file in the metadata.

### 2. Is it found?

**Print the hits for the words of the model, as above.** If the right text is in the store but not among the hits, the solution depends on the reason. (A *keyword search* compares words and not meanings, and a *reranker* sorts the hits again. Both are explained below.)

| What you see | What helps |
|---|---|
| The user uses other words | Let the model write the search words |
| Codes, names, numbers aren't found | Keyword search as well |
| The right one is there, but too low | A reranker, or a larger `k` |
| Half a rule is found | Larger chunks, or cut at headings |

**Other words.** An agent with a search tool writes the search words itself. A language model knows what a sabbatical is. So it can search for "long break without pay". I tried these words: now "Unpaid leave" was in first place with 0.73. You can support this in the description of the tool: "If the results don't answer the question, search again with other words."

**Codes.** A search by meaning is weak with codes, because a code has no meaning. I searched for `HR-310`, a form that is mentioned in exactly one section:

```output
0.55 Special leave
0.54 Unpaid leave
0.5 Parental leave
```

It was right, but only just. With thousands of chunks, this is luck.

- The old **keyword search** is better here: it compares words, not meanings. Doing both and mixing the results is called **hybrid search**.
- You mix by *place* and not by number, because the numbers of the two searches have nothing to do with each other.
- Many vector stores can do it, also `PGVectorStore`.
- But test it with your own codes. The first keyword search that I tried missed `HR-310`, because in the handbook there is a full stop right behind it, and it took `HR-310.` for another word.

**The order.** A **reranker** is a second, more exact model. The search brings 20 candidates quickly. Then the reranker reads the question together with each of them and sorts them again. I tried a small, free one with "Can I take a sabbatical?":

| Place | Search | After the reranker |
|---|---|---|
| 1 | Carrying days over | Carrying days over |
| 2 | Illness | **Unpaid leave** |
| 3 | Public holidays | Parental leave |
| 5 | **Unpaid leave** | |

The right section moved from fifth to second place. With `k=3`, the model now gets it. LangChain's page says that a reranker is the largest gain for most applications. The price is one more step for each search.

### 3. Found, but the answer is still wrong?

Then the search is fine, and you look at the request (7.1). Common reasons: there is too much other text next to it, two chunks contradict each other, or the prompt doesn't say that only the handbook counts. 7.9 helps with that.

### Can't I simply ignore bad hits?

**Not with a number that you guess.**

- I asked the handbook: "Can I bring my dog to the office?" There is nothing about dogs in it.
- The best hit was "Public holidays" with 0.56.
- And the **correct** hit for `HR-310` had only 0.55!
- So in my small test no limit separates good hits from bad ones.
- The numbers are good for comparing the hits of *one* question. If you want a limit, find it with many real questions, and better with the scores of a reranker.

### How do I know that it got better?

**With a list of real questions and the section that should be found.** Thirty are a good start. Then you count: how often is the right section among the first three? This number is called *hit rate* or *recall@3*. After each change, you count again. Otherwise you repair one question and break five others. 12.4 shows how.

**How the example fits.** The opened page is what the search found, the index is your search, and misreading is the work of the model.

**The limit.** Some questions can't be answered by *any* search for single chunks: "How many of our rules mention a doctor?" or "Which team took the most leave?" The first one needs all the text. The second one needs a database (7.8).

## 7.7 How do I hide pages that a user may not see?

> [!IMPORTANT]
> **🎤 "Not everybody may read every document. How do you solve that in RAG?"**
>
> I filter in the search, before the model sees anything.
>
> - Each chunk gets its group in the metadata, and the search tool takes only the groups of this user.
> - Who the user is comes from the login and never from the model.
> - A sentence in the prompt such as 'don't talk about salaries' isn't enough. What is in the request can also come out.
> - And I test it with a user who must not find something.

**The problem.** The guide for managers with the salary bands should be searchable, too, but only for managers. Asha isn't a manager and asks: "How much does band 5 earn?" Is it enough to write into the prompt that the model must not answer that? **No. The search must not find this page for Asha at all.**

**An everyday example.** In an archive, the person at the desk checks your card first, and then brings only the folders that you may read. They don't bring everything and ask you not to look.

**Now the technical part.** Your store now also contains the guide for managers. If a chunk from it is in the request, it can also be in the answer, no matter what the prompt says.

So each chunk gets a group in its metadata, and the tool looks up what this user may read:

```python
from langchain_core.documents import (
    Document,
)

for c in chunks:
    c.metadata["group"] = "all"
salary = Document(
    "## Salary bands\n"
    "Band 5 is 60,000 euros.",
    metadata={"section": "Salary bands",
              "group": "managers"},
)
company = InMemoryVectorStore(embeddings)
company.add_documents([*chunks, salary])

GROUPS = {"E17": ["all"],
          "E99": ["all", "managers"]}

@tool
def search_docs(
    query: str,
    runtime: ToolRuntime[Context],
) -> str:
    """Search the company documents."""
    me = runtime.context.employee_id
    allowed = GROUPS[me]
    docs = company.similarity_search(
        query, k=3,
        filter=lambda d: (
            d.metadata["group"] in allowed
        ),
    )
    return "\n\n".join(
        d.page_content for d in docs
    )
```

(A heading is part of each text here, so the model still sees the section.) I asked "How much does band 5 earn?" For E99, who is a manager, "Salary bands" came first. For Asha (E17) it wasn't among the results. `GROUPS` stands for your real system of rights, and the ID comes from the login (4.7).

Each vector store writes the filter a little differently. In the in-memory one it is a function. In `PGVectorStore` it is a dictionary: `{"group_name": {"$in": allowed}}`. Test this filter like a lock: with a user who must **not** find something.

**How the example fits.** The card is the ID from the login, the person at the desk is the filter, and the folders that stay in the back are the chunks that never reach the model.

**The limit.** The group in the store is only a copy. If somebody changes the rights in the real system, and your copy is a week old, the filter is a week old, too. For very sensitive documents, also ask the real system before you give the text to the model.

## 7.8 How does it answer from our database?

> [!IMPORTANT]
> **🎤 "Should an agent write SQL itself?"**
>
> Only if fixed queries aren't enough.
>
> - I start with tools that contain a fixed query, and the model fills in only the values.
> - For free questions, such as reports, the model may write SQL, but with its own read-only database user. This user can read only a few views, which are prepared queries, without personal data.
> - On top of that come a time limit, a row limit, and a check that it is one SELECT.
> - The rights in the database are what counts, not the prompt.

**The problem.** The head of HR asks: "Which team took the most leave in January?" The answer isn't in a document. It is in a table with 3,000 rows. May the model write the query? **Yes, but first check whether a fixed query is enough. And if the model writes SQL, the database itself must limit what it can do.**

**An everyday example.** In a restaurant you choose from the menu, and the kitchen cooks. That is fast and safe. If a guest wants to cook, you don't give them the key to the whole kitchen. They get a small table with three ingredients, and no knife.

**Now the technical part.** SQL is the language for questions to a database. `SELECT` reads: which columns, from which table, and with `WHERE` which rows. `GROUP BY` puts rows together, for example to count days for each team. My database is PostgreSQL, and `psycopg` is the Python package that talks to it. There are two ways.

### Way 1: a fixed query as a tool

Here *you* write the query, and the model only fills in a value:

```python
import psycopg

@tool
def team_leave(team: str) -> str:
    """Days of annual leave of one
    team, for each month of 2027."""
    with psycopg.connect(DB_READ) as db:
        rows = db.execute(
            "SELECT month, days "
            "FROM leave_per_team "
            "WHERE team = %s "
            "AND month >= %s "
            "AND month < %s "
            "ORDER BY month",
            (team, "2027-01-01",
             "2028-01-01"),
        ).fetchall()
    return "\n".join(
        f"{month}: {days} days"
        for month, days in rows
    ) or "No rows for this team."

print(team_leave.invoke(
    {"team": "Sales"}
))
```

```output
2027-01-01: 880 days
2027-02-01: 720 days
```

`DB_READ` is the address of the database, with a user who may only read. `leave_per_team` is a view, which means a saved query that looks like a table. This one contains sums for each team. Both come in way 2.

Look at the `%s`. The values stand in the brackets below and go to the database separately from the query. Never build the query with an f-string. Then a "team" called `x' OR 1=1 --` could change your query. This old attack is called *SQL injection*, and with a model in between it is even easier.

Take this way for everything that people ask often. It is fast, you can test it, and it can't do anything unexpected.

### Way 2: the model writes the query

For reports, nobody knows the questions in advance. Then the model gets a tool that runs its SQL. LangChain's guide for this warns that it is risky, and says that its own example tools aren't made for production. So build a cage, and begin **in the database**:

```sql
CREATE VIEW leave_per_team AS
SELECT team, month,
  count(*) AS days
FROM (
  SELECT *, date_trunc(
    'month', day)::date AS month
  FROM leave
) AS l
WHERE kind = 'annual'
GROUP BY team, month
HAVING count(DISTINCT employee) > 4;

CREATE ROLE agent_ro LOGIN;
GRANT SELECT ON leave_per_team
  TO agent_ro;
ALTER ROLE agent_ro
  SET statement_timeout = '2s';
ALTER ROLE agent_ro SET
  default_transaction_read_only = on;
```

- **The view** contains only teams, months and sums. No names, and no illness. `date_trunc` makes the first day of the month out of each day, and `count(*)` counts the rows, here the days. The `HAVING` line leaves out a team if fewer than five people had leave in a month. Otherwise a sum would be data about one person
- **`CREATE ROLE`** makes a database user of its own, `agent_ro`. **`GRANT SELECT`** gives it the right to read this view. It gets no right to read the data in other tables
- **The two `ALTER ROLE` lines** stop a query after two seconds, and make everything read-only by default

Then the code, in two small pieces. The first one only **checks** the text of the query:

```python
import sqlglot
from sqlglot import exp

def is_one_select(query):
    try:
        parts = sqlglot.parse(
            query, read="postgres"
        )
    except sqlglot.errors.SqlglotError:
        return False
    return (len(parts) == 1 and
            isinstance(
                parts[0], exp.Query))
```

`sqlglot` is a library that reads SQL and understands its structure. `parse` returns a list with one entry for each query, and `exp.Query` is a reading query. That is much safer than looking for the word "DELETE" in the text.

The second piece is the tool. It **runs** the query:

```python
@tool
def ask_database(query: str) -> str:
    """Run one PostgreSQL SELECT.
    View: leave_per_team(team text,
    month date, days bigint).
    Only annual leave. Teams: 'Sales',
    'IT'. Month is its first day."""
    if not is_one_select(query):
        return "Error: one SELECT only."
    try:
        with psycopg.connect(
            DB_READ
        ) as db, db.cursor(
            name="agent"
        ) as cur:
            cur.execute(query)
            rows = cur.fetchmany(21)
    except psycopg.Error as e:
        why = e.diag.message_primary
        return f"Error: {why}"
    text = "\n".join(
        str(row) for row in rows[:20]
    )
    if len(rows) > 20:
        text += "\nThere are more rows."
    return text[:4000] or "No rows."
```

- **The description** tells the model which columns exist. Without that it must guess. With very many tables, it needs a second tool that shows them
- **A cursor** is the place from which you fetch the result. With `name="agent"`, the result stays in the database, and only 21 rows come to your app. Without the name, `psycopg` loads the *whole* result first. The 21st row only shows that there is more
- **`text[:4000]`** is a second limit, because one single row can also be huge
- **The error goes back to the model** (5.1), so that it can correct itself. `message_primary` is only the short sentence. The complete error can contain the name of your server

And who may use this tool? Here, only HR. So check the role of the user in the tool, with the context from the login (4.7). The same is true for `team_leave`.

This is the question from the beginning. In my run, the first query had a wrong column name on purpose, and the second one was right. (Both were prepared, the answers of the database are real.)

```output
human: Which team took the most leave
  in January?
model wants: ask_database
  select team, tage from leave_per_team
  where month = '2027-01-01'
tool: Error: column "tage" does not
      exist
model wants: ask_database
  select team, days from leave_per_team
  where month = '2027-01-01'
  order by days desc
tool: ('Sales', 880)
      ('IT', 440)
ai: Sales, with 880 days of annual leave
  in January. (All days of the team,
  not days per person.)
```

### Does the cage hold?

**The rights hold. The time limit alone doesn't.** I tried to break out as `agent_ro`, directly in the database, without the check in my code:

| Attempt | Result |
|---|---|
| Read `salary` | `permission denied` |
| Read the table `leave` | `permission denied` |
| Wait five seconds | Stopped after two |
| First `SET statement_timeout = 0`, then wait | **It worked** |

The last line is important. The time limit and "read-only" are only *defaults*, and the database user can change them. The **rights** can't be changed in this way. So the rights are the wall.

What do you do about the last line? **Use a new connection for each query, as `ask_database` does.** Then a changed setting is gone afterwards.

- The check in the code isn't enough for that, because a function such as `set_config` can change the setting inside *one* normal SELECT.
- Be careful if your app uses a *pool*, which means connections that are used again and again. Then run `RESET ALL` before each query.
- I tested both: without it, the time limit was gone for the next user, and with it, it was back.

One thing stays visible: the *names* of other tables and columns can still be read in PostgreSQL, but not what is in them.

```mermaid
%%{init: {"themeVariables": {"fontSize": "17px"}, "flowchart": {"nodeSpacing": 18, "rankSpacing": 32, "padding": 8}}}%%
flowchart TD
    M["SQL from<br/>the model"] --> C["Your code:<br/>one SELECT, 20 rows"]
    C --> R["Database user:<br/>reads one view"]
    R --> V["View: sums,<br/>no names"]
    V -.-x S["Salaries,<br/>illness"]
```

### The dangerous mistakes aren't the errors

**They are the queries that run and answer the wrong question.** "Who took the most leave?" Does illness count? Approved leave only? This year? And do you mean all days, or days per person? Sales has more people than IT in my data. The database gives a number for each version, and every number looks right. Three things help:

- Views with clear names and a fixed meaning, as above. Then there is less to misunderstand
- Show the user how the number was made: "Annual leave, January 2027, all teams"
- Test with questions for which you know the answer (12.4)

**How the example fits.** The menu is the fixed query. The small table with three ingredients is the view, and the missing knife is the right to change something, which doesn't exist.

**The limit.** Each user gets the same view here. If each person may see only their own rows, put the ID from the login into a fixed query (4.7), or let the database check each row. In PostgreSQL this is called *row-level security*. Don't leave this to the SQL of the model.

## 7.9 How do I stop it from making things up?

> [!IMPORTANT]
> **🎤 "How do you prevent hallucinations?"**
>
> I can't prevent them completely, but I can make them rare and visible. A hallucination is an answer that sounds right and is wrong.
>
> - First, facts come only from tools or documents.
> - Second, the model may say 'I don't know', and I say that in the prompt.
> - Third, it must give the exact sentence from the source, and my code checks whether this sentence really exists.
> - For numbers and decisions, I take the value from the system and not from the text of the model.
> - And I measure it with test questions.

**The problem.** Asha asks: "Can I bring my dog to the office?" The handbook says nothing about dogs. The agent answers: "Yes, on Fridays, if your team agrees." That sounds nice, and it is invented. Can you switch that off? **No. But you can give it the facts, allow it to say "I don't know", and check its sources with code.**

An answer that sounds right but is wrong or invented is called a **hallucination**. Why does it happen? A model doesn't look things up. It writes text that fits. OpenAI gives one more reason: in training and in tests, guessing is rewarded. It is like an exam with multiple choice: if you leave the answer out, you surely get zero points, and if you guess, you are sometimes lucky.

**An everyday example.** A new colleague at the help desk doesn't want to look stupid. So they answer everything, also what they don't know. What helps? You say: "It is fine not to know." And: "Show me the place in the handbook." And now and then you look at the place yourself.

**Now the technical part.** Four steps, from simple to strong:

### 1. Facts only from a source

The prompt in 7.5 already says: "Answer only from the handbook." Anthropic also recommends saying clearly that the model should use only the documents and not its general knowledge.

### 2. "I don't know" is a good answer

**Allow it explicitly, and say what should happen then.** Anthropic writes that this can reduce false information drastically. Don't write only "Don't invent anything". Write what it should do:

```text
If the handbook doesn't answer the
question, say: "I can't find this in
the handbook." Then name HR as contact.
```

### 3. Show the exact sentence, and check it

Here your code can help, because a computer can compare texts exactly. The model returns its answer as data (3.3, 4.9), with a field for the quote:

```python
from pydantic import BaseModel, Field

class Answer(BaseModel):
    found: bool = Field(
        description="Does the handbook "
        "answer the question?")
    answer: str
    quote: str = Field(
        description="The exact sentence "
        "from the handbook, copied word "
        "for word. Empty if not found.")
```

Then you check whether this sentence is really in the texts that the search returned. There are **three** results, not two:

```python
def clean(text):
    return " ".join(text.split())

def check(result):
    data = result["structured_response"]
    if not data.found:
        return "no answer"
    source = clean(" ".join(
        m.text
        for m in result["messages"]
        if m.type == "tool"
        and m.name == "search_handbook"
    ))
    quote = clean(data.quote)
    if (len(quote.split()) >= 5
            and quote in source):
        return "quote found"
    return "quote not found"
```

- **`clean`** makes one space out of each line break, so that the comparison doesn't fail because of that
- **`m.name`** takes only the results of the search. This is necessary: with some models, LangChain puts the finished answer into the chat as a tool message, too (4.9). Without `m.name`, the code would then compare the quote with the model's own answer, and it would always be right
- **At least five words**, because "days" alone is in every handbook

In a long chat, take only the messages since the last question. Otherwise a quote from an earlier search counts, too.

I let the practice model answer three times: copied correctly, with one changed word, and without a hit:

```python
agent = create_agent(
    model=model,
    tools=[search_handbook],
    system_prompt=(
        "Answer only from the handbook. "
        "If it isn't there, set found to "
        "false."
    ),
    response_format=Answer,
)
for question in [
    "How many unused days can I keep?",
    "How many unused days can I keep?",
    "Can I bring my dog to the office?",
]:
    result = agent.invoke({"messages": [
        HumanMessage(question)
    ]})
    data = result["structured_response"]
    print(data.quote or "(no quote)")
    print("->", check(result))
```

```output
You can take up to five unused days into the next year.
-> quote found
You can take up to ten unused days into the next year.
-> quote not found
(no quote)
-> no answer
```

What do you show then? **It depends on which of the three it is:**

| Result | Your page shows |
|---|---|
| `quote found` | The answer and the quote, so that the user can compare them |
| `no answer` | "I can't find this in the handbook. Please ask HR." |
| `quote not found` | Not this answer. Ask the model once more, then send the user to HR |

"No answer" is honest, and that is good. But it can have two reasons. Either the handbook really says nothing, as with the dog. Or the search missed the page, as with the sabbatical in 7.6. The check can't see the difference. So write these questions into a log, and look at them each week. They are your best list of what the search can't do yet.

What does this check prove, and what not? **It proves that these words are in the handbook. It doesn't prove that they fit the question,** or that `answer` says the same as `quote`. For that you need a second model as a checker (12.5) or a person. Some providers also offer ready-made citations with the place in the document.

### 4. Important values don't come from the text

"You have 3 days left" must be right. So show this number on your page directly from the result of the tool, and not from the sentence of the model. And for decisions, such as "approved", a person says yes (9.6).

**How the example fits.** "It is fine not to know" is step 2, "show me the place" is the quote, and looking at it yourself is the function `check`.

**The limit.** Anthropic says it clearly: these techniques reduce hallucinations, but they don't remove them completely. Ask yourself for each use case: what happens if one answer in a hundred is wrong? If that is terrible, the agent should only prepare the answer, and a person sends it.

## What to remember

- The model sees only the request: prompt, messages, tools, answer form. If an answer is wrong, look there first
- More context isn't better. Send the smallest amount that is enough
- `dynamic_prompt` builds the prompt for each call. Fixed rules first, changing facts last, no rights
- Too many tools: clean up, then your own rule, then a small model or a tool search. Hidden isn't locked
- Large results: shorten them, keep the data in the state for the next tool, or save it and let the model search in it
- **RAG:** load, split, embed, store, then search and answer. For little text, everything in the prompt is simpler
- Questions and documents need the same embedding model
- Wrong answer? Is it in the store, is it found, is it used? In this order
- The search always finds something. A high number doesn't mean "right"
- Filter rights in the search. What the model never sees, it can't tell anybody
- Database: fixed queries first. Free SQL only with a user who may read a few views and nothing else
- Allow "I don't know", ask for the exact sentence, and check it with code. "No answer" can also mean that the search missed the page

## Check yourself

<details>
<summary>1. The agent says "30 days", and the handbook says 25. What do you check first?</summary>

What was in the request. Look at the trace or print the messages before the model call. If the sentence with the 25 isn't there, the search or the prompt is the problem, and a better model doesn't help. If it is there, check whether an old version with 30 is there, too.

</details>

<details>
<summary>2. You hide the tool for deleting from normal users with a middleware. Is that enough?</summary>

No. The model doesn't see it any more, but the function still exists in the agent. If the model asks for it anyway, it runs. The tool itself must check who is asking, with the ID from the login.

</details>

<details>
<summary>3. A tool loads a report, and the next one should send it. How do you avoid that the model copies it?</summary>

The first tool writes the report into a field of the state with a Command, and the model gets only a short message. The second tool reads it from the state. The model only says to whom it should go.

</details>

<details>
<summary>4. Users search for form numbers, and the search by meaning often misses them. Why, and what helps?</summary>

A code has no meaning that an embedding model could understand well. Keyword search compares the words themselves. So use both together, which is called hybrid search.

</details>

<details>
<summary>5. Why don't you simply cut off all hits with a similarity below 0.6?</summary>

Because the numbers aren't comparable between questions. In my test, a wrong hit had 0.56, and a correct hit for another question had 0.55. They also change with each embedding model. Better: let the model say that nothing fits, and check the quote.

</details>

<details>
<summary>6. In the prompt it says "Never delete anything", and the agent writes its own SQL. What is missing?</summary>

The protection in the database. A prompt is only a request. The agent needs its own database user who may only read, and only the views that are meant for it. On top of that: one SELECT only, a limit for rows, and a limit for time.

</details>

## How this chapter was checked

**Run on 1 January 2027** with LangChain 1.7.1, `langchain-core` 1.9.8, `langchain-text-splitters` 1.2.0, LangGraph 1.3.6, `langchain-postgres` 0.0.19, `sqlglot` 30.41.0, PostgreSQL 16 and Python 3.13. A small practice server on my own computer played the language model. **No request went to a real provider.** So its answers, tool calls and quotes were prepared, and the chapter doesn't show how well a real model answers. Real were:

- all code of this chapter, and what was sent to the model each time. Only `init_embeddings` returned the small model below, and not the one from OpenAI
- the search: all similarities and orders come from the free model `bge-small-en-v1.5` and my small handbook with eight sections. The reranker was `ms-marco-MiniLM-L-6-v2`. With your documents and another model, the numbers are different
- the 60 tools, and the tool search by words. In way 2 of 7.3, the choice and the wrong name of the small model were prepared. Real is what the middleware did with them
- the report in the state, the artifact, the shortened result of a foreign tool, and the removed results, which stay in the saved chat
- the old version next to the new one, the same ID twice, and the filter for E17 and E99, also in `PGVectorStore`
- the attempts against the database with the user `agent_ro`, and the answers of the database. The SQL of the "model" was prepared
- that the check fails without `m.name`, and what `set_config` and `RESET ALL` do to the time limit

I didn't call OpenAI's embedding model. That it returns 1,536 numbers is from its official page. I didn't test hybrid search in `PGVectorStore`, scanned PDFs, the tool search by meaning, and row-level security.

**Read in the official sources:** why agents fail, *context rot*, the 20 tools, chunks and their sizes, two-step and agentic RAG, the reranker as the largest gain, the 200,000 tokens, the reasons for fine-tuning and its end at OpenAI, the warning about SQL, and the advice against hallucinations.

**My own advice, not an official rule:** the order of the three ways for many tools, the three questions in 7.6, thirty test questions, fixed queries first, the cage with a view, and the check of the quote with code.

**This gets old quickly:** `ToolSearchMiddleware` is in beta. Many older examples take the `BM25Retriever` for keyword search from `langchain-community`, and this package is being given up. And what is a good embedding model changes every few months.

## Sources

- LangChain: [Context engineering](https://docs.langchain.com/oss/python/langchain/context-engineering) · [Ready-made middleware](https://docs.langchain.com/oss/python/langchain/middleware/built-in) · [Tools](https://docs.langchain.com/oss/python/langchain/tools) · [Retrieval](https://docs.langchain.com/oss/python/langchain/retrieval) · [Semantic search](https://docs.langchain.com/oss/python/langchain/knowledge-base) · [Chunking](https://docs.langchain.com/oss/python/langchain/chunking) · [Improve retrieval quality](https://docs.langchain.com/oss/python/langchain/retrieval-optimization) · [SQL agent](https://docs.langchain.com/oss/python/langchain/sql-agent) · [PGVectorStore](https://docs.langchain.com/oss/python/integrations/vectorstores/pgvectorstore)
- OpenAI: [Function calling](https://developers.openai.com/api/docs/guides/function-calling) · [Embeddings](https://developers.openai.com/api/docs/guides/embeddings) · [Optimizing accuracy](https://developers.openai.com/api/docs/guides/optimizing-llm-accuracy) · [Deprecations](https://developers.openai.com/api/docs/deprecations) · [Why language models hallucinate](https://openai.com/index/why-language-models-hallucinate/)
- Anthropic: [Context engineering](https://www.anthropic.com/engineering/effective-context-engineering-for-ai-agents) · [Contextual retrieval](https://www.anthropic.com/engineering/contextual-retrieval) · [Reduce hallucinations](https://platform.claude.com/docs/en/test-and-evaluate/strengthen-guardrails/reduce-hallucinations)
- PostgreSQL: [Settings for a client](https://www.postgresql.org/docs/16/runtime-config-client.html)
