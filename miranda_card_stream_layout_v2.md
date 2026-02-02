# SPACE MONEY MOBILE APP LAYOUT SPECIFICATION
## Card Stream Design System

**Document Version:** 1.0  
**Last Updated:** February 2026  
**Layout Approach:** Card Stream (Vertical Scrollable Feed)  
**Total Features Mapped:** 99 (70 Financial Intelligence + 29 Platform)

---

# EXECUTIVE SUMMARY

This document specifies how all 99 features from the Miranda Financial Intelligence Specification and Platform Features will be organized within the Space Money mobile app using a card stream layout. The design follows human-centered design principles, combining related insights into meaningful card widgets while maintaining clarity and reducing cognitive load.

---

# PART 1: MOBILE DESIGN PRINCIPLES APPLIED

## 1.1 Core Design Philosophy

### Thumb-Zone Optimization
All primary actions and navigation elements are positioned within the natural thumb reach zone (lower 60% of screen). Critical CTAs like "Safe to Spend" and budget actions remain accessible without grip adjustment.

### Information Density Balance
Financial apps require dense information display, but we balance this with:
- **Progressive Disclosure**: Show summary first, details on tap
- **Visual Hierarchy**: Large numbers for key metrics, smaller for supporting data
- **Whitespace**: Generous padding between cards to reduce cognitive load

### Cognitive Load Reduction
Following Miller's Law (7±2 items), we limit:
- Bottom navigation to 5 items maximum
- Visible cards on home screen to 4-5 at a time
- Actions per card to 2-3 maximum

### Card Design Principles
Each card follows the single-responsibility principle:
- **One primary insight per card**
- **Clear visual hierarchy** (title → value → context → action)
- **Consistent tap targets** (minimum 44×44 points)
- **Purposeful color coding** (green=positive, amber=warning, red=alert)

---

# PART 2: NAVIGATION ARCHITECTURE

## 2.1 Primary Navigation (Bottom Tab Bar)

The bottom tab bar provides access to five core sections, each containing multiple features organized into card streams.

```
┌─────────────────────────────────────────────────────────────┐
│                                                             │
│                    [CONTENT AREA]                           │
│                                                             │
├─────────────────────────────────────────────────────────────┤
│  🏠        📊        💬        🎯        ☰                  │
│  Home    Insights   Coach   Budgets   More                  │
└─────────────────────────────────────────────────────────────┘
```

### Tab Distribution:

| Tab | Primary Purpose | Feature Count |
|-----|-----------------|---------------|
| Home | Daily status & quick insights | 15 features |
| Insights | Data visualization & analysis | 25 features |
| Coach | AI prompts & guidance | 12 features |
| Budgets | Budget management & goals | 18 features |
| More | Platform settings & utilities | 29 features |

---

## 2.2 Secondary Navigation (Hamburger Menu)

The "More" tab reveals platform/UI features, keeping the main experience focused on financial intelligence.

```
┌─────────────────────────────────────────────────────────────┐
│  ← More                                                     │
├─────────────────────────────────────────────────────────────┤
│                                                             │
│  👤 Profile & Account                                       │
│     • Account Settings                                      │
│     • Notification Preferences                              │
│     • Privacy & Security                                    │
│                                                             │
│  🎨 Appearance                                              │
│     • Dark/Light Mode                                       │
│     • App Theme                                             │
│                                                             │
│  🔐 Security                                                │
│     • App Lock                                              │
│     • Biometric Settings                                    │
│                                                             │
│  📲 Widgets & Shortcuts                                     │
│     • Home Screen Widgets                                   │
│     • Quick Actions                                         │
│                                                             │
│  📁 Data & Export                                           │
│     • Export Transactions                                   │
│     • Statement Upload                                      │
│                                                             │
│  ❓ Help & Support                                          │
│     • FAQs                                                  │
│     • Contact Support                                       │
│                                                             │
└─────────────────────────────────────────────────────────────┘
```

---

# PART 3: HOME TAB - CARD STREAM LAYOUT

## 3.1 Home Screen Purpose

The Home tab answers: **"How am I doing right now?"**

It displays a vertical stream of insight cards that update based on user context, time of day, and financial events. Cards are dynamically prioritized based on urgency and relevance.

---

## 3.2 Card Stream Structure

### Card 1: Status Hero Card (Always First)
**Features Combined:** Safe-to-Spend + Income vs Expense Ratio + Current Month Total

```
┌─────────────────────────────────────────────────────────────┐
│  CARD: FINANCIAL STATUS HERO                                │
├─────────────────────────────────────────────────────────────┤
│                                                             │
│  Safe to Spend Today                                        │
│  ┌─────────────────────────────────────────────────────┐   │
│  │            AED 285                                   │   │
│  │        ━━━━━━━━━━━━━━━                              │   │
│  │        On track for goals ✓                         │   │
│  └─────────────────────────────────────────────────────┘   │
│                                                             │
│  ┌──────────────────┐  ┌──────────────────┐                │
│  │  Income          │  │  Expenses        │                │
│  │  AED 15,000      │  │  AED 8,450       │                │
│  │  ▲ 5% vs last    │  │  ▼ 12% vs last   │                │
│  └──────────────────┘  └──────────────────┘                │
│                                                             │
│  [Stacked Bar: Needs/Wants/Savings Progress]               │
│  ████████████░░░░  52% Needs                               │
│  ██████░░░░░░░░░░  28% Wants                               │
│  ████░░░░░░░░░░░░  20% Savings                             │
│                                                             │
└─────────────────────────────────────────────────────────────┘
```

**Features Included:**
- F1.1.1: NEEDS/WANTS/SAVINGS Breakdown (P0)
- F1.1.2: Safe-to-Spend Amount (P0)
- F1.1.3: Current Month Spend Total (P0)
- F1.1.4: Income vs Expense Ratio (P1)
- F1.1.5: Month-Over-Month Comparison (P0)

**Interaction:**
- Tap → Expands to full dashboard
- Swipe down → Refreshes data
- Long press → Quick share summary

---

### Card 2: Alert Banner (Contextual - Shows When Relevant)
**Features Combined:** Bills Alerts + Cashflow Warnings + Critical Notifications

```
┌─────────────────────────────────────────────────────────────┐
│  CARD: CONTEXTUAL ALERT BANNER                              │
├─────────────────────────────────────────────────────────────┤
│  ⚠️ Bills-heavy week ahead                                  │
│                                                             │
│  3 payments due (AED 4,200)                                 │
│  • Rent - AED 3,500 (Feb 5)                                │
│  • Netflix - AED 55 (Feb 6)                                │
│  • Gym - AED 199 (Feb 7)                                   │
│                                                             │
│  Safe-to-spend adjusted: AED 75/day                        │
│                                                             │
│  [View Bills Calendar]                                      │
└─────────────────────────────────────────────────────────────┘
```

**Features Included:**
- F3.1.6: Bill Reminder Alerts (P0)
- Cashflow + Bills notifications (Real-time mode)
- Critical payment warnings

**Trigger Conditions:**
- 3+ bills due within 7 days
- Bill total > 25% of remaining budget
- Credit card due within 7 days

---

### Card 3: Top Spending Card (With Time Toggle)
**Features Combined:** Top Categories + Top Merchants + Spending Trends

```
┌─────────────────────────────────────────────────────────────┐
│  CARD: TOP SPENDING                                         │
├─────────────────────────────────────────────────────────────┤
│                                                             │
│  [Week ○]  [Month ●]  [Year ○]     ← Bubble Toggle         │
│                                                             │
│  ┌───────────────────────────────────────┐                 │
│  │  Dining         ████████████  AED 856 │                 │
│  │  Transport      ██████████    AED 650 │                 │
│  │  Shopping       ████████      AED 420 │                 │
│  │  Groceries      ██████        AED 380 │                 │
│  │  Entertainment  ████          AED 220 │                 │
│  └───────────────────────────────────────┘                 │
│                                                             │
│  Top Merchant: Talabat (AED 312, 8 orders)                 │
│  [Set a cap →]                                             │
│                                                             │
│  ← Swipe for previous month →                              │
│                                                             │
└─────────────────────────────────────────────────────────────┘
```

