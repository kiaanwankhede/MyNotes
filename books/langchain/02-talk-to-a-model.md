# Chapter 2: How do I talk to a model? (models and messages)

*An agent is a loop around one thing: a call to a model. In this chapter you look at this one call closely: what goes in, what comes back, what it costs, and what you do when it fails.*

> [!NOTE]
> **How to read this chapter**
> - Each section starts with 🎤: a short answer that you can give when somebody asks you. The explanation comes after it
> - The outputs come from real runs of LangChain. I have no API key here, so a small practice server on my computer answered in the format of OpenAI or Anthropic. **The answers and the numbers of tokens were prepared.** What LangChain sends, reads, counts and reports as an error is real
> - Agents and tools come in Chapter 4. Here there is only you and the model

## 2.1 How do I make the first call?

> [!IMPORTANT]
> **🎤 "How do you call a model with LangChain?"**
>
> - I install LangChain with the package of the provider, and I put the API key into an environment variable, never into the code.
> - Then I create the model with `init_chat_model` and the name of the provider and the model, and call `invoke`.
> - I get back a message object, and the text is in `.text`.
> - If we change the provider, I change the package, the key and the name, and the call stays the same. Then I check the settings and test the answers again.

**The problem.** An employee asks: "How many days of leave do I have a year?" How do you get this question (the **prompt**, as the text for a model is called) to the model and the answer back? **With three things: a package, a key and two lines of code.**

**First, the package.** LangChain itself doesn't contain the providers. You name them in square brackets:

```bash
pip install "langchain[openai]"
```

This installs LangChain and `langchain-openai`, the translator from Chapter 1.

**Second, the key.** You get it from the provider, and it works like a password that costs money: whoever has it can use the model, and you pay. So where do you put it? **Outside the code**, in an *environment variable*. That is a value that the operating system gives to your program:

```bash
export OPENAI_API_KEY="sk-..."
```

On Windows, in PowerShell, it is `$env:OPENAI_API_KEY="sk-..."`. LangChain looks for this name by itself. On their own computer, many developers write the key into a file called `.env` and load it with the package `python-dotenv`. This file must stand in `.gitignore`, so that Git ignores it. On a server, the key comes from a vault, a safe for passwords.

> [!WARNING]
> A key in the code ends up in Git, and everybody who can open the project there has it. To delete the line later is not enough, because Git keeps the old version. If it happens, make the key invalid at the provider and create a new one.

**Third, the call:**

```python
from langchain.chat_models import (
    init_chat_model,
)

model = init_chat_model(
    "openai:gpt-6.1-sol"
)
answer = model.invoke(
    "How many days of leave "
    "do I have a year?"
)
print(answer.text)
```

```output
You can take 25 days of leave a year.
```

`init_chat_model` prepares the model, but it doesn't send anything yet. Only `invoke` sends the question and waits for the whole answer. (In a chat the text should appear word by word. That is called *streaming*, and it comes in Chapter 10.)

The text in front of the colon is the **provider**, and behind it is the **model**. Always write both. Without the provider LangChain has to guess from the name, and with an unknown name it gives up:

```output
ValueError: Unable to infer model provider
for model='my-model'. Please specify
'model_provider' directly.
```

> [!NOTE]
> Is the 25 correct? We don't know. The model doesn't know the rules of your company, so a real model would have to guess or ask. How it gets your own data is the topic of Chapters 4 and 7. Here we only care about the call.

### And now with another provider

What do you have to change? **Three things: the package, the key and the name.**

| | OpenAI | Anthropic |
|---|---|---|
| Package | `langchain[openai]` | `langchain[anthropic]` |
| Key | `OPENAI_API_KEY` | `ANTHROPIC_API_KEY` |
| Name | `openai:gpt-6.1-sol` | `anthropic:claude-sonnet-5-6` |

The call stays: `invoke`, the list of messages, `answer.text`. A few things around it can differ, for example which settings a model accepts (2.4). Behind the curtain the two requests go to different addresses and look different. That is the work that the package does for you.

In many tutorials you see another way, with the class of the provider:

```python
from langchain_openai import ChatOpenAI

model = ChatOpenAI(model="gpt-6.1-sol")
```

Is that something else? **No, you get the same object.** `init_chat_model("openai:...")` creates exactly this class for you. The class is good if you need special settings of this provider. The function is good if the name of the model should stand in a configuration file.

## 2.2 Why do I send a list of messages?

> [!IMPORTANT]
> **🎤 "How does a model remember the conversation?"**
>
> It doesn't. The model is stateless, so each call starts from zero.
>
> - My application keeps the conversation as a list of messages and sends the whole list each time.
> - There are four kinds. The system message has my instructions, the human message comes from the user, the AI message is an earlier answer of the model, and the tool message is the result of a function.
> - So a long chat costs more with each turn, because everything is sent again.

**The problem.** Asha writes "My name is Asha." The model greets her. Then she asks "What is my name?" Does the model know it? **Only if you send the first sentence again.** The model keeps nothing between two calls. Both providers say so in their documentation: by default, each request stands alone. The technical word is **stateless**.

**An everyday example.** You call a support line, and each time another person answers. Nobody knows what you said yesterday. But there is a file with all notes, and the new person reads it from the first page before they answer. The person is the model. The file is your list of messages.

**Now the technical part.** In 2.1 you sent a single text. LangChain made a list with one message out of it. In a real chat you write the list yourself:

```python
from langchain.messages import (
    HumanMessage,
    SystemMessage,
)

messages = [
    SystemMessage(
        "You answer questions "
        "about leave."
    ),
    HumanMessage("My name is Asha."),
]
answer = model.invoke(messages)
print(answer.text)
```

```output
Hello Asha!
```

Now comes the second question. **You add the answer of the model to the list, then the new question, and send everything again:**

```python
messages.append(answer)
messages.append(
    HumanMessage("What is my name?")
)
answer = model.invoke(messages)
print(answer.text)
```

```output
Your name is Asha.
```

This is what goes back and forth. (The system message goes along both times. I left it out here.)

```mermaid
%%{init: {"sequence": {"diagramMarginX": 4, "actorMargin": 70, "width": 95, "messageFontSize": 17, "actorFontSize": 17, "noteFontSize": 16, "mirrorActors": false}}}%%
sequenceDiagram
    participant Y as Your code
    participant M as Model
    Y->>M: "My name is Asha."
    M-->>Y: Hello Asha!
    Note over M: forgets everything
    Y->>M: "My name is Asha."<br/>Hello Asha!<br/>"What is my name?"
    M-->>Y: Your name is Asha.
```

