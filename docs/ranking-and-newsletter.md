# Content Ranking, Logging and Newsletter Delivery

## 1. Overview

After the AI Agent evaluates the incoming content, the workflow processes the results through a series of nodes to rank, store, select, and deliver relevant learning resources.

The final output is a consolidated HTML email titled:

**Your Daily AI & Data Updates**

The newsletter is designed to present the five highest-ranked content items.

## 2. Sorting by Relevance

The Sort node arranges the AI Agent's output using:

`output.relevance_score`

The configured sort order is descending.

This means content with higher relevance scores is placed before content with lower scores.

The ranking helps prioritize resources that are expected to provide greater practical value.

## 3. Google Sheets Content Logging

The Google Sheets node is configured to append evaluated content to a spreadsheet.

The intended columns are:

| Column | Purpose |
|---|---|
| Title | Article or video title |
| Link | Original content URL |
| Source | Publishing source |
| Short description | AI-generated content explanation |
| Date added | Content publication date |
| Score | AI relevance score |

### Why Logging Happens Before the Limit

The workflow places Google Sheets logging before the Limit node.

This design is intended to preserve a record of evaluated content before the email selection is restricted to five items.

It provides a separate place to review content beyond the five selected for the newsletter.

## 4. Selecting the Top Five

The Limit node is configured with:

`maxItems: 5`

Because the content is sorted in descending relevance order before reaching this node, the intended result is the five highest-ranked items.

The number can be changed in n8n if a different newsletter size is preferred.

## 5. Aggregating the Selected Content

The Aggregate node uses the `aggregateAllItemData` operation.

Its purpose is to combine the selected items into one data structure.

This allows the HTML node to generate one consolidated email containing multiple articles rather than processing each item as a separate email.

## 6. HTML Newsletter Generation

The HTML node uses a predefined HTML template.

### Newsletter Heading

**Your Daily AI & Data Updates**

The introduction explains that the email contains the five most relevant articles, scored and ranked by AI.

### Information Displayed for Each Item

Each newsletter entry is designed to display:

- Relevance score
- Clickable article or video title
- Content source
- AI-generated description

The original content link is used for the clickable title.

### Visual Layout

The HTML template includes:

- Arial font
- Light grey page background
- White central content container
- Blue heading and article accents
- Individual article sections
- Relevance score badges
- Clickable links
- Footer indicating automated generation through n8n

The content container is configured with a maximum width of 600 pixels.

## 7. Gmail Delivery

The final HTML output is passed to the Gmail node.

The configured subject is:

**AI Updates**

The message body uses the generated HTML:

`{{ $json.html }}`

The Gmail integration sends the newsletter to the configured recipient.

Recipient details and authentication information are intentionally not reproduced in this public documentation.

## 8. End-to-End Output

The intended final process is:

1. Receive recent content from the three RSS sources.
2. Evaluate each item using Gemini.
3. Sort items by relevance score.
4. Append evaluated content to Google Sheets.
5. Select up to five items.
6. Aggregate the selected items.
7. Generate the HTML newsletter.
8. Send the email through Gmail.

## 9. Configuration and Validation Notes

The supplied workflow JSON contains field-mapping expressions in the Google Sheets node that should be checked before relying on automated logging.

In particular:

- The description mapping references `despription`, whereas the AI output field is named `description`.
- The score mapping references `relevant_score`, whereas the AI output field is named `relevance_score`.
- The date-added expression should be checked against the actual output structure of the If node.

These differences may prevent the intended spreadsheet values from being populated correctly.

The workflow export also does not establish that the full automation is currently active or successfully delivering emails. End-to-end execution should be validated in n8n before claiming production readiness.

## 10. Implementation Scope

This documentation describes the configured workflow and its intended processing sequence.

The Google Sheets archive, top-five newsletter selection, HTML generation, and Gmail delivery are based on the supplied workflow configuration. Successful execution of every step should be confirmed separately.
