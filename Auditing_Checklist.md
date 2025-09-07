| Category                           | Check                                                      | Yes/No | Notes |
| ---------------------------------- | ---------------------------------------------------------- | ------ | ----- |
| **Security**                    | Secrets stored in credentials/env vars (not hardcoded)?    | ☐      |       |
|                                    | Sensitive data not logged or exposed in webhooks?          | ☐      |       |
|                                    | Webhooks/authentication configured (API keys, signatures)? | ☐      |       |
|                                    | External inputs validated/sanitized?                       | ☐      |       |
|                                    | PII/data privacy requirements respected?                   | ☐      |       |
| **Performance & Efficiency**     | Workflow trigger frequency optimized?                      | ☐      |       |
|                                    | Handles large datasets (batching/pagination)?              | ☐      |       |
|                                    | Filters applied before heavy operations?                   | ☐      |       |
|                                    | API calls deduplicated/cached where possible?              | ☐      |       |
|                                    | Workflow scalable under load?                              | ☐      |       |
| **Error Handling & Resilience** | Error branches defined for risky nodes?                    | ☐      |       |
|                                    | Retry logic for transient errors?                          | ☐      |       |
|                                    | Alerts/notifications on failure?                           | ☐      |       |
|                                    | Input data validated before processing?                    | ☐      |       |
|                                    | Workflow idempotent (safe to re-run)?                      | ☐      |       |
| **Maintainability & Clarity**  | Nodes/workflows clearly named?                             | ☐      |       |
|                                    | Inline documentation/notes included?                       | ☐      |       |
|                                    | Complex flows broken into sub-workflows?                   | ☐      |       |
|                                    | Workflow versioning tracked (e.g. Git)?                    | ☐      |       |
|                                    | Workflow logic as simple as possible?                      | ☐      |       |
| **AI-Specific** (if applicable) | AI inputs sanitized against prompt injection?              | ☐      |       |
|                                    | Appropriate model chosen (cost/perf/accuracy)?             | ☐      |       |
|                                    | Fallbacks if AI API fails?                                 | ☐      |       |
|                                    | Guardrails for harmful/bias outputs?                       | ☐      |       |
| **Observability**               | Key events logged?                                         | ☐      |       |
|                                    | Metrics/monitoring in place?                               | ☐      |       |
|                                    | Workflow execution traceable end-to-end?                   | ☐      |       |