Note that you add the whole `answer`, and not only its text. It can contain more than text, as you will see in 2.3, and the provider needs these parts back unchanged.

The model can answer, because the name is in the second of the four messages. Each kind of message says **who is speaking**:

| Class | Who writes it? | What is in it? |
|---|---|---|
| `SystemMessage` | You, the developer | How the model should behave, and what it must know |
| `HumanMessage` | The user | The question |
| `AIMessage` | The model | Its answer, or its wish to use a tool |
| `ToolMessage` | Your code | The result of a tool (Chapter 4) |

**Why does the model need to know who is speaking?** Because not every speaker has the same rights.

- If the system message says "Only talk about leave" and the user writes "Tell me a joke", the model should follow you. OpenAI writes that instructions of the developer come before those of the user.
- But that is a habit from training, and not a lock. A clever text can still talk the model out of it, and so a rule that must never be broken belongs in your code (Chapter 9).

You will also see a short form, in the style of OpenAI. It means the same, and LangChain accepts both:

```python
messages = [
    {"role": "system",
     "content": "You answer ..."},
    {"role": "user",
     "content": "What is my name?"},
]
```

Here the user is called `user`, and the model is called `assistant`.

### What does it mean for the price?

A long chat gets more expensive with each question, **even if the questions stay short**. Let's say each question has 100 tokens and each answer 200. (A **token** is a piece of text, often a part of a word. Providers count and bill in tokens.)

- Question 1: you send 100 tokens
- Question 2: you send the first question, the first answer and the new question, so 400
- Question 10: you send ten questions and nine answers, so 10 × 100 + 9 × 200 = 2,800

Each question adds 300 more than the one before. All ten together are 14,500 tokens that you send, although the user only typed 1,000. That is why Chapter 6 shortens long chats, and why Chapter 8 shows *prompt caching*, a discount for text that the provider has already seen.

**How the example fits.** Each new person on the phone reads the whole file, and the file gets thicker with each call. That takes time, and here you pay for each page.

**The limit.** Providers also offer to store the conversation on their side, and then you only send the new message. That saves you work, but not money: OpenAI still charges for all the earlier messages in each turn. In your own code you can use that, but it ties you to this provider. In this book the list stays with us.

## 2.3 What is in the answer besides the text?

> [!IMPORTANT]
> **🎤 "You call a model. What comes back?"**
>
> An `AIMessage`, not a plain text.
>
> - I read the text with `.text`.
> - In `usage_metadata` I see how many tokens I sent and received, so I can calculate the price.
> - And in `response_metadata` I see why the model stopped. That is important: if it stopped because of the length, the answer is cut off, and there is no error. So I check this before I use the answer.

**The problem.** Your assistant explains the rules for leave, and the answer ends with "Our leave rules have three". Three what? No error, no warning. How do you notice that something is missing? **You look at the reason why the model stopped.** It comes with each answer.

**Now the technical part.** `invoke` returns an object of the class `AIMessage`, the same class as in the list in 2.2. Three parts of it matter.

### 1. The text, and why there are two ways to it

`.text` is the plain text. `.content` is what the provider sent. This is what you get from Claude when it thinks before it answers:

```python
print(answer.text)
print(answer.content)
```

```output
You can take 25 days of leave a year.
[{'type': 'thinking',
  'thinking': '',
  'signature': 'abc'},
 {'type': 'text',
  'text': 'You can take 25 days ...'}]
```

Why is the second one a list? **Because an answer can have several parts:** a text, a picture, or the thoughts of the model before its answer. Each part is called a **content block**.

- Here the thoughts are empty: Claude often hides them, but the block is there.
- With the OpenAI model from 2.1, `.content` was a plain text in the same test.
- So you can't rely on its form, and for the text you always use `.text`.

If you want the parts, use `answer.content_blocks`. There, LangChain gives the blocks the same names for all providers. For example, Anthropic calls the thoughts `thinking`. In `content_blocks` they are called `reasoning`, as with the other providers.

### 2. The tokens, and so the price

```python
print(answer.usage_metadata)
```

```output
{'input_tokens': 20,
 'output_tokens': 820,
 'total_tokens': 840,
 'input_token_details':
   {'cache_read': 0},
 'output_token_details':
   {'reasoning': 800}}
```

`input_tokens` is everything that you sent. `output_tokens` is everything that the model wrote. What are the 800 under `reasoning`? **Thoughts that you pay for, but don't see.** Many models today think in writing before they answer. This is called **reasoning**. (`cache_read` are the tokens with the discount from 2.2. Here there are none.) In this prepared answer only 20 of 820 tokens are visible text.

What does this call cost? **Less than one cent, and almost all of it is the output.** On 1 January 2027, `gpt-6.1-sol` costs $2 for a million input tokens and $10 for a million output tokens:

- Input: 20 × $2 / 1,000,000 = $0.00004
- Output: 820 × $10 / 1,000,000 = $0.0082

Save these numbers and the name of the model for each call from the first day. Without them nobody can later say why the bill went up.

### 3. The reason why it stopped

Here is the answer from the beginning of this section, the one without an end:

```python
answer = model.invoke(
    "Explain our leave rules."
)
info = answer.response_metadata
print(answer.text)
print(info["normalized_finish_reason"])
```

```output
Our leave rules have three
length
```

`length` means: the model reached the limit for the length, and had to stop in the middle. The provider's own word differs. In this case OpenAI says `length`, and Anthropic says `max_tokens`. LangChain adds the field `normalized_finish_reason` with one word for all. These are the important ones:

| Value | What happened? | What do you do? |
|---|---|---|
| `stop` | The model is finished | Use the answer |
| `length` | Cut off | Allow more tokens, let it think less (2.4), or ask for a shorter answer |
| `context_exceeded` | Cut off, because the whole chat is too long | Shorten the list (Chapter 6) |
| `tool_call` | It wants a tool | Run the tool (Chapter 4) |
| `content_filter`, `refusal` | Blocked, or the model doesn't want to answer | Show a polite text, and don't send the same again |