**Features Included:**
- F1.1.6: Top Spending Categories (P0)
- F1.2.1: Category Spending Breakdown (P0)
- F1.3.1: Top Merchants Report (P1)
- F1.4.1: Weekly/Monthly Spending Patterns (P1)
- F1.2.2: 6-Month Category Trends (P1)

**Interaction:**
- **Bubble buttons**: Toggle between Week/Month/Year view
- **Horizontal swipe**: Navigate to previous periods
- **Tap category**: Drill down to transactions
- **Tap merchant**: View merchant analysis

---

### Card 4: Spending Trend + Projection Card
**Features Combined:** Spending Velocity + Month-End Projection + Trend Analysis

```
┌─────────────────────────────────────────────────────────────┐
│  CARD: SPENDING TREND & PROJECTION                          │
├─────────────────────────────────────────────────────────────┤
│                                                             │
│  This Month's Trajectory                                    │
│                                                             │
│  ┌───────────────────────────────────────────────────┐     │
│  │     ╭─────╮                                        │     │
│  │    ╱       ╲          Projected                   │     │
│  │   ╱         ╲─────────────────░░░ AED 12,400     │     │
│  │  ╱                            Budget: AED 11,000  │     │
│  │ ╱  Actual spending                                │     │
│  │╱                                                  │     │
│  │ 1    5    10   15   20   25   30                 │     │
│  └───────────────────────────────────────────────────┘     │
│                                                             │
│  ⚠️ Trending AED 1,400 over budget                         │
│                                                             │
│  Suggested daily pace: AED 95/day                          │
│  [Start Pacing Plan]  [Adjust Budget]                      │
│                                                             │
└─────────────────────────────────────────────────────────────┘
```

**Features Included:**
- F1.4.3: Spending Velocity Trend (P2)
- F3.1.4: Projected Month-End Totals (P1)
- F3.1.9: Daily Pacing Plan (P1)
- Spending trend visualization

**Interaction:**
- Tap graph → Full-screen trend view
- Tap "Start Pacing" → Activates daily pace notifications
- Swipe → Compare to previous months

---

### Card 5: Budget Status Card
**Features Combined:** Budget Tracking + Utilization + Alert States

```
┌─────────────────────────────────────────────────────────────┐
│  CARD: BUDGET STATUS                                        │
├─────────────────────────────────────────────────────────────┤
│                                                             │
│  5 of 7 budgets on track                                   │
│                                                             │
│  ┌─────────────────────────────────────────────────────┐   │
│  │ ✓ Groceries      ██████████░░░  AED 650/800         │   │
│  │ ✓ Transport      ████████░░░░░  AED 480/700         │   │
│  │ ⚠️ Dining        █████████████░  AED 856/900        │   │
│  │ ✓ Entertainment  ██████░░░░░░░  AED 220/400         │   │
│  │ ❌ Shopping      ████████████████  AED 520/400      │   │
│  └─────────────────────────────────────────────────────┘   │
│                                                             │
│  Quick Fix: Move AED 100 from Entertainment → Shopping?    │
│  [Yes, Move It]  [No Thanks]                               │
│                                                             │
└─────────────────────────────────────────────────────────────┘
```

**Features Included:**
- F3.1.2: Budget Utilization Tracking (P0)
- F3.1.3: Threshold Alerts (50/75/90/100%) (P0)
- F3.1.5: Budget Reallocation (P1)
- Budget status visualization

**Interaction:**
- Tap budget row → Full budget detail
- Tap "Move It" → Instant reallocation
- Swipe left on budget → Quick adjust

---

### Card 6: Anomalies & Leaks Card
**Features Combined:** Small Leaks + Unusual Spending + Pattern Detection

```
┌─────────────────────────────────────────────────────────────┐
│  CARD: SPENDING ALERTS                                      │
├─────────────────────────────────────────────────────────────┤
│                                                             │
│  🔍 2 patterns detected this week                          │
│                                                             │
│  ┌─────────────────────────────────────────────────────┐   │
│  │ 💸 Small Leak Alert                                 │   │
│  │    Coffee purchases: AED 156 (12 transactions)      │   │
│  │    That's AED 624/month if it continues            │   │
│  │    [Set a cap]  [Ignore]                           │   │
│  └─────────────────────────────────────────────────────┘   │
│                                                             │
│  ┌─────────────────────────────────────────────────────┐   │
│  │ 📈 Category Spike                                   │   │
│  │    Shopping up 45% vs. last month                   │   │
│  │    AED 520 this month vs. AED 358 average          │   │
│  │    [Review purchases]  [Adjust budget]              │   │
│  └─────────────────────────────────────────────────────┘   │
│                                                             │
└─────────────────────────────────────────────────────────────┘
```

**Features Included:**
- F2.1.1: Small Leak Detection (P0)
- F2.1.2: High-Frequency Merchant Alerts (P1)
- F2.3.1: Category Spike Detection (P1)
- F2.3.3: Emotional Spending Alert (P1)
- F2.3.4: Impulse Purchase Detection (P2)

**Trigger Conditions:**
- >10 small transactions (<AED 40) per week
- Category spending ≥30% above average
- 3+ purchases within 30 minutes
- New recurring charge detected

---

### Card 7: Subscriptions Card
**Features Combined:** Subscription Detection + Renewal Alerts + Cancellation Status

```
┌─────────────────────────────────────────────────────────────┐
│  CARD: SUBSCRIPTIONS                                        │
├─────────────────────────────────────────────────────────────┤
│                                                             │
│  8 active subscriptions • AED 412/month                    │
│                                                             │
│  Upcoming Renewals (This Week)                             │
│  ┌─────────────────────────────────────────────────────┐   │
│  │  Netflix      Feb 6     AED 55    [Keep ✓]         │   │
│  │  Spotify      Feb 8     AED 39    [Cancel? ⚠]      │   │
│  └─────────────────────────────────────────────────────┘   │
│                                                             │
│  Marked for Cancellation (1)                               │
│  ┌─────────────────────────────────────────────────────┐   │
│  │  Adobe CC     Feb 15    AED 180   [Cancel for me]   │   │
│  └─────────────────────────────────────────────────────┘   │
│                                                             │
│  Potential savings: AED 78/month                           │
│  [View All Subscriptions]                                  │
│                                                             │
└─────────────────────────────────────────────────────────────┘
```

**Features Included:**
- F6.4: Subscription Detection (P0)
- F6.5: Subscription Classification (P1)
- Subscription renewal alerts
- Concierge cancellation service

**Interaction:**
- Swipe right → Mark as "Keep"
- Swipe left → Mark for cancellation
- Tap "Cancel for me" → Concierge service

---

### Card 8: Financial Health Card
**Features Combined:** Health Score + Component Indicators + Risk Alerts

```
┌─────────────────────────────────────────────────────────────┐
│  CARD: FINANCIAL HEALTH CHECK                               │
├─────────────────────────────────────────────────────────────┤
│                                                             │
│  Your Financial Health                                      │
│                                                             │
│  ┌───────────────────────────────────────────────────┐     │
│  │                   ╭───────╮                        │     │
│  │                  │  72   │                        │     │
│  │                  │ Good  │                        │     │
│  │                   ╰───────╯                        │     │
│  │         ▼ 3 pts from last month                   │     │
│  └───────────────────────────────────────────────────┘     │
│                                                             │
│  Component Scores                                          │
│  ✓ Credit Utilization   28% (target <30%)                 │
│  ✓ Savings Rate         22% (target >20%)                 │
│  ⚠️ Budget Adherence    71% (target >80%)                 │
│  ✓ Bill Payment         100% on time                      │
│  ⚠️ Emergency Fund      1.2 months (target 3+)            │
│                                                             │
│  [Improve My Score →]                                      │
│                                                             │
└─────────────────────────────────────────────────────────────┘
```

