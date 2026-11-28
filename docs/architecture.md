# Workflow Architecture

## 1. Project Overview

The Automated Learning Content Curator & Reminder is an AI-powered content discovery and curation workflow built using n8n.

It collects learning content from multiple sources, filters for recent publications, evaluates their relevance to Data Analytics, Data Science, Generative AI, Artificial Intelligence, and Automation, and ranks the results.

The workflow also maintains a Google Sheets record of evaluated content and delivers a curated email containing the top five results.

## 2. Problem Statement

Keeping up with learning resources across multiple platforms requires manually checking different websites, identifying new publications, remembering previously discovered content, and deciding which resources are worth reading.

This workflow automates content discovery and evaluation so that relevant learning resources can be reviewed in one consolidated newsletter.

## 3. Content Sources

The current workflow uses three RSS feeds:

| Source | Feed |
|---|---|
| YouTube | RSS.app-generated feed |
| Medium | Frank Andrade's Medium feed |
| DEV Community | AI tag feed |

### Configured RSS URLs

**YouTube**
`https://rss.app/feeds/kC2Yd76xLQRz65GO.xml`

**Medium**
`https://medium.com/feed/@frank-andrade`

**DEV Community**
`https://dev.to/feed/tag/ai`

The YouTube feed is generated through RSS.app. The Medium and DEV Community feeds are read directly through their RSS endpoints.

## 4. Workflow Sequence

### Step 1: Schedule Trigger

Starts the automation and initiates the three RSS reading branches.

The exported workflow contains a Schedule Trigger node, but its interval is not populated in the supplied JSON export. The actual execution schedule must therefore be confirmed in n8n.

### Step 2: RSS Feed Readers

Three RSS Read nodes collect content independently from YouTube, Medium, and DEV Community.

The incoming RSS items contain information such as:
- Creator or source
- Title
- Article or video link
- Publication date
- Content snippet

### Step 3: Merge

The Merge node uses append mode to combine the three incoming content streams into one unified collection.

### Step 4: Edit Fields

The Edit Fields node standardizes the information passed downstream by retaining:

- `creator`
- `title`
- `link`
- `pubDate`
- `contentSnippet`

This provides a consistent input structure for subsequent processing.

### Step 5: 24-Hour Content Filter

The If node checks the publication date against the time 24 hours before the current execution.

Only content published within the last 24 hours follows the true output to the AI Agent.

Older content is excluded from further processing.

### Step 6: AI Content Evaluation

The AI Agent uses Google Gemini Chat Model to evaluate each incoming content item.

The evaluation focuses on five domains:

- Data Analytics
- Data Science
- Generative AI (GenAI)
- Applied Artificial Intelligence
- Automation

Each item receives a relevance score between 0 and 10 and a concise description explaining its subject, practical relevance, and intended audience.

A Structured Output Parser defines the expected output fields:

- `title`
- `link`
- `source`
- `relevance_score`
- `description`

The prompt specifies that content scoring below 5 should return null or empty values.

### Step 7: Sort

The Sort node arranges evaluated content by `output.relevance_score` in descending order, placing higher-scoring content first.

### Step 8: Google Sheets Logging

The Google Sheets node appends evaluated content to a spreadsheet.

The intended record includes:
- Title
- Link
- Source
- Short description
- Date added
- Relevance score

This provides a separate record of evaluated content before the email selection limit is applied.

### Step 9: Limit

The Limit node is configured to allow a maximum of five items to continue.

Because the content has already been sorted, these are intended to be the five highest-ranked items.

### Step 10: Aggregate

The Aggregate node combines the selected items into a single data structure for email generation.

### Step 11: HTML Newsletter

The HTML node creates an email titled:

**Your Daily AI & Data Updates**

The template displays:
- Article relevance score
- Clickable article or video title
- Source
- AI-generated description

The layout uses a centered content container, styled article sections, and clickable links.

### Step 12: Gmail Delivery

The Gmail node sends the generated HTML newsletter using the configured recipient and the subject:

**AI Updates**

## 5. End-to-End Architecture

```text
Schedule Trigger
       |
       +------------------+------------------+
       |                  |                  |
   YouTube RSS         Medium RSS         DEV.to RSS
       |                  |                  |
       +------------------+------------------+
                          |
                        Merge
                          |
                      Edit Fields
                          |
                 24-Hour Content Filter
                          |
                  AI Agent + Gemini
                          |
               Structured Output Parser
                          |
                 Sort by Relevance
                          |
                 Google Sheets Log
                          |
                    Top 5 Limit
                          |
                      Aggregate
                          |
                     HTML Email
                          |
                    Gmail Delivery
```

## 6. Technology Stack

| Technology | Role |
|---|---|
| n8n | Workflow automation and orchestration |
| RSS.app | YouTube RSS feed generation |
| RSS Feeds | Content collection |
| Google Gemini | AI-based content evaluation |
| Structured Output Parser | Standardized AI response |
| Google Sheets | Content logging |
| HTML | Newsletter formatting |
| Gmail | Email delivery |

## 7. Configuration Notes

This documentation reflects the supplied n8n workflow JSON.

The exported workflow is marked inactive. The Schedule Trigger interval is not populated in the export, so an active production schedule is not confirmed.

The exported workflow's Google Sheets field mappings should also be checked against the AI Agent output fields before relying on automated logging. In particular, verify the description and relevance-score expressions.

The original workflow export is not included in this repository because it contains account-related configuration and identifiers.
