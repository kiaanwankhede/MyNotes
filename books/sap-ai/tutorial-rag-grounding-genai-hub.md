# Hands-on: RAG and document grounding with the generative AI hub

*Make a model answer from your own documents in two ways: in Python with LangChain and the SAP HANA Cloud vector engine, or without code in SAP AI Launchpad's grounding management.*

## 7.1 Where the pieces sit

| Piece | What it does | You use it to |
|---|---|---|
| **SAP AI Core** | Runs and serves AI models on BTP | Hold the models and the orchestration deployment |
| **Generative AI hub** | Governed access to LLMs from several providers (extended plan) | Call chat and embedding models |
| **SAP AI Launchpad** | The web UI for AI Core | Chat, edit prompts, manage grounding and orchestration without code |
| **SAP Cloud SDK for AI** | The code route into the hub | Call models from Python, with LangChain |
| **SAP HANA Cloud vector engine** | Stores embeddings and finds the nearest ones | Keep your document chunks for retrieval |

- **Why HANA and not a vector database (trainer):** Pinecone, FAISS and Chroma are purpose-built vector stores. HANA is multi-model: the same database holds your tables, the vectors and a knowledge graph, and its vector engine offers cosine similarity and L2 distance functions.

```mermaid
flowchart TB
    subgraph A["Route A: code (this notebook)"]
        PDF["policy.pdf"] --> SPL["Split into chunks"] --> EMB["Embed via the hub"] --> HANA[("SAP HANA Cloud<br/>vector table")]
        Q1["Question"] --> RET["Retriever"] --> HANA
        RET --> LLM1["Chat model via the hub"] --> ANS1["Answer from the chunks"]
    end
    subgraph B["Route B: no code (AI Launchpad)"]
        S3[("Object store<br/>(S3 bucket)")] --> PIPE["Grounding pipeline<br/>(vectorises)"] --> ORCH["Orchestration:<br/>grounding → template → model"]
        Q2["Question"] --> ORCH --> ANS2["Answer from the documents"]
    end
```

