# Chapter 4: Inside the model

*Only what a Gen AI developer needs: what you pay for, why the model forgets, why it makes things up, how to steer it, and how to pick one.*

---

## 4.1 Five terms

![Class whiteboard: an LLM turns input into output by predicting the next token; "ChatGPT is to AI what Google is to the internet"](images/whiteboard-llm-next-token-predictor.png)

- The class's one-line model: an LLM is a **next-token predictor**. It writes one token, then the next, until it stops
- Ask it "The capital of France is…": it doesn't look anything up in a table; "Paris" is simply the most likely next token (classes 03–04)
  - That is why LLMs are weak at arithmetic and need a calculator tool, and why they repeat the patterns and biases in their training data
  - The class's everyday versions: "Thank you for…" → "your business"; "Best of…" → "luck"; "Virat…" → "Kohli"

| Term | Developer meaning |
|---|---|
| **LLM** | Predicts the next **token**, one at a time, by probability |
| **Token** | The billing unit, ≈ ¾ of an English word; counts differ per tokenizer |
| **Embedding** | Text as a vector; similar meaning = close vectors (cosine similarity) |
| **Context window** | Max tokens one call can see (input + output); **not memory** |
| **Parameters** | Fixed learned weights; what the model *is*, not what flows through it |

- **Billing:** input **and** output tokens; output costs several times more (generated one by one)

![Class whiteboard: a phone plan charged by the minute, where more words mean more minutes; tokens work the same way, and for the same number of tokens the output costs more because the model has to think and answer](images/whiteboard-tokens-like-phone-minutes.png)

- The class's analogy: an old phone plan **charged by the minute**. Words were the currency of talking; **tokens are the currency of AI**

![Class whiteboard: a tokenizer shows "unbelievable things happen" as 5 tokens and 26 characters; a model price card reads $5 input and $30 output, so output pricing is 6 times the input](images/whiteboard-tokens-and-output-pricing.png)

- The whiteboard's price card is GPT-5.5: **$5 per million input tokens, $30 per million output**, 6× more for output. *Web-checked:* that is the standard API rate OpenAI announced on 23 April 2026 (cached input $0.50; batch half price). Prices change; check the provider's page before quoting
- The tokenizer screenshot counts "unbelievable things happen" as **5 tokens** for 26 characters. *Not checked here:* the tokenizer files could not be downloaded in this environment
- In class, the same sentence counted **5** tokens with the GPT-5.x tokenizer and **6** with the GPT-3 one: always count with the model's own tokenizer
- Common short words are one token; long or rare words split into several (the class calls tokens "Lego bricks"), so unusual words quietly cost more

```python
def call_cost(in_tokens: int, out_tokens: int, in_per_m: float, out_per_m: float) -> float:
    """Dollar cost of one call, from token counts and per-million prices."""
    return in_tokens / 1e6 * in_per_m + out_tokens / 1e6 * out_per_m

call_cost(2_000, 500, in_per_m=5, out_per_m=30)    # 0.025: the 500 output tokens cost 1.5x the 2,000 input tokens
```
- **Embedding model ≠ chat model.** Index and query must use the **same** embedding model
- The class's definition: embeddings are **numerical representations of language**, words or documents mapped to points in a high-dimensional space, so models can compare meaning with maths
  - "Apple" the company and "apple" the fruit need different positions; "puppy" sits near "dog" and far from "happy"
  - The class demo: the TensorFlow Embedding Projector, 10,000 words you can click to see their nearest neighbours
  - **Judging an embedding model** (class): test pairs you know should be close (apple, banana) and far apart. A bad model gives everything similar numbers
- "Close" is usually measured with cosine similarity (*code added by Claude*):

