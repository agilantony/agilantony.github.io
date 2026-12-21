---
layout: default
title: "Set up and authenticate Atlassian MCP server in Claude Code"
category: "AI and automation"
user_story: "As a Technical Writer at Red Hat, I want to know how to add and authenticate the Atlassian MCP server in Claude Code on Fedora Linux and how to confirm the connection succeeded, so that I can work with Jira and Confluence from my terminal without copying issue details by hand."
contributed_to: "Customer Content Services (CCS) team"
---

*AI and automation* &nbsp;|&nbsp; Contributed to: **Customer Content Services (CCS) team**

> **User story.** As a Technical Writer at Red Hat, I want to know how to add and authenticate the Atlassian MCP server in Claude Code on Fedora Linux and how to confirm the connection succeeded, so that I can work with Jira and Confluence from my terminal without copying issue details by hand.

---

# Set up and authenticate Atlassian MCP server in Claude Code

Add the Atlassian MCP server to Claude Code so that Jira and Confluence are readable from the terminal. Once it is connected, a skill or a prompt can list the issues attached to a release version, read a ticket, or post a comment, without anyone copying issue details by hand.

Setup is two phases. The first adds the server and takes one command. The second authorizes it through a browser OAuth flow, which has to happen once per machine.

## Prerequisites

Set these up once before you connect for the first time.

### Tools on your machine

* Claude Code, installed and working.

* `npx`, which ships with Node.js. The server runs through `mcp-remote`, which `npx` fetches on demand.

* A browser on the same machine, for the OAuth redirect.

### Access and inputs

* An Atlassian account with access to the Jira projects and Confluence spaces you intend to read.

* Permission from your administrator if your organization restricts OAuth applications. The authorization step fails with a consent error rather than a connection error when this is the blocker.

### Before the first run

* Decide the scope. Adding the server with `--scope user` makes it available in every project on the machine; a project scope confines it to one repository.

* Check whether a connector already exists. Adding a second entry under the same name silently shadows the first, and the symptom is an authentication prompt that never resolves.

## Phase 1: Command-line setup (terminal)

### Add Atlassian MCP server

Run the following command in your terminal to add the Atlassian MCP server for your user scope:

```
claude mcp add atlassian --scope user npx -y mcp-remote@latest https://mcp.atlassian.com/v1/mcp/authv2

```

## Phase 2: Authentication

### 1. Initiate authentication

Start the authentication flow from your terminal:

```
npx -y mcp-remote@latest https://mcp.atlassian.com/v1/mcp/authv2

```

### 2. Receive authorization URL

Copy the OAuth authorization URL returned in the terminal output (for example, `https://auth.atlassian.com/authorize?response_type=code&client_id=...`).

### 3. Complete OAuth flow in the browser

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

## Things to know

* **Authorization is per machine.** The token is stored locally, so the OAuth flow runs again on a new laptop even though the server entry itself syncs with your user scope.

* **`Connected` means the transport works, not that you have access.** A server can report connected and still return nothing, if your Atlassian account cannot see the project you are querying. Read one known issue as the real check.

* **The endpoint version matters.** The URL above pins `/v1/mcp/authv2`. Atlassian has published a v2 endpoint, and a connector left on v1 will eventually stop working. Re-adding the server with the newer URL is the upgrade path.

* **Scope is a security decision, not just convenience.** A user-scoped server is reachable from every project on the machine, including ones you did not intend to give Jira access to.


---

Originally written for Red Hat product documentation. Copyright Red Hat, Inc. Reproduced here as a writing sample.

[&larr; Back to AI and automation](./) &nbsp;|&nbsp; [All writing samples](../../)
