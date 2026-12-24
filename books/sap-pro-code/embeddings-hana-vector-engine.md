# Embeddings and the HANA Cloud vector engine

*How text becomes a vector, which embedding models SAP offers, and how to store, index and search vectors inside SAP HANA Cloud next to your business data. From SQL, from Python and from LangChain, checked against the installed libraries.*

## 10.1 What an embedding is

- **An embedding is a list of numbers that captures meaning.** Texts with similar meaning get vectors that point in similar directions: "broken pallets at goods receipt" lands near "delivery arrived damaged", even with no shared words.
- **Dimensions** is the length of that list: 768 for SAP's in-database models, 1536 or 3072 for OpenAI's.
- **Similarity is a calculation:**

| Measure | HANA function | Best match | Note |
|---|---|---|---|
| Cosine similarity | `COSINE_SIMILARITY` | Highest value: sort `DESC` | Compares direction, ignores length |
| Euclidean distance | `L2DISTANCE` | Lowest value: sort `ASC` | 0 means identical |

- **For unit-length vectors the two agree.** OpenAI's embeddings have length 1, so cosine equals the dot product and both measures give the same ranking (OpenAI). HANA has no separate inner-product function; the vector engine guide lists only these two measures.

```python
# vector_basics.py: cosine similarity, L2 distance and storage, with tiny made-up vectors. Run: python vector_basics.py
import math
import numpy as np

query = np.array([0.9, 0.1, 0.0, 0.4])                 # "delivery arrived damaged" (toy 4-dimensional vectors;
docs = {"broken pallets at goods receipt": np.array([0.8, 0.2, 0.1, 0.5]),   #  real models use 256 to 3072)
        "invoice amount differs from PO":  np.array([0.1, 0.9, 0.3, 0.0]),
        "late delivery, carrier delayed":  np.array([0.7, 0.0, 0.6, 0.2])}

def cosine(a, b): return float(a @ b / (np.linalg.norm(a) * np.linalg.norm(b)))
def l2(a, b): return float(np.linalg.norm(a - b))

print("text                              cosine  L2 (raw)  L2 (normalised)")
unit = lambda v: v / np.linalg.norm(v)
for text, vec in sorted(docs.items(), key=lambda kv: -cosine(query, kv[1])):
    print(f"{text:33} {cosine(query, vec):6.3f}  {l2(query, vec):8.3f}  {l2(unit(query), unit(vec)):15.3f}")

print("For unit-length vectors: cosine == dot product ->", round(cosine(query, docs['broken pallets at goods receipt']), 6),
      "==", round(float(unit(query) @ unit(docs['broken pallets at goods receipt'])), 6))

def real_bytes(d): return 12 + 4 * math.ceil(d / 16) * 16     # SAP Help sizing formulas
def half_bytes(d): return 12 + 2 * math.ceil(d / 32) * 32
chunks = 1_000_000
for dims in (256, 768, 1536, 3072):
    real, half = chunks * real_bytes(dims) / 2**30, chunks * half_bytes(dims) / 2**30
    print(f"{chunks:,} x {dims:4} dims: REAL_VECTOR {real:5.2f} GiB, HALF_VECTOR {half:5.2f} GiB "
          f"(plan about twice that in memory)")
```

```output
text                              cosine  L2 (raw)  L2 (normalised)
broken pallets at goods receipt    0.979     0.200            0.203
late delivery, carrier delayed     0.760     0.671            0.692
invoice amount differs from PO     0.191     1.237            1.272
For unit-length vectors: cosine == dot product -> 0.979379 == 0.979379
1,000,000 x  256 dims: REAL_VECTOR  0.96 GiB, HALF_VECTOR  0.49 GiB (plan about twice that in memory)
1,000,000 x  768 dims: REAL_VECTOR  2.87 GiB, HALF_VECTOR  1.44 GiB (plan about twice that in memory)
1,000,000 x 1536 dims: REAL_VECTOR  5.73 GiB, HALF_VECTOR  2.87 GiB (plan about twice that in memory)
1,000,000 x 3072 dims: REAL_VECTOR 11.46 GiB, HALF_VECTOR  5.73 GiB (plan about twice that in memory)
```

✅ *Verified: run with Python 3.12 and numpy; output as shown (details at the end).*

- **The ranking is the same** whichever column you read, because these vectors are close to unit length.
- **A score is not a probability.** OpenAI: choose a cut-off ("relevant if cosine is above X") from labelled example queries, not by guessing.
- **The memory lines use SAP's own sizing formula** (10.3). They show why dimensions and data type matter at a million chunks.

## 10.2 Embedding models on SAP

| Where | Models | Dimensions | Notes |
|---|---|---|---|
| Generative AI hub | `text-embedding-3-small`, `text-embedding-3-large` | 1536, 3072 (can be shortened) | OpenAI; maximum input 8,192 tokens |
| Generative AI hub | Gemini, Amazon Titan, NVIDIA embedding models (chapter 5) | Model-specific | Check the discovery API for current versions |
| Inside HANA (`VECTOR_EMBEDDING`) | `SAP_NEB.20240715` | 768 | de, en, es, fr, pt; 256 tokens by default, 1,024 at most |
| Inside HANA | `SAP_GXY.20250407` | 768 | de, en, es, fr, it, ja, pt, zh; RoBERTa-based; 512 tokens by default, 1,024 at most |

- **`text-embedding-ada-002`** still appears in SAP's older tutorials. OpenAI ranks it lowest of its three models; 3-large shortened to 256 dimensions still beats it.
- **Shortening:** pass `dimensions` (for example 256 or 1024) to the v3 models. If you cut a vector yourself, normalise it again.
- **Document or query:** HANA's `VECTOR_EMBEDDING` and orchestration's embeddings take a text type. Embed stored texts as `DOCUMENT` and questions as `QUERY`.
- **Token limits:** in HANA, text beyond the model's limit is silently ignored (SAP Help). Split long documents into chunks first (chapter 11).

