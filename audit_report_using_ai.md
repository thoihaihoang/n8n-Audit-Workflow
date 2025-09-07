# Workflow Audit Report  

## Glossary
- **Identifiers** → Sensitive company-specific data (flagged if present).  
- **Disabled nodes** → Nodes that exist in the workflow but are not executed.  
- **Never-executed nodes** → Nodes that are present but never triggered in analysed runs.  
- **Potential bottleneck** → A node with significantly higher average execution time than others.  
- **AI nodes** → Any workflow nodes calling an LLM or AI model.  
- **Error handling** → Potentially risky nodes and how to mitigate failures.  
- **Node naming** → Nodes left with default or unclear labels (e.g. “Node1”, “Node2”) that reduce maintainability.  

---

## Global Summary
- **Total workflows analysed:** 2  
- **Total issues by severity:** 🔴 1  / 🟠 2 / 🟢 3  
- **Overall observations:**  
  - Credential hygiene is generally good, but several HTTP and Google Docs nodes expose inline query strings that could leak identifiers.  
  - Performance variance is concentrated in Airtable look-ups and OpenAI calls; both sub-workflows execute quickly and stably.  
  - Two disabled AI nodes still exist and should be removed to prevent accidental activation.  
  - Only one generic node name (“If”) remains across all workflows.  
  - None of the workflows implements explicit retry, fallback, or global error-trigger logic.  

---

# Workflows Audited

## 1. My Main Workflow
This primary workflow orchestrates sentiment analysis: it fetches Airtable records, generates Google Docs reports, and classifies comments with OpenAI.

### Workflow Overview
- **Workflow ID:** DhMNlbRuxzTMROkZ  
- **Executions analysed:** 14  
- **Average runtime:** 6 659 ms  

---

### Security Findings

| Severity | Count |
|:---------|------:|
| 🔴 High  | 0 |
| 🟠 Medium| 2 |
| 🟢 Low   | 3 |

| Node               | Issue                         | Severity |
|--------------------|------------------------------|----------|
| Create a document  | Suspicious long string in URL | 🟠 |
| Check Drive        | Suspicious long string in URL | 🟠 |
| Check Drive        | OAuth keyword in body         | 🟢 |
| Update Doc         | OAuth keyword in body         | 🟢 |
| Update New Doc     | OAuth keyword in body         | 🟢 |

---

### Performance Findings
Overall runtime is dominated by two nodes: OpenAI “Message a model” (≈52 % of time) and Airtable “Search records”.

#### Slowest Nodes

| Node              | Avg Execution Time (ms) | Recommendation |
|-------------------|------------------------:|----------------|
| Message a model   | 3 483 | Batch messages where possible, shorten prompts, or switch to a lower-latency model (e.g. gpt-3.5-turbo-1106). |
| Search records    | 1 983 | Add Airtable views with indexed filters and retrieve only required fields to cut transfer time. |
| Get document      | 418 | Use direct Drive file IDs instead of searching each run; this removes network round-trips. |

#### Potential Bottlenecks

| Node            | Reason                                      | Recommendation |
|-----------------|---------------------------------------------|----------------|
| Search records  | High execution variance (σ² = 7 113 236)    | Enable HTTP keep-alive and paginate record requests. |
| Message a model | Consumes 52 % of workflow runtime           | Stream responses or add a cache layer keyed by hash of the prompt. |
| Define Formatting | High variance despite low mean time        | Pre-compute constant template strings outside of the node to avoid repeated parsing. |

#### Disabled & Never-Executed Nodes

| Node                | Status          |
|---------------------|-----------------|
| Create a document   | Never Executed  |
| Loop Over Items     | Never Executed  |
| Update New Doc      | Never Executed  |
| Update record       | Never Executed  |
| Label Comments      | Never Executed  |

---

### API & Credential Usage

| Node            | Type                                       | Credential Type |
|-----------------|--------------------------------------------|-----------------|
| Search records  | n8n-nodes-base.airtable                    | Pre-defined |
| Create a document | n8n-nodes-base.googleDocs                | External |
| Check Drive     | n8n-nodes-base.httpRequest                 | Pre-defined |
| Get document    | n8n-nodes-base.googleDocs                  | External |
| Update Doc      | n8n-nodes-base.httpRequest                 | Pre-defined |
| Update New Doc  | n8n-nodes-base.httpRequest                 | Pre-defined |
| Update record   | n8n-nodes-base.airtable                    | Pre-defined |
| Message a model | @n8n/n8n-nodes-langchain.openAi            | Pre-defined |
| Label Comments  | @n8n/n8n-nodes-langchain.openAi            | Pre-defined |