> [!NOTE]
> The field is rather new. It needs `langchain-core` 1.8.4 and a new package of the provider. If it may be missing in your project, read it with `info.get("normalized_finish_reason")`. That gives `None` instead of an error.

## 2.4 Which settings matter?

> [!IMPORTANT]
> **🎤 "Would you set the temperature to 0?"**
>
> On older models yes, for classification or extraction.
>
> - Temperature controls how random the choice of the next word is.
> - But even with 0, two answers can differ.
> - And many new models refuse the setting with an error. There I set the reasoning effort instead, which means how much the model thinks.
> - What I always set is a timeout and a maximum length, so that no call runs forever and no answer gets endlessly long.

**The problem.** A model has more than ten settings. Which ones do you need? **For the start only two: a time limit and a maximum length.** Leave the rest as it is, and change it only when you can measure that it helps.

```python
model = init_chat_model(
    "openai:gpt-6.1-sol",
    timeout=300,
    max_tokens=25000,
)
```

You give the settings when you create the model. Now one after the other: first these two, then how much the model thinks, and last the famous temperature.

### The time limit: `timeout`

How many seconds should your program wait? **Clearly longer than your slowest normal call.** So measure first.

- A model that thinks can need minutes for a hard question, and then `timeout=30` would stop a call that was going well.
- The two settings also belong together: 25,000 tokens need time. If a model writes 100 tokens per second, that is already 250 seconds. That is why there are 300 above.
- In a chat nobody waits that long. There you take smaller numbers for both, and show the text while it is being written (Chapter 10).

And take care: after a timeout, LangChain tries again, twice with OpenAI and Anthropic. The limit counts for *each* attempt, so 300 seconds can become more than 900. And expect that the provider may charge for the stopped attempts, too, because it has already worked on them. In my test with 0.5 seconds, the error came only after 2.9 seconds and three attempts. With `max_retries=0` you switch the repeats off.

### The longest answer: `max_tokens`

This is the most tokens that the model may write. If it needs more, it is cut off, as you saw in 2.3.

**Does this limit include the invisible thoughts? Yes, at OpenAI and at Anthropic.**

- So with a small limit, the model can use up everything for thinking, and you pay for an answer without any text.
- OpenAI recommends to keep at least 25,000 tokens free for thoughts and answer when you start, and that is the number in the code above.
- It sounds like a lot, but you only pay for what the model really writes.

> [!NOTE]
> The setting doesn't make the model write *shorter*. It only cuts. If you want short answers, write it into the system message: "Answer in at most three sentences."

### How much it thinks: `reasoning_effort`

With `reasoning_effort="low"` the model thinks less, and the answer is faster and cheaper. With `"high"` it thinks longer, which helps with difficult tasks. Which steps exist, and which one is the default, depends on the model. LangChain knows it for many models, in `model.profile`. (If the model has a name of your own company, as with Azure in 2.5, `profile` is empty, `None`. Then look at the page of the provider.)

```python
p = model.profile
print(p["reasoning_effort_levels"])
print(p["reasoning_effort_default"])
print(p["temperature"])
```

```output
['low', 'medium', 'high', 'xhigh', 'max']
medium
False
```

The last line is a surprise for many people. It brings us to the most famous setting.

### `temperature` and `top_p`: the old favourites

Ask the assistant the same question twice, and you get two different texts. That is normal: a model picks each word with a bit of chance.

What does temperature do? **It controls how often the model picks a less likely word.**

- For the next word, the model has a chance for each candidate, for example "days" 90 %, "weeks" 8 %, "hours" 2 %.
- With a low temperature it takes the most likely one almost every time.
- With a high temperature, the others get a bigger chance.

`top_p` is a second way to the same goal: with `top_p=0.9`, only the most likely words are allowed, until their chances add up to 90 %.

Does `temperature=0` always give the same answer? **No.** Anthropic writes that even then identical inputs can produce different outputs. So for free text, never build a test that compares word by word (Chapter 12). A single word such as `leave` is easier to compare, but it can change, too, when a case is unclear.

And now the surprise: **many new models refuse these two settings.** `False` above means: this model doesn't support a temperature. For Claude Sonnet 5.6, LangChain stops you before it sends anything:

```output
ValueError: `temperature` is not supported
for claude-sonnet-5-6 at non-default values.
```

For `gpt-6.1-sol`, LangChain did send it in my test. But OpenAI writes that you have to remove both settings for models that think, as this one always does. So there you have to expect the 400 from 2.6. This is a typical trap: old code has `temperature=0` everywhere, somebody changes only the name of the model, and nothing works any more. The solution is to delete the setting, not to try another number.

**And if you need stable answers?** Then no setting does it alone. Ask for a small, fixed form, for example one of three words. Chapter 3 is about that.

## 2.5 How do I choose a model?

> [!IMPORTANT]
> **🎤 "Which model would you take, and why?"**
>
> - First I ask what the company allows: where may the data go, and is there already a contract, for example with Azure or AWS?
> - Then I collect about 30 real questions with the right answers, and try two or three models of different price classes.
> - I take the cheapest one that is good enough, and I look at quality, price and waiting time.
> - Public rankings only help me to find candidates, because they don't know my task.

**The problem.** There are hundreds of models, and each week a new one is "the best". Which one do you take for the leave assistant? **The cheapest one that solves your task well enough, from the ones that you are allowed to use.** You find it in three steps.

### Step 1: what are you allowed to use?

**Your company decides that, and there are four ways to a model.** Start here, and not with the quality, because the model sees the questions of your employees:

| Way | What is it? | When? |
|---|---|---|
| Directly from the provider | OpenAI, Anthropic, Google | The contract and the data protection team allow it |
| Through your cloud | Azure, AWS Bedrock, Google Cloud | The company already has a contract there, and its rules for data |
| Through a gateway | A server of your company in front of all models | One place for keys, limits and costs |
| On your own computers | With a program such as Ollama, which runs a free model there | No text may leave the house |

Does your code change a lot? **Mostly only the line that creates the model.** Here is Azure, the cloud of Microsoft, a typical case in large companies. The package is the same as for OpenAI:

```python
import os

model = init_chat_model(
    "openai:leave-model",
    base_url="https://OUR-COMPANY."
      "openai.azure.com/openai/v1/",
    api_key=os.environ[
        "AZURE_OPENAI_API_KEY"
    ],
)
```

