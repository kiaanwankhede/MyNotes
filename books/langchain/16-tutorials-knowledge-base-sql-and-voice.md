# Chapter 16: Build-along tutorials: knowledge base, SQL agent, voice agent

## 16.1 Knowledge base: semantic search over a PDF

```mermaid
flowchart TB
    subgraph Index["Once per file"]
        PDF[PDF] --> L[Load pages] --> SP[Split into chunks] --> EM[Embed] --> VS[(Vector store)]
    end
    subgraph Query["Every question"]
        Q([Question]) --> QE[Embed the question] --> K[Find the closest chunks] --> LLM[Model answers<br/>and cites them]
    end
    VS --> K
```

- **The pipeline:** load, split, embed, store, search. The first four run once per file, the search runs for every question
- **Semantic search finds text by meaning.** "Vacation" finds a page that only says "paid holiday"
- We build it for three small policy PDFs. RAG in general is in [Deep Agents, Chapter 1](../deep-agents/01-retrieval-and-rag.md)

### Load the files

```bash
pip install pypdf fpdf2 langchain-text-splitters "langchain-huggingface[full]"
```

```python
# make_policies.py: writes three small PDFs to practise on
from fpdf import FPDF

POLICIES = {
    "leave.pdf": ["""Holiday
Full-time staff get 24 days of paid holiday a year. Ask your manager two weeks ahead.
Up to 5 unused days move to the next year. They expire on 31 March.""", """Sick leave
Tell your manager before 9:00 on the first day. From the fourth day we need a note from
your doctor. Parents get 10 days a year to care for a sick child."""],
    "travel.pdf": ["""Trains and flights
Book second class on trains. Flights need approval from your manager. Taxis are paid only
after 22:00.""", """Hotels and meals
We pay up to 120 euros a night, breakfast included. Meals are paid up to 35 euros a day.
Keep every receipt.""", ""],                       # page 3: only a picture, like a scan
    "refunds.pdf": ["""Refunds
Customers get their money back within 5 working days. Above 500 euros a manager has to
sign.""", """No refund
We do not refund opened software, gift cards or shipping costs."""],
}
for name, pages in POLICIES.items():
    pdf = FPDF()
    pdf.set_font("Helvetica", size=12)
    for text in pages:
        pdf.add_page()
        if text:
            pdf.multi_cell(0, 8, text)
        else:
            pdf.rect(20, 20, 100, 60, style="F")
    pdf.output(name)
```

```python
import pypdf
from langchain_core.documents import Document

def load_pdf(path):
    pages = []
    for number, page in enumerate(pypdf.PdfReader(path).pages, start=1):
        text = " ".join(page.extract_text().split())           # join the broken lines
        if not text:
            print(f"WARNING: no text on page {number} of {path}")
        pages.append(Document(page_content=text, metadata={"source": path, "page": number}))
    return pages

pages = load_pdf("leave.pdf") + load_pdf("travel.pdf") + load_pdf("refunds.pdf")
for p in pages:
    print(p.metadata, len(p.page_content), "characters")
```

```output
WARNING: no text on page 3 of travel.pdf
{'source': 'leave.pdf', 'page': 1} 161 characters
{'source': 'leave.pdf', 'page': 2} 164 characters
{'source': 'travel.pdf', 'page': 1} 121 characters
{'source': 'travel.pdf', 'page': 2} 125 characters
{'source': 'travel.pdf', 'page': 3} 0 characters
{'source': 'refunds.pdf', 'page': 1} 100 characters
{'source': 'refunds.pdf', 'page': 2} 73 characters
```

- `Document` has `page_content`, `metadata` (a dict) and an optional `id`. Here it holds one page
- **Count the pages from 1.** The docs' helper counts from 0, so a citation would send the reader to the wrong page
- **Join the lines.** Text from a PDF breaks in the middle of a sentence, wherever the line ended on paper
- **A scanned page has no text.** It is a picture, so it disappears from your knowledge base without an error. Print a warning, and run text recognition (OCR) on such pages

### Split

```python
from langchain_text_splitters import RecursiveCharacterTextSplitter

splitter = RecursiveCharacterTextSplitter(chunk_size=120, chunk_overlap=30, add_start_index=True)
chunks = splitter.split_documents(pages)
print(len(pages), "pages ->", len(chunks), "chunks")
for c in chunks[:2]:
    print(c.metadata, "\n  ", c.page_content)
```

```output
7 pages -> 10 chunks
{'source': 'leave.pdf', 'page': 1, 'start_index': 0}
   Holiday Full-time staff get 24 days of paid holiday a year. Ask your manager two weeks ahead. Up to 5 unused days move
{'source': 'leave.pdf', 'page': 1, 'start_index': 94}
   Up to 5 unused days move to the next year. They expire on 31 March.
```

- **Split** so a passage is not drowned by its page. Every chunk keeps the metadata of its page, and `start_index` says where on the page it starts
- **`chunk_overlap` repeats the end of one chunk at the start of the next.** So the second chunk still says "Up to 5", and not only "unused days"
- This is why we joined the lines. The splitter cuts at line breaks first, and with them left in it repeated nothing here
- For a real report the docs use `chunk_size=1000, chunk_overlap=200`. Try two sizes on your own questions