**Features Included:**
- F4.1.1: Composite Health Score (P0)
- F4.1.2: Credit Utilization Score (P0)
- F4.1.3: Savings Rate Score (P1)
- F4.1.4: Budget Adherence Score (P1)
- F4.1.5: Bill Payment Score (P1)
- F4.1.6: Emergency Fund Score (P2)
- F4.2.1-4: Risk Indicators (P1-P2)

**Interaction:**
- Tap score → Full health breakdown
- Tap "Improve" → AI Coach recommendations
- Long press component → Detailed explanation

---

### Card 9: Coach Suggestion Card
**Features Combined:** Contextual AI Prompts + Quick Actions

```
┌─────────────────────────────────────────────────────────────┐
│  CARD: COACH SUGGESTION                                     │
├─────────────────────────────────────────────────────────────┤
│                                                             │
│  💬 Based on your spending this week...                    │
│                                                             │
│  "You've been ordering food a lot lately.                  │
│   Want help creating a dining budget?"                     │
│                                                             │
│  [Yes, help me]  [Not now]                                 │
│                                                             │
│  ────────────────────────────────────────                  │
│                                                             │
│  Quick Questions                                           │
│  ┌─────────────────────────────────────────────────────┐   │
│  │ "Can I afford AED 500 this week?"                   │   │
│  │ "Where is my money going?"                          │   │
│  │ "Find my easiest savings wins"                      │   │
│  └─────────────────────────────────────────────────────┘   │
│                                                             │
└─────────────────────────────────────────────────────────────┘
```

**Features Included:**
- F5.1.1: Affordability Check Prompt (P1)
- F5.1.2: Budget Optimization Prompt (P1)
- F5.2.1: What-If Analysis (P2)
- Contextual coach prompts based on user state

**Dynamic Content:**
- Changes based on user spending patterns
- Surfaces most relevant prompt for current situation
- Rotates through prompt library

---

# PART 4: INSIGHTS TAB - CARD STREAM LAYOUT

## 4.1 Insights Tab Purpose

The Insights tab answers: **"What's happening with my money?"**

It provides deeper data visualization and analysis through a card stream with time-period controls and category filters.

---

## 4.2 Insights Tab Header

```
┌─────────────────────────────────────────────────────────────┐
│  Insights                                        [🔍] [⚙️]  │
├─────────────────────────────────────────────────────────────┤
│                                                             │
│  [This Month ▼]                                            │
│                                                             │
│  ┌──────────────────────────────────────────────────────┐  │
│  │ Week  Month  Quarter  Year  Custom                   │  │
│  │        ●                                             │  │
│  └──────────────────────────────────────────────────────┘  │
│                                                             │
└─────────────────────────────────────────────────────────────┘
```

**Time Period Controls:**
- Persistent header with time selector
- Affects all cards below
- "Custom" opens date range picker

---

## 4.3 Insights Card Stream

### Card I1: Cash Flow Analysis
**Features Combined:** Income vs Expense + Net Savings + Cash Flow Trend

```
┌─────────────────────────────────────────────────────────────┐
│  CARD: CASH FLOW ANALYSIS                                   │
├─────────────────────────────────────────────────────────────┤
│                                                             │
│  January 2026                                              │
│                                                             │
│  ┌───────────────────────────────────────────────────┐     │
│  │  Income    ██████████████████████  AED 15,000     │     │
│  │  Expenses  ████████████████       AED 11,200      │     │
│  │  ─────────────────────────────────────────────    │     │
│  │  Net       ██████                 +AED 3,800      │     │
│  └───────────────────────────────────────────────────┘     │
│                                                             │
│  Cash Flow Trend (6 months)                                │
│  ┌───────────────────────────────────────────────────┐     │
│  │     ╭──╮     ╭──╮                                 │     │
│  │  ╭──╯  ╰──╮ ╱    ╲    ╭──╮                       │     │
│  │ ╱         ╲╱      ╲──╯  ╰──╮                     │     │
│  │╱                            ╲──                   │     │
│  │ Aug  Sep  Oct  Nov  Dec  Jan                     │     │
│  └───────────────────────────────────────────────────┘     │
│                                                             │
│  Best month: October (+AED 5,200)                          │
│  [View Income Sources]  [View Expense Breakdown]           │
│                                                             │
└─────────────────────────────────────────────────────────────┘
```

**Features Included:**
- F1.1.4: Income vs Expense Ratio (P1)
- Net savings calculation
- Cash flow trend visualization

---

### Card I2: Category Deep Dive
**Features Combined:** Category Breakdown + Subcategory Drill-down + Trend Lines

```
┌─────────────────────────────────────────────────────────────┐
│  CARD: CATEGORY BREAKDOWN                                   │
├─────────────────────────────────────────────────────────────┤
│                                                             │
│  ┌───────────────────────────────────────────────────┐     │
│  │          ╭───────────────╮                         │     │
│  │       ╱                   ╲                        │     │
│  │      │  Needs    52%  │   │                        │     │
│  │      │─────────────────│   │                        │     │
│  │      │  Wants    28%  │   │                        │     │
│  │      │─────────────────│   │                        │     │
│  │       ╲  Savings  20% ╱                           │     │
│  │          ╰───────────────╯                         │     │
│  └───────────────────────────────────────────────────┘     │
│                                                             │
│  Tap category to expand ▼                                  │
│                                                             │
│  ┌─────────────────────────────────────────────────────┐   │
│  │  📦 NEEDS (AED 5,824)                        ▼      │   │
│  │    • Rent         AED 3,500  ████████████████      │   │
│  │    • Groceries    AED 1,200  █████████             │   │
│  │    • Utilities    AED 650    ████                  │   │
│  │    • Transport    AED 474    ███                   │   │
│  ├─────────────────────────────────────────────────────┤   │
│  │  🎯 WANTS (AED 3,136)                        ▶      │   │
│  ├─────────────────────────────────────────────────────┤   │
│  │  💰 SAVINGS (AED 2,240)                      ▶      │   │
│  └─────────────────────────────────────────────────────┘   │
│                                                             │
└─────────────────────────────────────────────────────────────┘
```

**Features Included:**
- F1.1.1: NEEDS/WANTS/SAVINGS Breakdown (P0)
- F1.2.1: Category Spending Breakdown (P0)
- F1.2.3: Subcategory Drill-Down (P1)
- F1.2.4: This Month vs Last Month (P0)

**Interaction:**
- Tap category → Expands subcategories
- Tap subcategory → Transaction list
- Swipe card → Compare to previous period

---

### Card I3: Merchant Intelligence
**Features Combined:** Top Merchants + Frequency Analysis + Concentration Alerts

```
┌─────────────────────────────────────────────────────────────┐
│  CARD: MERCHANT INTELLIGENCE                                │
├─────────────────────────────────────────────────────────────┤
│                                                             │
│  [All ○]  [Dining ●]  [Shopping ○]  [Transport ○]          │
│                                                             │
│  Top Dining Merchants                                      │
│  ┌─────────────────────────────────────────────────────┐   │
│  │  🍔 Talabat                                         │   │
│  │     AED 312 • 8 orders • 36% of dining             │   │
│  │     ⚠️ Dominance alert                              │   │
│  ├─────────────────────────────────────────────────────┤   │
│  │  🍕 Careem NOW                                      │   │
│  │     AED 186 • 5 orders • 22% of dining             │   │
│  ├─────────────────────────────────────────────────────┤   │
│  │  ☕ Starbucks                                       │   │
│  │     AED 156 • 12 visits • 18% of dining            │   │
│  │     ⚠️ High frequency (12 visits/month)            │   │
│  └─────────────────────────────────────────────────────┘   │
│                                                             │
│  💡 These 3 merchants = 76% of dining budget               │
│  [See all merchants]                                       │
│                                                             │
└─────────────────────────────────────────────────────────────┘
```

