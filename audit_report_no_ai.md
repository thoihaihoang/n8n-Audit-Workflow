# Workflow Audit Report

## Glossary
- **Identifiers**: Sensitive company-specific data (flagged if present).
- **Disabled nodes**: Nodes that exist in the workflow but are not executed.
- **Never-executed nodes**: Nodes that are present but never triggered in analysed runs.
- **Potential bottleneck**: A node with significantly higher average execution time than others.
- **AI nodes**: Any workflow nodes calling an LLM or AI model.
- **Error handling** → Potentially risky nodes and how to mitigate failures.
- **Unclear node names**: Nodes left with defaults like `Node1` or very short names.

## Global Summary
- **Total workflows analysed:** 2
- **Total issues by severity:** 🔴 High: 1 / 🟠 Medium: 2 / 🟢 Low: 3

## Main Workflow (My Main Workflow)

### Workflow Overview
- Workflow ID: DhMNlbRuxzTMROkZ
- Executions analysed: 14
- Average runtime: 6659 ms

### Issue Summary
| Severity | Count |
|----------|-------|
| 🔴 High  | 0 |
| 🟠 Medium| 2 |
| 🟢 Low   | 3 |

### Security Findings
| Node | Issue | Severity |
|------|-------|----------|
| Create a document | Suspicious long string | medium |
| Check Drive | Suspicious long string | medium |
| Check Drive | Auth keyword | low |
| Update Doc | Auth keyword | low |
| Update New Doc | Auth keyword | low |

### Performance Findings
#### Slowest Nodes
| Node | Avg Execution Time (ms) |
|------|--------------------------|
| Message a model | 3483 |
| Search records | 1983 |
| Get document | 418 |

#### Disabled & Never Executed Nodes
| Node | Status |
|------|--------|
| Create a document | Never Executed |
| Loop Over Items | Never Executed |
| Update New Doc | Never Executed |
| Update record | Never Executed |
| Label Comments | Never Executed |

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

