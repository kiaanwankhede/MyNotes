# SAP AI

Notes for an SAP consultant or developer on SAP's AI stack: SAP's AI strategy and platform, how machine learning and large language models work, responsible AI, and Python code against SAP AI Core's generative AI hub and SAP Translation Hub. SAP Document AI has its own book: [SAP Document AI](../sap-document-ai/what-is-sap-document-ai.md).

* Source: a live course, *BTP Foundation & SAP Artificial Intelligence Training* (Mentors Pool, batch of 27 Sep 2026): recordings, slides, notes and assignments.
* Every lecture and file is tracked in `master/master.xlsx` with IDs starting `BT`.
* One of three SAP books made from that course: [SAP BTP](../sap-btp/cloud-computing-service-models.md), **SAP AI** (this book) and [SAP Joule](../sap-joule/joule-for-consultants.md). A link into another book names it, for example *SAP Joule 3.3*.
* Laid out by concept, in study order, not by lecture:
  * **SAP AI:** SAP's AI strategy and platform
  * **Responsible AI:** ethics, regulation and SAP's AI terms
  * **SAP AI Core and AI Launchpad:** where SAP's models run, workspaces and resource groups, the model library, prompt editor and management, rate limits and cost, and a hands-on orchestration pipeline built in AI Launchpad
  * **SAP AI Services: Hands-On:** Python code that calls the generative AI hub and SAP Translation Hub, and RAG with SAP HANA Cloud or AI Launchpad grounding
  * **AI Core Tutorials (SAP Developer Center):** one page per SAP tutorial for SAP AI Core, in SAP's own words and screenshots (CC BY 4.0): setup, the generative AI hub and orchestration (V2 only), evaluation and prompt optimization, tabular AI, classic ML, and ABAP with ISLM
  * **AI Launchpad Tutorials (SAP Developer Center):** setting up the generative AI hub in SAP AI Launchpad and the SAP AI Core basic trial, in SAP's own words and screenshots
  * **Reference:** a glossary and the current facts (prices, quotas, dates) to re-check
* New to AI? Read the LLM book's chapters 2 to 5 first (machine learning basics, how a language model answers, the model in practice, prompt engineering): [LLM book](../llm/ai-ml-deep-learning-genai.md). They moved there from this book on 8 Dec 2026.
* Section numbers follow the chapter's position in this list. Renumbered on 8 Dec 2026, when chapters 2 to 5 moved to the LLM book, and again on 9 Dec 2026, when the SAP Document AI hands-on moved to its own book and the three deprecated V1 orchestration tutorials were removed. Renumbered once more on 9 Dec 2026, when the three orchestration V2 tutorials were merged into chapter 12: chapters 15 onward moved up by two. Renumbered again on 9 Dec 2026, when the three custom evaluation tutorials were merged into chapter 20: chapters 23 onward moved up by two. On 9 Dec 2026 SAP's pre-reads were also removed from the tutorial chapters at your request; in chapters 12, 13, 14, 16, 20, 22, 23, 24, 25 and 27 the later sections moved up by one. On 10 Dec 2026 the tutorial *Set Up Tools to Connect With and Operate SAP AI Core* (chapter 8) was merged into 3.2 and 3.3 at your request and removed: chapters 9 onward moved up by one. Older notes and the master's history may still quote the old numbers. On 17 Dec 2026 the custom evaluation chapter was split back into its three SAP tutorials (19 to 21), at your request, so chapters 20 to 48 became 22 to 50.
* Reading paths for each role, across all three books, are on the [SAP BTP book's introduction](../sap-btp/README.md).
* Anything not taught in the course is labelled **Added by Claude**, and every claim about the current state of an SAP product is web-checked and dated.
