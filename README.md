# Slack MCP Extension for Gemini CLI

This extension connects the Gemini CLI to the **Slack MCP Server**, allowing you to search channels, send messages, read threads, and manage canvases directly from your command line using AI.

## Setup Instructions

To use this extension, you need a Slack User Token (`xoxp-...`) or Bot Token (`xoxb-...`) with the appropriate permissions.

### 1. Create a Slack App

1. Go to the [Slack App Settings](https://api.slack.com/apps?new_app=1) and click **Create New App**.
2. Choose **From an app manifest**.
3. Select the workspace you want to install it to.
4. Paste the following JSON manifest:

```json
{
  "display_information": {
      "name": "Gemini CLI Slack MCP"
  },
  "features": {
      "bot_user": {
          "display_name": "Gemini CLI Slack MCP",
          "always_online": true
      }
  },
  "oauth_config": {
      "scopes": {
          "user": [
              "search:read.public",
              "search:read.private",
              "search:read.mpim",
              "search:read.im",
              "search:read.files",
              "search:read.users",
              "chat:write",
              "channels:history",
              "groups:history",
              "mpim:history",
              "im:history",
              "canvases:read",
              "canvases:write",
              "users:read",
              "users:read.email"
          ],
          "bot": [
              "chat:write"
          ]
      }
  }
}
```
5. Click **Create**.

### 2. Enable MCP

1. Navigate to the **Agents & AI Apps** section in the left sidebar of your app settings.
2. Toggle **Model Context Protocol** to **On**.

### 3. Install App and Get Token

1. Go to **Install App** in the left sidebar.
2. Click **Install to Workspace** and authorize it.
3. You will be provided with a **User OAuth Token** (starts with `xoxp-`). Copy this token.

## Configuration

When installing or enabling this extension in Gemini CLI, you will be prompted to enter your `SLACK_TOKEN`. Paste the token you obtained in the previous step.

## Features

Once configured, the Gemini CLI can automatically use the `slack` MCP server tools to:
- **Search throughout Slack:** Search messages, files, and users.
- **Retrieve and send messages:** Draft messages, read channels, and read threads.
- **Manage canvases:** Create/update and read canvases.
- **Manage users:** Fetch user profiles and emails.