**Features Included:**
- F1.3.1: Top Merchants Report (P1)
- F1.3.2: Merchant Frequency Analysis (P1)
- F1.3.3: New Merchant Detection (P2)
- F2.2.1: Top Merchant Dominance Alert (P1)
- F2.2.2: Merchant Diversity Score (P2)
- F2.2.3: Three-Merchant Rule (P1)

**Interaction:**
- Filter bubbles → Filter by category
- Tap merchant → Full merchant profile
- Tap alert → Explanation + action

---

### Card I4: Spending Heatmap
**Features Combined:** Day/Time Patterns + Weekend Analysis

```
┌─────────────────────────────────────────────────────────────┐
│  CARD: SPENDING HEATMAP                                     │
├─────────────────────────────────────────────────────────────┤
│                                                             │
│  When Do You Spend Most?                                   │
│                                                             │
│       Mon  Tue  Wed  Thu  Fri  Sat  Sun                    │
│  ┌────────────────────────────────────────────────────┐    │
│  │6AM  ░░░  ░░░  ░░░  ░░░  ░░░  ░░░  ░░░              │    │
│  │9AM  ░░░  ░▒░  ░░░  ░▒░  ░░░  ░░░  ░░░              │    │
│  │12PM ░▒▒  ░▒▒  ░▒▒  ░▒▒  ░▓▓  ░▓▓  ░▓▓              │    │
│  │3PM  ░░░  ░░░  ░░░  ░░░  ░▒▒  ░▓▓  ░▓▓              │    │
│  │6PM  ░▒▒  ░▒▒  ░▒▒  ░▓▓  ░██  ░██  ░██              │    │
│  │9PM  ░▒░  ░▒░  ░░░  ░▒▒  ░▓▓  ░▓▓  ░▒▒              │    │
│  └────────────────────────────────────────────────────┘    │
│                                                             │
│  Peak: Friday evenings (AED 245 average)                   │
│  Weekend spending: 42% of total                            │
│                                                             │
│  💡 Your weekend spending is 40% higher than weekdays      │
│  [Set weekend budget]                                      │
│                                                             │
└─────────────────────────────────────────────────────────────┘
```

**Features Included:**
- F1.4.2: Spending Heatmap (P2)
- F2.3.2: Weekend Spending Pattern (P1)
- F2.3.5: Late Night Spending Detection (P2)
- Time-based spending analysis

---

### Card I5: Anomaly Summary
**Features Combined:** All Detected Anomalies + Insights

```
┌─────────────────────────────────────────────────────────────┐
│  CARD: ANOMALY SUMMARY                                      │
├─────────────────────────────────────────────────────────────┤
│                                                             │
│  5 patterns detected this month                            │
│                                                             │
│  ┌─────────────────────────────────────────────────────┐   │
│  │ 💸 LEAKS (2)                                        │   │
│  │   • Coffee: AED 156 (12 txns) - Set cap?           │   │
│  │   • Convenience stores: AED 89 (18 txns)           │   │
│  ├─────────────────────────────────────────────────────┤   │
│  │ 📈 SPIKES (1)                                       │   │
│  │   • Shopping +45% vs usual                         │   │
│  ├─────────────────────────────────────────────────────┤   │
│  │ 🏪 CONCENTRATIONS (1)                               │   │
│  │   • Talabat = 36% of dining (>30% threshold)       │   │
│  ├─────────────────────────────────────────────────────┤   │
│  │ 💳 CREDIT ALERTS (1)                                │   │
│  │   • Utilization at 28% - healthy range             │   │
│  └─────────────────────────────────────────────────────┘   │
│                                                             │
│  [Review All]  [Dismiss Resolved]                          │
│                                                             │
└─────────────────────────────────────────────────────────────┘
```

**Features Included:**
- F2.1.1-3: Expense Leak Detection (P0, P1)
- F2.2.1-3: Merchant Concentration Alerts (P1, P2)
- F2.3.1-5: Spending Pattern Anomalies (P1, P2)
- F2.4.1-5: Credit Card Risk Metrics (P0, P1)

---

### Card I6: Transaction List (Scrollable)
**Features Combined:** Transaction Views + Categorization + Filtering

```
┌─────────────────────────────────────────────────────────────┐
│  CARD: RECENT TRANSACTIONS                                  │
├─────────────────────────────────────────────────────────────┤
│                                                             │
│  [All ●]  [Uncategorized 3]  [Recurring]                   │
│                                                             │
│  Today                                                      │
│  ┌─────────────────────────────────────────────────────┐   │
│  │  🍔 Talabat              Dining       -AED 45.00    │   │
│  │     2:30 PM                                         │   │
│  ├─────────────────────────────────────────────────────┤   │
│  │  ⛽ ENOC                 Transport    -AED 150.00   │   │
│  │     11:45 AM                                        │   │
│  └─────────────────────────────────────────────────────┘   │
│                                                             │
│  Yesterday                                                  │
│  ┌─────────────────────────────────────────────────────┐   │
│  │  🏪 Carrefour           Groceries    -AED 234.50   │   │
│  │  ☕ Starbucks           Dining       -AED 28.00    │   │
│  │  ❓ Unknown Merchant    [Categorize]  -AED 89.00   │   │
│  └─────────────────────────────────────────────────────┘   │
│                                                             │
│  [Load More]                                               │
│                                                             │
└─────────────────────────────────────────────────────────────┘
```

**Features Included:**
- F1.5.1: Chronological Transaction List (P0)
- F1.5.2: Group by Category View (P1)
- F1.5.3: Uncategorized Transaction View (P0)
- F2.1.3: Invisible Expense Detection (P1)

**Interaction:**
- Tap transaction → Edit category/split
- Swipe left → Quick categorize
- Filter tabs → Toggle view type

---

# PART 5: COACH TAB - CARD STREAM LAYOUT

## 5.1 Coach Tab Purpose

The Coach tab answers: **"Help me make better decisions."**

It provides AI-powered financial guidance through pre-populated prompt cards and personalized recommendations.

---

## 5.2 Coach Tab Layout

```
┌─────────────────────────────────────────────────────────────┐
│  💬 Coach                                                   │
├─────────────────────────────────────────────────────────────┤
│                                                             │
│  Ask me anything about your finances...                    │
│  ┌─────────────────────────────────────────────────────┐   │
│  │                                                 [📎] │   │
│  └─────────────────────────────────────────────────────┘   │
│                                                             │
│  ────────────────────────────────────────                  │
│                                                             │
│  Suggested for You                                         │
│  ┌─────────────────────────────────────────────────────┐   │
│  │  "You've been ordering delivery a lot.              │   │
│  │   Want help creating a dining budget?"              │   │
│  │                                                     │   │
│  │   [Yes, help me]  [Not now]                        │   │
│  └─────────────────────────────────────────────────────┘   │
│                                                             │
│  Popular Questions                                         │
│  ┌─────────────────────────────────────────────────────┐   │
│  │  📊 "Where is my money going?"                      │   │
│  │  💰 "Can I afford [X] this month?"                  │   │
│  │  🎯 "Find my easiest savings wins"                  │   │
│  │  📈 "Why am I overspending?"                        │   │
│  │  📅 "Build me a plan for next month"                │   │
│  │  🎓 "Teach me about credit cards"                   │   │
│  └─────────────────────────────────────────────────────┘   │
│                                                             │
│  Planning & What-If                                        │
│  ┌─────────────────────────────────────────────────────┐   │
│  │  🤔 "If I buy [X], what happens?"                   │   │
│  │  🎯 "Help me save for [goal]"                       │   │
│  │  ⏱️ "Stop me from [habit] for 14 days"              │   │
│  │  💳 "What if I pay minimum on my card?"             │   │
│  └─────────────────────────────────────────────────────┘   │
│                                                             │
└─────────────────────────────────────────────────────────────┘
```