### Embed, store, search

```python
from langchain.embeddings import init_embeddings
from langchain_core.vectorstores import InMemoryVectorStore

embeddings = init_embeddings("huggingface:sentence-transformers/all-MiniLM-L6-v2")
vector = embeddings.embed_query("How long is my vacation?")
print(len(vector), "numbers:", [round(x, 3) for x in vector[:4]], "...")

store = InMemoryVectorStore(embeddings)
store.add_documents(chunks)
print("chunks in the store:", len(store.store))
```

```output
384 numbers: [0.085, 0.006, 0.077, 0.055] ...
chunks in the store: 10
```

- **Embedding** turns a text into a list of numbers, always of the same length. Texts with a similar meaning get similar numbers
- This model is **free and runs on your computer**, without a key. The first run downloads it (about 90 MB, plus PyTorch)
- With an OpenAI key, change one line: `init_embeddings("openai:text-embedding-3-small")`
- **Use one model for the files and the questions.** After switching the model, embed all files again
- `InMemoryVectorStore` is empty again after a restart. An app uses a store such as Chroma or PGVector

```python
def cite(doc):
    return f"[{doc.metadata['source']} p.{doc.metadata['page']}]"

def show(question, k=2):
    print(question)
    for doc, score in store.similarity_search_with_score(question, k=k):
        print(f"   {score:.2f} {cite(doc)} {doc.page_content[:62]}")

show("How long is my vacation?")
show("When do I get my cash back?")
show("Who won the football match?")
```

```output
How long is my vacation?
   0.53 [leave.pdf p.1] Holiday Full-time staff get 24 days of paid holiday a year. As
   0.39 [leave.pdf p.1] Up to 5 unused days move to the next year. They expire on 31 M
When do I get my cash back?
   0.54 [refunds.pdf p.1] Refunds Customers get their money back within 5 working days.
   0.33 [refunds.pdf p.2] No refund We do not refund opened software, gift cards or ship
Who won the football match?
   0.08 [refunds.pdf p.1] Refunds Customers get their money back within 5 working days.
   0.08 [travel.pdf p.1] Taxis are paid only after 22:00.
```

- The first two questions share almost no words with the text they found. That is the point of embeddings
- **Search always returns something,** even for football. Only the low score shows that nothing fits
- **Check which way the score goes.** In this store **higher is closer**, and 1.0 is a perfect match. In others, as in the docs' example, it is a **distance**, and lower is closer. Test it with a text that you know is in the store

| Other ways to search | What you get |
|---|---|
| `similarity_search(q, k=4)` | Only the documents, 4 by default. `similarity_search_by_vector(v)` takes a vector |
| `max_marginal_relevance_search(q, k=3)` | MMR: close to the question, but different from each other |
| `asimilarity_search(q)` | The async version. The other calls have one too |
| `similarity_search(q, filter=...)` | Only documents that pass the filter. Here it is a function, many other stores use a dict |

### Load the same file twice

```python
leave = splitter.split_documents(load_pdf("leave.pdf"))
store.add_documents(leave)                          # the script runs a second time
show("How long is my vacation?", k=4)

store = InMemoryVectorStore(embeddings)             # start again, now with fixed ids
ids = ["{source}-{page}-{start_index}".format(**c.metadata) for c in chunks]
for run in (1, 2):
    store.add_documents(chunks, ids=ids)
    print("run", run, "->", len(store.store), "chunks")
```

```output
How long is my vacation?
   0.53 [leave.pdf p.1] Holiday Full-time staff get 24 days of paid holiday a year. As
   0.53 [leave.pdf p.1] Holiday Full-time staff get 24 days of paid holiday a year. As
   0.39 [leave.pdf p.1] Up to 5 unused days move to the next year. They expire on 31 M
   0.39 [leave.pdf p.1] Up to 5 unused days move to the next year. They expire on 31 M
run 1 -> 10 chunks
run 2 -> 10 chunks
```

- **Without ids, every run adds a copy.** The copies then fill the places of other useful chunks
- **With fixed ids** the second run overwrites the first
- When a file gets shorter, its old chunks stay. So delete the old ids of the file first, with `store.delete(ids)`
- For many files, `index()` from `langchain_core.indexing` does both: it skips what has not changed and removes what is gone

### Retrievers

- **A retriever is a Runnable, a vector store is not.** So only the retriever has `invoke` and `batch`

```python
retriever = store.as_retriever(search_type="similarity", search_kwargs={"k": 1})
questions = ["What may a hotel cost?", "Can I return a gift card?"]
for question, docs in zip(questions, retriever.batch(questions)):
    print(question, "->", cite(docs[0]))
```

```output
What may a hotel cost? -> [travel.pdf p.2]
Can I return a gift card? -> [refunds.pdf p.2]
```

- `search_type`: `"similarity"` (default), `"mmr"` or `"similarity_score_threshold"`
- **The threshold does not work with `InMemoryVectorStore`:** it raises `NotImplementedError`. Chroma and PGVector support it, with a `score_threshold` between 0 and 1
- Any function becomes a retriever with the decorator `@chain`

