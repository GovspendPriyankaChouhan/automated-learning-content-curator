# Privacy and Security

## 1. Overview

The Automated Learning Content Curator integrates multiple external services to collect, evaluate, store, and deliver learning content.

The workflow uses RSS feeds, Google Gemini, Google Sheets, and Gmail.

This document outlines the main privacy and security considerations when configuring and sharing the automation.

## 2. External Services and Data Flow

| Service | Purpose |
|---|---|
| RSS.app | Provides the configured YouTube RSS feed |
| Medium RSS | Supplies content from the configured Medium author |
| DEV Community RSS | Supplies content tagged with AI |
| Google Gemini | Evaluates content and generates structured descriptions |
| Google Sheets | Stores evaluated content |
| Gmail | Delivers the HTML newsletter |
| n8n | Orchestrates the complete workflow |

Content titles, snippets, links, publication dates, and source information are passed through the workflow. The title and snippet are supplied to Google Gemini for relevance evaluation.

## 3. Credential Management

The workflow uses Google Gemini, Google Sheets, and Gmail integrations.

Recommended precautions:

- Store API credentials and OAuth connections in n8n's credential manager.
- Do not hardcode passwords, API keys, or access tokens in workflow nodes.
- Do not publish authentication details in GitHub.
- Review workflow exports before sharing them.
- Restrict access to connected Google accounts and spreadsheets appropriately.

## 4. Sensitive Configuration in Workflow Exports

The supplied n8n JSON export contains configuration and account-related information, including:

- A personal email recipient address.
- A Google Sheets document reference and URL.
- Google Sheets and Gmail credential identifiers.
- A Gmail webhook ID.
- Internal workflow and instance identifiers.

The original workflow JSON is therefore intentionally excluded from this public repository.

Before publishing an importable workflow export, remove or sanitize sensitive account information and internal identifiers, and review the resulting file.

## 5. Google Sheets Access

The workflow appends evaluated content to a configured Google spreadsheet.

Recommended precautions:

- Keep spreadsheet access restricted to intended users.
- Avoid sharing the spreadsheet publicly unless there is a clear requirement.
- Review sharing permissions periodically.
- Do not publish private spreadsheet links or account-specific identifiers in repository documentation.

## 6. Gmail Delivery

The Gmail node sends the generated HTML newsletter to a configured recipient.

Recommended precautions:

- Verify the recipient before enabling automated delivery.
- Keep email addresses out of public documentation.
- Use n8n-managed Gmail authentication.
- Review the generated email content and delivery configuration.

## 7. AI Service Considerations

The AI Agent sends content information to Google Gemini for evaluation.

The workflow uses article and video titles and short content snippets rather than intentionally supplying complete article text.

When using external AI services, consider the information being transmitted and ensure the configuration complies with applicable organizational and service policies.

## 8. Public Repository Guidelines

The public GitHub repository is intended to document the project architecture and implementation.

It should contain:

- Project documentation.
- Workflow architecture screenshot.
- Configuration explanations.
- Technology stack and workflow descriptions.

It should not contain:

- API keys or access tokens.
- OAuth credentials.
- Personal email addresses.
- Private spreadsheet URLs or identifiers.
- Unsanitized workflow exports.
- Other account-specific authentication or internal metadata.

## 9. Scope and Limitations

This document describes security precautions for the current workflow.

It does not claim that the automation implements a complete security, privacy, or compliance framework.

Actual security depends on n8n deployment configuration, account permissions, credential management, external service policies, and how the workflow is operated.
