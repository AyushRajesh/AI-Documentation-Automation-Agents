# Release Document Agent - Prompt Guide

## Quick Start

Use these prompts to invoke the Release Document Agent for generating release documentation:

---

## Basic Prompts

### Standard Mode (Comprehensive)
```
Create release notes for [JIRA-TICKET-NUMBER]
```

**Example:**
```
Create release notes for HSS-5928
```

---

### Quick Mode (Fast & Minimal)
```
Create release notes for [JIRA-TICKET-NUMBER] quick
```

**Example:**
```
Create release notes for HSS-5928 quick
```

---

## Detailed Prompt Templates

### Template 1: Standard Release Document
```
Generate release document for [JIRA-TICKET-NUMBER]
```

**What you get:**
- Complete overview with context (1-3 sentences)
- 3-6 key changes with file links and details
- Breaking changes (if applicable)
- Step-by-step upgrade instructions
- Bug fixes list
- Known issues and workarounds
- Full list of related PRs and issues
- **Time:** 2-3 minutes

**Example:**
```
Generate release document for PROJ-9012
```

---

### Template 2: Quick Release Notes
```
Create release notes for [JIRA-TICKET-NUMBER] quick
```

**What you get:**
- Brief overview (1-2 sentences)
- Top 3 key changes
- Related PR titles only
- **Time:** ~60 seconds

**Example:**
```
Create release notes for HSS-1234 quick
```

---

### Template 3: With Context Specification
```
Build release notes from [JIRA-TICKET-NUMBER] with all linked PRs
```

**What you get:**
- Standard release document
- Emphasis on PR details
- Complete PR descriptions included

**Example:**
```
Build release notes from MHFW-51928 with all linked PRs
```

---

### Template 4: Focus on Specific Aspects
```
Document changes for ticket [JIRA-TICKET-NUMBER] focusing on [ASPECT]
```

**Aspects you can specify:**
- `breaking changes`
- `bug fixes`
- `new features`
- `upgrade instructions`
- `security updates`

**Example:**
```
Document changes for ticket HSS-5678 focusing on breaking changes
```

---

## Advanced Prompts

### For Multiple PRs Analysis
```
Create release notes for [JIRA-TICKET-NUMBER] analyzing all associated pull requests in detail
```

**Example:**
```
Create release notes for HSS-5928 analyzing all associated pull requests in detail
```

---

### For Security-Focused Releases
```
Generate release document for [JIRA-TICKET-NUMBER] highlighting security updates and patches
```

**Example:**
```
Generate release document for SEC-789 highlighting security updates and patches
```

---

### For Feature Releases
```
Build comprehensive release notes for [JIRA-TICKET-NUMBER] emphasizing new features and capabilities
```

**Example:**
```
Build comprehensive release notes for FEAT-456 emphasizing new features and capabilities
```

---

### For Bugfix Releases
```
Create release notes for [JIRA-TICKET-NUMBER] focusing on bug fixes and resolved issues
```

**Example:**
```
Create release notes for BUG-123 focusing on bug fixes and resolved issues
```

---

## Iteration and Refinement Prompts

After the initial document is generated, use these prompts to refine:

### Add Missing Information
```
Add more details about [SPECIFIC ASPECT] to the release document
```

**Example:**
```
Add more details about database migration steps to the release document
```

---

### Expand Sections
```
Expand the [SECTION NAME] section with more technical details
```

**Example:**
```
Expand the upgrade instructions section with more technical details
```

---

### Simplify Output
```
Simplify the release notes to be more user-friendly for non-technical audience
```

---

### Add Breaking Changes
```
Add a breaking changes section highlighting API changes and migration steps
```

---

### Include Specific PRs
```
Add details from PR #[PR-NUMBER] to the release document
```

**Example:**
```
Add details from PR #456 to the release document
```

---

## Post-Generation Actions

Use these prompts after the release document is created:

### Open in Editor for Manual Editing
```
Open in Editor
```
*(Use the handoff button or type this)*

---

### Preview as HTML
```
Preview in Browser
```
*(Use the handoff button or type this)*

**Or:**
```
Render this release document as HTML preview
```

---

### Export to Confluence
```
Export to Confluence
```
*(Use the handoff button or type this)*

**Or:**
```
Convert this release document to Confluence format and create a page in the appropriate space
```

---

### Create GitHub Release
```
Create GitHub Release
```
*(Use the handoff button or type this)*

**Or:**
```
Use this content to create a GitHub release draft with proper formatting
```

---

## Prompt Parameters Guide

### Required Parameter

| Parameter | Format | Example | Notes |
|-----------|--------|---------|-------|
| JIRA Ticket Number | `PROJECT-123` | `HSS-5928` | Must be valid and accessible |

### Optional Parameters

| Parameter | Values | Usage | Effect |
|-----------|--------|-------|--------|
| Mode | `quick` or (default) | Append `quick` to prompt | Faster generation, minimal details |
| Focus Area | `breaking changes`, `bug fixes`, `features`, `security` | Include in prompt | Emphasizes specific aspects |
| Detail Level | `brief`, `comprehensive`, `detailed` | Include in prompt | Adjusts output depth |

---

## Common Use Cases

### Use Case 1: Regular Sprint Release
**Prompt:**
```
Create release notes for HSS-5928
```
**Best for:** Standard feature releases, typical deployments

---

### Use Case 2: Hotfix Release
**Prompt:**
```
Create release notes for HOTFIX-123 quick
```
**Best for:** Urgent bugfixes, minimal downtime releases