### Retrieval as an agent tool, with citations (*added by Claude*)

The model decides **when** to search, and every chunk arrives labelled with its source.

```python
from langchain.tools import tool

@tool(response_format="content_and_artifact")
def search_policies(query: str):
    """Search the company policies. Use for any question about leave, travel or refunds."""
    found = store.similarity_search_with_score(query, k=3)
    docs = [doc for doc, score in found if score >= 0.2]
    if not docs:
        return "No policy found for this question.", []
    text = "\n\n".join(f"{cite(d)} {d.page_content}" for d in docs)
    return text, docs                       # text: for the model. docs: for your app

print(search_policies.invoke({"query": "Who won the football match?"}))
```

```output
No policy found for this question.
```

- **The cut-off (0.2) lets the tool say "nothing found".** Without it the model gets unrelated text and may build an answer from it
- The number fits this embedding model only. How to find yours is in the next part

```python
from langchain.agents import create_agent

agent = create_agent(
    "openai:gpt-5-mini",
    tools=[search_policies],
    system_prompt=("Answer only from search_policies results and cite them as [file p.N]. "
                   "If the results don't contain the answer, say you don't know."),
)
result = agent.invoke({"messages": [("user", "How long is my vacation, and does it expire?")]})
for m in result["messages"]:
    print(f"{m.type}: {m.text or m.tool_calls[0]['args']}")
sources = result["messages"][2].artifact
print("for your app:", [cite(d) for d in sources])
```

```output
human: How long is my vacation, and does it expire?
ai: {'query': 'paid holiday days and when they expire'}
tool: [leave.pdf p.1] Holiday Full-time staff get 24 days of paid holiday a year. Ask your manager two weeks ahead. Up to 5 unused days move

[leave.pdf p.1] Up to 5 unused days move to the next year. They expire on 31 March.

[travel.pdf p.2] to 35 euros a day. Keep every receipt.
ai: You get 24 days of paid holiday a year [leave.pdf p.1]. Up to 5 unused days move to the next year. They expire on 31 March [leave.pdf p.1].
for your app: ['[leave.pdf p.1]', '[leave.pdf p.1]', '[travel.pdf p.2]']
```

- **The model's replies are scripted** in this chapter. The search, the scores and the database are real
- `content_and_artifact`: the model sees the labelled text. The `Document`s ride along on `ToolMessage.artifact`, for clickable sources in your app ([Chapter 5](05-tools.md), 5.11)
- The third chunk in the result doesn't fit the question. Search brings some noise, and the model has to ignore it
- **The labels in the tool's output** and **the "say you don't know" rule** do more against invented answers than a bigger model

### Measure retrieval before tuning prompts

```python
CASES = [("How long is my vacation?", "leave.pdf", 1),
         ("How early must I ask for time off?", "leave.pdf", 1),
         ("Do I need a medical certificate?", "leave.pdf", 2),
         ("Can I take a cab home?", "travel.pdf", 1),
         ("I lost the bill from the restaurant", "travel.pdf", 2),
         ("Do you pay back postage?", "refunds.pdf", 2)]

def hit_rate(k, cutoff):
    missed = []          # questions whose right page was not found
    for question, source, page in CASES:
        found = store.similarity_search_with_score(question, k=k)
        right = [score for doc, score in found if score >= cutoff
                 and (doc.metadata["source"], doc.metadata["page"]) == (source, page)]
        if not right:
            missed.append(question)
    print(f"k={k}, cut-off {cutoff}: {len(CASES) - len(missed)}/{len(CASES)}")
    for question in missed:
        print("   missed:", question)

for k, cutoff in [(1, 0), (3, 0), (3, 0.2), (3, 0.3)]:
    hit_rate(k, cutoff)
```

```output
k=1, cut-off 0: 4/6
   missed: How early must I ask for time off?
   missed: I lost the bill from the restaurant
k=3, cut-off 0: 6/6
k=3, cut-off 0.2: 6/6
k=3, cut-off 0.3: 3/6
   missed: How early must I ask for time off?
   missed: Do I need a medical certificate?
   missed: I lost the bill from the restaurant
```

- **Hit rate:** for how many questions is the right page among the chunks found?
- **This test chose both numbers for us.** One chunk is too few, and a cut-off of 0.3 throws away right answers
- **No cut-off is perfect.** "Can I bring my dog to work?" isn't in any policy and scores 0.26, more than the real question about the certificate (0.22). So the rule "say you don't know" stays in the prompt
- **Compare the page, not only the file.** With one PDF, every chunk comes from the right file, and the result is always 100%
- A low hit rate means: fix the chunks, the filters or the embedding model, or fetch more chunks. A better prompt can't fix a missing chunk

> [!IMPORTANT]
> **🏭 In production**
> - Retrieval quality decides answer quality: build a small set of real questions with known answer passages and measure hit rate before tuning prompts
> - Hybrid search (keywords + vectors) and a re-ranker often beat a bigger model
> - Store source and page metadata so every answer can cite where it came from
> - **Permissions:** store the allowed groups there too, and filter by the logged-in user in your code. Never let the model choose that filter
> - Text in a PDF can hold instructions for the model. Treat it as untrusted ([Chapter 9](09-guardrails-to-do-lists-and-tool-resilience.md), 9.12)
> - *Added by Claude.*