**Features Included:**
- F5.1.1: Affordability Check Prompt (P1)
- F5.1.2: Budget Optimization Prompt (P1)
- F5.1.3: Savings Opportunity Prompt (P2)
- F5.1.4: Overspending Analysis Prompt (P2)
- F5.2.1: What-If Scenario Analysis (P2)
- F5.2.2: Goal Planning Scenarios (Future)
- F5.2.3: Debt Payoff Scenarios (Future)
- F5.3.1-4: AI Coach Features (Future)

---

## 5.3 Coach Response Cards

When user asks a question, coach responds with structured cards:

### Affordability Response Card

```
┌─────────────────────────────────────────────────────────────┐
│  CARD: AFFORDABILITY CHECK                                  │
├─────────────────────────────────────────────────────────────┤
│                                                             │
│  "Can I afford AED 2,000 for a new phone?"                 │
│                                                             │
│  ┌─────────────────────────────────────────────────────┐   │
│  │            ✅ YES, BUT...                           │   │
│  └─────────────────────────────────────────────────────┘   │
│                                                             │
│  If you buy this today:                                    │
│                                                             │
│  • Safe-to-spend drops: AED 285 → AED 75/day              │
│  • TV savings goal delayed: 2 weeks                        │
│  • Bills are covered ✓                                     │
│                                                             │
│  Alternatives:                                             │
│  ┌─────────────────────────────────────────────────────┐   │
│  │  Wait 2 weeks → No impact on goals                  │   │
│  │  Split over 4 months → AED 500/month comfortable    │   │
│  │  Reduce dining by AED 400 this month → Zero impact  │   │
│  └─────────────────────────────────────────────────────┘   │
│                                                             │
│  [Buy Now]  [Wait 2 Weeks]  [Set Up Installments]          │
│                                                             │
└─────────────────────────────────────────────────────────────┘
```

### Where's My Money Response Card

```
┌─────────────────────────────────────────────────────────────┐
│  CARD: SPENDING BREAKDOWN                                   │
├─────────────────────────────────────────────────────────────┤
│                                                             │
│  "Where is my money going?"                                │
│                                                             │
│  This Month's Story                                        │
│                                                             │
│  You spent AED 11,200 across these buckets:                │
│                                                             │
│  NEEDS (52% • AED 5,824)                                   │
│  ████████████████████████████░░░░░░░░░░░░                  │
│  Rent takes 31% of income - that's healthy for Dubai       │
│                                                             │
│  WANTS (28% • AED 3,136)                                   │
│  █████████████████░░░░░░░░░░░░░░░░░░░░░░░                  │
│  Dining (AED 856) is your biggest want                     │
│                                                             │
│  SAVINGS (20% • AED 2,240)                                 │
│  ████████████░░░░░░░░░░░░░░░░░░░░░░░░░░░░                  │
│  You're on track for your TV goal                          │
│                                                             │
│  Top 3 Merchants: Talabat, Carrefour, ENOC                │
│                                                             │
│  [Dive Deeper]  [Set Budget]                               │
│                                                             │
└─────────────────────────────────────────────────────────────┘
```

---

# PART 6: BUDGETS TAB - CARD STREAM LAYOUT

## 6.1 Budgets Tab Purpose

The Budgets tab answers: **"Am I sticking to my plan?"**

It provides budget creation, tracking, and management through a card stream with easy editing and adjustments.

---

## 6.2 Budgets Tab Header

```
┌─────────────────────────────────────────────────────────────┐
│  🎯 Budgets                                    [+ New]      │
├─────────────────────────────────────────────────────────────┤
│                                                             │
│  February 2026                    15 days remaining        │
│                                                             │
│  Total Budget: AED 11,000                                  │
│  Spent: AED 6,450 (59%)                                    │
│  ████████████████████████░░░░░░░░░░░░░░░░                  │
│                                                             │
└─────────────────────────────────────────────────────────────┘
```

---

## 6.3 Budget Cards Stream

### Card B1: Budget Overview
**Features Combined:** All Budgets + Status + Quick Actions

```
┌─────────────────────────────────────────────────────────────┐
│  CARD: BUDGET STATUS                                        │
├─────────────────────────────────────────────────────────────┤
│                                                             │
│  5 of 7 budgets on track                                   │
│                                                             │
│  ┌─────────────────────────────────────────────────────┐   │
│  │  📦 Groceries                                ✓      │   │
│  │     AED 650 / 800      ██████████░░                 │   │
│  │     AED 150 left • AED 10/day                       │   │
│  ├─────────────────────────────────────────────────────┤   │
│  │  🚗 Transport                                ✓      │   │
│  │     AED 480 / 700      ████████░░░░                 │   │
│  │     AED 220 left • AED 15/day                       │   │
│  ├─────────────────────────────────────────────────────┤   │
│  │  🍔 Dining                                  ⚠️      │   │
│  │     AED 856 / 900      █████████████░               │   │
│  │     AED 44 left • AED 3/day                         │   │
│  ├─────────────────────────────────────────────────────┤   │
│  │  🎬 Entertainment                           ✓      │   │
│  │     AED 220 / 400      ██████░░░░░░                 │   │
│  │     AED 180 left • AED 12/day                       │   │
│  ├─────────────────────────────────────────────────────┤   │
│  │  🛍️ Shopping                                ❌      │   │
│  │     AED 520 / 400      ████████████████             │   │
│  │     Over by AED 120                                 │   │
│  └─────────────────────────────────────────────────────┘   │
│                                                             │
│  [Rebalance Budgets]                                       │
│                                                             │
└─────────────────────────────────────────────────────────────┘
```

**Features Included:**
- F3.1.2: Budget Utilization Tracking (P0)
- F3.1.3: Threshold Alerts (P0)
- F3.1.9: Daily Pacing Plan (P1)
- Budget status visualization

**Interaction:**
- Tap budget → Full budget detail
- Swipe left → Quick edit cap
- Tap "Rebalance" → AI-suggested reallocation

---

### Card B2: Budget Repair Suggestions
**Features Combined:** Reallocation + Repair Strategies

```
┌─────────────────────────────────────────────────────────────┐
│  CARD: BUDGET REPAIR                                        │
├─────────────────────────────────────────────────────────────┤
│                                                             │
│  🔧 Shopping is over budget                                │
│                                                             │
│  You've spent AED 520 of your AED 400 budget.             │
│  Here are your options:                                    │
│                                                             │
│  ┌─────────────────────────────────────────────────────┐   │
│  │  Option 1: Rebalance                                │   │
│  │  Move AED 120 from Entertainment → Shopping         │   │
│  │  Entertainment has AED 180 remaining                │   │
│  │  [Apply This]                                       │   │
│  ├─────────────────────────────────────────────────────┤   │
│  │  Option 2: Increase Budget                          │   │
│  │  Raise Shopping to AED 500 (+AED 100)              │   │
│  │  Total monthly budget: AED 11,100                   │   │
│  │  [Apply This]                                       │   │
│  ├─────────────────────────────────────────────────────┤   │
│  │  Option 3: Hard Stop                                │   │
│  │  No more shopping spending this month               │   │
│  │  15 days remaining                                  │   │
│  │  [Commit to This]                                   │   │
│  └─────────────────────────────────────────────────────┘   │
│                                                             │
└─────────────────────────────────────────────────────────────┘
```