---

### Use Case 3: Major Version Release
**Prompt:**
```
Generate comprehensive release document for MAJOR-456 with all linked PRs and breaking changes
```
**Best for:** Major version bumps, significant architecture changes

---

### Use Case 4: Security Patch
**Prompt:**
```
Document changes for ticket SEC-789 focusing on security updates
```
**Best for:** Security patches, vulnerability fixes

---

### Use Case 5: Documentation Update
**Prompt:**
```
Create release notes for DOC-321 quick
```
**Best for:** Documentation-only releases, minor updates

---

## Tips for Better Results

### ✅ DO:
- Provide valid JIRA ticket numbers
- Ensure tickets have "Fix Version" field populated
- Link PRs to JIRA tickets before generating
- Use "quick" mode for simple releases
- Iterate with specific feedback for refinement

### ❌ DON'T:
- Use invalid or non-existent ticket numbers
- Expect implementation (this agent only documents)
- Request information from unlinked tickets
- Combine multiple tickets in one request
- Ask the agent to implement changes

---

## Example Workflow

### Complete Release Documentation Workflow

1. **Initial Generation:**
   ```
   Create release notes for HSS-5928
   ```

2. **Review Output** (agent presents draft document)

3. **Refine if needed:**
   ```
   Add more details about the database migration steps
   ```

4. **Expand specific section:**
   ```
   Expand the breaking changes section with API examples
   ```

5. **Finalize:**
   ```
   Open in Editor
   ```
   *(Manual refinement in editor)*

6. **Export:**
   ```
   Preview in Browser
   ```
   OR
   ```
   Export to Confluence
   ```

---

## Troubleshooting Prompts

### If ticket not found:
```
Verify JIRA ticket HSS-5928 is accessible
```

---

### If version missing:
```
Create release notes for HSS-5928 using version 2.5.0
```

---

### If PRs not showing:
```
Create release notes for HSS-5928 and manually add PR #456 and #457
```

---

### If output too long:
```
Create release notes for HSS-5928 quick
```

---

### If output too brief:
```
Expand the release document with more technical details
```

---

## Quick Reference Card

| Goal | Prompt |
|------|--------|
| **Standard release notes** | `Create release notes for [TICKET]` |
| **Fast release notes** | `Create release notes for [TICKET] quick` |
| **Detailed with PRs** | `Generate release document for [TICKET] with all linked PRs` |
| **Focus on features** | `Build release notes for [TICKET] emphasizing new features` |
| **Focus on fixes** | `Create release notes for [TICKET] focusing on bug fixes` |
| **Add details** | `Add more details about [ASPECT]` |
| **Simplify** | `Simplify the release notes for non-technical audience` |
| **Preview** | `Preview in Browser` |
| **Export** | `Export to Confluence` |
| **Edit manually** | `Open in Editor` |

---

## Integration with Other Tools

### Confluence Integration
After generating release notes:
```
Convert this release document to Confluence format and create a page in the Release Notes space
```

---

### GitHub Release Integration
After generating release notes:
```
Use this content to create a GitHub release draft for tag v2.5.0
```

---

### Email Template
After generating release notes:
```
Convert this release document to an email-friendly format for stakeholder notification
```

---

## Best Practices

1. **Always provide valid JIRA ticket number** - The agent requires this to function
2. **Use quick mode for simple releases** - Saves time for minor updates
3. **Let the agent research first** - Don't provide all details upfront, let it fetch
4. **Iterate for perfection** - Use follow-up prompts to refine output
5. **Verify Fix Version in JIRA** - Ensures correct version in output
6. **Link PRs to tickets** - Better PR documentation in release notes
7. **Use handoffs for further actions** - Preview, export, edit as needed

---

## Feedback and Iteration Examples

### Example 1: Add Missing Section
**Initial:** Release document generated  
**Feedback:** `Add a section for known issues`  
**Result:** Agent adds "Known Issues and Workarounds" section

---

### Example 2: Simplify Technical Details
**Initial:** Release document with deep technical details  
**Feedback:** `Simplify for non-technical stakeholders`  
**Result:** Agent rewrites with user-friendly language

---

### Example 3: Add Specific PR Details
**Initial:** Release document with basic PR list  
**Feedback:** `Add details from PR #456 about the authentication changes`  
**Result:** Agent fetches and includes PR #456 details

---

### Example 4: Expand Upgrade Steps
**Initial:** Minimal upgrade instructions  
**Feedback:** `Expand upgrade instructions with database migration commands`  
**Result:** Agent adds detailed step-by-step migration guide

---

## Version-Specific Prompts

### For Specific Version Number
```
Create release notes for [JIRA-TICKET] for version [VERSION]
```

**Example:**
```
Create release notes for HSS-5928 for version 2.5.0
```

---

### For Pre-release/Beta
```
Generate pre-release notes for [JIRA-TICKET] marking it as beta version [VERSION]
```

**Example:**
```
Generate pre-release notes for HSS-5928 marking it as beta version 2.5.0-beta.1
```

---

## Final Notes

- **Time Budget:** Standard mode takes 2-3 minutes, Quick mode takes ~60 seconds
- **Scope:** Single ticket only (doesn't include linked/related tickets)
- **Output:** Markdown format, ready for editing or export
- **Handoffs:** Use built-in handoffs for post-generation actions
- **Iteration:** Always possible - provide specific feedback for refinement

---

*Generated for AI Agent Innovators Challenge 2025*
*Last Updated: December 31, 2025*
