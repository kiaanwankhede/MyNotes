# Chapter 6: How do I build a server for real work?

*You learn to connect a real database, to keep the server fast when many people use it, to run jobs that take minutes, and to test all of it.*

> [!NOTE]
> **How to read this chapter**
> - You need Chapters 2 to 5, above all the errors from [4.6](04-good-tools.md) and the safe repeat from [4.7](04-good-tools.md)
> - The examples use PostgreSQL, a common database. You don't have to install it. The ideas are the same for other databases
> - If you have little time, read 6.1, 6.2, the first half of 6.3, and "The check that people forget" in 6.5. Read 6.4 if you have slow jobs, and 6.7 before you give a server to others
> - The chapter is long. 6.2, 6.3 and 6.4 each have a marked point where you can stop and read the rest later

**Four words that you need everywhere here.** Say you start your server twice:

- **Process:** a running program. Your server is one process
- **Copy:** the same server started once more. That is a second process with its own memory. A server with many users often runs in several copies
- **Thread:** a line of work inside one process. With several threads, a program can do several things at the same time
- **Worker:** a second, separate program that does long jobs (6.4)

**And four words of SQL,** the language of databases: `select` reads rows, `insert` adds a row, `update` changes one, and `where` says which rows are meant.

**Is this about a server on my computer or online?** 6.1, 6.2, 6.4, 6.6 and 6.7 hold for both. 6.3 and 6.5 matter above all for a server **online**, which many people use at the same time (Chapter 7). With stdio, each app starts its own copy for one person ([2.1](02-first-server.md)).

## 6.1 How do I connect my database or API?

> [!IMPORTANT]
> **🎤 "How do you structure an MCP server?"**
>
> In two layers.
>
> - My own code knows the database and the rules, and it knows nothing about MCP.
> - The MCP layer is thin: it takes the input, calls my code and turns the result into something that a model understands.
> - Connections are opened once, when the server starts, and shared by all calls.
> - Passwords come from environment variables, never from the code.

**The problem.** Until now, our orders stood in a small Python dictionary. Real orders are in a database. The first idea is to write everything into the tool: the password, the connection, the SQL and the text for the model. It works. Then a colleague wants the same function for the website, and it is stuck inside a tool. And when many people use it, the server gets slow.

**An everyday example.** You are on holiday, and your bicycle breaks. In the workshop, the mechanic doesn't speak your language. But there is an interpreter at the counter. The interpreter explains to the mechanic what you need, and explains to you what the mechanic says. The interpreter doesn't repair anything. And if the workshop changes its tools, the interpreter doesn't need to learn anything new.

**Now the technical part.** This is the whole way of one call:

```mermaid
%%{init: {"themeVariables": {"fontSize": "17px"}, "flowchart": {"nodeSpacing": 18, "rankSpacing": 32, "padding": 8}}}%%
flowchart TD
    A["App"] -->|tools/call| B["server.py<br/>the MCP layer"]
    B -->|find_status| C["orders.py<br/>your own code"]
    C -->|borrows a connection| D["Pool"]
    D --> E[("Database")]
```

So the server gets two files. The first one is the mechanic, `orders.py`:

```python
# no MCP in this file
WORDS = {
    0: "open", 1: "paid",
    2: "shipped", 3: "cancelled",
}

def find_status(pool, order_id):
    with pool.connection() as db:
        row = db.execute(
            "select status from orders "
            "where id = %s",
            (order_id,),
        ).fetchone()
    if row is None:
        return None
    return WORDS.get(
        row[0], "unknown")
```

This is normal Python. A website or a test can use it, too. Two details:

- **`%s`** is a place for a value. The database gets the SQL and the value separately, so the value can never become a part of the command. Don't build SQL with an f-string from the input of a model. I sent the "order number" `A17' or '1'='1`, a classic attack. The answer was only that there is no such order. Chapter 9 shows what happens otherwise
- **`WORDS`** turns the number from the database into a word. A model can't know what status 2 means. (Each system has its own numbers. The delivery API in [1.4](01-what-is-mcp.md) used others)

`pool` comes from the second file, the interpreter. This is the first half of `server.py`:

```python
import os

from fastmcp import FastMCP, Context
from fastmcp.exceptions import ToolError
from fastmcp.server.lifespan import (
    lifespan)
from psycopg_pool import ConnectionPool

from orders import find_status

@lifespan
async def open_pool(server):
    with ConnectionPool(
        os.environ["SHOP_DB"],
        max_size=10,
        timeout=5,
        check=ConnectionPool
            .check_connection,
    ) as pool:
        pool.wait(timeout=10)
        yield {"pool": pool}

mcp = FastMCP(
    "Shop",
    lifespan=open_pool,
    mask_error_details=True,
)
```

(`psycopg` is the usual Python library for PostgreSQL. You install it with `pip install "psycopg[binary,pool]"`.)

**What is a lifespan?** It is a function that runs once for the whole life of the server.

- Everything before `yield` happens at the start: here it prepares the connections.
- Everything after it happens at the end: here `with` closes them.
- `yield` means: hand this out and pause here until the server stops. What you `yield` is available in every tool.
- **Why not simply a line at the top of the file?** That works, too, and for an HTTP client I do it in 6.3. But such a line already runs when a test only imports the file, and nobody closes the connections properly at the end.

**What is a pool?** Opening a database connection is slow: both sides greet each other and check the password. So the pool keeps some connections open and lends them out.

A call borrows one, uses it and gives it back. That is `with pool.connection()`. At its end, the changes are saved (*commit*). If there was an error, they are all undone. I measured 200 lookups, on one computer, with a database that is not busy:

```output
new connection each time:  12.4 ms
from the pool:              0.3 ms
```

(Average for one lookup.) With a database on another computer, the numbers are different.

These settings are important:

- **`max_size=10`:** at most ten connections. If ten calls are working, the eleventh waits. This protects the database from your server. But it counts for *one* process: six copies of the server can open 60.
- **`timeout=5`:** nobody waits longer than five seconds for a free connection. Then there is an error
- **`pool.wait(…)`:** wait at the start until the connections are open. Without this line, a server with a wrong password starts without a complaint, and only the first calls fail. With it, the server stops at the start, and the reason is in the log
- **`check=…`:** the pool looks whether a connection is still alive before it lends it out. I tested it by cutting four open connections, as happens when a database restarts. *Without* this line, the next four calls failed. With it, only the first one failed: it waited five seconds while the pool replaced the broken connections. All others worked

And here is the tool, second half of `server.py`:

```python
@mcp.tool
def order_status(
    order_id: str, ctx: Context
) -> str:
    """Find the status of one order."""
    pool = ctx.lifespan_context["pool"]
    found = find_status(pool, order_id)
    if found is None:
        raise ToolError(
            f"No order {order_id}. Ask "
            "the user for the number.")
    return found

if __name__ == "__main__":
    mcp.run()
```

You know `ctx` from [5.4](05-besides-tools.md): FastMCP hands it in, and the model doesn't see it. The tool does only three things: it fetches the pool, calls your code, and writes a useful text if nothing was found. Keep the tools this thin.

> [!WARNING]
> **One thing is still missing here.** This tool gives any order to anybody who asks. That is fine for a server that only your support team uses. If customers use it, the SQL needs one more line: the order must belong to the logged-in user. 6.5 shows how.

**Where is the password?** In the environment variable `SHOP_DB`. It contains the whole address, for example `postgresql://shop_app:…@db.example/shop`. With `os.environ["SHOP_DB"]`, the server doesn't even start if the variable is missing. That is good: you notice it at the start, and not at the first customer. In the log you then find `KeyError: 'SHOP_DB'`. (A clearer text, as in [2.3](02-first-server.md), is even better.)

Some apps don't pass your own environment variables on to a stdio server. So write `SHOP_DB` into the config of the app, as in [2.3](02-first-server.md).

**What about an API instead of a database?** The same plan. `orders.py` then calls a web address, and all calls share one HTTP client, the object that sends web requests and keeps the connections open. You see one in 6.3. And if you use SQLAlchemy, a common Python library for databases, the plan is the same, too.

**One big server or several?** My advice is one server for each group of users with the same rights:

- **The shop server** here has the tools for orders and carts
- **The server for free SQL** in 6.2 is another one. It is for a few employees, and it logs in to the database with a much weaker account
- **The reports** in 6.4 could be in the shop server or in their own

So a mistake in one server can't use the rights of the other.

**How the example fits.** The mechanic is `orders.py`, the interpreter is `server.py`. The workshop opens in the morning and closes in the evening: that is the lifespan. The tools of the workshop are lent out and come back: that is the pool.

**The limit.** Two layers are more files. For a server with one tool that reads one file, a single file is fine. My advice: separate them as soon as there is a database, or as soon as something else could use the same function.

## 6.2 How do I give an agent safe access to a company database?

> [!IMPORTANT]
> **🎤 "An agent should answer questions about our data with SQL. How do you make that safe?"**
>
> I don't trust the SQL, and I don't trust the model. The protection is in the database.
>
> - The agent gets its own account. It can't change our tables, and it can read only a few views that I have chosen, without personal data.
> - Each query has a time limit and a row limit.
> - And I describe what the data means, otherwise the agent gives wrong answers with correct SQL.
>
> **If they ask "Isn't it enough that my code allows only reading?"**
>
> No. This is the read-only mode of a transaction, a group of commands.
>
> - The query itself can end this mode with commit and then delete a table.
> - Security researchers showed exactly this with a well-known MCP server for PostgreSQL.
> - If the account has no right to write, no query can change that.
>
> **If they ask "And if the queries are heavy?"**
>
> Then they run on a read replica, a copy of the database that is updated all the time.
>
> - So they don't slow down the shop.

