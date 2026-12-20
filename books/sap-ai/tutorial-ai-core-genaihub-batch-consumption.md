# Tutorial: Batch Consumption

*This tutorial demonstrates how to use batch consumption in SAP AI Core to process multiple LLM requests asynchronously. You will submit two batch jobs — one with multiple text requests and one with mixed input types including text, base64 encoded images, and image URLs — and retrieve structured results from your object store.*

> [!TIP]
> **🧪 Do it hands-on in MyBTP**
> - [Batch Consumption](https://kiaanwankhede.github.io/MyBTP/#/practice/item/ai-core-genaihub-batch-consumption): this SAP tutorial as a guided practice, with a check at each step
> - MyBTP is a clickable imitation of the SAP screens: the data, models and SDKs are stand-ins, so results differ from a real SAP AI Core.

<!-- Bruno steps removed on purpose (9 Dec 2026, at Hitesh's request). When a later pass re-reads SAP's tutorial, do not add them back. -->

> **How this chapter is laid out:** the architecture first (15.1), then the input file (15.2–15.4), the upload (15.5), reading the results (15.6) and troubleshooting (15.7). SAP does the other steps only in Bruno: connect to SAP AI Core, register the object store secret, create the batch job, check its status, and manage batch jobs. Those steps and SAP's pre-read are left out at your request.

## You Will Learn
- What the supported input types are and when to use each
- How to structure a JSONL input file with multiple requests of the same input type
- How to structure a JSONL input file containing multiple input types in a single batch
- How to read the results of a batch job

## Prerequisites
1. **BTP Account**  
   Set up your SAP Business Technology Platform (BTP) account.  
   [Create a BTP Account](https://developers.sap.com/group.btp-setup.html)
2. **For SAP Developers or Employees**  
   Internal SAP stakeholders should refer to the following documentation: [How to create BTP Account For Internal SAP Employee](https://me.sap.com/notes/3493139), [SAP AI Core Internal Documentation](https://help.sap.com/docs/sap-ai-core)
3. **For External Developers, Customers, or Partners**  
   Follow this tutorial to set up your environment and entitlements: [External Developer Setup Tutorial](https://developers.sap.com/tutorials/btp-cockpit-entitlements.html), [SAP AI Core External Documentation](https://help.sap.com/docs/sap-ai-core?version=CLOUD)
4. **Create BTP Instance and Service Key for SAP AI Core**  
   Follow the steps to create an instance and generate a service key for SAP AI Core:  
   [Create Service Key and Instance](https://help.sap.com/docs/sap-ai-core/sap-ai-core-service-guide/create-service-key?version=CLOUD)
5. **AI Core Setup Guide**  
   Step-by-step guide to set up and get started with SAP AI Core:  
   [AI Core Setup Tutorial](https://developers.sap.com/tutorials/ai-core-setup.html)
6. An Extended SAP AI Core service plan is required, as the Generative AI Hub is not available in the Free or Standard tiers. For more details, refer to 
[SAP AI Core Service Plans](https://help.sap.com/docs/sap-ai-core/sap-ai-core-service-guide/service-plans?version=CLOUD)
7. You have an object store secret registered in SAP AI Core for one of the following providers:
  - Amazon S3
  - Azure Blob Storage
  - Google Cloud Storage
  - Alibaba Cloud OSS
  For more information, see [Register Your Object Store Secret](https://help.sap.com/docs/AI_CORE)

<!-- SAP's pre-read removed on purpose (9 Dec 2026, at Hitesh's request). When a later pass re-reads SAP's tutorial, do not add it back. -->

## 15.1 Architecture

How a batch job runs, step by step (SAP's example: an online retailer with mixed product inputs):

1. **Collect the requests.** Here, four: a customer review (text), a product image as base64, a product image as a public URL, and a product description.
2. **Put them in one JSON Lines file**, `input-batch-mixed.jsonl`: one line per request, each with its own `custom_id` (15.2 to 15.4).

   A sample file, shortened from SAP's (15.4): four lines, four requests, no commas between lines, and a newline after the last line.

```jsonl
{"custom_id": "request-1", "method": "POST", "url": "/v1/chat/completions", "body": {"model": "gpt-4.1", "messages": [{"role": "user", "content": "Give the sentiment (positive, neutral or negative) of this review: The headphones sound great and arrived on time."}]}}
{"custom_id": "request-2", "method": "POST", "url": "/v1/chat/completions", "body": {"model": "gpt-4.1", "messages": [{"role": "user", "content": [{"type": "text", "text": "Describe this product image."}, {"type": "image_url", "image_url": {"url": "data:image/png;base64,<base64_encoded_product_image>"}}]}]}}
{"custom_id": "request-3", "method": "POST", "url": "/v1/chat/completions", "body": {"model": "gpt-4.1", "messages": [{"role": "user", "content": [{"type": "text", "text": "Describe this product image."}, {"type": "image_url", "image_url": {"url": "https://your-public-cdn.com/product-image.png"}}]}]}}
{"custom_id": "request-4", "method": "POST", "url": "/v1/chat/completions", "body": {"model": "gpt-4.1", "messages": [{"role": "user", "content": "Extract the product name and price: UltraSound Pro Wireless Headphones, $149.99."}], "response_format": {"type": "json_schema", "json_schema": {"name": "Product", "strict": true, "schema": {"type": "object", "properties": {"product_name": {"type": "string"}, "price": {"type": "string"}}, "required": ["product_name", "price"], "additionalProperties": false}}}}}
```

   - Line 1 is plain text; line 2 sends an image as base64; line 3 sends an image as a public link; line 4 asks for structured output with `response_format`.
   - Every line uses the same model, `gpt-4.1`: a batch file allows only one.

3. **Upload the file to your object store**: Amazon S3, Azure Blob Storage, Google Cloud Storage or Alibaba Cloud OSS (15.5).
4. **Create the batch job in SAP AI Core** (`POST /v1/batches`). It finds the file through an `ai://` address, which points at your registered object store secret.
5. **SAP AI Core processes the requests in the background** (asynchronously), sending each one to the model provider (here azure-openai). You don't wait for an answer; you check the job's status until it is `COMPLETED`.
6. **Collect the results** from the object store: one file, `output/<batch_id>/output.jsonl`, with one line per request. Lines can come back in any order, so match each to its input by `custom_id` (15.6).

## 15.2 Prepare Your Input File

Batch jobs require a **JSON Lines (`.jsonl`)** file as input. Each line is a self-contained JSON object representing one inference request. Lines must not be separated by commas, and the file must end with a newline after the last line.

### Required Fields Per Line

| Field | Description |
|---|---|
| `custom_id` | Unique identifier for the request. Used to match each response to its input. |
| `method` | HTTP method. Only `POST` is supported. |
| `url` | Inference endpoint. Only `/v1/chat/completions` is supported. |
| `body` | Request body. Must include `model` and `messages`. Add `response_format` for structured output requests. |

> **Note:** All requests in the file must use the same model.

### Supported Input Types

The batch service supports three input types. Each uses a different structure for the `body.messages[].content` field.

**Standard Text Input**

The `content` field is a plain string. Use this for text documents, Q&A, classification, or summarisation.

```json
{
  "role": "user",
  "content": "Your prompt text here."
}
```

**Base64 Encoded Image Input**

The `content` field is an array containing a text prompt and an image as a base64-encoded data URI. Use this when your image is stored locally or is not publicly accessible.

```json
{
  "role": "user",
  "content": [
    { "type": "text", "text": "Describe this image." },
    { "type": "image_url", "image_url": { "url": "data:image/png;base64,<base64_string>" } }
  ]
}
```

> **Note:** Base64 encoding increases the size of your JSONL file. For large images, prefer the image URL approach where possible.

**Image URL Input**

The `content` field is an array containing a text prompt and a publicly accessible image URL. The LLM provider fetches the image at processing time.

```json
{
  "role": "user",
  "content": [
    { "type": "text", "text": "Describe this image." },
    { "type": "image_url", "image_url": { "url": "https://your-public-cdn.com/image.png", "detail": "high" } }
  ]
}
```

> **Important:** The image URL must be reachable by the LLM provider's servers at processing time — not just from your browser. GitHub raw URLs, internal network URLs, and short-expiry presigned URLs will fail with a `400` error. Use stable public CDN or object store URLs.

## 15.3 Batch Example 1 — Multiple Requests of the Same Input Type

The `input-batch-text.jsonl` file contains three text requests in a single batch job.

**request-1** 

```jsonl
{"custom_id": "request-1", "method": "POST", "url": "/v1/chat/completions", "body": {"model": "gpt-4.1", "messages": [{"role": "system", "content": "You are a helpful assistant"}, {"role": "user", "content": "What is SAP AI Core and what are its key capabilities?"}]}}
```

**request-2**

```jsonl
{"custom_id": "request-2", "method": "POST", "url": "/v1/chat/completions", "body": {"model": "gpt-4.1", "messages": [{"role": "system", "content": "You are a helpful assistant"}, {"role": "user", "content": "What is Agentic AI and how does it differ from traditional AI systems?"}]}}
```

**request-3** 

```jsonl
{"custom_id": "request-3", "method": "POST", "url": "/v1/chat/completions", "body": {"model": "gpt-4.1", "messages": [{"role": "system", "content": "You are a helpful assistant"}, {"role": "user", "content": "Given the following context about a facility management company:\n---\n Facility Solutions manages over 500 commercial buildings across 12 cities. Their services include HVAC maintenance, cleaning, security, and emergency repairs. They receive an average of 200 service requests daily and prioritise them based on urgency and SLA levels.\n---\nBased on this context, what AI use cases would be most valuable to implement?"}]}}
```

> **Note:** `request-3` demonstrates how to pass a short context passage alongside a question. The context is embedded directly in the `user` message — no special formatting is required by the batch service.

## 15.4 Batch Example 2 — Multiple Requests of Different Input Types

The `input-batch-mixed.jsonl` file contains four requests — one per input type.

**request-1 — Standard Text**

```jsonl
{"custom_id": "request-1", "method": "POST", "url": "/v1/chat/completions", "body": {"model": "gpt-4.1", "messages": [{"role": "system", "content": "You are a helpful assistant"}, {"role": "user", "content": "Analyse the following customer review and return a JSON with keys: \"sentiment\" (`positive`, `neutral`, `negative`), \"category\" (`product_quality`, `delivery`, `customer_service`, `pricing`, `general`), and \"summary\" (one sentence). Return only a valid compact JSON string.\n\nReview:\n---\nI recently purchased the wireless headphones and I am extremely satisfied with the sound quality. The noise cancellation works brilliantly, battery life lasts a full day, and delivery was prompt. Highly recommend!\n---"}]}}
```

**request-2 — Base64 Encoded Image**

```jsonl
{"custom_id": "request-2", "method": "POST", "url": "/v1/chat/completions", "body": {"model": "gpt-4.1", "messages": [{"role": "system", "content": "You are a helpful assistant"}, {"role": "user", "content": [{"type": "text", "text": "This is a product image from our retail catalogue. Describe the product, its appearance, colour, and whether the image quality is suitable for a product listing."}, {"type": "image_url", "image_url": {"url": "data:image/png;base64,<base64_encoded_product_image>"}}]}], "max_tokens": 1000}}
```

**request-3 — Image URL**

```jsonl
{"custom_id": "request-3", "method": "POST", "url": "/v1/chat/completions", "body": {"model": "gpt-4.1", "messages": [{"role": "system", "content": "You are a helpful assistant"}, {"role": "user", "content": [{"type": "text", "text": "This is a product image from our online catalogue. Describe the product, its key visual attributes, and whether it appears suitable for a retail product listing."}, {"type": "image_url", "image_url": {"url": "https://your-public-cdn.com/product-image.png", "detail": "high"}}]}], "max_tokens": 1000}}
```

**request-4 — Structured Output**

```jsonl
{"custom_id": "request-4", "method": "POST", "url": "/v1/chat/completions", "body": {"model": "gpt-4.1", "messages": [{"role": "system", "content": "You are a helpful assistant"}, {"role": "user", "content": "Extract the product details from the following description:\n---\nProduct: UltraSound Pro Wireless Headphones. Premium over-ear headphones with 40-hour battery life and active noise cancellation. Available in Midnight Black and Arctic White. Currently in stock. Rated 4.7 out of 5 by over 2,300 customers. Price: $149.99.\n---"}], "response_format": {"type": "json_schema", "json_schema": {"name": "ProductDetailsResponse", "strict": true, "schema": {"type": "object", "properties": {"product_name": {"type": "string"}, "category": {"type": "string"}, "price": {"type": "string"}, "availability": {"type": "string"}, "rating": {"type": "string"}}, "required": ["product_name", "category", "price", "availability", "rating"], "additionalProperties": false}}}}}
```

> **Note:** For `request-2`, replace `<base64_encoded_product_image>` with your actual base64 image string. For `request-3`, replace the URL with a stable, publicly accessible URL reachable by the LLM provider's servers.

## 15.5 Upload Your Input File to the Object Store

Upload your input file to your object store. SAP AI Core accesses it using the `ai://` URI scheme, which maps to a registered object store secret.

**How to upload, step by step (Amazon S3, with the AWS CLI):**

1. **Get the bucket's keys.** BTP cockpit → your Object Store instance → its service key. You need the access key ID, the secret access key, the bucket name and the region. Use a key with **write** rights.
2. **Give the keys to the AWS CLI** (once):

```bash
aws configure --profile batch        # paste the access key ID, the secret access key and the region
```

3. **Copy the file into the bucket**, under the folder your object store secret points at (its path prefix), plus a folder for inputs:

```bash
aws s3 cp input-batch-mixed.jsonl s3://<bucket>/<path-prefix>/batch_input/input-batch-mixed.jsonl --profile batch
```

4. **Check it is there:**

```bash
aws s3 ls s3://<bucket>/<path-prefix>/batch_input/ --profile batch
```

5. **Now write the same place as an `ai://` address.** The object store secret (prerequisite 7, here named `batch-consumption`) already holds the bucket and the path prefix, so you give only the secret name and the rest of the path:

| What | Value |
|---|---|
| Where the file really is | `s3://<bucket>/<path-prefix>/batch_input/input-batch-mixed.jsonl` |
| The same file for SAP AI Core | `ai://batch-consumption/batch_input/input-batch-mixed.jsonl` |

- SAP explains the same mapping in [chapter 32](tutorial-ai-core-data.md): `ai://mys3/data/jan` "translates as" the path prefix of the secret `mys3`, then `/data/jan`.
- **Other stores:** for Azure Blob Storage, Google Cloud Storage or Alibaba Cloud OSS, upload with that provider's own tool or console. The `ai://` address works the same way, through that store's secret.


**URI Format**

```
ai://<object_store_secret_name>/<file_path>/<file_name>.jsonl
```

**Examples:**

```
ai://batch-consumption/batch_input/input-batch-text.jsonl
ai://batch-consumption/batch_input/input-batch-mixed.jsonl
```

> **Note:** Decide on your output folder URI now: the batch job writes its results there. The output URI must end with `/`.

**Example output URI:**

```
ai://batch-consumption/batch_output/
```

## 15.6 Retrieve and Interpret Your Results

Once the batch status is `COMPLETED`, download the output file from your object store.

**Output File Location**

```
ai://batch-consumption/batch_output/<batch_id>/output.jsonl
```

If any individual requests failed, an error file is written alongside:

```
ai://batch-consumption/batch_output/<batch_id>/error.jsonl
```

> **Note:** A `COMPLETED` status means the batch as a whole was processed. Individual requests may still have failed. Always check `response.status_code` for every line in the output file.

### Results: Batch Example 1

The output file contains three response lines — one per text request. Output order is not guaranteed — always use `custom_id` to match responses to inputs.

```jsonl
{"custom_id": "request-1", "response": {"body": {"choices": [{"message": {"content": "SAP AI Core is a service within the SAP Business Technology Platform that enables lifecycle management of AI functions. Key capabilities include training and deploying AI models at scale, serving LLM inference via the Generative AI Hub, and providing observability for deployed AI workloads."}}]}, "status_code": 200}, "error": null}
{"custom_id": "request-3", "response": {"body": {"choices": [{"message": {"content": "Valuable AI use cases for ProCare include: 1) Automated request triage using NLP to classify and route service requests by urgency and SLA. 2) Predictive maintenance to anticipate equipment failures. 3) Intelligent scheduling to assign technicians based on location and workload. 4) Sentiment analysis on customer communications to proactively identify dissatisfied clients."}}]}, "status_code": 200}, "error": null}
{"custom_id": "request-2", "response": {"body": {"choices": [{"message": {"content": "Agentic AI refers to systems that autonomously plan and execute sequences of actions to achieve a goal — using tools, APIs, or other AI models — with minimal human intervention. Unlike traditional AI that maps a single input to a single output, agentic systems maintain goals across multiple steps, adapt based on intermediate results, and interact with external environments."}}]}, "status_code": 200}, "error": null}
```

| `custom_id` | Status | Output |
|---|---|---|
| `request-1` | ✅ `200` | Description of SAP AI Core and its capabilities |
| `request-2` | ✅ `200` | Explanation of Agentic AI vs traditional AI |
| `request-3` | ✅ `200` | AI use case recommendations based on the provided context |

### Results: Batch Example 2

The output file contains four response lines — one per input type.

```jsonl
{"custom_id": "request-1", "response": {"body": {"choices": [{"message": {"content": "{\"sentiment\":\"positive\",\"category\":\"product_quality\",\"summary\":\"The customer is highly satisfied with the sound quality, noise cancellation, battery life, and delivery of the wireless headphones.\"}"}}]}, "status_code": 200}, "error": null}
{"custom_id": "request-4", "response": {"body": {"choices": [{"message": {"content": "{\"product_name\":\"UltraSound Pro Wireless Headphones\",\"category\":\"Electronics\",\"price\":\"$149.99\",\"availability\":\"In stock\",\"rating\":\"4.7 out of 5\"}"}}]}, "status_code": 200}, "error": null}
{"custom_id": "request-2", "response": {"body": {"choices": [{"message": {"content": "The image appears to show a small graphical icon rather than a full product photograph. The image resolution is not suitable for a retail product listing. Please provide a high-resolution product photograph."}}]}, "status_code": 200}, "error": null}
{"custom_id": "request-3", "response": {"body": {"choices": [{"message": {"content": "The image shows a pair of over-ear wireless headphones in Midnight Black. The earcups are large and padded with a sleek matte finish. The product is well-lit against a clean white background, making it suitable for a retail product listing."}}]}, "status_code": 200}, "error": null}
```

| `custom_id` | Input Type | Status | Key Output |
|---|---|---|---|
| `request-1` | Standard text | ✅ `200` | `sentiment: positive`, `category: product_quality` with one-line summary |
| `request-2` | Base64 image | ✅ `200` | Placeholder image flagged as unsuitable — provide a real product photo |
| `request-3` | Image URL | ✅ `200` | Visual description of headphones — suitable for catalogue listing |
| `request-4` | Structured output | ✅ `200` | Typed JSON with product_name, category, price, availability, rating |

> **Note:** `status_code: 200` means the request was processed without error. It does not mean the LLM produced the output you expected — always review the `content` field.

## 15.7 Troubleshooting

**Error Codes**

| Error Code | Description | Resolution |
|---|---|---|
| `invalid_json_line` | One or more lines could not be parsed as valid JSON. | Validate each line with a JSON parser before uploading. |
| `too_many_tasks` | Requests in the file exceed the 100,000 limit. | Split into smaller files and submit separate batch jobs. |
| `url_mismatch` | A line has a URL that does not match `/v1/chat/completions`. | Ensure all lines use the same endpoint. |
| `model_not_found` | The model name in the `model` field was not found. | Verify the model name matches a valid deployment in your resource group. |
| `duplicate_custom_id` | Two or more requests share the same `custom_id`. | Ensure all `custom_id` values are unique across the file. |
| `empty_file` | The input file contains no requests. | Ensure the file has at least one valid JSON line. |
| `model_mismatch` | The `model` field differs across lines. | All requests in a batch file must use the same model. |
| `invalid_request` | A line is missing required fields or has an invalid schema. | Check that all lines include `custom_id`, `method`, `url`, and `body`. |

> **Note:** Input JSONL files must be encoded as plain **UTF-8**. Files saved with a Byte-Order-Mark (BOM) — common on Windows — will fail validation. Save explicitly as UTF-8 without BOM.

Previous: [Tutorial: Using Multimodal inputs with GPT4o for Image Recognition on SAP AI Core](tutorial-ai-core-gpt4o-consumption.md) · Next: [Tutorial: Retrieval Augmented Generation using generative-ai-hub-sdk and HANA vector search](tutorial-ai-core-genai-hana-vector.md)
