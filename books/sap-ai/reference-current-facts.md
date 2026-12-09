# Reference: Current facts to re-check

*Prices, SKUs, counts, free offers and release changes go out of date fast. This page lists every one the book relies on, with the date it was last checked and the chapter that uses it, so a re-check means opening one page.*

## 53.1 How to re-check


1. Open the chapter's source for the fact (listed in that chapter's *Sources*).
2. If the value changed, update the chapter first, then the row here.
3. Update the chapter's *Last checked* line in its at-a-glance box.

> [!TIP]
> **When to re-check**
> - Before quoting any price, SKU or limit to a customer.
> - After SAP Sapphire (May) and TechEd (autumn), when SAP announces most changes.
> - At each AI-unit or BTP contract renewal.

## 53.2 Prices and SKUs

| Fact | Value | Checked | Chapter |
|---|---|---|---|
| SAP AI Launchpad, standard plan | fixed monthly price per subaccount (billing metric: tenant), whatever the usage | 22 Nov 2026 | [3.12](sap-ai-core-launchpad.md) |
| SAP Document AI, premium edition | sold in blocks of 100 documents; also metered by requests and users; price on request | 21 Nov 2026; metrics 9 Dec 2026 | [SAP Document AI 4.1](../sap-document-ai/tutorial-document-ai-python.md) |

## 53.3 Free offers and end dates

| Fact | Value | Checked | Chapter |
|---|---|---|---|
| SAP AI Launchpad free plan | discontinued on 22 May 2026; a 30-day trial (with generative AI hub) is offered instead | 22 Nov 2026 | [3.12](sap-ai-core-launchpad.md) |
| Generative AI hub | only on the SAP AI Core **extended** plan; plans are standard and extended (enterprise accounts); a 30-day basic trial exists | 21 Nov 2026 | [5.1](tutorial-genai-hub-python.md), [7.1](tutorial-rag-grounding-genai-hub.md) |

## 53.4 Counts and quotas

| Fact | Value | Checked | Chapter |
|---|---|---|---|
| Prompt optimisation dataset | at least 25 and at most 200 examples (JSON artifact); Mistral and DeepSeek models not supported | 22 Nov 2026 | [3.9](sap-ai-core-launchpad.md) |
| Document Translation limits | sync: 500 MB and 40,000 characters (fewer for ja, zh, ko, th); async: 2,500,000 characters; job results kept 3 days | 21 Nov 2026 | [6.4](tutorial-translation-hub-python.md), [6.5](tutorial-translation-hub-python.md) |
| SAP AI Core quotas | at most 50 resource groups and 5 tenant-wide generic secrets per tenant | 21 Nov 2026 | [7.5](tutorial-rag-grounding-genai-hub.md) |

## 53.5 Release changes that alter the steps

| Change | Effect | Checked | Chapter |
|---|---|---|---|
| SAP Cloud SDK for AI (Python) | `sap-ai-sdk-gen` 7.4.1 installed; Responses API since 6.10.0; Gemini needs the `[google]` extra; its LangChain classes need `[all]` | 21 Nov 2026 | [5.2](tutorial-genai-hub-python.md), [5.3](tutorial-genai-hub-python.md) |
| LangChain chains | `create_retrieval_chain`, `RetrievalQA` and `LLMChain` are legacy, in `langchain-classic` since LangChain 1.0; `sap-ai-sdk-gen` 7.5.0 pins `langchain` ~1.4 and `langchain-classic` ~1.0 | 9 Dec 2026 | [7.4](tutorial-rag-grounding-genai-hub.md) |

## How this page was built

- Compiled on 21 Nov 2026 by scanning all 32 chapters for prices, SKUs, counts, dates and limits, outside the interview sections.
- No new sources: every value is copied from its chapter, with the date that chapter checked it.
- Split on 21 Nov 2026 from the single glossary/facts page of the former combined course book: this page keeps the rows whose main chapter is in this book. Links to the other SAP books name the book.
- 9 Dec 2026, at your request: the Orchestration V1 row was removed with the three V1 tutorials. The SAP Document AI row stays here, with its chapter now in the SAP Document AI book.

## Sources

- The chapters linked in each row, and their *Sources* sections.

Previous: [Reference: Glossary](reference-glossary.md) · Next: [SAP AI book introduction](README.md)
