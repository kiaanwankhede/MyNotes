# Hands-on: Translate text and documents with SAP Translation Hub from Python

*Get a token, translate a sentence with the LLM model, translate a PDF while you wait, and run a long document as a job you poll, download and delete.*

## 6.1 Two services, one key

- **SAP Translation Hub** has two parts: **Software Translation** (UI texts of applications) and **Document Translation** (files and text). This chapter uses Document Translation.
- One service key holds the login details and both base URLs. The course's `.env` maps them like this:

```bash
# .env — the field each value comes from in the service key
CLIENT_ID=<uaa.clientid>
CLIENT_SECRET=<uaa.clientsecret>
AUTH_URL=<uaa.url>/oauth/token
DOCTRANS_BASE=<documenttranslation.url>
SOFTWARE_BASE=<softwaretranslation.url>
```

```mermaid
sequenceDiagram
    participant C as Your code
    participant U as Authorization server
    participant T as Document Translation API
    C->>U: POST /oauth/token (client ID + secret)
    U-->>C: access token
    C->>T: POST /api/v1/translation (short text or file)
    T-->>C: translation, right away
    C->>T: POST /api/v1/translation/jobs (long file)
    T-->>C: job ID, status PENDING
    loop until DONE or ERROR
        C->>T: GET /api/v1/translation/jobs/{id}
    end
    C->>T: GET /api/v1/translation/jobs/{id}/result
    T-->>C: translated file (base64)
```

**The same flow, in words**

1. **Get a token.** Your code sends its client ID and secret to the authorization server (`POST /oauth/token`) and gets an access token back (6.2).
2. **Short text or a small file:** send it, with the token, to `POST /api/v1/translation`. The translation comes back in the same reply (6.3, 6.4).
3. **Long file:** send it to `POST /api/v1/translation/jobs` instead. The reply holds only a job ID, with status `PENDING` (6.5).
4. **Wait:** ask for the job's status (`GET /api/v1/translation/jobs/{id}`) every few seconds, until it says `DONE` or `ERROR`.
5. **Download:** when it says `DONE`, fetch `GET /api/v1/translation/jobs/{id}/result`. The file arrives base64-encoded: decode it, store it, then delete the job.

**How machine translation works**

- **Machine translation (MT)** is software that translates text automatically (SAP Help, *Key Terms*). Translation Hub has two engines for it, SAP MT and LLM. Which one to pick: 6.3.
- **SAP MT is a neural machine translation engine.** It learns from *parallel data*: the same text in two languages, side by side (SAP Help, *Types of Training Data*).
  - SAP's own data: its translated technical documentation, UI texts, and support and training documents, in 40 languages. The translations were checked by SAP-certified language experts.
  - Topped up with public parallel data, such as EU legal and health texts, news, subtitles and Wikipedia sentence pairs.
  - So it knows SAP terms: it has seen how SAP's experts translated them.
- **The LLM engine** uses a general large language model. SAP says it rests on the same technology as neural MT, but was trained on huge amounts of general text and code, not built for translation (SAP Help, *Getting the Best Quality from the Machine Translation Engine*).
  - It covers more languages than SAP MT.
  - It can hallucinate, and its quality drops for languages with little training text, so those need a closer review.
- **Inside a neural MT model** *(added by Claude; SAP doesn't publish its engine's design)*:
  - The sentence is cut into tokens (words and word pieces), and each token becomes a vector of numbers.
  - An **encoder** reads the whole source sentence at once, so each word's vector carries its context: *plant* next to *production* means a factory.
  - A **decoder** writes the translation one token at a time. At each step it looks back at the source sentence (*attention*) and at what it has written so far.
  - This encoder-decoder design, the Transformer, was published in 2017 for machine translation. Today's LLMs are built from the same blocks.
- **SAP's rule:** review AI translation before people rely on it. For end-user documentation, plan a post-editing step.

> [!NOTE]
> **Try it for free**
> - SAP Help describes testing the API with a **BTP free tier** account on SAP Business Accelerator Hub.
> - Choose region `us10` or `eu10`, then paste your client ID and secret.

**Set it up and try the UI (as in class, Lecture 17)**