## 16.2 SQL agent

```mermaid
flowchart TB
    Q([Question]) --> T["Look at the tables<br/>and their columns"]
    T --> W[Model writes a query]
    W --> R["The tool runs it<br/>read-only, one file,<br/>limited time and rows"]
    R -- "error text" --> W
    R -- "rows" --> A([Answer])
```

- The agent lists the tables, reads the columns it needs, writes a query, runs it, fixes its own errors and answers
- **You run SQL that a model wrote.** So the limits belong in the code and in the database user, not in the prompt
- We use the docs' sample database, a music shop:

```python
import shutil
import sqlite3
import time
import urllib.request

URL = "https://storage.googleapis.com/benchmarks-artifacts/chinook/Chinook.db"
urllib.request.urlretrieve(URL, "Chinook.db")
shutil.copy("Chinook.db", "copy.db")                 # we are about to break one

def docs_query(sql):
    """What the query tool on the docs page does."""
    con = sqlite3.connect("copy.db")
    try:
        return str(con.execute(sql).fetchall())
    except Exception as e:
        return f"Error: {e}"
    finally:
        con.close()

COUNT = "SELECT COUNT(*) FROM Genre"
for sql in [COUNT, "DELETE FROM Genre", COUNT, "DROP TABLE Genre", COUNT]:
    print(f"{sql:26} -> {docs_query(sql)}")
print("SELECT * FROM Track ->", len(docs_query("SELECT * FROM Track")), "characters")
```

```output
SELECT COUNT(*) FROM Genre -> [(25,)]
DELETE FROM Genre          -> []
SELECT COUNT(*) FROM Genre -> [(25,)]
DROP TABLE Genre           -> []
SELECT COUNT(*) FROM Genre -> Error: no such table: Genre
SELECT * FROM Track -> 294258 characters
```

- **`DROP TABLE` deleted the table.** The docs' prompt forbids changes, but nothing in their code stops one
- **`DELETE` did nothing, and gave no error.** `sqlite3` undoes it, because nobody called `commit()`. The model sees `[]` and may report success
- **One careless `SELECT *` sends the whole table to the model,** and you pay for every row

### Three tools with four limits

```python
from langchain.tools import tool

MAX_ROWS, MAX_SECONDS = 50, 2

def fetch(sql, params=()):
    con = sqlite3.connect("file:Chinook.db?mode=ro", uri=True)   # 1. read-only
    con.setlimit(sqlite3.SQLITE_LIMIT_ATTACHED, 0)               # 2. one file only
    end = time.monotonic() + MAX_SECONDS
    con.set_progress_handler(lambda: time.monotonic() > end, 10_000)  # 3. limited time
    try:
        return con.execute(sql, params).fetchmany(MAX_ROWS + 1)       # 4. limited rows
    finally:
        con.close()

@tool
def sql_db_list_tables() -> str:
    """List the tables in the database."""
    rows = fetch("SELECT name FROM sqlite_master WHERE type = 'table'")
    return ", ".join(name for (name,) in rows if not name.startswith("sqlite_"))

@tool
def sql_db_schema(table_name: str) -> str:
    """The columns of one table and 3 sample rows. Call sql_db_list_tables first."""
    found = fetch("SELECT sql FROM sqlite_master WHERE type = 'table' AND name = ?", (table_name,))
    if not found:
        return f"Error: there is no table {table_name!r}"
    rows = fetch(f'SELECT * FROM "{table_name}" LIMIT 3')
    return found[0][0] + "\n3 sample rows:\n" + "\n".join(map(str, rows))

@tool
def sql_db_query(query: str) -> str:
    """Run one SQL query and get the rows. After an error, fix the query and try again."""
    try:
        rows = fetch(query)
    except sqlite3.Error as e:
        return f"Error: {e}"
    more = f"\n(only the first {MAX_ROWS} rows)" if len(rows) > MAX_ROWS else ""
    return str(rows[:MAX_ROWS]) + more

print(sql_db_list_tables.invoke({}))
print(sql_db_schema.invoke({"table_name": "Genre"}), "\n")
for sql in ["DROP TABLE Genre", "ATTACH 'copy.db' AS other", "SELECT Title FROM Track",
            "SELECT COUNT(*) FROM Track, Track b, Track c"]:
    print(f"{sql:44} -> {sql_db_query.invoke({'query': sql})}")
rows = sql_db_query.invoke({"query": "SELECT * FROM Track"})
print("SELECT * FROM Track ->", len(rows), "characters, ending with", rows[-24:])
```

```output
Album, Artist, Customer, Employee, Genre, Invoice, InvoiceLine, MediaType, Playlist, PlaylistTrack, Track
CREATE TABLE [Genre]
(
    [GenreId] INTEGER  NOT NULL,
    [Name] NVARCHAR(120),
    CONSTRAINT [PK_Genre] PRIMARY KEY  ([GenreId])
)
3 sample rows:
(1, 'Rock')
(2, 'Jazz')
(3, 'Metal')

DROP TABLE Genre                             -> Error: attempt to write a readonly database
ATTACH 'copy.db' AS other                    -> Error: too many attached databases - max 0
SELECT Title FROM Track                      -> Error: no such column: Title
SELECT COUNT(*) FROM Track, Track b, Track c -> Error: interrupted
SELECT * FROM Track -> 4578 characters, ending with (only the first 50 rows)
```

