# Workflow Audit Report  

## Glossary
- **Identifiers** → Sensitive company-specific data (flagged if present).  
- **Disabled nodes** → Nodes that exist in the workflow but are not executed.  
- **Never-executed nodes** → Nodes that are present but never triggered in analysed runs.  
- **Potential bottleneck** → A node with significantly higher average execution time than others.  
- **AI nodes** → Any workflow nodes calling an LLM or AI model.  

---

## Global Summary
- **Total workflows analysed:** 2  
- **Total issues by severity:** 🔴 0 / 🟠 2 / 🟢 8  
- **Overall observations:**  
  - No high-severity security issues, but two medium-severity “suspicious long string” findings warrant further scrutiny.  
  - Eight low-severity identifier exposures (mostly “ECLIPSE: RISING”) indicate company references are leaking into node properties.  
  - The “Message a model” OpenAI node in the main workflow dominates runtime (≈ 51 %), making AI usage the single largest performance cost.  
  - Credentials are consistently referenced via “predefined” or “external” stores; no inline, hard-coded, or custom credentials detected.  
  - The sub-workflow is extremely lightweight (≈ 6 ms) with all AI nodes disabled, suggesting unused prototypes that could be removed or documented.  

---

## Workflows Audited

### Workflow “My workflow” Overview
This primary workflow orchestrates Airtable look-ups, Google Docs generation, Drive checks, and AI-driven sentiment analysis.  

- **Workflow ID:** DhMNlbRuxzTMROkZ  
- **Executions analysed:** 5  
- **Average runtime:** 6 244 ms  

---

#### Security Findings
The workflow exposes several low-severity identifiers and two medium-severity long-string parameters, but no high-severity risks.

| Severity | Count |
|----------|-------|
| 🔴 High  | 0 |
| 🟠 Medium | 2 |
| 🟢 Low | 8 |

| Node | Issue | Severity |
|------|-------|----------|
| Search records | Company identifier | 🟢 |
| Search records | Company identifier | 🟢 |
| Create a document | Suspicious long string | 🟠 |
| Check Drive | Suspicious long string | 🟠 |
| Check Drive | Auth keyword | 🟢 |
| Update Doc | Auth keyword | 🟢 |
| Update New Doc | Auth keyword | 🟢 |
| Update record | Company identifier | 🟢 |
| Update record | Company identifier | 🟢 |
| Message a model | Company identifier | 🟢 |

---

#### Performance Findings
Execution time is heavily skewed toward two nodes: “Message a model” (OpenAI) and “Search records” (Airtable). All other nodes collectively contribute < 15 % of runtime.

##### Slowest Nodes
| Node | Avg Execution Time (ms) |
|------|-------------------------|
| Message a model | 3 194 |
| Search records | 2 170 |
| Get document | 369 |

##### Potential Bottlenecks
| Node | Reason |
|------|--------|
| Search records | Disproportionately high runtime |
| Message a model | Disproportionately high runtime |
| Get document | Disproportionately high runtime |

##### Disabled & Never-Executed Nodes
| Node | Status |
|------|--------|
| Create a document | Never Executed |
| Loop Over Items | Never Executed |
| Update New Doc | Never Executed |
| Update record | Never Executed |
| Label Comments | Never Executed |

---

#### API & Credential Usage
| Node | Type | Credential Type |
|------|------|-----------------|
| Search records | n8n-nodes-base.airtable | predefined |
| Create a document | n8n-nodes-base.googleDocs | external |
| Check Drive | n8n-nodes-base.httpRequest | predefined |
| Get document | n8n-nodes-base.googleDocs | external |
| Update Doc | n8n-nodes-base.httpRequest | predefined |
| Update New Doc | n8n-nodes-base.httpRequest | predefined |
| Update record | n8n-nodes-base.airtable | predefined |
| Message a model | @n8n/n8n-nodes-langchain.openAi | predefined |
| Label Comments | @n8n/n8n-nodes-langchain.openAi | predefined |

No inline, hard-coded, or custom credentials detected.

---

#### AI Audit Findings
Two active OpenAI-based nodes power sentiment analysis and comment labelling, accounting for an estimated 421 tokens per run.

