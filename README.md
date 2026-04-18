# AI-Powered PR Reviewer for Azure DevOps – Architecture Description

## 📌 Overview
This architecture represents an **AI-assisted Pull Request (PR) review system** designed for Azure DevOps.  
It combines **LLM-based semantic analysis (AI Review Engine)** with a **deterministic Rules Engine** to provide accurate, consistent, and organization-aware code reviews.

The system acts as a **first-level automated reviewer**, reducing manual effort while improving code quality and review efficiency.

---

## 🏗️ High-Level Flow

1. Developer creates/updates PR in Azure DevOps  
2. Webhook triggers Review API Service  
3. PR diffs and metadata are fetched  
4. Parallel processing:
   - AI Review Engine (LLM-based analysis)
   - Rules Engine (deterministic checks)
5. Findings are merged and prioritized  
6. Results are published to PR (comments + status)  
7. Data is stored for analytics and dashboards 

---

![Architecture Diagram](./ai_assisted_pr_reviewer_architecture.png)

## 🟢 Phase 1: PR Creation (Trigger Phase)

### Description
- Developer creates or updates a Pull Request in Azure DevOps.

### Key Actions
- Code changes are pushed
- PR is opened or updated
- Azure DevOps generates an event

### Output
- Webhook event triggered

---

## 🔵 Phase 2: Webhook & Orchestration (Review API Service)

### Description
- Azure DevOps sends a webhook to the Review API Service.

### Responsibilities
- Receive PR event
- Validate request
- Extract PR details (repo, PR ID, branches)
- Initiate review workflow

### Output
- Ready to fetch PR data

---

## 🟣 Phase 3: Fetch PR Diffs & Metadata

### Description
- System fetches only changed code (diffs) and metadata.

### Data Collected
- Changed files
- Line-level diffs
- PR title & description
- Commit details

### Why Important
- Reduces cost and improves relevance for AI analysis

### Output
- Structured input for analysis engines

---

## 🧠 Phase 4: AI Review Engine (LLM-Based Analysis)

### Description
- Uses LLM to perform semantic analysis of code.

### Responsibilities
- Detect bugs and risks
- Identify performance issues
- Highlight security concerns
- Suggest improvements

### Characteristics
- Non-deterministic
- Context-aware
- Insight-driven

### Output
- AI-based findings (structured format)

---

## ⚙️ Phase 5: Rules Engine (Deterministic Checks)

### Description
- Applies predefined coding standards and rules.

### Responsibilities
- Enforce coding guidelines
- Detect banned patterns
- Validate architecture constraints

### Types of Rules
- Pattern-based (e.g., console.log)
- Path-based (folder restrictions)
- Diff-based (test coverage checks)
- Architecture rules

### Characteristics
- Deterministic
- Fast and consistent
- No LLM required (initially)

### Output
- Rule-based findings

---

## 🔗 Phase 6: Combined Analysis (AI + Rules)

### Description
- Merge outputs from AI and Rules Engine.

### Responsibilities
- Combine findings
- Remove duplicates
- Improve confidence if both agree

### Benefit
- Balanced review (intelligence + consistency)

### Output
- Unified findings list

---

## ⚠️ Phase 7: Risk Assessment & Prioritization

### Description
- Rank and filter findings based on importance.

### Responsibilities
- Assign severity:
  - Critical
  - Major
  - Minor
  - Info
- Filter low-value noise
- Prioritize actionable issues

### Output
- Clean and prioritized findings

---

## 💬 Phase 8: PR Comments & Suggestions

### Description
- Post findings back to Azure DevOps PR.

### Types of Output
- Inline comments (for critical issues)
- Summary comment

### Goal
- Provide actionable feedback directly in PR

### Output
- PR review comments

---

## ✅ Phase 9: PR Status Update

### Description
- Update PR with overall review status.

### Possible Status
- Passed
- Warning
- Failed

### Benefit
- Quick visibility of PR quality
- Can integrate with approval policies

### Output
- PR status indicator

---

## 📦 Phase 10: Result Publisher

### Description
- Store review results for tracking and analytics.

### Stores
- Findings
- PR metadata
- Severity distribution
- Rule violations

### Output
- Persisted data

---

## 📊 Phase 11: Dashboard & Metrics

### Description
- Provide insights and reports to stakeholders.

### Metrics
- PR quality score
- Common issues
- Team trends
- Risk patterns

### Users
- Tech Leads
- Managers
- Architects

### Output
- Visual dashboards and reports

---

## 🔄 End-to-End Flow Summary

```text
PR Created → Webhook Trigger
        ↓
Review API Service
        ↓
Fetch PR Diff & Metadata
        ↓
AI Review Engine + Rules Engine (Parallel)
        ↓
Combined Analysis
        ↓
Risk Assessment & Prioritization
        ↓
PR Comments + PR Status
        ↓
Result Storage
        ↓
Dashboard & Analytics