```python
import math

def cosine(a: list[float], b: list[float]) -> float:
    dot = sum(x * y for x, y in zip(a, b))
    return dot / (math.sqrt(sum(x * x for x in a)) * math.sqrt(sum(y * y for y in b)))

cosine([1, 2, 3], [2, 4, 6])     # 1.0: same direction, same "meaning"
cosine([1, 0], [0, 1])           # 0.0: unrelated
```
- Use the provider's `usage` field for cost, never a word count
- **Parameters**, the class's picture: a mixing console with billions of sliders, each nudged a little during training. No single slider means anything on its own
  - A "70B" model is a slider count: a rough proxy for how much it can learn, never a guarantee that an answer is good
  - Fixed after training; they change only when a new model version comes out. Smaller (cheaper) models usually have fewer
  - *Added by Claude:* mixture-of-experts models use only part of their parameters per token (Sarvam-105B uses about 9B, [Chapter 1](01-course-roadmap-and-prerequisites.md), 1.4), and frontier labs don't publish counts for models like GPT-4 or Claude, so treat quoted figures as guesses
- **Context window sizes**, web-checked: GPT-5.5's API window is 1,050,000 tokens (the class's "1M"); GPT-5.4 mini's is 400K in total, of which at most 272K can be input. Windows aren't unlimited because longer windows cost more to run

## 4.2 Stateless calls: why chats get expensive

```mermaid
sequenceDiagram
    participant App
    participant LLM
    App->>LLM: [u1]
    App->>LLM: [u1, a1, u2]
    App->>LLM: [u1, a1, u2, a2, u3]
    Note over App,LLM: history resent every turn → input tokens grow each turn
```

- The app resends the whole history each call; the model remembers nothing. The class's line: **LLM calls are stateless**
- The class quiz: you ask a question, get a reply, then ask a second question. How many messages are sent? **Three**: your first message, the reply, and the new one
  - Like a fresh Google search, the model knows nothing about the last one
  - The OpenAI Playground's code view shows it: every call carries the whole `messages` array. "If there were 100 messages, all 100 are sent for the 101st"
- **Chat apps add a hidden system prompt to every call.** In class, a single "hi" to Claude counted **4,169 tokens**, because the app also sent its system message and the details of connected MCP servers. The raw API sends only what you send
- 10 turns × 100 tokens/message ≈ **10,000** input tokens billed, not 1,000 (roughly quadratic)

```python
def input_tokens_per_turn(turns: int, tokens_per_message: int = 100) -> list[int]:
    """Turn k resends k user messages and k-1 replies."""
    return [(2 * k - 1) * tokens_per_message for k in range(1, turns + 1)]

per_turn = input_tokens_per_turn(10)   # [100, 300, 500, ..., 1900]
sum(per_turn)                          # 10000
```
- When the window fills, old turns drop and the model never knew them
  - The class's demo: a toy app with a 40-token window greys out the oldest message, then can't answer a question about it
  - Real symptoms: long chats get slow, forget early instructions ("always call me Mayank"), and a big PDF pushes old turns out
  - Why apps say "start a new chat": a new chat is a new context. The window belongs to the **chat**, not to your session or plan
- **Fixes:** trim or summarise old turns, cache the stable prefix (prompt caching), new thread per task
- **Bigger window ≠ free:** costs more per call and loses detail in the middle (below)

## 4.3 How the model was made, and what you can change

*Sections 4.3 to 4.6 are added by Claude from standard industry practice; the class covers the terms in 4.1 and 3.2.*

```mermaid
flowchart LR
    PT["Pre-training<br/>next-token on huge text"] --> IT["Instruction tuning"] --> PR["Preference tuning<br/>RLHF / DPO"] --> CM["Chat model"] --> FT["Optional: your fine-tune"]
```

- Knowledge stops at a **cutoff**; rare or recent facts are where it guesses
- **Reasoning models** spend hidden "thinking" tokens: better at maths, code, planning; slower and pricier

| Need | Use |
|---|---|
| Change behaviour or format fast | **Prompting** (+ few-shot) |
| Answer from your/fresh documents with citations | **RAG** |
| Take actions, live data, exact maths | **Tools** ([Chapter 6](02-the-agentic-loop-in-pure-python.md)) |
| Consistent narrow format at scale, or a cheaper small model | **Fine-tuning** |

- Try them in that order. Fine-tuning teaches **how** to answer, poorly **what** is true

## 4.4 Steering generation

| Setting | Effect | Use |
|---|---|---|
| `temperature` | Low = top token; high = variety | 0–0.3 extraction, code, classification; 0.7–1 writing, ideas |
| `top_p` | Sample from the top tokens summing to `p` | Change this **or** temperature, not both |
| `max_tokens` | Hard cap on output and its cost | Always set |
| `stop` | Ends generation at a string | Cut after a tag or line |

