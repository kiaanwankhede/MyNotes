# Structured output and tool calling

*How to get answers your code can trust (typed JSON that matches a schema) and how to let a model use your functions safely. Both are shown through orchestration, the native SDK and LangChain, with a purchase-order assistant as the running example, checked against the installed SDK.*

## 9.1 Why plain text breaks programs

- **Code needs fields, not prose.** "The PO is mostly delivered, I think 40 pieces are open" can't be posted to a workflow, compared or stored.
- **Asking nicely isn't enough.** "Answer in JSON" can still yield extra text, missing keys or invented values.
- **Three levels of control:**

| Level | You get | Guarantee |
|---|---|---|
| Free text | Prose | None |
| JSON mode (`json_object`) | Valid JSON | Only that it parses; your schema isn't checked. OpenAI: the word "JSON" must appear in the prompt, or the request errors |
| Structured output (`json_schema`, strict) | JSON that matches your schema | Required fields and enums follow the schema for completed, non-refused answers (OpenAI) |

- **Tool calling** goes one step further. The model doesn't answer; it asks *your code* to run a function with typed arguments. SAP Help calls both "structured outputs": function calling for tools, and a JSON response format for answers.
- **OpenAI's guidance:** use tools to connect the model to your functions and data, and `response_format` to shape the answer to the user.

> [!WARNING]
> **⚠️ A valid shape is not a true answer**
> - OpenAI: if the input doesn't fit the schema, the model may invent values to fill it.
> - Tell it what to return when data is missing (for example `"status": "not found"`), and check business rules in code.

## 9.2 Writing a schema the model must follow

OpenAI's strict mode accepts a subset of JSON Schema. Orchestration passes it to the model, and SAP Help sends you to the provider's documentation for which models support it.

| Rule (OpenAI, strict mode) | Why it matters |
|---|---|
| The root is an `object` | No top-level arrays or unions |
| **Every property is in `required`** | Optional means "required, but may be null": `"type": ["string", "null"]` |
| `"additionalProperties": false` on every object | No surprise keys |
| Supported: string, number, integer, boolean, object, array, enum, anyOf; `pattern`, `format` (date, email, uuid…), min/max, minItems/maxItems | Use enums for fixed choices, `pattern` for SAP number formats |
| Not supported: `allOf`, `not`, `if`/`then`/`else`, `dependentRequired` | Keep schemas simple |
| Limits: 5,000 properties, 10 levels of nesting, 1,000 enum values | Big master-data lists don't belong in a schema |

**Let Pydantic write the schema.** A Pydantic model gives you the schema and the validator from one definition ([LangChain, chapter 3](../langchain/03-data-instead-of-text.md) covers it in depth):
- `ConfigDict(extra="forbid")` produces `additionalProperties: false`
- `Literal[...]` produces an enum
- `Optional[X]` without a default produces a required key that allows null

> [!WARNING]
> **⚠️ The SDK's `@function_tool` decorator doesn't produce strict-ready schemas**
> - It builds the tool schema from type hints. In 7.6.0 it maps `int` to "number", drops `Literal` choices, writes `Optional` as `nullable` (not JSON Schema), and leaves parameters with defaults out of `required`, even with `strict=True`. Tested:

```python
# decorator_schema.py: what the SDK's @function_tool builds from type hints (sap-ai-sdk-gen 7.6.0),
# checked against OpenAI's strict rules. Run: python decorator_schema.py
import json
from typing import Literal, Optional
from pydantic import BaseModel, ConfigDict
from gen_ai_hub.orchestration_v2 import function_tool

@function_tool(strict=True)
def get_po_items(po_number: str, item: int, plant: Optional[str] = None, view: Literal["header", "items"] = "header") -> dict:
    """Return the items of an SAP purchase order."""
    return {}

params = get_po_items.function.parameters
print(json.dumps(params["properties"]))
print("required:", params["required"])
problems = []
if params["properties"]["item"]["type"] != "integer":
    problems.append("int became 'number', so 2.5 is a valid item")
if "enum" not in params["properties"]["view"]:
    problems.append("Literal lost its choices")
if any("nullable" in p for p in params["properties"].values()):
    problems.append("Optional uses 'nullable', which is not JSON Schema; strict wants type ['string', 'null']")
if set(params["required"]) != set(params["properties"]):
    problems.append("strict needs every property in 'required'")
print("\n".join("problem: " + p for p in problems))

class POItemsArgs(BaseModel):                     # the fix: a Pydantic model as the contract
    model_config = ConfigDict(extra="forbid")      # -> additionalProperties: false
    po_number: str
    item: int
    plant: Optional[str]                           # no default: the key is required, null is allowed
    view: Literal["header", "items"]

fixed = POItemsArgs.model_json_schema()
print("fixed:", json.dumps({k: {a: b for a, b in v.items() if a != "title"} for k, v in fixed["properties"].items()}))
print("required:", fixed["required"], "| additionalProperties:", fixed["additionalProperties"])
```