**Features Included:**
- F3.1.5: Budget Reallocation (P1)
- F3.1.7: Budget Repair Options (P1)
- F3.1.8: Rollover Mechanism (P1)
- Budget repair strategies

---

### Card B3: Savings Goals
**Features Combined:** Goal Tracking + Milestones + Progress

```
┌─────────────────────────────────────────────────────────────┐
│  CARD: SAVINGS GOALS                                        │
├─────────────────────────────────────────────────────────────┤
│                                                             │
│  Your Goals                                                │
│                                                             │
│  ┌─────────────────────────────────────────────────────┐   │
│  │  📺 New TV                                          │   │
│  │     AED 3,200 / 5,000                              │   │
│  │     ████████████████████░░░░░░░░  64%              │   │
│  │                                                     │   │
│  │     🏆 Milestone: "Halfway There!" achieved        │   │
│  │                                                     │   │
│  │     On track: March 15 completion                   │   │
│  │     Monthly contribution: AED 800                   │   │
│  │                                                     │   │
│  │     [Boost]  [Adjust]  [View History]              │   │
│  └─────────────────────────────────────────────────────┘   │
│                                                             │
│  ┌─────────────────────────────────────────────────────┐   │
│  │  ✈️ Summer Vacation                                 │   │
│  │     AED 1,500 / 8,000                              │   │
│  │     █████░░░░░░░░░░░░░░░░░░░░░░░░  19%             │   │
│  │                                                     │   │
│  │     Target: June 2026                               │   │
│  │     Monthly contribution: AED 1,300                 │   │
│  └─────────────────────────────────────────────────────┘   │
│                                                             │
│  [+ Add New Goal]                                          │
│                                                             │
└─────────────────────────────────────────────────────────────┘
```

**Features Included:**
- F3.2.1: Budget Period Selection (P0)
- Goal tracking and milestones
- Custom goal milestones
- Progress visualization

---

### Card B4: Bills & Recurring
**Features Combined:** Bill Reminders + Recurring Payments

```
┌─────────────────────────────────────────────────────────────┐
│  CARD: UPCOMING BILLS                                       │
├─────────────────────────────────────────────────────────────┤
│                                                             │
│  This Week                                                  │
│  ┌─────────────────────────────────────────────────────┐   │
│  │  🏠 Rent           Feb 5      AED 3,500    ⏰       │   │
│  │  📺 Netflix        Feb 6      AED 55       ✓        │   │
│  │  🏋️ Gym            Feb 7      AED 199      ✓        │   │
│  └─────────────────────────────────────────────────────┘   │
│                                                             │
│  Later This Month                                          │
│  ┌─────────────────────────────────────────────────────┐   │
│  │  💳 Credit Card    Feb 15     AED 2,300    ⚠️       │   │
│  │  📱 Phone          Feb 20     AED 150      ✓        │   │
│  │  💡 DEWA           Feb 25     AED 450      ✓        │   │
│  └─────────────────────────────────────────────────────┘   │
│                                                             │
│  Total due this month: AED 6,654                           │
│                                                             │
│  [View Calendar]  [Add Bill]                               │
│                                                             │
└─────────────────────────────────────────────────────────────┘
```

**Features Included:**
- F3.1.6: Bill Reminder Alerts (P0)
- Smart bill reminders
- Payment calendar

---

### Card B5: Budget Templates
**Features Combined:** Quick Setup + Templates

```
┌─────────────────────────────────────────────────────────────┐
│  CARD: BUDGET TEMPLATES                                     │
├─────────────────────────────────────────────────────────────┤
│                                                             │
│  Start with a Template                                     │
│                                                             │
│  ┌─────────────────────────────────────────────────────┐   │
│  │  📊 50/30/20 Rule                                   │   │
│  │     50% Needs • 30% Wants • 20% Savings            │   │
│  │     Recommended for beginners                       │   │
│  │     [Use This Template]                            │   │
│  ├─────────────────────────────────────────────────────┤   │
│  │  🎯 Zero-Based Budget                               │   │
│  │     Every dirham has a purpose                      │   │
│  │     Best for detailed control                       │   │
│  │     [Use This Template]                            │   │
│  ├─────────────────────────────────────────────────────┤   │
│  │  💰 Pay Yourself First                              │   │
│  │     Prioritize savings, then spend the rest        │   │
│  │     Great for savings goals                         │   │
│  │     [Use This Template]                            │   │
│  ├─────────────────────────────────────────────────────┤   │
│  │  📝 Custom Budget                                   │   │
│  │     Build your own from scratch                     │   │
│  │     [Start Building]                               │   │
│  └─────────────────────────────────────────────────────┘   │
│                                                             │
└─────────────────────────────────────────────────────────────┘
```

**Features Included:**
- F6.1: Budget Template Selection (P0)
- F6.2: Custom Budget Creation (P0)
- Budget templates with rollover

---

# PART 7: MORE TAB - SETTINGS & UTILITIES

## 7.1 More Tab Purpose

The More tab contains all platform/UI features, keeping the main experience focused on financial intelligence.

---

## 7.2 More Tab Layout

```
┌─────────────────────────────────────────────────────────────┐
│  ☰ More                                                     │
├─────────────────────────────────────────────────────────────┤
│                                                             │
│  👤 Ahmed Al Maktoum                                       │
│  ahmed.m@email.com                                         │
│  Member since Jan 2026                                     │
│  [View Profile]                                            │
│                                                             │
│  ────────────────────────────────────────                  │
│                                                             │
│  APPEARANCE                                                │
│  ┌─────────────────────────────────────────────────────┐   │
│  │  🌙 Dark Mode                              [Toggle] │   │
│  │  🎨 App Theme                        Purple      > │   │
│  └─────────────────────────────────────────────────────┘   │
│                                                             │
│  NOTIFICATIONS                                             │
│  ┌─────────────────────────────────────────────────────┐   │
│  │  🔔 Push Notifications                    [Toggle] │   │
│  │  💬 Notification Tone              Gentle       > │   │
│  │  📊 Notification Frequency         6/week       > │   │
│  │  ⏰ Quiet Hours                   9PM-9AM       > │   │
│  │  📧 Email Preferences                           > │   │
│  └─────────────────────────────────────────────────────┘   │
│                                                             │
│  SECURITY                                                  │
│  ┌─────────────────────────────────────────────────────┐   │
│  │  🔐 App Lock                              [Toggle] │   │
│  │  👆 Face ID / Touch ID                    [Toggle] │   │
│  │  🔑 Change PIN                                  > │   │
│  │  📱 Trusted Devices                             > │   │
│  └─────────────────────────────────────────────────────┘   │
│                                                             │
│  WIDGETS & SHORTCUTS                                       │
│  ┌─────────────────────────────────────────────────────┐   │
│  │  📲 Home Screen Widgets                         > │   │
│  │  ⚡ Quick Actions                               > │   │
│  └─────────────────────────────────────────────────────┘   │
│                                                             │
│  DATA & ACCOUNTS                                           │
│  ┌─────────────────────────────────────────────────────┐   │
│  │  🏦 Connected Accounts                          > │   │
│  │  📤 Upload Statement                            > │   │
│  │  📥 Export Data                                 > │   │
│  │  🗂️ Transaction Rules                           > │   │
│  └─────────────────────────────────────────────────────┘   │
│                                                             │
│  HELP & SUPPORT                                            │
│  ┌─────────────────────────────────────────────────────┐   │
│  │  ❓ FAQs                                        > │   │
│  │  💬 Contact Support                             > │   │
│  │  📖 Privacy Policy                              > │   │
│  │  📋 Terms of Service                            > │   │
│  │  ℹ️ About Space Money                           > │   │
│  └─────────────────────────────────────────────────────┘   │
│                                                             │
│  [Log Out]                                                 │
│                                                             │
└─────────────────────────────────────────────────────────────┘
```