- Temperature reshapes the softmax: scores (2, 1, 0.1) → 0.99/0.01/0.00 at T=0.2, 0.66/0.24/0.10 at T=1

```python
import math

def softmax(scores: list[float], temperature: float) -> list[float]:
    exps = [math.exp(s / temperature) for s in scores]
    return [round(e / sum(exps), 2) for e in exps]

softmax([2, 1, 0.1], 0.2)   # [0.99, 0.01, 0.0]  near-greedy
softmax([2, 1, 0.1], 1.0)   # [0.66, 0.24, 0.1]  more variety
```
- **T=0 is not guaranteed deterministic;** validate structured outputs anyway
- Code: [Langchain Ch 3](../langchain/03-models-messages-and-parameters.md)

## 4.5 Hallucination

- The model produces **plausible** text with no built-in fact check
- Most likely on rare/recent facts, false premises, exact values (numbers, citations, names)
- **Lost in the middle:** long prompts use the start and end best; put key instructions and evidence there

| Reduce it with | Why it works |
|---|---|
| RAG + citations | Answer comes from supplied, checkable text |
| Tools for facts and maths | Compute or look up instead of recall |
| Allow "I don't know" | Gives a valid alternative to guessing |
| Structured output + validation ([Pydantic Ch 5](../pydantic/05-validating-llm-output.md)) | Rejects malformed answers |
| Low temperature | Fewer creative detours |
| Evals on a fixed test set | Measures whether a change helped |

> [!IMPORTANT]
> **🏭 In production:** never let an unverified answer trigger an irreversible action; show sources; track a groundedness metric and re-run it on every prompt or model change.

## 4.6 Choosing a model

| Criterion | Ask |
|---|---|
| Capability | Does it pass **your** 30–50 real test cases? (leaderboards are a start only) |
| Cost | $/M input and output tokens × expected volume |
| Latency | Time to first token, total time |
| Context | Do documents + history + answer fit? |
| Features | Tool calling, structured output, vision, streaming, caching |
| Data | Where is data processed? Need open weights you host? |

- **Two-model pattern:** small/fast model for routing, classification, extraction; strong model for hard reasoning, often several times cheaper overall
- **API vs chat app:** the API is per-token, shows usage, and is what you build on; aggregators like OpenRouter give many providers behind one key

![Class whiteboard: Claude on the web is a "controlled buffet"; the Claude API is "à la carte", where you can use lots and lots of models](images/whiteboard-claude-web-vs-api.png)

- The class's picture: the chat app is a **controlled buffet** (a fixed plan, chosen dishes); the API is **à la carte** (pick any model, pay per token)
  - You can't call chatgpt.com from your own app, not even by scripting a browser. A product's chatbot calls the **API**
  - The OpenAI Platform is not ChatGPT: ChatGPT is one product. The API offers more models, including older ones (the Playground still lists GPT-3.5, GPT-4, o1, o3 and GPT-4.1): "the buffet might not have drinks"
- **Model tiers are different brains, priced by capability.** Web-checked: GPT-5.5 costs $5 / $30 per million tokens, GPT-5.4 mini $0.75 / $4.50. In Claude's line-up, Opus is the strongest and Haiku the fastest and cheapest. A cheap brain on a hard task fails
- Keep the model id in config; re-run evals before switching (names and prices change every few months)

### Open and closed, free and paid

*Moved here from the Langchain book, Chapter 2, 2.7, on 2026-12-21 (class 07–08). The LangChain code for local, hosted and closed models stayed there.*

- **Open source (open weights)**
  - You get the weights: self-host and fine-tune
  - Cost: often free, or just your hosting
- **Closed source**
  - Weights never provided, API only
  - You pay the provider per use
  - **Fine-tuning:** the mentor said a closed model can "never" be fine-tuned. *Web check, 2026-11-15:* some providers sell **hosted** fine-tuning, for example several Gemini models on Google Vertex AI. You get a private model to call, never the weights. OpenAI is winding its fine-tuning API down (closed to new users; new jobs reported to stop on 6 Jan 2027). In practice: if you must fine-tune, plan on open weights
