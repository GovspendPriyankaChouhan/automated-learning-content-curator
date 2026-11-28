# RSS Source Management

## 1. Overview

The Automated Learning Content Curator collects learning content from three different sources:

1. YouTube
2. Medium
3. DEV Community

Each source is connected through an RSS Read node in n8n. The three content streams are then combined into a single workflow for further processing.

## 2. Configured Content Sources

### YouTube

- **Node:** RSS Read YT
- **Feed provider:** RSS.app
- **Configured feed URL:**

`https://rss.app/feeds/kC2Yd76xLQRz65GO.xml`

This RSS.app-generated feed supplies YouTube content to the workflow.

### Medium

- **Node:** RSS Read Medium
- **Author:** Frank Andrade
- **Configured feed URL:**

`https://medium.com/feed/@frank-andrade`

The workflow monitors publications from this Medium author through the author's RSS feed.

### DEV Community

- **Node:** RSS Read DEV
- **Topic:** AI
- **Configured feed URL:**

`https://dev.to/feed/tag/ai`

This feed collects DEV Community publications associated with the AI tag.

## 3. How Content Is Collected

The Schedule Trigger initiates all three RSS Read nodes.

Each RSS node independently retrieves available feed items. The resulting items are passed to the Merge node.

This allows content from different platforms to enter one unified processing pipeline.

## 4. Combining Multiple Sources

The Merge node is configured with three inputs and uses append mode.

Its purpose is to combine the incoming YouTube, Medium, and DEV Community items without requiring separate downstream processing branches.

The merged collection then proceeds to the Edit Fields node.

## 5. Standardizing RSS Data

Different RSS sources may provide different metadata. The Edit Fields node retains a common set of fields for downstream processing.

| Field | Purpose |
|---|---|
| `creator` | Identifies the content creator or source |
| `title` | Provides the article or video title |
| `link` | Provides the original content URL |
| `pubDate` | Records the publication date |
| `contentSnippet` | Provides a short content preview |

The standardized fields are used by the freshness filter and AI evaluation stage.

## 6. Freshness Filtering

After the source data is standardized, the If node checks whether the content was published within the previous 24 hours.

- **True output:** Content newer than the 24-hour cutoff proceeds to AI evaluation.
- **False output:** Older content does not proceed to the AI Agent.

This helps focus the evaluation process on recent publications.

## 7. Extending the Source List

The architecture can be extended to additional RSS-enabled sources.

A new source can generally be introduced by:

1. Identifying its RSS feed URL.
2. Adding an RSS Read node in n8n.
3. Connecting the new feed to the Merge node.
4. Ensuring its output contains the fields required by the downstream workflow.
5. Testing the merged data and subsequent processing.

Additional sources may require field mapping adjustments if their RSS metadata differs.

## 8. Configuration Notes

The feed URLs documented here are taken from the supplied n8n workflow JSON.

The YouTube URL in the exported JSON differs from the URL shown in the accompanying project guide. This documentation follows the exported workflow configuration.

The current implementation contains three configured RSS sources. Adding other platforms or topics would be an extension of the workflow, not a claim about the current implementation.