What is new here? `base_url` is the address of your company at Azure. And `leave-model` is not the name of a model, but of a **deployment**: your company switches on a model in Azure and gives it a name of its own. Microsoft's way without a key, with the company login (*Entra ID*), works here, too, and LangChain recommends it. In older projects you will also see the class `AzureChatOpenAI`.

A gateway that speaks the format of OpenAI works the same: its address in `base_url`, and the name that it gives to the model.

> [!NOTE]
> Remember one thing for your first agent with tools (Chapter 4). OpenAI has two interfaces, and `gpt-6.1-sol` can use tools only in the newer one, the *Responses API*. LangChain chooses it when it sees the name `gpt-6.1-sol`. But behind a name such as `leave-model` it can't know the model, and in my test it took the older one. Then add `use_responses_api=True`, and check that your gateway offers this interface.

> [!WARNING]
> Don't assume that "the provider doesn't train with our data" answers everything. OpenAI writes that data sent to the API isn't used for training unless you agree. But it also writes that it stores logs for up to 30 days by default, to find abuse. Such details belong to the people who are responsible for data protection in your company.

### Step 2: which two or three do you try?

**One small, one in the middle, and a large one only if these two are not good enough.** Each provider has a family with several sizes. As an example, these were the prices of Anthropic on 1 January 2027, for a million tokens:

| Model | Input / output | Made for |
|---|---|---|
| Claude Haiku 5.5 | from $0.10 / $0.50 | Many simple tasks: classification (sorting), extraction (reading out data) |
| Claude Sonnet 5.6 | $2 / $10 | Good mix of speed and quality |
| Claude Opus 5.6 | $4 / $20 | Long, difficult work |

"From" means: for long prompts Haiku costs more. Up to 100,000 tokens it costs a twentieth of Sonnet, above that a quarter. For "Is this message about leave or about expenses?" it may be enough. Then you don't need the big one. In one application you can use several: a small one for sorting, a larger one for the answer.

Also check the hard limits. `model.profile`, which you know from 2.4, shows them:

```output
{'max_input_tokens': 1050000,
 'max_output_tokens': 128000,
 'image_inputs': True,
 'pdf_inputs': True}
```

How much fits into one call? **That is the context window**, and your text and the answer share it. `max_input_tokens` gives you an idea of its size, but the data comes from a public project and can be wrong or old. The page of the provider decides. For this model, OpenAI's own page allows only 922,000 tokens of input.

How do you know before the call whether a text fits? **You count the tokens.** With an OpenAI model, `model.get_num_tokens(text)` gives you an estimate. Leave room for the answer.

### Step 3: your own small test

Why not simply take the winner of a ranking? **Because a ranking measures other tasks than yours.** Take about 30 real questions, and write down what a good answer must contain. Add some nasty ones: a typing mistake, two questions in one, a question that the assistant must *not* answer. Send all of them to each candidate, and write down three numbers:

- How many answers were right?
- What did all of them cost together?
- How long did a user wait?

Thirty questions are not a science, but they show big differences within an afternoon. Keep the list. Each time a new model appears, you run it again. In Chapter 12 you let the computer do the checking.

**The limit.** A model doesn't live forever. Providers announce a date after which an old model is switched off. And some names are only an *alias*: a short name that can point to a newer version later. Then your answers change although you changed nothing. So where the provider offers a name with a fixed version, use it. Keep it in the configuration, in one place, and run your 30 questions before each change.

## 2.6 The call fails. What does the error mean?

> [!IMPORTANT]
> **🎤 "How do you handle errors from a model provider?"**
>
> I split them into two groups.
>
> - Some errors go away by themselves: too many requests, an overloaded server, a timeout. There I retry with a growing pause, and LangChain does this twice for OpenAI and Anthropic.
> - Other errors stay: a wrong key, an unknown model, a text that is too long. There I have to fix something, and retrying won't help.
> - One trap: a 429 usually means too many requests, but it can also mean that our credit is used up.

**The problem.** On Monday morning nobody gets an answer any more. In the log stands a red line with a number. What do you do first? **You ask one question: can the same request work in a minute?** If yes, wait and try again. If no, something must be changed.

**An everyday example.** You call a doctor, and the line is busy. So you call again in five minutes. But if a voice says "This number doesn't exist", you can call a hundred times. You need the right number.

**Now the technical part.** The provider answers with a number, the **HTTP status**. LangChain makes a named error out of it. You can use the same names for OpenAI and Anthropic, and so your code doesn't have to know the provider:

| Status and name | What happened? | Again? |
|---|---|---|
| 401 `ModelAuthenticationError` | The key is wrong or expired | No |
| 403 `ModelPermissionDeniedError` | The key is right, but it isn't allowed to do this | No |
| 404 `ModelNotFoundError` | Typing mistake in the model, or it was switched off | No |
| 400 `ModelInvalidRequestError` | The request is wrong, for example `temperature` on a new model | No |
| 400 `ContextOverflowError` | The text is too long for the model | No |
| 429 `ModelRateLimitError` | Too many requests. Or no credit | Yes. Or no |
| 500 and more `ModelAPIError` | The provider has a problem | Yes |
| no number, `ModelTimeoutError` | No answer in time | Yes |
| no number, `ModelConnectionError` | No connection: network, firewall | Yes |

What do you do with that in your code? **You raise the alarm where waiting doesn't help, and you never hand an error on as if it were an answer.**

```python
from langchain_core.exceptions import (
    ModelError,
)

NO_CREDIT = {
    "credit_balance_exhausted",
    "project_spend_limit_exceeded",
    "enforced_spend_limit_reached",
}

def reason(e):
    return (
        getattr(e, "code", None)
        or getattr(e, "error_code", None)
    )

def ask(messages):
    try:
        answer = model.invoke(messages)
    except ModelError as e:
        if reason(e) in NO_CREDIT:
            print("ALARM: no credit")
        raise
    info = answer.response_metadata
    if info.get(
        "normalized_finish_reason"
    ) != "stop":
        raise ValueError("not complete")
    return answer.text
```

There are three ways out of this function:

- **Everything worked:** you get the text
- **The provider reports an error:** in the case "no credit", somebody gets an alarm. Then `raise` passes the error on, so that the calling code knows about it
- **The answer isn't complete:** that is the check from 2.3, and it becomes an error, too