**Features Included:**

**Appearance (Category 1):**
- F1: Dark/Light Mode Toggle (P0)
- F2: App Theme Selection (P2)

**Notifications (Category 1 & 4):**
- F3: Push Notification Settings (P0)
- F4: Email Notification Preferences (P1)
- F5: Notification Frequency Control (P0)
- Notification tone: Gentle/Direct/High-intrusive
- Quiet hours configuration

**Security (Category 1):**
- F6: App Lock (P0)
- F7: Biometric Authentication (P1)
- PIN management
- Trusted devices

**Widgets & Shortcuts (Category 2):**
- F17: Home Screen Widget - Balance (P0)
- F18: Home Screen Widget - Budget Status (P1)
- F19: Home Screen Widget - Quick Add (P1)
- F13: Quick Actions (P2)

**Data & Accounts (Category 2 & 3):**
- F11: Pull-to-Refresh Data (P0)
- F14: Statement Upload (P0)
- F15: Export Transactions (P1)
- F29: Transaction Rules (P1)
- Connected accounts management

**Help & Support:**
- FAQs
- Contact support
- Legal documents
- App information

---

# PART 8: WIDGET SPECIFICATIONS

## 8.1 Home Screen Widgets

### Widget 1: Balance Widget (Small - 2x2)

```
┌───────────────────────┐
│  Space Money          │
│                       │
│  AED 285              │
│  Safe today           │
│                       │
│  ✓ On track          │
└───────────────────────┘
```

**Feature:** F17 - Home Screen Widget Balance (P0)
**Tap Action:** Opens app to Home tab

### Widget 2: Budget Status Widget (Medium - 4x2)

```
┌───────────────────────────────────────────────┐
│  Space Money - Budgets                        │
│                                               │
│  5/7 on track                                 │
│                                               │
│  Groceries  ████████░░  AED 150 left         │
│  Dining     ██████████░  AED 44 left ⚠️       │
│  Shopping   Over budget ❌                    │
│                                               │
└───────────────────────────────────────────────┘
```

**Feature:** F18 - Home Screen Widget Budget Status (P1)
**Tap Action:** Opens app to Budgets tab

### Widget 3: Quick Add Widget (Small - 2x2)

```
┌───────────────────────┐
│  Space Money          │
│                       │
│     ╭─────╮           │
│     │  +  │           │
│     ╰─────╯           │
│  Add expense          │
└───────────────────────┘
```

**Feature:** F19 - Home Screen Widget Quick Add (P1)
**Tap Action:** Opens quick transaction entry modal

---

# PART 9: COMPLETE FEATURE MAPPING

## 9.1 Feature to Screen Mapping

| Feature ID | Feature Name | Priority | Screen Location |
|------------|--------------|----------|-----------------|
| **DATA VISUALIZATION (18)** |
| F1.1.1 | NEEDS/WANTS/SAVINGS Breakdown | P0 | Home: Status Hero, Insights: Category |
| F1.1.2 | Safe-to-Spend Amount | P0 | Home: Status Hero, Widget |
| F1.1.3 | Current Month Spend Total | P0 | Home: Status Hero |
| F1.1.4 | Income vs Expense Ratio | P1 | Home: Status Hero, Insights: Cash Flow |
| F1.1.5 | Month-Over-Month Comparison | P0 | Home: Status Hero |
| F1.1.6 | Top Spending Categories | P0 | Home: Top Spending Card |
| F1.2.1 | Category Spending Breakdown | P0 | Home: Top Spending, Insights: Category |
| F1.2.2 | 6-Month Category Trends | P1 | Insights: Category (swipe) |
| F1.2.3 | Subcategory Drill-Down | P1 | Insights: Category Deep Dive |
| F1.2.4 | This Month vs Last Month | P0 | Home: Status Hero, Insights |
| F1.3.1 | Top Merchants Report | P1 | Home: Top Spending, Insights: Merchant |
| F1.3.2 | Merchant Frequency Analysis | P1 | Insights: Merchant Intelligence |
| F1.3.3 | New Merchant Detection | P2 | Insights: Merchant Intelligence |
| F1.4.1 | Weekly Spending Patterns | P1 | Home: Top Spending (Week toggle) |
| F1.4.2 | Spending Heatmap | P2 | Insights: Spending Heatmap |
| F1.4.3 | Spending Velocity Trend | P2 | Home: Spending Trend Card |
| F1.5.1 | Chronological Transaction List | P0 | Insights: Transaction List |
| F1.5.2 | Group by Category View | P1 | Insights: Transaction List (filter) |
| F1.5.3 | Uncategorized Transaction View | P0 | Insights: Transaction List (filter) |
| **ANOMALIES & INSIGHTS (15)** |
| F2.1.1 | Small Leak Detection | P0 | Home: Anomalies Card |
| F2.1.2 | High-Frequency Merchant Alerts | P1 | Home: Anomalies Card |
| F2.1.3 | Invisible Expense Detection | P1 | Insights: Transaction List |
| F2.2.1 | Top Merchant Dominance Alert | P1 | Insights: Merchant Intelligence |
| F2.2.2 | Merchant Diversity Score | P2 | Insights: Merchant Intelligence |
| F2.2.3 | Three-Merchant Rule Alert | P1 | Insights: Merchant Intelligence |
| F2.3.1 | Category Spike Detection | P1 | Home: Anomalies Card |
| F2.3.2 | Weekend Spending Pattern | P1 | Insights: Spending Heatmap |
| F2.3.3 | Emotional Spending Alert | P1 | Home: Anomalies Card (notification) |
| F2.3.4 | Impulse Purchase Detection | P2 | Notifications |
| F2.3.5 | Late Night Spending Detection | P2 | Insights: Spending Heatmap |
| F2.4.1 | Credit Utilization Alerts | P0 | Home: Health Card |
| F2.4.2 | Interest Charges Tracking | P1 | Insights: Credit Card Analysis |
| F2.4.3 | Late Fee Detection | P1 | Insights: Anomaly Summary |
| F2.4.4 | Minimum Payment Warning | P1 | Notifications, Coach |
| F2.4.5 | Cash Advance Detection | P2 | Insights: Credit Card Analysis |
| **BUDGET MANAGEMENT (12)** |
| F3.1.1 | Budget Creation Wizard | P0 | Budgets: Templates Card |
| F3.1.2 | Budget Utilization Tracking | P0 | Home: Budget Status, Budgets: Overview |
| F3.1.3 | Threshold Alerts | P0 | Budgets: Overview, Notifications |
| F3.1.4 | Projected Month-End Totals | P1 | Home: Spending Trend Card |
| F3.1.5 | Budget Reallocation | P1 | Budgets: Repair Card |
| F3.1.6 | Bill Reminder Alerts | P0 | Home: Alert Banner, Budgets: Bills |
| F3.1.7 | Budget Repair Options | P1 | Budgets: Repair Card |
| F3.1.8 | Rollover Mechanism | P1 | Budgets (settings) |
| F3.1.9 | Daily Pacing Plan | P1 | Home: Spending Trend, Budgets: Overview |
| F3.2.1 | Budget Period Selection | P0 | Budgets: Templates |
| F3.2.2 | Multi-Month Goals | P1 | Budgets: Savings Goals |
| F3.2.3 | Savings Goal Milestones | P2 | Budgets: Savings Goals |
| **FINANCIAL HEALTH CHECK (10)** |
| F4.1.1 | Composite Health Score | P0 | Home: Financial Health Card |
| F4.1.2 | Credit Utilization Score | P0 | Home: Financial Health Card |
| F4.1.3 | Savings Rate Score | P1 | Home: Financial Health Card |
| F4.1.4 | Budget Adherence Score | P1 | Home: Financial Health Card |
| F4.1.5 | Bill Payment Score | P1 | Home: Financial Health Card |
| F4.1.6 | Emergency Fund Score | P2 | Home: Financial Health Card |
| F4.2.1 | High Credit Utilization Risk | P1 | Home: Health Card (alert) |
| F4.2.2 | Negative Cash Flow Risk | P1 | Insights: Cash Flow |
| F4.2.3 | Bill Delinquency Risk | P2 | Notifications |
| F4.2.4 | Lifestyle Creep Risk | P2 | Notifications, Coach |
| **AI PROMPTS & GUIDANCE (8)** |
| F5.1.1 | Affordability Check Prompt | P1 | Coach: Popular Questions |
| F5.1.2 | Budget Optimization Prompt | P1 | Coach: Popular Questions |
| F5.1.3 | Savings Opportunity Prompt | P2 | Coach: Popular Questions |
| F5.1.4 | Overspending Analysis Prompt | P2 | Coach: Popular Questions |
| F5.2.1 | What-If Scenario Analysis | P2 | Coach: Planning & What-If |
| F5.2.2 | Goal Planning Scenarios | Future | Coach: Planning & What-If |
| F5.2.3 | Debt Payoff Scenarios | Future | Coach: Planning & What-If |
| F5.3.1-4 | AI Coach Features | Future | Coach Tab |
| **SETUP & CONFIGURATION (7)** |
| F6.1 | Budget Template Selection | P0 | Budgets: Templates Card |
| F6.2 | Custom Budget Creation | P0 | Budgets: Templates Card |
| F6.3 | Notification Preference Setup | P0 | More: Notifications |
| F6.4 | Subscription Detection | P0 | Home: Subscriptions Card |
| F6.5 | Subscription Classification | P1 | Home: Subscriptions Card |
| F6.6 | Alert Threshold Configuration | P1 | More: Notifications |
| F6.7 | Category Customization | P2 | More: Data & Accounts |

