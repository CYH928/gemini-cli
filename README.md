# Get Started with Gemini CLI

## Prerequisites

- Node.js (version 18 or higher)
- A Google account to access Gemini's features

## Install the Gemini CLI

```shell
npm install -g @google/gemini-cli
```

## Launch the Gemini CLI

```shell
gemini

# Initialize Gemini CLI and set up your environment
/init
```

1. Login with your Google account to access Gemini's features.

> [!NOTE]
> Don't save the GCP service account key file on your `Desktop`, currently path `./`, etc.

List available commands and shortcuts:

```shell
/help
```

### Interact with IDE (VS Code)

```
# Install Gemini IDE features
ide install

# Enable Gemini IDE features
ide enable

# Check Gemini IDE status
ide status
```

## Gemini CLI Extensions

Install the following extensions to enhance your Gemini CLI experience:

```shell
# Google Workspace
gemini extensions install https://github.com/gemini-cli-extensions/workspace

# GitHub MCP Server
gemini extensions install https://github.com/github/github-mcp-server

# Security by Gemini CLI
gemini extensions install https://github.com/gemini-cli-extensions/security

# Code Review by Gemini CLI (Review your code)
gemini extensions install https://github.com/gemini-cli-extensions/code-review

# Stitch by Google Labs (UI design)
gemini extensions install https://github.com/gemini-cli-extensions/stitch

# Ralph by Gemini CLI (AI agent orchestration and management)
gemini extensions install https://github.com/gemini-cli-extensions/ralph

# Firebase GenKit (Generate code snippets and documentation)
gemini extensions install https://github.com/gemini-cli-extensions/genkit

# Google Firebase (Build and manage agent skills)
gemini extensions install https://github.com/firebase/agent-skills

# Postgres by Gemini CLI (Manage your PostgreSQL databases)
# gemini extensions install https://github.com/gemini-cli-extensions/postgres

# Web Accessibility by Gemini CLI (Check accessibility issues in your web applications)
# gemini extensions install https://github.com/gemini-cli-extensions/web-accessibility

```

`.env` file example:

```shell
# Set the Gemini model to use
GEMINI_MODEL="gemini-3-pro-preview"

# Set your GitHub MCP Personal Access Token (PAT) for authentication
GITHUB_MCP_PAT="YOUR_GITHUB_PAT_HERE"
```

Uninstall an extension:

```shell
gemini extensions uninstall <extension-name>
```
