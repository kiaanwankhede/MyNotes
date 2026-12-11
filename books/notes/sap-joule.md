# SAP Joule

## 1. Joule for Consultants

### 1.1 What Joule for Consultants is

- **Joule for Consultants (J4C):** a conversational AI solution that accelerates SAP projects with expert guidance from SAP's exclusive, current knowledge base.
- It is built for customers' internal IT teams and the consulting partners that support them.
- **It answers; it does not act.**
- J4C first retrieves SAP documents, then generates from them, and cites them.
- **Knowledge base:** 12+ TB of expert-curated SAP knowledge

### 1.2 The console as shown in class

- **Expert Workspace:** create and manage AI experts. Each card shows a role, a custom instruction and a status (*Ready* or *Needs Attention*); **+ New Expert** adds one.

![Expert Workspace, "Create and manage AI experts": + New Expert, a search and a Tags filter, the tabs My Experts (5/25), Expert Library and Shared With Me, and expert cards such as Activate Project Management Expert, Logistics Expert and Manufacturing Expert (Ready), Clean Core Expert (Needs Attention) and Custom Expert, "Guided template to help you create your own expert from scratch"](../sap-joule/images/j4c-expert-workspace.png)

- **Libraries → Prompt Library** (the book icon): ready-made prompts, filtered by role, area and phase.

![Prompt Library, "Discover new prompts by role and area": the filters Role, Area and Phase, the tabs All, Favorites and SAP, and SAP prompt cards such as S/4HANA Legacy System Integration Strategy, CTMS Content Reference Import Limitation Solution, Business Process Automation Best Practices and Cloud Platform Integration Architecture Design, two of them marked with a red heart](../sap-joule/images/j4c-prompt-library.png)

- **Joule** (the diamond icon): the chat. Type the question in *Message Joule…*

![The Joule chat page of the console: "Let's make tomorrow easier.", the Message Joule… box, and the footer "Joule uses AI. Verify results."](../sap-joule/images/j4c-chat-start.png)

### 1.3 Using it well

- **Be specific, give context** (modules, scenario, industry), and **follow up** to drill down. J4C gives high-level insight first.
- Use J4C before raising an SAP support ticket.

### 1.4 Guardrails and limits

- **SAP's responsible-AI principles:** human-first automation that supports employees rather than replacing them.
- If it does not know, it should say so instead of inventing an answer.
- **Knowledge cut-off:** answers note the date the model's training data ends.
- **Web search is an admin setting.** When it is off, J4C answers only from its curated sources.
- **No model choice.** SAP does not publish which LLM runs underneath, and admins cannot change it.

### 1.5 Provisioning and pricing

- **J4C needs its own subaccount.**
- SAP's AI comes in two tiers. **Base AI** is included in SAP cloud subscriptions at no extra cost. **Premium AI** needs AI units. J4C is premium AI.

### 1.6 Where J4C fits among SAP's AI tools

- **J4C** helps functional experts configure, interpret ABAP logic and troubleshoot. **Joule for Developers** helps ABAP professionals inside their tools.