**The problem.** In [4.2](04-good-tools.md) you saw that narrow tools are safer. But your boss wants to ask: "In which month did we cancel the most orders?" And tomorrow something else. You can't write a tool for each question. So for the employees who do such analyses, the agent should write SQL itself. That is powerful, and it can go wrong in many ways.

**An everyday example.** You want to look something up in an old city archive. You don't get the key to the cellar. You get a reader's card.

With it you may order certain folders, not all. In the reading room you get *copies*. So the people who work with the originals don't have to wait for you. You may look, but not write in them. At six o'clock the room closes.

And at the entrance there is a sheet that explains the abbreviations in the old lists.

**Now the technical part.** These are the dangers, and what helps against each:

| Danger | What helps | Where is it? |
|---|---|---|
| The query changes or deletes something | An account without the right to write | Database |
| It reads personal data | A view that doesn't show it | Database |
| It runs forever | A time limit | Database |
| It brings 40,000 rows | A row limit | Your tool |
| The number is wrong | A description of the data | Your tool |
| It slows down the shop | A copy of the database | Database |

The most important protection is the **account**: no query can give itself more rights. The time limit is weaker, because a query can change it. So it needs one more line in the code, and you see it at the end of this section.

### Rule 1: its own account, and only views

A **view** is a stored query that looks like a table. You decide what is in it. A **schema** in a database is like a folder for tables and views, and a **role** is what PostgreSQL calls an account. The person who looks after the database runs this once:

```sql
create schema agent;

create view agent.orders as
select id, created,
  round(total / 100.0, 2)
    as total_euros,
  case status
    when 0 then 'open'
    when 1 then 'paid'
    when 2 then 'shipped'
    when 3 then 'cancelled'
    else 'unknown'
  end as status
from orders;

create role shop_agent
  login password '…';
grant usage on schema agent
  to shop_agent;
grant select on agent.orders
  to shop_agent;
alter role shop_agent
  set statement_timeout = '5s';
alter role shop_agent
  connection limit 5;
```

Three things happen here:

- **The view shows only what is needed.** The customer isn't in it. And it makes the data easier to understand: euros and not cents, words and not numbers. If somebody adds a status 4 later, the view says `unknown` and doesn't invent anything
- **The new account `shop_agent` gets only one part of our data:** this view. `usage` opens the folder, `select` allows reading. It has no right on the real tables. The view can still read them, because by default a view works with the rights of the person who made it
- **It gets limits:** a query may run for five seconds, and the account may have five connections. All copies of the server together share these five

Then I logged in as `shop_agent` and tried what an agent must not do:

```output
select * from customers
  permission denied for table customers
delete from orders
  permission denied for table orders
delete from agent.orders
  permission denied for view orders
select pg_sleep(20)
  canceling statement due to
  statement timeout
```

(`pg_sleep(20)` means: do nothing for 20 seconds.) It doesn't matter whether the model makes a mistake or somebody has tricked it. The database says no.

**Some things still work.** The account can see the names of tables and columns. And because all users share it, a query can see the other queries that are running with it, and even stop them. And don't give it functions that work with the rights of their owner (`security definer`), because they can do more than the account itself. So "it can't change our tables" is right, "it can do nothing" isn't.

### Why not just "read-only" in the code?

Because exactly this was a hole in a well-known server. The PostgreSQL example server from the MCP project (it is no longer maintained) started each query in a **read-only transaction**.

- A transaction is a group of commands that belong together, and `commit` ends it. Read-only means that the database refuses changes inside this group. It looks safe.
- The security team of Datadog showed the hole: the query could simply end this mode.

I tried the same with my own small program and an account that *may* write:

```output
drop table victim
  cannot execute DROP TABLE in a
  read-only transaction
commit; drop table victim
  COMMIT
```

(`victim` is a test table.) The first try was refused. In the second one, `commit` ended the protected group, and `drop table` came after it. The table was gone.

With the account `shop_agent`, the same trick brought only `must be owner of table victim`. That is the difference: a mode can be switched off by the query. The rights of the account can't.

For the same reason, don't search the text for forbidden words such as `delete`. There are too many ways to write a thing.

### Rule 2: the agent must know what the data means

The boss asks: "What were our sales in May?" The model writes a query that adds up all orders of May. The SQL is correct, and no error appears. But the cancelled orders are in it, too, so the number is wrong. **I think this is the most dangerous mistake here, because nobody notices it.** One sentence in the description prevents it: "Sales are orders with status paid or shipped."

So write down:

- **What one row is:** one order, not one product
- **Units:** euros or cents, with or without tax
- **What the words of your company mean:** what is a "sale", what is an "active customer"?
- **Traps:** "Orders before 2024 are in another system"

With one table, this fits into the docstring, as you will see in a moment. With thirty tables, make two more tools: one that lists or searches the tables, and `describe_table(name)`. So the model reads only what it needs. And check it with questions whose answer you know (Chapter 11).

### Rule 3: the tool sets limits, too

The tool itself is short. The longest part is the description:

```python
@mcp.tool
def run_sql(
    query: str, ctx: Context
) -> dict:
    """Answer a question about orders
    with one SELECT for PostgreSQL,
    without a semicolon at the end.

    Table agent.orders, one row for
    each order:
    - id: for example A17
    - created: day of the order
    - total_euros: price with tax
    - status: open, paid, shipped
      or cancelled

    Sales are orders with status paid
    or shipped. You get at most 100
    rows, so let the database count
    and add up.
    """
    pool = ctx.lifespan_context["pool"]
    rows = read_rows(pool, query)
    return {
        "rows": rows[:100],
        "more": len(rows) > 100,
    }
```

`read_rows` stands in the same file. It sends the query and turns mistakes into texts for the model:

```python
from psycopg import (
    DataError, ProgrammingError, errors)

def read_rows(pool, query):
    sql = (f"select * from (\n{query}\n"
           ") as q limit 101")
    try:
        with pool.connection() as db:
            db.execute("reset all")
            db.execute("set transaction"
                       " read only")
            return db.execute(
                sql, prepare=True
            ).fetchall()
    except errors.QueryCanceled:
        raise ToolError(
            "This took more than 5 "
            "seconds. Ask for less, "
            "for example one month.")
    except (ProgrammingError,
            DataError) as e:
        problem = (
            e.diag.message_primary
            or str(e))
        raise ToolError(
            f"SQL error: {problem}")
```

- **At most 100 rows.** The query of the model goes into brackets, and around it stands my own limit. Row 101 is only there to find out whether there is more. Then `more` is `true`
- **At most five seconds.** That comes from the account. If it takes longer, the model gets a text that it can use
- **Mistakes in the SQL go back to the model:** a wrong column, a wrong date. Then it can correct its query. All other errors stay hidden (`mask_error_details`, [4.6](04-good-tools.md)). They could contain the address of the database
- **Three lines are extra locks:** `reset all`, `read only` and `prepare=True`. I explain them at the end of this section

These calls went well or were refused in a useful way:

```output
select status, count(*) as n, …
  [["paid", 109, "3828.57"], …]
select email from agent.orders
  SQL error: column "email" does not
  exist
select pg_sleep(8)
  This took more than 5 seconds. …
```

(Shortened. I wrote these queries myself, there was no model in this test. The first one counts the orders of May 2026 for each status.)

Here the pool logs in as `shop_agent`, so this server has its own `SHOP_DB`. All copies of it share the five connections of the account. So copies × `max_size` must not be more than five, for example `min_size=1, max_size=2` with two copies. (You need `min_size` here. It is 4 by default, and the pool refuses a maximum that is smaller.)

Even one row can be huge, because a query can pack everything into one column. So for real use, also limit the number of characters ([4.5](04-good-tools.md)).

**Can't I take the SQL tools of LangChain instead?** Yes, but they don't replace these rules. LangChain's documentation gives the same advice: make the rights of the database account as narrow as possible.

### Rule 4: a copy, not the live system

Five seconds sound short. But several heavy queries at the same time can slow down the shop. So many companies let such questions run on a **copy** of the database that is updated all the time (a *read replica*). Or on a separate system for analysis that they have anyway.

A copy protects the *speed* of the shop. It doesn't protect *secrets*: personal data in a copy is still personal data. So you need the views as well.

**A customer can write an instruction into a text field,** and the model reads it and may follow it. An account that can only read doesn't stop that. So Supabase, a company that offers PostgreSQL, advises never to connect AI agents directly to production data. Chapter 9 is about this danger.

### Two questions from your security team

- **"Who ran which query?"** For the database, everybody is `shop_agent`. So the tool must write down the user, the query and the time. This is an exception to the rule that inputs don't belong into the log (6.6), so keep these records in a protected place (Chapter 11)
- **"Where do the rows go?"** To the model, and so to the company that runs the model. That is one more reason to leave names and addresses out of the view (Chapter 9)

> [!TIP]
> **This was the core of 6.2.** The next part explains the three extra locks in `read_rows`. You can go on to "How the example fits".