- **Four limits in `fetch`,** and all four held. The second needs Python 3.11. Without it, a read-only connection could still read another SQLite file on the machine
- **Errors come back as text,** so the model can read them and try again
- The sample rows help the model see how values are written. They also show real data: for `Customer` they hold names and email addresses
- **So give the agent its own database user** that may read only the tables it needs. In PostgreSQL that is `GRANT SELECT`, best on views without personal columns
- The docs have a fourth tool, `sql_db_query_checker`. It asks a model to look for typical mistakes before the query runs. That costs one more model call per query, and it doesn't protect the data

### The agent at work

```python
from langchain.agents import create_agent

SYSTEM_PROMPT = """You answer questions about a SQLite database.
Always look at the tables first, then at the columns of the tables you need.
Write one correct query. Ask only for the columns you need, and for at most 5 rows
unless the user wants more. If a query fails, fix it and try again."""
TOOLS = [sql_db_list_tables, sql_db_schema, sql_db_query]
agent = create_agent("openai:gpt-5-mini", tools=TOOLS, system_prompt=SYSTEM_PROMPT)

def show(m):
    if m.type == "ai" and m.tool_calls:
        for call in m.tool_calls:
            print("CALL  ", call["name"], *[value[:62] for value in call["args"].values()])
    elif m.type == "tool":
        print("RESULT", m.text.split("\n")[0][:80])
    else:
        print("ANSWER", m.text)

question = {"messages": [("user", "Which music genres have the longest tracks?")]}
for part in agent.stream(question, stream_mode="updates", version="v2"):
    for update in part["data"].values():
        for m in update["messages"]:
            show(m)
```

```output
CALL   sql_db_list_tables
RESULT Album, Artist, Customer, Employee, Genre, Invoice, InvoiceLine, MediaType, Playl
CALL   sql_db_schema Genre
RESULT CREATE TABLE [Genre]
CALL   sql_db_schema Track
RESULT CREATE TABLE [Track]
CALL   sql_db_query SELECT g.Name, AVG(t.Length) FROM Track t JOIN Genre g USING (
RESULT Error: no such column: t.Length
CALL   sql_db_query SELECT g.Name, ROUND(AVG(t.Milliseconds) / 60000.0, 1) AS minu
RESULT [('Sci Fi & Fantasy', 48.5), ('Science Fiction', 43.8), ('Drama', 42.9)]
ANSWER Sci Fi & Fantasy has the longest tracks, 48.5 minutes on average, then Science Fiction (43.8) and Drama (42.9).
```

- **The repair loop:** the first query failed, the model read the error, and the second one worked
- Long calls and results are cut here
- **A query can run fine and still give a wrong number,** for example with a wrong `JOIN`. Show the SQL next to the answer, and keep some questions with known answers as a test ([Chapter 15](15-testing-agents-and-tracing.md), 15.4)
- An agent that keeps failing is stopped with `ToolCallLimitMiddleware` ([Chapter 8](08-prebuilt-middleware-limits-fallback-and-pii.md), 8.2). The modes of `stream()` are in [Chapter 6](06-agents-and-memory.md), 6.14
- **To ask a person before each query,** add `HumanInTheLoopMiddleware(interrupt_on={"sql_db_query": True}, interrupt_mode="per_call")` and a checkpointer ([Chapter 11](11-runtime-and-human-in-the-loop.md), 11.11)
- Approval doesn't replace the four limits. After ten harmless queries, people click "yes" without reading

> [!IMPORTANT]
> **🏭 In production**
> - Connect the SQL agent with a read-only database user and a row limit in code; prompts are not permissions
> - Use a copy of the database (a read replica), so a slow query can't slow down your app
> - Log every generated query with the user and question for audit
> - *Added by Claude.*

## 16.3 Voice agent: the sandwich

- Every voice agent must **listen, think, speak**. There are two ways to build one:

| | Sandwich: speech to text, agent, text to speech | Speech to speech: one model |
|---|---|---|
| How | Three parts, each can be swapped | A multimodal model takes audio and returns audio |
| Good | Control over each part, newest text models, you can read what happens | Simpler, often faster, hears the tone of your voice |
| Bad | More services to run. Turning speech into text loses tone and emotion | Fewer models, harder to switch, less control |

- We build the sandwich, like the docs:

```mermaid
flowchart TB
    M([Microphone]) -- audio --> S["Speech to text<br/>stt_stream"]
    S -- "your words" --> A["Agent<br/>agent_stream"]
    A -- "its words,<br/>as they are written" --> T["Text to speech<br/>tts_stream"]
    T -- audio --> L([Loudspeaker])
```

- Each part is an **async generator**: it passes on every event it gets, and adds its own. So the first words are spoken while the model still writes the rest
- **Text stands in for sound here,** so everything runs on your computer without any account

### The three parts

