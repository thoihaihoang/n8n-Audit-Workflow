# Workflow Audit Report

## Glossary
- **Identifiers**: Sensitive company-specific data (flagged if present).
- **Disabled nodes**: Nodes that exist in the workflow but are not executed.
- **Never-executed nodes**: Nodes that are present but never triggered in analysed runs.
- **Potential bottleneck**: A node with significantly higher average execution time than others.

## Global Summary
- **Total workflows analysed:** 2
- **Total issues by severity:** 🔴 High: 0 / 🟠 Medium: 2 / 🟢 Low: 8

## Main Workflow (My workflow)

### Workflow Overview
- Workflow ID: DhMNlbRuxzTMROkZ
- Executions analysed: n/a
- Average runtime: n/a ms

### Issue Summary
| Severity | Count |
|----------|-------|
| 🔴 High  | 0 |
| 🟠 Medium| 2 |
| 🟢 Low   | 8 |

### Security Findings
| Node | Issue | Severity |
|------|-------|----------|
| Search records | Company identifier | low |
| Search records | Company identifier | low |
| Create a document | Suspicious long string | medium |
| Check Drive | Suspicious long string | medium |
| Check Drive | Auth keyword | low |
| Update Doc | Auth keyword | low |
| Update New Doc | Auth keyword | low |
| Update record | Company identifier | low |
| Update record | Company identifier | low |
| Message a model | Company identifier | low |

### Performance Findings
#### Slowest Nodes
| Node | Avg Execution Time (ms) |
|------|--------------------------|
| Message a model | 3194 |
| Search records | 2170 |
| Get document | 369 |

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
| Search records | n8n-nodes-base.airtable | predefined |
| Create a document | n8n-nodes-base.googleDocs | external |
| Check Drive | n8n-nodes-base.httpRequest | predefined |
| Get document | n8n-nodes-base.googleDocs | external |
| Update Doc | n8n-nodes-base.httpRequest | predefined |
| Update New Doc | n8n-nodes-base.httpRequest | predefined |
| Update record | n8n-nodes-base.airtable | predefined |
| Message a model | @n8n/n8n-nodes-langchain.openAi | predefined |
| Label Comments | @n8n/n8n-nodes-langchain.openAi | predefined |

### Recommendations
- Review flagged nodes for potential security risks and apply hardening where needed.
- Optimise or refactor slow nodes to reduce execution time.
- Investigate why certain nodes never execute and confirm they are correctly configured.

## Subflow (My Sub-Workflow 1)

### Workflow Overview
- Workflow ID: n4UXVTZ9CiywJMOY
- Executions analysed: n/a
- Average runtime: n/a ms

### Issue Summary
| Severity | Count |
|----------|-------|
| 🔴 High  | 0 |
| 🟠 Medium| 0 |
| 🟢 Low   | 0 |

### Security Findings
*No security issues detected.*

### Performance Findings
#### Slowest Nodes
| Node | Avg Execution Time (ms) |
|------|--------------------------|
| If | 13 |
| When Executed by Another Workflow | 2 |
| Edit Fields | 1 |

#### Disabled & Never Executed Nodes
| Node | Status |
|------|--------|
| Edit Fields1 | Disabled |

### API & Credential Usage
*No API nodes detected.*

### Recommendations
- Optimise or refactor slow nodes to reduce execution time.
- Validate whether disabled nodes are still required; remove unused ones.

## Overall Recommendations
- Address security issues across workflows with priority.
- Focus on performance bottlenecks to improve efficiency.
- Review disabled nodes for potential cleanup.
- Investigate never-executed nodes for misconfiguration or redundancy.