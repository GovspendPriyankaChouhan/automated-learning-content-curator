# Automated Learning Content Curator & Reminder

An AI-powered content curation and newsletter automation system built with **n8n and Google Gemini**.

The workflow monitors learning content from YouTube, Medium, and DEV Community, evaluates its relevance to Data Analytics, Data Science, Generative AI, Artificial Intelligence, and Automation, ranks the results, logs evaluated content in Google Sheets, and prepares a curated email newsletter.

## Project Overview

Keeping up with learning resources across multiple platforms can be time-consuming. Content is spread across different websites, and manually identifying recent, useful material requires repeatedly checking sources and evaluating what is worth reading.

This project automates that process by combining multiple RSS feeds into one content discovery pipeline.

An AI Agent evaluates incoming content, assigns relevance scores, and generates short descriptions. The workflow then ranks the results, records them in Google Sheets, selects up to five items, and generates an HTML newsletter for Gmail delivery.

## Workflow Architecture

![Automated Learning Content Curator Workflow](./Automated%20Learning%20Content%20Workflow.png)

## How the Workflow Works

### 1. Automated Content Collection

Three RSS Read nodes collect content from:

- **YouTube:** An RSS.app-generated feed.
- **Medium:** Frank Andrade's Medium publications.
- **DEV Community:** Articles published under the AI tag.

### 2. Merge and Data Preparation

The Merge node combines all three content streams.

The Edit Fields node standardizes the following information:

- Creator or source
- Title
- Content link
- Publication date
- Content snippet

### 3. Freshness Filtering

The If node checks whether content was published within the previous 24 hours.

Only items meeting the freshness condition proceed to AI evaluation.

### 4. AI-Powered Content Evaluation

Google Gemini, connected through an n8n AI Agent, evaluates content against five domains:

- Data Analytics
- Data Science
- Generative AI (GenAI)
- Applied Artificial Intelligence
- Automation

Each item is assigned a relevance score from 0 to 10.

The AI also generates a concise description explaining the content, its practical value, and its intended audience.

A Structured Output Parser defines the expected response fields for downstream processing.

### 5. Ranking and Content Logging

The Sort node ranks evaluated content by relevance score in descending order.

The Google Sheets node appends the evaluated results to a spreadsheet, creating a record of the content before the email selection limit.

### 6. Top-Five Selection

The Limit node is configured to allow a maximum of five items.

The Aggregate node combines the selected content into one data structure for newsletter generation.

### 7. HTML Newsletter and Email Delivery

The HTML node generates a formatted email titled:

**Your Daily AI & Data Updates**

Each selected item is displayed with:

- Relevance score
- Clickable title
- Content source
- AI-generated description

The Gmail node sends the generated HTML newsletter to the configured recipient.

## Key Features

- Multi-source RSS content collection.
- Automated freshness filtering using a 24-hour publication window.
- AI-based content relevance evaluation.
- Relevance scoring from 0 to 10.
- Structured AI responses using an output parser.
- Descending relevance-based ranking.
- Google Sheets content logging.
- Top-five content selection.
- HTML newsletter generation.
- Automated Gmail delivery.

## Technology Stack

| Technology | Purpose |
|---|---|
| n8n | Workflow automation and orchestration |
| RSS.app | YouTube RSS feed generation |
| RSS Feeds | Content collection |
| Google Gemini | AI content evaluation |
| Structured Output Parser | Standardized AI output |
| Google Sheets | Content logging |
| HTML | Newsletter formatting |
| Gmail | Email delivery |

## Configured RSS Sources

| Platform | Configured source |
|---|---|
| YouTube | RSS.app-generated feed |
| Medium | Frank Andrade |
| DEV Community | AI tag |

## Repository Structure

```text
automated-learning-content-curator/
│
├── README.md
├── LICENSE
├── workflow-overview.png
│
└── docs/
    ├── architecture.md
    ├── source-management.md
    ├── ai-content-evaluation.md
    ├── ranking-and-newsletter.md
    └── privacy-and-security.md
```

## Project Documentation

Detailed documentation is available in the `docs` folder:

- [Workflow Architecture](./docs/architecture.md)
- [RSS Source Management](./docs/source-management.md)
- [AI Content Evaluation and Relevance Scoring](./docs/ai-content-evaluation.md)
- [Content Ranking and Newsletter Delivery](./docs/ranking-and-newsletter.md)
- [Privacy and Security](./docs/privacy-and-security.md)

## Potential Extensions

The underlying architecture can be adapted to other RSS-enabled sources and learning domains.

Possible extensions include:

- Additional YouTube channels and Medium authors.
- More DEV Community topics.
- Technology and software development updates.
- Separate newsletters for different learning interests.
- Persistent duplicate detection across executions.
- Read/unread tracking in Google Sheets.
- More advanced content summarization.

These are potential enhancements and are not represented as features already implemented in the current workflow.

## Implementation Notes

This repository documents the supplied n8n workflow configuration.

The exported workflow is marked inactive, and its Schedule Trigger interval is not populated in the supplied JSON. An active production schedule is therefore not confirmed.

The Google Sheets field mappings and low-score handling should be validated in n8n before relying on the workflow for production delivery.

The original n8n JSON export is intentionally excluded because it contains account-related configuration and identifiers.

## Project Objective

The objective is to reduce manual effort in discovering learning resources by bringing recent content from multiple platforms into one AI-assisted curation and newsletter workflow.

**Discover less manually. Evaluate intelligently. Learn consistently.**
