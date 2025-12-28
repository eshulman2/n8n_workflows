# Weekly Mail Report Workflow

An n8n workflow that automatically generates a weekly status report by aggregating your GitHub and Jira activity, then uses Google Gemini to create an HTML email draft.

## Setup

### 1. Variables to Configure

In the main workflow (`weekly_report.json`), locate the **"set vars"** node and update these values:

| Variable | Description | Example |
|----------|-------------|---------|
| `my name` | Your full name | `Jane Doe` |
| `my manager` | Your manager's name | `John Smith` |
| `github handler` | Your GitHub username | `janedoe` |
| `jira handler` | Your Jira username | `jdoe` |
| `jira projects` | Array of Jira project keys to track | `["PROJECT1", "PROJECT2"]` |
| `manager email` | Email address for the draft | `manager@example.com` |
| `signature` | Your email signature | `Jane Doe, Software Engineer` |

### 2. Credentials to Configure in n8n

You need to set up the following credentials in your n8n instance:

| Credential Type | Used For | Required Scopes/Permissions |
|-----------------|----------|----------------------------|
| **GitHub API** | Fetching your GitHub events, issues, and PRs | `repo` (read access) |
| **Jira Software Server (PAT)** | Fetching your Jira issues and comments | Read access to projects |
| **Google Gemini (PaLM) API** | Generating the HTML report | Gemini API access |
| **Gmail OAuth2** | Creating the email draft | `gmail.compose` scope |

### 3. Jira Configuration

In `subworkflows/Jira_issues_with_comments.json`, update the Jira base URL in the **"Edit Jira Fields"** node to match your Jira instance:

```
https://your-jira-instance.atlassian.net/browse/
```

The Jira projects are configured via the `jira projects` variable in the main workflow.

## Workflow Structure

```
weekly_report.json (main)
├── subworkflows/
│   ├── Github_issues_by_events.json   # Fetches GitHub activity
│   └── Jira_issues_with_comments.json     # Fetches Jira issues and comments
```

## How It Works

1. **Schedule Trigger** - Runs weekly (configurable)
2. **Fetch Data** - Pulls GitHub events and Jira issues from the last 7 days
3. **Aggregate** - Combines all activity data
4. **Generate Report** - Uses Gemini to create an HTML email
5. **Create Draft** - Saves as a Gmail draft for review before sending

## Notes

- The workflow creates a **draft** email, not a sent email, allowing you to review before sending
- Adjust the schedule trigger timing as needed
- The Gemini prompt can be customized in the "Message a model" node