- Class examples: recent GPT-OSS releases (`gpt-oss`, `gpt-oss-safeguard`) are open-weight. Flagship GPT-5 line and Claude are closed and API-only
- Running open weights locally is one provider row away in LangChain: `ollama:<model>` ([Langchain, 2.6 and 2.7](../langchain/02-langchain-family-and-harness-engineering.md))

**Free is not the same as open.** The class's two questions:

- **Free or paid?** That is the price
- **Open or closed?** That is whether you get the weights

| | Open weights | Closed |
|---|---|---|
| **Free** | Ollama on your own machine; OpenRouter `:free` models such as NVIDIA Nemotron (the class demo) | Free tiers with limits, such as Gemini's API free tier |
| **Paid** | Open models that someone else hosts for you (Groq, OpenRouter paid models) | GPT-5.x, Claude, Gemini paid plans |

- "Free" open-weight models still cost someone money: you pay in hardware, or the host pays and limits you (OpenRouter's free tier: [Langchain, 3.2](../langchain/03-models-messages-and-parameters.md))
- In class the mentor said OpenRouter gives closed models for free. Check each model's page: the free list is usually open-weight models that someone else hosts. Price alone doesn't tell you whether you could download the model

**How big is "open"?** The class opened Ollama's DeepSeek-R1 page:

- The full 671B model is a **404 GB** download (4-bit). You need that much disk space to download it, and roughly that much memory (RAM or GPU) to run it
- *Added by Claude:* the smaller `deepseek-r1` tags (1.5B to 70B) are **distilled** models built on Qwen and Llama, not shrunken copies of the 671B model. They are cheaper to run, and noticeably less capable
- Smaller models are cheaper and faster, but less smart. The mentor: "they will be behaving very badly" on hard tasks

## 4.7 Questions from the class

<details class="qa"><summary>"If I flip between Sonnet and Opus in the same chat, will my context window keep shifting?"</summary>

- The mentor's answer in class: no model holds your chat. Each message sends the **whole** conversation to whichever model you picked, so the context was about 46K tokens whether he chose Opus, Sonnet or Haiku
- *Added by Claude:* the limit that applies is the **current** model's window. If the two windows are the same size, nothing shifts; if you switch to a smaller one, the history must fit it or be trimmed
- *Web-checked:* Anthropic's model pages list a 1M-token window for both Claude Opus 5.5 and Claude Sonnet 5.5, while older models such as Sonnet 4.5 have 200K

</details>

<details class="qa"><summary>A student: "AI agents figure out the steps for a task and do them, not just answer questions." Right?</summary>

- Not quite. The mentor called it "a very, very wide understanding… if you want to create agents, this understanding is wrong": **we** control how it figures things out
- An agent isn't magic. An email agent with no access to email is useless, like an intern without a laptop; and the brain matters: a small model such as Haiku fails a complex task
- What is true: it is the brain + memory + tools picture ([Python Ch 3](../python/03-anatomy-of-an-agent.md)), run in a loop ([Chapter 6](02-the-agentic-loop-in-pure-python.md)) whose tools, prompt and limits you define

</details>

<details class="qa"><summary>"Didn't you say input tokens cost more?"</summary>

- No: for the same number of tokens, **output always costs more**, because the model has to work out the answer

</details>

<details class="qa"><summary>"What is the difference between a vector and an embedding?"</summary>

- In this sense, none: an embedding is the vector a model gives a piece of text. "Embeddings" in RAG are the same idea, applied to documents (later in the course)

</details>

<details class="qa"><summary>"Why don't chat apps show token charges?"</summary>

- They show **usage** against your plan's limit, not a price per token. Tokens are still counted behind the scenes; only the API bills you per token

</details>

## 4.8 Added by Claude, not from the sources

- **Log `usage` on every call** and turn it into money with a function like `call_cost`; per-task cost is the number that matters
- **Reasoning models bill their hidden thinking as output tokens**, the expensive kind
- **Same embedding model, same version**, for indexing and querying; re-embed everything when you change it
- **Prices and windows change every few months**: keep them in config, not in code

## Interview corner

**What interviewers listen for:** you can price a request, explain why chats get expensive, and choose between prompting, RAG, tools and fine-tuning.

### 🟢 Basic

<details class="qa"><summary>1. Why does a long chat get slow and expensive?</summary>

- Stateless model, so the whole history is resent each turn; trim/summarise, cache the prefix, new thread per task
- *Stronger answer:* input grows every turn, so total input tokens grow roughly with the square of the number of turns

</details>

<details class="qa"><summary>2. Why does output cost more than input?</summary>

- Output is generated token by token; input is processed in parallel
- *Stronger answer:* example rates of $5 in and $30 out per million make 500 output tokens cost more than 2,000 input tokens

</details>

### 🟡 Intermediate

<details class="qa"><summary>3. RAG or fine-tuning for an internal policy assistant?</summary>

- RAG: policies change and answers need citations; fine-tune only if format/tone still fails after good prompting
- *Stronger answer:* fine-tuning teaches style, not facts; a policy changed yesterday is only correct with retrieval

</details>

<details class="qa"><summary>4. How do you reduce hallucination in a customer bot?</summary>

- Ground with retrieval + citations, tools for facts, allow "I don't know", validate outputs, groundedness evals, human check before irreversible actions
- *Stronger answer:* measure it: a groundedness score on a fixed test set, re-run on every prompt or model change

</details>

### 🔴 Senior

<details class="qa"><summary>5. How do you pick a model for a new product?</summary>

- Real test set; compare quality, cost, latency, features, data rules; often a cheap + strong pair; model id in config
- *Stronger answer:* compare cost per **task**, not per token: a pricier model that needs fewer turns or retries can be cheaper overall

</details>

<details class="qa"><summary>6. After switching to a "better" model with the same prompts, the bill doubled. Why?</summary>

- Higher per-token prices, especially for output
- More output tokens: longer answers, or hidden reasoning tokens billed as output
- *Stronger answer:* compare `usage` per call before and after on the same test set, then cap `max_tokens`, shorten answers, or route easy steps to the cheaper model

</details>

<details class="qa"><summary>7. Open vs closed models? And a teammate says "this model is free, so it's open source": what's wrong?</summary>

- Open weights: self-host, fine-tune, you carry the hosting
- Closed: API only, you pay per use
- *Stronger answer:* the choice is usually about data control, cost at scale and capability
- Price and weights are separate questions. Gemini's free tier is closed; an open model that someone else hosts can cost money
- *Stronger answer:* ask three things before choosing: can we get the weights (self-host, fine-tune)? where does our data go (some free endpoints may train on prompts)? what are the limits (requests a day, context window)? Then pick for data control, cost at scale and capability

</details>

> [!TIP]
> **🧩 Design question:** a bank chatbot over 400 product documents, tight budget, must be correct. Cover: RAG with citations, embedding model + vector index, small router + strong answerer, low temperature, "I don't know", groundedness evals, data residency.

## Cheat sheet

```python
cost = in_tokens / 1e6 * in_price + out_tokens / 1e6 * out_price   # per call; read tokens from `usage`
chat_input = sum((2 * k - 1) * msg_tokens for k in range(1, turns + 1))   # history resent every turn
# window = per call, not memory · same embedding model for index and query
# prompt → RAG → tools → fine-tune · low temperature for facts and code, validate anyway
```

## Recap

- An LLM predicts the next token; tokens are the currency of AI, and output tokens cost more
- Embeddings turn meaning into vectors; compare them with cosine similarity
- Calls are stateless: the app resends history, so chat cost grows every turn
- Try prompting, then RAG, then tools, then fine-tuning
- Temperature reshapes the probabilities; low for facts and code
- Hallucination needs grounding, tools, "I don't know" and evals
- Pick models on your own test set; the API is à la carte, the chat app a controlled buffet

## Practice

1. Run a 5-turn chat and log `usage.prompt_tokens` per turn
2. Compute cosine similarity of two embeddings from any embedding API
3. For one of your use cases, pick prompting, RAG, tools or fine-tuning and justify it
4. Price a 20-turn chat at 150 tokens per message with `input_tokens_per_turn` and `call_cost`
5. Run `softmax([2, 1, 0.1], t)` for t = 0.1, 0.5, 1, 2 and describe the trend

## How this chapter was checked

- **2026-12-21:** "Open and closed, free and paid" (4.6) and interview question 7 moved here from the Langchain book, Chapter 2 (2.7 and its questions 6 and 9), unchanged. Its web checks (hosted fine-tuning, OpenAI's fine-tuning wind-down, the DeepSeek-R1 download and distilled tags) were made on 2026-11-15; sources below
- **Code:** every Python block in this chapter run offline with Python 3.13: `call_cost` → 0.025; cosine 1.0 and 0.0; turn-by-turn input summing to 10,000; the softmax values shown
- **Class transcripts:** the teaching part of the 4 Jul (class 03) and 5 Jul (class 04) recordings, read in full on 2026-11-15; the after-class doubt sessions were left out by your choice
- **Web-checked (2026-11-15):** GPT-5.5's 1,050,000-token window and GPT-5.4 mini's 400K window (272K input) and $0.75 / $4.50 pricing on OpenAI's model pages; GPT-5.5 standard API pricing ($5 / $30 per million, released 23 April 2026); Claude Opus 5.5 and Sonnet 5.5 context windows (1M) and older Sonnet 4.5 (200K)
- **Not checked:** the tokenizer count on the whiteboard (tokenizer files blocked here)
- 4.3 to 4.6 come from the 2026 review; their claims are standard practice, not re-tested in this pass

---

- *Renumbered 2026-12-08:* chapter 3 became chapter 4 (sections 3.x to 4.x) when the three AI-fundamentals chapters moved in from the SAP AI book

## Sources and further reading

- Moved with 4.6 "Open and closed" (2026-12-21): class 07–08 transcripts (18–19 Jul 2026); [Gemini supervised tuning on Vertex AI](https://docs.cloud.google.com/vertex-ai/generative-ai/docs/models/gemini-supervised-tuning); [OpenAI is winding down fine-tuning (Developers Digest, Oct 2026)](https://www.developersdigest.tech/blog/openai-fine-tuning-shutdown-alternatives); [DeepSeek-R1 on Ollama, sizes (Morph)](https://www.morphllm.com/ollama-deepseek-r1), [the smaller tags are distilled models (Open WebUI)](https://docs.openwebui.com/tutorials/integrations/deepseekr1-dynamic). Added by Claude: the free-vs-open table, the distilled-model note and interview question 7's stronger answers
- Class recordings' transcripts, 4 Jul and 5 Jul 2026 (uploaded by you; teaching part only)
- OpenAI model pages: [GPT-5.5](https://developers.openai.com/api/docs/models/gpt-5.5.md), [GPT-5.4 mini](https://developers.openai.com/api/docs/models/gpt-5.4-mini.md)
- Live-Class-2026, classes 03–04 (summaries, transcripts) and the `Class-3-4.pdf` whiteboard in `Weekend 01 - 27-28 Jun/` (four figures in `images/`, re-read 2026-11-15)
- GPT-5.5 pricing: OpenAI's announcement, as reported in [this pricing breakdown](https://dev.to/hassann/gpt-55-pricing-full-breakdown-of-api-codex-and-chatgpt-costs-april-2026-14id) and [implicator.ai](https://www.implicator.ai/openai-gpt-5-5-by-the-numbers-higher-prices-disputed-benchmarks/); check [OpenAI pricing](https://openai.com/api/pricing/) for current rates
- Claude context windows: [Claude Opus 5.5](https://platform.claude.com/docs/en/models/opus-5-5/overview), [Claude Sonnet 5.5](https://platform.claude.com/docs/en/models/sonnet-5-5/overview), [release notes](https://platform.claude.com/docs/en/release-notes/overview)
- Further reading: Liu et al., [Lost in the Middle](https://arxiv.org/abs/2307.03172) (2023); Ouyang et al., [InstructGPT](https://arxiv.org/abs/2203.02155) (2022)
- Added by Claude: 4.3 to 4.6, 4.8, the code in 4.1, 4.2 and 4.4, the answers in 4.7, interview question 6

Previous: [Chapter 3, Inside a large language model](llm-prompt-to-answer.md) · Next: [Chapter 5, Prompt engineering](prompt-engineering.md)
