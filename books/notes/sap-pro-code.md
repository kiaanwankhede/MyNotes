# SAP Pro-Code AI

*Your highlights in the SAP Pro-Code AI book, only the words you highlighted, under section headings. Added one chapter at a time.*

## 1. The SAP GenAI developer role

### 1.1 Five platform rules every SAP AI developer must know

1. **The LLM is never the security check.** The system of record (S/4HANA, SuccessFactors…) enforces authorisation on every call the agent makes.
2. **Agents act as a principal.** On behalf of a user, the user's context and permissions travel with the call (principal propagation)
3. **Read from data products, write through APIs.** Business Data Cloud data products serve reading and analytics (with their own authorisation rules); changes go through the application's APIs, exposed to agents as MCP tools through SAP Integration Suite's MCP gateway.
4. **One gateway for agents.** The Agent Gateway is the central entry for agents: authentication, principal propagation, tenancy and policy. External agents reach Joule agents over A2A.
5. **Not "agents everywhere".** Deterministic logic burns no tokens. SAP expects rules where rules work, and shows AI cost per agent.

> [!CAUTION]
> **🔒 Never let an agent read SAP tables directly or hold a powerful technical user.**
> It bypasses the authorisation the system of record would enforce and makes the agent's permissions impossible to audit.

### 1.2 The first judgement: rules, ML, an LLM or an agent?

| Approach | Use when |
|---|---|
| Relational foundation model | Structured data, classification or regression |
| Classic ML | Time series, anomalies, clustering; or RPT doesn't fit (latency, data locality) |
| LLM, with or without RAG | Unstructured text; one LLM call (plus a retrieval step) is enough |
| Agent | Several steps, planning, tool use, memory, acting over time |

- **Two paths to an agent:** prompt-driven path in Joule Studio, or a pro-code path in your IDE for complex custom logic
- **Pro-code agents, SAP's stack:** the SAP Cloud SDK for AI (Python, Java, TypeScript), a framework such as LangGraph, AG2, CrewAI, Smolagents, Google ADK or Pydantic AI, the generative AI hub, HANA Cloud, and Cloud Foundry or Kyma.
