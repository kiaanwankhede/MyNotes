# SAP Pro-Code AI

Build AI agents and apps on SAP with **Python and ABAP**, from S/4HANA to production.

* **For:** a developer who knows Python, classic ABAP from ECC and basic GenAI ideas, and is aiming for an SAP GenAI developer role.
* **Not covered:** Python basics, LLM basics, BTP setup steps, CAP and JavaScript. The LLM and SAP BTP books cover the basics.
* **Self-contained:** topics that also appear in the SAP AI, SAP Joule or MCP books are taught in full here, written for a developer. When one of them changes, both are updated.
* **Level:** starts 🟢 in Part 1 and climbs to 🔴 by Parts 8 and 9. Every chapter carries graded interview questions.
* **Sources:** SAP documentation first (SAP Help, SAP Learning, the SAP Developer Center, SAP-samples on GitHub), then SAP videos read from their transcripts. Every source is tracked in `master/master.xlsx`.
* **Code:** Python snippets are run before they are published. ABAP comes from SAP's samples and is marked *not run* where no system was available.

## The plan

Chapters are written part by part; the ones not yet written are listed here without links.

**Part 1: Orientation** 🟢
1. [The SAP GenAI developer role: what you build, how you decide, what employers ask for](sap-genai-developer-role.md)
2. [Low-code vs pro-code at SAP: SAP Build, Joule Studio, and where code takes over](low-code-vs-pro-code.md)
3. [Clean core and extension options: on-stack ABAP vs side-by-side BTP](clean-core-extension-options.md)

**Part 2: Prompts and models on SAP** 🟢
4. [Prompt templates and SAP's prompt registry](prompt-templates-registry.md)
5. [Choosing a model on SAP: catalogue, versions, cost, speed and fallbacks](choosing-a-model.md)

**Part 3: SAP's AI platform from code** 🟢→🟡
6. [SAP AI Core and AI Launchpad from a developer's view](ai-core-launchpad.md)
7. [SAP Cloud SDK for AI (Python)](cloud-sdk-for-ai-python.md)
8. [The orchestration service](orchestration-service.md)
9. [Structured output and tool calling](structured-output-tool-calling.md)
10. [Embeddings and the HANA Cloud vector engine](embeddings-hana-vector-engine.md)
11. [RAG end to end](rag-end-to-end.md)
12. [Evaluating generative AI](evaluating-generative-ai.md)
13. [Tabular AI: SAP-RPT and TabPFN](tabular-ai-rpt-tabpfn.md)
14. [Documents: Document AI from Python](documents-document-ai-python.md)
15. [Custom models on AI Core](custom-models-ai-core.md)

**Part 4: From ECC to S/4HANA for ABAP developers** 🟡
16. [What changed since ECC](what-changed-since-ecc.md)
17. [Modern ABAP syntax and object-oriented ABAP](modern-abap-syntax-oo.md)
18. [ABAP SQL and code pushdown](abap-sql-code-pushdown.md)
19. [CDS views](cds-views.md)
20. [RAP](rap.md)
21. [OData V4 services and Fiori elements from RAP](odata-v4-fiori-elements-rap.md)
22. [Working in ADT and Git](working-in-adt-and-git.md)
23. [Custom code migration](custom-code-migration.md)

**Part 5: AI inside ABAP** 🟡
24. [ISLM and the ABAP AI SDK](islm-abap-ai-sdk.md)
25. AI-assisted ABAP coding
26. RAP services as safe tools for AI agents

**Part 6: Agents in Python** 🟡→🔴
27. Agent design for business processes
28. LangChain and LangGraph with AI Core models
29. Enterprise APIs as tools
30. MCP: your own server vs Integration Suite's MCP server
31. A2A and multi-agent systems
32. The new Joule Studio from the code side
33. Memory, long-running tasks, retries and idempotence

**Part 7: Data and integration** 🟡→🔴
34. Integration Suite for AI developers
35. Business Data Cloud and Datasphere
36. Business processes as context

**Part 8: Production** 🔴
37. Running Python on BTP
38. Security
39. Responsible AI in code
40. Observability and cost
41. Transports and landscapes: dev → test → production
42. CI/CD

**Part 9: Projects and career** 🔴
43. Projects: clean-core ABAP migration agent, role-based JD assistant, purchase-order exception agent, invoice checking
44. Interview questions and certification prep
