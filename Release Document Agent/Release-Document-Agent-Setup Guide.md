# Release Document Agent - Setup & Usage Guide

## Overview

The Release Document Agent is an automated tool that generates comprehensive release notes and documentation by analyzing JIRA tickets, pull requests, and related metadata. It creates structured, professional release documents without requiring manual implementation.

## Table of Contents

1. [Prerequisites](#prerequisites)
2. [Setup Instructions](#setup-instructions)
3. [Usage Guide](#usage-guide)
4. [Modes and Options](#modes-and-options)
5. [Troubleshooting](#troubleshooting)
6. [Examples](#examples)
7. [FAQ](#faq)

---

## Prerequisites

### Required Tools and Access

Before using the Release Document Agent, ensure you have:

#### 1. **Atlassian/JIRA Access**
- Valid JIRA account with read permissions
- Access to the specific JIRA project(s) containing your tickets
- Atlassian MCP Server tools installed and configured

#### 2. **GitHub Access** (if using GitHub integration)
- GitHub account with repository access
- Permissions to read pull requests and issues
- GitHub MCP Server tools available

#### 3. **VS Code Setup**
- VS Code with GitHub Copilot extension installed
- Agent support enabled in your workspace

### Permissions Checklist

Verify you have the following permissions:

- ✅ Read JIRA tickets in your project
- ✅ View JIRA ticket comments and metadata
- ✅ Access linked pull requests
- ✅ View GitHub repository content (if applicable)

---

## Setup Instructions

### Step 1: Verify Atlassian MCP Server Connection

Test that the Atlassian MCP server is accessible:

1. In VS Code, open the Command Palette (`Ctrl+Shift+P` or `Cmd+Shift+P`)
2. Verify Atlassian tools are available
3. Test connection by fetching a known JIRA ticket

**Quick Test:**
```
Ask Copilot: "List accessible Atlassian resources"
```

If this fails, you need to configure the Atlassian MCP server:
- Follow Atlassian MCP server documentation
- Ensure API tokens are properly configured
- Verify cloud ID settings

### Step 2: Verify GitHub Integration (Optional)

If your release documents need to reference GitHub PRs:

1. Ensure GitHub Copilot extension is installed
2. Sign in to GitHub through VS Code
3. Verify repository access

**Quick Test:**
```
Ask Copilot: "List recent pull requests in this repository"
```

### Step 3: Verify Agent Availability

1. Navigate to `.github/agents/` in your workspace
2. Confirm `Release Document Agent.agent.md` exists
3. The agent should automatically be available in Copilot

---

## Usage Guide

### Basic Invocation

The agent requires a **JIRA ticket number** as input. Use one of these formats:

#### Format 1: Direct Ticket Reference
```
Create release notes for JIRA-1234
```

#### Format 2: Explicit Request
```
Generate release document for HSS-5678
```

#### Format 3: With Context
```
Build release notes from PROJ-9012 with all linked PRs
```

### Input Parameters

| Parameter | Required | Format | Example |
|-----------|----------|--------|---------|
| JIRA Ticket | ✅ Yes | `PROJ-123` | `HSS-5678` |
| Mode | ❌ Optional | `quick` | `HSS-5678 quick` |

### Where to Invoke

You can invoke the Release Document Agent from:

1. **Chat Interface**: Type your request in the Copilot chat
2. **Agent Menu**: Select the agent from the agents list
3. **Command Palette**: Use VS Code command palette

---

## Modes and Options

### Standard Mode (Default)

**Best for:** Comprehensive, detailed release documentation

**Time:** 2-3 minutes  
**Depth:** Full ticket analysis, PR details, comments, breaking changes

**Usage:**
```
Create release notes for HSS-1234
```

**Output includes:**
- Complete overview with context
- 3-6 key changes with details
- Breaking changes (if any)
- Upgrade instructions
- Bug fixes list
- Known issues
- Related PRs and issues

---

### Quick Mode

**Best for:** Fast turnaround, simple releases, minimal details

**Time:** ~60 seconds  
**Depth:** Ticket summary, fix version, PR titles only

**Usage:**
```
Create release notes for HSS-1234 quick
```

**Output includes:**
- Brief overview (1-2 sentences)
- Top 3 key changes
- Related PR list (titles only)

---

## Troubleshooting

### Common Issues and Solutions

#### Issue 1: "Cannot access JIRA ticket"

**Symptoms:** Error message about missing ticket or access denied

**Solutions:**
1. Verify the ticket number is correct (e.g., `PROJ-123` not `PROJ123`)
2. Confirm you have read permissions for that JIRA project
3. Check if Atlassian MCP server is properly connected
4. Verify your JIRA credentials are valid

**Test command:**
```
Ask Copilot: "Get accessible Atlassian resources"
```

---

#### Issue 2: "Fix Version field is empty"

**Symptoms:** Release document shows no version number

**Solutions:**
1. Ensure the JIRA ticket has a "Fix Version" field populated
2. If the field is empty, manually update the JIRA ticket first
3. Or provide version in your request: "Create release notes for HSS-1234 for version 2.5.0"

---

#### Issue 3: "No linked PRs found"

**Symptoms:** PR section is empty or missing

**Solutions:**
1. Verify PRs are properly linked in the JIRA ticket
2. Check that PRs exist in GitHub
3. Ensure GitHub integration is working
4. Manually add PR links if needed after generation

---

#### Issue 4: "Agent takes too long"

**Symptoms:** Agent runs beyond expected time (>3 minutes)

**Solutions:**
1. Use **Quick Mode** instead: add `quick` to your request
2. Reduce scope: focus on specific ticket only
3. Check network connectivity to JIRA/GitHub
4. If ticket has many linked items (>10 PRs), expect longer processing

---

#### Issue 5: "Missing breaking changes or upgrade steps"

**Symptoms:** Document lacks critical migration information

**Solutions:**
1. Ensure JIRA ticket comments mention "breaking change" or "migration"
2. PR descriptions should include upgrade notes
3. After generation, manually add missing sections
4. Use the "Open in Editor" handoff to refine the document

---

## Examples

### Example 1: Standard Release Document

**Input:**
```
Create release notes for HSS-5928
```

**Expected Output:**
```markdown
## Release Notes: v2.5.0

**JIRA Ticket:** [HSS-5928](https://jira.example.com/browse/HSS-5928)
**Release Date:** December 31, 2025
**Version:** 2.5.0
**Status:** Done
**Priority:** High
**Contributors:** John Doe, Jane Smith

### Overview
This release introduces enhanced data validation...

### Key Changes
1. Implemented new validation framework in [src/validators/schema.ts](src/validators/schema.ts)
2. Upgraded authentication module to support OAuth 2.1
3. Fixed critical memory leak in background processor

### Upgrade Instructions
1. Run database migration: `npm run migrate:latest`
2. Update configuration file with new auth settings
3. Restart all services

### Related PRs
- PR #456: Add schema validation framework
- PR #457: OAuth 2.1 upgrade
```

---

### Example 2: Quick Mode

**Input:**
```
Create release notes for HSS-5928 quick
```

**Expected Output:**
```markdown
## Release Notes: v2.5.0

**JIRA:** [HSS-5928](link) | **Version:** 2.5.0 | **Date:** Dec 31, 2025

### Overview
Enhanced data validation and security improvements for the platform.

### Key Changes
1. New schema validation framework
2. OAuth 2.1 authentication upgrade
3. Memory leak fix in background processor

### Related PRs
- PR #456: Add schema validation framework
- PR #457: OAuth 2.1 upgrade
```

---

### Example 3: With Feedback Iteration

**First Request:**
```
Create release notes for HSS-5928
```

**Agent Output:** _(generates initial document)_

**Follow-up Request:**
```
Add more details about the breaking changes in the OAuth upgrade
```

**Agent Output:** _(updates Breaking Changes section with OAuth details)_

---

## FAQ

### Q1: Can I use this agent without JIRA?

**A:** No, the agent is specifically designed for JIRA-based workflows. It requires a JIRA ticket number and access to JIRA metadata.

---

### Q2: What if my ticket has more than 5 PRs?

**A:** The agent limits processing to the first 5 PRs to maintain efficiency. If you need all PRs included, you can:
1. Manually add remaining PRs after generation
2. Request the agent to focus on specific PRs
3. Use the "Open in Editor" handoff to refine

---

### Q3: Can I customize the document format?

**A:** Yes! After generation:
1. Use the **"Open in Editor"** handoff to get an editable version
2. Modify the template in the agent file (`.github/agents/Release Document Agent.agent.md`)
3. Provide format preferences in your request: "Create release notes for HSS-1234 with emphasis on security changes"

---

### Q4: How do I export to Confluence or GitHub?

**A:** Use the built-in handoffs:

1. **For Confluence:**
   - After document is generated, click **"Export to Confluence"** handoff
   - Agent will convert markdown to Confluence format and create a page

2. **For GitHub Release:**
   - Click **"Create GitHub Release"** handoff
   - Agent will create a GitHub release draft

---

### Q5: What if the version number is wrong?

**A:** The agent extracts version from JIRA's "Fix Version" field. To fix:
1. Update the "Fix Version" field in the JIRA ticket
2. Re-run the agent
3. Or manually edit after using "Open in Editor" handoff

---

### Q6: Can I generate release notes for multiple tickets at once?

**A:** Not directly. The agent is designed for single-ticket focus to maintain accuracy. For multiple tickets:
1. Generate each ticket separately
2. Manually combine the results
3. Or create a parent/epic ticket that links all related tickets

---

### Q7: How long does generation take?

**A:** 
- **Standard Mode:** 2-3 minutes
- **Quick Mode:** ~60 seconds

Time varies based on:
- Number of linked PRs
- Ticket complexity
- Network speed to JIRA/GitHub

---

### Q8: Will the agent modify my code?

**A:** **No.** This is purely a documentation agent. It will:
- ✅ Read JIRA tickets
- ✅ Read pull requests
- ✅ Generate markdown documents
- ❌ **Never modify source code**
- ❌ **Never create implementation PRs**

---

## Best Practices

### 1. **Prepare Your JIRA Ticket**
Before running the agent:
- Ensure "Fix Version" field is populated
- Link all relevant PRs to the ticket
- Add comments about breaking changes or migration steps
- Update ticket status to "Done" or "Resolved"

### 2. **Use Quick Mode Wisely**
Quick mode is ideal for:
- Simple bug fixes
- Patch releases
- Urgent documentation needs

Use Standard mode for:
- Major version releases
- Breaking changes
- Complex feature rollouts

### 3. **Iterative Refinement**
The agent supports feedback loops:
1. Generate initial document
2. Review output
3. Request specific additions: "Add more detail about migration steps"
4. Refine until satisfied

### 4. **Leverage Handoffs**
After generation, use handoffs for:
- **"Open in Editor"**: Make manual refinements
- **"Preview in Browser"**: See formatted HTML
- **"Export to Confluence"**: Publish to team wiki
- **"Create GitHub Release"**: Publish to repository

---

## Getting Help

If you encounter issues not covered in this guide:

1. **Check Agent Logs**: Review any error messages in the Copilot chat
2. **Verify Permissions**: Ensure JIRA and GitHub access is working
3. **Test Connections**: Use the quick tests in the Setup section
4. **Simplify Request**: Try Quick mode with minimal parameters
5. **Manual Fallback**: Use "Open in Editor" and manually complete the document

---

## Agent Configuration Reference

The agent is configured in: `.github/agents/Release Document Agent.agent.md`

**Key Settings:**
- **Time Budget:** 2-3 minutes (standard), 60 seconds (quick)
- **Max PRs:** 5 per ticket
- **Max Comments:** 10 per ticket
- **Template:** Standard or Quick mode templates

To modify these settings, edit the agent configuration file directly.

---

## Updates and Maintenance

This agent is maintained as part of the HSS Human Services workspace.

**Current Version:** 1.0  
**Last Updated:** December 31, 2025  
**Compatibility:** GitHub Copilot Agents, Atlassian MCP Server, GitHub MCP Server

For updates or feature requests, contact your workspace administrator.
