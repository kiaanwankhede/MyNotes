# SAP Document AI

Notes for an SAP consultant or developer on SAP Document AI: what it is, its editions and plans, its concepts, the basic UI and the workspace, schemas and templates, and calls from code.

* Source: SAP's own documentation for SAP Document AI (SAP Help Portal) and SAP's Developer Center tutorials. Chapter 4, the Python hands-on, comes from the course's `document-ai` code and Lecture 17.
* Every SAP page and tutorial is tracked in `master/master.xlsx` with IDs starting `DX`. The book grows one resource at a time, each one approved first.
* Laid out by concept, in study order, not by SAP's page order:
  * **Overview:** what SAP Document AI is, its three ways in, and where it runs; its service plans, what each includes and how it is metered, upgrades, and where prices and terms are published
  * **Concepts:** standard and custom document types, pretrained models, extractors, schemas and templates, confidence ranges and instant learning, reference data, the words that differ between the basic UI and the workspace, and the file types and languages each route accepts
  * **Hands-on:** extract an invoice from Python, read the result, and check it in code before anyone pays (moved here from the SAP AI book on 9 Dec 2026)
* Related pages in other books: the other Python hands-ons are in [SAP AI chapter 5](../sap-ai/tutorial-genai-hub-python.md) (generative AI hub) and [chapter 6](../sap-ai/tutorial-translation-hub-python.md) (Translation Hub); AI units are in [SAP Joule 2.8](../sap-joule/joule-family.md); BTP environments and multitenancy are in [SAP BTP chapter 8](../sap-btp/btp-subaccount-walkthrough.md).
* Anything not taken from SAP's pages is labelled **Added by Claude**.