1. **Entitlements:** add SAP Translation Hub with two plans: a service plan for the API and an application plan for the UI. The class picked **free** and **free (Application)**; the free service plan needs the free application subscription.

![BTP cockpit, Add Service Plans for SAP Translation Hub (name document-translation, app name sap-translation-hub): the plans default, free (Free Tier: needs the free application plan, community support only, no SLAs), default (Application) and free (Application, Free Tier); free and free (Application) are ticked, with Add 2 Service Plans (the company name pixelated)](images/translation-hub-entitlements.png)

2. **Instance and subscription:** with Cloud Foundry enabled, create a service instance for the API (here `trans-hub`) and subscribe to the application for the UI. Assign your user the app's role collection, then open it.

![Instances and Subscriptions in the subaccount ai-services: the subscription SAP Translation Hub, plan free, changed on Dec 5, 2026, status Processing; the instance trans-hub, SAP Translation Hub, plan free, Cloud Foundry, scope dev, status Usable](images/translation-hub-subscription.png)

3. **Text Translation:** choose the engine (**SAP MT** or **LLM**), an optional glossary and the target language. Leave the source language empty and it is detected.

![Translation Hub, Text Translation: Translation Engine SAP MT or LLM (LLM selected), Glossary "No Glossary", Source Language "German (detected)" for a German sentence, and the Target Language list open with languages and their codes, from Albanian (sq-AL) to Estonian (et-EE)](images/translation-hub-text-ui.png)

4. **File Translation:** upload a file, wait for *Translation successful*, then download it. The class translated `policy.pdf` from English to German with SAP MT and got a DOCX back.

![File Translation: the supported file types (HTML, Microsoft Office .docx, .xlsx and .pptx, PDF, subtitles .srt and .vtt, text, XLIFF), a maximum file size of 500 MiB and storage of 0 of 600 MiB; Translated Files (1): policy (1).docx, created with AI, source en-US, target de-DE, engine SAP MT, Translation successful](images/translation-hub-file-ui.png)

- **API and UI are separate plans**, entitled and paid for separately. When the translation runs inside your own CAP or RAP app, you need only the service plan (trainer).
- **The course project (as in class):** from SAP's samples on GitHub, which ship a `requirements.txt`. The trainer copied its packages into `pyproject.toml` and ran `uv sync` ([chapter 5.2](tutorial-genai-hub-python.md)). SAP-samples is worth searching for AI examples after the course (trainer).

> [!CAUTION]
> **🔒 Don't hand the service key to an AI assistant**
> - In class, the IDE's assistant turned the downloaded key file into `.env` after its warning about secrets was overruled, so it read the client secret.
> - Copy the values by hand or with a local script. If a secret was shared, create a new key and delete the old one.

## 6.2 Get a token

```python
import os, requests
from dotenv import load_dotenv

load_dotenv()

def get_token(auth_url, client_id, client_secret):
    """Client-credentials token for the Document Translation API."""
    r = requests.post(auth_url, data={"grant_type": "client_credentials"},
                      auth=(client_id, client_secret), timeout=30)
    r.raise_for_status()                     # fail loudly instead of returning None
    return r.json()["access_token"]

token = get_token(os.environ["AUTH_URL"], os.environ["CLIENT_ID"], os.environ["CLIENT_SECRET"])
base = os.environ["DOCTRANS_BASE"]
```

- The course's version prints an error when the token request fails, then still returns `access_token`, which was never set. The next line fails with a confusing error. `raise_for_status()` stops at the real cause.
- Tokens expire. When a call returns **401**, get a new token.

## 6.3 Translate text

```python
def translate_text(base, token, text, target, source=None, model="llm"):
    body = {"targetLanguage": target, "encoding": "plain", "model": model, "data": text}
    if source:
        body["sourceLanguage"] = source        # optional: the service can detect it
    r = requests.post(f"{base}/api/v1/translation", json=body,
                      headers={"Authorization": f"Bearer {token}"}, timeout=60)
    r.raise_for_status()
    return r.json()["data"]

print(translate_text(base, token, "Happy journey to the moon", "fr-FR", "en-US"))
# course run: Bon voyage vers la lune
```

✅ *Verified: this client ran end to end against a local stand-in of the API (details at the end).*