---

## 9.2 Platform Features Mapping (29 Features)

| Category | Feature | Priority | Location |
|----------|---------|----------|----------|
| **Essential Platform** |
| F1 | Dark/Light Mode | P0 | More: Appearance |
| F2 | App Theme Selection | P2 | More: Appearance |
| F3 | Push Notifications | P0 | More: Notifications |
| F4 | Email Notifications | P1 | More: Notifications |
| F5 | Notification Frequency | P0 | More: Notifications |
| F6 | App Lock | P0 | More: Security |
| F7 | Biometric Auth | P1 | More: Security |
| **Advanced Mobile** |
| F8 | Haptic Feedback | P2 | System default |
| F9 | Pull-Down Refresh | P0 | All screens |
| F10 | Loading States | P0 | All screens |
| F11 | Pull-to-Refresh Data | P0 | All data screens |
| F12 | Skeleton Screens | P1 | All screens |
| F13 | Quick Actions | P2 | More: Widgets |
| F14 | Statement Upload | P0 | More: Data |
| F15 | Export Transactions | P1 | More: Data |
| F16 | Share Insights | P1 | All insight cards |
| F17 | Widget: Balance | P0 | Home Screen |
| F18 | Widget: Budget Status | P1 | Home Screen |
| F19 | Widget: Quick Add | P1 | Home Screen |
| **Financial App** |
| F20 | Search Transactions | P0 | Insights Tab |
| F21 | Filter by Category | P0 | Insights Tab |
| F22 | Filter by Date | P0 | Insights Tab |
| F23 | Filter by Amount | P1 | Insights Tab |
| F24 | Sort Options | P0 | Insights Tab |
| F25 | Category Management | P0 | More: Data |
| F26 | Merchant Rename | P1 | Transaction detail |
| F27 | Transaction Split | P1 | Transaction detail |
| F28 | Subscription Management | P0 | Home: Subscriptions |
| F29 | Transaction Rules | P1 | More: Data |

---

# PART 10: INTERACTION PATTERNS

## 10.1 Global Interactions

### Swipe Gestures
| Gesture | Context | Action |
|---------|---------|--------|
| Swipe Down | Any screen | Refresh data |
| Swipe Right | Transaction | Quick categorize |
| Swipe Left | Budget row | Quick edit |
| Swipe Left | Subscription | Mark for cancel |
| Horizontal Swipe | Top Spending Card | View previous periods |
| Horizontal Swipe | Insights cards | Compare periods |

### Tap Interactions
| Element | Action |
|---------|--------|
| Card | Expand/drill down |
| Amount | Show breakdown |
| Category | Show transactions |
| Merchant | Show merchant profile |
| Alert icon | Show explanation |
| Action button | Execute action |

### Long Press
| Element | Action |
|---------|--------|
| Card | Share/export options |
| Amount | Copy to clipboard |
| Goal | Show milestones |

---

## 10.2 Card Behavior Rules

### Priority System
Cards on Home tab are dynamically prioritized:

1. **Critical Alerts** (Always visible when triggered)
   - Bills due within 7 days with insufficient funds
   - Credit card due soon
   - Budget overspending alerts

2. **Contextual Cards** (Show based on state)
   - Anomaly alerts when patterns detected
   - Repair suggestions when budgets break
   - Coach suggestions based on behavior

3. **Standard Cards** (Always visible)
   - Status Hero
   - Top Spending
   - Budget Status
   - Financial Health

### Dismissal Behavior
- Alert banners can be snoozed (24h, 3d, 1w)
- Anomaly cards can be marked "resolved"
- Coach suggestions can be dismissed with "not now"

---

# PART 11: ACCESSIBILITY CONSIDERATIONS

## 11.1 Visual Accessibility

- **Minimum touch targets**: 44×44 points
- **Color contrast**: WCAG AA compliant (4.5:1 minimum)
- **Color-blind friendly**: Never rely solely on color
- **Status indicators**: Always pair with icons (✓ ⚠️ ❌)
- **Font scaling**: Support up to 200% text size

## 11.2 Screen Reader Support

- All cards have meaningful labels
- Charts have text alternatives
- Progress bars announce percentages
- Actions are clearly described

## 11.3 Reduced Motion

- Option to disable card animations
- Transitions respect system preference
- Loading states use opacity instead of motion

---

# PART 12: SUMMARY & NEXT STEPS

## 12.1 Feature Coverage Verification

| Category | Total Features | Mapped | Coverage |
|----------|---------------|--------|----------|
| Data Visualization | 18 | 18 | 100% ✓ |
| Anomalies & Insights | 15 | 15 | 100% ✓ |
| Budget Management | 12 | 12 | 100% ✓ |
| Financial Health | 10 | 10 | 100% ✓ |
| AI Prompts | 8 | 8 | 100% ✓ |
| Setup & Config | 7 | 7 | 100% ✓ |
| Platform Features | 29 | 29 | 100% ✓ |
| **TOTAL** | **99** | **99** | **100% ✓** |

## 12.2 Design Principles Applied

✅ **Thumb-zone optimization** - Critical actions in lower 60%  
✅ **Progressive disclosure** - Summary first, details on tap  
✅ **Visual hierarchy** - Clear information priority  
✅ **Cognitive load reduction** - Max 5-7 items visible  
✅ **Single responsibility cards** - One insight per card  
✅ **Consistent interactions** - Predictable swipe/tap behavior  
✅ **Accessibility compliance** - WCAG AA standards  
✅ **Platform features isolated** - Financial focus maintained  

## 12.3 Next Steps

1. **Visual Design**: Create high-fidelity mockups based on this specification
2. **Prototype**: Build interactive prototype for user testing
3. **Component Library**: Develop reusable card components
4. **Implementation**: Begin development with P0 features
5. **User Testing**: Validate card layouts with target users

---

**Document Status:** Complete  
**Features Mapped:** 99/99 (100%)  
**Ready For:** UI/UX Design Phase

*End of Document*