### The three extra locks

The account is the real protection. These lines help if somebody has given it too many rights:

| Line | What it stops |
|---|---|
| `prepare=True` | Several commands in one query |
| `reset all` | A query that changes the time limit for the next one |
| `read only` | A query that calls a function which stores something |

- **`prepare=True`.** A query can close my bracket itself and add `commit; drop table x;`. With the account of the owner, this deleted my test table. With `prepare=True`, the answer was `cannot insert multiple commands into a prepared statement`. (Careful: with the setting `prepare_threshold=None`, this lock is gone without a message)
- **`reset all`.** The time limit is only a setting, and a query may change it. I sent `select set_config('statement_timeout', '0', false)`. The *next* query on this connection then ran as long as it wanted. `reset all` puts the settings of the account back, and the five seconds were there again

**And the f-string?** In 6.1 I told you not to build SQL with input from a model. Here the whole query *is* the input. That is exactly why the account must be so weak.

**How the example fits.** The reader's card is the account. The folders that you may order are the views. The copies in the reading room are the copy of the database, and closing time is the time limit. The sheet with the abbreviations is the description of the columns.

**The limit.** All users of this server see the same view. That is fine for a small team that may see all orders anyway. If each person may see only their own region, you need a rule for each user. The database can do that (*row-level security*), but then it must know who is asking (Chapter 8). And for customers of the shop, I would never offer free SQL. They get narrow tools.

## 6.3 When does one slow tool block everybody?

> [!IMPORTANT]
> **🎤 "Your server is fast for one user and terrible for ten. Where do you look?"**
>
> First I call a tool that does nothing.
>
> - If that one is slow, too, something blocks the event loop. Usually it is an async function with something slow inside that has no `await`.
> - I make it a normal function or use an async library.
> - If only the database tools are slow, I look at the connection pool and the queries.
> - And then at the other systems: does each call have a timeout, and do our retries make it worse?

**The problem.** The stock system of the shop is slow today: two seconds for each answer. That should bother only the people who ask about stock. But suddenly *all* tools are slow, even `order_status`, which doesn't need the stock system at all.

**An everyday example.** Think of two small pharmacies with one pharmacist each. In both, a customer needs a cream that a machine must mix for ten minutes. Pharmacist A stands next to the machine and watches it. The queue grows. Pharmacist B, in the other pharmacy, switches the machine on, serves the next customers and comes back when it beeps. The machine takes the same time. But with B, nobody waits for nothing.

**Now the technical part.** There are two different problems, and this section takes one after the other:

1. **My own server blocks.** One slow tool holds up all the others
2. **Another system is slow or down.** My server must not wait for it forever

If a server is slow, this table shows where to look:

| What do you see? | Probable cause | What to do |
|---|---|---|
| Even a tool that does nothing is slow | An `async def` that waits without `await` | Normal `def`, or a library with `await` |
| Only the database tools are slow | Slow queries, or too few connections | Look at the queries first, then at the pool |
| Only one tool is slow | The system behind it | Time limit, few retries |

### Problem 1: my own server blocks

I wrote the same slow tool in three ways. Each one needs two seconds:

```python
@mcp.tool
def way_1() -> str:
    time.sleep(2)
    return "done"

@mcp.tool
async def way_2() -> str:
    time.sleep(2)
    return "done"

@mcp.tool
async def way_3() -> str:
    await asyncio.sleep(2)
    return "done"
```

`sleep` stands for the slow stock system. Then I sent three calls at once. A moment later I called a fourth, very quick tool, and measured how long it had to wait:

```output
         3 slow calls   quick tool
way 1    2 seconds      0.05 s
way 2    6 seconds      5.7 s
way 3    2 seconds      0.01 s
```

**Way 2 is the trap.** It looks modern, because it says `async`. But it is pharmacist A. Why? Because it waits without letting the others work in the meantime:

- **`async def`** means: this function runs in the *one* main thread of the server, together with all other async functions. They take turns. The part of Python that gives out the turns is called the **event loop**. A turn ends only at an `await`
- **`time.sleep` has no `await`.** So the function keeps its turn for two full seconds. Nobody else gets one. Three calls run one after the other
- **`await asyncio.sleep`** says: "I am waiting, go on with the others." That is pharmacist B
- **A normal `def`** is put into its own thread by FastMCP. There it may wait without disturbing the others

So here is my rule:

- **Write a normal `def` if you aren't sure.** Then a slow library can't block the others. Most tools in this chapter are like this. Only be careful with variables that several calls change at the same time
- **Write `async def` only if everything slow in it has an `await`,** that is, if your library is made for it. Or if you need an `await` anyway, for example for progress (6.4). `order_status` in [1.4](01-what-is-mcp.md) was like this: it used an async client with `await`

**But in [5.4](05-besides-tools.md), `cancel_order` was `async` without any `await`!** Right. There, the orders stood in a dictionary, so nothing was slow. With a real database behind it, write a normal `def`. I tried it: the question to the user works in the same way.

**The tool must be async, but your library isn't?** Put the slow call into a thread yourself: `await asyncio.to_thread(find_status, pool, order_id)`. Then the others can go on.

**Threads help with waiting, not with heavy calculation.** If your tool calculates for a long time in Python, the threads get in each other's way. Give such work to a separate process, for example the worker in 6.4.

**Is a normal `def` always enough?** It has a limit, too: normally, there are at most 40 threads for tools. In my test, 40 calls of one second took one second together. With 41 it took two seconds: the last one had to wait for a free thread. If hundreds of calls wait at the same time, use async tools with a fitting library.

### Threads, connections and copies belong together

Up to 40 threads, but only ten connections in the pool: what happens if 30 calls come at once, and each query takes three seconds? Some of them get an error. I tried it, with the `timeout=5` from 6.1:

```output
10 calls: answer after 3 seconds
10 calls: answer after 6 seconds
10 calls: Error calling tool 'slow'
          after about 5 seconds
```

The last ten waited five seconds for a connection and got none. The user sees only a general error.

- The true reason, `PoolTimeout`, is in the log. So catch it in the tool and say "The shop is busy. Try once more. If it fails again, tell the user to come back later" ([4.6](04-good-tools.md)).
- A larger pool isn't the first answer. First look why a query takes three seconds. Perhaps the database reads the whole table, because an *index* is missing: a sorted list, like at the end of a book, with which it finds a row quickly.
- And count all copies: copies × `max_size` must stay below the number of connections that the database allows.

> [!TIP]
> **A good place for a break.** Until here it was about your own server. Now come *other* systems that are slow or down.

### Problem 2: another system is slow

It needs three things: a time limit, a few polite retries, and a pause if the system is really down.

**First, the time limit.** What if the stock system doesn't answer at all? Then the call waits. And the next one. At some point all threads are busy with waiting. So **each call to another system needs a time limit**.

**Which limit must be smaller than which?** From outside to inside, they get smaller:

```mermaid
%%{init: {"themeVariables": {"fontSize": "17px"}, "flowchart": {"nodeSpacing": 18, "rankSpacing": 32, "padding": 8}}}%%
flowchart TD
    A["The client waits,<br/>for example 60 seconds"] --> B["Your tool is finished<br/>after about 9 seconds"]
    B --> C["Each single request<br/>gets 2 seconds"]
```

If the tool needs longer than the client waits, nobody hears the answer. And the tool needs the time of *all* its tries: three tries of two seconds and the pauses can take nine seconds.

FastMCP has such a limit for a whole tool, for example `@mcp.tool(timeout=30)`. But it has a weakness. I gave two tools a limit of one second and let them wait for three:

```output
async def with await:  error after 1.0 s
normal def:            error after 3.1 s
```

A thread can't be stopped from outside. FastMCP waits until the function is finished, and only then it sends the error.

- So for a normal `def`, put the limit where the waiting happens: into the database (`statement_timeout`, 6.2) and into the HTTP client. That works for both kinds of functions.
- The limit of an HTTP client counts from one piece of data to the next. A system that answers in very small pieces can take longer.

### Trying again, but politely

A short problem is often gone after a second. Then a second try helps. But a system that is overloaded doesn't need more calls. This is a common way. The numbers in it are my choice:

```python
import random, time
from urllib.parse import quote
import httpx2

stock = httpx2.Client(
    base_url="https://stock.example",
    timeout=2,
)
BUSY = {429, 502, 503, 504}

class StockDown(Exception):
    pass

def ask_stock(product):
    name = quote(product, safe="")
    for attempt in range(3):
        if attempt:
            pause = 0.5 * 2 ** attempt
            pause *= random.random()
            # fine in a normal def
            time.sleep(pause)
        try:
            r = stock.get(
                f"/stock/{name}")
        except httpx2.TransportError:
            continue
        if r.status_code not in BUSY:
            r.raise_for_status()
            return r.json()
        if "Retry-After" in r.headers:
            break
    raise StockDown()
```

This belongs to the mechanic from 6.1, so it knows nothing about MCP. The tool turns the error into a text for the model:

```python
@mcp.tool
def stock_level(product: str) -> dict:
    """Find how many are in stock."""
    try:
        return ask_stock(product)
    except StockDown:
        raise ToolError(
            "The stock system doesn't "
            "answer. Don't try again "
            "now. Tell the user to "
            "come back later.")
```