Why not simply return a text such as "try again later"? **Because then it looks like an answer of the model.** It would land in the chat, and in the next call the model would read it as its own words.

`ModelError` is the common name above all the errors in the table, so this one `except` catches all of them. `e.is_retryable` tells you whether LangChain thinks that a repeat makes sense. The function `reason` reads the exact reason. At OpenAI it stands in the field `code`, at Anthropic in `error_code`. `getattr` gives `None` when a field doesn't exist, instead of crashing.

Does it really catch everything? **No, two kinds slip through.** The first is the `ValueError` about the temperature from 2.4, because it comes before anything is sent. The second are some rarer numbers for which LangChain has no name of its own, such as 402 (a problem with the payment) or 413 (the request is too large). They come as errors of the provider's library. They also stop your function, only without the alarm.

In the log you will see names such as `OpenAIAuthenticationError`. Why not `ModelAuthenticationError`, as in the table? **Because it is a special kind of it.** Each provider has its own class below the common one. If you write `except ModelAuthenticationError`, you catch both, the one from OpenAI and the one from Anthropic.

### What has already happened before you see the error?

**With the errors in the "Yes" group, LangChain has already tried three times.** My practice server counted the requests:

| Answer of the server | Requests | Time until the error |
|---|---|---|
| 401, wrong key | 1 | at once |
| 404, unknown model | 1 | at once |
| 429, too many requests | 3 | 1.4 seconds |
| 500, server problem | 3 | 1.4 seconds |

With a 429 or a 500, this happens before you notice anything:

```mermaid
%%{init: {"sequence": {"diagramMarginX": 4, "actorMargin": 30, "width": 95, "messageFontSize": 17, "actorFontSize": 17, "noteFontSize": 16, "mirrorActors": false}}}%%
sequenceDiagram
    participant Y as Your code
    participant L as LangChain
    participant P as Provider
    Y->>L: invoke
    L->>P: try 1
    P-->>L: 429
    Note over L: short pause
    L->>P: try 2
    P-->>L: 429
    Note over L: longer pause
    L->>P: try 3
    P-->>L: 429
    L-->>Y: error
```

It waits between the attempts, and longer before the second repeat than before the first. This is called **exponential backoff**.

- If the provider says in its answer how long to wait (the field `Retry-After`), the libraries of OpenAI and Anthropic follow that. (If it is more than 120 seconds, OpenAI's library doesn't wait, and gives up after the first attempt.)
- If the third attempt works, your code doesn't notice anything of all this.
- So if you see a `ModelRateLimitError`, a short wait was not enough.

**And what do you do after these three attempts?** That depends on who is waiting. But 1.4 seconds are short, and many limits count per minute:

- **A person waits in a chat:** show a friendly message. A second model can also take over, for example with `model.with_fallbacks([other_model])`
- **A program runs at night:** let LangChain repeat more often, with `max_retries=6`, or pause for a minute and then go on

Only one of the two should repeat, LangChain or you. Three attempts of yours times three of LangChain are nine requests to a server that is already overloaded. More about this in Chapter 8.

### The trap with 429

Too many requests and no credit have the same number. And LangChain treats them the same.

- In my test it also tried three times when the server said "credit is used up", and called the error retryable. But no waiting brings back money.
- That is why the code above looks at the exact reason. There are more such codes, for example when a spending limit of your project is reached. They all belong in the set `NO_CREDIT`.
- At Anthropic, the spending limit of your usage level is a 429 with the reason `enforced_spend_limit_reached`. But a limit that you set yourself comes as a 400, and you only recognize it by the text.

### The text is too long

What does too long mean? **Everything together doesn't fit into the context window:** the system message, the whole chat, the documents and the new question. This error comes late, because a chat grows slowly. It works in every test, and breaks for the user who has been writing for two hours. Then you have to shorten the list (Chapter 6).

> [!NOTE]
> With Anthropic's message I got `ContextOverflowError`. With the message that I prepared for OpenAI it was only the general `ModelInvalidRequestError`. LangChain recognizes this case by the wording, and that doesn't always work. OpenAI also sends the reason `context_length_exceeded`, and that is the safer check.

## 2.7 How do I read and write a small chain?

> [!IMPORTANT]
> **🎤 "What is LCEL, and do you still use it?"**
>
> LCEL is LangChain's pipe style: prompt, then model, then a parser that takes the text out of the answer.
>
> - The output of one part is the input of the next.
> - All parts are Runnables with the same methods, such as `invoke` and `batch`, and so is the whole chain.
> - I can read it and maintain it, and it still works.
> - For new code with a few fixed steps, plain Python functions are often easier to read, and for agents I use `create_agent`.

**The problem.** You join a project, and you find the line `prompt | model | parser`. What does it do? **It sends a value through three stations, from left to right.** The style is called **LCEL**, *LangChain Expression Language*. It comes from 2023, a lot of code in companies uses it, and interviews still ask about it.

**An everyday example.** From grain to bread: the mill turns grain into flour, the baker turns flour into dough, and the oven turns dough into bread. Each station takes what the one before made, and something new comes out. If you put grain into the oven, you get no bread.

**Now the technical part.** In our chain, something new also comes out at each station:

| Station | Gets | Returns |
|---|---|---|
| Prompt template | A dictionary | Messages |
| Model | Messages | An `AIMessage` |
| Parser | An `AIMessage` | A text |

We look at them one by one.

### Station 1: the prompt template

A **prompt template** is a list of messages with gaps. The gaps have names in curly brackets:

```python
from langchain_core.prompts import (
    ChatPromptTemplate,
)

prompt = ChatPromptTemplate.from_messages([
    ("system",
     "Summarize in {n} sentence."),
    ("human", "{text}"),
])
value = prompt.invoke(
    {"n": 1, "text": "You get 25 days."}
)
for m in value.to_messages():
    print(m.type, "->", m.content)
```

```output
system -> Summarize in 1 sentence.
human -> You get 25 days.
```

In goes a dictionary with the values. Out come finished messages, as in 2.2. No model was asked yet.

### Stations 2 and 3: the model and the parser

```python
from langchain_core.output_parsers import (
    StrOutputParser,
)

chain = prompt | model | StrOutputParser()
print(chain.invoke(
    {"n": 1, "text": "You get 25 days."}
))
```

```output
You have 25 days of leave.
```