```output
{"po_number": {"type": "string"}, "item": {"type": "number"}, "plant": {"type": "string", "nullable": true}, "view": {"type": "string"}}
required: ['po_number', 'item']
problem: int became 'number', so 2.5 is a valid item
problem: Literal lost its choices
problem: Optional uses 'nullable', which is not JSON Schema; strict wants type ['string', 'null']
problem: strict needs every property in 'required'
fixed: {"po_number": {"type": "string"}, "item": {"type": "integer"}, "plant": {"anyOf": [{"type": "string"}, {"type": "null"}]}, "view": {"enum": ["header", "items"], "type": "string"}}
required: ['po_number', 'item', 'plant', 'view'] | additionalProperties: False
```

✅ *Verified: run with Python 3.12 and sap-ai-sdk-gen 7.6.0; output as shown (details at the end).*

- **Use a Pydantic model's `model_json_schema()` as the tool's `parameters`** (9.4), and validate the arguments with the same model before you run anything.

## 9.3 Structured output

**Through orchestration.** Set `response_format` on the template:
- `ResponseFormatText()`
- `ResponseFormatJsonObject()`, where the prompt must mention JSON
- `ResponseFormatJsonSchema(json_schema=JSONResponseSchema(name=..., schema=..., strict=True))`

In the SDK:
- `name` must use letters, digits, `_` or `-`, at most 64 characters
- `strict` defaults to `False`, so set it

**Through the native SDK.** `chat.completions.parse` takes a Pydantic class and returns an instance of it. There are three outcomes to handle: a parsed answer, a **refusal** (`message.refusal`), and an answer **cut off** at the token limit. The script tests all three against a stand-in:

```python
# native_parse.py: typed answers with the native OpenAI client (sap-ai-sdk-gen 7.6.0) and the three
# outcomes to handle: parsed, refused, cut off. Runs against a local stand-in. Run: python native_parse.py
import json, os, threading
from http.server import BaseHTTPRequestHandler, ThreadingHTTPServer
from typing import Literal
from pydantic import BaseModel, ConfigDict

REPLIES = {"parsed": ({"content": '{"vendor": "100045", "category": "delivery", "urgent": true}'}, "stop"),
           "refused": ({"content": None, "refusal": "I can't help with that request."}, "stop"),
           "cut off": ({"content": '{"vendor": "1000'}, "length")}
class StandIn(BaseHTTPRequestHandler):           # AI Core + one gpt-4o-mini deployment, scripted replies
    def send(self, body):
        self.send_response(200); self.send_header("Content-Type", "application/json"); self.end_headers()
        self.wfile.write(json.dumps(body).encode())
    def do_GET(self):
        self.send({"count": 1, "resources": [{"id": "d1", "deploymentUrl": f"{BASE}/v2/inference/deployments/d1",
            "configurationId": "c1", "configurationName": "c1", "scenarioId": "foundation-models", "status": "RUNNING",
            "targetStatus": "RUNNING", "createdAt": "2026-11-02T08:00:00Z", "modifiedAt": "2026-11-02T08:00:00Z",
            "details": {"resources": {"backend_details": {"model": {"name": "gpt-4o-mini", "version": "latest"}}}}}]})
    def do_POST(self):
        body = self.rfile.read(int(self.headers["Content-Length"]))
        if self.path.endswith("/oauth/token"):
            return self.send({"access_token": "t1", "expires_in": 7199})
        message, finish = REPLIES[json.loads(body)["messages"][-1]["content"]]
        self.send({"id": "c", "object": "chat.completion", "created": 0, "model": "gpt-4o-mini",
                   "usage": {"prompt_tokens": 30, "completion_tokens": 12, "total_tokens": 42},
                   "choices": [{"index": 0, "finish_reason": finish, "message": {"role": "assistant", **message}}]})
    def log_message(self, *args): pass

server = ThreadingHTTPServer(("127.0.0.1", 0), StandIn)
threading.Thread(target=server.serve_forever, daemon=True).start()
BASE = f"http://127.0.0.1:{server.server_port}"
os.environ["AICORE_SERVICE_KEY"] = json.dumps({"clientid": "demo", "clientsecret": "demo", "url": BASE,
                                               "serviceurls": {"AI_API_URL": BASE}})
os.environ["AICORE_RESOURCE_GROUP"] = "finance-invoice-ai"

import openai
from gen_ai_hub.proxy.native.openai import chat

class EmailTriage(BaseModel):
    model_config = ConfigDict(extra="forbid")
    vendor: str
    category: Literal["delivery", "invoice", "quality", "other"]
    urgent: bool

for case in REPLIES:                              # the stand-in picks its reply from the user message
    try:
        result = chat.completions.parse(model_name="gpt-4o-mini", response_format=EmailTriage,
                                        messages=[{"role": "system", "content": "Triage the supplier email."},
                                                  {"role": "user", "content": case}])
        message = result.choices[0].message
        print(f"{case:8} -> refusal: {message.refusal}" if message.refusal else f"{case:8} -> {message.parsed!r}")
    except openai.LengthFinishReasonError:
        print(f"{case:8} -> LengthFinishReasonError: raise max_completion_tokens or shorten the schema")
server.shutdown()
```

