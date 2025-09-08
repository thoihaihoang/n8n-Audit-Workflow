# Setup Guide

## 1. Import Workflow

- In your n8n instance, import the workflow from the repository. You can do this in a pre-existing or new workflow.

<img width="1792" height="860" alt="image" src="https://github.com/user-attachments/assets/d2dcc60b-88c8-4cd7-b817-6b008f188b7a" />

### 2. Configure Settings
Open the **Configuration** node and adjust:
- `maxExecutions` → number of past runs to analyse (default: `5`)  
- `bottleneckThreshold` → multiplier over average to flag bottlenecks (default: `1.5`, should be fine)  
- `unstableThreshold` → stdev/avg ratio to flag instability (default: `0.5`, should be fine)  
- `shouldAuditSubflows` → include subflows (`true`/`false`)  
- `companyIdentifiers` → comma-separated sensitive terms you want flagged (e.g. `AcmeCorp,ProjectX`)  
- `shouldUseAIReporting` → `true` = LLM summarisation · `false` = scripted Markdown

<img width="336" height="485" alt="image" src="https://github.com/user-attachments/assets/6824353a-982b-465f-8a98-7a1a120b6fd4" />

### 3. Connect Credentials
Ensure the following credentials are configured in n8n:
- **n8nApi** → access your instance settings and generate an API key (used by `Get Executions`). [Here's how](https://docs.n8n.io/api/authentication/#create-an-api-key) to get the key.
- **openAiApi** (or another LLM) → for AI summarisation (if enabled)  
- **httpCustomAuth** + **githubApi**  **OPTIONAL** → for publishing reports as GitHub Gists (You can replace this step with Slack, Confluence, or ConvertAPI.)

<img width="496" height="156" alt="image" src="https://github.com/user-attachments/assets/b8767bde-c48d-4763-910c-9d191fbe895f" />
<img width="492" height="156" alt="image" src="https://github.com/user-attachments/assets/b3cc5017-fdbf-4e20-a223-79b13c7119e2" />
<img width="489" height="504" alt="image" src="https://github.com/user-attachments/assets/996c2e08-3b5d-4785-a070-448cdb53082f" />

### 4. Select Target Workflow

- In the **Get Latest Successful Executions of Workflow** node, set the `workflowId` of the workflow you want to audit.  
- Optionally configure **Get Latest Successful Executions of Subworkflows** if analysing subflows.

<img width="273" height="465" alt="image" src="https://github.com/user-attachments/assets/23544e3d-7441-47ff-8be4-27daeaf49657" />
<img width="493" height="226" alt="image" src="https://github.com/user-attachments/assets/cd2a4282-4786-4820-93a6-b0481b063f02" />

### 5. Run the Audit
Trigger the workflow manually (**Test workflow**) to run the audit:
1. Fetches the last *N* executions  
2. Runs **security, performance, and AI audits**  
3. Generates a **Markdown/PDF report**  

### 6. View Reports
- Default: uploaded as a private **GitHub Gist**  
- Alternative: sent to Slack/Confluence/ConvertAPI (replace output nodes)  
- PDF generation is included if enabled in the final stage

<img width="713" height="416" alt="image" src="https://github.com/user-attachments/assets/6cdd791d-ce61-44b3-be77-4ff5ef4d1cb4" />
<img width="722" height="403" alt="image" src="https://github.com/user-attachments/assets/3610491f-ec05-4476-a021-3b391e93d439" />