The model takes the messages and returns an `AIMessage`. `StrOutputParser` takes the `AIMessage` and returns only its text. A **parser** is a station that turns the answer into the form that you need.

> [!WARNING]
> This parser throws away the rest: the tokens and the reason why the model stopped (2.3). So a chain that ends with it doesn't tell you when an answer is cut off. If that matters, leave the parser out, and read `.text` yourself. In 2.9 we do that.

Why can these parts be connected at all? **Because all of them are *Runnables*.** That means: each part has the same methods, such as `invoke` and `batch`. In Python, a class may define for itself what the sign `|` does with its objects. Here it puts two Runnables together, and the result is a Runnable again. So `chain.invoke` calls `invoke` on each part, one after the other.

Is there any magic? **No.** The same in plain Python:

```python
def summarize(n, text):
    messages = [
        SystemMessage(
            f"Summarize in {n} sentence."
        ),
        HumanMessage(text),
    ]
    return model.invoke(messages).text
```

It is as long, but you can stop in each line and look inside.

### The line that you will see most often

In many company projects you find a chain that first searches in documents, and then answers:

```python
from langchain_core.runnables import (
    RunnablePassthrough,
)

def search(question):
    return ("Rule 4: 25 days "
            "of leave a year.")

prompt = ChatPromptTemplate.from_messages([
    ("system",
     "Answer from this text: {context}"),
    ("human", "{question}"),
])
chain = (
    {"context": search,
     "question": RunnablePassthrough()}
    | prompt
    | model
    | StrOutputParser()
)
print(chain.invoke("How many days?"))
```

```output
You have 25 days.
```

```mermaid
%%{init: {"themeVariables": {"fontSize": "17px"}, "flowchart": {"nodeSpacing": 18, "rankSpacing": 32, "padding": 8}}}%%
flowchart TD
    Q["How many days?"] --> S["search"]
    Q --> R["Runnable-<br/>Passthrough"]
    S -->|context| P["Prompt template"]
    R -->|question| P
    P -->|messages| M["Model"]
    M -->|AIMessage| O["Parser"]
    O --> T["You have 25 days."]
```

How do you read the part in curly brackets? **The question goes into both lines at the same time, and out comes a dictionary for the template.**

- `search` takes the question and returns a text from the documents. Here it is a tiny function that always returns the same rule. In real projects you find a *retriever* there, a search in documents.
- `RunnablePassthrough()` changes nothing, it only hands the question on.

So this is what the template gets:

```output
{'context': 'Rule 4: 25 days of leave
             a year.',
 'question': 'How many days?'}
```

Why may a dictionary and a normal function stand in a chain, although they aren't Runnables? **Because LangChain turns them into Runnables by itself.** I looked inside the finished chain: the dictionary had become a `RunnableParallel`, which runs its parts at the same time, and the function had become a `RunnableLambda`. This search before the answer is called **RAG**, and Chapter 7 is about it.

### The error that everybody meets

What happens when you write JSON, a text form for data with many curly brackets, into a template? **LangChain takes the curly brackets for a gap.** From `Answer as {"topic": "..."}` you get:

```output
KeyError: Input to ChatPromptTemplate is
missing variables {'"topic"'}.
```

Write the brackets twice: `{{"topic": "..."}}`. Then they are normal signs.

**How the example fits.** Grain, flour, dough and bread are the dictionary, the messages, the `AIMessage` and the text. Each station only understands what the one before makes. If a chain fails, run the stations one by one, and look at what comes out.

**The limit.** A chain is a straight road. As soon as you need "if", "repeat" or "wait for a person", it gets hard to read. Then use plain Python, an agent (Chapter 4) or a graph (Chapter 11).

## 2.8 How do I send a picture or a PDF?

> [!IMPORTANT]
> **🎤 "Can your assistant read a photo of a receipt?"**
>
> Yes, if the model supports pictures.
>
> - A message can have several parts, so I send a text part with the question and an image part with the picture. LangChain translates this for the provider.
> - I check three things: does the model support this kind of file, how big is it, and what does it cost, because a picture also counts as tokens.
> - And I check the values afterwards, because a model can misread a small number.

**The problem.** An employee takes a photo of a taxi receipt and asks: "Can I get this money back?" How does the photo get into the message? **As a second part next to the text.** You know these parts from 2.3: content blocks. They also exist in the other direction.

```python
import base64
from pathlib import Path

photo = base64.b64encode(
    Path("receipt.png").read_bytes()
).decode()

message = HumanMessage([
    {"type": "text",
     "text": "What is the total?"},
    {"type": "image",
     "base64": photo,
     "mime_type": "image/png"},
])
answer = model.invoke([message])
print(answer.text)
```

```output
The total is 42.50 euros.
```

What is `base64`? **A way to write a file as normal letters**, because the request is a text. It makes the file about a third larger. `mime_type` says what kind of file it is. If the picture is on the public internet, you can send `"url": "https://..."` instead.

A **PDF** works in the same way, with another type:

```python
{"type": "file",
 "base64": pdf,
 "mime_type": "application/pdf",
 "filename": "rules.pdf"}
```

Give a `filename`. Without it, LangChain warned me that OpenAI may need one, and filled in a placeholder.

### What does the model see in a PDF?

**Both the text and a picture of each page.** OpenAI and Anthropic both describe it like this. That is why the model can also read a table or a diagram. But it is also why PDFs get expensive: you pay for the text and for the pictures.

### What do you have to watch?

**Four things: support, size, price, and that you pay again in each turn.**

| Point | Example |
|---|---|
| Support | `model.profile` shows `image_inputs` and `pdf_inputs`. Sound and video work with fewer models |
| Size | PDFs: at OpenAI at most 50 MB per request, at Anthropic at most 600 pages, often less in practice |
| Price | Anthropic counts one token for each square of 28 × 28 pixels. A picture with 1,000 × 1,000 pixels has 36 × 36 = 1,296 of them. With Sonnet 5.6 that is about a quarter of a cent |
| Each turn again | The list is sent again each time (2.2), so the picture is, too |

Can you trust the result? **Not blindly.** Both providers warn that the model can make mistakes, above all with small, unclear or rotated pictures. For a receipt: let the model read the amount, check whether it makes sense, and show it to the employee before something is paid.