- **Plans (SAP Help, 21 Nov 2026):** the hub needs AI Core's **extended** plan.
  - A **30-day basic trial** covers AI Launchpad, prompt design and RAG with vectors.
  - After it, you buy AI Core through Pay-As-You-Go or an Enterprise Agreement (SAP's trial page).
- The course's guide says the extended plan needs a BTPEA or CPEA contract, "not plain Pay-As-You-Go". SAP's trial page names Pay-As-You-Go too, so this book follows SAP.
- **Not the same as Joule's document grounding** ([SAP Joule 16.5](../sap-joule/joule-integration-other-sap-solutions.md)). That one lets Joule answer from your documents. This chapter builds grounding into your own app.
- **Joule Studio agents use this one.** Their *Documents* tool reads a grounding built in SAP AI Core ([SAP Joule 3.5](../sap-joule/joule-studio-classic.md)). Per the course, it's the only link between your AI Core and Joule Studio.

## 7.2 Route A: set up

```bash
pip install "sap-ai-sdk-gen[all]" langchain-hana hdbcli pypdf python-dotenv
```

- **Use `[all]`.** Any import from `gen_ai_hub.proxy.langchain` also loads the SDK's Amazon module, so without the Amazon parts it fails with *No module named 'botocore'* (SDK 7.4.1, seen in testing).
- `langchain-hana` and `hdbcli` are SAP's packages: the LangChain vector store for HANA Cloud and the database client.

Keep every credential outside the notebook. The `.env` file:

```bash
# .env — never commit this file
HANA_HOST=<your-instance>.hana.prod-<region>.hanacloud.ondemand.com
HANA_USER=<database user with rights on the vector table>
HANA_PASSWORD=<password>
```

```python
import os
from dotenv import load_dotenv
from hdbcli import dbapi

load_dotenv()
load_aicore_key()                      # from chapter 5: AI Core settings from key.json

connection = dbapi.connect(
    address=os.environ["HANA_HOST"], port=443,
    user=os.environ["HANA_USER"], password=os.environ["HANA_PASSWORD"],
    encrypt=True, autocommit=True,
)
```

> [!CAUTION]
> **🔒 Never type a database password into a notebook**
> - The course notebook writes the HANA user, password and host straight into a cell. Anyone who gets the file can log in to that database.
> - Saved notebooks travel: Drive folders, Git, email. Keep secrets in `.env` or a secret store, and use a user with rights only on the vector table, not an admin user.
> - If a password ever appeared in a shared file, change it.

## 7.3 Load, split, embed, store

```python
from langchain_community.document_loaders import PyPDFLoader
from langchain_text_splitters import TokenTextSplitter
from langchain_hana import HanaDB
from gen_ai_hub.proxy.langchain.openai import OpenAIEmbeddings

pages = PyPDFLoader("policy.pdf").load()                 # one Document per page
splitter = TokenTextSplitter(chunk_size=500, chunk_overlap=25)
chunks = splitter.split_documents(pages)

embeddings = OpenAIEmbeddings(proxy_model_name="text-embedding-ada-002")
db = HanaDB(embedding=embeddings, connection=connection, table_name="INSURANCE")
db.add_documents(chunks)
```

- **Chunks:** 500 tokens with a 25-token overlap, so a sentence cut at a border appears in both chunks. (The notebook's comment says 200; its code uses 500.)
- **How big a chunk? (trainer):** no bigger than the embedding model's input limit, and no bigger than the answer needs. One question about a maternity cap needs one page of a 30-page policy, not the whole file.
- **Each chunk keeps its metadata**, such as the source file and page, so an answer can cite where it came from.
- **The table:** HanaDB creates one row per chunk with three columns: the text (`VEC_TEXT`), the metadata as JSON (`VEC_META`) and the vector (`VEC_VECTOR`). The course looks at them with SQL:

```python
cur = connection.cursor()
cur.execute('SELECT TOP 3 "VEC_TEXT", "VEC_META" FROM "INSURANCE"')
for text, meta in cur.fetchall():
    print(meta, text[:80])
```

> [!WARNING]
> **⚠️ Pitfall: `delete(filter={})` empties the table**
> - The course runs `db.delete(filter={})` before loading, so a re-run doesn't add duplicates. An empty filter matches **every** row.
> - Fine for a lab table. In a shared table, delete by your own metadata instead, for example `db.delete(filter={"source": "policy.pdf"})`.

## 7.4 Ask questions

```python
from langchain_core.prompts import ChatPromptTemplate
from gen_ai_hub.proxy.core.proxy_clients import get_proxy_client
from gen_ai_hub.proxy.langchain.openai import ChatOpenAI

llm = ChatOpenAI(proxy_model_name="gpt-5.4",        # the course's model; pick one from your deployments
                 proxy_client=get_proxy_client("gen-ai-hub"), temperature=0.0)
prompt = ChatPromptTemplate.from_template(
    "Answer only from the context. If the answer is not there, say you don't know.\n\n"
    "<context>\n{context}\n</context>\n\nQuestion: {input}")
retriever = db.as_retriever()                        # the 4 nearest chunks by default

def ask(question: str):
    docs = retriever.invoke(question)                                           # 1. retrieve
    context = "\n\n".join(d.page_content for d in docs)
    reply = llm.invoke(prompt.invoke({"context": context, "input": question}))  # 2. generate
    return reply.content, docs

answer, docs = ask("What is the maximum allowed expense for ambulance?")
print(answer)        # course run: road ambulance up to ₹1,000 per hospitalisation
print(len(docs), "chunks used")
```

✅ *Verified: ran with in-memory stand-ins for HANA, the embeddings and the model, on LangChain 1.5.3 and on the versions `sap-ai-sdk-gen` 7.5.0 installs (details at the end).*

- **What happens:** step 1, the retriever embeds the question and takes the nearest chunks from HANA. Step 2 puts them into `{context}`, and the model answers.
  - LangChain's docs call this **2-step RAG**: retrieval always runs first, then one model call.
- `docs` holds the chunks used. Show them next to the answer, so a person can check it.
- **Ask a question that isn't in the PDF.** Without the policy, the course's model said it had no access to the company's documents. With retrieval, it answered from the policy, down to a 14-item list of claim documents.
- **No chain class needed in LangChain 1.x.**
  - The ready-made chains are legacy: `create_retrieval_chain`, `create_stuff_documents_chain`, `RetrievalQA` and `LLMChain`. Since LangChain 1.0 they live in the separate `langchain-classic` package (LangChain's v1 migration guide).
  - The course notebook uses them (screenshot below). They still run, because `sap-ai-sdk-gen` 7.5.0 installs `langchain-classic` itself. New code doesn't need them.
  - Not legacy: Runnables. `prompt | llm`, `.invoke()` and retrievers belong to `langchain-core`, and LangChain's current docs still use them.
  - Old code next to its v1 form: [LangChain 2.11](../langchain/02-langchain-family-and-harness-engineering.md).

The course's version, for reading its notebook (same result, in `out["answer"]` and `out["context"]`):

```python
from langchain_classic.chains import create_retrieval_chain
from langchain_classic.chains.combine_documents import create_stuff_documents_chain

rag = create_retrieval_chain(retriever, create_stuff_documents_chain(llm, prompt))
out = rag.invoke({"input": "What is the maximum allowed expense for ambulance?"})
```

**Or let the model decide when to search (agentic RAG)**

```python
from langchain.agents import create_agent
from langchain.tools import tool

@tool
def search_policy(query: str) -> str:
    """Search the insurance policy. Use it for any question about cover, limits or claims."""
    return "\n\n".join(d.page_content for d in db.similarity_search(query, k=4))

agent = create_agent(llm, tools=[search_policy],
                     system_prompt="Answer only from search_policy results. If they don't hold the answer, say you don't know.")
result = agent.invoke({"messages": [{"role": "user", "content": "What is the maximum allowed expense for ambulance?"}]})
print(result["messages"][-1].content)
```

- The model calls `search_policy` only when a question needs the policy, and can search again with a better query.
- The tool's docstring tells the model when to use it, so write it for the model.
- A retrieval tool that also returns sources for citations: [LangChain 16.1](../langchain/16-tutorials-knowledge-base-sql-and-voice.md).

| | 2-step RAG (first code) | Agentic RAG |
|---|---|---|
| Retrieval | Every question, before the model | Only when the model calls the tool |
| Model calls | One | Two or more |
| Latency and cost | Predictable | Vary |
| Pick it for | Policy and FAQ bots | Assistants with several tools or sources |

- From LangChain's *Retrieval* page, which also names a **hybrid**: either shape plus checks, such as grading the retrieved chunks before answering.
- **Shortcut:** `init_llm("gpt-4o", max_tokens=300)` from `gen_ai_hub.proxy.langchain.init_models` builds the chat model for you. Its default `max_tokens` is 256, too short for long answers.
- **Why a chain (trainer):** LangChain splits the pipeline into components (prompt, model, output parser, retriever), much like the orchestration's modules. The chat model stays vendor-specific; to switch vendor you swap that one component and the rest of the chain stays.
  - In LangChain 1.x the components stay. Only the wiring changed: a few lines of Python (2-step) or an agent, not a chain class.
- **Course aside (Lecture 17):** LangChain's main open-source rival is LlamaIndex, strongest at RAG; LangChain is strongest at multi-agent work (trainer). For tracing, LangSmith is LangChain's commercial platform; Langfuse is an open-source alternative.

**As in class (Lecture 17)**

1. **Find the HANA host:** HANA Cloud Central → your instance → **Connections**. The **SQL Endpoint** is the host (port 443) for `HANA_HOST`; **Copy SQL Endpoint** copies it.

![HANA Cloud Central, All Instances: one SAP HANA Database instance, Running, Free tier; its Connections tab shows Allowed Connections "Allow all IP addresses" and the Cloud Connector setting, and under Instance the Instance ID and SQL Endpoint (both pixelated), the landscape and port 443, with Copy SQL Endpoint at the top right (the instance name pixelated)](images/rag-hana-sql-endpoint.png)

2. **Update the project.** The RAG notebook needs more packages than chapter 5's: HANA, LangChain and PDF reading. Replace `pyproject.toml` with the course's new one, run `uv sync` and restart the kernel.
3. **Check the model name.** The notebook's `gpt-5.4` failed with *no deployment found*; the class tenant had `gpt-5.2`, so the class switched to it ([chapter 5.3](tutorial-genai-hub-python.md)).
4. **Load, then look at the table.** The 27-page `policy.pdf` became **48 chunks**. A second connection, from `hana_ml`, shows the rows as a table; `TO_NVARCHAR("VEC_VECTOR")` makes the vector readable.

![The notebook: HanaDB(embedding=embedding_model, connection=connection, table_name="INSURANCE"), db.delete(filter={}) and db.add_documents(texts); then conn.sql with SELECT "VEC_TEXT", "VEC_META", TO_NVARCHAR("VEC_VECTOR") AS "VEC_VECTOR" FROM "INSURANCE" and hdf.head(10).collect(), showing chunks of the Surrosafe Health Insurance policy, their metadata (producer Microsoft Word 2016) and the first numbers of each vector](images/rag-hana-vector-table.png)

5. **Ask.** The ambulance question returned the road-ambulance limit of Rs. 1,000 per hospitalisation. "What are the documents to be submitted for a claim?" returned 14 mandatory and 7 further documents, drawn from several chunks.

![The retrieval chain: create_stuff_documents_chain(chat_llm, prompt) and create_retrieval_chain(retriever, document_chain); retrieval_chain.invoke with "What is the maximum allowed expense for ambulance?" answers "The policy covers road ambulance expenses up to a maximum of Rs. 1,000 per hospitalization", and a second call asks which documents to submit for a claim](images/rag-chain-answer.png)

- **Practise like the class:** read the policy yourself, choose questions it answers (for example, the time limit for withdrawing from it), and check the chain's answers against the text.

## 7.5 Route B: grounding without code (AI Launchpad)

**What you need first (SAP Help, *Grounding Management*):**

- A **resource group** with the **document grounding label** switched on.
  - It is one of the key-value parameters set when the resource group is created, like a destination's additional properties (trainer).
- A **generic secret** for AI data management with the grounding label, pointing at your document store.
- A role that allows it:

| Role | Can |
|---|---|
| `genai_manager` | Create prompts, manage orchestration, create and delete grounding repositories |
| `grounding_manager` | Create and delete grounding repositories |
| `genai_experimenter`, `grounding_viewer` | Use and search, not create |

**Steps (course sheet, matched to SAP Help):**

1. In the subaccount, create an **Object Store** service instance, with two service keys: one with **write**, one with **read** rights.
2. Upload the documents with the AWS CLI, using the write key:

```bash
aws configure --profile btp-write          # paste the write key's access key ID and secret
aws s3 cp policy.pdf s3://<bucket-from-the-key> --profile btp-write
aws s3 ls s3://<bucket-from-the-key> --profile btp-read
```

3. In AI Launchpad, create a **generic secret** with the **read** key, the grounding label on.
4. *Generative AI Hub → Grounding Management → Create*: a data repository over the bucket, using that secret.
5. Wait until the documents are vectorised. Check the chunks in the document view, then choose **Run Search** with a test question.
6. Choose **Use in Orchestration**, or build an orchestration flow with the grounding module on.
7. Put both grounding variables into the template:

```text
User query: {{?grounding_input_variable_1}}
Context from document grounding: {{?grounding_output_variable}}
```

8. Ask questions. Answers now come from the grounded documents.

- **Limits (SAP Help, *Service Plans*):** a tenant can have at most **5 tenant-wide generic secrets** and **50 resource groups**.

**As in class (Lecture 16)**

The demo that failed in Lecture 15 ran this time, on a repository built before class.

1. **Use a resource group with grounding on.** *Workspaces* shows each group's **Document Grounding** status. With `default` (*Not Enabled*) selected, **Grounding Management** is greyed out, so the class switched to `grounding`.

![Workspaces in SAP AI Launchpad: the AI API connection aicore-conn and its Resource Groups (3): default with Document Grounding Not Enabled, grounding and default1 with Document Grounding Enabled (the tenant ID pixelated)](images/grounding-rg-status.png)

2. **Two Object Store keys.** In the BTP cockpit, give the Object Store instance two service keys: **New Service Key → Role: read**, then one with **write**.
   - Both keys hold the same bucket, host, region and URI. The access key ID, secret, username and role differ.

![BTP cockpit, the object-store instance with the New Service Key dialog: Service Key Name s3_read, binding parameters as a Form, Role read; behind it the keys read, test and write_key (account and subaccount names, an instance name, the creator's email and the avatar pixelated)](images/grounding-objectstore-read-key.png)

3. **Upload with the write key:** `aws configure` with the write key (region `us-east-1`, output `json`), then `aws s3 cp <file> s3://<bucket>`.
   - Listing the bucket with the write key gave *access denied*. After `aws configure` with the read key, `aws s3 ls` listed the four documents.
   - The class switched keys by re-running `aws configure` on one profile; the named profiles above avoid that.
4. **Generic secret with the read key** (*SAP AI Core Administration → Generic Secrets*). After saving, its values show blank; that's by design.
   - The form has more fields than the key file (URL, authentication type, access key ID, bucket, host, region). Map them one by one from the read key; the trainer pointed to a blog with a screenshot of the mapping.
5. **Grounding Management → Create** opens *Create Data Repository*: the embedding model (here *Text Embedding 3 Large*), the **Document Store Type** and the secret.
   - The class tenant offered five types: MSSharePoint, S3, SFTP, WorkZone and SDM (SAP Document Management).

![Create Data Repository over Grounding Management: Embedding Model Text Embedding 3 Large and the Document Store Type list open, with MSSharePoint, S3, SFTP, WorkZone and SDM; behind it one existing repository with source S3 (its name and ID pixelated)](images/grounding-store-types.png)

6. **Check the documents and chunks.** Creating a repository failed that day, so the class opened one built earlier. Chunks per document: the How-To Guide 28, a Joule Python library PDF 5, `policy.pdf` (27 pages) 94 and a CTMS PDF 13.

![Data Repository Details of the S3 repository (name and IDs pixelated), status Completed with errors: Documents (4/4), SAP-AICore-GenAI-Launchpad-How-To-Guide.pdf, joule_python_libraries.pdf, policy.pdf and ctms.pdf; the guide is selected, with Chunks (28), Metadata (13) and the first chunks' text](images/grounding-pipeline-documents.png)

7. **Run Search** with a test query: "ambulance" returned the **10** most similar chunks, all from `policy.pdf`.

![Run Documents Search, Search Result: one document (IDs pixelated) with Chunks (10), lines from the Surrosafe Health Insurance policy such as "of the sum insured per day…" and "Chemical attack or weapons means…"](images/grounding-run-search.png)

8. **Orchestration: switch Advanced on, then Grounding Management.** It adds the input variable `grounding_input_variable_1` and the output variable `grounding_output_variable`.
   - Leave **Data Repositories** empty to search all of them.

![Orchestration Details, Untitled_Configuration 0.0.1 with Advanced on: Grounding Management, Model Configuration and Prompt Template activated; Module Configuration shows Input Variables (1) grounding_input_variable_1, Output Variable grounding_output_variable, and Data Repositories (0) with the note that all repositories are used when none is selected; the test-run panel asks for grounding_input_variable_1](images/orchestration-grounding-module.png)

9. **Prompt:** the rule in the **System** message; the question and the context in the **User** message.

```text
System: Always answer the question based on the retrieved content from the grounding source and if you
        are not sure based on grounded facts then tell the user you cannot answer it with certainty
User:   user query: {{?grounding_input_variable_1}}
        retrieved context: {{?grounding_output_variable}}
```

- *Grounding output variable not found*: a placeholder was missing its `?`.
- With everything in the System message, the model saw no question and gave no answer. One User message holding it all would also work (trainer); the split is cleaner.

10. **Test run** with a question about ambulance cover: "the maximum amount allowed for ambulance is Rs. 1,000 per hospitalization", quoting the policy's own sentence.

![The test run: the Prompt Template with the System message and the User message "user query: {{?grounding_input_variable_1}} retrieved context: {{?grounding_output_variable}}"; the Response says the maximum amount allowed for ambulance is Rs. 1,000 per hospitalization and quotes "Expenses incurred on road Ambulance subject to a maximum of Rs.1000/- per hospitalisation"; Prompt Tokens 3888, Response Tokens 140](images/orchestration-grounding-answer.png)

**From the questions (Lecture 16)**

- **Who uploads the documents?** Usually an administrator, by CLI or a UI. AI developers get the generic secret from them (trainer).
- **A new version of a document:** upload it under the same file name, so it replaces the old one.
  - Under a new name, both versions are retrieved, and the model may say it can't be sure which is right.
- **How many documents?** The trainer advised a small, focused set (he said 50 to 100); more gave poorer answers. SAP Help's limit is 8,000 per pipeline.
- **Does the pipeline cost anything when nothing changes?** No. It re-indexes only when a document in the store changes; otherwise it just sits there (trainer).
  - Documents that do change: travel, visa, tax and insurance policies, and the holiday calendar every year.

**Stores and formats: the class and SAP Help differ**

| | Class (Lecture 16) | SAP Help, *Grounding* (6 Dec 2026) |
|---|---|---|
| Document stores | Five in the class tenant: SharePoint, S3, SFTP, SAP Build Work Zone, SAP Document Management. Not OneDrive or Dropbox | Seven: the same five, plus ServiceNow and Google Drive |
| File formats | "40 to 45", such as PDF, DOCX, XLSX and CSV; no images, video or audio | PDF, HTML, TXT, JPEG, JPG, DOCX, PNG, TIFF, PPT; JSON too for SharePoint, S3 and Google Drive; ServiceNow: knowledge-base articles in HTML |
| What is read | — | Plain text; from PPT, also images and tables |
| Refresh | Re-indexed when documents change | Daily |

- Test a file type in your own tenant before you rely on it.

## 7.6 Orchestration: the pipeline around the model

SAP Help lists these orchestration modules. Each module's output is the next one's input, and SAP sets the order:

| Module | Does |
|---|---|
| Grounding | Fetches context from your repositories |
| Templating *(required)* | Builds the prompt from variables |
| Tool calling, Response format | Lets the model call tools; forces a JSON shape |
| Input and output translation | Translates before and after the model |
| Data masking | Hides personal data before the model sees it |
| Input and output filtering | Content safety checks |
| Model configuration *(required)* | Picks the model and its parameters |

- One API call runs the whole chain. You switch modules on and off in AI Launchpad, or send the configuration as JSON.
- You need a running **orchestration deployment**, and `orchestration_executor`, `genai_experimenter` or `genai_manager`.

## 7.7 Which route?

| | Code (LangChain + HANA) | No code (Launchpad grounding) |
|---|---|---|
| Best for | Your own app, full control of chunking and prompts | Trying RAG fast; business users testing prompts |
| You manage | Splitting, vector table, retrieval, prompt | Bucket, secret, repository; SAP does chunking and vectors |
| Masking and filters | Build them yourself | Orchestration modules, switched on |
| Extra service | SAP HANA Cloud | Object store |

- **Documents, not databases (course).** Grounding fits policies, process guides and manuals. Large structured history, such as 30 years of supplier data, reaches Joule as a data product in SAP Business Data Cloud, not through RAG.
- **Live data needs APIs, not grounding (Lecture 16).** Reach the system through a Joule skill or an MCP tool.
  - The new Joule Studio generates MCP tools from APIs ([SAP Joule chapter 4](../sap-joule/joule-studio-intent-based.md)). In Classic, you deploy an MCP server yourself, for example as a Cloud Foundry app, and reach it through a destination (trainer).
  - SAP Integration Suite can turn an existing API into an **MCP Server** artifact that runs on an Integration Cell runtime, on the Enhanced, Premium and Trial plans only (SAP tutorial, *Create an MCP Server for Enterprise AI Agents*). The class walk-through is in [SAP Joule 4.13a](../sap-joule/joule-studio-intent-based.md).

**Code or the grounding service? (Lecture 17, trainer)**

- **Cost:** the code route keeps a HANA Cloud instance running. That's fine if the client already runs HANA; for a few documents and few users, the grounding service's pay-per-use pricing costs less.
- **Control:** the grounding service is a black box. SAP picks the chunking, the embedding model and the store; you get API endpoints for search.
  - In code you can tune every step: the retriever, the embedding model, re-ranking, or several retrieval rounds for one question.
- **Images:** in code you pick the embedding model, and multimodal ones (the trainer named Google's) take images, audio and video; OpenAI's text embeddings don't. He believed the grounding service is text-only and would check; SAP Help lists JPEG and PNG among its formats (7.5).
- **Fit:** most requests are simple "answer from these documents" cases (the trainer: 80 to 90%), which the service handles.
- **Why RAG when models take a million tokens?** Sending a whole document with every API call costs far more than sending the matching chunks. Public chat apps may also keep what you paste.
- **RAG and MCP do different jobs:** RAG adds context the model lacks, like an answer sheet; MCP gives it tools, like a calculator or a weather API.
- **Deploying:** notebooks are for learning. Move the code into a Python app (for example `main.py`) and deploy it to Cloud Foundry with the CF CLI.

## 7.8 Things to watch

- **Chunk size is a trade-off.** Small chunks match precisely but lose context; large ones carry more noise and cost more tokens. Try a few sizes on real questions.
- **Re-index when documents change.** The code route re-runs `add_documents`. In the Launchpad, each repository shows its sync history, and you can trigger a sync by hand.
- **Same embedding model for storing and asking.** Vectors from different models can't be compared.

> [!IMPORTANT]
> **🏭 In production**
> - Keep a small set of questions with known answers, and run it after every change to chunking, prompt or model.
> - Log which chunks were used for each answer, so a wrong answer can be traced to a bad chunk or a missing document.
> - Respect document permissions: a retriever returns any chunk in the table, so split tables or filter by metadata per user group.
>
> *Added by Claude*

## 🧪 Try it hands-on

*Added by Claude: SAP's own tutorials in this book that let you try what this chapter teaches.*

- **Grounding through orchestration (7.6):** [Orchestration (V2): grounding](tutorial-ai-core-orchestration-consumption-v2.md) (11.3 to 11.5)
- **Your own vector store in SAP HANA Cloud:** [RAG using generative-ai-hub-sdk and HANA vector search](tutorial-ai-core-genai-hana-vector.md)
- **Check the answers stay grounded:** [GenAI Grounding Evaluations](tutorial-ai-core-genaihub-evaluation-with-grounding.md) (21.1, 21.2)
- **Grounding from ABAP:** [Custom ABAP AI Scenario including Grounding Capabilities](tutorial-abap-islm-orchestration-grounding-consumption.md)

## Check yourself

<details class="qa"><summary>Why does the RAG answer differ from the plain chat answer to the same question?</summary>

- Plain chat answers from training data, which doesn't contain the company's policy.
- The code puts the policy's matching chunks into the prompt and tells the model to answer only from them.
- **Stronger answer:** show the chunks used with the answer, and say "I don't know" when none match.

</details>

<details class="qa"><summary>Do you still need create_retrieval_chain for RAG in LangChain?</summary>

- No. Since LangChain 1.0 it is legacy, in the `langchain-classic` package, with `RetrievalQA` and `LLMChain`.
- Write the two steps yourself (retrieve, then one model call), or give an agent a search tool (agentic RAG).
- **Stronger answer:** pick 2-step for predictable cost and latency, agentic when the model must decide what and how often to search. Old code keeps running on `langchain-classic` until you migrate it.

</details>

<details class="qa"><summary>What do you need before you can create a grounding repository in AI Launchpad?</summary>

- A resource group with the document grounding label on, and a generic secret with the grounding label for the document store.
- The `grounding_manager` or `genai_manager` role.
- **Stronger answer:** use separate read and write keys for the bucket. The pipeline only needs read.

</details>

## How this page was checked

- **Course files read in full on 21 Nov 2026:**
  - `rag_genaihub.ipynb` (34 cells, with outputs)
  - the *Document Grounding in SAP AI Launchpad* sheet
  - the 14-page *How-To Guide*. It says it was compiled from SAP's documentation and doesn't replace it, so its claims were checked against SAP. Its cost table, third-party estimates, is not used.
- **Read partly:** `policy.pdf` (page 1: a public 27-page health-insurance policy wording, used only as input) and the AeroSense X1 product spec (page 1: a fictional 2-page sample).
- **Not read:** `pyproject.toml` (Drive shows no preview). `invoice.png` is a sample invoice image; no course file uses it.
- **Not copied:** the HANA login written into the course notebook, and the course's bucket name.
- **Installed and checked on 21 Nov 2026**, in a throwaway folder:
  - `langchain-hana` 1.2.0, `hdbcli` 2.30.32, and `sap-ai-sdk-gen` 7.4.1 with `[all]`
  - the LangChain imports fail without the Amazon parts (`botocore`) and work with `[all]`
  - `HanaDB` has `add_documents`, `as_retriever` and `delete(ids, filter)`; `init_llm` defaults to 256 tokens
- **Run:** the split, store and retrieval chain, with in-memory stand-ins for HANA, the embeddings and the model. It returned an answer and the chunks used.
- **Updated on 9 Dec 2026, at your request:** 7.4 now uses LangChain 1.x without the legacy chains.
  - Read that day: LangChain's *v1 migration guide* (legacy chains moved to `langchain-classic`) and its *Retrieval* page (2-step, agentic and hybrid RAG).
  - Run with in-memory stand-ins for HANA, the embeddings and the model: the 2-step code, the course's classic chain, and the agent with `search_policy`. All three answered from the stand-in chunk.
  - Versions: `langchain` 1.5.3 with `langchain-classic` 1.1.0, and what `sap-ai-sdk-gen[all]` 7.5.0 installs (`langchain` 1.4.10, `langchain-classic` 1.0.8).
  - Checked: the SDK's `ChatOpenAI` is a LangChain chat model with tool support, so `create_agent` accepts it.
  - Installed together with no conflicts: `sap-ai-sdk-gen[all]` 7.5.0, `langchain-hana` 1.2.0 and `hdbcli` 2.30.32. `HanaDB` is a LangChain vector store with `as_retriever` and `similarity_search`, the two calls 7.4 makes.
  - **Not run against HANA Cloud or AI Core**: no credentials here. The course notebook ran the same retriever and model calls against both in class (Lecture 17).
- **Not run:** anything against HANA Cloud, AI Core or AI Launchpad.
- **Lecture 15 recording (BT192):** captions 1:48 to 2:10 read in full: the Joule Studio link (7.1) and documents vs data products (7.7). The no-code grounding demo did not happen that day: AI Launchpad returned errors.
  - **Review (8 Dec 2026), at your request:** re-read in full; the trainer's chunk-size rule added to 7.3.
- **Lecture 16 recording (BT193):** captions 0:03 to 0:48 read in full (the whole recording was read to 3:05; 1:40 to 1:58 is a break). The demo ran this time (7.5).
  - **Review (8 Dec 2026), at your request:** re-read in full against this page. Added the trainer's notes on the resource-group parameter, the secret's field mapping and when the pipeline re-indexes (7.5). The 10 frames are already 1,300 wide.
  - 7 frames at 1080p: 6:10, 6:40, 10:10, 22:41, 24:58, 25:58 and 33:04 (7.5). Pixelated: the avatar, the tenant ID, pipeline and document IDs, account and subaccount names, an instance name and an email.
  - Not shown: the AWS CLI and generic-secret screens, which showed key values; those steps are written out instead.
  - Read on 6 Dec 2026: SAP Help, *Grounding* (stores, formats and limits, 7.5), and SAP's tutorial *Create an MCP Server for Enterprise AI Agents* (7.7).
- **Lecture 17 recording (BT194, 5 Dec 2026):** captions 0:00 to 1:35 read in full (the whole recording was read to 3:25; 1:35 to 1:48 is a break): the course notebook run against HANA Cloud (7.4) and the questions on code vs the grounding service (7.7).
  - **Review (8 Dec 2026), at your request:** re-read in full against this page. Added the trainer's notes on HANA versus vector databases (7.1), why a chain (7.4) and images in code versus the service (7.7). The 10 frames are already 1,300 wide.
  - 3 frames at 1080p: 43:20, 1:06:30 and 1:09:20 (7.4). Pixelated: the HANA instance name, instance ID and SQL endpoint, and the avatar.
  - Not shown: the cells and screens with the HANA user, password and host. A database password was reset and said aloud in class; it is not copied here.
  - Left out: a statement on Anthropic embedding models that couldn't be confirmed, and an unchecked price for HANA knowledge graphs.

## Sources

- Mentors Pool course Drive:
  - `rag_genaihub.ipynb` (BT078) and its input `policy.pdf` (BT076)
  - *Document Grounding in SAP AI Launchpad* (BT065)
  - *SAP AI Core, Generative AI Hub & AI Launchpad How-To Guide* (BT087)
  - `docs/AeroSense_X1_Office_Chair_Product_Spec.pdf` (BT053)
- Mentors Pool course, Lecture 15 recording (BT192)
- Mentors Pool course, Lecture 16 recording (BT193)
- Mentors Pool course, Lecture 17 recording (BT194)
- SAP Help, *Service Plans* (SAP AI Core): https://help.sap.com/docs/sap-ai-core/sap-ai-core-service-guide/service-plans
- SAP, *SAP AI Core trial*: https://www.sap.com/products/artificial-intelligence/core-ai-trial.html
- LangChain, *LangChain v1 migration guide*: https://docs.langchain.com/oss/python/migrate/langchain-v1
- LangChain, *Retrieval* (RAG architectures): https://docs.langchain.com/oss/python/langchain/retrieval
- SAP Help, *Roles and Authorizations* (SAP AI Launchpad): https://help.sap.com/docs/ai-launchpad/sap-ai-launchpad/roles-and-authorizations
- SAP Help, *Grounding Management*: https://help.sap.com/docs/ai-launchpad/sap-ai-launchpad/grounding-management
- SAP Help, *Build Your Orchestration Workflow*: https://help.sap.com/docs/ai-launchpad/sap-ai-launchpad/build-your-orchestration-workflow
- SAP Help, *Grounding* (SAP AI Core): https://help.sap.com/docs/sap-ai-core/generative-ai/grounding
- SAP Developer Center, *Create an MCP Server for Enterprise AI Agents*: https://developers.sap.com/tutorials/integration-suite-mcp-server.html

Previous: [Hands-on: Translate text and documents with SAP Translation Hub from Python](tutorial-translation-hub-python.md) · Next: [Tutorial: Use Boosters for Use of SAP AI Core and SAP AI Launchpad](tutorial-ai-core-launchpad-provisioning.md)
