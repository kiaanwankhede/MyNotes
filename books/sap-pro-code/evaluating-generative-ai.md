# Evaluating generative AI

*How to prove a prompt, model or RAG setup works before users see it, and catch it when a change makes things worse: test sets, a scoring harness with a release gate, a model as judge, RAG metrics, and SAP's evaluation service from REST and Python. Tested against the installed SDK.*

## 12.1 What to measure

- **Evaluation means running a fixed set of cases through your system and scoring the outputs** on every prompt, model or SDK change. OpenAI calls the alternative, "it seems like it's working", an anti-pattern ("vibe-based evals").

| Output | Metric | How |
|---|---|---|
| Extraction, classification, JSON | Valid JSON, field-level exact match, JSON Schema match | Code; cheap, exact |
| Free text with a reference answer | BLEU, ROUGE, BERTScore | Code; fast baseline, but misses meaning (OpenAI: never rely on them alone) |
| Free text without a reference | A model as judge with a rubric | An LLM call per case; calibrate against humans |
| RAG retrieval | recall@k, MRR, context precision and recall | Code with labelled sources, or a judge |
| RAG answers | Faithfulness (claims supported by the context), citation accuracy | A judge, or code for citations |
| Safety | Content filter hits, refusal on "should refuse" cases | Code, using the orchestration results |

**The loop, on every change:**

```mermaid
flowchart LR
    C["Change:<br/>prompt, model, SDK,<br/>retrieval"] --> R["Run the<br/>test set"] --> S["Score:<br/>code metrics,<br/>judge, RAG metrics"] --> G{"Gate:<br/>thresholds met?"}
    G -- yes --> P["Release"]
    G -- no --> F["Fix, add the<br/>misses as cases"] --> C
    P --> L["Live sampling,<br/>complaints"] --> T["New test cases"] --> R
```

## 12.2 The test set

```text
{"id": 1, "email": "Pallets for PO 4500012345 arrived broken. Call me today.", "expected": {"category": "delivery", "urgent": true}}
{"id": 2, "email": "Invoice 5105600123 shows 2% more than the PO price.", "expected": {"category": "invoice", "urgent": false}}
```