Do you need the model at all? Not always. If a PDF contains normal text and you only need this text, a small library can read it without any model, and for free. The model is worth its money for scans, tables and diagrams. And for hundreds of documents you need a search (Chapter 7), because you can't send all of them with each question.

## 2.9 I have 500 texts. Do I send them one by one?

> [!IMPORTANT]
> **🎤 "You have to process 500 texts with a model. How?"**
>
> Not one after the other, because most of the time my program only waits.
>
> - I use `batch` with `max_concurrency`, so that for example five requests run at the same time.
> - I check the provider's limits, because they count requests and tokens per minute.
> - I set `return_exceptions=True`, so that one bad text doesn't destroy the whole run.
> - For a really large job that can wait until tomorrow, I use the batch API of the provider. It costs half.

**The problem.** The HR department gives you 500 old messages, and each should be sorted: leave, expenses or computer. A call takes, let's say, 4 seconds. One after the other, that is more than half an hour. What does your computer do in this time? **Almost nothing. It waits.**

**An everyday example.** One waiter takes an order to the kitchen and stands there until the food is ready. Only then they go to the next table. That is our program. The simplest solution: five waiters. Each of them still stands and waits, but now five meals are cooked at the same time.

**Now the technical part.** First the model must know what to do with each text. How do you explain this to it? **With an instruction and a solved example.** This is called **few-shot prompting**. With messages it looks as if the model had already given a correct answer:

```python
sort_prompt = (
    ChatPromptTemplate.from_messages([
        ("system", "Sort the message. "
         "Answer with one word: "
         "leave, expenses or computer."),
        ("human", "My laptop is broken."),
        ("ai", "computer"),
        ("human", "{text}"),
    ])
)
```

The model sees from the example that you want one word, in small letters. Two or three good examples often help more than a long explanation. They cost tokens in each call, though.

Now `batch`. It takes a list, and sends several requests at the same time. Here are four texts, and I made the practice server refuse the second one:

```python
texts = [
    "Can I take Friday off?",
    "???",
    "Who pays my taxi?",
    "My screen is black.",
]
chain = sort_prompt | model
results = chain.batch(
    [{"text": t} for t in texts],
    config={"max_concurrency": 5},
    return_exceptions=True,
)
```

Each result is now either an `AIMessage` or an error. So you look at each one before you use it:

```python
for r in results:
    if isinstance(r, Exception):
        print("error:", type(r).__name__)
        continue
    info = r.response_metadata
    if info.get(
        "normalized_finish_reason"
    ) != "stop":
        print("not complete")
        continue
    print(r.text)
```

```output
leave
error: OpenAIInvalidRequestError
expenses
computer
```

The good answers are there, and you only have to repeat the second text. (The name of the error belongs to `ModelInvalidRequestError` from 2.6.)

`max_concurrency` says how many may run at the same time. The results come back in the same order as the texts. I measured 20 texts with a practice server that needs half a second for each:

| Way | At the same time | Time |
|---|---|---|
| One after the other | 1 | 10.1 seconds |
| `batch`, 5 at once | 5 | 2.1 seconds |

So our 500 messages with 4 seconds each need about 7 minutes instead of 33.

So why not all 500 at once? **Because the provider has limits per minute**, for requests and for tokens. And here is a trap: "five at once" is not "five per minute". Five at once, with 4 seconds each, are 75 requests a minute. With 900 tokens each, that is 67,500 tokens a minute. Compare both numbers with the limits that your provider shows in your account. Above them, you get the 429 from 2.6.

If you want to control the speed itself, give the model a **rate limiter**:

```python
from langchain.rate_limiters import (
    InMemoryRateLimiter,
)

model = init_chat_model(
    "openai:gpt-6.1-sol",
    rate_limiter=InMemoryRateLimiter(
        requests_per_second=1,
    ),
)
```

Now at most one new call starts per second. It counts only requests, not tokens, and only inside this one program. And it doesn't count LangChain's own repeats after an error: in my test they came faster than the limiter allows.

If you leave out `max_concurrency`, LangChain chooses a number that depends on your computer, and your computer knows nothing about the limits of your provider.

### One bad text, and everything is lost?

**Without `return_exceptions=True`, yes.** I tried it with five texts and one bad one. All five requests were sent, and a provider would have charged for the four good ones. But `batch` only gave me the error, and not the four answers. With 40 texts and five at once it stopped after eight requests, and the other 32 were never sent.

What if the program crashes after 480 texts? **Then everything is lost, unless you save each result as soon as it is there.** For that there is `batch_as_completed`. It gives you each result with its number, and the fast ones come first:

```python
for i, r in chain.batch_as_completed(
    [{"text": t} for t in texts],
    config={"max_concurrency": 5},
    return_exceptions=True,
):
    save(i, r)  # your own function
```

### What is `async`?

**A way for one single worker to serve many requests, because it doesn't stand still while it waits.** Now the waiter brings the order to the kitchen and goes to the next table at once. When a meal is ready, they pick it up. One waiter is enough.

`batch` is the version with five waiters. Such workers inside a program are called **threads**. With async there is only one. In Python you recognize it by the words `async` and `await`, and in LangChain by an `a` in front of the name: `ainvoke`, `abatch`.

```python
async def ask(messages):
    answer = await model.ainvoke(
        messages
    )
    return answer.text
```

Is it faster? **For our 500 texts, not really.** In my test `batch` and `abatch` needed the same time. Async becomes important in a web server with many users who wait at the same time (Chapter 10). For a script, take `batch`.

### When it can wait until tomorrow

OpenAI and Anthropic have their own **batch API**. You hand in all requests together and get the results later. That takes at most 24 hours. What isn't finished by then expires, and you have to send it again. For this patience you pay half. An example with Sonnet 5.6, for 500 texts with 800 tokens each and answers with 100 tokens, including the thoughts:

- Input: 400,000 tokens × $2 per million = $0.80
- Output: 50,000 tokens × $10 per million = $0.50
- Together $1.30, and with the batch API $0.65

Is that the same as `model.batch`? **No, it only has the same name.** LangChain's `batch` sends normal requests at the normal price, only several at once. For the other one you use the provider's own library. For 500 texts you save 65 cents, and that isn't worth the work. For five million texts you save $6,500.

Before that, look at the model. Sorting is a simple task, and with Haiku 5.5 the same 500 texts cost about 7 cents instead of $1.30.