| `model` | Use it for |
|---|---|
| `llm` | Short texts where natural wording matters, such as marketing copy |
| `default` | Machine translation; what the course uses for documents |

- The reply echoes the languages and model, and puts the translation in `data`.
- `encoding` is `plain` for text and `base64` for binary content.
- **As in class (Lecture 17):** the course notebook ran this call. Leaving out `sourceLanguage` still worked, because the language was detected; set it when you know it (trainer).

![The course notebook text_translation_llm.ipynb: requests.post to {translation_base_url}/api/v1/translation with headers and body returns encoding plain, sourceLanguage en-US, targetLanguage fr-FR, model llm and data "Bon voyage vers la Lune"; print(r.json().get("data")) prints "Bon voyage vers la lune"](images/translation-hub-api-text.png)

- **SAP MT or LLM (SAP Help, *Key Terms*):** SAP MT was trained on translations checked by SAP's language experts and is specialised for SAP content and terms. The LLM engine isn't trained on SAP data, so its quality varies by language pair.
  - The trainer's example: a general translator turns *plant* into the botanical word, not the factory. For business terms, use SAP MT or a glossary.
  - SAP MT supports a fixed set of language pairs; the LLM engine covers more languages (trainer; SAP Help's *Translation Providers and Supported Languages* lists both).

## 6.4 Translate a short document (synchronous)

SAP Help's limits for the synchronous API:

| Limit | Value |
|---|---|
| File size | 500 MB |
| Characters | 40,000; lower for Japanese (13,500), Chinese (14,500), Korean (12,500) and Thai (7,000) |
| Stored afterwards? | No. The translation comes back in the response only |

The course sends the same PDF three ways:

| Style | Send | Get back | Pick it when |
|---|---|---|---|
| **JSON body** | the PDF's text in `data` | JSON with translated text | You already have the text and want readable JSON to log |
| **Form-data** | the file as a multipart upload; `Accept: application/octet-stream` | the translated **file as raw bytes** | You want to save or forward the file without decoding |
| **Raw upload** | the file's bytes as the body, `Content-Type: application/pdf`, languages in the query string | JSON with the file in base64 | Your client can't build multipart requests |

```python
# Form-data upload: translated file back as raw bytes
from io import BytesIO
from docx import Document

with open("sample_doc/SAP_BTP_Translation_Hub_DE.pdf", "rb") as f:
    r = requests.post(f"{base}/api/v1/translation",
                      headers={"Authorization": f"Bearer {token}",
                               "Accept": "application/octet-stream"},
                      data={"sourceLanguage": "de-DE", "targetLanguage": "en-US", "model": "default"},
                      files={"file": ("in.pdf", f, "application/pdf")}, timeout=120)
r.raise_for_status()
print("\n".join(p.text for p in Document(BytesIO(r.content)).paragraphs))
```

- In the course run, the German PDF came back as a **Word (DOCX)** file, which is why the code reads it with `python-docx`.
- **Don't set `Content-Type: multipart/form-data` yourself.** `requests` sets it, with the boundary, when you pass `files=`.
- The JSON-body route lost some line structure in the course run ("if: more natural formulations"). The file routes kept whole sentences.

## 6.5 Translate a long document (asynchronous job)

SAP Help's limits for the asynchronous API: **500 MB** and **2,500,000 characters** per file.

```python
import base64, time

def create_job(base, token, path, source, target, model="default"):
    with open(path, "rb") as f:
        r = requests.post(f"{base}/api/v1/translation/jobs",
                          headers={"Authorization": f"Bearer {token}", "Accept": "application/json"},
                          data={"sourceLanguage": source, "targetLanguage": target, "model": model},
                          files={"file": (os.path.basename(path), f, "application/pdf")}, timeout=120)
    r.raise_for_status()
    return r.json()["id"]

def wait_until_done(base, token, job_id, poll=5, timeout=600):
    deadline = time.monotonic() + timeout
    while True:
        r = requests.get(f"{base}/api/v1/translation/jobs/{job_id}",
                         params={"enableRedirect": "false"},
                         headers={"Authorization": f"Bearer {token}"}, timeout=30)
        r.raise_for_status()
        info = r.json()
        if info["status"] != "PENDING":      # DONE or ERROR
            return info
        if time.monotonic() > deadline:
            raise TimeoutError(f"job {job_id} still PENDING after {timeout}s")
        time.sleep(poll)

def get_result_docx(base, token, job_id):
    r = requests.get(f"{base}/api/v1/translation/jobs/{job_id}/result",
                     headers={"Authorization": f"Bearer {token}", "Accept": "application/json"}, timeout=60)
    r.raise_for_status()
    return Document(BytesIO(base64.b64decode(r.json()["data"])))

job = create_job(base, token, "sample_doc/SAP_BTP_Translation_Hub_DE_long_.pdf", "de-DE", "en-US")
info = wait_until_done(base, token, job)
if info["status"] == "DONE":
    doc = get_result_docx(base, token, job)
    requests.delete(f"{base}/api/v1/translation/jobs/{job}",
                    headers={"Authorization": f"Bearer {token}"}, timeout=30).raise_for_status()
```

| Status (SAP Help) | Meaning | What you get |
|---|---|---|
| `PENDING` | Still translating | Progress |
| `ERROR` | Failed | An error object |
| `DONE` | Finished | Progress and where the result is |

- **`enableRedirect=false`** (course notebook): without it, a status call for a finished job answers **HTTP 303** and redirects to the result. With it, you get a plain 200 and fetch the result yourself.
- **Results are kept for three days**, then deleted (SAP Help). Fetch them promptly. Delete a job once you have stored its result.
- In the course run, a 3.9 MB German PDF finished as one job and came back as DOCX.

> [!WARNING]
> **⚠️ Pitfall: listing jobs needs a user token**
> - `GET /api/v1/translation/jobs` (your job history) is a **user-specific** API.
> - It needs a JWT from the *Authorization Code* or *Password Credentials* grant (SAP Help). A client-credentials token like the one above won't do.
> - Deleting follows the token type too (course notebook). With user tokens, only that user's jobs can be deleted; without them, only jobs created without user tokens.

## 6.6 Things to watch

- **Size decides the API, not taste:** check the character count first, then pick sync or async.
  - The trainer's rule of thumb on top: synchronous when the next step needs the text, such as a privacy statement shown before *Agree*; a job when nothing waits for it, such as several uploads at once.
  - Agents don't need translation between their steps; only the person at the end does, so translate once when you present the result (trainer).
- **Glossaries** keep company terms consistent. SAP Help has a page on using the API with a term-aware glossary.
- **Formats:** in the course run, PDFs came back as DOCX. Plan a conversion step if users need PDF again, and check SAP Help's *Supported File Formats* page for yours.
- **A service or a prompt? (Lecture 17)** A model in the generative AI hub translates too: a Responses call with the instruction "You translate the given text to German" answered in German.
  - The orchestration service also has translation modules ([chapter 7.6](tutorial-rag-grounding-genai-hub.md)).
  - The trainer: Translation Hub predates LLMs. With an AI team, a prompt is often enough; SAP MT and glossaries keep SAP terms consistent. The choice is the customer's.
  - Inside Joule, the agent's model already translates a reply or reads an invoice image. These services matter for your own CAP or RAP apps, which call them by API (trainer).

![A notebook cell: responses.create(model="gpt-5.2", instructions="You translate the given text to German", input="What are the key benefits of using SAP Generative AI Hub over directly calling OpenAI or Google APIs?") prints the question in German](images/aicore-llm-translate.png)

> [!IMPORTANT]
> **🏭 In production**
> - Cache the token until shortly before it expires, instead of fetching one per call.
> - Store job IDs. Downloads expire after three days, so a crash between "done" and "downloaded" can lose the result.
> - Machine translation of contracts or policies still needs a person's review before use.
>
> *Added by Claude*

## Check yourself

<details class="qa"><summary>When do you use the synchronous API, and when a job?</summary>

- Synchronous for short files: up to 40,000 characters in most languages.
- A job for long files, up to 2.5 million characters: create, poll, fetch, delete.
- **Stronger answer:** synchronous results are never stored, and job results last three days. Either way, save the result yourself.

</details>

<details class="qa"><summary>Why does listing your jobs fail with the same token that created them?</summary>

- Listing jobs is a user-specific API, and a client-credentials token belongs to the client, not to a user.
- It needs a JWT from the Authorization Code or Password Credentials grant.
- **Stronger answer:** to track jobs without user tokens, store the job IDs yourself when you create them.

</details>

## How this page was checked

- **Course files read in full on 21 Nov 2026:**
  - `README.md` and `requirements.txt`
  - the notebooks `text_translation_llm`, `document_translation_synchronous` and `document_translation_aynchronous`, with the course run's outputs
- **Sample PDFs:** read through the notebooks' outputs only.
- **Not read:** `pyproject.toml` (Drive shows no preview). **Skipped:** `uv.lock` and `.gitignore`.
- **Run on 21 Nov 2026:** the token, text, job, result and delete code. It ran against a **local stand-in server** that mimics the documented requests and replies, not against SAP. The stand-in returned a generated DOCX in base64.
- **Not run against SAP:** every call, which needs a Document Translation key.
- **SAP Help read in full on 21 Nov 2026:**
  - synchronous and asynchronous process documentation (limits, statuses, three-day retention)
  - *User-Specific JSON Web Tokens*
  - *Testing the API with SAP BTP Free Tier*
- **Lecture 17 recording (BT194, 5 Dec 2026):** captions 2:03 to 3:00 read in full: setting up Translation Hub, the UI, the course notebooks and when to use the service.
  - **Review (8 Dec 2026), at your request:** re-read in full against this page. Added the course project's origin (6.1), language pairs (6.3), translation in agent flows and the services' place next to Joule (6.6). The 6 frames are already 1,300 wide.
  - 6 frames at 1080p: 2:21:30, 2:26:30, 2:33:25 and 2:34:40 (6.1), 2:53:45 (6.3) and 2:36:02 (6.6). Pixelated: the company name and avatars.
  - Not shown: the `.env` and key file, which held the client secret.
  - Read on 6 Dec 2026: SAP Help, *Translation Providers and Supported Languages* (the two engines) and *Key Terms* (SAP MT and LLM translation).
- **Added on 9 Dec 2026, at your request:** the flow in 6.1 written out in words, and *How machine translation works* (6.1).
  - Read in full that day: SAP Help, *Key Terms*, *Types of Training Data (Neural Machine Translation Engines)* and *Getting the Best Quality from the Machine Translation Engine*.
  - The encoder-decoder bullets are general knowledge, labelled *added by Claude*; the 2017 date is from the Transformer paper.

## Sources

- Mentors Pool course Drive: `translation-hub` (README, `requirements.txt`, three notebooks, `sample_doc`) (BT059)
- SAP Help, *Synchronous Document Translation API - Process Documentation*: https://help.sap.com/docs/translation-hub/sap-translation-hub/document-translation-api-process-documentation
- SAP Help, *Asynchronous Document Translation API - Process Documentation*: https://help.sap.com/docs/translation-hub/sap-translation-hub/async-document-translation-api-process-documentation
- SAP Help, *User-Specific JSON Web Tokens*: https://help.sap.com/docs/translation-hub/sap-translation-hub/user-specific-json-web-tokens
- SAP Help, *Testing the API with SAP BTP Free Tier*: https://help.sap.com/docs/translation-hub/sap-translation-hub/testing-api-with-sap-btp-free-tier-account
- Mentors Pool course, Lecture 17 recording (BT194)
- SAP Help, *Translation Providers and Supported Languages*: https://help.sap.com/docs/translation-hub/sap-translation-hub/supported-languages
- SAP Help, *Key Terms* (SAP Translation Hub): https://help.sap.com/docs/translation-hub/sap-translation-hub/glossary-concepts
- SAP Help, *Types of Training Data (Neural Machine Translation Engines)*: https://help.sap.com/docs/translation-hub/sap-translation-hub/types-of-training-data
- SAP Help, *Getting the Best Quality from the Machine Translation Engine*: https://help.sap.com/docs/translation-hub/sap-translation-hub/getting-best-quality-from-machine-translation-engine
- Vaswani et al., *Attention Is All You Need* (2017), the Transformer paper: https://arxiv.org/abs/1706.03762

Previous: [Hands-on: Call LLMs through the generative AI hub from Python](tutorial-genai-hub-python.md) · Next: [Hands-on: RAG and document grounding with the generative AI hub](tutorial-rag-grounding-genai-hub.md)
