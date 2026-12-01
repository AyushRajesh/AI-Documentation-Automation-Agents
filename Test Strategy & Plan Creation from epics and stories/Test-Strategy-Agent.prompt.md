# Test Strategy Agent - Prompt Guide

## Quick Start

Use these prompts to invoke the Test Strategy & Plan Creation Agent for generating test documentation:

---

## Basic Prompts

### Standard Mode (Comprehensive)
```
Create test strategy for epic [EPIC-TICKET-NUMBER]
```

**Example:**
```
Create test strategy for epic HSS-5678
```

---

### Quick Mode (Fast & Minimal)
```
Create test strategy for epic [EPIC-TICKET-NUMBER] quick
```

**Example:**
```
Create test strategy for epic HSS-5678 quick
```

---

### Detailed Mode (Enterprise-Level)
```
Create test strategy for epic [EPIC-TICKET-NUMBER] detailed
```

**Example:**
```
Create test strategy for epic MHFW-51878 detailed
```

---

## Detailed Prompt Templates

### Template 1: Standard Test Strategy
```
Generate test plan for epic [EPIC-TICKET-NUMBER]
```

**What you get:**
- Test objectives (1-3 clear objectives)
- Detailed scope (in/out)
- Comprehensive test approach (functional, integration, non-functional, regression, exploratory)
- Automation strategy with tools and frameworks
- Test environments configuration
- Coverage metrics and targets
- User stories with acceptance criteria (up to 20 stories)
- Risk assessment with mitigation strategies (3-6 risks)
- Test deliverables and artifacts
- Entry/exit criteria
- Test schedule with milestones
- Roles & responsibilities
- **Time:** 2-3 minutes

**Example:**
```
Generate test plan for epic PROJ-9012
```

---

### Template 2: Quick Test Strategy
```
Create test strategy for epic [EPIC-TICKET-NUMBER] quick
```

**What you get:**
- Test objectives (1-2 sentences)
- Basic scope (in/out)
- Key test areas (3-5 items)
- User stories list (up to 10 stories)
- Basic structure for quick assessment
- **Time:** ~60 seconds

**Example:**
```
Create test strategy for epic HSS-1234 quick
```

---

### Template 3: Detailed Test Strategy & Plan
```
Build comprehensive test strategy from epic [EPIC-TICKET-NUMBER] detailed
```

**What you get:**
- Executive summary
- Everything in Standard Mode PLUS:
- Comprehensive test approach (10+ test types)
- Detailed automation strategy with ROI calculation
- Test data strategy and management
- Defect management workflow
- Dependencies and integration mapping
- CI/CD integration plan with quality gates
- RACI matrix for all roles
- Communication plan
- Test tools & infrastructure setup
- Success criteria & Definition of Done
- Appendices and glossary
- **Time:** 3-4 minutes

**Example:**
```
Build comprehensive test strategy from epic COMP-9999 detailed
```

---

### Template 4: Focus on Specific Testing Types
```
Document test approach for epic [EPIC-TICKET-NUMBER] focusing on [TEST-TYPE]
```

**Test types you can specify:**
- `performance testing`
- `security testing`
- `accessibility testing`
- `automation strategy`
- `integration testing`
- `API testing`
- `compatibility testing`

**Example:**
```
Document test approach for epic API-456 focusing on performance testing
```

---

## Advanced Prompts

### For Performance-Critical Epics
```
Create test strategy for epic [EPIC-TICKET-NUMBER] with emphasis on load and performance testing
```

**Example:**
```
Create test strategy for epic PERF-789 with emphasis on load and performance testing
```

---

### For Security-Focused Epics
```
Generate test plan for epic [EPIC-TICKET-NUMBER] highlighting security testing and vulnerability assessment
```

**Example:**
```
Generate test plan for epic SEC-123 highlighting security testing and vulnerability assessment
```

---

### For Accessibility Compliance
```
Build test strategy for epic [EPIC-TICKET-NUMBER] ensuring WCAG 2.1 Level AA compliance
```

**Example:**
```
Build test strategy for epic ACCESS-456 ensuring WCAG 2.1 Level AA compliance
```

---

### For API/Integration Epics
```
Create test strategy for epic [EPIC-TICKET-NUMBER] focusing on API contract testing and integration scenarios
```

