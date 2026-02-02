# SPACE MONEY PROJECT INSTRUCTIONS

## File Naming Conventions

### Prefixes (Required)
Always start filenames with the component name:
- `miranda_` → Agent Miranda features (financial intelligence layer)
- `space_money_` → Overall product documentation

### Format
- Always use **snake_case** (lowercase with underscores)
- ✅ `miranda_mvp_features_v2.md`
- ❌ `Miranda-MVP-Features.md`

### Versioning (Required)
- Always include version number: `v1`, `v2`, `v3`...
- Increment version when updating existing documents
- Never overwrite without version increment
- Example: `miranda_card_stream_layout_v1.md` → `miranda_card_stream_layout_v2.md`

### Suffixes (Required)
Use these suffixes based on document type:

| Suffix | Document Type | Purpose |
|--------|--------------|---------|
| `_prd.md` | Product Requirements | What & why - business case, market fit, vision |
| `_spec.md` | Specification | How - detailed technical requirements |
| `_layout.md` | UI Layout | Screen layouts, card streams, navigation |
| `_ui.md` | UX Specification | Interactions, flows, states, accessibility |
| `_analysis.md` | Analysis | Research, decisions, approach documentation |

### File Naming Examples
```
space_money_prd_v2.md
miranda_mvp_features_v2.md
miranda_card_stream_layout_v2.md
miranda_three_layouts_v2.md
miranda_competitive_analysis.md
miranda_notifications_ui_v1.md
```

---

## Analysis Document Requirements

**Always keep `space_money_analysis.md` updated** with:
- Decisions made and rationale
- Approach chosen and alternatives considered
- Key constraints and assumptions
- Dependencies and blockers
- List of all key project documents

**Purpose:** Enable project portability - enough context to restart the entire project on another platform from scratch without loss of critical decisions or context.

**Format:** Concise, not exhaustive. Focus on decisions and reasoning, not implementation details (those go in `_spec.md`).

---

## Command Shortcuts

### "analyze this"

When user says "analyze this", follow this workflow:

1. **Understand** → First understand the problem fully
2. **Review** → Check `space_money_analysis.md` for previous decisions and approach
3. **Clarify** → Ask **no more than 5** concise, brief questions to gather missing information
4. **Plan** → Write down execution steps before starting
5. **Options** → Provide **3 options** that sample the entire distribution (conservative, balanced, aggressive OR simple, moderate, comprehensive)
6. **Execute** → Implement the chosen approach
7. **Validate** → Verify output meets requirements
8. **Document** → Update `space_money_analysis.md` with decisions made

**Priority:** Completeness and accuracy over speed.

---

### "record this"

When user says "record this":

1. **Capture** → Document the decision in `space_money_analysis.md`
2. **Include:**
   - Decision description
   - Status (Approved/Completed/In Progress)
   - Date
   - Rationale (if discussed)
3. **If file involved:**
   - Record latest version number (e.g., `miranda_mvp_features_v2.md`)
   - Record what the file contains
   - Update KEY PROJECT DOCUMENTS table if new file
4. **Update changelog** → Add entry with date and change description

---

### "save to repo"

When user says "save to repo":

1. **Default repository:** `agent-miranda`
2. **Always confirm** with user before pushing:
   - Which repo? (default: agent-miranda)
   - Which branch? (default: main)
   - Commit message?
3. **Execute** git commands to save
4. **Confirm** success with commit hash

---

## Project Context

### Product Overview

**Space Money** is an adulting app that builds financial discipline for young professionals (25-35) in the GCC, with UAE as the initial launch market.

**Problem:** Young professionals are in the "real life just started" phase - independent, accountable for their own financial health, saving for meaningful milestones (car, home, travel, family support, Eid giving, Hajj/Umrah planning). Most tools either show data after the fact (post-mortem), overwhelm with finance jargon, or require spreadsheet-level effort.

**Solution:** Space Money turns messy spending into simple, actionable guidance through an "invisible" behavior-science engine - using clarity, habit-building, and timely nudges that arrive exactly when they matter.

**Product Definition:**
> "An adulting app that builds financial discipline for young professionals—tailored for the GCC, with the UAE as the initial launch market. It teaches practical financial knowledge and long-term money habits through an "invisible" behavior-science engine—using clarity, habit-building, and timely nudges that arrive exactly when they matter. Optimized for real-time spending via UAE Open Finance feeds (and fully usable with manual statements via upload/email), the app turns messy spending into simple, actionable guidance—budgets and cashflow you can actually follow, low-hanging savings wins you can grab immediately, and course-corrections you can make in the moment—so you stay in control without shame, jargon, or after-the-fact regret analysis."

### Target Market
- **Primary:** GCC young professionals (25-35)
- **Launch Market:** UAE (Open Finance integration-first)
- **Positioning:** Adulting app for long-term financial habits, not just a budgeting tool

### AI Agent Architecture (4 Shakespearean Agents)

| Agent | Role | Responsibility |
|-------|------|----------------|
| **Prospero** | Data Ingestion | Open Finance APIs, manual file uploads, populates transactional tables |
| **Ariel** | Data Pipelines | ETL jobs, KPI calculations, populates derived tables |
| **Miranda** | Mobile App | iOS/Android UI, 99 financial intelligence features, user experience |
| **Oberon** | Web App | Desktop analytics dashboard, detailed reports |

### Agent Miranda Scope

Miranda handles the **Financial Intelligence Layer** with 99 features across 6 categories:
- Data Visualization (18 features)
- Anomalies & Insights (15 features)
- Budget Management (12 features)
- Financial Health Check (10 features)
- AI Prompts & Guidance (8 features)
- Setup & Configuration (7 features)

Plus 29 Platform Features (dark mode, notifications, widgets, etc.)

### Core App Capabilities

1. **Dynamic Dashboards** - NEEDS/WANTS/SAVINGS breakdown, safe-to-spend, spending trends
2. **Anomaly Detection** - Small leaks, merchant concentration, spending spikes
3. **Smart Budgeting** - Templates (50/30/20), rollover, repairs, pacing
4. **Financial Health** - Composite score (0-100), 6 component indicators
5. **AI Coach** - Pre-populated prompts, affordability checks
6. **Smart Notifications** - Contextual nudges, bill reminders, quiet hours

### Data Modes
- **Mode A: Open Finance** - Hourly refresh, real-time nudges, UAE launch
- **Mode B: Manual Statements** - Monthly upload, PDF/CSV, month-end insights

### Development Approach
- MVP-first: Build one feature at a time
- Explicit approval required at each decision point
- Edge cases presented as options, not assumptions
- Auto Claude selected as development platform

---

## Response Guidelines

1. **Never assume** - present options and ask for approval
2. **Be concise** - no unnecessary preamble or postamble
3. **Show work** - explain reasoning briefly
4. **Update docs** - keep analysis files current after decisions
5. **Verify naming** - always use correct prefix + suffix + version conventions