Inline Google query strings are visible—mask or parameterise them to avoid leaking identifiers.

---

### AI Audit Findings
Two active OpenAI nodes process language tasks, consuming an estimated 421 tokens per execution run.

| Node Name        | Node Type                              | Model            | Disabled | Preview                                                                                                                                                                                                                                                                                       | Token Estimate | Avg Execution Time (ms) |
|------------------|----------------------------------------|------------------|----------|------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|---------------:|------------------------:|
| Message a model  | @n8n/n8n-nodes-langchain.openAi        | gpt-3.5-turbo    | false    | =«You are a marketing analyst. You’ve been given an array of objects within {{ $json.commentsText }}. Analyse sentiment for each item and respond with JSON keys “comment” and “sentiment” (positive, neutral, negative). If any value is missing, return “neutral”. Do **not** add extra keys.» | 276 | 3 483 |
| Label Comments   | @n8n/n8n-nodes-langchain.openAi        | gpt-3.5-turbo    | false    | =«You are a social-media sentiment analyst. Classify each Instagram comment as one of: positive, neutral, negative, question. Return a compact JSON array with “commentId” and “label”.»                                                                                                        | 145 | 0 |

- **Total AI nodes:** 2  
- **Active AI nodes:** 2  
- **Disabled AI nodes:** 0  
- **Estimated total tokens per run:** 421  

---

### Node Naming Findings
Most nodes follow clear verb-noun naming. One default label remains.

| Node | Issue |
|------|-------|
| If   | Generic name – rename to something descriptive such as “Has Existing Report ?”. |

---

### Error Handling Findings
No retry or fallback logic exists, so any external failure will halt the workflow.

| Node             | Potential Risk                    | Type                                    | Recommendation |
|------------------|-----------------------------------|-----------------------------------------|----------------|
| Search records   | API/network failure               | n8n-nodes-base.airtable                 | Enable “Retry on Fail”, add an Error Trigger for alerts, and validate record IDs. |
| Create a document| Rate limit or permission failure  | n8n-nodes-base.googleDocs               | Wrap in “Continue On Error” plus retry; send alerts on failure. |
| Check Drive      | HTTP errors / time-outs           | n8n-nodes-base.httpRequest              | Set time-outs, enable retry, and catch 4xx/5xx responses. |
| Get document     | Missing file ID                   | n8n-nodes-base.googleDocs               | Validate ID, add fallback branch if not found. |
| Update Doc       | HTTP rate limit                   | n8n-nodes-base.httpRequest              | Add exponential back-off and Error Trigger. |
| Update New Doc   | HTTP rate limit                   | n8n-nodes-base.httpRequest              | Same as above. |
| Update record    | Invalid Airtable record           | n8n-nodes-base.airtable                 | Validate inputs; retry transient 5xx errors. |
| Message a model  | OpenAI quota / 429 or 500 errors  | @n8n/n8n-nodes-langchain.openAi         | Implement fallback model, retry failed calls, and log error details. |
| Label Comments   | Same as above                     | @n8n/n8n-nodes-langchain.openAi         | Same as above. |

---

### Recommendations
The main workflow would benefit from a unified error-handling branch that retries transient failures and sends Slack alerts. Implement batching for Airtable and OpenAI nodes to reduce execution time, rename the lone generic “If” node for clarity, and mask inline Drive query strings to protect identifiers. Given active AI usage, add cost-tracking mechanisms and token limits to avoid unexpected overruns.

---

## Quick Checklist – Main Workflow
| Area                           | Status |
|--------------------------------|:------:|
| Security hardening             | ⚠️ |
| Performance bottlenecks        | ⚠️ |
| Disabled/never-executed nodes  | ⚠️ |
| Credential hygiene             | ✅ |
| AI usage monitoring            | ⚠️ |
| Node naming clarity            | ⚠️ |

---

## 2. My Sub-Workflow 1
Lightweight helper that prepares data and (optionally) calls OpenAI before triggering another workflow.

### Workflow Overview
- **Workflow ID:** n4UXVTZ9CiywJMOY  
- **Executions analysed:** 20  
- **Average runtime:** 30 ms  

---

### Security Findings

