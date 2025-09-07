# Workflow Audit Report  

## Glossary
- **Identifiers** → Sensitive company-specific data (flagged if present).  
- **Disabled nodes** → Nodes that exist in the workflow but are not executed.  
- **Never-executed nodes** → Nodes that are present but never triggered in analysed runs.  
- **Potential bottleneck** → A node with significantly higher average execution time than others.  
- **AI nodes** → Any workflow nodes calling an LLM or AI model.  
- **Error handling** → Potentially risky nodes and how to mitigate failures.  

---

## Global Summary
- **Total workflows analysed:** 2  
- **Issues by severity:** 🔴 1 High / 🟠 2 Medium / 🟢 3 Low  
- **Overall observations:**  
  - Credential usage is consistently “predefined” or “external”; no inline or hard-coded secrets detected.  
  - One workflow (My Main Workflow) shows a significant performance bottleneck in a single OpenAI node.  
  - Identifiers such as long Google Drive query strings are present and may leak business context if logs are exposed.  
  - AI usage is limited to OpenAI models; token consumption is moderate (423 tokens total) but only partially monitored.  
  - System-level error-handling patterns (retry, fallback, central alerting) are absent in both workflows.  

---

## Workflows Audited

## 1. My Main Workflow
This primary workflow extracts data from Airtable, enriches it with OpenAI sentiment analysis, and writes results to Google Docs and Airtable.

**Workflow Overview**  
- Workflow ID: `DhMNlbRuxzTMROkZ`  
- Executions analysed: 5  
- Average runtime: 5 702 ms  

### Security Findings
| Severity | Count |
|----------|-------|
| 🔴 High  | 0 |
| 🟠 Medium| 2 |
| 🟢 Low   | 3 |

| Node | Issue | Severity |
|------|-------|----------|
| Create a document | Suspicious long string | 🟠 Medium |
| Check Drive | Suspicious long string | 🟠 Medium |
| Check Drive | Auth keyword | 🟢 Low |
| Update Doc | Auth keyword | 🟢 Low |
| Update New Doc | Auth keyword | 🟢 Low |

### Performance Findings

#### Slowest Nodes
| Node | Avg Execution Time (ms) |
|------|-------------------------|
| Message a model | 3 974 |
| Search records | 595 |
| Get document | 361 |

#### Bottlenecks
| Node | Reason |
|------|--------|
| Message a model | Disproportionately high runtime (≈ 70 % of total) |
| Search records | Elevated latency relative to remaining nodes |
| Get document | Elevated latency relative to remaining nodes |

#### Disabled & Never-Executed Nodes
| Node | Status |
|------|--------|
| Create a document | Never executed |
| Loop Over Items | Never executed |
| Update New Doc | Never executed |
| Update record | Never executed |
| Label Comments | Never executed |

*(No disabled nodes detected.)*

### API & Credential Usage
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

All credentials are either predefined or external; no inline or hard-coded secrets identified.

### AI Audit Findings
Two active OpenAI nodes power sentiment analysis.

| Node Name | Node Type | Model | Disabled | Preview | Token Estimate | Avg Execution Time (ms) |
|-----------|-----------|-------|----------|---------|----------------|-------------------------|
| Message a model | @n8n/n8n-nodes-langchain.openAi | gpt-3.5-turbo | false | {"values":[{"content":"=You are a marketing analyst. You’ve been given an array of objects within {{ $json.commentsText }}. For each object, return an emoji sentiment score between -1 and 1 along with a short textual analysis. Output must be valid JSON."}]} | 276 | 3 974 |
| Label Comments | @n8n/n8n-nodes-langchain.openAi | unknown-model | false | =LABELLING PROMPT  You are a social-media sentiment analyst. Classify each Instagram comment as exactly one of: POSITIVE, NEGATIVE, or NEUTRAL. Reply with a JSON array containing only the labels. | 145 | 0 |

Totals for this workflow  
- Total AI nodes: 2  
- Active AI nodes: 2  
- Disabled AI nodes: 0  
- Estimated total tokens: 421  

### Error Handling Findings
| Node | Potential Risk | Type | Recommendation |
|------|---------------|------|----------------|
| Search records | Possible Airtable rate-limit or record-ID mismatch | n8n-nodes-base.airtable | Add input validation, enable `Retry on Fail`, and create an Error Trigger to post Slack alerts. |
| Create a document | Google Docs API error / quota limits | n8n-nodes-base.googleDocs | Validate IDs, enable retries, and add fallback logic if document creation fails. |
| Check Drive | HTTP 5xx / timeout | n8n-nodes-base.httpRequest | Enable `Retry on Fail`, set sensible timeouts, and use `Continue On Error` when appropriate. |
| Get document | Google Docs API error | n8n-nodes-base.googleDocs | Same mitigations as “Create a document”. |
| Update Doc | HTTP 5xx / timeout | n8n-nodes-base.httpRequest | Enable retries and fallback. |
| Update New Doc | HTTP 5xx / timeout | n8n-nodes-base.httpRequest | Enable retries and fallback. |
| Update record | Airtable API error | n8n-nodes-base.airtable | Add error workflow and conditional rollback. |
| Message a model | OpenAI rate limit / network error | @n8n/n8n-nodes-langchain.openAi | Implement retries with exponential back-off and define a fallback model. |
| Label Comments | OpenAI rate limit / network error | @n8n/n8n-nodes-langchain.openAi | Same mitigations as “Message a model”. |