```python
import asyncio
from dataclasses import dataclass

@dataclass
class Event:
    type: str                 # stt_chunk, stt_output, agent_chunk or tts_chunk
    text: str = ""
    audio: bytes = b""

async def stt_stream(audio_stream):
    """Audio in, words out. Here the "audio" is just text in bytes."""
    heard = asyncio.Queue()

    async def listen():                              # its own task: it always listens
        async for audio in audio_stream:
            await heard.put(audio.decode())
        await heard.put(None)                        # the call is over

    task = asyncio.create_task(listen())
    while (words := await heard.get()) is not None:
        yield Event("stt_chunk", words.split()[0])   # a first guess, while you speak
        yield Event("stt_output", words)             # the final text
    await task
```

- `stt_chunk` is good for showing on the screen. `stt_output` is final and starts the agent

```python
from langchain.agents import create_agent
from langchain.messages import AIMessage, HumanMessage
from langchain_core.utils.uuid import uuid7
from langgraph.checkpoint.memory import InMemorySaver

def add_to_order(item: str, quantity: int) -> str:
    """Add an item to the customer's sandwich order."""
    return f"Added {quantity} x {item} to the order."

agent = create_agent(
    "openai:gpt-5-mini",
    tools=[add_to_order],
    system_prompt=("You take orders in a sandwich shop. Answer in one or two short sentences. "
                   "No emojis, special characters or markdown: your words are read aloud."),
    checkpointer=InMemorySaver(),
)

async def agent_stream(events):
    """Words in, the agent's words out, as they are written."""
    config = {"configurable": {"thread_id": str(uuid7())}}       # one thread per phone call
    async for event in events:
        yield event
        if event.type == "stt_output":
            question = {"messages": [HumanMessage(event.text)]}
            async for part in agent.astream(question, config, stream_mode="messages", version="v2"):
                message, metadata = part["data"]
                if isinstance(message, AIMessage) and message.text:    # not the tool's result
                    yield Event("agent_chunk", message.text)
```

- **One `thread_id` per call** plus a checkpointer: the agent remembers what you ordered a minute ago
- **The prompt asks for short answers without markdown.** Long text means long audio, and a speech engine would read the `**` aloud
- `stream_mode="messages"` also delivers tool results. The `isinstance` check keeps them from being spoken

```python
from langchain_core.runnables import RunnableGenerator

async def tts_stream(events):
    """The agent's words in, audio out. Here the "audio" is text in bytes again."""
    async for event in events:
        yield event
        if event.type == "agent_chunk":
            yield Event("tts_chunk", audio=event.text.encode())

pipeline = (RunnableGenerator(stt_stream)
            | RunnableGenerator(agent_stream)
            | RunnableGenerator(tts_stream))

async def microphone():
    yield b"Two cheese sandwiches please"

async def phone_call():
    async for event in pipeline.atransform(microphone()):
        print(f"{event.type:12}", event.audio or repr(event.text))

runner = asyncio.Runner()             # one event loop for all calls
runner.run(phone_call())
```

```output
stt_chunk    'Two'
stt_output   'Two cheese sandwiches please'
agent_chunk  'Two'
tts_chunk    b'Two'
agent_chunk  ' cheese'
tts_chunk    b' cheese'
agent_chunk  ' sandwiches,'
tts_chunk    b' sandwiches,'
agent_chunk  ' noted.'
tts_chunk    b' noted.'
```

- **The first word is spoken before the answer is finished.** `agent_chunk` and `tts_chunk` take turns
- The tool ran in between, in silence. If a tool is slow, let the agent say "One moment" first
- **Why a `Runner` (Python 3.11)?** A second `asyncio.run()` with the same model fails with `Event loop is closed`. A web server has one loop anyway, and in a notebook you write `await phone_call()`
- `RunnableGenerator` turns an async generator into a Runnable, so `|` can chain them

### What if you say "stop"?

```python
async def impatient_caller():
    yield b"Two cheese sandwiches please"
    await asyncio.sleep(1)
    print("\n   >>> you say: Stop")
    yield b"Stop"

async def phone_call():
    async for event in pipeline.atransform(impatient_caller()):
        if event.type == "stt_output":
            print(f"\n   agent hears: {event.text}")
        elif event.type == "tts_chunk":
            print(event.audio.decode(), end="")

runner.run(phone_call())
```

```output
   agent hears: Two cheese sandwiches please
Two cheese sandwiches, noted. That
   >>> you say: Stop
 is nine euros. We also have soup today.
   agent hears: Stop
Okay.
```

- **The agent talks on, and hears "Stop" only at the end.** `agent_stream` takes the next event only when its answer is complete. The docs' code works the same way
- **To let people interrupt** (developers call it *barge-in*), run the answer as its own task. Cancel it when a new `stt_chunk` arrives
- Then also throw away the audio that is still waiting in the speech service and in the browser
- The answer that was cut off is not in the agent's memory. It doesn't know how much you heard

### With real sound