### AI Audit Findings
| Node Name | Node Type | Model | Disabled | Preview | Token Estimate | Avg Execution Time (ms) |
|-----------|-----------|-------|----------|---------|----------------|--------------------------|
| Message a model | @n8n/n8n-nodes-langchain.openAi | gpt-3.5-turbo | false | {"values":[{"content":"=You are a marketing analyst. You’ve been given an array of objects within {{ $json.commentsText ... | 276 | 3483 |
| Label Comments | @n8n/n8n-nodes-langchain.openAi | unknown-model | false | =LABELLING PROMPT  You are a social‑media sentiment analyst. You must classify each Instagram comment as exactly one of:... | 145 | 0 |

- Total AI nodes: 2
- Active AI nodes: 2
- Disabled AI nodes: 0
- Estimated total tokens: 421

### Node Naming
| Node | Issue |
|------|-------|
| If | Unclear or generic name — consider renaming for clarity |

### Error Handling Findings
| Node | Potential Risk | Type | Recommendation |
|------|----------------|------|----------------|
| Search records | Potential failure | n8n-nodes-base.airtable | Validate record/document IDs before execution. Add an Error Workflow trigger to capture failures and notify you. |
| Create a document | Potential failure | n8n-nodes-base.googleDocs | Validate record/document IDs before execution. Add an Error Workflow trigger to capture failures and notify you. |
| Check Drive | Potential failure | n8n-nodes-base.httpRequest | Enable `Retry on Fail` and set a reasonable timeout. Use `Continue On Error` so the workflow doesn’t stop when the API fails. |
| Get document | Potential failure | n8n-nodes-base.googleDocs | Validate record/document IDs before execution. Add an Error Workflow trigger to capture failures and notify you. |
| Update Doc | Potential failure | n8n-nodes-base.httpRequest | Enable `Retry on Fail` and set a reasonable timeout. Use `Continue On Error` so the workflow doesn’t stop when the API fails. |
| Update New Doc | Potential failure | n8n-nodes-base.httpRequest | Enable `Retry on Fail` and set a reasonable timeout. Use `Continue On Error` so the workflow doesn’t stop when the API fails. |
| Update record | Potential failure | n8n-nodes-base.airtable | Validate record/document IDs before execution. Add an Error Workflow trigger to capture failures and notify you. |
| Message a model | Potential failure | @n8n/n8n-nodes-langchain.openAi | External APIs can rate-limit or return errors. Add Error Workflows for alerts and configure a fallback (e.g. switch to another model/service). |
| Label Comments | Potential failure | @n8n/n8n-nodes-langchain.openAi | External APIs can rate-limit or return errors. Add Error Workflows for alerts and configure a fallback (e.g. switch to another model/service). |

### Recommendations
- Review flagged nodes for potential security risks and apply hardening where needed.
- Optimise or refactor slow nodes to reduce execution time.
- Investigate why certain nodes never execute and confirm they are correctly configured.
- Monitor AI node usage, token consumption, and prompt length to prevent excessive costs or instability.
- Rename unclear or default nodes for better maintainability.

## Subflow (My Sub-Workflow 1)

### Workflow Overview
- Workflow ID: n4UXVTZ9CiywJMOY
- Executions analysed: 20
- Average runtime: 30 ms

### Issue Summary
| Severity | Count |
|----------|-------|
| 🔴 High  | 1 |
| 🟠 Medium| 0 |
| 🟢 Low   | 0 |

### Security Findings
| Node | Issue | Severity |
|------|-------|----------|
| AI node | Common username | high |

### Performance Findings
#### Slowest Nodes
| Node | Avg Execution Time (ms) |
|------|--------------------------|
| Execute Workflow | 39 |
| If | 13 |
| When Executed by Another Workflow | 1 |

#### Disabled & Never Executed Nodes
| Node | Status |
|------|--------|
| OpenAI Chat Model | Disabled |
| AI node | Disabled |

### API & Credential Usage
| Node | Type | Credential Type |
|------|------|-----------------|
| OpenAI Chat Model | @n8n/n8n-nodes-langchain.lmChatOpenAi | predefined |

### AI Audit Findings
| Node Name | Node Type | Model | Disabled | Preview | Token Estimate | Avg Execution Time (ms) |
|-----------|-----------|-------|----------|---------|----------------|--------------------------|
| OpenAI Chat Model | @n8n/n8n-nodes-langchain.lmChatOpenAi | o3 | true |  | 0 | 0 |
| AI node | @n8n/n8n-nodes-langchain.chainLlm | unknown-model | true | =test | 2 | 1 |

- Total AI nodes: 2
- Active AI nodes: 0
- Disabled AI nodes: 2
- Estimated total tokens: 2

### Node Naming
*All nodes have clear, descriptive names.*

### Error Handling Findings
| Node | Potential Risk | Type | Recommendation |
|------|----------------|------|----------------|
| OpenAI Chat Model | Potential failure | @n8n/n8n-nodes-langchain.lmChatOpenAi | External APIs can rate-limit or return errors. Add Error Workflows for alerts and configure a fallback (e.g. switch to another model/service). |
| AI node | Potential failure | @n8n/n8n-nodes-langchain.chainLlm | LLM calls may timeout or exhaust quota. Configure retries, add fallback models, and use polling for long tasks. |

### Recommendations
- Review flagged nodes for potential security risks and apply hardening where needed.
- Optimise or refactor slow nodes to reduce execution time.
- Validate whether disabled nodes are still required; remove unused ones.
- Monitor AI node usage, token consumption, and prompt length to prevent excessive costs or instability.

## Quick Checklist
- ⚠️ No security issues
- ⚠️ No performance bottlenecks
- ⚠️ No disabled or never-executed nodes
- ✅ Credentials properly configured
- ⚠️ AI usage monitored & controlled
- ⚠️ Nodes have clear names

## Overall Recommendations
- Address security issues across workflows with priority.
- Focus on performance bottlenecks to improve efficiency.
- Review disabled nodes for potential cleanup.
- Investigate never-executed nodes for misconfiguration or redundancy.
- Track AI node usage across workflows and review prompt/token design for cost-effectiveness.
- Improve workflow maintainability by renaming unclear node labels.