(`httpx2` is a library for web requests. FastMCP 4 brings it along. In older code you see `httpx`. One client stands at the top, and all calls share it.)

Read it like this:

- **`quote`** makes the input safe for a web address. The model fills in `product`, and with `/` or `?` in it, the request could go to another address. It is the same thought as `%s` for SQL
- **The pause grows:** up to one second, then up to two. This is called *backoff*
- **The pause is random** (*jitter*). Otherwise all servers that failed together come back together
- **Only for problems that can pass.** 429 means "too many requests", 502 to 504 mean that the system or something in front of it has trouble. No connection and no answer in time are `TransportError`. A 404 is an answer: the product doesn't exist, and asking again doesn't change that. `raise_for_status` turns it into an error at once. (In a real tool you catch the 404 and tell the model in plain words)
- **`Retry-After`** is a header with which the other system says how long to wait. This code doesn't wait, it stops and tells the model. If it is only a second or two, you can also wait
- **Only because we *read* here.** For paying or sending you need the key from [4.7](04-good-tools.md)

I built a small stock system that makes trouble on command. (To save time, the limit in this test was one second and not two.)

```output
one 503:       right answer, 2 tries
two 503:       right answer, 3 tries
three 503:     "doesn't answer", 3 tries
never answers: "doesn't answer", 4.3 s
429 with
 Retry-After:  "doesn't answer", 1 try
404:           error, 1 try
```

