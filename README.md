# AI Agent Innovators Challenge 2025 — Submission

**Winner, AI Innovators Challenge 2025**

Two AI agents that automate documentation-heavy steps of the software delivery cycle. Both are VS Code
GitHub Copilot custom agents (`.agent.md`) that read Jira and GitHub through MCP servers and produce a
structured document for a human to review. Neither agent writes or changes source code.

| Agent | Input | Output | Folder |
|-------|-------|--------|--------|
| **Release Documentation Agent** | A Jira ticket key | Release notes: version, key changes, upgrade steps, known issues, related PRs | `Release Documentation Agent` |
| **Test Strategy & Plan Creation Agent** | A Jira epic key | Test strategy and plan built from the epic and all of its child stories | `Test Strategy & Plan Creation from epics and stories` |

## The problem

- Release notes are written by hand from tickets, pull requests and comments, so they are slow to produce and
  inconsistent between releases.
- Test strategies and plans are rebuilt from scratch for every epic: read the epic, read every story, pull out
  the acceptance criteria, then structure it all.

Both are repetitive, rule-driven and tied to a source of truth that already lives in Jira and GitHub, which makes
them a good fit for an agent. The goal was to cut the effort from hours to minutes while making the output
consistent and traceable to the tickets.

## How the agents work

```
 Jira ticket / epic key
          │
          ▼
 Copilot custom agent (.agent.md)
   ├─ research subagent ── Atlassian MCP (tickets, epics, child stories, fix version)
   │                    └─ GitHub MCP     (linked pull requests)
   ├─ draft the document from a fixed template
   └─ pause for user feedback, then loop (gather more context, refine)
          │
          ▼
 Markdown draft  ──►  handoffs: edit · HTML preview · Confluence · GitHub release / test cases
```

Design decisions shared by both agents:

- **Planner, not implementer.** Each has explicit stopping rules: if the agent considers editing files or
  implementing anything, it must stop. It only drafts documentation.
- **Strict scoping.** Each agent uses only the ticket (or epic and its children) it was given, so unrelated data
  does not leak into the document.
- **Time-boxed research.** Context gathering runs in a subagent with a fixed time budget, and a quick mode skips
  the subagent for speed.
- **Human in the loop.** The agent presents a draft and waits for feedback before refining.
- **Standard connectors.** Jira and GitHub are reached through MCP servers, so no integration is hardcoded.

## 1. Release Documentation Agent

**Invoke:** `Create release notes for <TICKET-KEY>` or `Create release notes for <TICKET-KEY> quick`

| Mode | What it does | Time budget |
|------|--------------|-------------|
| Standard (default) | Subagent research: ticket, Fix Version, directly linked PRs, then full document | ~2–3 min |
| Quick | Direct tool calls: ticket summary, Fix Version, PR titles; Overview and Key Changes only | ~60 s |

- **Scoping:** the version comes from the ticket's *Fix Version* field, and only PRs directly associated with
  that ticket are included.
- **Output:** metadata (version, date, status, contributors), overview, key changes, upgrade instructions,
  known issues with workarounds, further considerations and related PRs.
- **Handoffs:** Open in Editor · Preview in Browser · Export to Confluence · Create GitHub Release.

## 2. Test Strategy & Plan Creation Agent

**Invoke:** `Create test strategy for <EPIC-KEY>`, optionally with `quick` or `detailed`.

| Mode | Stories read | Output | Time budget |
|------|--------------|--------|-------------|
| Quick | up to 10 | Objectives, scope, key test areas | ~60 s |
| Standard (default) | up to 20 | Full strategy: functional / non-functional / regression approach, automation strategy, environments, coverage metrics, risk assessment, entry/exit criteria, schedule, roles | ~2–3 min |
| Detailed | all | Standard plus executive summary, automation ROI, test data strategy, defect management, dependency mapping, CI/CD plan, RACI | ~3–4 min |

- **Scoping:** the epic plus all of its child stories and their acceptance criteria. The agent also reads the
  Fix Version or Sprint, and labels such as performance, security or accessibility, to shape the plan.
- **Handoffs:** Open in Editor · Preview in Browser · Export to Confluence · Create Test Cases ·
  Generate Automation Framework · Create Test Data Plan.

## What is in each zip

```
<agent folder>/
├── <Agent>.agent.md          # the custom agent definition (tools, handoffs, workflow, templates)
├── <Agent>.prompt.md         # ready-to-use prompts for the agent
├── <Agent> Setup Guide.md    # prerequisites, setup, usage, troubleshooting, FAQ
├── mcp.json                  # MCP server configuration (Atlassian + GitHub)
├── Output of demo/           # sample generated document (HTML)
└── Demo video/               # recorded walkthrough
```

## Setup (short version)

1. Install VS Code with the **GitHub Copilot** extension (agent mode enabled).
2. Configure the **Atlassian** and **GitHub** MCP servers using the provided `mcp.json`. Supply your own
   credentials. Never commit tokens.
3. Copy the `.agent.md` file into `.github/agents/` in your workspace.
4. In Copilot Chat, select the agent and give it a ticket or epic key.

The full steps and troubleshooting are in each agent's Setup Guide.

## Tech stack

GitHub Copilot custom agents · VS Code · Model Context Protocol (Atlassian, GitHub) · Jira · Markdown / HTML output

## Results

- Sample outputs for a real ticket and a real epic are in each `Output of demo/` folder.
- Measured impact: *[add: time per document before vs. after, and how many teams or releases used it]*

## Author

Ayush Chourasia