**Embedding a batch from Python** with the real SDK, against a stand-in:

```python
# sdk_embeddings.py: embed a batch of texts with the real SDK (sap-ai-sdk-gen 7.6.0) against a local stand-in,
# and see what is sent. Run: python sdk_embeddings.py
import json, math, os, threading
from http.server import BaseHTTPRequestHandler, ThreadingHTTPServer

sent = {}
class StandIn(BaseHTTPRequestHandler):          # AI Core + one embedding deployment; returns unit-length dummy vectors
    def send(self, body):
        self.send_response(200); self.send_header("Content-Type", "application/json"); self.end_headers()
        self.wfile.write(json.dumps(body).encode())
    def do_GET(self):
        self.send({"count": 1, "resources": [{"id": "emb1", "deploymentUrl": f"{BASE}/v2/inference/deployments/emb1",
            "configurationId": "c1", "configurationName": "c1", "scenarioId": "foundation-models", "status": "RUNNING",
            "targetStatus": "RUNNING", "createdAt": "2026-11-02T08:00:00Z", "modifiedAt": "2026-11-02T08:00:00Z",
            "details": {"resources": {"backend_details": {"model": {"name": "text-embedding-3-small", "version": "latest"}}}}}]})
    def do_POST(self):
        body = self.rfile.read(int(self.headers["Content-Length"]))
        if self.path.endswith("/oauth/token"):
            return self.send({"access_token": "t1", "expires_in": 7199})
        request = json.loads(body); sent.update(request)
        dims = request.get("dimensions", 1536)
        vector = [1 / math.sqrt(dims)] * dims                       # stand-in values, length 1
        self.send({"object": "list", "model": "text-embedding-3-small", "usage": {"prompt_tokens": 21, "total_tokens": 21},
                   "data": [{"object": "embedding", "index": i, "embedding": vector} for i in range(len(request["input"]))]})
    def log_message(self, *args): pass

server = ThreadingHTTPServer(("127.0.0.1", 0), StandIn)
threading.Thread(target=server.serve_forever, daemon=True).start()
BASE = f"http://127.0.0.1:{server.server_port}"
os.environ["AICORE_SERVICE_KEY"] = json.dumps({"clientid": "demo", "clientsecret": "demo", "url": BASE,
                                               "serviceurls": {"AI_API_URL": BASE}})
os.environ["AICORE_RESOURCE_GROUP"] = "finance-invoice-ai"

from gen_ai_hub.proxy.native.openai import embeddings

texts = ["Pallets for PO 4500012345 arrived broken.",
         "Invoice 5105600123 differs from the PO price.",
         "Carrier delayed delivery to plant 1000."]
result = embeddings.create(model_name="text-embedding-3-small", input=texts, dimensions=256)   # one call, many texts
print("sent:", {k: (f"{len(v)} texts" if k == "input" else v) for k, v in sent.items()})
print("got:", len(result.data), "vectors of length", len(result.data[0].embedding),
      "| norm", round(math.sqrt(sum(x * x for x in result.data[0].embedding)), 6), "| tokens", result.usage.total_tokens)
server.shutdown()
```

```output
sent: {'input': '3 texts', 'model': 'text-embedding-3-small', 'dimensions': 256, 'encoding_format': 'base64'}
got: 3 vectors of length 256 | norm 1.0 | tokens 21
```

✅ *Verified: run with Python 3.12 and sap-ai-sdk-gen 7.6.0 against the local stand-in; output as shown (details at the end).*

- **One call, many texts:** send lists, not one call per chunk. It's faster and uses fewer requests against your rate limit (chapter 5).
- **`dimensions` went through as sent.** The client also asked for `base64`, a compact transfer format, and decoded it into floats for you.

**Through orchestration,** to anonymise personal data before it is embedded (chapter 8):

```python
# Embeddings through orchestration, with personal data anonymised first (chapter 8)
from gen_ai_hub.orchestration_v2 import (
    DPIStandardEntity, EmbeddingsInput, EmbeddingsInputType, EmbeddingsModelConfig, EmbeddingsModelDetails,
    EmbeddingsModelParams, EmbeddingsModuleConfigs, EmbeddingsOrchestrationConfig, MaskingMethod,
    MaskingModuleConfig, MaskingProviderConfig, OrchestrationService, ProfileEntity)

config = EmbeddingsOrchestrationConfig(modules=EmbeddingsModuleConfigs(
    embeddings=EmbeddingsModelConfig(model=EmbeddingsModelDetails(
        name="text-embedding-3-small", params=EmbeddingsModelParams(dimensions=256))),
    masking=MaskingModuleConfig(providers=[MaskingProviderConfig(
        method=MaskingMethod.ANONYMIZATION, entities=[DPIStandardEntity(type=ProfileEntity.PERSON),
                                                      DPIStandardEntity(type=ProfileEntity.EMAIL)])])))
result = OrchestrationService().embed(config=config, input=EmbeddingsInput(
    text=["Anna Kumar reported broken pallets: anna.k@example.com"], type=EmbeddingsInputType.DOCUMENT))
vector = result.final_result.data[0].embedding
print("embedded text:", result.intermediate_results["input_masking"]["data"]["masked_input"])    # a plain dict here
print("vector length:", len(vector))
```

```output
embedded text: ['MASKED_PERSON reported broken pallets: MASKED_EMAIL']
vector length: 256
```

