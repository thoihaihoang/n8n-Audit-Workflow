# Workflow Audit Report

## Glossary
- **Identifiers**: Sensitive company-specific data (flagged if present).
- **Disabled nodes**: Nodes that exist in the workflow but are not executed.
- **Never-executed nodes**: Nodes that are present but never triggered in analysed runs.
- **Potential bottleneck**: A node with significantly higher average execution time than others.
- **AI nodes**: Any workflow nodes calling an LLM or AI model.
- **Error handling**: Potentially risky nodes and how to mitigate failures.

---

## Global Summary
- **Total workflows analysed:** 4
- **Total issues by severity:** 🔴 High: 3, 🟠 Medium: 2, 🟢 Low: 0
- **Overall observations:**
  - Systemic risks exist in API node credential usage with both inline and external credentials present.
  - Performance bottlenecks are mainly due to unstable nodes, impacting workflow efficiency.
  - AI nodes are actively used in workflows, with potential token consumption concerns.
  - Error-handling recommendations are focused on enabling retries and fallback models for external services.

---

## Workflows Audited

## 1. My Workflow
This workflow, labeled as "Main Workflow (My workflow)," integrates various services such as Airtable, Google Docs, and AI nodes like LanguageChain's OpenAI models. The audit revealed 5 issues, including 2 medium-severity issues related to credential usage and 3 low-severity issues related to API node credentials.

### Security Findings
- **Severity Summary:**
  - 🔴 High: 0
  - 🟠 Medium: 2
  - 🟢 Low: 3
- **Detailed Findings:**
  | Node              | Issue                    | Severity |
  |-------------------|--------------------------|----------|
  | Create a document | Suspicious long string    | 🟠       |
  | Check Drive       | Suspicious long string    | 🟠       |
  | Check Drive       | Auth keyword              | 🟢       |
  | Update Doc        | Auth keyword              | 🟢       |
  | Update New Doc    | Auth keyword              | 🟢       |

### Performance Findings
The average runtime for this workflow is 7190 milliseconds. The slowest nodes and potential bottlenecks were identified. Disabled and never-executed nodes were also listed.

**Slowest Nodes**
| Node            | Avg Execution Time (ms) |
|-----------------|--------------------------|
| Message a model | 3211                     |
| Search records  | 2754                     |
| Get document    | 454                      |

#### Potential Bottlenecks
| Node         | Reason                       |
|--------------|------------------------------|
| Search records | Unstable execution time        |

#### Disabled & Never-Executed Nodes
| Node            | Status          |
|-----------------|-----------------|
| Create a document | Never Executed  |
| Loop Over Items  | Never Executed  |
| Update New Doc   | Never Executed  |
| Update record   | Never Executed  |
| Label Comments  | Never Executed  |

### API & Credential Usage
- **API Nodes:**
  | Node             | Type                        | Credential Type |
  |------------------|-----------------------------|-----------------|
  | Search records   | n8n-nodes-base.airtable      | Predefined      |
  | Create a document | n8n-nodes-base.googleDocs    | External        |
  | Check Drive      | n8n-nodes-base.httpRequest   | Predefined      |
  | Get document     | n8n-nodes-base.googleDocs    | External        |
  | Update Doc       | n8n-nodes-base.httpRequest   | Predefined      |
  | Update New Doc   | n8n-nodes-base.httpRequest   | Predefined      |
  | Update record    | n8n-nodes-base.airtable      | Predefined      |
  | Message a model  | @n8n/n8n-nodes-langchain.openAi | Predefined      |
  | Label Comments   | @n8n/n8n-nodes-langchain.openAi | Predefined      |

### AI Audit Findings
The workflow contains 2 AI nodes with details of model usage, token estimates, and average execution times.

| Node Name    | Node Type                   | Model            | Disabled | Preview | Token Estimate | Avg Execution Time (ms) |
|--------------|-----------------------------|------------------|----------|---------|----------------|--------------------------|
| Message a model | @n8n/n8n-nodes-langchain.openAi | gpt-3.5-turbo    | false    | {...}   | 276            | 3211                    |
| Label Comments | @n8n/n8n-nodes-langchain.openAi | unknown-model    | false    | {...}   | 145            | 0                       |

### Error Handling Findings
The workflow has various nodes with potential failure risks. Recommendations include best practices for error handling.