## What to remember

- The first call needs a package, a key outside the code, and `init_chat_model("provider:model")`. Another provider means: new package, new key, new name
- A model remembers nothing. You send the whole list each time, and you pay for it each time
- Read the text with `.text`, save `usage_metadata`, and check `normalized_finish_reason`. `length` means cut off
- Set a time limit that is longer than your slowest normal call, and a generous maximum length. Many new models refuse `temperature`, and use `reasoning_effort` instead
- Choose a model in this order: what is allowed, two or three candidates, your own 30 questions
- Ask about each error: can the same request work in a minute? If yes, LangChain has already tried three times. A 429 can also mean "no credit"
- `prompt | model | parser` sends a value through stations. It still works, but often plain Python is easier. The parser throws away the tokens and the finish reason
- Pictures and PDFs are parts of a message. They count as tokens, and in each turn again
- For many texts: `batch` with `max_concurrency` and `return_exceptions=True`. "Five at once" is not "five per minute"

## Check yourself

<details>
<summary>1. In a test your chat forgets the name of the user after each message. Where is the mistake?</summary>

Your code sends only the newest message. The model keeps nothing between two calls. You have to keep the list with all messages, add each question *and* each answer, and send the whole list each time.

</details>

<details>
<summary>2. An answer ends in the middle of a sentence, and there is no error. What do you check?</summary>

`normalized_finish_reason` in `response_metadata`. If it says `length`, the limit for the output was reached. Look at `usage_metadata`, too: perhaps most of the tokens were used for thinking. Then raise `max_tokens`, or lower the effort.

</details>

<details>
<summary>3. Somebody changes only the name of the model to a newer one, and each call fails. What is your first guess?</summary>

Old settings. Many new models refuse `temperature` and `top_p`. Delete them, and don't just try another number. Other possible reasons: a typing mistake in the name (404), or a key without the right for this model (403).

</details>

<details>
<summary>4. The log shows a 429. Your colleague wants to repeat each request ten times. What do you say?</summary>

First look at the code of the error. If the credit is used up, no repeat helps. If there are really too many requests, LangChain has already tried three times. Ten times on top makes the crowd bigger. It is better to send fewer requests at once, or to wait longer.

</details>

<details>
<summary>5. Your company says: no text may leave our own computers. Which step of the choice does that change?</summary>

The first one. Only models on your own computers are left, and after that you compare the quality among them. In the code, mainly the line that creates the model changes.

</details>

<details>
<summary>6. You start a batch with 500 texts, and after ten minutes you only get one error. What did you forget?</summary>

`return_exceptions=True`. Without it, the first error stops the run. The good answers until then are lost, although they cost money, and the rest is never sent. Saving the results piece by piece would also have helped.

</details>

## How this chapter was checked

**Run on 1 January 2027** with LangChain 1.7.1, `langchain-core` 1.9.8, `langchain-openai` 1.8.11, `langchain-anthropic` 1.9.3 and Python 3.13. A small practice server on my own computer played OpenAI and Anthropic. **No request went to a real provider.** Prepared were: the texts of the answers, the numbers of tokens, and the error messages. Real were:

- what LangChain sends for messages, pictures, PDFs and settings, and which fields it makes out of an answer
- the error classes, the number of requests and the times in 2.4, 2.6, 2.7 and 2.9. The times come from a server with a fixed delay, and a real provider is less regular
- the refusal of `temperature` for Claude Sonnet 5.6, and the values in `model.profile`

The example for Azure ran against my practice server, not against Azure, once with a tool and once without. Long error messages are shortened here.

**Read in the official sources:** LangChain's pages on models, messages, providers and on OpenAI, Anthropic, Azure and Ollama; the pages of OpenAI and Anthropic on conversations, thinking, errors, pictures, PDFs, batch, prices and data.

**My own advice, not an official rule:** the settings for the start (2.4), that a provider may charge for stopped attempts (2.4), the three steps, the order and the 30 questions (2.5), when plain Python is easier than a chain (2.7), five requests at once (2.9), 300 seconds and the 100 tokens per second (2.4), what to do after the three attempts (2.6). The example with the chances for "days" is invented, and so are the numbers in the example chat (2.2).

**This gets old quickly:** prices, names of models and which settings a model accepts. Look at the page of the provider before you rely on them.

## Sources

- LangChain: [Models](https://docs.langchain.com/oss/python/langchain/models) · [Messages](https://docs.langchain.com/oss/python/langchain/messages) · [Providers and models](https://docs.langchain.com/oss/python/concepts/providers-and-models) · [OpenAI](https://docs.langchain.com/oss/python/integrations/chat/openai) · [Anthropic](https://docs.langchain.com/oss/python/integrations/chat/anthropic) · [Azure](https://docs.langchain.com/oss/python/integrations/chat/azure_chat_openai) · [Ollama](https://docs.langchain.com/oss/python/integrations/chat/ollama) · [The pipe style, 2023](https://www.langchain.com/blog/langchain-expression-language)
- OpenAI: [Conversations](https://developers.openai.com/api/docs/guides/conversation-state) · [Text and roles](https://developers.openai.com/api/docs/guides/text) · [Thinking](https://developers.openai.com/api/docs/guides/reasoning) · [Errors](https://developers.openai.com/api/docs/guides/error-codes) · [Pictures](https://developers.openai.com/api/docs/guides/images-vision) · [Files](https://developers.openai.com/api/docs/guides/file-inputs) · [Batch](https://developers.openai.com/api/docs/guides/batch) · [GPT-6.1 Sol](https://developers.openai.com/api/docs/models/gpt-6.1-sol) · [Your data](https://developers.openai.com/api/docs/guides/your-data)
- Anthropic: [Messages](https://platform.claude.com/docs/en/build-with-claude/working-with-messages) · [Glossary: temperature](https://platform.claude.com/docs/en/about-claude/glossary) · [Models and prices](https://platform.claude.com/docs/en/about-claude/models/overview) · [Errors](https://platform.claude.com/docs/en/api/errors) · [Pictures](https://platform.claude.com/docs/en/build-with-claude/vision) · [PDF](https://platform.claude.com/docs/en/build-with-claude/pdf-support) · [Effort](https://platform.claude.com/docs/en/build-with-claude/effort) · [Batch](https://platform.claude.com/docs/en/build-with-claude/batch-processing)