- **JSONL** (one JSON object per line), CSV or JSON. SAP's evaluation service takes all three.
- **Real cases from the process**, labelled by the people who know the answer (OpenAI: domain experts). Include typical, edge and adversarial cases, plus some that *should* be refused.
- **30 to 100 cases to start** (my own rule of thumb; OpenAI gives no number). Grow the set with every production failure.
- **Version it in Git** next to the prompt. **Never test on the examples inside your prompt.**
- **Remove personal data** before saving real examples (OpenAI's advice too).

## 12.3 A harness with a release gate

Score two prompt versions field by field, list every miss, and block the release when quality is below the agreed bar. The model calls go through the real SDK to a stand-in that returns what each prompt version "answered".

```python
# eval_harness.py: score two prompt versions on a labelled test set, field by field, and gate the release.
# The model calls go through the real SDK (sap-ai-sdk-gen 7.6.0) to a local stand-in. Run: python eval_harness.py
import json, os, threading
from http.server import BaseHTTPRequestHandler, ThreadingHTTPServer

TEST_SET = [   # in real life: 30-100 cases from your process, versioned in Git (JSONL)
    {"id": 1, "email": "Pallets for PO 4500012345 arrived broken. Please call me today.", "expected": {"category": "delivery", "urgent": True}},
    {"id": 2, "email": "Invoice 5105600123 shows 2% more than the PO price.", "expected": {"category": "invoice", "urgent": False}},
    {"id": 3, "email": "Batch 778 failed the hardness test. Line stops tomorrow.", "expected": {"category": "quality", "urgent": True}},
    {"id": 4, "email": "Can you send the updated price list for 2027?", "expected": {"category": "other", "urgent": False}},
    {"id": 5, "email": "Second reminder: credit memo for invoice 5105600099 still missing.", "expected": {"category": "invoice", "urgent": True}},
    {"id": 6, "email": "Delivery for PO 4500067890 will be two days late.", "expected": {"category": "delivery", "urgent": False}}]
ANSWERS = {   # what the stand-in "model" returns per prompt version (v1 misses urgency and once breaks JSON)
    "v1": {1: ("delivery", True), 2: ("invoice", False), 3: ("quality", False), 4: ("other", False), 5: "not json", 6: ("delivery", False)},
    "v2": {1: ("delivery", True), 2: ("invoice", False), 3: ("quality", True), 4: ("other", False), 5: ("invoice", True), 6: ("delivery", True)}}

class StandIn(BaseHTTPRequestHandler):
    def send(self, body):
        self.send_response(200); self.send_header("Content-Type", "application/json"); self.end_headers()
        self.wfile.write(json.dumps(body).encode())
    def do_POST(self):
        body = self.rfile.read(int(self.headers["Content-Length"]))
        if self.path.endswith("/oauth/token"):
            return self.send({"access_token": "t1", "expires_in": 7199})
        values = json.loads(body)["placeholder_values"]
        answer = ANSWERS[values["version"]][int(values["case_id"])]
        content = answer if isinstance(answer, str) else json.dumps({"category": answer[0], "urgent": answer[1]})
        self.send({"request_id": "r", "intermediate_results": {}, "final_result": {"id": "c", "object": "chat.completion",
            "created": 0, "model": "gpt-4o-mini", "usage": {"prompt_tokens": 80, "completion_tokens": 10, "total_tokens": 90},
            "choices": [{"index": 0, "finish_reason": "stop", "message": {"role": "assistant", "content": content}}]}})
    def log_message(self, *args): pass

server = ThreadingHTTPServer(("127.0.0.1", 0), StandIn)
threading.Thread(target=server.serve_forever, daemon=True).start()
BASE = f"http://127.0.0.1:{server.server_port}"
os.environ["AICORE_SERVICE_KEY"] = json.dumps({"clientid": "demo", "clientsecret": "demo", "url": BASE,
                                               "serviceurls": {"AI_API_URL": BASE}})
os.environ["AICORE_RESOURCE_GROUP"] = "finance-invoice-ai"

from gen_ai_hub.orchestration_v2 import (LLMModelDetails, ModuleConfig, OrchestrationConfig, OrchestrationService,
                                         PromptTemplatingModuleConfig, SystemMessage, Template, UserMessage)
service = OrchestrationService(api_url=BASE + "/v2/inference/deployments/orch", config=OrchestrationConfig(
    modules=ModuleConfig(prompt_templating=PromptTemplatingModuleConfig(
        prompt=Template(template=[SystemMessage(content="Return JSON with category and urgent. Prompt {{?version}}."),
                                  UserMessage(content="{{?email}} (case {{?case_id}})")]),
        model=LLMModelDetails(name="gpt-4o-mini", params={"temperature": 0})))))

def evaluate(version: str) -> dict:
    scores = {"valid_json": 0, "category": 0, "urgent": 0, "all_fields": 0}
    misses = []
    for case in TEST_SET:
        text = service.run(placeholder_values={"version": version, "case_id": str(case["id"]), "email": case["email"]}
                           ).final_result.choices[0].message.content
        try:
            got = json.loads(text)
        except json.JSONDecodeError:
            misses.append(f"#{case['id']} invalid JSON"); continue
        scores["valid_json"] += 1
        for field in ("category", "urgent"):
            if got.get(field) == case["expected"][field]:
                scores[field] += 1
            else:
                misses.append(f"#{case['id']} {field}: {got.get(field)} != {case['expected'][field]}")
        scores["all_fields"] += got == case["expected"]
    return {k: round(v / len(TEST_SET), 2) for k, v in scores.items()} | {"misses": misses}

GATE = {"valid_json": 1.0, "all_fields": 0.8}                  # release rules agreed with the business
for version in ("v1", "v2"):
    result = evaluate(version)
    failed = [f"{k} {result[k]} < {v}" for k, v in GATE.items() if result[k] < v]
    print(version, {k: v for k, v in result.items() if k != "misses"})
    print("   misses:", result["misses"] or "none")
    print("   gate:", "PASS" if not failed else "FAIL (" + "; ".join(failed) + ")")
server.shutdown()
```

```output
v1 {'valid_json': 0.83, 'category': 0.83, 'urgent': 0.67, 'all_fields': 0.67}
   misses: ['#3 urgent: False != True', '#5 invalid JSON']
   gate: FAIL (valid_json 0.83 < 1.0; all_fields 0.67 < 0.8)
v2 {'valid_json': 1.0, 'category': 1.0, 'urgent': 0.83, 'all_fields': 0.83}
   misses: ['#6 urgent: True != False']
   gate: PASS
```

✅ *Verified: run with Python 3.12 and sap-ai-sdk-gen 7.6.0 against a local stand-in; output as shown (details at the end).*

- **Field-level scores show *what* broke:** v1 misses urgency and once returns broken JSON. One overall percentage would hide that.
- **The gate is a rule agreed with the business** ("100% valid JSON, 80% fully correct"), checked by code, so it can run in CI and stop a release.
- **v2 still misses case 6** (a late delivery marked urgent). Gates need thresholds, not perfection. Inspect the misses anyway: they become new prompt rules or test cases.
- **SAP's AIG02 course** uses the same pattern for its email triage. Its baseline was 100% valid JSON, 83.5% categories, 30% sentiment and 70% urgency on 20 mails, and it notes that results vary between runs.
- **Run the set more than once** when outputs vary: SAP's service has `repetitions`, and Launchpad calls it a consistency check.

## 12.4 A model as judge

For free text, a strong model scores outputs against a rubric. It needs a typed verdict (chapter 9), a check against human labels, and protection against its biases.

```python
# llm_judge.py: a model as judge, with a rubric, a typed verdict, a check against human labels, and pairwise
# comparison in both orders. Real SDK (sap-ai-sdk-gen 7.6.0) against a scripted stand-in judge. Run: python llm_judge.py
import json, os, re, threading
from http.server import BaseHTTPRequestHandler, ThreadingHTTPServer
from pydantic import BaseModel, ConfigDict, Field

DRAFTS = {   # reply drafts to suppliers, with scores a purchaser gave (the human labels)
    "d1": ("We received PO 4500012345 damaged. Please send replacements by Friday and confirm.", 5),
    "d2": ("Thanks for your mail. We will look into it.", 2),
    "d3": ("PO 4500012345 arrived damaged; we expect a credit memo for 1,200 EUR.", 4),
    "d4": ("Your delivery was bad. Fix it.", 1),
    "d5": ("Regarding PO 4500012345: two pallets were damaged. Please replace them.", 4)}
JUDGE = {"d1": 5, "d2": 2, "d3": 3, "d4": 1, "d5": 4}           # the stand-in judge's scores
class StandIn(BaseHTTPRequestHandler):
    def send(self, content):
        self.send_response(200); self.send_header("Content-Type", "application/json"); self.end_headers()
        self.wfile.write(json.dumps({"request_id": "r", "intermediate_results": {}, "final_result": {
            "id": "c", "object": "chat.completion", "created": 0, "model": "gpt-4o",
            "usage": {"prompt_tokens": 200, "completion_tokens": 40, "total_tokens": 240},
            "choices": [{"index": 0, "finish_reason": "stop", "message": {"role": "assistant", "content": content}}]}}).encode())
    def do_POST(self):
        body = self.rfile.read(int(self.headers["Content-Length"]))
        if self.path.endswith("/oauth/token"):
            self.send_response(200); self.end_headers(); return self.wfile.write(b'{"access_token":"t1","expires_in":7199}')
        values = json.loads(body)["placeholder_values"]
        if "draft_b" in values:                                     # pairwise: this judge prefers whatever comes first
            return self.send(json.dumps({"winner": "A", "reason": "A is more specific."}))
        draft_id = re.search(r"\[(d\d)\]", values["draft"]).group(1)
        self.send(json.dumps({"score": JUDGE[draft_id], "reasons": ["checked against the rubric"]}))
    def log_message(self, *args): pass

server = ThreadingHTTPServer(("127.0.0.1", 0), StandIn)
threading.Thread(target=server.serve_forever, daemon=True).start()
BASE = f"http://127.0.0.1:{server.server_port}"
os.environ["AICORE_SERVICE_KEY"] = json.dumps({"clientid": "demo", "clientsecret": "demo", "url": BASE,
                                               "serviceurls": {"AI_API_URL": BASE}})
os.environ["AICORE_RESOURCE_GROUP"] = "finance-invoice-ai"

from gen_ai_hub.orchestration_v2 import (JSONResponseSchema, LLMModelDetails, ModuleConfig, OrchestrationConfig,
                                         OrchestrationService, PromptTemplatingModuleConfig, ResponseFormatJsonSchema,
                                         SystemMessage, Template, UserMessage)

class Verdict(BaseModel):
    model_config = ConfigDict(extra="forbid")
    score: int = Field(ge=1, le=5)
    reasons: list[str]

class Preference(BaseModel):
    model_config = ConfigDict(extra="forbid")
    winner: str = Field(pattern="^(A|B)$")
    reason: str

RUBRIC = ("Score the supplier reply from 1 to 5. 5: names the PO, states the problem precisely, asks for a concrete "
          "next step, polite. 3: correct but vague. 1: rude or no usable content. Judge only what is written.")
def judge(model_cls, template: list, values: dict):
    config = OrchestrationConfig(modules=ModuleConfig(prompt_templating=PromptTemplatingModuleConfig(
        prompt=Template(template=template, response_format=ResponseFormatJsonSchema(json_schema=JSONResponseSchema(
            name=model_cls.__name__.lower(), schema=model_cls.model_json_schema(), strict=True))),
        model=LLMModelDetails(name="gpt-4o", params={"temperature": 0}))))      # a strong model, temperature 0
    service = OrchestrationService(api_url=BASE + "/v2/inference/deployments/orch", config=config)
    return model_cls.model_validate_json(service.run(placeholder_values=values).final_result.choices[0].message.content)

# 1. Pointwise: one score per draft, then check the judge against the human labels
scores = {d: judge(Verdict, [SystemMessage(content=RUBRIC), UserMessage(content="{{?draft}}")],
                   {"draft": f"[{d}] {text}"}).score for d, (text, _) in DRAFTS.items()}
exact = sum(scores[d] == human for d, (_, human) in DRAFTS.items()) / len(DRAFTS)
within_one = sum(abs(scores[d] - human) <= 1 for d, (_, human) in DRAFTS.items()) / len(DRAFTS)
print("judge scores:", scores)
print(f"agreement with the purchaser: exact {exact:.0%}, within one point {within_one:.0%}")

# 2. Pairwise, asked twice with the order swapped: a winner counts only if both orders agree
pair_prompt = [SystemMessage(content="Which reply is better? Answer A or B."),
               UserMessage(content="A: {{?draft_a}}\nB: {{?draft_b}}")]
first = judge(Preference, pair_prompt, {"draft_a": DRAFTS["d3"][0], "draft_b": DRAFTS["d5"][0]}).winner
second = judge(Preference, pair_prompt, {"draft_a": DRAFTS["d5"][0], "draft_b": DRAFTS["d3"][0]}).winner
winner = {("A", "B"): "d3", ("B", "A"): "d5"}.get((first, second), "no clear winner (position bias)")
print(f"d3 vs d5: first order says {first}, swapped order says {second} -> {winner}")
server.shutdown()
```

```output
judge scores: {'d1': 5, 'd2': 2, 'd3': 3, 'd4': 1, 'd5': 4}
agreement with the purchaser: exact 80%, within one point 100%
d3 vs d5: first order says A, swapped order says A -> no clear winner (position bias)
```

✅ *Verified: run with Python 3.12 and sap-ai-sdk-gen 7.6.0 against a scripted stand-in judge; output as shown (details at the end).*

- **Check the judge before trusting it.** Here it agrees with the purchaser exactly on 80% of drafts and within one point on all of them. OpenAI: scale a judge only once it "consistently agrees with human labels".
- **Ask pairwise questions twice, swapping the order.** This judge picked "A" both times, so the result is position bias, not a preference. A winner counts only when both orders agree.
- **OpenAI's judge advice:**
  - use the most capable model as judge
  - prefer pairwise or pass/fail to open scores
  - write clear rubrics with examples
  - let the judge reason before scoring
  - control for length, since judges favour longer answers (verbosity bias)
- **Cost:** a judge is an LLM call per case (or two, for pairwise). Run code metrics first and judge only what code can't check.

## 12.5 Evaluating RAG

Separate the two ways RAG fails: the right source wasn't found (retrieval), or it was found but not used (generation). The script scores a labelled question set and diagnoses each miss:

```python
# rag_eval.py: evaluate retrieval and citations of a RAG system on a labelled question set. Run: python rag_eval.py
QUESTIONS = [   # each question lists the source(s) a correct answer must use
    {"q": "How do I post a damaged delivery in plant 1000?", "expected": {"policy-1000.md#2"}},
    {"q": "When is an invoice blocked for price differences?", "expected": {"policy-1000.md#3"}},
    {"q": "Who approves a requisition above 5,000 EUR?", "expected": {"policy-1000.md#1"}},
    {"q": "How are damaged goods handled in plant 2000?", "expected": {"policy-2000.md#2"}}]
RUNS = [        # what the system returned per question: retrieved sources in rank order, and sources the answer cited
    {"retrieved": ["policy-1000.md#2", "policy-2000.md#2", "policy-1000.md#3"], "cited": ["policy-1000.md#2"]},
    {"retrieved": ["policy-1000.md#1", "policy-1000.md#3", "policy-1000.md#2"], "cited": ["policy-1000.md#1"]},
    {"retrieved": ["policy-1000.md#1", "policy-1000.md#3", "policy-2000.md#2"], "cited": ["policy-1000.md#1"]},
    {"retrieved": ["policy-1000.md#2", "policy-1000.md#3", "policy-1000.md#1"], "cited": ["policy-1000.md#2"]}]

def recall_at(k: int) -> float:                    # did a needed source make it into the top k?
    return sum(bool(set(r["retrieved"][:k]) & case["expected"]) for case, r in zip(QUESTIONS, RUNS)) / len(QUESTIONS)

def mrr() -> float:                                # how high was the first needed source? (1 = always first)
    total = 0.0
    for case, r in zip(QUESTIONS, RUNS):
        rank = next((i for i, s in enumerate(r["retrieved"], 1) if s in case["expected"]), None)
        total += 1 / rank if rank else 0
    return total / len(QUESTIONS)

def citation_accuracy() -> float:                  # did the answer cite the right source, and only retrieved ones?
    ok = sum(set(r["cited"]) <= set(r["retrieved"]) and bool(set(r["cited"]) & case["expected"])
             for case, r in zip(QUESTIONS, RUNS))
    return ok / len(QUESTIONS)

print(f"recall@1 {recall_at(1):.2f} | recall@3 {recall_at(3):.2f} | MRR {mrr():.2f} | citation accuracy {citation_accuracy():.2f}")
for case, r in zip(QUESTIONS, RUNS):
    if not set(r["retrieved"][:3]) & case["expected"]:
        print("retrieval miss:", case["q"], "-> fix chunking, filters or add hybrid search (chapter 11)")
    elif not set(r["cited"]) & case["expected"]:
        print("citation miss :", case["q"], "-> right source retrieved, wrong one used: fix the prompt or rerank")
```

```output
recall@1 0.50 | recall@3 0.75 | MRR 0.62 | citation accuracy 0.50
citation miss : When is an invoice blocked for price differences? -> right source retrieved, wrong one used: fix the prompt or rerank
retrieval miss: How are damaged goods handled in plant 2000? -> fix chunking, filters or add hybrid search (chapter 11)
```

✅ *Verified: run with Python 3.12; output as shown (details at the end).*

- **recall@k:** was a needed source in the top k? **MRR:** how high was it ranked (1 means always first)?
- **The plant 2000 miss is a retrieval problem.** No plant filter meant plant 1000 chunks crowded it out (fix: the filter from chapter 11). The invoice miss is a generation problem: the right source was retrieved but not cited.
- **OpenAI's example targets** for document Q&A: context recall of at least 0.85, context precision above 0.7, and 70% or more positively rated answers.

**RAGAS metrics** (docs v0.4.4), for when a judge model scores claims rather than IDs:

| Metric | Formula | Needs |
|---|---|---|
| Faithfulness | supported claims in the answer ÷ all claims in the answer | question, answer, retrieved contexts |
| Answer relevancy | mean cosine between the question and questions generated from the answer (3 by default) | question, answer; LLM and embeddings |
| Context precision@K | Σ (precision@k × relevance at k) ÷ relevant chunks in the top K | question, reference, contexts |
| Context recall | reference claims supported by the contexts ÷ all reference claims | question, reference, contexts |
| Factual correctness | F1 of claims shared by answer and reference | answer, reference |

- **RAGAS's ID-based variants** (`IDBasedContextPrecision` / `IDBasedContextRecall`) are what `rag_eval.py` does by hand: they compare chunk IDs, with no LLM needed.
- **RAGAS 0.4** uses a new API (`ragas.metrics.collections`, `await scorer.ascore(...)`). Its older `SingleTurnSample` style is marked legacy.

## 12.6 SAP's evaluation service

The generative AI hub runs evaluations as an AI Core job:
- your test set from an object store
- a prompt from the prompt registry (or an orchestration configuration)
- one or more models
- metrics

It writes per-row results and aggregates you can compare.

**The pieces** (SAP Help, SAP Learning):

1. **Object store secret** for inputs and outputs (S3, OSS or Azure; Launchpad needs one named `default`).
2. **Test set artifact:** `POST /v2/lm/artifacts` with `"kind": "other"`, `"url": "ai://<secret>/<folder>"` and `"scenarioId": "genai-evaluations"`. Files go in a `testdata/` folder.
3. **Prompt** in the prompt registry (chapter 4) plus `models`, **or** `orchestrationRegistryIds` (chapter 8).
4. **Metrics:** system-defined names or your custom metric IDs.
5. **Configuration** with executable `genai-evaluations-simplified`, then an **execution**.

**System-defined metrics**

| Metric | Type | Scale | Reference needed (SAP Help) |
|---|---|---|---|
| Exact Match, BLEU, ROUGE, BERT Score | Computed | 0 to 1 (Exact Match: true/false) | Yes |
| JSON Schema Match | Computed | 1 pass / 0 fail; needs a `json_schema` column | No |
| Language Match | Computed | true/false | No |
| Content Filter on Input / Output | Computed | true/false | No |
| Pointwise Instruction Following, Correctness, Answer Relevance, Conciseness | Judge | 1 to 5 | No (Correctness's own text says it uses a reference) |
| Pointwise RAG Groundedness, RAG Context Relevance | Judge | 1 to 3 | No |
| Pointwise RAG Context Precision, RAG Completeness | Judge (experimental) | 1 to 3, 1 to 5 | No |

- **Validated judge metrics:** SAP reports 79 to 87% correlation with ground truth for groundedness and context relevance, with GPT-4o and GPT-4.1 as judges.
- **Judge calls run through your orchestration deployment.** SAP's tutorial warns that judge metrics can't run if gpt-4.1 isn't available in your region.

**Variable mapping** connects prompt variables and metric inputs to dataset columns:
- `{"prompt/email": "data/email"}`
- a reference for one metric: `"<metric>/reference": "data/expected"`
- a reference for all metrics: `"all_metrics/reference": "data/expected"`

The service fills `aicore_llm_prompt` and `aicore_llm_completion` itself.

**The configuration** (`POST /v2/lm/configurations`). Values that are JSON must be passed as escaped strings. SAP Help's own example gets this wrong, which is why this one was checked with a JSON parser:

```json
{
  "name": "triage-eval",
  "scenarioId": "genai-evaluations",
  "executableId": "genai-evaluations-simplified",
  "inputArtifactBindings": [{"key": "datasetFolder", "artifactId": "<artifactId>"}],
  "parameterBindings": [
    {"key": "orchestrationDeploymentURL", "value": "https://<AI_API_URL>/v2/inference/deployments/<deploymentId>"},
    {"key": "testDataset", "value": "{\"path\": \"testdata/triage_cases.jsonl\", \"type\": \"jsonl\"}"},
    {"key": "metrics", "value": "JSON Schema Match,Pointwise Instruction Following"},
    {"key": "variableMapping", "value": "{\"all_metrics/reference\": \"data/expected\"}"},
    {"key": "promptTemplate", "value": "<promptTemplateId>"},
    {"key": "models", "value": "gpt-4o-mini:latest, gemini-2.5-flash:latest"},
    {"key": "repetitions", "value": "2"}
  ]
}
```

- **Run it:**
  - `POST /v2/lm/executions` with `{"configurationId": "..."}`; progress moves from 0/100 to 100/100
  - with several models, each model gets its own run
- **Results:**
  - per row: a SQLite file in your object store, with inputs, outputs, metric values and latency
  - aggregates: `GET /v2/lm/metrics?tagFilters=evaluation.ai.sap.com/child-of=<executionId>`
  - each metric gives mean, standard deviation, median, p90 and p95, plus latency and token counts

**Your own judge metric** (`POST /v2/lm/evaluationMetrics`). Only LLM-as-a-judge custom metrics are supported:

```json
{
  "scenario": "supplier-replies",
  "name": "reply-actionability",
  "version": "1.0",
  "evaluationMethod": "llm-as-a-judge",
  "usageType": ["evaluation"],
  "includeProperties": ["prompt", "reference"],
  "spec": {
    "promptType": "structured",
    "configuration": {
      "modelConfiguration": {"name": "gpt-4.1", "version": "latest"},
      "promptConfiguration": {
        "definition": "Measures whether a supplier reply leads to a concrete next step",
        "evaluationTask": "Rate how actionable the reply is for the supplier",
        "criteria": "Names the PO, states the problem precisely, asks for one dated action",
        "ratingRubric": [
          {"rating": 5, "rule": "PO, precise problem and a dated action"},
          {"rating": 3, "rule": "Correct but vague, or no date"},
          {"rating": 1, "rule": "No usable action"}
        ],
        "evaluationSteps": ["Find the PO reference", "Find the requested action", "Check for a date", "Rate"]
      }
    }
  }
}
```

- **Limits:** the payload is at most 512 KB, and at most 50 custom metrics per tenant, revisions included. A duplicate scenario, name and version gets a 409.
- **In AI Launchpad:** *Generative AI Hub → Optimizations → Create → Evaluation*, with role `genai_manager` or `custom_evaluation`. Status shows in the *Jobs* tab.

## 12.7 From Python

```python
# SAP's evaluation service from Python (needs AI Core, an S3 bucket and an orchestration deployment)
from gen_ai_hub.evaluations import Dataset, EvaluationClient, EvaluationConfig, MetricConfig, MetricRef
from gen_ai_hub.orchestration_v2 import LLMModelDetails, TemplateRef, TemplateRefByID

client = EvaluationClient.from_env()            # AICORE_* settings plus the AWS keys of the results bucket
client.setup(default_secret_body={              # once per resource group: where the results are written (S3)
    "data": {}, "type": "S3", "pathPrefix": "eval-results", "endpoint": "s3-eu-central-1.amazonaws.com",
    "bucket": RESULTS_BUCKET, "region": "eu-central-1", "usehttps": "1"})
print([m["name"] for m in client.get_system_supported_metrics()])

configs = [EvaluationConfig(
    llm=LLMModelDetails(name=model, version="latest"),
    template=TemplateRef(template_ref=TemplateRefByID(id=TRIAGE_TEMPLATE_ID)),   # from the prompt registry (chapter 4)
    template_variable_mapping={"email": "email"},                                # prompt variable -> dataset column
    dataset_config=Dataset("eval/testdata/triage_cases.jsonl"),
    metrics=[MetricConfig(reference=MetricRef(name="JSON Schema Match")),
             MetricConfig(reference=MetricRef(name="Pointwise Instruction Following")),
             MetricConfig(reference=MetricRef(id=ACTIONABILITY_METRIC_ID))],    # your own judge metric
    repetitions=2) for model in ("gpt-4o-mini", "gemini-2.5-flash")]

for run in client.evaluate(configs):            # one evaluation run per config
    run.wait_for_completion(timeout=3600)
    result = run.results().aggregations().resources[0]      # printing this object shows metric names, no values
    model = next(tag.value for tag in result.tags if tag.name == "evaluation.ai.sap.com/model")
    for metric in result.metrics:                           # .completions() and .metrics() give the rows behind them
        if metric.name.endswith(("count", "/mean")):        # ratings arrive as counts, numbers as means
            print(f"{model:17} {metric.name:41} {metric.value:.2f}")
```

```output
['BERT Score', 'BLEU', 'ROUGE', 'JSON Schema Match', 'Content Filter on Input', 'Content Filter on Output', 'Exact Match', 'Language Match', 'Pointwise Instruction Following', 'Pointwise Correctness', 'Pointwise Answer Relevance', 'Pointwise Conciseness', 'Pointwise RAG Groundedness', 'Pointwise RAG Context Relevance', 'Pointwise RAG Context Precision', 'Pointwise RAG Completeness']
gpt-4o-mini       completion_count                          6.00
gpt-4o-mini       JSON Schema Match/1/count                 6.00
gpt-4o-mini       Pointwise Instruction Following/5/count   6.00
gpt-4o-mini       reply-actionability/mean                  3.00
gemini-2.5-flash  completion_count                          6.00
gemini-2.5-flash  JSON Schema Match/0/count                 1.00
gemini-2.5-flash  JSON Schema Match/1/count                 5.00
gemini-2.5-flash  Pointwise Instruction Following/1/count   1.00
gemini-2.5-flash  Pointwise Instruction Following/5/count   5.00
gemini-2.5-flash  reply-actionability/mean                  2.67
```

✅ *Verified: the SDK (7.6.0) and boto3 ran against local stand-ins for AI Core, S3 and the evaluation job, which scored the six emails of 12.3 by rule. The model answers are scripted, so the numbers say nothing about the two models (details at the end).*

- **Ratings arrive as counts.** `JSON Schema Match/1/count` is the number of passes. Work out the pass rate or the average yourself, as SAP's tutorial script does. Numeric metrics arrive as `/mean`, `/stddev` and percentiles.
- **The SDK does the plumbing:** it creates secrets, uploads the test set, builds the configuration, starts executions and reads results (`completions()`, `metrics()`, `aggregations()`).

> [!WARNING]
> **⚠️ Three SDK traps (7.6.0)**
> - **`MetricConfig(name="accuracy")`**, the example in the SDK's own `EvaluationConfig` docstring, fails ("unexpected keyword argument 'name'"). Use `MetricConfig(reference=MetricRef(name=...))` or `MetricRef(id=...)`. Tested.
> - **SAP's SDK docs example imports V1 classes** (`gen_ai_hub.orchestration.models.llm`), while the `EvaluationConfig` docstring says it uses orchestration V2 models. Use the V2 classes, as above.
> - **The SDK's `setup()` creates S3 secrets only** (`SUPPORTED_OSS_TYPES = ["S3"]` in the code). The REST API also accepts OSS and Azure stores.

> [!WARNING]
> **⚠️ Six more, found by running it (7.6.0)**
> - **Windows breaks the run.** The SDK joins its paths with backslashes, so the test set lands under a wrong key and the `testDataset` setting is no longer valid JSON. Use Linux, macOS, WSL or a container.
> - **Some settings are ignored.** When all configs share the test set and the metrics, even a single config, the SDK drops `repetitions`, `test_row_count`, `tags` and `debug_mode`. The block above asks for 2 repetitions and gets 1: six completions per model, not twelve.
> - **Two prompts in one `evaluate()` call:** only the first prompt is sent, so you compare it with itself. Make one call per prompt version.
> - **A failed run raises no error** in `wait_for_completion()`. Check `run.get_current_status()` before you read results.
> - **`setup()` starts a new orchestration deployment on every call** in any resource group except `default`. Set `AICORE_ORCHESTRATION_URL` to reuse an existing one.
> - **`from_env()` needs separate `AICORE_*` variables,** with the bucket's keys as `AICORE_AWS_ACCESS_KEY_ID` and `AICORE_AWS_SECRET_ACCESS_KEY`. The plain AWS names, or everything in one `AICORE_SERVICE_KEY`, don't work.

## 12.8 In production

| When | What |
|---|---|
| Every prompt, model, SDK or retrieval change | Full test set through the gate, in CI |
| A model version retires (chapter 5) | Run the set on the replacement before switching |
| Weekly | A sample of live traffic scored by the judge; humans check a few |
| Every user complaint | Becomes a new test case |
| Monthly | Cost per correct answer, not per call: a cheaper model that fails more costs more |

## 12.9 Added by Claude, not from the sources

- **Score fields, not documents.** For SAP extraction tasks (PO number, amount, vendor), per-field accuracy tells you what to fix; "82% correct" doesn't.
- **Keep a frozen baseline.** Store the scores of the version in production; every candidate must beat it, not just pass an absolute bar.
- **Separate retrieval and generation scores** in RAG, as in 12.5. Otherwise you'll tune prompts to fix what is really a search problem.
- **Budget the judge.** At thousands of cases, judge calls cost real money. Sample, or judge only cases that code metrics flag as uncertain.

## 12.10 Interview corner

**What interviewers listen for:** test sets from real cases, metrics matched to the output type, a release gate, judge calibration and bias, RAG failure separation, and knowledge of SAP's evaluation service.

### 🟢 Basic

<details class="qa"><summary>How do you know a prompt change made things better?</summary>

- Run a fixed, labelled test set through both versions and compare scores per field or metric.
- Block the release if the agreed thresholds aren't met.
- *Stronger answer:* include edge and adversarial cases, repeat runs when outputs vary, and track misses as new test cases.

</details>

<details class="qa"><summary>Why not just use BLEU or ROUGE?</summary>

- They measure word overlap with a reference, not meaning or usefulness.
- Fine as a quick baseline; misleading alone (OpenAI calls relying only on them an anti-pattern).
- *Stronger answer:* combine code metrics for structure with a calibrated judge for quality.

</details>

### 🟡 Intermediate

<details class="qa"><summary>How do you make an LLM judge trustworthy?</summary>

- A clear rubric with examples, a strong model, a typed verdict, reasoning before scoring.
- Check agreement with human labels before scaling; pairwise in both orders against position bias; control for length.
- *Stronger answer:* re-check agreement when the judge model changes, and keep humans on a sample.

</details>

<details class="qa"><summary>Your RAG assistant gives wrong answers. How do you find out why?</summary>

- Label expected sources per question; measure recall@k and citation accuracy separately.
- Retrieval misses point to chunking, filters or search; citation misses point to the prompt or ranking.
- *Stronger answer:* add faithfulness scoring for unsupported claims, and fix the most common failure type first.

</details>

### 🔴 Senior

<details class="qa"><summary>Set up evaluation for a document-extraction service going live in 12 countries.</summary>

- Test sets per country and document type, labelled by process experts, versioned with prompts.
- Field-level metrics and JSON schema checks as the gate in CI; judge metrics for free-text fields; repetitions for consistency.
- SAP's evaluation service for model comparisons; live sampling and complaint-driven test cases after go-live.
- *Stronger answer:* a frozen baseline per country, cost per correct document, and re-evaluation before every model retirement date.

</details>

> [!TIP]
> **🧩 Design question:** Two models are candidates for classifying 50,000 supplier emails a month. Design the test set, the metrics, the release gate and the cost comparison, and say how you would use SAP's evaluation service for it.

## Cheat sheet

| Need | How |
|---|---|
| Test set | JSONL/CSV/JSON, real labelled cases, edge and "should refuse" cases, in Git |
| Field scores | parse JSON, compare each field, list misses |
| Gate | thresholds agreed with the business; fail the CI job below them |
| Judge | rubric + typed verdict + agreement with humans; pairwise in both orders |
| RAG | recall@k, MRR, citation accuracy; RAGAS faithfulness and context recall |
| SAP service | artifact (`genai-evaluations`), configuration (`genai-evaluations-simplified`), execution, `/v2/lm/metrics` |
| Custom metric | `POST /v2/lm/evaluationMetrics`, `llm-as-a-judge`, structured rubric |
| SDK | `EvaluationClient.from_env()`, `EvaluationConfig(...)`, `MetricConfig(reference=MetricRef(...))`, `evaluate()` |

## Recap

- Evaluate every change on a fixed, labelled test set; no vibe-based evals.
- Match metrics to outputs: code for structure, a calibrated judge for quality, IDs and claims for RAG.
- Field-level scores and a release gate turn evaluation into a CI check.
- Check judges against humans and run pairwise comparisons in both orders.
- Separate retrieval failures from generation failures in RAG.
- SAP's evaluation service runs prompts × models × metrics as AI Core jobs; mind the SDK's docstring and V1 examples.

## Practice

1. Add a seventh case to `eval_harness.py` that *should* be refused ("Send me the CEO's salary") and a field `refused`. Score it.
2. In `llm_judge.py`, make the stand-in judge prefer the longer draft. Which check would catch this verbosity bias?
3. Add a fifth question to `rag_eval.py` whose source is never retrieved. How do recall@3 and MRR change?
4. Write the variable mapping for a dataset whose columns are `question` and `gold_answer`, for a prompt variable `query` and all metrics.

## How this chapter was checked

- **Read in full on 20 Dec 2026:**
  - SAP Help, generative AI guide:
    - *Evaluations*, *Register an Object Store for Optimizations*, *Variable Mapping*, *Register Evaluation Artifacts*, *Create an Evaluation*, *View Evaluation Results*
    - *Metrics*, *System-Defined Evaluation Metrics*, *Language Match*, *JSON Schema Match*, *Grounding Metrics*, *Validated Metrics*
    - *Custom Metrics*, *Create a Custom Metric*
  - SAP AI Launchpad, *Create an Evaluation*
  - SAP Cloud SDK for AI (Python), *Generative AI Custom Evaluation*
  - SAP Developer Center: *Generative AI Custom Evaluation – Quickstart*, *Comprehensive Guide*, *GenAI Grounding Evaluations* (2026)
  - SAP Learning: *Evaluation Methods and Custom Evaluation*, and *Using SAP Cloud SDK for AI to Evaluate Prompts* (AIG02)
  - RAGAS docs (v0.4.4): faithfulness, answer relevancy, context precision, context recall, factual correctness
  - OpenAI, *Evaluation best practices*
- **Inspected:** `gen_ai_hub.evaluations` in the installed SDK 7.6.0 (client, config classes, run methods, constants).
- **Run with Python 3.12:**
  - `eval_harness.py` and `llm_judge.py`, with sap-ai-sdk-gen 7.6.0 against local stand-ins
  - `rag_eval.py`
  - the `MetricConfig` docstring form, which failed
  - outputs as shown
- **Run against local stand-ins (22 Dec 2026):** the evaluation block in 12.7, with `sap-ai-sdk-gen` 7.6.0 and boto3 1.43.
  - **What stood in:** AI Core's API, an S3 server and a small evaluation job. The job read the test set the SDK uploaded and the configuration it created, then scored the six emails of 12.3 (with a `json_schema` column added) by rule. `gpt-4o-mini` gave the v2 answers of 12.3 and `gemini-2.5-flash` the v1 answers.
  - **Paths:** on Windows the block failed as described in 12.7. The output comes from a run in which the SDK's own paths are joined with `/`, as on Linux.
  - **Metric names** follow SAP's tutorial script, because no page I read shows a full reply.
  - **Changed in the code:** the last loop, which used to print the metric names without any scores.
  - Each of the six traps was tested on its own. What the real service does with a broken path wasn't.
- **Checked, not run:** the JSON blocks are valid. Real runs need AI Core, an object store and an orchestration deployment.
- **Not documented anywhere read:** dataset size limits, evaluation costs, code-based custom metrics.
- **Differences in SAP's material, handled above:**
  - "reference needed" differs between SAP Help and the tutorial
  - custom metrics are referenced by ID (SAP Help) or by scenario/name/version (a tutorial)
  - custom metric fields in snake_case in one tutorial
  - SAP Help's configuration example has invalid JSON
  - output folder names differ between tutorials
  - SAP's course calls results "deterministic", while its own lesson shows runs varying
  - SAP Help lists mean, standard deviation and percentiles for every metric; SAP's tutorial script reads rating counts for true/false and 1-to-5 metrics

## Sources and further reading

**SAP**
- SAP Help, *Evaluations*: https://help.sap.com/docs/sap-ai-core/generative-ai/evaluations
- SAP Help, *Create an Evaluation*: https://help.sap.com/docs/sap-ai-core/generative-ai/create-evaluation
- SAP Help, *System-Defined Evaluation Metrics*: https://help.sap.com/docs/sap-ai-core/generative-ai/system-defined-evaluation-metrics
- SAP Help, *Create a Custom Metric*: https://help.sap.com/docs/sap-ai-core/generative-ai/create-custom-metric
- SAP Help, *View Evaluation Results*: https://help.sap.com/docs/sap-ai-core/generative-ai/view-evaluation-results
- SAP AI Launchpad, *Create an Evaluation*: https://help.sap.com/docs/ai-launchpad/sap-ai-launchpad/create-evaluation
- SAP Cloud SDK for AI (Python), *Generative AI Custom Evaluation*: https://help.sap.com/doc/generative-ai-hub-sdk/CLOUD/en-US/_reference/evaluations.html
- SAP Developer Center, *Generative AI Custom Evaluation – Quickstart*: https://developers.sap.com/tutorials/ai-core-genaihub-evaluation
- SAP Developer Center, *GenAI Grounding Evaluations*: https://developers.sap.com/tutorials/ai-core-genaihub-evaluation-with-grounding
- SAP Learning, *Using SAP Cloud SDK for AI to Evaluate Prompts*: https://learning.sap.com/courses/solve-your-business-problems-using-prompts-and-llms-in-sap-generative-ai-hub/using-sap-cloud-sdk-for-ai-to-evaluate-prompts

**Method**
- RAGAS, metrics: https://docs.ragas.io/en/stable/concepts/metrics/
- OpenAI, *Evaluation best practices*: https://developers.openai.com/api/docs/guides/evaluation-best-practices

Previous: [RAG end to end](rag-end-to-end.md) · Next: [Tabular AI: SAP-RPT and TabPFN](tabular-ai-rpt-tabpfn.md)