**Example:**
```
Create test strategy for epic API-789 focusing on API contract testing and integration scenarios
```

---

### For Mobile Applications
```
Generate test plan for epic [EPIC-TICKET-NUMBER] covering mobile platforms iOS and Android
```

**Example:**
```
Generate test plan for epic MOBILE-234 covering mobile platforms iOS and Android
```

---

### For Migration Projects
```
Create test strategy for epic [EPIC-TICKET-NUMBER] with data migration validation and rollback testing
```

**Example:**
```
Create test strategy for epic MIGRATE-567 with data migration validation and rollback testing
```

---

### For Automation Framework Setup
```
Build test strategy for epic [EPIC-TICKET-NUMBER] detailed with automation framework recommendations
```

**Example:**
```
Build test strategy for epic AUTO-890 detailed with automation framework recommendations
```

---

## Iteration and Refinement Prompts

After the initial test strategy is generated, use these prompts to refine:

### Expand Specific Sections
```
Expand the [SECTION NAME] section with more technical details
```

**Examples:**
```
Expand the automation strategy section with more technical details
Expand the performance testing approach with specific load scenarios
Expand the test data strategy with data volume requirements
```

---

### Add Missing Test Types
```
Add [TEST TYPE] testing approach to the test strategy
```

**Examples:**
```
Add chaos engineering testing approach to the test strategy
Add visual regression testing approach to the test strategy
Add contract testing with Pact to the test strategy
```

---

### Include Specific Tools
```
Update the test strategy to use [TOOL NAME] for [TEST TYPE]
```

**Examples:**
```
Update the test strategy to use Cypress for E2E testing
Update the test strategy to use JMeter for performance testing
Update the test strategy to use OWASP ZAP for security scanning
```

---

### Adjust Coverage Targets
```
Update coverage metrics to target [X]% unit test coverage and [Y]% integration coverage
```

**Example:**
```
Update coverage metrics to target 85% unit test coverage and 75% integration coverage
```

---

### Add Risk Items
```
Add risk assessment for [SPECIFIC RISK] with mitigation strategy
```

**Example:**
```
Add risk assessment for third-party API downtime with mitigation strategy
```

---

### Expand User Stories
```
Add more details about acceptance criteria for story [STORY-NUMBER]
```

**Example:**
```
Add more details about acceptance criteria for story HSS-5679
```

---

### Simplify for Stakeholders
```
Simplify the test strategy for non-technical stakeholders focusing on objectives and timeline
```

---

### Add CI/CD Integration
```
Add detailed CI/CD pipeline integration with quality gates and automated test execution
```

---

## Mode Transition Prompts

### Upgrade from Quick to Standard
```
Please expand this to standard mode with full test approach and automation strategy
```

---

### Upgrade from Standard to Detailed
```
Please expand this to detailed mode with comprehensive test data strategy and CI/CD integration
```

---

### Simplify from Detailed to Standard
```
Simplify this test strategy to standard mode, removing detailed appendices
```

---

## Post-Generation Actions