| Node Name | Node Type | Model | Disabled | Preview | Token Estimate | Avg Execution Time (ms) |
|-----------|-----------|-------|----------|---------|----------------|-------------------------|
| Message a model | @n8n/n8n-nodes-langchain.openAi | gpt-3.5-turbo | false | =You are a marketing analyst. You’ve been given an array of objects within {{ $json.commentsText }} and must … | 276 | 3 194 |
| Label Comments | @n8n/n8n-nodes-langchain.openAi | unknown-model | false | =LABELLING PROMPT  You are a social-media sentiment analyst. You must classify each Instagram comment as exactly one of … | 145 | 0 |

- **Total AI nodes:** 2  
- **Active AI nodes:** 2  
- **Disabled AI nodes:** 0  
- **Estimated total tokens:** 421  

---

#### Recommendations
The workflow leaks several low-severity identifiers and contains two medium-severity long-string parameters; these should be refactored into environment variables to prevent inadvertent exposure across environments. Significant execution time is spent in the Airtable “Search records” node and the OpenAI “Message a model” node. Optimising the Airtable query (for example, by batching or filtering records) and refining or caching the AI prompt would cut both latency and cost. Because AI usage represents more than half of the total runtime, periodic review of token consumption, model selection, and prompt length is recommended to control spend and ensure compliance with internal AI-governance policies.

---

### Workflow “My Sub-Workflow 1” Overview
A lightweight helper sub-flow triggered by other workflows; it performs minor field transformations and currently contains experimental AI nodes that are disabled.  

- **Workflow ID:** n4UXVTZ9CiywJMOY  
- **Executions analysed:** 5  
- **Average runtime:** 6 ms  

---

#### Security Findings
No security issues detected.

---

#### Performance Findings
Runtime is negligible, and no instability or bottlenecks are present.

##### Slowest Nodes
| Node | Avg Execution Time (ms) |
|------|-------------------------|
| If | 13 |
| When Executed by Another Workflow | 2 |
| Edit Fields | 1 |

##### Potential Bottlenecks
None.

##### Disabled & Never-Executed Nodes
| Node | Status |
|------|--------|
| OpenAI Chat Model | Disabled |
| AI node | Disabled |

---

#### API & Credential Usage
No API nodes detected.

---

#### AI Audit Findings
Two AI nodes are present but fully disabled; they consume no tokens at runtime.

| Node Name | Node Type | Model | Disabled | Preview | Token Estimate | Avg Execution Time (ms) |
|-----------|-----------|-------|----------|---------|----------------|-------------------------|
| OpenAI Chat Model | @n8n/n8n-nodes-langchain.lmChatOpenAi | o3 | true |  | 0 | 0 |
| AI node | @n8n/n8n-nodes-langchain.chainLlm | unknown-model | true | =test | 2 | 1 |

- **Total AI nodes:** 2  
- **Active AI nodes:** 0  
- **Disabled AI nodes:** 2  
- **Estimated total tokens:** 2  

---

#### Recommendations
Although this sub-workflow executes quickly, the presence of unused AI prototype nodes adds maintenance overhead and a small risk of accidental activation. Removing these disabled nodes or documenting their experimental purpose will simplify the flow. Given the minimal functionality and 6 ms runtime, consider merging this helper into the parent workflow to reduce orchestration complexity.

---

## Overall Recommendations
1. **Identifier exposure:** Refactor node properties to reference variables or secrets instead of embedding project names (“ECLIPSE: RISING”) or long search strings to curb information leakage.  
2. **Performance bottlenecks:** Optimise the Airtable “Search records” node (add filters, reduce returned fields) and streamline prompts or switch to lower-cost models for “Message a model” to shrink its 51 % runtime share.  
3. **Credential hygiene:** Continue using predefined/external credential stores but introduce periodic reviews to verify token scope, rotation schedules, and least-privilege settings.  
4. **AI usage risks:** Monitor token consumption (≈ 421 tokens/run) and validate that “unknown-model” configurations are intentional; standardise on approved models and implement guardrails for prompt length.  
5. **Monitoring & maintainability:** Enable execution-time alerts for nodes exceeding expected thresholds, decommission unused nodes/sub-flows, and establish code reviews for prompt changes to maintain workflow quality.