| Node             | Potential Risk           | Type      | Recommendation |
|------------------|--------------------------|-----------|----------------|
| Search records   | Potential failure        | airtable  | Validate record/document IDs before execution. Add an Error Workflow trigger to capture failures and notify you.
| Create a document | Potential failure        | googleDocs | Validate record/document IDs before execution. Add an Error Workflow trigger to capture failures and notify you.
| Check Drive      | Potential failure        | httpRequest | Enable `Retry on Fail` and set a reasonable timeout. Use `Continue On Error` so the workflow doesn’t stop when the API fails.
| Get document     | Potential failure        | googleDocs | Validate record/document IDs before execution. Add an Error Workflow trigger to capture failures and notify you.
| Update Doc       | Potential failure        | httpRequest | Enable `Retry on Fail` and set a reasonable timeout. Use `Continue On Error` so the workflow doesn’t stop when the API fails.
| Update New Doc   | Potential failure        | httpRequest | Enable `Retry on Fail` and set a reasonable timeout. Use `Continue On Error` so the workflow doesn’t stop when the API fails.
| Update record    | Potential failure        | airtable  | Validate record/document IDs before execution. Add an Error Workflow trigger to capture failures and notify you.
| Message a model  | Potential failure        | openAi    | External APIs can rate-limit or return errors. Add Error Workflows for alerts and configure a fallback (e.g. switch to another model/service).
| Label Comments   | Potential failure        | openAi    | External APIs can rate-limit or return errors. Add Error Workflows for alerts and configure a fallback (e.g. switch to another model/service).

### Recommendations
- Validate all record/document IDs before execution to prevent errors.
- Implement retries and reasonable timeouts for flaky APIs.
- Configure fallback models in case of failure scenarios.

---

## 2. My Sub-Workflow 1
This subflow, labeled as "Subflow (My Sub-Workflow 1)," focuses on using OpenAI models. The audit revealed 1 high-severity issue related to AI node usage.

### Security Findings
- **Severity Summary:**
  - 🔴 High: 1
  - 🟠 Medium: 0
  - 🟢 Low: 0
- **Detailed Findings:**
  | Node           | Issue            | Severity |
  |----------------|------------------|----------|
  | AI node        | Common username  | 🔴       |

### AI Audit Findings
The subflow includes 2 AI nodes that may pose a risk in terms of common usernames and visibility of sensitive data.

| Node Name        | Node Type                    | Model        | Disabled | Preview | Token Estimate | Avg Execution Time (ms) |
|------------------|------------------------------|--------------|----------|---------|----------------|--------------------------|
| OpenAI Chat Model | @n8n/n8n-nodes-langchain.lmChatOpenAi | o3           | true     |       | 0              | 0                      |
| AI node          | @n8n/n8n-nodes-langchain.chainLlm | unknown-model | true     | =test   | 2              | 1                      |

### Error Handling Findings
The subflow identified potential failure risks related to AI nodes, with recommendations focusing on error workflows and fallback models.

| Node             | Potential Risk           | Type                     | Recommendation |
|------------------|--------------------------|--------------------------|----------------|
| OpenAI Chat Model | Potential failure        | @n8n/n8n-nodes-langchain.lmChatOpenAi | External APIs can rate-limit or return errors. Add Error Workflows for alerts and configure a fallback (e.g. switch to another model/service).
| AI node          | Potential failure        | @n8n/n8n-nodes-langchain.chainLlm | LLM calls may timeout or exhaust quota. Configure retries, add fallback models, and use polling for long tasks.

---

## 3. My Sub-Workflow 2
This subflow titled "Subflow (My Sub-Workflow 2)" did not reveal any issues during the audit.

No security, performance, AI, or error handling findings were detected in this subflow.

---

## 4. Unnamed Workflow
This unnamed workflow was studied and found to have no issues during the audit.

No security, performance, AI, or error handling findings were detected in this workflow.

---

## Recommendations
1. Validate all record/document IDs before execution to prevent potential failures.
2. Implement retries with reasonable timeouts for APIs prone to failure.
3. Configure fallback models in AI workflows to mitigate risks and ensure continuity.

---

## Overall Recommendations
- **Ensure Credential Hygiene:** Regularly review and rotate credentials to prevent unauthorized access.
- **Optimize Performance:** Address unstable nodes causing bottlenecks for improved workflow efficiency.
- **Manage AI Token Consumption:** Monitor token usage to avoid depletion and over-reliance on specific models.
- **Enhance Error Handling:** Implement error workflows, retries on failure, fallback models, and continue on error strategies for robust workflow resilience.
- **Monitor and Maintain Workflows:** Regularly monitor workflow execution, check for anomalies, and ensure maintainability.