- The docs send the browser's microphone over a **WebSocket** and use two services: AssemblyAI for speech to text and Cartesia for text to speech
- Their agent and pipeline are the same as here. Only `stt_stream` and `tts_stream` change: they talk to the services
- Take the two client classes from the [reference app](https://github.com/langchain-ai/voice-sandwich-demo). On the docs page they are shortened, for example `close()` is missing
- **Speed:** the docs name a delay of less than 0.7 seconds, with some providers. Measure it, because a long pause feels broken
- **Keep the key safe:** the docs' Cartesia client puts the API key into the web address it connects to. Keep that connection on your server, and the address out of your logs and traces

## 16.4 Questions from the class

- None in the class material for this chapter. It comes from the LangChain docs only

## 16.5 Interview corner

**What interviewers listen for:** you can draw the **index vs query** pipeline, you know retrieval quality must be measured, and you lock down the database rather than trusting the prompt.

### 🟢 Basic

<details class="qa"><summary>1. What is the difference between a vector store and a retriever?</summary>

- A vector store adds and searches documents; a retriever is a Runnable that takes a query and returns documents
- *Stronger answer:* a retriever can wrap anything, even an API; `as_retriever` wraps a vector store

</details>

<details class="qa"><summary>2. Why split documents before indexing?</summary>

- A page is too coarse; small chunks with overlap keep a passage from being diluted by its surroundings
- *Stronger answer:* `add_start_index` keeps the position so you can find the source text. And chunk size is a tested choice: try two sizes on your own questions

</details>

### 🟡 Intermediate

<details class="qa"><summary>3. How do you make a SQL agent safer?</summary>

- A read-only connection and a database user that sees only the tables it needs
- Limits on rows and time in the code, and human approval on `sql_db_query`
- *Stronger answer:* the prompt is not enforcement; the database permission is. With the docs' demo tools, a `DROP TABLE` really deletes the table

</details>

<details class="qa"><summary>4. Why return SQL errors as text?</summary>

- The model reads the error and rewrites the query, which is the repair loop
- *Stronger answer:* limit the loop, for example with `ToolCallLimitMiddleware`, or a model that can't fix its query keeps paying for new tries

</details>

### 🔴 Senior

<details class="qa"><summary>5. Sandwich or speech to speech?</summary>

- Sandwich for control and newest models; speech to speech for simplicity and tone, at the cost of lock-in
- *Stronger answer:* with the sandwich you also have a text of every step, so you can test, log and check it like any other agent

</details>

<details class="qa"><summary>6. Your RAG answers are wrong although the documents contain the answer. Where do you look?</summary>

- Retrieval first: is the right chunk in the top-k? Check chunk size, overlap, embeddings and filters
- *Stronger answer:* measure hit rate on a labelled set, add hybrid search or re-ranking, then fix the prompt; only then try a bigger model

</details>

<details class="qa"><summary>7. You loaded the new policy yesterday, but the bot still quotes the old one. Why?</summary>

- The old chunks are still in the store. Adding a new version doesn't remove the old one
- Give chunks fixed ids, and delete the old ids of a file before you load it again
- *Stronger answer:* let `index()` do it, keep a date in the metadata, and test it: change one sentence, load again, and search for the old one

</details>

<details class="qa"><summary>8. Users ask things your documents don't cover, and the bot answers anyway. What do you change?</summary>

- Search always returns something, so the model gets unrelated text. Add a cut-off on the score and the rule "say you don't know"
- *Stronger answer:* choose the cut-off with a hit rate test, because a high one also throws away right answers. And put questions without an answer into the eval set

</details>

<details class="qa"><summary>9. Your SQL agent is read-only. What can still go wrong?</summary>

- It can read personal data, send a huge result to the model, or slow down the database with one bad query
- The worst case gives no error: a valid query with a wrong `JOIN` returns a wrong number
- *Stronger answer:* views without personal columns, limits on rows and time, a read replica, and an eval set of questions with known numbers. Show the SQL next to the answer

</details>

<details class="qa"><summary>10. A caller says "stop", but the voice agent keeps talking. Why, and how do you fix it?</summary>

- The agent stage reads the next event only when its answer is complete
- Run the answer as its own task and cancel it when new speech arrives
- *Stronger answer:* also drop the audio that is already waiting in the speech service and the browser, and decide what the memory should say about a half-spoken answer

</details>

> [!TIP]
> **🧩 Design question to practise:** *"Build a policy Q&A bot over 2,000 internal PDFs that must cite sources."* Cover loading, chunking, metadata, the vector store, evaluation of retrieval, and keeping the index fresh.

## Cheat sheet

```python
# search: once per file
splitter = RecursiveCharacterTextSplitter(chunk_size=1000, chunk_overlap=200,
                                          add_start_index=True)
chunks = splitter.split_documents(pages)          # pages: Documents with source and page
embeddings = init_embeddings("huggingface:sentence-transformers/all-MiniLM-L6-v2")
store = InMemoryVectorStore(embeddings)
ids = ["{source}-{page}-{start_index}".format(**c.metadata) for c in chunks]
store.add_documents(chunks, ids=ids)              # fixed ids: a second run adds no copies
# search: every question
store.similarity_search_with_score("question", k=3)                 # higher or lower? test it
retriever = store.as_retriever(search_type="mmr", search_kwargs={"k": 4})
retriever.invoke("question")

# SQL: the limits are in the connection, not in the prompt
con = sqlite3.connect("file:Chinook.db?mode=ro", uri=True)
con.setlimit(sqlite3.SQLITE_LIMIT_ATTACHED, 0)
con.set_progress_handler(lambda: time.monotonic() > end, 10_000)
rows = con.execute("SELECT Name FROM Genre").fetchmany(50)

# voice: three async generators in a chain
pipeline = (RunnableGenerator(stt_stream) | RunnableGenerator(agent_stream)
            | RunnableGenerator(tts_stream))
```

## Recap

- Semantic search = split, embed, store, search; the retriever is the Runnable
- Join the broken lines of a PDF, count pages from 1, and look out for scanned pages without text
- Load with fixed ids, or a second run fills the results with copies
- Search always returns something. Choose `k` and the cut-off with a hit rate test, not by feeling
- SQL agent = list tables, read columns, query; errors go back to the model as text
- The four limits of the SQL tool are in the code: read-only, one file, limited time, limited rows
- Voice sandwich = speech to text, agent, text to speech, each an async generator
- Fake components prove wiring, not quality

## Practice

1. Take a PDF of your own through the whole chain. Does any page give the warning?
2. Load it twice without ids and look at the top 4 results. Then add fixed ids
3. Write ten questions with the right page and measure the hit rate for `k=1` and `k=3`. Then change `chunk_size` and measure again
4. Ask the tool three questions that your PDF doesn't answer. Which cut-off refuses them, and does it cost right answers?
5. Remove `mode=ro` and run `DROP TABLE` on a **copy** of the database. Put it back and try again
6. Rebuild `agent_stream` so that "Stop" stops the answer at once

## How this chapter was checked

- **2026-12-25, the output boxes:** every box is real output, from `langchain` 1.5.0 and 1.7.1 with the same text on both
- **Also used:** `langgraph` 1.2.25 and 1.3.5, `langchain-core` 1.9.6, `langchain-text-splitters` 1.2.0, `langchain-huggingface` 1.3.0, `pypdf` 7.4.2, `fpdf2` 2.9.0, Python 3.13
- **Real:** the PDFs, the embedding model with all its scores, the docs' Chinook database, every query, the agents, tools and pipelines
- **Scripted:** the replies of `gpt-5-mini`, its tool calls and its SQL included, by a local stand-in for the OpenAI API. So the boxes don't show how well a model writes SQL
- **Corrected while running them:**
  - Older text of this chapter said that a lower score means closer. In the in-memory store it is the other way round
  - The old practice task with `score_threshold` had no solution: the in-memory store doesn't support it
  - The docs' `sqlite3` tool lets `DROP TABLE` through, and hides that a `DELETE` was undone
  - The docs now have the fourth tool `sql_db_query_checker`, and both agent pages use `stream()` instead of `stream_events(version="v3")`
- **One home per topic:** streaming is in 6.14, approvals in 11.11, evals in 15.4, RAG in general in the Deep Agents book
- **Checked, but not in a box:**
  - 16.1: every row of the search table, `@chain`, `store.delete`; `index()` skipped 10 unchanged chunks and removed the old ones of a shorter file; with the line breaks left in, the overlap repeated nothing
  - 16.2: with approval, listing tables and reading columns ran, and every query waited for a yes
  - 16.2: without the `setlimit` line a read-only connection read a second file; the sample rows of `Customer` hold email addresses; an unknown table name is refused
  - 16.3: "Stop" with the answer in its own task stopped it at once, and the half answer was missing from the memory; without the `isinstance` check the tool's result is in the stream
- **Not run:** a real chat model, OpenAI embeddings, Chroma and PGVector (their support for the threshold was read in their code), PostgreSQL, OCR, AssemblyAI, Cartesia, WebSockets, real sound. The 0.7 seconds are the docs' number
- **Added by Claude:** the policy PDFs, joined lines, pages from 1, fixed ids, the cut-off, the citation tool, the hit rate, the four limits, and the "stop" test
  - Also the 🏭 boxes, interview questions 6 to 10, the design question and the cheat sheet

## Sources and further reading

- LangChain docs, read 2026-12-25: [Build a semantic search engine](https://docs.langchain.com/oss/python/langchain/knowledge-base), [Build a SQL agent](https://docs.langchain.com/oss/python/langchain/sql-agent) and [Build a voice agent](https://docs.langchain.com/oss/python/langchain/voice-agent)
- The [reference app](https://github.com/langchain-ai/voice-sandwich-demo) for the voice agent, with the real speech clients
- The embedding model [all-MiniLM-L6-v2](https://huggingface.co/sentence-transformers/all-MiniLM-L6-v2) and the sample database [Chinook](https://storage.googleapis.com/benchmarks-artifacts/chinook/Chinook.db) (a direct download, 0.9 MB)
- Python's [`sqlite3`](https://docs.python.org/3/library/sqlite3.html): read-only connections, `setlimit`, `set_progress_handler` and when a transaction starts

Previous: [Chapter 15, Testing agents and tracing](15-testing-agents-and-tracing.md) · Next: [Chapter 17, Interview questions](17-interview-questions.md)