✅ *Verified: run with sap-ai-sdk-gen 7.6.0 against a local stand-in that answers in the format of SAP's own recorded reply. Its masking is a simple pattern and the vector is a dummy (details at the end).*

## 10.3 The vector engine: types, tables, sizing

**The whole flow in HANA:**

```mermaid
flowchart LR
    D["Business text<br/>(PO notes, complaints)"] --> E1["Embedding model<br/>(AI Core or inside HANA)<br/>DOCUMENT mode"] --> V["Column table:<br/>business columns +<br/>REAL_VECTOR column"]
    V --> I["HNSW index"]
    Q["User question"] --> E2["Same model,<br/>QUERY mode"] --> S["SELECT TOP k<br/>ORDER BY COSINE_SIMILARITY<br/>WHERE plant, type ..."]
    I --> S
    S --> R["Top matches<br/>with SAP keys"]
```

| | `REAL_VECTOR(n)` | `HALF_VECTOR(n)` |
|---|---|---|
| Each value | Single precision (4 bytes) | Half precision (2 bytes) |
| Precision (SAP's example) | 0.3 stays 0.3 | 0.3 becomes 0.30004883; 33333 becomes 33344 |
| Dimensions `n` | Optional, 1 to 65,000 | Same |
| Memory per vector | 12 + 4 · ⌈n/16⌉ · 16 bytes | 12 + 2 · ⌈n/32⌉ · 32 bytes |

- **Restrictions:**
  - column tables only (`CREATE COLUMN TABLE`)
  - no `ORDER BY`, `GROUP BY` or comparison on a vector
  - not usable as a partitioning key
- **No implicit conversion.** Build vectors with `TO_REAL_VECTOR` / `TO_HALF_VECTOR`, from text `'[0.1,0.2,0.3]'`, binary, or `ARRAY(...)`.
- **Results come back in binary:** a 4-byte little-endian length, then the values. `TO_NVARCHAR(col)` gives text.
- **Sizing** (SAP Help): 1,536 dimensions take 6,156 bytes, so a million vectors take about 5.7 GiB. Plan total memory at about twice the data.
- **Import and export:** CSV (text form) and Parquet.

```sql
CREATE COLUMN TABLE PO_TEXTS (
  ID INT PRIMARY KEY,
  PLANT NVARCHAR(4),
  DOC_TYPE NVARCHAR(20),
  TEXT NCLOB,
  EMB REAL_VECTOR(256) COMMENT 'text-embedding-3-small, dimensions=256'
);
INSERT INTO PO_TEXTS VALUES (1, '1000', 'complaint', 'Pallets for PO 4500012345 arrived broken.',
                             TO_REAL_VECTOR('[0.0123, -0.0456, ...]'));   -- 256 numbers in reality
```

*Not run: it needs SAP HANA. The syntax follows SAP Help (details at the end).*

## 10.4 Embeddings computed inside HANA

`VECTOR_EMBEDDING` turns text into a vector inside the database. Your code never calls a model.

```sql
-- one value
SELECT VECTOR_EMBEDDING('Pallets arrived broken', 'DOCUMENT', 'SAP_NEB.20240715') FROM DUMMY;

-- a column that fills itself (text in NVARCHAR)
CREATE COLUMN TABLE PO_TEXTS_AUTO (
  ID INT PRIMARY KEY,
  TEXT NVARCHAR(5000),
  EMB REAL_VECTOR GENERATED ALWAYS AS VECTOR_EMBEDDING(TEXT, 'DOCUMENT', 'SAP_NEB.20240715')
);

-- embed existing rows that have no vector yet
CALL CREATE_VECTOR_EMBEDDINGS(
  SCHEMA_NAME => CURRENT_SCHEMA, TABLE_NAME => 'PO_TEXTS', TEXT_COLUMN_NAME => 'TEXT',
  EMBEDDING_COLUMN_NAME => 'EMB', TEXT_TYPE => 'DOCUMENT', MODEL_AND_VERSION => 'SAP_NEB.20240715');

-- search: the question is embedded as QUERY in the same statement
SELECT TOP 5 ID, TEXT FROM PO_TEXTS_AUTO
ORDER BY COSINE_SIMILARITY(VECTOR_EMBEDDING('damaged delivery', 'QUERY', 'SAP_NEB.20240715'), EMB) DESC;
```

*Not run: it needs SAP HANA.*

- **Switch it on first.** The HANA Cloud instance needs the additional feature *Natural Language Processing and Time Series Forecasting*. That also enables the Knowledge Graph Engine.
- **List the models:** `SELECT * FROM NLP_VECTOR_EMBEDDING_MODELS`.
- **Options** (JSON, fifth argument):
  - `execution_params.timeout`, 30,000 ms by default
  - `provider_params.max_token_num`
  - `provider_params.pca_dim_num`: shrinks the vector to 64, 128, 256, 384, 512 or 768 dimensions
- **NCLOB text** can't use a generated column. SAP's course uses a `BEFORE INSERT OR UPDATE` trigger instead.
- **AI Core models from SQL:** with a remote source to the generative AI hub, the same function calls hub models. For example `VECTOR_EMBEDDING(..., 'text-embedding-ada-002.2', MY_GENAI_HUB_REMOTE_SOURCE)`, with `GRANT EXECUTE ON REMOTE SOURCE`.

| | Inside HANA (NLP models) | Generative AI hub models |
|---|---|---|
| Data leaves the database | No | Yes, to AI Core |
| Dimensions | 768 (or smaller with PCA) | Up to 3072 |
| Languages | 5 to 8 | Broad |
| Token limit | 256 to 1,024 | 8,192 (OpenAI) |
| Good for | Short business texts, SQL-only pipelines, strict data residency | Long or multilingual texts, top retrieval quality |

## 10.5 Searching, with business filters

```sql
SELECT TOP 5 ID, TEXT, COSINE_SIMILARITY(EMB, TO_REAL_VECTOR(?)) AS SCORE
FROM PO_TEXTS
WHERE PLANT = '1000' AND DOC_TYPE IN ('complaint', 'claim')     -- ordinary SQL filters
ORDER BY SCORE DESC;
```

*Not run: it needs SAP HANA.*

- **This is HANA's advantage:** vectors sit next to enterprise data, so one statement can mix semantic similarity with plant, company code, release status, dates, or a join to master data. The vector engine guide lists combining vector queries with spatial, graph, JSON and SQLScript.
- **Results that come back NULL** (SAP Help, *Limitations*):
  - similarity is computed in single precision
  - an overflow returns NULL
  - so does a cosine with an all-zero vector
  - filter out empty or failed embeddings before storing them

## 10.6 Vector indexes (HNSW)

- **Without an index,** search time grows with the number of vectors. **With an HNSW index** it stays fast, but becomes **approximate**: results may differ slightly from an exact search.

```sql
CREATE HNSW VECTOR INDEX PO_TEXTS_COS ON PO_TEXTS (EMB)
  SIMILARITY FUNCTION COSINE_SIMILARITY
  BUILD CONFIGURATION '{"M": 64, "efConstruction": 128}'
  SEARCH CONFIGURATION '{"efSearch": 256}'
  ONLINE;

-- exact search for comparison (or to check recall)
SELECT TOP 5 ID, COSINE_SIMILARITY(EMB, TO_REAL_VECTOR(?)) AS SCORE
FROM PO_TEXTS ORDER BY SCORE DESC WITH HINT (NO_VECTOR_INDEX);
```

*Not run: it needs SAP HANA.*

| Setting | Meaning | Default | Range |
|---|---|---|---|
| `M` | Neighbours per graph node | 64 | 4 to 1,000 |
| `efConstruction` | Candidates while building | 128 | 1 to 100,000 |
| `efSearch` | Candidates while searching; keep it larger than your `k` | 256 | 1 to 100,000 |

- **`ONLINE`** builds under a shared lock, so the table stays usable. SAP strongly recommends it; without it the table is locked exclusively.
- **One index per similarity function per column.** The query must use the same function and sort direction to use the index. The optimizer may still skip it, and `WITH HINT (VECTOR_INDEX)` asks for it.
- **Size:** usually under 100 bytes per vector. For 768 dimensions, under 5% of the column.
- **Degenerate vectors are left out of the index,** so NULL behaviour can differ from exact search.

## 10.7 From Python

**With hdbcli and plain SQL:**

```python
# Connect, load in batches, search with a filter (needs a HANA Cloud instance)
import os
from hdbcli import dbapi

conn = dbapi.connect(address=os.environ["HANA_HOST"], port=443,           # HANA Cloud always uses port 443
                     user=os.environ["HANA_USER"], password=os.environ["HANA_PASSWORD"])   # never in code
cursor = conn.cursor()
cursor.execute("""CREATE COLUMN TABLE PO_TEXTS (ID INT PRIMARY KEY, PLANT NVARCHAR(4), TEXT NCLOB,
                  EMB REAL_VECTOR(256) COMMENT 'text-embedding-3-small, dimensions=256')""")

rows = [(1, "1000", "Pallets for PO 4500012345 arrived broken.", str(vectors[0])),   # vectors: from the SDK,
        (2, "1000", "Carrier delayed delivery to plant 1000.", str(vectors[1]))]     # e.g. sdk_embeddings.py
cursor.executemany("INSERT INTO PO_TEXTS VALUES (?, ?, ?, TO_REAL_VECTOR(?))", rows)  # autocommit is on by default

cursor.execute("""SELECT TOP 5 ID, TEXT, COSINE_SIMILARITY(EMB, TO_REAL_VECTOR(?)) AS SCORE
                  FROM PO_TEXTS WHERE PLANT = ? ORDER BY SCORE DESC""", (str(query_vector), "1000"))
for row in cursor.fetchall():
    print(row)
```

```output
(1, 'Pallets for PO 4500012345 arrived broken.', 0.9793791770935059)
(2, 'Carrier delayed delivery to plant 1000.', 0.76023930311203)
```

✅ *Verified: SQLite ran this SQL in HANA's place, with `TO_REAL_VECTOR` and `COSINE_SIMILARITY` rewritten in Python. The vectors are the toy ones from 10.1, so the scores match 10.1 (details at the end).*

- **Connection:**
  - HANA Cloud listens on port 443
  - certificate validation is on by default
  - `encrypt=True` is only needed for clients 2.5 and older (SAP Help), though SAP's tutorials still set it
  - **autocommit is on by default** in the Python driver
- **Bind values; never format them into SQL.** SAP's own tutorial builds its search SQL with `.format(...)`, an injection risk. Use `?` parameters, as above.
- **Loading fast:**
  - `executemany` with `TO_REAL_VECTOR(?)` and text vectors works
  - binary vectors are more compact: `struct.pack("<I%sf" % len(v), len(v), *v)`, inserted without a constructor
  - langchain-hana sends binary

**With langchain-hana (1.2.0).** `HanaDB` is a LangChain vector store over a HANA table. To see what it actually does, the script runs it against a fake connection that records every SQL statement:

```python
# hana_sql_trace.py: the SQL that langchain-hana 1.2.0 runs, recorded with a fake connection (no database).
# Run: python hana_sql_trace.py
import re
from langchain_core.embeddings import Embeddings
from langchain_hana import HanaDB

statements, tables = [], {}
class RecordingCursor:                          # answers HanaDB's catalogue checks, records everything else
    def __init__(self): self.rows = None
    def execute(self, sql, params=None):
        flat, self.rows = " ".join(sql.split()), None
        upper = flat.upper()
        if "SYS.DATA_TYPES" in upper:
            self.rows = [("REAL_VECTOR",), ("HALF_VECTOR",), ("NCLOB",), ("NVARCHAR",)]
        elif "SYS.TABLES" in upper:
            self.rows = [(1 if params[0] in tables else 0,)]
        elif "SYS.TABLE_COLUMNS" in upper:
            columns = tables.get(params[0], {})
            self.rows = [(columns[params[1]], 0)] if params[1] in columns else []
        else:
            statements.append((flat, params))
            if upper.startswith("CREATE TABLE"):
                name = re.search(r'CREATE TABLE "?(\w+)"?', flat).group(1)
                tables[name] = dict(re.findall(r'"(\w+)" (\w+)', flat))
            if upper.startswith("SELECT"):
                self.rows = []
    def executemany(self, sql, rows):
        statements.append((" ".join(sql.split()), f"{len(list(rows))} row(s), vector sent as binary"))
    def has_result_set(self): return self.rows is not None
    def fetchall(self): return self.rows or []
    def fetchone(self): return self.rows[0] if self.rows else None
    def close(self): pass
class FakeConnection:
    def cursor(self): return RecordingCursor()
    def commit(self): pass
class DummyEmbeddings(Embeddings):              # real code: an SAP embedding model (sdk_embeddings.py) or internal ones
    def embed_documents(self, texts): return [[0.1, 0.2, 0.3] for _ in texts]
    def embed_query(self, text): return [0.1, 0.2, 0.3]

try:                                            # extra filter columns must exist: HanaDB only creates three columns
    HanaDB(connection=FakeConnection(), embedding=DummyEmbeddings(), table_name="NEW_TEXTS",
           specific_metadata_columns=["PLANT"])
except AttributeError as error:
    print("Without your own table:", error)
statements.clear()

tables["PO_TEXTS"] = {"VEC_TEXT": "NCLOB", "VEC_META": "NCLOB", "VEC_VECTOR": "REAL_VECTOR", "PLANT": "NVARCHAR"}
store = HanaDB(connection=FakeConnection(), embedding=DummyEmbeddings(), table_name="PO_TEXTS",
               specific_metadata_columns=["PLANT"])          # PLANT: a real column; other metadata stays JSON
store.add_texts(["Pallets for PO 4500012345 arrived broken."], metadatas=[{"PLANT": "1000", "doc_type": "complaint"}])
store.similarity_search("damaged delivery", k=3, filter={"PLANT": "1000", "doc_type": {"$in": ["complaint", "claim"]}})
store.create_hnsw_index(m=64, ef_construction=128, ef_search=200)
for sql, params in statements:
    print("\n" + sql, "\n   parameters:", params)
```

```output
Without your own table: Column PLANT does not exist

INSERT INTO "PO_TEXTS" ("VEC_TEXT", "VEC_META", "VEC_VECTOR", "PLANT") VALUES (?, ?, ?, ?); 
   parameters: 1 row(s), vector sent as binary

SELECT TOP 3 "VEC_TEXT", "VEC_META", "VEC_VECTOR", COSINE_SIMILARITY("VEC_VECTOR", TO_REAL_VECTOR('[0.1, 0.2, 0.3]')) AS SCORE FROM "PO_TEXTS" WHERE ("PLANT" = TO_NVARCHAR(?)) AND (JSON_VALUE(VEC_META, '$.doc_type') IN (TO_NVARCHAR(?), TO_NVARCHAR(?))) order by SCORE DESC 
   parameters: ('1000', 'complaint', 'claim')

CREATE HNSW VECTOR INDEX PO_TEXTS_COSINE_SIMILARITY_idx ON "PO_TEXTS" ("VEC_VECTOR") SIMILARITY FUNCTION COSINE_SIMILARITY BUILD CONFIGURATION '{"M": 64, "efConstruction": 128}' SEARCH CONFIGURATION '{"efSearch": 200}' ONLINE 
   parameters: None
```

✅ *Verified: run with Python 3.12, langchain-hana 1.2.0 and hdbcli 2.31.22 against a recording fake connection; output as shown (details at the end).*

- **The search is the SQL from 10.5,** built for you. `PLANT`, listed in `specific_metadata_columns`, is filtered as a real column; other metadata (`doc_type`) is read from JSON with `JSON_VALUE`.
- **Extra filter columns must already exist.** `HanaDB` creates only its three columns (`VEC_TEXT`, `VEC_META`, `VEC_VECTOR`), so create the table yourself when you want real columns such as `PLANT`. Extra columns must allow NULL.
- **The index defaults come from the database** when you pass nothing (10.6). LangChain's docs list `ef_search=200` and an index name `<TABLE>_idx`, but the 1.2.0 code leaves the defaults to HANA and names the index `<TABLE>_<FUNCTION>_idx`, as the output shows.
- **Filters:**
  - `$eq`, `$ne`, `$gt`, `$gte`, `$lt`, `$lte`
  - `$in`, `$nin`, `$between`
  - `$like`: case-sensitive
  - `$contains`: whole words
  - `$and`, `$or`

**Embeddings, varied results and re-ranking, all inside HANA:**

```python
# Embeddings, MMR and reranking inside HANA (needs HANA Cloud with NLP enabled)
from langchain_hana import HanaDB, HanaInternalEmbeddings

store = HanaDB(connection=conn, table_name="PO_TEXTS_INTERNAL",
               embedding=HanaInternalEmbeddings(internal_embedding_model_id="SAP_NEB.20240715"))
store.add_texts(["Pallets for PO 4500012345 arrived broken.", "Invoice 5105600123 differs from the PO price."],
                metadatas=[{"plant": "1000", "doc_type": "complaint"}, {"plant": "1000", "doc_type": "invoice"}])

hits = store.max_marginal_relevance_search("damaged delivery", k=3, fetch_k=20,     # varied, not near-duplicates
                                           filter={"plant": "1000", "doc_type": {"$in": ["complaint", "claim"]}})
ranked = store.similarity_search_with_score("damaged delivery", k=20,               # vector search, then a
                                            rerank_config={"query": "damaged delivery", # cross-encoder re-sorts
                                                           "model_id": "SAP_CER.20250701", "top_n": 3})
```

**The SQL these calls send,** recorded the same way as above:

```output
SELECT COUNT(TO_NVARCHAR(VECTOR_EMBEDDING(?, 'QUERY', ?))) AS "CNT" FROM sys.DUMMY; 
   parameters: ('test', 'SAP_NEB.20240715')

CREATE TABLE "PO_TEXTS_INTERNAL"("VEC_TEXT" NCLOB, "VEC_META" NCLOB, "VEC_VECTOR" REAL_VECTOR ); 
   parameters: None

INSERT INTO "PO_TEXTS_INTERNAL" ("VEC_TEXT", "VEC_META", "VEC_VECTOR") VALUES (?, ?, VECTOR_EMBEDDING(?, 'DOCUMENT', ?) ); 
   parameters: 2 rows, the first: ('Pallets for PO 4500012345 arrived broken.', '{"plant": "1000", "doc_type": "complaint"}', 'Pallets for PO 4500012345 arrived broken.', 'SAP_NEB.20240715')

SELECT VECTOR_EMBEDDING(?, 'QUERY', ?) FROM sys.DUMMY; 
   parameters: ('damaged delivery', 'SAP_NEB.20240715')

SELECT TOP 20 "VEC_TEXT", "VEC_META", "VEC_VECTOR", COSINE_SIMILARITY("VEC_VECTOR", TO_REAL_VECTOR('[0.5, 0.25, 0.125]')) AS SCORE FROM "PO_TEXTS_INTERNAL" WHERE (JSON_VALUE(VEC_META, '$.plant') = TO_NVARCHAR(?)) AND (JSON_VALUE(VEC_META, '$.doc_type') IN (TO_NVARCHAR(?), TO_NVARCHAR(?))) order by SCORE DESC 
   parameters: ('1000', 'complaint', 'claim')

SELECT CROSS_ENCODE('test', 'test', ?) OVER() FROM SYS.DUMMY 
   parameters: ('SAP_CER.20250701',)

SELECT TOP 3 "VEC_TEXT", "VEC_META", "VEC_VECTOR", CROSS_ENCODE(TO_NVARCHAR("VEC_TEXT"), ?, ?) OVER() AS SCORE FROM ( SELECT TOP 20 "VEC_TEXT", "VEC_META", "VEC_VECTOR", COSINE_SIMILARITY("VEC_VECTOR", VECTOR_EMBEDDING(?, 'QUERY', ?)) AS SCORE FROM "PO_TEXTS_INTERNAL" order by SCORE DESC ) ORDER BY SCORE DESC 
   parameters: ('damaged delivery', 'SAP_CER.20250701', 'damaged delivery', 'SAP_NEB.20240715')
```

✅ *Verified: run with langchain-hana 1.2.0 against the recording connection. HANA's models can't run here, so this shows the SQL, not search results (details at the end).*

- **HANA makes the vectors:** `VECTOR_EMBEDDING` with `DOCUMENT` on insert and `QUERY` on search. Only the MMR search fetches the question's vector, because langchain-hana picks the varied results in Python.
- **Test calls:** `HanaDB` tries the embedding model when it is created, so a wrong name or missing NLP fails at once. It also tries the reranker before every reranked search, which costs one more call each time.
- **`max_marginal_relevance_search`** fetches `fetch_k` candidates, then picks `k` that are relevant but not near-duplicates.
- **`rerank_config`** re-sorts results with HANA's cross-encoder (`CROSS_ENCODE`, which needs NLP enabled). It's slower but more precise; use it on the top 20, not the whole table.
- The package also has `HanaReranker`, a self-query translator, and knowledge-graph classes (`HanaRdfGraph`).

## 10.8 Choosing and running in production

| Decision | Recommendation |
|---|---|
| Model | Start with `text-embedding-3-small` or an in-database model; compare on your own questions (chapter 12) |
| Dimensions | 256 to 1024 is often enough with the v3 models; fewer dimensions mean less memory and faster search |
| Data type | `HALF_VECTOR` halves memory; test that retrieval quality holds |
| One model per column | **Never mix models in one column.** Vectors from different models aren't comparable |
| Model changes | Re-embed everything into a new column or table, test, then switch; record the model in a column comment or metadata |
| Index | HNSW with `ONLINE`; check recall against `NO_VECTOR_INDEX` on a sample |
| Data residency | Internal HANA models keep text in the database; hub models send it to AI Core, so mask personal data via orchestration if needed |

## 10.9 Added by Claude, not from the sources

- **Embed what users will search for.** Index the purchase-order text plus its key fields ("PO 4500012345, vendor 100045, plant 1000: pallets broken"), not raw text alone. Business identifiers make vectors and filters work together.
- **Keep the source key with every vector** (PO number, document ID, item). Answers must link back to the SAP record, and deletions in the source must delete the vector.
- **Store a content hash.** Re-embed only rows whose text changed; `CREATE_VECTOR_EMBEDDINGS` already skips rows that have a vector.
- **Measure before tuning.** Keep 30 to 50 real questions with known right answers and track how many are found in the top 5 (recall@5) when changing model, dimensions, data type or index settings.

## 10.10 Interview corner

**What interviewers listen for:** cosine versus L2, model and dimension trade-offs, why vectors in HANA beat a separate store for SAP data, approximate indexes, and safe Python access.

### 🟢 Basic

<details class="qa"><summary>What is an embedding and how do you compare two?</summary>

- A vector of numbers representing meaning; similar texts give similar vectors.
- Cosine similarity (higher is closer) or Euclidean distance (lower is closer).
- *Stronger answer:* for unit-length vectors they rank identically; scores need a cut-off chosen from labelled examples.

</details>

<details class="qa"><summary>How do you store and search vectors in SAP HANA Cloud?</summary>

- A `REAL_VECTOR` or `HALF_VECTOR` column in a column table, filled with `TO_REAL_VECTOR`.
- `SELECT TOP k ... ORDER BY COSINE_SIMILARITY(col, TO_REAL_VECTOR(?)) DESC`.
- *Stronger answer:* add an HNSW index for speed, and normal SQL filters for business context.

</details>

### 🟡 Intermediate

<details class="qa"><summary>Internal VECTOR_EMBEDDING or an AI Core embedding model?</summary>

- Internal: no data leaves HANA, SQL-only, 768 dimensions, limited languages and tokens.
- AI Core: higher quality and longer inputs, but data goes to AI Core and calls are metered.
- *Stronger answer:* decide on residency and quality with a test set; you can also call hub models from SQL through a remote source.

</details>

<details class="qa"><summary>Your search got faster after adding an index, but results changed. Why?</summary>

- HNSW is approximate; it trades a little accuracy for speed.
- Compare with `WITH HINT (NO_VECTOR_INDEX)` on sample queries; raise `efSearch` (keep it above k) if recall drops.
- *Stronger answer:* track recall@k over a fixed question set after every index or model change.

</details>

### 🔴 Senior

<details class="qa"><summary>Design semantic search over 5 million supplier documents for 40 plants.</summary>

- Chunk and embed once (batch jobs, chapter 7), `HALF_VECTOR` or reduced dimensions to fit memory, sizing with SAP's formula and the 2x rule.
- Plant, document type and date as real columns for filtering; HNSW cosine index built `ONLINE`.
- Model name recorded; re-embedding plan for model changes; content hashes for incremental updates.
- Recall checks against exact search; authorisation filters per user.
- *Stronger answer:* filters by the user's plants in SQL, so search never returns documents the user may not see.

</details>

> [!TIP]
> **🧩 Design question:** Purchasers want to find past supplier complaints similar to a new one, only within their own plants, in English and German. Choose the embedding route, the table design, the index settings and how you would prove the search is good enough.

## Cheat sheet

| Need | SQL or Python |
|---|---|
| Vector column | `EMB REAL_VECTOR(256)` (or `HALF_VECTOR`) in a column table |
| Insert | `TO_REAL_VECTOR('[...]')`, `TO_REAL_VECTOR(?)`, or binary `struct.pack("<I%sf", ...)` |
| Search | `SELECT TOP k ... ORDER BY COSINE_SIMILARITY(EMB, TO_REAL_VECTOR(?)) DESC` |
| Exact search | `WITH HINT (NO_VECTOR_INDEX)` |
| Index | `CREATE HNSW VECTOR INDEX ... SIMILARITY FUNCTION COSINE_SIMILARITY ... ONLINE` |
| In-database embedding | `VECTOR_EMBEDDING(text, 'DOCUMENT'/'QUERY', 'SAP_NEB.20240715')` |
| Bulk embed | `CALL CREATE_VECTOR_EMBEDDINGS(...)` |
| Python batch embed | `embeddings.create(model_name=..., input=[...], dimensions=256)` |
| LangChain store | `HanaDB(connection, embedding, table_name, specific_metadata_columns=[...])` |
| Size | REAL: 12 + 4·⌈n/16⌉·16 bytes per vector; plan 2x memory |

## Recap

- Embeddings turn meaning into vectors; cosine and L2 rank unit vectors the same way.
- SAP offers hub models (OpenAI, Gemini, Amazon, NVIDIA) and 768-dimension models inside HANA.
- HANA stores vectors in `REAL_VECTOR` or `HALF_VECTOR` columns next to business data; build them explicitly.
- `VECTOR_EMBEDDING` embeds inside the database; a remote source can call hub models from SQL.
- HNSW indexes make search fast but approximate; build them `ONLINE` and check recall.
- In Python: bind parameters, batch inserts, and create your own table when using extra filter columns in langchain-hana.

## Practice

1. Change `vector_basics.py` to normalise all vectors first and print cosine and dot product side by side. When do they differ?
2. In `sdk_embeddings.py`, send 300 texts in batches of 100. How many requests reach the stand-in?
3. Add `delete(filter={"PLANT": "1000"})` to `hana_sql_trace.py`. What SQL does langchain-hana run?
4. If you have HANA Cloud: create `PO_TEXTS`, load 1,000 rows, and compare top-5 results with and without `NO_VECTOR_INDEX`.

## How this chapter was checked

- **Read in full on 19 Dec 2026:**
  - SAP Help, *SAP HANA Cloud Vector Engine Guide* (QRC 3/2026):
    - introduction, data types, constructing and serializing, creating tables, inserting, binary format, sizing
    - similarity measures, searches, limitations
    - creating indexes, `CREATE VECTOR INDEX`, index examples
    - text embeddings with NLP, `VECTOR_EMBEDDING`, using it
  - SAP Help, *SAP HANA Cloud Administration Guide*, *Additional Features*
  - SAP HANA Client Interface (2.31): *Python Application Programming*, connecting, connection properties, *Cursor*
  - LangChain, *SAP HANA Cloud Vector Engine*; PyPI and GitHub for `langchain-hana` 1.2.0
  - SAP Learning, *Using the SAP HANA Cloud vector engine in data modeling*
  - SAP Developer Center, *Retrieval Augmented Generation using generative-ai-hub-sdk and HANA vector search* (2024)
  - SAP Community, *Practical introduction to SAP HANA Cloud Vector Engine* (2024)
  - OpenAI, *Embeddings* guide
- **Read partly:** SAP's demo video *Run semantic search on data with the SAP HANA Cloud Vector Engine* (description and still only).
- **Not read:** the SAP Learning lesson at `hc-vector-sqlta` (the page returns 404); individual function reference pages.
- **Installed and inspected:** `langchain-hana` 1.2.0 and `hdbcli` 2.31.22 (with your approval). The HanaDB code was read for SQL generation, filters, binary vectors and index defaults.
- **Run with Python 3.12:**
  - `vector_basics.py`
  - `sdk_embeddings.py`, with sap-ai-sdk-gen 7.6.0 against a stand-in
  - `hana_sql_trace.py`, with langchain-hana against a recording fake connection
  - outputs as shown
- **Run against local stand-ins (22 Dec 2026):** the three blocks in 10.2 and 10.7 that need SAP systems. Their code is unchanged except for the first comments and two prints in 10.2.
  - **10.2, orchestration:** the stand-in answers in the format of a request and reply that SAP recorded for its Java SDK's tests. SAP Help shows no response example. The SDK sent the text unmasked: masking happens in SAP's service.
  - **10.7, `hdbcli`:** SQLite ran the block's own SQL. Only `COLUMN`, `COMMENT`, `REAL_VECTOR(256)` and `TOP 5` were translated. The rows are the driver's own row class.
  - **10.7, in-database models:** the recording connection of `hana_sql_trace.py`, extended to answer the model checks and to return a short dummy vector for the question.
  - Also tested: when langchain-hana makes its test calls, and that a failing model stops `HanaDB` from being created.
- **Checked, not run:** the SQL blocks in 10.3 to 10.6 follow SAP Help's syntax but were not executed (no HANA instance here).
- **Differences in the material, handled above:**
  - two sizing formulas (SAP Help: 12 + …; SAP's course: 8 + …), Help used
  - LangChain's index defaults and index name versus the 1.2.0 code
  - `efSearch` 200 in an example against a default of 256
  - the tutorial's old SDK, models and `.format` SQL
  - a 2024 blog saying embeddings must be made outside HANA (no longer true)
  - hint syntax shown with and without brackets

## Sources and further reading

**SAP Help**
- *SAP HANA Cloud Vector Engine Guide*: https://help.sap.com/docs/hana-cloud-database/sap-hana-cloud-sap-hana-database-vector-engine-guide/introduction
- *REAL_VECTOR and HALF_VECTOR Data Types*: https://help.sap.com/docs/hana-cloud-database/sap-hana-cloud-sap-hana-database-vector-engine-guide/real-vector-and-half-vector-data-types
- *Memory Consumption and Sizing Considerations*: https://help.sap.com/docs/hana-cloud-database/sap-hana-cloud-sap-hana-database-vector-engine-guide/memory-consumption-and-sizing-considerations
- *CREATE VECTOR INDEX Statement*: https://help.sap.com/docs/hana-cloud-database/sap-hana-cloud-sap-hana-database-vector-engine-guide/create-vector-index-statement-data-definition
- *VECTOR_EMBEDDING Function*: https://help.sap.com/docs/hana-cloud-database/sap-hana-cloud-sap-hana-database-vector-engine-guide/vector-embedding-function-vector
- *Python Application Programming* (HANA client): https://help.sap.com/docs/SAP_HANA_CLIENT/f1b440ded6144a54ada97ff95dac7adf/f3b8fabf34324302b123297cdbe710f0.html

**Python, courses, community**
- LangChain, *SAP HANA Cloud Vector Engine*: https://docs.langchain.com/oss/python/integrations/vectorstores/sap_hanavector
- GitHub, *langchain-integration-for-sap-hana-cloud*: https://github.com/SAP/langchain-integration-for-sap-hana-cloud
- SAP Learning, *Using the SAP HANA Cloud vector engine in data modeling*: https://learning.sap.com/courses/ai-powered-data-modeling-with-sap-hana-cloud/using-the-sap-hana-cloud-vector-engine-in-data-modeling_a4c0032d-b11e-4319-8faf-361b6d52c439
- SAP Community, *Practical introduction to SAP HANA Cloud Vector Engine*: https://community.sap.com/t5/artificial-intelligence-blogs-posts/practical-introduction-to-sap-hana-cloud-vector-engine/ba-p/13659491
- OpenAI, *Embeddings*: https://developers.openai.com/api/docs/guides/embeddings
- GitHub, SAP Cloud SDK for AI (Java), recorded embeddings request and reply: https://github.com/SAP/ai-sdk-java/tree/main/orchestration/src/test/resources

**Watch**
- SAP, *Run semantic search on data with the SAP HANA Cloud Vector Engine* (2 min 33 s): https://www.sap.com/assetdetail/2026/02/96697f1f-417f-0010-bca6-c68f7e60039b.html

Previous: [Structured output and tool calling](structured-output-tool-calling.md) · Next: [RAG end to end](rag-end-to-end.md)
