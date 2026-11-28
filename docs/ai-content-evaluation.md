# AI Content Evaluation and Relevance Scoring

## 1. Overview

The AI Content Evaluation stage uses a Google Gemini Chat Model connected to an n8n AI Agent.

Its purpose is to evaluate recently published content and determine how relevant it is to five learning domains:

- Data Analytics
- Data Science
- Generative AI (GenAI)
- Applied Artificial Intelligence
- Automation

The AI Agent receives the title, content snippet, link, publication date, and source information for each content item.

## 2. AI Evaluation Input

The AI Agent receives the following fields:

| Field | Description |
|---|---|
| Title | Article or video headline |
| Content snippet | Short preview of the content |
| Link | Original content URL |
| Publish date | Publication date |
| Source | Content creator or publishing platform |

The evaluation uses the title and content snippet to assess relevance.

## 3. Evaluation Domains

### Data Analytics
Includes SQL, business intelligence, dashboards, metrics, and analytics workflows.

### Data Science
Includes machine learning, statistics, modelling, and data pipelines.

### Generative AI (GenAI)
Includes large language models, AI agents, copilots, RAG, and prompt systems.

### Applied Artificial Intelligence
Includes AI-powered tools, systems, and decision intelligence.

### Automation
Includes no-code and low-code platforms, APIs, RPA, and workflow automation.

## 4. Relevance Scoring

The AI Agent is instructed to assign a relevance score between 0 and 10 based on practical usefulness.

| Score range | Evaluation |
|---|---|
| 0–2 | Not related to data, AI, or automation |
| 3–4 | Mentions data or AI but lacks actionable value |
| 5–6 | Moderately relevant with some practical insight |
| 7–8 | Clear data, AI, or automation workflow or use case |
| 9–10 | Strong, actionable system, process, or implementation |

The prompt also instructs the AI to assign unique scores to items within a batch, using decimal adjustments where needed while preserving relevance ordering.

## 5. AI-Generated Description

For content receiving a relevance score of 5 or higher, the AI is instructed to generate a concise description of 2–4 sentences explaining:

- What the content is about.
- What data, AI, or automation workflow it enables or explains.
- Who may benefit from it, such as analysts, data scientists, engineers, or builders.

For content scoring below 5, the prompt requests null or empty values for the output fields.

## 6. Structured Output

The workflow uses an n8n Structured Output Parser to define the expected response structure.

The output fields are:

| Field | Data type | Purpose |
|---|---|---|
| `title` | String or null | Content title |
| `link` | String or null | Original content URL |
| `source` | String or null | Publishing source |
| `relevance_score` | Number or null | AI-assigned score from 0 to 10 |
| `description` | String or null | AI-generated explanation |

The parser defines the relevance score as a number with a minimum of 0 and maximum of 10.

This structured response allows downstream nodes to access consistent fields.

## 7. Ranking Preparation

After AI evaluation, the Sort node uses:

`output.relevance_score`

The configured order is descending.

This places higher-scoring content before lower-scoring content, preparing the results for Google Sheets logging and the subsequent top-five selection.

## 8. Important Implementation Detail

The AI prompt requests null or empty output fields for content scoring below 5.

However, the exported workflow does not contain a separate IF or Filter node after the AI Agent to explicitly remove low-scoring records.

Therefore, the prompt's scoring instruction should not be described as a guaranteed downstream filtering mechanism. The actual handling of low-scoring or null-score records should be validated during execution.

## 9. Configuration Notes

The evaluation criteria, scoring ranges, output fields, and structured parser configuration documented here are based on the supplied n8n workflow JSON.

The AI evaluation is based on the title and content snippet supplied to the agent; the workflow does not demonstrate full-article reading or independent verification of article claims.