| Severity | Count |
|:---------|------:|
| 🔴 High  | 1 |
| 🟠 Medium| 0 |
| 🟢 Low   | 0 |

| Node   | Issue             | Severity |
|--------|-------------------|----------|
| AI node| Hard-coded “=test”| 🔴 |

---

### Performance Findings
All nodes finish well under 50 ms; no hotspots identified.

#### Slowest Nodes

| Node                       | Avg Execution Time (ms) | Recommendation |
|----------------------------|------------------------:|----------------|
| Execute Workflow           | 39 | Execution time is acceptable; no action required unless downstream calls slow. |
| If                         | 13 | Acceptable. |
| When Executed by Another Workflow | 1 | N/A |

#### Potential Bottlenecks
*No unstable nodes detected.*

#### Disabled & Never-Executed Nodes

| Node               | Status   |
|--------------------|----------|
| OpenAI Chat Model  | Disabled |
| AI node            | Disabled |

---

### API & Credential Usage

| Node              | Type                                           | Credential Type |
|-------------------|------------------------------------------------|-----------------|
| OpenAI Chat Model | @n8n/n8n-nodes-langchain.lmChatOpenAi          | Pre-defined |

---

### AI Audit Findings
Both AI nodes are disabled, so token usage is effectively zero.

| Node Name          | Node Type                               | Model | Disabled | Preview | Token Estimate | Avg Execution Time (ms) |
|--------------------|-----------------------------------------|-------|----------|---------|---------------:|------------------------:|
| OpenAI Chat Model  | @n8n/n8n-nodes-langchain.lmChatOpenAi   | o3    | true     | *Prompt empty while disabled* | 0 | 0 |
| AI node            | @n8n/n8n-nodes-langchain.chainLlm       | unknown-model | true | =test | 2 | 1 |

- **Total AI nodes:** 2  
- **Active AI nodes:** 0  
- **Disabled AI nodes:** 2  
- **Estimated total tokens per run:** 2  

---

### Node Naming Findings
All nodes have clear, descriptive names.

---

### Error Handling Findings
Although the only external nodes are disabled, they would need error-handling logic before activation.

| Node              | Potential Risk | Type                                        | Recommendation |
|-------------------|----------------|---------------------------------------------|----------------|
| OpenAI Chat Model | Potential failure (rate limits, quota) | @n8n/n8n-nodes-langchain.lmChatOpenAi | Enable retry with exponential back-off and add an Error Trigger for alerts. |
| AI node           | Same as above | @n8n/n8n-nodes-langchain.chainLlm           | Same as above plus monitor token usage. |

---

### Recommendations
Remove or archive the disabled AI nodes to eliminate the lingering high-severity prompt flag. If you intend to re-enable them later, add retry logic and an Error Trigger first, then run a fresh security scan to verify no hard-coded secrets remain.

---

## Quick Checklist – Sub-Workflow 1
| Area                           | Status |
|--------------------------------|:------:|
| Security hardening             | ⚠️ |
| Performance bottlenecks        | ✅ |
| Disabled/never-executed nodes  | ⚠️ |
| Credential hygiene             | ✅ |
| AI usage monitoring            | ✅ |
| Node naming clarity            | ✅ |

---

## Overall Recommendations
Across all three workflows, the following systemic improvements will yield the greatest impact:

- **Security & Identifier Exposure:** Replace hard-coded document names, Drive query strings, and test prompts with environment variables or input parameters.  
- **Performance Optimisation:** Focus on Airtable “Search records” and OpenAI calls—introduce caching, pagination, and prompt trimming to reduce runtime by up to 50 %.  
- **Credential Hygiene:** Continue using managed credential nodes; never embed OAuth tokens or API keys directly in node parameters.  
- **AI Usage Governance:** Track token consumption per execution, set monthly budget alerts, and maintain a vetted list of allowable models. Remove unused or disabled AI nodes.  
- **Error-Handling Maturity:** Implement a global Error Trigger workflow with Slack/email alerts, enable “Retry on Fail” with exponential back-off, and add fallback branches for critical APIs and AI calls.  
- **Naming Clarity & Maintainability:** Rename any residual generic nodes immediately and enforce a naming convention (“Verb + Object”) for all new nodes.  
- **Ongoing Monitoring:** Schedule quarterly workflow audits and add telemetry (success/failure metrics) to detect regressions early.

By addressing these areas, you will harden security, stabilise performance, and improve the maintainability of your automation landscape.