### Recommendations
Although the workflow functions correctly, several improvements would increase robustness and efficiency. Introduce a central Error Trigger sub-workflow to capture failures from Google Drive, Airtable, and OpenAI nodes and notify the team via Slack. Add `Retry on Fail` with exponential back-off to the long-running “Message a model” and “Check Drive” nodes, and consider parallelising non-dependent calls to reduce total latency. Review OpenAI prompts to remove hard-coded project identifiers such as `eclipse_sentiment_report`; migrate them to environment variables to avoid accidental exposure in logs. Finally, continuously monitor token consumption and model versions to prevent unexpected cost spikes or use of deprecated models.

---

## 2. My Sub-Workflow 1
A lightweight helper flow executed by the main workflow to perform minor field editing and (optionally) AI calls.

**Workflow Overview**  
- Workflow ID: `n4UXVTZ9CiywJMOY`  
- Executions analysed: 5  
- Average runtime: 43 ms  

### Security Findings
| Severity | Count |
|----------|-------|
| 🔴 High  | 1 |
| 🟠 Medium| 0 |
| 🟢 Low   | 0 |

| Node | Issue | Severity |
|------|-------|----------|
| AI node | Common username detected in prompt | 🔴 High |

### Performance Findings

#### Slowest Nodes
| Node | Avg Execution Time (ms) |
|------|-------------------------|
| Execute Workflow | 39 |
| When Executed by Another Workflow | 2 |
| Edit Fields | 1 |

#### Bottlenecks
| Node | Reason |
|------|--------|
| *(None detected)* | Overall runtime is < 50 ms; no unstable nodes |

#### Disabled & Never-Executed Nodes
| Node | Status |
|------|--------|
| OpenAI Chat Model | Disabled |
| AI node | Disabled |

*(No never-executed nodes.)*

### API & Credential Usage
| Node | Type | Credential Type |
|------|------|-----------------|
| OpenAI Chat Model | @n8n/n8n-nodes-langchain.lmChatOpenAi | predefined |

No inline, hard-coded, or custom credentials detected.

### AI Audit Findings
All AI nodes are currently disabled; token impact is minimal.

| Node Name | Node Type | Model | Disabled | Preview | Token Estimate | Avg Execution Time (ms) |
|-----------|-----------|-------|----------|---------|----------------|-------------------------|
| OpenAI Chat Model | @n8n/n8n-nodes-langchain.lmChatOpenAi | o3 | true | *(empty prompt)* | 0 | 0 |
| AI node | @n8n/n8n-nodes-langchain.chainLlm | unknown-model | true | =test | 2 | 1 |

Totals for this workflow  
- Total AI nodes: 2  
- Active AI nodes: 0  
- Disabled AI nodes: 2  
- Estimated total tokens: 2  

### Error Handling Findings
| Node | Potential Risk | Type | Recommendation |
|------|---------------|------|----------------|
| OpenAI Chat Model | Risk of rate-limit or API error upon enabling | @n8n/n8n-nodes-langchain.lmChatOpenAi | Before enabling, configure retries and add fallback logic; integrate with central Error Trigger. |
| AI node | Same as above | @n8n/n8n-nodes-langchain.chainLlm | Implement retries, fallback models, and quota monitoring. |

### Recommendations
Prior to enabling the disabled AI nodes, secure the placeholder prompt `=test` to ensure no credentials or test data leak into production. Implement the same retry and central alerting strategy recommended for the main workflow so that any future AI failures in this sub-workflow do not propagate to the parent flow.

---

## Overall Recommendations
Both workflows would benefit from systemic improvements:

- **AI usage:** Monitor token consumption, validate model identifiers (replace `unknown-model`), and store prompts in environment variables to avoid exposing business context. Add fallbacks or caching to reduce the single-node performance bottleneck seen in the main workflow’s OpenAI call.  
- **Error handling:** Establish a reusable Error Trigger (or sub-workflow) that logs failures, retries transient errors, and notifies stakeholders. Apply `Retry on Fail` with exponential back-off to all external API calls, and leverage `Continue On Error` for non-critical branches.  
- **Security hygiene:** Continue using predefined/external credentials and periodically audit for inline secrets. Mask long document titles or Drive query strings that could reveal sensitive project names.  
- **Performance optimisation:** Parallelise independent nodes, enable connection pooling where available, and consider batching input for OpenAI calls to reduce latency and cost.  
Implementing these practices will make the automations faster, safer, and more resilient to third-party failures.