# Test Strategy Agent - Setup & Usage Guide

## Overview

The **Test Strategy & Plan Creation Agent** is a specialized AI agent that generates comprehensive test strategies and detailed test plans from Agile epics and user stories in JIRA. It analyzes epic requirements, child stories, acceptance criteria, and dependencies to create actionable test documentation.

**Version:** 1.0  
**Last Updated:** December 31, 2025  
**Agent File:** `Test Strategy Agent.agent.md`

---

## Table of Contents

1. [Prerequisites](#prerequisites)
2. [Setup Instructions](#setup-instructions)
3. [Configuration](#configuration)
4. [Usage Guide](#usage-guide)
5. [Operation Modes](#operation-modes)
6. [Examples](#examples)
7. [Troubleshooting](#troubleshooting)
8. [Best Practices](#best-practices)
9. [FAQ](#faq)
10. [Support](#support)

---

## Prerequisites

### Required Tools & Access

#### 1. VS Code Extensions
- **GitHub Copilot** (with agent capabilities)
- **GitHub Pull Request and Issues** extension
- **Atlassian for VS Code** extension (for JIRA integration)

#### 2. Atlassian/JIRA Access
- Valid JIRA account with read permissions
- Access to the specific JIRA project containing epics
- Atlassian MCP Server configured and authenticated

#### 3. Permissions Required
- **JIRA Permissions:**
  - View Issues
  - Browse Projects
  - View Development Tools (for linked PRs)
  
- **GitHub Permissions (optional but recommended):**
  - Read access to repositories (for technical context in detailed mode)
  - Access to CI/CD pipeline configurations

#### 4. System Requirements
- VS Code version 1.85 or higher
- GitHub Copilot subscription (Individual, Business, or Enterprise)
- Active internet connection
- Minimum 4GB RAM (8GB recommended for detailed mode)

---

## Setup Instructions

### Step 1: Install Required Extensions

1. **Install GitHub Copilot:**
   ```
   Open VS Code → Extensions (Ctrl+Shift+X)
   Search: "GitHub Copilot"
   Click: Install
   Sign in with your GitHub account
   ```

2. **Install Atlassian Extension:**
   ```
   Open VS Code → Extensions (Ctrl+Shift+X)
   Search: "Atlassian for VS Code"
   Click: Install
   ```

3. **Install GitHub PR Extension:**
   ```
   Open VS Code → Extensions (Ctrl+Shift+X)
   Search: "GitHub Pull Requests and Issues"
   Click: Install
   ```

### Step 2: Configure Atlassian MCP Server

1. **Authenticate with JIRA:**
   ```
   Open VS Code Command Palette (Ctrl+Shift+P)
   Type: "Atlassian: Authenticate"
   Enter your JIRA site URL: https://yourcompany.atlassian.net
   Complete OAuth flow or provide API token
   ```

2. **Verify Connection:**
   ```
   Command Palette → "Atlassian: Test Connection"
   Should show: ✓ Connected to [Your JIRA Site]
   ```

3. **Configure MCP Server Settings:**
   - Open VS Code Settings (Ctrl+,)
   - Search for "MCP Server"
   - Verify Atlassian MCP Server is enabled
   - Check that permissions include: `read:jira-work`, `read:jira-user`

### Step 3: Place Agent File

1. **Copy the agent file** to your workspace:
   ```
   Location: .github/agents/Test Strategy Agent.agent.md
   ```

2. **Verify agent is recognized:**
   ```
   Open Copilot Chat (Ctrl+Shift+I)
   Type: @workspace /agents
   Should see: "Test Strategy & Plan Creation Agent" in the list
   ```

### Step 4: Test the Setup

1. **Run a quick test:**
   ```
   In Copilot Chat, type:
   @Test Strategy & Plan Creation Agent JIRA-123 quick
   
   (Replace JIRA-123 with a valid epic number from your JIRA)
   ```

2. **Verify output:**
   - Agent should fetch the epic details
   - Generate a basic test strategy document
   - Complete within 60 seconds

---

## Configuration

### Agent Configuration Options

The agent can be customized by editing the `.agent.md` file:

#### 1. Time Budgets
```markdown
<efficiency_guidelines>
- Research phase: 60-120 seconds max
- Document drafting: 30-60 seconds max
- Quality review: 15-30 seconds max
```

**To adjust:**
- Increase time budgets for larger epics (100+ stories)
- Decrease for faster iteration in development environments

#### 2. Story Limits
```markdown
**Standard Mode:**
- Fetch: epic, child stories (max 20)

**Detailed Mode:**
- Comprehensive analysis with all child stories
```

**To adjust:**
- Change `max 20` to higher number for larger epics
- Set lower limits for faster processing

#### 3. Template Customization

**Location in agent file:** `<document_style_guide>` section

**To customize:**
1. Locate the template you want to modify (Quick/Standard/Detailed)
2. Add/remove sections as needed
3. Update metadata fields to match your organization
4. Save the agent file

**Example customization:**
```markdown
**Your Company Name:** {Company}
**Compliance Level:** {SOC2/HIPAA/etc.}
**Custom Field:** {Your metric}
```

---

## Usage Guide

### Basic Usage

#### Invoke the Agent

**Method 1: Via Copilot Chat**
```
@Test Strategy & Plan Creation Agent EPIC-1234
```

**Method 2: Via Command Palette**
```
Ctrl+Shift+P → "Copilot: Run Agent"
Select: "Test Strategy & Plan Creation Agent"
Input: EPIC-1234
```

**Method 3: Via File Reference**
```
Open the agent file, then in Copilot Chat:
#file:Test Strategy Agent.agent.md Create test strategy for EPIC-1234
```

#### Specify Operation Mode

**Quick Mode (60 seconds):**
```
@Test Strategy & Plan Creation Agent EPIC-1234 quick
```

**Standard Mode (default, 2-3 minutes):**
```
@Test Strategy & Plan Creation Agent EPIC-1234
```

**Detailed Mode (3-4 minutes):**
```
@Test Strategy & Plan Creation Agent EPIC-1234 detailed
```

### Advanced Usage

#### 1. Batch Processing Multiple Epics
```
For epic in EPIC-1234, EPIC-1235, EPIC-1236:
@Test Strategy & Plan Creation Agent {epic} standard
```

#### 2. Iterative Refinement
```
First pass:
@Test Strategy & Plan Creation Agent EPIC-1234 quick

Review and then:
Please expand the automation strategy section with specific tools

Add more detail on performance testing approach
```

#### 3. Export and Use Handoffs

After generating a test strategy, use the handoffs:

- **"Open in Editor"** → Creates untitled file for editing
- **"Preview in Browser"** → Renders as HTML
- **"Export to Confluence"** → Publishes to Confluence space
- **"Create Test Cases"** → Generates detailed test cases
- **"Generate Automation Framework"** → Creates automation setup
- **"Create Test Data Plan"** → Generates data strategy

---

## Operation Modes

### Quick Mode 🚀
**When to use:**
- Initial epic analysis
- Stakeholder presentations
- Quick feasibility assessment
- Time-sensitive situations

**What you get:**
- Test Objectives
- Scope (In/Out)
- Key Test Areas (3-5 items)
- User Stories list
- Basic structure

**Time:** ~60 seconds  
**Invocation:** `EPIC-123 quick`

---

### Standard Mode 📋
**When to use:**
- Sprint planning
- Regular test plan creation
- Balanced detail vs. speed
- Most common scenarios

**What you get:**
- Full test objectives (3+)
- Detailed scope
- Test approach & strategy (functional, non-functional, regression)
- Automation strategy
- Test environments
- Coverage metrics
- User stories with acceptance criteria
- Risk assessment (3-6 risks)
- Test deliverables
- Entry/exit criteria
- Test schedule
- Roles & responsibilities

**Time:** 2-3 minutes  
**Invocation:** `EPIC-123` or `EPIC-123 standard`

---

### Detailed Mode 🎯
**When to use:**
- Critical/complex epics
- Regulatory/compliance requirements
- Enterprise-level documentation
- Comprehensive audits

**What you get:**
- Everything in Standard Mode PLUS:
- Executive summary
- Comprehensive test approach (10+ test types)
- Detailed automation strategy with ROI
- Test data strategy
- Defect management workflow
- Dependencies & integration mapping
- CI/CD integration plan
- RACI matrix
- Communication plan
- Test tools & infrastructure
- Success criteria & Definition of Done
- Appendices and glossary

**Time:** 3-4 minutes  
**Invocation:** `EPIC-123 detailed`

---

## Examples

### Example 1: Quick Test Strategy for New Feature

**Scenario:** Product manager wants quick feasibility assessment for a new feature epic.

**Command:**
```
@Test Strategy & Plan Creation Agent HSS-5678 quick
```

**Expected Output:**
```markdown
## Test Strategy: User Authentication Enhancement

**Epic:** [HSS-5678](link) | **Sprint/Version:** 2024.Q1 | **Date:** Dec 31, 2025

### Test Objectives
Validate multi-factor authentication implementation and ensure seamless integration 
with existing authentication system while maintaining backward compatibility.

### Scope
**In Scope:**
- MFA enrollment flow
- MFA verification during login
- SMS and email code delivery
- Fallback authentication methods

**Out of Scope:**
- Third-party SSO integration
- Legacy authentication system refactoring
- Mobile app MFA

### Key Test Areas
1. MFA enrollment user journey and UI validation
2. Code generation, delivery, and verification logic
3. Integration with existing auth service and session management
4. Error handling and fallback scenarios
5. Security validation (rate limiting, code expiration)

### User Stories
- Story #5679: As a user, I can enable MFA on my account
- Story #5680: As a user, I can verify my identity using MFA code
- Story #5681: As a user, I can recover access if MFA device is unavailable
```

**Time to generate:** ~45 seconds  
**Use case:** Quick stakeholder review, feasibility check

---

### Example 2: Standard Test Plan for Sprint

**Scenario:** QA lead needs complete test plan for upcoming sprint.

**Command:**
```
@Test Strategy & Plan Creation Agent PROJ-1234
```

**Expected Output:** Full test strategy with:
- 3 test objectives
- Detailed scope (in/out)
- Test approach for functional, integration, non-functional testing
- Automation strategy (tools, frameworks, 70% coverage target)
- Test environments (Dev, Staging, Production-like)
- Coverage metrics (Unit 80%, Integration 70%, E2E 60%)
- 15 user stories with acceptance criteria
- Risk assessment table (5 risks with mitigation)
- Entry/exit criteria
- Test schedule with 8 milestones
- Roles & responsibilities (6 roles)

**Time to generate:** ~2 minutes 30 seconds  
**Use case:** Sprint planning, test execution preparation

---

### Example 3: Detailed Strategy for Critical Release

**Scenario:** Enterprise release with compliance requirements.

**Command:**
```
@Test Strategy & Plan Creation Agent COMP-9999 detailed
```

**Expected Output:** Comprehensive 30+ page document including:
- Executive summary
- All standard sections
- Detailed test data strategy with privacy considerations
- Complete defect management workflow
- Dependencies matrix (internal/external)
- CI/CD integration with quality gates
- RACI matrix for all activities
- Communication plan with reporting schedule
- Test tools & infrastructure setup
- Success criteria & Definition of Done
- Appendices (templates, glossary, samples)

**Time to generate:** ~3 minutes 45 seconds  
**Use case:** Major releases, compliance audits, enterprise documentation

---

### Example 4: Iterative Refinement

**Scenario:** Start with quick mode, then refine based on feedback.

**Iteration 1:**
```
@Test Strategy & Plan Creation Agent API-456 quick
```

**Review output, then:**
```
Please expand this to standard mode with full automation strategy
```

**Agent switches to standard mode and adds:**
- Automation approach with specific tools
- CI/CD integration details
- Coverage metrics and targets

**Further refinement:**
```
Add performance testing approach for 10,000 concurrent API calls
```

**Agent adds:**
- Performance testing section
- Load/stress test scenarios
- Tools and infrastructure needs

**Time to generate:** ~60s (quick) + ~90s (upgrade) + ~30s (refinement) = ~3 minutes total  
**Use case:** Progressive elaboration, exploratory planning

---

## Troubleshooting

### Common Issues and Solutions

#### Issue 1: "Cannot connect to JIRA"

**Symptoms:**
```
Error: Unable to fetch epic PROJ-123
Error: Atlassian MCP Server not available
```

**Solutions:**
1. **Verify JIRA authentication:**
   ```
   VS Code → Command Palette → "Atlassian: Authenticate"
   Re-authenticate with your credentials
   ```

2. **Check MCP Server status:**
   ```
   VS Code → Output Panel → Select "Atlassian MCP Server"
   Look for connection errors
   ```

3. **Verify permissions:**
   - Ensure your JIRA account has "Browse Projects" permission
   - Check you have access to the specific JIRA project

4. **Test connection manually:**
   ```
   In Copilot Chat:
   @workspace Use Atlassian MCP tools to list my JIRA projects
   ```

---

#### Issue 2: "Epic not found" or "No child stories"

**Symptoms:**
```
Could not find epic PROJ-123
Epic PROJ-456 has no child stories
```

**Solutions:**
1. **Verify epic number format:**
   - Use correct format: `PROJECT-123` (not `PROJ 123` or `#123`)
   - Check the project key is correct

2. **Check epic status:**
   - Epic must be accessible to your account
   - Epic should not be archived or in a restricted project

3. **Verify child stories exist:**
   - Open epic in JIRA and check for linked stories
   - Ensure stories are properly linked as "child issues"

4. **Try with JQL:**
   ```
   Manually verify in JIRA:
   parent = PROJ-123
   ```

---

#### Issue 3: Agent times out or runs too long

**Symptoms:**
```
Agent execution exceeded time limit
Response truncated due to timeout
```

**Solutions:**
1. **Use appropriate mode:**
   - For large epics (30+ stories), start with Quick mode
   - Avoid Detailed mode for epics with 50+ stories

2. **Adjust story limits:**
   - Edit agent file: Change `max 20` to `max 10` in Standard mode
   - This reduces processing time

3. **Split large epics:**
   - If epic has 100+ stories, consider creating separate test strategies
   - Group stories by feature area

4. **Optimize parallel processing:**
   - Ensure good internet connection (MCP calls are network-intensive)
   - Close other VS Code extensions that may compete for resources

---

#### Issue 4: Missing acceptance criteria in output

**Symptoms:**
```
Stories listed but no acceptance criteria shown
"No acceptance criteria found" messages
```

**Solutions:**
1. **Check JIRA story format:**
   - Ensure acceptance criteria are in the Description field
   - Use clear formatting (bullets, numbered lists)

2. **Use custom fields:**
   - If your team uses custom fields for AC, mention in agent prompt:
     ```
     EPIC-123 - Note: Acceptance criteria are in "AC" custom field
     ```

3. **Manual extraction:**
   - For critical stories, add AC manually to generated document
   - Use "Open in Editor" handoff to refine

4. **Improve JIRA hygiene:**
   - Encourage team to use consistent AC formatting
   - Use templates in JIRA for story creation

---

#### Issue 5: Generated document has placeholders

**Symptoms:**
```
{TBD}
{To be determined}
{X hours}
```

**Solutions:**
1. **This is expected for some fields:**
   - Agent uses placeholders when data is not in JIRA
   - Fill in during document review phase

2. **Improve JIRA data quality:**
   - Add story points to stories
   - Assign stories to team members
   - Set fix versions and sprints

3. **Use iterative refinement:**
   ```
   After initial generation:
   Please replace {X hours} placeholders with estimates based on story points
   Calculate using 1 story point = 4 hours
   ```

4. **Manual completion:**
   - Use "Open in Editor" handoff
   - Fill in team-specific details

---

#### Issue 6: Automation strategy is too generic

**Symptoms:**
```
Tools: {Jest, Pytest, etc.}
Generic framework recommendations
```

**Solutions:**
1. **Use Detailed mode:**
   ```
   EPIC-123 detailed
   ```
   - This mode searches your codebase for existing test frameworks

2. **Provide context in prompt:**
   ```
   EPIC-123 - Note: We use Cypress for E2E, Jest for unit tests, and k6 for performance
   ```

3. **Search workspace first:**
   - If you have `package.json` or test configs in workspace
   - Agent in Detailed mode will detect them automatically

4. **Post-generation refinement:**
   ```
   Update automation strategy to use our existing Cypress framework
   and Azure Pipelines for CI/CD
   ```

---

## Best Practices

### 1. JIRA Hygiene

**Before running the agent:**
- ✓ Ensure epic has clear summary and description
- ✓ All child stories are properly linked
- ✓ Acceptance criteria are documented in stories
- ✓ Fix Version or Sprint is set on epic
- ✓ Story points estimated (for effort calculation)
- ✓ Labels applied (performance, security, etc.)

**JIRA Template Example:**
```
Epic: USER-AUTH-ENHANCEMENT
Summary: Implement Multi-Factor Authentication
Description: [Detailed epic description with context]
Fix Version: 2024.Q1
Labels: security, authentication, high-priority

Child Stories (10):
- Story 1: Clear title, acceptance criteria, 5 story points
- Story 2: Clear title, acceptance criteria, 3 story points
- ...
```

---

### 2. Choosing the Right Mode

| Situation | Recommended Mode | Reasoning |
|-----------|------------------|-----------|
| Initial exploration | Quick | Fast feedback, low time investment |
| Sprint planning | Standard | Balanced detail, actionable plan |
| Complex epics (20+ stories) | Standard | Comprehensive without overwhelming |
| Critical releases | Detailed | Full documentation, audit trail |
| Compliance requirements | Detailed | All sections needed for compliance |
| Rapid prototyping | Quick | Speed over completeness |
| Large epics (50+ stories) | Quick → Standard | Iterate from quick to standard |

---

### 3. Iterative Workflow

**Recommended approach:**

1. **Start small:** Use Quick mode for initial assessment
   ```
   EPIC-123 quick
   ```

2. **Review and decide:** Check if Quick mode output is sufficient
   - If yes: Use "Open in Editor" and refine manually
   - If no: Upgrade to Standard

3. **Upgrade as needed:**
   ```
   Please expand this to standard mode with full test approach
   ```

4. **Targeted refinement:**
   ```
   Add detailed performance testing section with specific metrics
   Expand automation strategy with ROI calculation
   ```

5. **Finalize:** Use handoffs to export or create test cases

**Time investment:**
- Quick → Review → Done: 2-3 minutes
- Quick → Standard → Review → Done: 4-5 minutes
- Standard → Detailed → Review → Done: 5-7 minutes

---

### 4. Document Customization

**After generation:**

1. **Use "Open in Editor" handoff** to get editable document

2. **Fill in team-specific details:**
   - Team member names
   - Specific tool versions
   - Environment URLs
   - Company-specific processes

3. **Add organizational context:**
   - Compliance requirements
   - Company naming conventions
   - Internal links and resources

4. **Adjust timelines:**
   - Update dates based on sprint schedule
   - Align milestones with team capacity

5. **Save and version:**
   ```
   Save as: Test_Strategy_EPIC-123_v1.0.md
   Commit to: docs/test-strategies/
   Link to: JIRA epic as attachment
   ```

---

### 5. Integration with Workflow

**Recommended integration points:**

**Sprint Planning:**
1. Product Owner presents epics for upcoming sprint
2. QA Lead runs agent in Standard mode for each epic
3. Team reviews generated test strategies
4. Adjust test effort estimates in sprint capacity

**Backlog Refinement:**
1. Team refines epic acceptance criteria
2. Run agent in Quick mode to validate testability
3. Identify missing acceptance criteria or edge cases
4. Update epic and re-run agent

**Test Execution:**
1. Use generated test strategy as blueprint
2. Create detailed test cases (use handoff)
3. Set up automation framework (use handoff)
4. Track execution against milestones in document

**Release Planning:**
1. Run agent in Detailed mode for release epic
2. Use as input for release readiness review
3. Share with stakeholders for sign-off
4. Export to Confluence for team reference

---

### 6. Quality Assurance for Generated Documents

**Before using the document:**

✓ **Verify accuracy:**
- Epic number and title match JIRA
- All child stories are included
- Acceptance criteria are correctly extracted

✓ **Check completeness:**
- All required sections present (for chosen mode)
- No excessive {TBD} placeholders
- Metrics have specific targets

✓ **Validate feasibility:**
- Timeline is realistic for team capacity
- Automation targets are achievable
- Test environment requirements are available

✓ **Review risks:**
- Identified risks are relevant to epic
- Mitigation strategies are actionable
- Ownership is assigned

✓ **Confirm alignment:**
- Test approach matches team practices
- Tools align with existing infrastructure
- Roles match team structure

**If issues found:** Use iterative refinement to fix specific sections

---

### 7. Collaboration and Sharing

**Sharing the document:**

1. **Within Team:**
   - Use "Export to Confluence" handoff
   - Attach to JIRA epic
   - Share in team chat with context

2. **With Stakeholders:**
   - Use "Preview in Browser" for presentation
   - Export as PDF for offline review
   - Create summary slide from Executive Summary section

3. **For Approval:**
   - Highlight key sections: Scope, Schedule, Exit Criteria
   - Include risks and mitigation
   - Request sign-off from Product Owner and QA Lead

**Feedback loop:**
```
Share document → Collect feedback → Refine with agent → Re-share
```

**Example refinement prompt:**
```
Based on team feedback, update the document:
- Change test environment from AWS to Azure
- Add API contract testing with Pact
- Extend timeline by 1 week for performance testing
```

---

## FAQ

### Q1: Can I use this agent offline?
**A:** No, the agent requires internet connection to access JIRA via Atlassian MCP Server and to run GitHub Copilot.

### Q2: Does the agent create test cases automatically?
**A:** The agent creates a test strategy document with test areas and acceptance criteria. Use the "Create Test Cases" handoff to generate detailed test cases from the strategy.

### Q3: Can I customize the templates?
**A:** Yes, edit the `Test Strategy Agent.agent.md` file in the `<document_style_guide>` section to customize templates to your organization's needs.

### Q4: How many stories can the agent handle?
**A:** 
- Quick mode: Up to 10 stories
- Standard mode: Up to 20 stories (configurable)
- Detailed mode: All stories (50+ may take longer)

### Q5: Can I use this for non-JIRA projects?
**A:** The agent is designed for JIRA epics. For other project management tools, you would need to modify the agent's research section to use different tools.

### Q6: What if my epic has no acceptance criteria?
**A:** The agent will note missing acceptance criteria and recommend adding them. Use iterative refinement to add acceptance criteria manually to the document.

### Q7: Can the agent update existing test strategies?
**A:** Not directly. The agent creates new documents. To update existing strategies, generate a new version and use diff tools to merge changes.

### Q8: Does it support multiple languages?
**A:** The agent generates documents in English by default. Modify the agent file to add language preferences if needed.

### Q9: How do I handle large epics (100+ stories)?
**A:** 
- Option 1: Use Quick mode for overview, then create separate strategies for story groups
- Option 2: Increase story limit in agent configuration
- Option 3: Split epic into smaller epics

### Q10: Can I run multiple agents in parallel?
**A:** Yes, but each agent instance uses Copilot resources. For best performance, run one at a time or use Quick mode for parallel execution.

---

## Support

### Getting Help

**1. Agent Issues:**
- Check this setup guide's [Troubleshooting](#troubleshooting) section
- Review [Best Practices](#best-practices) for usage patterns
- Check VS Code Output panel for error details

**2. JIRA Connection Issues:**
- Atlassian MCP Server documentation: [Atlassian Forge Docs](https://developer.atlassian.com/platform/forge/)
- VS Code Atlassian extension: [Marketplace](https://marketplace.visualstudio.com/items?itemName=Atlassian.atlascode)

**3. GitHub Copilot Issues:**
- GitHub Copilot documentation: [GitHub Docs](https://docs.github.com/copilot)
- VS Code GitHub Copilot: [Marketplace](https://marketplace.visualstudio.com/items?itemName=GitHub.copilot)

### Feedback and Improvements

**To suggest improvements:**
1. Document your use case and desired enhancement
2. Provide example epic and expected output
3. Submit via your team's feedback channel

**To report bugs:**
1. Note the exact command used
2. Capture error message from Output panel
3. Include JIRA epic number (if shareable)
4. Share generated output (redact sensitive info)

### Community Resources

- **VS Code Agent Development:** [VS Code Agent Guide](https://code.visualstudio.com/docs)
- **MCP Server Documentation:** [Model Context Protocol](https://modelcontextprotocol.io/)
- **JIRA API Reference:** [Atlassian REST API](https://developer.atlassian.com/cloud/jira/platform/rest/v3/)

---

## Quick Reference Card

### Commands Cheat Sheet

```
# Basic usage
@Test Strategy & Plan Creation Agent EPIC-123

# Quick mode (60s)
@Test Strategy & Plan Creation Agent EPIC-123 quick

# Standard mode (default, 2-3min)
@Test Strategy & Plan Creation Agent EPIC-123 standard

# Detailed mode (3-4min)
@Test Strategy & Plan Creation Agent EPIC-123 detailed

# Iterative refinement
Expand automation strategy section
Add performance testing details
Update roles with specific team member names

# Handoffs
Open in Editor → Edit document
Preview in Browser → HTML view
Export to Confluence → Publish
Create Test Cases → Generate test cases
Generate Automation Framework → Setup framework
Create Test Data Plan → Data strategy
```

### Mode Comparison

| Feature | Quick | Standard | Detailed |
|---------|-------|----------|----------|
| Time | 60s | 2-3min | 3-4min |
| Stories | 10 | 20 | All |
| Test Approach | Basic | Full | Comprehensive |
| Automation | No | Yes | Yes + ROI |
| Test Data | No | No | Yes |
| Defect Mgmt | No | No | Yes |
| RACI Matrix | No | No | Yes |
| CI/CD Integration | No | Basic | Detailed |
| Use Case | Quick check | Sprint planning | Enterprise release |

### File Locations

```
Agent File: .github/agents/Test Strategy Agent.agent.md
Setup Guide: .github/agents/Test Strategy Agent - Setup Guide.md
Generated Docs: Save to docs/test-strategies/ (recommended)
```

---

## Changelog

### Version 1.0 (December 31, 2025)
- Initial release
- Three operation modes (Quick, Standard, Detailed)
- JIRA epic integration via Atlassian MCP
- Comprehensive templates with 25+ testing dimensions
- Parallel processing optimization
- Quality checks and validation
- Multiple handoff options

---

## License & Attribution

This agent was created for the **AI Agent Innovators Challenge 2025**.

**Usage Rights:**
- Free to use within your organization
- Modify templates to fit your needs
- Share within your team

**Attribution:**
Please retain the "Generated for AI Agent Innovators Challenge 2025" footer in generated documents.

---

**Document Version:** 1.0  
**Last Updated:** December 31, 2025  
**Maintained By:** QA Engineering Team  

For questions or support, contact your QA Lead or DevOps team.