**Repeat in one place only.** Suppose the model tries three times, your tool tries three times, and the stock system asks a third system three times. That makes 27 requests from one question. That is why the text says "Don't try again now". (In [4.6](04-good-tools.md) the text was "Try once more". That is fine for a tool that doesn't repeat by itself.)

**Must I write this myself?** No. For Python there is the library `tenacity`, for example. It can repeat a function with growing, random pauses. But you must set that: without settings, it repeats forever and without a pause. I show it by hand, so that you see what such a library must do, and what you have to set.

### Stop asking for a while

If the stock system is down for an hour, each call still wastes several seconds. So count the failures. After three failed calls in a row, raise `StockDown` at once, without asking. After 30 seconds, let one call try.

This is called a **circuit breaker**, like the fuse in your house. The names come from electricity: in a *closed* circuit the current flows, in an *open* one it doesn't.

```mermaid
%%{init: {"themeVariables": {"fontSize": "17px"}, "flowchart": {"nodeSpacing": 18, "rankSpacing": 32, "padding": 8}}}%%
flowchart TD
    C["Closed:<br/>all calls go through"] -->|3 failed calls in a row| O["Open:<br/>no call goes through"]
    O -->|after 30 seconds| H["Half-open:<br/>one may try"]
    H -->|works| C
    H -->|fails| O
```

With a stock system that never answered, I made five calls (again with a limit of one second for each try):

```output
without:  23 seconds, 15 requests
with:     14 seconds,  9 requests
```

Three calls ran into the problem, and two were refused at once. The more calls come, the bigger the difference. The count is only in the memory of one server process. If you have several copies, each one counts alone. Often that is good enough.

**How the example fits.** The machine is the slow system. Pharmacist A is `time.sleep` in an `async def`. Pharmacist B is `await`. And several threads are like several pharmacists behind one counter: there, even type A does less harm.

**The limit.** None of this makes the stock system faster. If an answer *always* takes long, you need the next section.

## 6.4 What if a tool needs ten minutes?

> [!IMPORTANT]
> **🎤 "A tool starts a report that runs for ten minutes. How do you build it?"**
>
> Not as one long call.
>
> - Many clients give up before that, and if the connection breaks, the result is lost.
> - I split it. One tool writes the job into a table and returns a job ID at once. If somebody starts the same job twice, they get the same ID.
> - A separate worker does the job.
> - A second tool tells the status and the result, but only to the user who started the job.
> - With the Tasks extension, the app asks for the status by itself, and not the model. But not all clients support it, so I build the two normal tools first.

**The problem.** The yearly report takes ten minutes. The user asks for it, and the tool starts to calculate. After some time, the app says "timed out". The user asks again. Now two reports are running, and nobody will ever see the first one.

**An everyday example.** You bring your car to the garage. You don't stand next to it for a day. You get a slip with a number, and you go home. In the afternoon you call: "Number 512, is it ready?" The mechanic works, no matter whether you call. And if your phone is broken, the car still gets repaired.

**Now the technical part.** First, how long do clients wait? That differs, and most have a setting for it. Claude Code, for example, gives up if a server on the network sends neither an answer nor progress for **five minutes** (31 December 2026). The specification names no number. It says only that clients should set a time limit.

So there are three ways:

| Way | Who asks for the status? | After a restart of the server? |
|---|---|---|
| **Progress:** one call that stays open | Nobody, the server reports | Lost |
| **Two tools** and a job ID | The model | Still there |
| **Tasks:** an extension (5.6) | The app | Only with an extra data store |

- **Up to about 30 seconds:** progress
- **Longer:** two tools. They work with every app that supports tools
- **Longer, and you know that your app supports it:** Tasks

(The 30 seconds are my advice, not a rule.) I build the two tools first, because they work everywhere.

### Up to 30 seconds: show progress

One call is fine here. But show that something is happening:

```python
@mcp.tool
async def make_report(
    ctx: Context
) -> str:
    """Make the sales report."""
    for month in range(1, 13):
        await add_month(month)
        await ctx.report_progress(
            month, 12,
            f"Month {month} of 12")
    return "The report is ready."
```

(`add_month` stands for the slow work. It must have an `await`, you know why from 6.3.) The app can show "Month 3 of 12". The messages come only if the client asked for them. With the `progressToken` from [3.1](03-one-tool-call.md) it says which request they belong to.

**Does progress stop the clock?** In Claude Code it does. But the specification only *allows* this. In my test with the Python client, a call was stopped at its limit although progress had arrived.

### What happens when the client gives up?

The work doesn't always stop. That depends on how your tool is written. Over HTTP, the client closes the answer stream. With stdio, it sends a `notifications/cancelled`. The server should then stop working. Over HTTP, a lost connection counts as cancelled, too, so nobody has to press a button for that. I looked at what really happens:

```output
async tool: step 1, step 2, stopped
normal def: step 1, step 2, step 3,
            step 4 (nobody listens)
```

- An `async` tool is stopped at its next `await`.
- A normal `def` runs to the end, and the result goes nowhere. That is a waste for a report. For a payment it is a danger: the app says "cancelled", but the money is gone.
- So: **cancelled doesn't mean that nothing happened.** Look at the real state, for example with a tool that reads the order, before you do it again.
- And use the key from [4.7](04-good-tools.md).

### Ten minutes: give out a job ID

Split the work. The tool gives out a **job ID**. (Other chapters also say "job number". It is the same thing.) This is the whole way, from the question to the report:

```mermaid
%%{init: {"themeVariables": {"fontSize": "17px"}, "flowchart": {"nodeSpacing": 18, "rankSpacing": 32, "padding": 8}}}%%
flowchart TD
    A["1. App calls<br/>start_report"] --> B["2. Server writes a row<br/>and returns a job ID"]
    B --> C["3. Worker finds the row<br/>and works 10 minutes"]
    C --> D["4. Worker writes<br/>the result into the row"]
    D --> E["5. App calls report_status,<br/>server reads the row"]
```

*All steps use the same table of jobs. The server and the worker never talk to each other.*

**First, the table:**

```sql
create table jobs(
  id text primary key,
  owner text not null,
  year int not null,
  state text not null
    default 'waiting',
  tries int not null default 0,
  result text,
  changed timestamptz not null
    default now());

create unique index one_job
  on jobs (owner, year)
  where state in
    ('waiting', 'running');
```

The second command is a rule: for each user and year there can be only one unfinished job. `jobs.py` is another file of ours without MCP, like `orders.py`. This function uses the rule:

```python
import secrets

def start(pool, user, year):
    new = secrets.token_urlsafe(12)
    with pool.connection() as db:
        row = db.execute(
            "insert into jobs "
            "(id, owner, year) "
            "values (%s, %s, %s) "
            "on conflict (owner, year) "
            "where state in "
            "('waiting', 'running') "
            "do update set "
            "year = excluded.year "
            "returning id",
            (new, user, year)).fetchone()
    return row[0]
```

`on conflict … do update` means: if there is already such a job, take that row. `excluded` is the row that we wanted to add. `returning id` gives back its ID. (The update changes nothing, the year is the same. But without an update, PostgreSQL wouldn't return the old row.)

- So if the model starts the same report twice, it gets the same ID. I sent 20 starts at the same moment: one ID, one row.
- Do it in **one** command. With two (add the row, then look for it), the job can be finished exactly in between, and the tool finds nothing.
- The rule doesn't limit *other* years. So also check the year, and set a limit for each user. Otherwise a model in a circle can start 200 reports.

**Then the two tools.** The first one only writes a row:

```python
@mcp.tool
def start_report(
    year: int, ctx: Context
) -> dict:
    """Start the sales report for one
    year. It takes about 10 minutes.
    Get the result with report_status.
    """
    pool = ctx.lifespan_context["pool"]
    job = jobs.start(
        pool, user_id(), year)
    return {
        "job": job,
        "next": "Tell the user that it "
            "takes about 10 minutes. "
            "Don't ask for the status "
            "in this answer.",
    }

@mcp.tool
def report_status(
    job: str, ctx: Context
) -> dict:
    """Look if a report is ready."""
    pool = ctx.lifespan_context["pool"]
    found = jobs.look(
        pool, job, user_id())
    if found is None:
        raise ToolError(
            "There is no such job. "
            "Start one with "
            "start_report.")
    return found
```

(`user_id()` is the user from the login. 6.5 shows the function. It is there so that Ben can't read Anna's report.)

```output
{ "job": "RAQ1FZ2mPIbDywLb",
  "next": "Tell the user that …" }
{ "state": "waiting", "result": null }
{ "state": "done",
  "result": "Sales in 2026: …" }
```

(The ID is random, so yours looks different.)

- **Why the text in `next`?** A model has no clock ([4.6](04-good-tools.md)). Without this sentence, it might ask for the status ten times in one minute
- **What if the job failed?** Then `state` is `failed`, and `jobs.look`, which reads the row, also returns a text: "The report failed. Tell the user, and don't start it again by yourself." The model needs a next step here, too
- **What if the user wants the finished report again tomorrow?** The rule covers only *unfinished* jobs, so `start_report` would begin a new one. That is right if the numbers can have changed. If not, look first for a finished job and return its ID
- **Who deletes old jobs?** You, for example with a small program that runs every night and deletes everything older than 30 days

These are the states of a job:

```mermaid
%%{init: {"themeVariables": {"fontSize": "17px"}, "flowchart": {"nodeSpacing": 18, "rankSpacing": 32, "padding": 8}}}%%
flowchart TD
    A["waiting"] -->|worker takes it| B["running"]
    B --> C["done, failed<br/>or stopped"]
```

**Now somebody must do the work.** A **worker** is a second small program, for example `worker.py`. It has nothing to do with MCP. It isn't started by the app. It runs all the time on a server, and something must start it again if it stops, for example Docker, a program that runs other programs in closed packages (Chapter 7). It looks for a waiting job, does it, and looks again:

```python
while True:
    job = jobs.take(pool)
    if job is None:
        time.sleep(2)
        continue
    try:
        text = build_report(job["year"])
        jobs.finish(pool, job, "done",
                    text)
    except Exception:
        log.exception("report")
        jobs.finish(pool, job, "failed",
                    None)
```

> [!TIP]
> **This was the core of 6.4:** a table, two tools and a worker. Next comes how a worker survives crashes. You can go on to "And Tasks?" and read it when you build one.

### When a worker crashes

The clever part is in `jobs.take`. Two workers must never take the same job. It runs two commands. The first one gives up on jobs that have crashed three times:

```sql
update jobs set state = 'failed'
where state = 'running'
  and tries >= 3
  and changed < now()
    - interval '1 hour'
```

The second one takes the next job:

```sql
update jobs
set state = 'running',
    tries = tries + 1,
    changed = now()
where id = (
  select id from jobs
  where state = 'waiting'
    or (state = 'running'
      and changed < now()
        - interval '1 hour')
  order by changed
  limit 1
  for update skip locked)
returning id, year, tries
```

- **`for update skip locked`** means: lock the row that you found, and skip rows that somebody else has just locked. I started three workers with six jobs. Each job was taken exactly once
- **The part with `1 hour`** is for a crash. I killed a worker in the middle of a job. The row still said `running`. A new worker didn't touch it. An hour later (I changed the time in the table), it took the job and finished it. Choose a time that is clearly longer than the longest job. During this hour, the user only sees "running"

**Three things can still go wrong:**

- **A job crashes every worker.** Then it would come back every hour, forever. That is what `tries` and the first command are for. (An ordinary error in Python doesn't need three tries: the worker writes `failed` at once)
- **A slow worker isn't dead.** After an hour, a second worker takes its job. So `jobs.finish` writes only if the row still has the same count of `tries` that this worker got. In my test, a late worker could no longer overwrite the result
- **The user wants to stop.** Then you need a third tool, `stop_report`, that sets the row to `stopped`. The worker looks at the row between its steps

**A job can run twice.** That is fine for a report. It isn't fine for a job that pays or sends something. Such a job needs the key from [4.7](04-good-tools.md), too.

**Why a table and not a queue?** A queue, for example Celery or Amazon SQS, is a system that only hands out jobs. With a table you need nothing new, and you can look into it with SQL. With very many jobs, or if your company already has a queue, take the queue. The two tools for the model stay the same.

**Why not simply do the work in the background of the server?** Because it then dies with the server. With stdio, the app stops the server when the user closes the app. Online, each new version restarts it. The table remembers the job.

### And Tasks?

They are a good way if your app supports them. You know the extension from [5.6](05-besides-tools.md). It does the same thing in the protocol: the server returns an ID, and the *app* asks for the status, not the model. In FastMCP it looks like this:

```python
from fastmcp_tasks import TasksExtension

mcp.add_extension(TasksExtension())

@mcp.tool(task=True)
async def yearly_report(
    year: int
) -> str:
    """Make the sales report."""
    return await build_async(year)
```

It is less code and nicer for the user. (You need `pip install "fastmcp[tasks]"`, and the function must be `async`. `build_async` stands for a version of the work with `await`.) Three things to know, all from the documentation of FastMCP:

- **By default, the jobs are only in memory,** and a restart of the server loses them. For real use you need Redis, a fast data store that runs next to your server. FastMCP also stores the login token of the user there, by default as readable text. So set `FASTMCP_TASKS_ENCRYPTION_KEY`
- **Results are kept for only 15 minutes by default.** You can raise that
- **A client without the extension gets the normal long call,** ten minutes long. So did LangChain's `MCPAdapter` in my test: it simply waited for the result. With `TaskConfig(mode="required")` such a client gets an error instead

**How the example fits.** The slip is the job ID. The garage's order book is the table, the mechanic is the worker. Your phone call is `report_status`. That the car gets repaired even if you don't call: the worker doesn't need the client.

**The limit.** Nobody tells the user when it is done. They have to ask. Tasks are better there if the app supports them. You can also send an email at the end.

## 6.5 How does a server remember something?

> [!IMPORTANT]
> **🎤 "The new MCP has no sessions. How do you build a shopping cart?"**
>
> The server creates the cart, stores it in a database and returns an ID.
>
> - The model passes this ID in each further call, like any other input. So any copy of the server can answer.
> - The ID is only a name, not a key: at each call I check that the cart belongs to the logged-in user.
> - The ID is random, and the cart has an end date.
> - The tool sets an amount and doesn't add one. So it does no harm if a call comes twice.

**The problem.** The user says: "Put the lamp into my cart." Then: "And the chair, too." These are two calls. In [3.3](03-one-tool-call.md) you saw that each request stands alone. How does the second call find the cart with the lamp? **Through an ID of the cart that comes along in each call.**

**An everyday example.** Think of your bank account number. It is on every invoice that you write, and it isn't a secret. If you go to any branch of your bank and give the number, they find your account. But they don't give money to everybody who knows the number. They want to see your ID card first. **The number says which account. The ID card says whether you may.**

**Now the technical part.** The first idea is a variable in the server:

```python
CARTS = {}
```

With one server process it works. I started two copies of the server, as you would do online. The first call went to copy A, the second one to copy B:

```output
copy A: added lamp
copy B: No cart c1.
```

Each process has its own memory. Also, after a restart everything is gone. So the cart belongs into the database, and the model gets its ID. The specification calls such an ID a **handle** and uses exactly this example.

This is how the two calls find the same cart:

```mermaid
%%{init: {"sequence": {"diagramMarginX": 4, "actorMargin": 30, "width": 95, "messageFontSize": 17, "actorFontSize": 17, "noteFontSize": 16, "mirrorActors": false}}}%%
sequenceDiagram
    participant A as Copy A
    participant P as App
    participant B as Copy B
    P->>A: create_cart
    A-->>P: id c1
    Note over P: model reads c1<br/>and uses it
    P->>A: c1, 1 lamp
    Note over A: saves in the<br/>database
    P->>B: c1, 1 chair
    Note over B: finds the lamp<br/>in the database
    B-->>P: lamp, chair
```

The model puts the ID into each call, and the database keeps the cart. So the copies need to remember nothing.

**First, the two tables.** One row for each cart, and one for each product in it:

```sql
create table carts(
  id text primary key,
  owner text not null,
  changed timestamptz not null
    default now());

create table cart_items(
  cart_id text references carts
    on delete cascade,
  product text,
  amount int not null,
  primary key (cart_id, product));
```

The last line says: each product can be in a cart only once. And if a cart is deleted, its products go with it (`on delete cascade`).

**Then the tools:**

```python
@mcp.tool
def create_cart(ctx: Context) -> str:
    """Make an empty cart and return
    its id. Use this id for all other
    cart tools. A cart ends 24 hours
    after its last change."""
    pool = ctx.lifespan_context["pool"]
    cart_id = secrets.token_urlsafe(12)
    carts.new(pool, cart_id, user_id())
    return cart_id

@mcp.tool
def set_amount(
    cart_id: str, product: str,
    amount: Annotated[
        int, Field(ge=0, le=99)],
    ctx: Context,
) -> dict:
    """Set how many of one product are
    in a cart. 0 takes it out.
    Returns the whole cart."""
    pool = ctx.lifespan_context["pool"]
    cart = carts.put(
        pool, cart_id, user_id(),
        product, amount)
    if cart is None:
        raise ToolError(
            "This cart doesn't exist "
            "or has ended. Make a new "
            "one with create_cart.")
    return cart
```

(`secrets` is a module of Python for random values that nobody can guess. You know `Annotated` and `Field` from [4.1](04-good-tools.md).)

**Why `set_amount` and not "add one"?** In [3.3](03-one-tool-call.md), the tool was still called `add_to_cart`. Here I set an amount, because a call can come twice ([4.7](04-good-tools.md)).

If an answer gets lost and the model calls again, "add one lamp" makes two lamps. "There is one lamp" stays one lamp, however often it comes. And if the user says "one more"? The model knows the amount from the last answer, because each answer brings the whole cart. It then sets 2.

I tested it again with two copies of the server, and with two users, Anna and Ben:

```output
Anna, copy A, lamp:
  {"lamp": 1}
Anna, copy B, chair:
  {"lamp": 1, "chair": 1}
Anna, the same call again:
  {"lamp": 1, "chair": 1}
Ben, with the id of Anna's cart:
  This cart doesn't exist or has
  ended. …
```

### The check that people forget

Where was Ben stopped? In `carts.py`, our own code without MCP. This is the whole function:

```python
def put(pool, cart_id, user,
        product, amount):
    with pool.connection() as db:
        cart = db.execute(
            "update carts "
            "set changed = now() "
            "where id = %s "
            "and owner = %s "
            "and changed > now() "
            "- interval '24 hours' "
            "returning id",
            (cart_id, user),
        ).fetchone()
        if cart is None:
            return None
        db.execute(
            "insert into cart_items "
            "values (%s, %s, %s) "
            "on conflict "
            "(cart_id, product) "
            "do update set amount = "
            "excluded.amount",
            (cart_id, product, amount))
        rows = db.execute(
            "select product, amount "
            "from cart_items "
            "where cart_id = %s "
            "and amount > 0",
            (cart_id,)).fetchall()
    return dict(rows)
```

- **The first command does the check.** It finds the cart only if the ID fits **and** the owner fits **and** it isn't too old. If no row comes back, the function stops, and the tool says that there is no such cart
- **The second command** writes the product with its amount. If it is already there, it gets the new amount. `excluded` is again the row that we wanted to add

**`order_status` from 6.1 needs the same check** as soon as customers use it. Otherwise Ben can't open Anna's cart, but he can read her orders. So each order gets an owner, too, and three lines of `find_status` change:

```python
def find_status(pool, order_id, user):
    ...
            "where id = %s "
            "and owner = %s",
            (order_id, user),
```

The tool calls it with `find_status(pool, order_id, user_id())`. For Ben, Anna's order now looks as if it didn't exist.

Why is the random ID alone not enough? Because it doesn't stay secret. It is in the conversation, in the log of the app, perhaps in a screenshot that somebody sends to a colleague. The specification says it in one sentence: for a server with a login, a handle is a name, and the server should check the rights at each call.

`user_id()` returns the user from the login. Here is what I used. Chapter 8 explains where the token comes from:

```python
from fastmcp.server import (
    dependencies as deps)

def user_id():
    token = deps.get_access_token()
    return token.claims["sub"]
```

A **token** is the proof of the login that the client sends with each request. The **claims** are what stands in it, and `sub` is the ID of the user. **Never make the user an input of the tool.** Then the model fills it in, and Ben only has to write "I am Anna" ([4.3](04-good-tools.md)).

**And without a login?** With stdio there usually isn't one. Then `get_access_token()` returns nothing, and this `user_id()` fails with an error. There are two cases:

- **A local server that one person uses:** let `user_id()` return a fixed name from the config
- **An open server for everybody:** then everybody who has the ID has the cart. The specification advises for this case: the ID should be practically impossible to guess, and it should end after some time. For a cart with a lamp, that may be all right. For personal data it isn't

### Two small things that help

- **Say in the description how long it lives.** "A cart ends 24 hours after its last change." The specification recommends this, so that the model knows it before it makes a cart
- **Return the whole cart each time.** Then the model doesn't have to remember it, and the user sees at once if something is wrong

**Who deletes old carts?** The code only ignores them. So let a small program delete them every night, like the old jobs in 6.4.

**Does FastMCP have something ready-made?** Yes, `UserSession` and `SessionId`. In spite of the name, they aren't the old session of MCP. They are a small store in the server, by default in the memory of one process. In my test, copy B didn't know what copy A had stored. So carts and jobs belong into your own tables.

**Don't mix up the IDs.** You know all of them now:

| What? | Who carries it? | What for? |
|---|---|---|
| Cart ID, job ID (also: *handle*) | The model, as an input | To find the cart or the job again |
| Key against doubles ([4.7](04-good-tools.md)) | The server's own code, or the model if the server gave it out | To notice that a call is a repeat |
| The state of a question, requestState ([5.4](05-besides-tools.md)) | The app | From a question of a tool to the second call |
| Task ID ([5.6](05-besides-tools.md)) | The app | To ask whether the task is done |

**How the example fits.** The account number is the ID of the cart. Any branch means: any copy of the server. The ID card is the login.

**The limit.** The model must carry the ID through the whole conversation. In a very long one, or in a new chat, it gets lost. So a tool such as `my_carts` helps. It lists the carts of the logged-in user.

## 6.6 Where do I put a rule that applies to every tool?

> [!IMPORTANT]
> **🎤 "You have 20 tools and want to log every call. How?"**
>
> With middleware. That is code that runs around each call: before the tool and after it.
>
> - I write it once, and it applies to all tools, also to those that somebody adds next month.
> - It must be in the server and not only in my LangChain agent, because other apps use the server, too.
> - I use it for logs, time measurement and limits. It isn't a part of MCP itself, but FastMCP has it.
> - I log the user, the tool, the time and whether it worked. I don't log the inputs, because they can be personal.

**The problem.** You want to know which tools are used and how long they take. So you write a log line into each of the 20 tools. A colleague adds number 21 and forgets it. And of all tools, that is the one that makes trouble.

**An everyday example.** A large museum has many rooms. At the entrance there is *one* turnstile. It counts every visitor, and it lets in only 30 people per minute. Nobody has to stand at the door of each room and count.

**Now the technical part.** The turnstile is called **middleware**. This one writes a line for each call:

```python
from fastmcp.server.middleware import (
    Middleware)

class OneLine(Middleware):
    async def on_call_tool(
        self, context, call_next
    ):
        name = context.message.name
        start = time.perf_counter()
        how = "error"
        try:
            result = await call_next(
                context)
            if not getattr(result,
                    "is_error", False):
                how = "ok"
            return result
        finally:
            end = time.perf_counter()
            log.info("%r %s %.0f ms",
                name, how,
                (end - start) * 1000)

mcp.add_middleware(OneLine())
```

- **`on_call_tool`** is called for each `tools/call` that has the right form. A broken message is refused earlier, and you don't see it here. There are such functions for other messages, too, for example `on_list_tools`
- **`call_next(context)`** goes on to the tool. Everything above it happens before, everything below it after. If you don't call it, the tool doesn't run at all
- **`finally`** makes sure that the line is written even if something fails. If a tool raises an error, `call_next` raises it, too, and `how` stays `error`
- **`is_error`:** some failures come back as a normal result with this mark, for example from another server behind yours. So the code looks at the mark as well
- **`%r`** puts the name in quotes and shows a line break as `\n`. The name comes from outside, so somebody could otherwise write a false line into your log

I called it with good and bad inputs. This is the log:

```output
'order_status' ok 16 ms
'order_status' error 13 ms
'order_status' error 1 ms
'nothing' error 0 ms
```

The second line is an order that doesn't exist. The third is a wrong name for the input: the tool didn't even run. The fourth is a tool that doesn't exist. So you also see the mistakes of the model, and that is useful: if an error after 1 ms comes often, your description is probably not clear enough ([4.3](04-good-tools.md)). With a login, add the user from 6.5 to the line.

One thing to know: a tool that asks the user a question (5.4) brings *two* lines, because the client calls it twice.

**Middleware, gateway, LangChain: is that the same?** You meet the same idea in three places:

| Where? | What does it see? | Good for |
|---|---|---|
| Middleware in your server | All calls to *this* server | Log and limits of your own tools |
| Gateway in front of several servers ([3.4](03-one-tool-call.md)) | The calls to *all* servers behind it | Rules for a whole company (Chapter 11) |
| Middleware in your LangChain agent ([10.2](10-own-agent.md)) | What *your* agent does, also the calls to the model | Limits and approvals in your agent |

Your server can't rely on the last one: another app uses your server without your agent.

**What doesn't belong into the log?** The inputs and results, at least not without thinking. There are names, addresses and sometimes more in it. Chapter 11 comes back to that. And the log goes to stderr or a file, never to stdout ([2.4](02-first-server.md)).

### A limit for calls

An agent that runs in a circle can call a tool hundreds of times. FastMCP has a ready-made `RateLimitingMiddleware`, but it also counts requests such as `tools/list`. This small one counts only tool calls, and its error tells the model what to do:

```python
class Limit(Middleware):
    def __init__(self, per_minute):
        self.most = per_minute
        self.times = deque()

    async def on_call_tool(
        self, context, call_next
    ):
        now = time.monotonic()
        old = now - 60
        while (self.times and
               self.times[0] < old):
            self.times.popleft()
        if len(self.times) >= self.most:
            raise ToolError(
                "Too many calls. Don't "
                "try again now. Tell "
                "the user to wait a "
                "minute.")
        self.times.append(now)
        return await call_next(context)
```

(`deque` is from `collections`. It is a list that is fast at both ends.) The code remembers the times of the last calls, throws away everything older than a minute and counts the rest. With a limit of three:

```output
ok
ok
ok
Too many calls. Don't try again now. …
```

This one counts all users together. With a login you would count each user separately, otherwise one person uses up the limit for everybody. A tool that asks the user a question counts twice. And again each copy of the server counts alone.

### The order matters

```python
mcp.add_middleware(OneLine())
mcp.add_middleware(Limit(30))
```

What you add first is on the outside. So a call goes through the log, then the limit, then the tool, and the answer goes the same way back. Here the log also sees the calls that the limit refuses. I tried it the other way round, too: then the refused calls didn't appear in the log at all.

I want to see the refused calls in the log, too, otherwise I wonder why the users complain. (FastMCP's page advises the other order, because it wants to log only what really ran.)

**How the example fits.** The turnstile is the middleware, and the rooms are the tools. Counting is the log. "Only 30 people per minute" is the limit.

**The limit.** Rules that belong to *one* tool belong into that tool or into your own code: "a refund needs an order that was paid". A person who reads the tool should see its rules. My advice: middleware only for things that have nothing to do with what the tool does.

## 6.7 How do I test it?

> [!IMPORTANT]
> **🎤 "What tests do you write for an MCP server?"**
>
> On four levels.
>
> - Normal tests for my own functions.
> - The tools, with a client in the same Python process.
> - One test that starts the real program.
> - And before a release, a manual check in the real app.
> - Whether the model understands my tools is another test, with real questions.
> - The first three run by themselves after each change.
> - The most important tests are those that must be refused, such as another user's order. And in a copy, I switch each protection off once, to see its test fail.

**The problem.** In [2.2](02-first-server.md) you clicked through the tools in the Inspector. That was good for the start. But after each change you would have to click through everything again. Nobody does that. So a small change in the SQL opens Anna's cart for Ben, and nobody notices.

**An everyday example.** There is a smoke detector on your ceiling. It has been silent for two years. Is that a good sign? Maybe there was no smoke. Maybe the battery is empty. You only know it if you press the test button and it beeps. **A protection that you have never seen working is only a hope.**

**Now the technical part.** There are four levels. Each one finds something that the others miss:

| Level | What does it find? | What does it miss? |
|---|---|---|
| 1. Your own functions | Mistakes in the SQL and the rules | Everything about MCP |
| 2. The tools, in Python | Wrong inputs, missing checks, bad error texts | Whether the program starts |
| 3. The real program | A broken start | How an app shows it |
| 4. The real app, by hand | What the user sees | Runs only when you do it |

We test the shop server with three tools: `order_status` with the owner check, `create_cart` and `set_amount` from 6.5. All of them are in `server.py`.

The usual tool for tests in Python is `pytest`. You write functions whose name starts with `test_`, and in them `assert` says what must be true. For async tests you also need `pytest-asyncio`:

```bash
pip install pytest pytest-asyncio
```

And a small file `pytest.ini`, so that async tests run without further words:

```ini
[pytest]
asyncio_mode = auto
```

### Level 1: your own functions

`find_status` from 6.5 has nothing to do with MCP, so this is a normal test:

```python
import os
from psycopg_pool import ConnectionPool
from orders import find_status

def test_find_status():
    url = os.environ["SHOP_DB"]
    with ConnectionPool(url) as pool:
        assert find_status(
            pool, "A17", "anna"
        ) == "paid"
        assert find_status(
            pool, "Z99", "anna"
        ) is None
```

The database comes from `SHOP_DB`. For the tests, set it to a **test database**, never to the real one. You make it like this:

1. Create a second, empty database
2. Run the same `create table` commands there as for the real one
3. Add a few invented orders, for example A17, which belongs to Anna and is paid

### Level 2: the tools, in Python

```python
import pytest
from fastmcp import Client
from server import mcp

@pytest.fixture
async def shop(monkeypatch):
    monkeypatch.setattr(
        "server.user_id",
        lambda: "anna")
    async with Client(mcp) as client:
        yield client

async def ask(client, tool, **inputs):
    return await client.call_tool(
        tool, inputs,
        raise_on_error=False)
```

- **`Client(mcp)`** gets the server object itself, not an address. Client and server then talk in the same process, without a network. But they exchange real MCP messages, so the inputs are checked as usual. The lifespan runs, too, once for each test
- **A fixture** prepares something for each test. Here it is a connected client. A test gets it by writing `shop` into its brackets
- **`monkeypatch`** replaces a function for the time of one test. `lambda: "anna"` is a tiny function that always returns `"anna"`. So here everybody is Anna, so we don't need a real login. (The login itself needs its own test, over HTTP, see Chapter 8)
- **`raise_on_error=False`:** without it, an error of the tool stops the test. We want to look at the error

First, the list of tools:

```python
async def test_tools(shop):
    tools = await shop.list_tools()
    names = {t.name for t in tools}
    assert names == {
        "order_status",
        "create_cart",
        "set_amount",
    }

```

`test_tools` looks boring, but it is worth a lot: if somebody adds a tool without thinking about it, or renames one, this test turns red.

### Tests that must be refused

```python
async def test_unknown_order(shop):
    r = await ask(shop, "order_status",
                  order_id="Z99")
    assert r.is_error
    text = r.content[0].text
    assert "Ask the user" in text

async def test_other_user(
    shop, monkeypatch
):
    r = await ask(shop, "order_status",
                  order_id="A17")
    assert r.data == "paid"
    monkeypatch.setattr(
        "server.user_id", lambda: "ben")
    r = await ask(shop, "order_status",
                  order_id="A17")
    assert r.is_error
    text = r.content[0].text
    assert "No order A17" in text
```

The last test asks for the order as Anna, and it works. Then it turns into Ben and asks for the same order. Write the same test for the cart. I ran these three tests, and all were green:

```output
3 passed in 1.98s
```

(I left out a warning about a setting.) But does `test_other_user` really watch? I pressed the test button. In a copy of the code, I deleted the line `and owner = %s` in `find_status` and the value `user` that belongs to it. Then I started them again:

```output
FAILED test_server.py::test_other_user
1 failed, 2 passed in 1.74s
```

(Shortened.) It beeps.

**A test like this can be green for the wrong reason.** That happened to me twice, with the test for the cart:

- **My first version had only `assert r.is_error`.** Then the SQL was broken, and the tool failed for everybody. The test stayed green: Ben was refused, but only by a crash. That is why a test should check the *text* of the error, too
- **My second version never tried it as Anna.** With a cart that refuses everybody, it stayed green, too. That is why Anna must succeed first

So the rule is: **show first that the right person may do it, and then that the wrong person may not.**

**Do this once with each test for a protection:** switch the protection off and see whether the test turns red.

What should be refused in your server? A short list:

- An order that doesn't exist, an empty text, a number that is much too large
- A thing that belongs to another user
- For `run_sql`: the forbidden queries from 6.2, **with the real account**. The protection is in the database, so test it there
- A user without a login or with too few rights (Chapter 8)
- The same action twice (4.7), and "no" as the answer to a question (5.4)
- The other system doesn't answer (6.3)

### How do I test a tool that asks the user?

Our three tools don't ask anything. But for the server from [5.4](05-besides-tools.md), with its `cancel_order`, the test must play the user. You give the client a function that answers:

```python
async def says_no(message, kind,
                  params, context):
    assert "120 euros" in message
    return {"sure": False}

async def test_user_says_no():
    async with Client(
        mcp, elicitation_handler=says_no
    ) as shop:
        r = await shop.call_tool(
            "cancel_order",
            {"order_id": "A17"})
    assert "Not cancelled" in r.data
```

Write one test for yes, one for no, and one without such a function: then the client can't ask, and nothing may be cancelled. In my test, all three did what they should.

### Level 3: the real program

In the tests above, nobody started `server.py` as a program. So they don't notice if the start itself is broken, for example if `mcp.run()` is missing. One test is enough for that:

```python
import os
from fastmcp import Client
from fastmcp.client.transports import (
    PythonStdioTransport)

async def test_real_process():
    server = PythonStdioTransport(
        "server.py",
        env={"SHOP_DB":
             os.environ["SHOP_DB"]})
    async with Client(server) as client:
        tools = await client.list_tools()
    assert len(tools) == 3
```

It starts the server like an app does, with stdio, and asks for the tools. For a server on the network, you give the client a web address (Chapter 7). This test doesn't find every `print` in the wrong place, because the FastMCP client is patient ([2.4](02-first-server.md)). The Inspector is stricter.

### Let it run by itself

**CI** (continuous integration) means: a computer runs all tests after each change, before the change goes to the users. The commands are the same as on your computer. This computer needs a test database, too. Many CI systems can start an empty one for each run. Then your CI must first create the tables and add the test orders, as above.

The Inspector from Chapter 2 fits here as well, in its terminal mode (written for macOS and Linux):

```bash
I=@modelcontextprotocol/inspector
npx $I@2.21.0 \
  --cli -e SHOP_DB=$SHOP_DB \
  python server.py \
  --method tools/list
```

It wasn't written by the same people as your framework, so it sees your server as a foreign client does. If it ends with the **exit code** 0, all is well. With any other number, the CI stops.

### Level 4: the real app

Before each release, try it once by hand in the app that your users have, with their questions. No test in Python shows you how the app displays a question or an error.

**How the example fits.** The smoke detector is the test. Smoke is a missing protection. To press the test button means: you take the protection away once, in a copy, and see whether the test turns red.

**The limit.** All of this tests your *server*. It doesn't test whether a model understands your descriptions. An interviewer may ask exactly this next. For that, you need a set of real questions and a way to count the right answers ([4.1](04-good-tools.md) and Chapter 11).

## What to remember

- **Two layers:** your code knows nothing about MCP, the tool is thin
- **Open once, share:** connections in the lifespan, with a pool. Passwords in environment variables
- **SQL from a model:** the protection is the *account*. It can't change your tables, and it reads only chosen views. A "read-only mode" alone can be ended by the query itself
- **Describe the data.** Correct SQL can still give a wrong number
- **`async def` only if everything slow in it has `await`.** Otherwise a normal `def`
- **Threads, connections, copies:** count them together. The pool counts for one process
- **A time limit for each call to another system.** Few retries, with growing and random pauses, in one place only
- **Long jobs:** return a job ID, let a worker do the work, ask for the status
- **Cancelled doesn't mean that nothing happened**
- **State:** in the database, with an ID. The ID is a name. Check the owner at each call. Set a value and don't add to it, because a call can come twice
- **Middleware** for rules that apply to all tools. What you add first is on the outside
- **Test what must be refused:** first the right person succeeds, then the wrong one is refused with the right text. And see each such test fail once

## Check yourself

<details class="qa"><summary>Why should the tool function be thin?</summary>

- Your own code can then be used elsewhere, for example by the website
- You can test it without MCP
- The tool only translates: take the input, call your code, write a text that a model understands

</details>

<details class="qa"><summary>What do a lifespan and a pool do?</summary>

- The lifespan runs once at the start and once at the end of the server
- The pool keeps connections open and lends them out, because opening one is slow
- `max_size` also protects the database

</details>

<details class="qa"><summary>An agent may write SQL. The code starts each query in a read-only transaction. Is that enough?</summary>

- No. The query can end the transaction with `commit` and then change data
- The account of the agent must not have the right to write
- Even better: it sees only chosen views, without personal data
- Time limit and row limit in addition

</details>

<details class="qa"><summary>The SQL is correct, there is no error, but the sales number is wrong. Why?</summary>

- Perhaps the model counted cancelled orders, too, or mixed up cents and euros
- It didn't know what "sales" means in your company
- Write it into the description, and check with questions whose answer you know

</details>

<details class="qa"><summary>One tool is slow, and suddenly all tools are slow. What is probably wrong?</summary>

- An `async def` with something slow inside that has no `await`
- It keeps the only main thread busy
- Way out: a normal `def`, or a library with `await`

</details>

<details class="qa"><summary>The other system answers with 503. What does your tool do?</summary>

- Try again a few times, with a growing, random pause
- Only for reading, or with a key against doubles
- Then give up and tell the model not to try again now
- After several failures in a row, don't ask at all for a while (circuit breaker)

</details>

<details class="qa"><summary>All tools are a normal "def". With 30 users, some calls fail after five seconds. Why?</summary>

- 40 threads, but only ten connections in the pool. Some calls wait longer than the `timeout` of the pool
- The log says `PoolTimeout`
- First look why the queries are slow. Then change the size of the pool, and count all copies of the server

</details>

<details class="qa"><summary>How do you build a tool for a job of ten minutes?</summary>

- `start_report` writes a row and returns a job ID at once
- A worker takes the job and does the work
- `report_status` gives the state and the result
- With the Tasks extension the app does the asking, but only if both sides support it

</details>

<details class="qa"><summary>The app says "cancelled". Is it certain that nothing was done?</summary>

- No. A normal `def` runs to the end
- Even an async tool may already have done a part
- So actions must be safe to repeat, and you look at the real state first

</details>

<details class="qa"><summary>Ben knows the ID of Anna's cart. What happens?</summary>

- With a login: nothing. The server looks for a cart with this ID *and* this owner
- The ID is a name, not a key
- Without a login, he could use it. Then the ID must be impossible to guess, and it must end

</details>

<details class="qa"><summary>Which time limit must be smaller: the one of the tool or the one of the client?</summary>

- The one of the tool. Otherwise the client has already given up when the answer comes
- And each single request in the tool gets less again, because the tool needs the time of all its tries

</details>

<details class="qa"><summary>All tests are green. How do you know that the test for other users really works?</summary>

- Remove the protection in a copy and run the tests again
- If the test stays green, it is worth nothing
- Show first that Anna may do it, and then that Ben may not. And check the text of the error, otherwise a crash looks like a refusal

</details>

## How this chapter was checked

- **Written on 31 December 2026** from the pages below, which I opened, and from my own tests with FastMCP 4.2.12, psycopg 3.3.11 and PostgreSQL 16 on Linux
- **Outputs.** All of them come from my tests. I shortened some and broke long lines. The text says what was left out. Times depend on the computer
- **Tested in 6.1 and 6.2:** the server with the pool, cut connections, the attack with `'1'='1`, the account with all refused queries, the way out of the read-only transaction, the changed settings
- **Tested in 6.3 and 6.4:** the three ways to wait, the number of threads, 30 calls with ten connections, time limits, the retry code with a small stock system that makes trouble, the circuit breaker, progress, a client that gives up, three workers, a killed worker, a job that crashes three times, a worker that is too late, a job that is stopped
- **Tested again on 2 January 2027:** the new `start` of the jobs against its old version with many calls at once, a pool that is too small, a start with a wrong password, the pool after cut connections, `run_sql` in two parts, a function that works with the rights of its owner, `set_amount` with two copies of the server and two users, the owner check for orders, a tool of 5.4 as a normal `def`, the three tests for a question, and LangChain's adapter with a task
- **Tested in 6.5 to 6.7:** two copies of the server, two users, a cart that is too old, the log, both limits, a call without a login, all printed tests, also with the protection removed, and the Inspector 2.21.0 with its exit codes
- **Only read, not tested:** the time limits of Claude Code, Tasks with Redis, a database copy, row-level security, the hole that Datadog found (I rebuilt the trick with my own program)
- **Described, but the code isn't printed:** the circuit breaker, `jobs.look`, `jobs.finish`, `carts.new` and `stop_report`. I tested them in my own version
- **My advice, not a rule:** when to separate the layers, normal `def` first, the numbers for tries, pauses and the circuit breaker, 30 seconds as the border for long jobs, a table before a queue, one server for each group of users, `set_amount`, own tables for carts and jobs, the order of log and limit, the four levels of tests

### Sources

- FastMCP: [lifespan](https://gofastmcp.com/docs/servers/lifespan) · [tools, time limits and threads](https://gofastmcp.com/docs/servers/tools) · [progress](https://gofastmcp.com/docs/servers/progress) · [tasks](https://gofastmcp.com/docs/servers/tasks) · [session state](https://gofastmcp.com/docs/servers/sessions) · [middleware](https://gofastmcp.com/docs/servers/middleware) · [testing](https://gofastmcp.com/docs/servers/testing)
- MCP: [tools, with the part about handles](https://modelcontextprotocol.io/specification/2026-07-28/server/tools) · [cancelling and time limits](https://modelcontextprotocol.io/specification/2026-07-28/basic/patterns/cancellation) · [progress](https://modelcontextprotocol.io/specification/2026-07-28/basic/patterns/progress) · [Tasks](https://modelcontextprotocol.io/extensions/tasks/overview) · [Inspector in the terminal](https://modelcontextprotocol.io/docs/2026-07-28/tools/inspector/cli)
- PostgreSQL: [rights](https://www.postgresql.org/docs/current/sql-grant.html) · [views](https://www.postgresql.org/docs/current/sql-createview.html) · [time limits](https://www.postgresql.org/docs/current/runtime-config-client.html) · [rules for each row](https://www.postgresql.org/docs/current/ddl-rowsecurity.html)
- psycopg: [values in SQL](https://www.psycopg.org/psycopg3/docs/basic/params.html) · [pool](https://www.psycopg.org/psycopg3/docs/advanced/pool.html)
- Safety of databases: [LangChain, an agent for SQL](https://docs.langchain.com/oss/python/langchain/sql-agent) · [Datadog, the hole in the PostgreSQL server](https://securitylabs.datadoghq.com/articles/mcp-vulnerability-case-study-SQL-injection-in-the-postgresql-mcp-server/) · [Supabase, several layers of protection](https://supabase.com/blog/defense-in-depth-mcp)
- Slow systems: [tenacity](https://tenacity.readthedocs.io/en/latest/) · [Amazon, time limits and repeats](https://aws.amazon.com/builders-library/timeouts-retries-and-backoff-with-jitter/) · [Microsoft, circuit breaker](https://learn.microsoft.com/en-us/azure/architecture/patterns/circuit-breaker)
- Apps: [Claude Code, MCP](https://code.claude.com/docs/en/mcp)