```output
parsed   -> EmailTriage(vendor='100045', category='delivery', urgent=True)
refused  -> refusal: I can't help with that request.
cut off  -> LengthFinishReasonError: raise max_completion_tokens or shorten the schema
```

✅ *Verified: run with Python 3.12 and sap-ai-sdk-gen 7.6.0 against the local stand-in; output as shown (details at the end).*

- **A refusal comes back as `refusal` text, not as an error.** Check it before reading `parsed`.
- **A cut-off answer** raises `openai.LengthFinishReasonError` in `parse`. In orchestration, check `finish_reason == "length"` yourself.
- **`content_filter`** as the finish reason means the output was stopped or emptied (chapter 8).

## 9.4 Tool calling: the loop

The model never runs anything. It asks, your code acts, and the result goes back:

```mermaid
sequenceDiagram
    participant App as Your code
    participant O as Orchestration / model
    participant T as Your function
    App->>O: question + tool definitions
    O-->>App: tool_calls (name, arguments as a JSON string), finish_reason tool_calls
    App->>App: validate arguments, check limits
    App->>T: run the function
    T-->>App: result
    App->>O: history + assistant message + tool message (tool_call_id)
    O-->>App: final answer, finish_reason stop
```

- **A reply can hold zero, one or several tool calls.** Return one tool message per call, with its `tool_call_id`.
- **`arguments` is a JSON string.** Parse it, then validate it.
- **Limits** (OpenAI's guidance): set a maximum number of steps, a deadline and a timeout per call. Stop on refusals and incomplete answers, and say why.

**Through orchestration** (SAP Help, *Tool Calling*):
- tools go in `prompt.tools`
- the reply has `content: ""`, `tool_calls` and `finish_reason: "tool_calls"`
- you send back the assistant message plus a `{"role": "tool", "tool_call_id", "content"}` message
- **the SDK has no built-in loop**, so you write it

**The purchase-order assistant.** One tool reads a PO from a stand-in for SAP's tables. The answer must match a schema, and Pydantic guards both directions. It runs the real SDK against a stand-in that plays the model's two turns:

```python
# po_assistant.py: tool calling + structured output through orchestration V2, real SDK (sap-ai-sdk-gen 7.6.0)
# against a local stand-in for AI Core. Run: python po_assistant.py
import json, os, threading
from http.server import BaseHTTPRequestHandler, ThreadingHTTPServer
from typing import Literal
from pydantic import BaseModel, ConfigDict, Field, ValidationError

sent = []
def completion(message: dict, finish: str) -> dict:
    return {"request_id": "r", "intermediate_results": {"templating": []}, "final_result": {
        "id": "c", "object": "chat.completion", "created": 0, "model": "gpt-4o-mini",
        "usage": {"prompt_tokens": 90, "completion_tokens": 20, "total_tokens": 110},
        "choices": [{"index": 0, "finish_reason": finish, "message": {"role": "assistant", **message}}]}}

class StandIn(BaseHTTPRequestHandler):           # plays AI Core and an orchestration deployment (scripted model)
    def send(self, body):
        self.send_response(200); self.send_header("Content-Type", "application/json"); self.end_headers()
        self.wfile.write(json.dumps(body).encode())
    def do_POST(self):
        body = self.rfile.read(int(self.headers["Content-Length"]))
        if self.path.endswith("/oauth/token"):
            return self.send({"access_token": "t1", "expires_in": 7199})
        request = json.loads(body); sent.append(request)
        po = request["placeholder_values"]["question"].split()[-1].rstrip("?")
        if not any(m.get("role") == "tool" for m in request.get("messages_history", [])):   # 1st turn: ask for the tool
            return self.send(completion({"content": "", "tool_calls": [{"id": "call_1", "type": "function",
                "function": {"name": "get_po_status", "arguments": json.dumps({"po_number": po})}}]}, "tool_calls"))
        status = "partially delivered" if po == "4500012345" else "shipped"           # "shipped" is not allowed
        self.send(completion({"content": json.dumps({"po_number": po, "status": status,
                              "next_step": "Remind the supplier about the open 40 PC."})}, "stop"))
    def log_message(self, *args): pass

server = ThreadingHTTPServer(("127.0.0.1", 0), StandIn)
threading.Thread(target=server.serve_forever, daemon=True).start()
BASE = f"http://127.0.0.1:{server.server_port}"
os.environ["AICORE_SERVICE_KEY"] = json.dumps({"clientid": "demo", "clientsecret": "demo", "url": BASE,
                                               "serviceurls": {"AI_API_URL": BASE}})
os.environ["AICORE_RESOURCE_GROUP"] = "finance-invoice-ai"

from gen_ai_hub.orchestration_v2 import (
    FunctionObject, FunctionTool, JSONResponseSchema, LLMModelDetails, ModuleConfig, OrchestrationConfig,
    OrchestrationService, PromptTemplatingModuleConfig, ResponseFormatJsonSchema, SystemMessage, Template,
    ToolChatMessage, UserMessage)

# --- the contract: Pydantic models give the tool's arguments and the answer's shape ---
class POStatusArgs(BaseModel):
    model_config = ConfigDict(extra="forbid")                 # -> "additionalProperties": false
    po_number: str = Field(pattern=r"^45\d{8}$", description="SAP purchase order number, 10 digits starting 45")

class POAnswer(BaseModel):
    model_config = ConfigDict(extra="forbid")
    po_number: str
    status: Literal["open", "partially delivered", "delivered", "blocked"]
    next_step: str

PURCHASE_ORDERS = {"4500012345": {"status": "partially delivered", "open_qty": 40, "unit": "PC"},
                   "4500067890": {"status": "delivered", "open_qty": 0, "unit": "PC"}}   # stands in for EKKO/EKPO

def get_po_status(po_number: str) -> dict:                   # read-only: the safest first tool
    return {"po_number": po_number, **PURCHASE_ORDERS.get(po_number, {"status": "not found"})}

po_tool = FunctionTool(function=FunctionObject(
    name="get_po_status", description="Look up the delivery status of one SAP purchase order.",
    parameters=POStatusArgs.model_json_schema(), strict=True, function=get_po_status))

config = OrchestrationConfig(modules=ModuleConfig(prompt_templating=PromptTemplatingModuleConfig(
    prompt=Template(
        template=[SystemMessage(content="You answer questions about purchase orders. Use the tool; never guess."),
                  UserMessage(content="{{?question}}")],
        tools=[po_tool],
        response_format=ResponseFormatJsonSchema(json_schema=JSONResponseSchema(
            name="po_answer", schema=POAnswer.model_json_schema(), strict=True))),
    model=LLMModelDetails(name="gpt-4o-mini", params={"max_completion_tokens": 300}))))
service = OrchestrationService(api_url=BASE + "/v2/inference/deployments/orch-1", config=config)

def ask(question: str, max_steps: int = 3) -> POAnswer:
    values, history = {"question": question}, []
    for _ in range(max_steps):                                # a hard limit: no endless loops
        result = service.run(placeholder_values=values, history=history or None)
        message = result.final_result.choices[0].message
        if not message.tool_calls:
            return POAnswer.model_validate_json(message.content)  # raises if the shape is wrong
        history = [*result.intermediate_results.templating, message]
        for call in message.tool_calls:
            args = POStatusArgs.model_validate(call.function.parse_arguments())   # check before acting
            output = po_tool.execute(**args.model_dump())
            print(f"  tool {call.function.name}({args.po_number}) -> {output}")
            history.append(ToolChatMessage(tool_call_id=call.id, content=json.dumps(output)))
    raise RuntimeError(f"no answer after {max_steps} steps")

print("Q1: What is the status of PO 4500012345?")
print("  answer:", repr(ask("What is the status of PO 4500012345?")))
print("Q2: What is the status of PO 4500067890?")
try:
    ask("What is the status of PO 4500067890?")
except ValidationError as error:
    problem = error.errors()[0]
    print("  rejected:", problem["loc"][0], "-", problem["msg"])
first = sent[0]["config"]["modules"]["prompt_templating"]["prompt"]
print("Sent once per turn: tool", first["tools"][0]["function"]["name"], "| strict", first["tools"][0]["function"]["strict"],
      "| response_format", first["response_format"]["type"], first["response_format"]["json_schema"]["name"])
server.shutdown()
```

```output
Q1: What is the status of PO 4500012345?
  tool get_po_status(4500012345) -> {'po_number': '4500012345', 'status': 'partially delivered', 'open_qty': 40, 'unit': 'PC'}
  answer: POAnswer(po_number='4500012345', status='partially delivered', next_step='Remind the supplier about the open 40 PC.')
Q2: What is the status of PO 4500067890?
  tool get_po_status(4500067890) -> {'po_number': '4500067890', 'status': 'delivered', 'open_qty': 0, 'unit': 'PC'}
  rejected: status - Input should be 'open', 'partially delivered', 'delivered' or 'blocked'
Sent once per turn: tool get_po_status | strict True | response_format json_schema po_answer
```

✅ *Verified: run with Python 3.12 and sap-ai-sdk-gen 7.6.0 against the local stand-in; output as shown (details at the end).*

- **Q1:**
  - the model asked for the tool
  - the arguments passed `POStatusArgs` (the PO pattern)
  - the read-only function ran
  - the final JSON became a typed `POAnswer`
- **Q2:** the stand-in's "model" answered `"shipped"`, which isn't in the enum. **Pydantic rejected it** instead of letting it reach a workflow.
- **The history** for turn two is `intermediate_results.templating`, plus the assistant message, plus one `ToolChatMessage` per call (as in SAP's SDK docs).
- **The stand-in replies are scripted.** A real model decides on its own when to call the tool, which is why the loop has a step limit.

**Other ways to define tools**

| Way | When | Watch |
|---|---|---|
| `FunctionTool(function=FunctionObject(name, description, parameters, strict, function))` | Production: a schema you control | Used above |
| `@function_tool` / `FunctionTool.from_function` | Quick prototypes | Schema gaps in 9.2 |
| A raw dict `{"type": "function", "function": {...}}` | Tools stored as JSON (prompt registry, Launchpad) | You run the function yourself |
| `model.params.tools` (REST) | Tool lists built at run time | **Replaces** the template's tools; they are not merged (SAP Help) |

- **`tool_choice`** (`auto`, `required`, `none`, or one named function) and **`parallel_tool_calls`** go in `model.params`. SAP documents them only next to `model.params.tools`.
- **Tool definitions cost tokens.** They are sent with every request. OpenAI suggests fewer than 20 tools per turn, as a soft limit.

## 9.5 Tools and the other orchestration modules

SAP Help, *Tool Calling with Other Orchestration Modules*:

| Module | Effect on tool calls |
|---|---|
| Masking, pseudonymization | Arguments come back **unmasked**, so your function gets real values; they are masked again when you send the history back |
| Masking, anonymization | Arguments keep the placeholders (`MASKED_PERSON`), so your function gets labels, not data |
| Content filtering | Message contents are filtered, but **`tool_calls` arguments are not**, in or out |
| Translation | Arguments are not translated |

> [!CAUTION]
> **🔒 Tool arguments bypass the content filter**
> - Whatever the model puts into arguments reaches your function unfiltered.
> - Validate every argument (types, patterns, allowed values, the user's authorisation) before acting. Never pass arguments straight into SQL, a URL or a shell.

## 9.6 Reasoning models and tools

- **`reasoning_effort`** in `model.params`: `minimal`, `low`, `medium`, `high`, `xhigh`, or `none`. Orchestration maps unsupported values to the nearest one (SAP Help, *Reasoning*).
- **Replies may carry `reasoning_content`** blocks, each with a `signature`. Send them back in the history exactly as received.
  - **For Anthropic models this is required** when the same assistant turn has tool calls.
  - Appending the SDK's message object as it is, as 9.4 does, keeps them.
- **Model routes differ.** OpenAI says some newer GPT models use tool calling only through its Responses API. Orchestration's *Harmonized API* page says it routes `gpt-5.3-codex` and `gpt-6` onward through the Responses API internally, on the same `/v2/completion` (chapter 8).

## 9.7 Streaming tool calls

- **In a stream, tool calls arrive in pieces.** The `id` and name come in the first chunk only; the arguments come as fragments, grouped by `index`.

```python
# stream_tool_calls.py: rebuild tool calls from streamed chunks (OpenAI chunk format, as the SDK yields it).
# Run: python stream_tool_calls.py
import json
from openai.types.chat import ChatCompletionChunk

def chunk(tool_calls):                            # what one streamed chunk looks like
    return ChatCompletionChunk.model_validate({"id": "c", "object": "chat.completion.chunk", "created": 0,
        "model": "gpt-4o-mini", "choices": [{"index": 0, "delta": {"tool_calls": tool_calls}}]})

stream = [chunk([{"index": 0, "id": "call_1", "type": "function", "function": {"name": "get_po_status", "arguments": ""}}]),
          chunk([{"index": 0, "function": {"arguments": '{"po_num'}}]),
          chunk([{"index": 0, "function": {"arguments": 'ber": "4500012345"}'}}])]

def collect_tool_calls(stream) -> list[dict]:
    calls = {}
    for part in stream:
        if not part.choices:
            continue
        for d in part.choices[0].delta.tool_calls or []:
            c = calls.setdefault(d.index, {"id": None, "name": None, "arguments": ""})
            c["id"] = c["id"] or d.id                          # id and name come in the first chunk only
            c["name"] = c["name"] or (d.function.name if d.function else None)
            c["arguments"] += (d.function.arguments or "") if d.function else ""   # arguments come in pieces
    return [dict(c, arguments=json.loads(c["arguments"])) for c in calls.values()]

print(collect_tool_calls(stream))
```

```output
[{'id': 'call_1', 'name': 'get_po_status', 'arguments': {'po_number': '4500012345'}}]
```

✅ *Verified: run with Python 3.12 and the openai package installed with the SDK; output as shown (details at the end).*

- The same collector works for orchestration streams: read `chunk.final_result.choices[0].delta.tool_calls`.

## 9.8 In LangChain

```python
# The same ideas in LangChain, through the SDK's ChatOpenAI (chapter 7)
from langchain_core.tools import tool
from gen_ai_hub.proxy.langchain import ChatOpenAI

llm = ChatOpenAI(proxy_model_name="gpt-4o-mini")

triage = llm.with_structured_output(EmailTriage, method="json_schema", strict=True)   # EmailTriage from 9.3
print(triage.invoke("Pallets for PO 4500012345 arrived broken. Vendor 100045."))       # an EmailTriage object

@tool
def get_po_status(po_number: str) -> dict:
    """Look up the delivery status of one SAP purchase order."""
    return {"po_number": po_number, "status": "partially delivered"}

reply = llm.bind_tools([get_po_status], parallel_tool_calls=False).invoke("What is the status of PO 4500012345?")
for call in reply.tool_calls:                        # args arrive already parsed into a dict
    print(get_po_status.invoke(call))                # a ToolMessage with the matching tool_call_id
```

```output
vendor='100045' category='quality' urgent=True
content='{"po_number": "4500012345", "status": "partially delivered"}' name='get_po_status' id='lc_1feae6dd-3d74-445c-b9e5-1e482ba21c55' tool_call_id='call_1'
```

✅ *Verified: run with langchain-openai 1.8.11 and sap-ai-sdk-gen 7.6.0 against a local stand-in for SAP AI Core. The model's typed answer and tool call are scripted; the tool itself ran. The `lc_…` ID is new on every run (details at the end).*

| | OpenAI native | LangChain |
|---|---|---|
| Arguments | JSON string: parse it | `call["args"]`, already a dict |
| Tool result | `{"role": "tool", "tool_call_id", "content"}` | `tool.invoke(call)` returns a `ToolMessage` |
| Force a tool | `tool_choice="required"` | `tool_choice="any"` |
| Refusal | `message.refusal` | `ModelRefusalError`, or `parsing_error` with `include_raw=True` |

- **Pass `method=` explicitly.** LangChain's own pages disagree about the default for `with_structured_output`: the integration page says function calling, the API reference says `json_schema`. In langchain-openai 1.8.11, tested here, it is `json_schema` with `strict` on.
- **`bind_tools` is not strict by default.** The tool above went out without `strict`, so matching the schema is only best effort (OpenAI). Pass `strict=True` to get the schema rules of 9.2 (tested).
- **Forcing a tool is risky.** LangChain warns that a forced call goes ahead even when no tool fits. That's dangerous if the tool changes data.

## 9.9 Making it safe for SAP data

| Practice | Why |
|---|---|
| **Read-only tools first** (status, lists, lookups) | A wrong call costs nothing |
| **Validate arguments with Pydantic** before acting | The model can send anything; filters don't check arguments (9.5) |
| **Check authorisation in your function**, with the user's identity, not the model's | The model is not the user |
| **Confirm before writing:** the model proposes and a person or rule approves | Posting a goods receipt or changing a PO needs a decision |
| **Step limit, timeout, cost limit** per question | No endless loops |
| **Log every call:** tool, arguments, result, request ID | Audit and debugging |
| **Return errors to the model as tool results** ("PO not found") rather than crashing | It can recover or ask the user |

- In S/4HANA, the clean way to expose writes is released RAP business objects and their APIs (chapter 26). This chapter's pattern sits in front of them.

## 9.10 Added by Claude, not from the sources

- **Design tools like APIs for a junior colleague.** Use one clear purpose, a name that says it (`get_po_status`, not `po_tool`), and a description of when *not* to use it. OpenAI calls this the "intern test".
- **Prefer enums and patterns to prose rules.** `Literal["open", "blocked"]` and a PO number pattern stop errors that a sentence in the prompt only discourages.
- **Version your schemas.** A schema is an interface; changing a field breaks every consumer. Store it with the prompt template (chapter 4) and change it deliberately.
- **Measure tool choice.** Keep a test set of questions with the expected tool and arguments, and check it after every prompt or model change (chapter 12). SAP recommends the `FC:ExactMatch` metric when prompt optimization involves tools.

## 9.11 Interview corner

**What interviewers listen for:** the difference between JSON mode and strict schemas, the tool loop and who executes what, validation and safety, and how orchestration modules interact with tools.

### 🟢 Basic

<details class="qa"><summary>JSON mode versus structured output?</summary>

- JSON mode: valid JSON only; the prompt must mention JSON; the schema isn't checked.
- Structured output (`json_schema`, strict): the answer follows your schema.
- *Stronger answer:* still handle refusals and cut-off answers, and validate business rules, because a valid shape can hold wrong values.

</details>

<details class="qa"><summary>Who executes a tool call?</summary>

- Your code. The model returns a function name and arguments; you run it and send the result back with the `tool_call_id`.
- *Stronger answer:* the SAP SDK has no built-in loop; you write it with a step limit and argument validation.

</details>

### 🟡 Intermediate

<details class="qa"><summary>What makes a schema strict-ready?</summary>

- Object root, every property in `required`, `additionalProperties: false`, nulls for optional values, supported keywords only.
- *Stronger answer:* generate it from a Pydantic model and use the same model to validate; don't trust the SDK's decorator for strict tools.

</details>

<details class="qa"><summary>How do masking and filtering affect tool calls in orchestration?</summary>

- Pseudonymization unmasks arguments before they reach you; anonymization keeps placeholders.
- Content filtering does not check tool-call arguments.
- *Stronger answer:* so validate arguments in code and design tools to work with the masking mode you choose.

</details>

### 🔴 Senior

<details class="qa"><summary>Design an assistant that can create purchase requisitions in S/4HANA.</summary>

- Read-only tools for lookup; the create action as a proposal (structured output) that a person or rule approves.
- Arguments validated by Pydantic; authorisation checked with the user's identity; RAP APIs for the write (chapter 26).
- Step and cost limits, logging of every call, an evaluation set for tool choice.
- *Stronger answer:* separate "decide" from "do": the model fills a typed request, deterministic code executes it.

</details>

> [!TIP]
> **🧩 Design question:** Accounts payable wants to ask "Why is invoice 5105600123 blocked?" and get a typed answer with the block reason and a suggested action. Which tools do you define, what schema do you return, and which checks run before anything changes in SAP?

## Cheat sheet

| Need | Code |
|---|---|
| Typed answer (orchestration) | `Template(..., response_format=ResponseFormatJsonSchema(json_schema=JSONResponseSchema(name=..., schema=Model.model_json_schema(), strict=True)))` |
| Typed answer (native) | `chat.completions.parse(model_name=..., response_format=Model)` then `.parsed` / `.refusal` |
| Tool (orchestration) | `FunctionTool(function=FunctionObject(name=..., description=..., parameters=Args.model_json_schema(), strict=True, function=fn))` in `Template(tools=[...])` |
| Tool calls | `message.tool_calls`, then `call.function.parse_arguments()` |
| Send result back | history + message + `ToolChatMessage(tool_call_id=call.id, content=...)` |
| Strict schema rules | all properties required, `additionalProperties: false`, nulls for optional |
| LangChain | `with_structured_output(Model, method="json_schema", strict=True)`, `bind_tools([...])` |
| Safety | validate arguments, read-only first, step limit, log every call |

## Recap

- Strict `json_schema` output gives answers your code can trust in shape; refusals, cut-offs and wrong values still need handling.
- Write schemas with Pydantic: one model is both the schema and the validator.
- In tool calling the model asks and your code acts; you write the loop, with limits.
- The SDK's decorator schemas aren't strict-ready; define `parameters` yourself.
- In orchestration, tool arguments skip content filtering and follow the masking mode.
- Read-only tools first, validation always, approval before writes.

## Practice

1. Add a second tool to `po_assistant.py`, `list_open_items(po_number)`, and make the stand-in call both in one turn. Does the loop handle two calls?
2. Make the stand-in send `{"po_number": "12345"}` as arguments. Where does it fail, and what should the tool message say instead of crashing?
3. In `native_parse.py`, add a fourth reply with `finish_reason` `content_filter`. What does `parse` do?
4. Rewrite `get_po_items` in `decorator_schema.py` with `FunctionTool.from_function(..., strict=False)` and compare the schema. When would non-strict be acceptable?

## How this chapter was checked

- **Read in full on 19 Dec 2026:**
  - SAP Help, generative AI guide:
    - *Structured Output*, *Tool Calling* (V2), *Defining Tools through Model Parameters*
    - *Tool Calling with Other Orchestration Modules*, *Reasoning*, *Templating* (V2)
    - the prompt-optimization *Tool Calling* and *Response Formatting* pages
  - SAP AI Launchpad: *Tool Calling*, *Response Format*, *Prompt Experimentation*
  - SAP Developer Center: *Prompt optimization with tool calling and response formatting* and *Prompt optimization with tool calling* (both Jul 2026)
  - OpenAI: *Structured Outputs* and *Function calling* guides (Chat Completions mode)
  - LangChain 1.x: *Structured output*, *Models* (tool calling and structured output), *Tools*, *Messages*, the ChatOpenAI integration page and API reference (langchain-openai 1.8.11)
  - SAP Community: *SAP Agentic AI in Practice, Part 1* (Mar 2026)
  - Already read for chapters 7 and 8: the SDK's orchestration and native pages
- **Inspected:** `gen_ai_hub.orchestration_v2.models.tools` and `response_format` in the installed SDK 7.6.0.
- **Run with Python 3.12 and the installed SDK:** `decorator_schema.py`, `native_parse.py` and `po_assistant.py` (the last two against local stand-ins), and `stream_tool_calls.py`; outputs as shown.
- **Run against a local stand-in for SAP AI Core (22 Dec 2026):** the LangChain block in 9.8, with langchain-openai 1.8.11 and `sap-ai-sdk-gen` 7.6.0. Only its first comment changed; `EmailTriage` came from the script in 9.3.
  - The model's typed answer and its tool call are scripted. The tool ran for real.
  - What LangChain sent: a strict JSON schema in `response_format` for `EmailTriage`, then `"parallel_tool_calls": false` with a tool that had no `strict`.
  - The LangChain column of the table was tested too: `tool_choice="any"` goes out as `required`. A refusal raises `OpenAIRefusalError`, which is a `ModelRefusalError`, or lands in `parsing_error` with `include_raw=True`.
- **Not run:** real calls, which need an AI Core tenant.
- **Differences in SAP's material, handled above:**
  - the *Structured Output* page uses the V1 key `templating_module_config`
  - mismatched `tool_call_id`s in the tool example
  - invalid JSON samples (Launchpad prompt editor, `"type": "dict"`)
  - the tutorials' "tool calling" is JSON content, not real tool calls, with non-strict schemas and V1 module paths
  - LangChain's two defaults for `with_structured_output`

## Sources and further reading

**SAP**
- SAP Help, *Structured Output*: https://help.sap.com/docs/sap-ai-core/generative-ai/structured-output
- SAP Help, *Tool Calling* (V2): https://help.sap.com/docs/sap-ai-core/generative-ai/tool-calling-2e478712a9794bc1b0a6f95f60060fc7
- SAP Help, *Defining Tools through Model Parameters*: https://help.sap.com/docs/sap-ai-core/generative-ai/defining-tools-through-model-parameters
- SAP Help, *Tool Calling with Other Orchestration Modules*: https://help.sap.com/docs/sap-ai-core/generative-ai/tool-calling-with-other-orchestration-modules
- SAP Help, *Reasoning*: https://help.sap.com/docs/sap-ai-core/generative-ai/reasoning
- SAP AI Launchpad, *Tool Calling*: https://help.sap.com/docs/ai-launchpad/sap-ai-launchpad/tool-calling
- SAP AI Launchpad, *Response Format*: https://help.sap.com/docs/ai-launchpad/sap-ai-launchpad/response-format
- SAP Developer Center, *Prompt optimization with tool calling and response formatting*: https://developers.sap.com/tutorials/prompt-optimization-tool-calling-response-formatting
- SAP Community, *SAP Agentic AI in Practice, Part 1*: https://community.sap.com/t5/artificial-intelligence-blogs-posts/sap-agentic-ai-in-practice-concepts-architecture-and-your-first-langgraph/ba-p/14361699

**OpenAI and LangChain**
- OpenAI, *Structured Outputs*: https://developers.openai.com/api/docs/guides/structured-outputs
- OpenAI, *Function calling*: https://developers.openai.com/api/docs/guides/function-calling
- LangChain, *Structured output*: https://docs.langchain.com/oss/python/langchain/structured-output
- LangChain, *Tools*: https://docs.langchain.com/oss/python/langchain/tools

Previous: [The orchestration service](orchestration-service.md) · Next: [Embeddings and the HANA Cloud vector engine](embeddings-hana-vector-engine.md)
