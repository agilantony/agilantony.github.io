---
layout: default
title: "Set up and authenticate Atlassian MCP server in Claude Code"
category: "Quick reference guide"
user_story: "As a Technical Writer at Red Hat, I want to know how to add and authenticate the Atlassian MCP server in Claude Code on Fedora Linux and how to confirm the connection succeeded, so that I can work with Jira and Confluence from my terminal without copying issue details by hand."
contributed_to: "Customer Content Services (CCS) team"
---

*Quick reference guide* &nbsp;|&nbsp; Contributed to: **Customer Content Services (CCS) team**

> **User story.** As a Technical Writer at Red Hat, I want to know how to add and authenticate the Atlassian MCP server in Claude Code on Fedora Linux and how to confirm the connection succeeded, so that I can work with Jira and Confluence from my terminal without copying issue details by hand.

---

# Set Up and Authenticate Atlassian MCP Server in Claude Code

## Phase 1: Command-Line Setup (Terminal)

### Add Atlassian MCP Server

Run the following command in your terminal to add the Atlassian MCP server for your user scope:

```
claude mcp add atlassian --scope user npx -y mcp-remote@latest https://mcp.atlassian.com/v1/mcp/authv2

```

## Phase 2: Authentication

### 1. Initiate Authentication

Start the authentication flow from your terminal:

```
npx -y mcp-remote@latest https://mcp.atlassian.com/v1/mcp/authv2

```

### 2. Receive Authorization URL

Copy the OAuth authorization URL returned in the terminal output (for example, `https://auth.atlassian.com/authorize?response_type=code&client_id=...`).

### 3. Complete OAuth Flow in the Browser

1. Open the authorization URL in your web browser.

2. Sign in to Atlassian if you are not already signed in.

3. Grant the requested permissions.

### 4. Verification

List configured MCP servers and verify the connection status:

```
claude mcp list

```

Example output:

```
atlassian: https://mcp.atlassian.com/v1/mcp/authv2 (HTTP) - Connected

```


---

Originally written for Red Hat product documentation. Copyright Red Hat, Inc. Reproduced here as a writing sample.

[&larr; Back to Quick reference guide](./) &nbsp;|&nbsp; [All writing samples](../../)