Use these prompts after the test strategy is created:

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
Render this test strategy as HTML preview
```

---

### Export to Confluence
```
Export to Confluence
```
*(Use the handoff button or type this)*

**Or:**
```
Convert this test strategy to Confluence format and create a page in the QA Documentation space
```

---

### Create Detailed Test Cases
```
Create Test Cases
```
*(Use the handoff button or type this)*

**Or:**
```
Generate detailed test cases from this test strategy for all user stories
```

---

### Generate Automation Framework
```
Generate Automation Framework
```
*(Use the handoff button or type this)*

**Or:**
```
Create an automation framework setup based on this test strategy
```

---

### Create Test Data Plan
```
Create Test Data Plan
```
*(Use the handoff button or type this)*

**Or:**
```
Generate a detailed test data management plan from this test strategy
```

---

## Prompt Parameters Guide

### Required Parameter

| Parameter | Format | Example | Notes |
|-----------|--------|---------|-------|
| JIRA Epic Number | `PROJECT-123` | `HSS-5928` | Must be a valid epic with child stories |

### Optional Parameters

| Parameter | Values | Usage | Effect |
|-----------|--------|-------|--------|
| Mode | `quick`, `standard`, `detailed` | Append to prompt | Controls depth and time |
| Test Focus | `performance`, `security`, `accessibility`, `automation` | Include in prompt | Emphasizes specific test types |
| Detail Level | `brief`, `comprehensive` | Include in prompt | Adjusts output depth |
| Compliance | `WCAG`, `HIPAA`, `SOC2`, `PCI` | Include in prompt | Adds compliance considerations |

---

## Common Use Cases

### Use Case 1: Sprint Planning Test Strategy
**Prompt:**
```
Create test strategy for epic HSS-5928
```
**Best for:** Regular sprint releases, feature development, balanced documentation

---

### Use Case 2: Quick Feasibility Assessment
**Prompt:**
```
Create test strategy for epic FEAT-123 quick
```
**Best for:** Initial epic analysis, stakeholder presentations, time-sensitive situations

---

### Use Case 3: Major Release with Compliance
**Prompt:**
```
Create test strategy for epic COMP-456 detailed
```
**Best for:** Enterprise releases, regulatory requirements, comprehensive audits

---

### Use Case 4: Performance-Critical Feature
**Prompt:**
```
Generate test plan for epic PERF-789 with emphasis on load and performance testing
```
**Best for:** High-traffic features, scalability requirements, SLA validation

---

### Use Case 5: Security Patch or Feature
**Prompt:**
```
Document test approach for epic SEC-321 focusing on security testing
```
**Best for:** Security updates, vulnerability fixes, authentication/authorization changes

---

### Use Case 6: API Development
**Prompt:**
```
Create test strategy for epic API-654 focusing on API contract testing and integration scenarios
```
**Best for:** Microservices, REST/GraphQL APIs, integration layers

---

### Use Case 7: Accessibility Enhancement
**Prompt:**
```
Build test strategy for epic ACCESS-987 ensuring WCAG 2.1 Level AA compliance
```
**Best for:** Accessibility improvements, compliance requirements, inclusive design

---

### Use Case 8: Mobile App Feature
**Prompt:**
```
Generate test plan for epic MOBILE-246 covering mobile platforms iOS and Android
```
**Best for:** Mobile development, cross-platform testing, device compatibility

---

### Use Case 9: Data Migration
**Prompt:**
```
Create test strategy for epic MIGRATE-135 with data migration validation and rollback testing
```
**Best for:** Database migrations, system upgrades, legacy system replacement

---

### Use Case 10: Automation Framework Setup
**Prompt:**
```
Build test strategy for epic AUTO-468 detailed with automation framework recommendations
```
**Best for:** Test automation initiatives, CI/CD setup, framework selection

---

## Tips for Better Results

### ✅ DO:
- Provide valid JIRA epic numbers with child stories
- Ensure epics have clear descriptions and acceptance criteria
- Link all relevant user stories to the epic
- Set Fix Version or Sprint on the epic
- Estimate story points for effort calculation
- Use appropriate mode for your needs (quick/standard/detailed)
- Add labels for testing types (performance, security, etc.)
- Iterate with specific feedback for refinement
- Use handoffs for post-generation actions

### ❌ DON'T:
- Use invalid or non-existent epic numbers
- Expect implementation (this agent only creates documentation)
- Request information from unlinked stories
- Combine multiple epics in one request
- Skip Quick mode for large epics (50+ stories)
- Ask the agent to implement tests or write code
- Use Detailed mode for simple epics (unnecessary overhead)

---

## Example Workflow

### Complete Test Strategy Creation Workflow

1. **Initial Generation (Quick Assessment):**
   ```
   Create test strategy for epic HSS-5928 quick
   ```

2. **Review Output** (agent presents draft test strategy)

3. **Decide on Detail Level:**
   - If sufficient: Proceed to step 7
   - If more detail needed: Continue to step 4

4. **Upgrade to Standard Mode:**
   ```
   Please expand this to standard mode with full test approach and automation strategy
   ```

5. **Review and Refine:**
   ```
   Add performance testing approach for 10,000 concurrent users
   ```

6. **Add Specific Details:**
   ```
   Update automation strategy to use our existing Cypress framework and Azure Pipelines
   ```

7. **Finalize:**
   ```
   Open in Editor
   ```
   *(Manual refinement in editor)*

8. **Generate Artifacts:**
   ```
   Create Test Cases
   ```
   OR
   ```
   Generate Automation Framework
   ```

9. **Export and Share:**
   ```
   Export to Confluence
   ```
   OR
   ```
   Preview in Browser
   ```

---

## Troubleshooting Prompts

### If epic not found:
```
Verify JIRA epic HSS-5928 is accessible and has child stories
```

---

### If no child stories found:
```
Create test strategy for epic HSS-5928 using only epic description and manual test areas
```

---

### If version/sprint missing:
```
Create test strategy for epic HSS-5928 for sprint "2024.Q1"
```

---

### If acceptance criteria missing:
```
Create test strategy for epic HSS-5928 and note which stories need acceptance criteria
```

---

### If output too long:
```
Create test strategy for epic HSS-5928 quick
```

---

### If output too brief:
```
Expand the test strategy with detailed automation approach and risk assessment
```

---

### If specific test type missing:
```
Add security testing section with OWASP Top 10 validation
```

---

### If automation section too generic:
```
Update automation strategy to include specific tools from our tech stack
```

---

## Quick Reference Card

| Goal | Prompt |
|------|--------|
| **Standard test strategy** | `Create test strategy for epic [EPIC]` |
| **Fast test strategy** | `Create test strategy for epic [EPIC] quick` |
| **Comprehensive plan** | `Create test strategy for epic [EPIC] detailed` |
| **Performance focus** | `Generate test plan for [EPIC] with emphasis on load and performance testing` |
| **Security focus** | `Document test approach for [EPIC] focusing on security testing` |
| **API testing** | `Create test strategy for [EPIC] focusing on API contract testing` |
| **Accessibility** | `Build test strategy for [EPIC] ensuring WCAG 2.1 Level AA compliance` |
| **Mobile testing** | `Generate test plan for [EPIC] covering mobile platforms iOS and Android` |
| **Add details** | `Expand the [SECTION] section with more technical details` |
| **Add test type** | `Add [TEST TYPE] testing approach to the test strategy` |
| **Upgrade mode** | `Please expand this to [MODE] mode with [SPECIFIC FEATURES]` |
| **Simplify** | `Simplify the test strategy for non-technical stakeholders` |
| **Preview** | `Preview in Browser` |
| **Export** | `Export to Confluence` |
| **Edit manually** | `Open in Editor` |
| **Create test cases** | `Create Test Cases` |
| **Setup automation** | `Generate Automation Framework` |
| **Data strategy** | `Create Test Data Plan` |

---

## Integration with Other Tools

### Confluence Integration
After generating test strategy:
```
Convert this test strategy to Confluence format and create a page in the QA Documentation space
```

---

### JIRA Integration
Link test strategy back to epic:
```
Create a JIRA comment on epic HSS-5928 with link to this test strategy document
```

---

### Test Case Management Tools
Generate test cases for import:
```
Generate detailed test cases in CSV format for import into TestRail
```

---

### CI/CD Pipeline
Create pipeline configuration:
```
Generate Azure Pipelines YAML configuration based on this test strategy's CI/CD integration section
```

---

### Test Automation Framework
Bootstrap automation framework:
```
Create Cypress test automation framework setup based on this test strategy
```

---

### Email Template
Share with stakeholders:
```
Convert this test strategy to an email-friendly format for sprint planning stakeholder notification
```

---

## Best Practices

### 1. JIRA Hygiene Before Running Agent
**Ensure your epic has:**
- ✓ Clear epic summary and description
- ✓ All child user stories properly linked
- ✓ Acceptance criteria documented in each story
- ✓ Fix Version or Sprint set on epic
- ✓ Story points estimated for effort calculation
- ✓ Labels applied (performance, security, accessibility, etc.)
- ✓ Priority and status set correctly
- ✓ Dependencies and integration points noted

### 2. Choose the Right Mode

| Epic Size | Stories | Complexity | Recommended Mode | Time |
|-----------|---------|------------|------------------|------|
| Small | <10 | Simple | Quick | 60s |
| Medium | 10-20 | Moderate | Standard | 2-3min |
| Large | 20-50 | Complex | Standard | 2-3min |
| Critical | Any | High | Detailed | 3-4min |
| Exploration | Any | Unknown | Quick → Standard | Iterative |

### 3. Progressive Elaboration
Start small and expand as needed:
1. **Quick Mode** → Fast assessment
2. **Review** → Is it sufficient?
3. **Upgrade** → Standard or Detailed if needed
4. **Refine** → Add specific sections
5. **Finalize** → Edit and export

### 4. Iterative Refinement Strategy
```
First Pass:   Quick mode → Review structure
Second Pass:  Upgrade to Standard → Add test approach
Third Pass:   Add specifics → Tools, timelines, risks
Final Pass:   Edit manually → Team-specific details
```

### 5. Integration Points in Development Lifecycle

**Backlog Refinement:**
- Run Quick mode to assess testability
- Identify missing acceptance criteria
- Validate epic completeness

**Sprint Planning:**
- Generate Standard mode test strategy
- Estimate test effort from story points
- Identify test environment needs
- Plan automation scope

**Sprint Execution:**
- Use as blueprint for test case creation
- Reference for daily stand-ups
- Track progress against milestones

**Sprint Review:**
- Report against exit criteria
- Share metrics and coverage
- Identify improvements for next sprint

### 6. Customization After Generation

**Fill in team-specific details:**
- Team member names and roles
- Specific tool versions and configurations
- Environment URLs and credentials
- Company-specific processes and templates
- Internal links and resources

**Adjust to organizational standards:**
- Compliance requirements
- Naming conventions
- Documentation templates
- Approval workflows

**Update timelines:**
- Align with sprint schedule
- Adjust for team capacity
- Account for dependencies

### 7. Collaboration and Review

**Share with stakeholders:**
1. QA Team → Review test approach and effort
2. Developers → Validate automation strategy
3. Product Owner → Confirm scope and acceptance criteria
4. DevOps → Verify environment and CI/CD plans
5. Security Team → Review security testing approach

**Feedback loop:**
```
Share → Collect Feedback → Refine with Agent → Re-share → Approve
```

**Example refinement from feedback:**
```
Based on team feedback, update the test strategy:
- Change test environment from AWS to Azure
- Add API contract testing with Pact
- Extend performance testing to 15,000 concurrent users
- Update automation framework from Selenium to Playwright
```

---

## Mode-Specific Prompt Examples

### Quick Mode Examples

**Feature Development:**
```
Create test strategy for epic FEAT-123 quick
```

**Bug Fix Epic:**
```
Generate test plan for epic BUG-456 quick
```

**Technical Debt:**
```
Build test strategy from epic TECH-789 quick
```

---

### Standard Mode Examples

**New Feature with Integration:**
```
Create test strategy for epic HSS-5928
```

**UI Enhancement:**
```
Generate test plan for epic UI-234
```

**Backend API Development:**
```
Document test approach for epic API-567
```

---

### Detailed Mode Examples

**Major Release:**
```
Create test strategy for epic RELEASE-1.0 detailed
```

**Compliance Project:**
```
Build comprehensive test strategy from epic HIPAA-890 detailed
```

**Platform Migration:**
```
Generate test plan for epic MIGRATE-246 detailed
```

---

## Test Type-Specific Prompts

### Performance Testing
```
Create test strategy for epic PERF-XXX with focus on:
- Load testing for X concurrent users
- Stress testing to breaking point
- Endurance testing for Y hours
- Performance benchmarks: <Zms response time
```

---

### Security Testing
```
Generate test plan for epic SEC-XXX including:
- OWASP Top 10 validation
- Authentication and authorization testing
- Data encryption verification
- Vulnerability scanning with Snyk and OWASP ZAP
```

---

### Accessibility Testing
```
Build test strategy for epic ACCESS-XXX ensuring:
- WCAG 2.1 Level AA compliance
- Screen reader compatibility (JAWS, NVDA)
- Keyboard navigation
- Color contrast validation
```

---

### API Testing
```
Document test approach for epic API-XXX covering:
- API contract testing with Pact
- All CRUD operations validation
- Error handling and edge cases
- Performance testing for X req/sec throughput
```

---

### Mobile Testing
```
Create test strategy for epic MOBILE-XXX for:
- iOS (versions X, Y, Z)
- Android (versions A, B, C)
- Device compatibility (list specific devices)
- Network conditions (3G, 4G, WiFi, offline)
```

---

### Integration Testing
```
Generate test plan for epic INT-XXX focusing on:
- Service-to-service integration
- Third-party API integration
- Database integration
- Message queue integration
```

---

## Advanced Customization Prompts

### Specify Test Tools
```
Create test strategy for epic HSS-XXX using:
- Cypress for E2E testing
- Jest for unit testing
- k6 for performance testing
- Postman for API testing
- axe-core for accessibility
```

---

### Define Coverage Targets
```
Generate test plan for epic PROJ-XXX with coverage targets:
- Unit: 85%
- Integration: 75%
- E2E: 65%
- Code coverage: 80%
```

---

### Include Specific Risks
```
Build test strategy for epic RISK-XXX considering:
- Third-party API rate limiting
- Database migration rollback scenarios
- Multi-region deployment complexity
- Legacy system integration challenges
```

---

### CI/CD Quality Gates
```
Create test strategy for epic CICD-XXX with quality gates:
- All unit tests must pass
- Code coverage > 80%
- No critical/high vulnerabilities
- Performance benchmarks met
- Zero accessibility violations
```

---

## Feedback and Iteration Examples

### Example 1: Add Missing Test Type
**Initial:** Standard test strategy generated  
**Feedback:** `Add chaos engineering testing approach`  
**Result:** Agent adds chaos engineering section with tools and scenarios

---

### Example 2: Expand Automation Details
**Initial:** Basic automation strategy  
**Feedback:** `Expand automation strategy with ROI calculation and framework setup details`  
**Result:** Agent adds ROI analysis, framework comparison, and setup instructions

---

### Example 3: Adjust for Team Practices
**Initial:** Generic test approach  
**Feedback:** `Update test strategy to match our team's practices: We use Azure DevOps for test management, Playwright for E2E, and run tests in Azure Pipelines`  
**Result:** Agent customizes tools and processes to match team setup

---

### Example 4: Add Performance Benchmarks
**Initial:** Basic performance testing mention  
**Feedback:** `Add detailed performance testing with specific benchmarks: <200ms response time, >5000 req/sec throughput, 99th percentile <500ms`  
**Result:** Agent adds detailed performance section with specific metrics

---

### Example 5: Include Regulatory Requirements
**Initial:** Standard test strategy  
**Feedback:** `Add HIPAA compliance testing requirements including PHI protection, audit logging, and access controls`  
**Result:** Agent adds compliance section with regulatory considerations

---

## Environment-Specific Prompts

### Cloud Platform Specific
```
Create test strategy for epic CLOUD-XXX for:
- AWS deployment (ECS, RDS, S3)
- Azure DevOps pipelines
- Cloud-native testing approach
```

---

### Microservices Architecture
```
Generate test plan for epic MICRO-XXX covering:
- Service contract testing
- Inter-service communication
- Service mesh validation
- Distributed tracing verification
```

---

### Containerized Applications
```
Build test strategy for epic DOCKER-XXX including:
- Container image testing
- Kubernetes deployment validation
- Helm chart testing
- Multi-container integration
```

---

## Final Notes

### Time Budgets by Mode
- **Quick Mode:** ~60 seconds
- **Standard Mode:** 2-3 minutes (default)
- **Detailed Mode:** 3-4 minutes

### Scope Guidelines
- **Single epic only** (doesn't include linked/parent epics)
- **Child stories:** Up to 10 (quick), 20 (standard), all (detailed)
- **Output format:** Markdown, ready for editing or export

### Handoff Options
Use built-in handoffs for:
- **Open in Editor** → Manual editing
- **Preview in Browser** → HTML preview
- **Export to Confluence** → Publish to Confluence
- **Create Test Cases** → Generate detailed test cases
- **Generate Automation Framework** → Setup automation
- **Create Test Data Plan** → Data management strategy

### Quality Assurance
Always verify:
- ✓ JIRA epic link is clickable
- ✓ Sprint/version from epic is present
- ✓ All child stories are listed
- ✓ Test objectives are clear and measurable
- ✓ Acceptance criteria are extracted correctly
- ✓ Risks have mitigation strategies
- ✓ Timeline is realistic

### Iteration Support
Always possible - provide specific feedback:
```
Add [missing section]
Expand [specific section]
Update [tool/process] to use [team standard]
Change [metric] to [new value]
```

---

*Generated for AI Agent Innovators Challenge 2025*  
*Last Updated: December 31, 2025*
