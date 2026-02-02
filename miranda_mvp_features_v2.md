# SPACE MONEY: MVP FEATURES SPECIFICATION v2
## Complete Feature Inventory - Platform + Financial Intelligence

**Document Version:** 2.0  
**Last Updated:** February 2026  
**Status:** MVP Scope Finalized - Ready for UI/UX Design & Development  
**Scope:** ALL features for MVP launch (Platform + Financial Intelligence)

---

## EXECUTIVE SUMMARY

This document consolidates ALL Space Money MVP features into a single comprehensive specification:

| Feature Category | MVP Features | Priority Breakdown |
|------------------|-------------|--------------------|
| **Platform Features** | 18 | P0: 5 • P1: 9 • P2: 4 |
| **Financial App Features** | 11 | P0: 4 • P1: 6 • P2: 1 |
| **Data Visualization** | 18 | P0: 8 • P1: 6 • P2: 2 • Future: 2 |
| **Anomalies & Insights** | 15 | P0: 5 • P1: 7 • P2: 2 • Future: 1 |
| **Budget Management** | 12 | P0: 4 • P1: 5 • P2: 2 • Future: 1 |
| **Financial Health** | 10 | P0: 3 • P1: 4 • P2: 2 • Future: 1 |
| **AI Prompts & Guidance** | 8 | P0: 0 • P1: 2 • P2: 1 • Future: 5 |
| **Setup & Configuration** | 7 | P0: 3 • P1: 3 • P2: 1 • Future: 0 |
| **TOTAL** | **99** | **P0: 32 • P1: 42 • P2: 15 • Future: 10** |

**MVP Launch Scope:** 89 features (P0 + P1 + P2)

---

# PART 1: PLATFORM FEATURES

*Purpose: Core mobile app functionality, user experience, and platform capabilities*

---

## 1.1 DISPLAY & APPEARANCE

### Feature P1.1: Dark Mode / Light Mode / Auto ✅ MVP
- **Priority:** P0 - Critical
- **Feature ID:** PLAT-001
- **User Control:** Settings → Display & Appearance → Theme
- **Options:** Light / Dark / Auto (follow system)
- **Implementation:**
  - Apply theme across entire app
  - Persist user preference
  - Smooth transition animation between modes
- **Screens Affected:** All screens
- **Benchmark:** 95% of competitors offer this

---

## 1.2 SECURITY

### Feature P1.2: App Lock / Auto-Lock After Inactivity ✅ MVP
- **Priority:** P0 - Critical
- **Feature ID:** PLAT-002
- **User Control:** Settings → Security → Auto-Lock
- **Options:** Immediately / 1 min / 5 min / 15 min / Never
- **Implementation:**
  - Track last interaction timestamp
  - Trigger lock screen on timeout
  - Require authentication to unlock
  - Works with PIN/biometric (when implemented)
- **Screens Affected:** All screens (global security layer)
- **Benchmark:** 85% of competitors offer this

---

## 1.3 NOTIFICATIONS

### Feature P1.3: Granular Notification Controls (Per Type) ✅ MVP
- **Priority:** P0 - Critical
- **Feature ID:** PLAT-003
- **User Control:** Settings → Notifications → Notification Types
- **Implementation:**
  - Individual toggles for each notification type:
    - ✅ Budget alerts
    - ✅ Bill reminders
    - ✅ Anomaly detection
    - ✅ Weekly summary
    - ✅ Subscription renewals
    - ✅ Goal milestones
  - Save preferences per notification rule
- **Screens Affected:** Settings, Notifications
- **Benchmark:** 90% of competitors offer granular controls

### Feature P1.4: Notification Badges on App Icon ✅ MVP
- **Priority:** P1 - High
- **Feature ID:** PLAT-004
- **User Control:** Settings → Notifications → Show Badge Count
- **Implementation:**
  - Badge shows count of: Unread anomalies + Upcoming bills (within 3 days)
  - Update badge when notifications received
  - Clear badge when notifications viewed
  - Platform: iOS (native), Android (via Notification channels)
- **Screens Affected:** App icon only
- **Benchmark:** 80% of competitors support this

### Feature P1.5: In-App Notification Center ✅ MVP
- **Priority:** P0 - Critical
- **Feature ID:** PLAT-005
- **User Control:** Main Navigation → Notifications Tab
- **Implementation:**
  - List all past notifications (read/unread)
  - Swipe actions: Mark read, Delete
  - Filter: All / Unread / Alerts / Reminders
  - Show timestamp (relative: "2 hours ago")
  - Deep link to relevant screen
- **Screens Affected:** Notifications screen (new)
- **Benchmark:** 75% have notification center

### Feature P1.6: Quiet Hours / Time Preferences ✅ MVP
- **Priority:** P1 - High
- **Feature ID:** PLAT-006
- **User Control:** Settings → Notifications → Quiet Hours
- **Implementation:**
  - Start time / End time picker (e.g., 9 PM - 9 AM)
  - Days of week selector (can exclude weekends)
  - Suppress push notifications during quiet hours
  - Still show in notification center (not blocking, just not pushing)
- **Screens Affected:** Settings
- **Benchmark:** Essential for user satisfaction

---

## 1.4 PREFERENCES

### Feature P1.7: Default Screen on App Launch ✅ MVP
- **Priority:** P2 - Medium
- **Feature ID:** PLAT-007
- **User Control:** Settings → App Behavior → Default Screen
- **Options:** Dashboard / Budgets / Transactions / Health / Notifications
- **Implementation:**
  - Save user preference
  - Navigate to selected screen on app launch
  - Override with deep link if notification tapped
- **Screens Affected:** App launch flow
- **Benchmark:** 40% of competitors offer this

---

## 1.5 WIDGETS

### Feature P1.8: Dashboard Widget (Small - 2x2) ✅ MVP
- **Priority:** P1 - High
- **Feature ID:** PLAT-008
- **Widget Size:** Small (2x2 grid)
- **Content:**
  ```
  ┌─────────────────────┐
  │  Space Money        │
  │                     │
  │  Safe to Spend      │
  │  AED 2,450          │
  │                     │
  │  Updated 2h ago     │
  └─────────────────────┘
  ```
- **Update Frequency:** Every hour (when data syncs)
- **Tap Action:** Opens Dashboard screen
- **Platforms:** iOS 14+, Android 12+
- **Benchmark:** 65% offer widgets

### Feature P1.9: Budget Widget (Medium - 4x2) ✅ MVP
- **Priority:** P1 - High
- **Feature ID:** PLAT-009
- **Widget Size:** Medium (4x2 grid)
- **Content:**
  ```
  ┌───────────────────────────┐
  │  Space Money              │
  │                           │
  │  Groceries    [████░░] 80%│
  │  Dining Out   [███░░░] 60%│
  │  Transport    [██░░░░] 40%│
  │                           │
  │  Tap to view all →        │
  └───────────────────────────┘
  ```
- **Update Frequency:** Every hour
- **Tap Action:** Opens Budgets screen
- **Data Source:** budget_performance table (top 3 by utilization)
- **Benchmark:** High engagement driver

### Feature P1.10: Bills Widget (Large - 4x4) ✅ MVP
- **Priority:** P1 - High
- **Feature ID:** PLAT-010
- **Widget Size:** Large (4x4 grid)
- **Content:**
  ```
  ┌────────────────────────────────┐
  │  Space Money - Upcoming Bills  │
  │                                │
  │  📱 Mobile Plan    AED 200     │
  │     Due in 3 days              │
  │                                │
  │  💡 DEWA          AED 450      │
  │     Due in 5 days              │
  │                                │
  │  🏠 Rent          AED 6,000    │
  │     Due in 12 days             │
  │                                │
  │  View all bills →              │
  └────────────────────────────────┘
  ```
- **Update Frequency:** Daily at 6 AM
- **Tap Action:** Opens Bills screen
- **Data Source:** Upcoming bills from dashboard_metrics or dedicated bills table
- **Benchmark:** Critical for bill payment reminders

---

## 1.6 QUICK ACTIONS

### Feature P1.11: 3D Touch / Long Press Menu (iOS) ✅ MVP
- **Priority:** P2 - Medium
- **Feature ID:** PLAT-011
- **Platform:** iOS (3D Touch on older devices, Haptic Touch on newer)
- **Menu Items:**
  ```
  Long-press Space Money icon:
  ┌──────────────────────────┐
  │  Quick Add Transaction   │
  │  View Budgets            │
  │  Check Safe-to-Spend     │
  │  View Upcoming Bills     │
  └──────────────────────────┘
  ```
- **Implementation:**
  - Register app shortcuts in Info.plist
  - Handle shortcut selection in AppDelegate
  - Navigate to appropriate screen
- **Benchmark:** 55% support this

---

## 1.7 INTERACTIONS

### Feature P1.12: Haptic Feedback (Tactile Vibrations) ✅ MVP
- **Priority:** P1 - High
- **Feature ID:** PLAT-012
- **Platform:** iOS (native), Android (via Vibrator API)
- **Haptic Triggers:**
  - **Light tap:** Tab switching, navigation
  - **Medium tap:** Button press, toggle switch
  - **Success pattern:** Budget created, goal milestone reached
  - **Warning pattern:** Budget exceeded, approaching limit
  - **Error pattern:** Failed sync, invalid input
- **User Control:** Settings → Accessibility → Haptic Feedback (toggle)
- **Implementation:**
  - Use UIImpactFeedbackGenerator (iOS)
  - Use HapticFeedback (React Native)
- **Benchmark:** 70% implement this - creates premium feel

### Feature P1.13: Pull-to-Refresh (Manual Sync) ✅ MVP
- **Priority:** P0 - Critical
- **Feature ID:** PLAT-013
- **Available On:** Dashboard, Budgets, Transactions, Anomalies, Health
- **Visual:**
  - Pull down gesture reveals spinner
  - "Syncing..." text
  - Animated checkmark on success
- **Haptic:** Light tap when refresh triggered
- **Success Message:** "Updated just now"
- **Error Handling:** Show error banner if sync fails
- **Benchmark:** 95% support this

### Feature P1.14: Swipe Gestures ✅ MVP
- **Priority:** P1 - High
- **Feature ID:** PLAT-014
- **Implementation Per Screen:**
  - **Notifications list:**
    - Swipe left → Delete
    - Swipe right → Mark as read
  - **Transactions list:**
    - Swipe left → Categorize
    - Swipe right → Edit
  - **Budget list:**
    - Swipe left → Edit
    - Swipe right → View details
- **Visual:** Reveal colored action buttons (red=delete, blue=edit, green=mark read)
- **Haptic:** Medium tap when action performed
- **Benchmark:** 85% support this

---

## 1.8 ACCESSIBILITY

### Feature P1.15: Dynamic Type (Respects System Font Size) ✅ MVP
- **Priority:** P1 - High
- **Feature ID:** PLAT-015
- **Platform:** iOS (native), Android (via accessibility settings)
- **Implementation:**
  - Use scalable font sizes (sp on Android, Dynamic Type on iOS)
  - All text elements scale proportionally
  - Maintain readability at all sizes (test at 200% scale)
  - Adjust layout to accommodate larger text
- **User Control:** System settings (not in-app)
- **Benchmark:** 80% support this - accessibility compliance

---

## 1.9 SEARCH & FILTERS

### Feature P1.16: Global Search ✅ MVP
- **Priority:** P0 - Critical
- **Feature ID:** PLAT-016
- **Location:** Search bar at top of Transactions screen
- **Search Scope:**
  - Merchant name ("Starbucks")
  - Amount ("AED 50", "50")
  - Category ("Dining Out")
  - Date ("January", "Jan 15")
  - Description/Notes keywords
- **Results:** Filtered transaction list
- **Visual:** Highlight search terms in yellow
- **Performance:** Live search (debounced after 300ms typing)
- **Benchmark:** 85% have search

### Feature P1.17: Advanced Filters (Multi-Parameter) ✅ MVP
- **Priority:** P1 - High
- **Feature ID:** PLAT-017
- **Location:** Transactions → Filter icon
- **Filter Panel:**
  ```
  ┌────────────────────────────┐
  │  Date Range                │
  │  [Last 30 days ▼]          │
  │                            │
  │  Categories                │
  │  ☑ Dining Out              │
  │  ☑ Groceries               │
  │  ☐ Transport               │
  │                            │
  │  Amount Range              │
  │  AED [0] to [500]          │
  │                            │
  │  Accounts                  │
  │  ☑ Bank Account            │
  │  ☑ Credit Card             │
  │                            │
  │  [Clear] [Apply Filter]    │
  └────────────────────────────┘
  ```
- **Active Filters:** Show as chips - "Dining Out ✕" "AED 0-500 ✕"
- **Persistence:** Remember last filter until cleared
- **Benchmark:** 60% offer advanced filters

### Feature P1.18: Saved Filters (Quick Access) ✅ MVP
- **Priority:** P2 - Medium
- **Feature ID:** PLAT-018
- **Implementation:**
  - Create filter → Save as → Name it
  - Quick access: Transactions → Saved Filters dropdown
- **Pre-Built Filters:**
  - All Transactions
  - Large Expenses (>AED 500)
  - This Week
  - This Month
  - Last Month
- **User-Created Filters:**
  - "Coffee Purchases" (Merchant contains "Starbucks", "Costa", "Caribou")
  - "Dining Out (No Coffee)" (Category = Dining, exclude coffee merchants)
- **Limit:** Max 10 saved filters per user
- **Benchmark:** 30% offer this

---

# PART 2: FINANCIAL APP FEATURES

*Purpose: Core financial management capabilities specific to personal finance apps*

---

## 2.1 TRANSACTIONS

### Feature F2.1: Transaction Editing ✅ MVP
- **Priority:** P1 - High
- **Feature ID:** FIN-001
- **Access:** Tap transaction → Edit button
- **Editable Fields:**
  - Amount
  - Category
  - Merchant name
  - Date
  - Notes
  - Account
- **Edit Tracking:**
  - Show "Edited" badge on transaction
  - Log: Original amount → Edited amount
- **Validation:**
  - Amount must be > 0
  - Date cannot be future
  - Category required
- **Benchmark:** 100% offer this

---

## 2.2 BUDGET TEMPLATES & SETUP

### Feature F2.2: Budget Templates (50/30/20 Rule, Zero-Based, etc.) ✅ MVP
- **Priority:** P0 - Critical
- **Feature ID:** FIN-002
- **Location:** Create Budget → Use Template
- **Templates:**
  1. **50/30/20 Rule**
     - 50% Needs (Groceries, Rent, Utilities, Transport)
     - 30% Wants (Dining, Entertainment, Shopping)
     - 20% Savings (Emergency Fund, Goals)
  2. **Zero-Based Budget**
     - Every AED allocated to a category
     - Income - Expenses = 0
  3. **Envelope Method**
     - Fixed amount per category
     - No overspending allowed
  4. **Conservative (60/20/20)**
     - 60% Needs, 20% Wants, 20% Savings
  5. **Aggressive Saver (40/20/40)**
     - 40% Needs, 20% Wants, 40% Savings
- **Auto-Adjustment:** Based on user's income (from dashboard_metrics)
- **Customization:** User can adjust percentages after applying template
- **Benchmark:** 55% offer templates

### Feature F2.3: Budget Rollover (Unused Funds Carry Forward) ✅ MVP
- **Priority:** P1 - High
- **Feature ID:** FIN-003
- **User Control:** Budget Settings → Enable Rollover (toggle per budget)
- **Logic:**
  ```
  Month 1:
  - Budget: AED 1,000 (Dining Out)
  - Actual Spend: AED 800
  - Rollover: AED 200
  
  Month 2:
  - Budget: AED 1,000 + AED 200 (rollover) = AED 1,200
  - Show badge: "+AED 200 from last month"
  ```
- **Cap:** Maximum 2x original budget (prevent infinite accumulation)
- **Visual:** Green badge showing rollover amount
- **Benchmark:** 50% offer this

---

## 2.3 GOALS & MILESTONES

### Feature F2.4: Goal Progress Milestones (Customizable) ✅ MVP
- **Priority:** P1 - High
- **Feature ID:** FIN-004
- **Default Milestones:** 25%, 50%, 75%, 100%
- **User Customization:**
  - Settings → Goals → Milestone Percentages
  - Add/remove custom milestones (e.g., 10%, 30%, 90%)
  - Max 8 milestones per goal
- **Celebrations:**
  - **25%:** Notification + confetti animation (small)
  - **50%:** Notification + confetti animation (medium) + achievement badge
  - **75%:** Notification + encouragement message
  - **100%:** Full-screen celebration + achievement badge + social share option
- **Example:**
  ```
  Goal: Save AED 10,000 for vacation
  
  Milestones:
  ✅ 25% - AED 2,500 saved (Confetti: 🎉)
  ✅ 50% - AED 5,000 saved (Confetti: 🎊 + "Halfway there!")
  ⏳ 75% - AED 7,500 saved
  ⏳ 100% - AED 10,000 saved (Full celebration: 🎆)
  ```
- **Notification Timing:** Immediate when milestone crossed
- **In-App Display:** Progress bar with milestone markers
- **Benchmark:** 60% offer milestones, few allow customization

---

## 2.4 INSIGHTS & TRENDS

### Feature F2.5: Spending Trends Chart (Line Graph) ✅ MVP
- **Priority:** P0 - Critical
- **Feature ID:** FIN-005
- **Location:** Dashboard → Spending Trends
- **Chart Type:** Line graph (multi-line)
- **Time Period:** Last 6 months (default), adjustable to 3/12 months
- **Data:**
  - X-axis: Months (Sep, Oct, Nov, Dec, Jan, Feb)
  - Y-axis: Amount (AED)
  - Lines: Needs (green), Wants (blue), Savings (orange)
- **Interactions:**
  - Tap month → Drill down to that month's details
  - Pinch to zoom in/out
  - Swipe left/right to navigate months
- **Data Source:** dashboard_metrics table (historical snapshots)
- **Benchmark:** 90% offer charts

### Feature F2.6: Category Comparison (This Month vs Last) ✅ MVP
- **Priority:** P1 - High
- **Feature ID:** FIN-006
- **Location:** Dashboard → Category Comparison
- **Display:**
  ```
  ┌────────────────────────────────────────┐
  │  Dining Out                            │
  │  This month: AED 1,200 ▲ +20%         │
  │  Last month: AED 1,000                 │
  │  [████████████████████] 100%           │
  │  [████████████████░░░░]  83%           │
  │                                        │
  │  Groceries                             │
  │  This month: AED 800 ▼ -10%           │
  │  Last month: AED 890                   │
  │  [████████████████░░░░]  83%           │
  │  [████████████████████] 100%           │
  └────────────────────────────────────────┘
  ```
- **Color Coding:**
  - Red (increase): ▲ +X%
  - Yellow (decrease): ▼ -X%
  - Gray (stable): ≈ ±5%
- **Sorting:** By variance (largest changes first)
- **Benchmark:** 70% offer this

### Feature F2.7: Top Merchants Report ✅ MVP
- **Priority:** P1 - High
- **Feature ID:** FIN-007
- **Location:** Insights → Top Merchants
- **Display:**
  ```
  ┌────────────────────────────────────────┐
  │  Top Merchants (This Month)            │
  │                                        │
  │  1. Carrefour                          │
  │     AED 3,200 • 24 visits              │
  │     [████████████████████░░] 15%       │
  │                                        │
  │  2. Starbucks                          │
  │     AED 840 • 28 visits                │
  │     [██████░░░░░░░░░░░░░░] 4%         │
  │                                        │
  │  3. Uber                               │
  │     AED 650 • 42 trips                 │
  │     [█████░░░░░░░░░░░░░░░] 3%         │
  └────────────────────────────────────────┘
  ```
- **Tap Merchant:** View all transactions from that merchant
- **Filter Options:** This Week / This Month / Last 30 Days / All Time
- **Data Source:** Aggregate from transactions, group by merchant_normalized
- **Benchmark:** 60% offer this

### Feature F2.8: Spending Heatmap (When You Spend Most) ✅ MVP ⭐ KEY FEATURE
- **Priority:** P2 - Medium
- **Feature ID:** FIN-008
- **Location:** Insights → Spending Patterns
- **Display:**
  ```
  ┌────────────────────────────────────────┐
  │  When You Spend Most                   │
  │                                        │
  │         Mon Tue Wed Thu Fri Sat Sun    │
  │  Morning ●   ●   ●   ●   ●   ○   ○    │
  │  Afternoon○  ○   ○   ○   ○   ●   ●    │
  │  Evening ●   ●   ●   ●   ●●  ●●  ●    │
  │  Night   ○   ○   ○   ○   ●   ●   ●    │
  │                                        │
  │  ● = Heavy   ○ = Light                 │
  └────────────────────────────────────────┘
  ```
- **Time Buckets:**
  - Morning: 6 AM - 12 PM
  - Afternoon: 12 PM - 6 PM
  - Evening: 6 PM - 10 PM
  - Night: 10 PM - 6 AM
- **Calculation:** Sum transactions per time bucket per day
- **Insight:** "You spend most on Friday evenings (AED 450 avg)"
- **Data Source:** Transactions table, group by day_of_week and hour
- **Benchmark:** 25% offer this - **DIFFERENTIATOR**
- **Card Stream Location:** Insights Tab → Card I4: Spending Heatmap

---

## 2.5 SMART REMINDERS

### Feature F2.9: Bill Due Date Reminders ✅ MVP
- **Priority:** P0 - Critical
- **Feature ID:** FIN-009
- **Reminder Schedule:**
  - **7 days before:** "Upcoming: DEWA bill AED 450 due in 7 days"
  - **3 days before:** "Due soon: DEWA bill in 3 days"
  - **1 day before:** "Due tomorrow: DEWA bill AED 450"
  - **Day of:** "Due today: DEWA bill AED 450"
- **User Control:**
  - Settings → Notifications → Bill Reminders (toggle)
  - Per-bill: Enable/disable reminders
  - Customize: 7/3/1 day timing adjustable
- **Mark as Paid:** Stop reminders when bill paid
- **Data Source:** Bills table with due_date field
- **Benchmark:** 80% offer this

### Feature F2.10: Subscription Cancellation Reminders ✅ MVP
- **Priority:** P1 - High
- **Feature ID:** FIN-010
- **Detection:** Subscriptions marked "Can be cancelled" or "Nice-to-have"
- **Trigger:** 14 days before renewal if unused in last 30 days
- **Notification:**
  ```
  "You haven't used Netflix in 2 months.
  Renewal in 14 days (AED 56).
  
  [Cancel for me] [Cancel myself] [Keep]"
  ```
- **Actions:**
  - Cancel for me → Concierge service
  - Cancel myself → Step-by-step instructions
  - Keep → Snooze for 90 days
- **Usage Tracking:**
  - Manual: User marks last used date
  - Future: API integration with subscription services
- **Data Source:** subscriptions table with last_used_date
- **Benchmark:** 50% detect subscriptions, few offer cancellation help

---

## 2.6 AUTOMATION

### Feature F2.11: Transaction Rules (Auto-Categorization) ✅ MVP
- **Priority:** P1 - High
- **Feature ID:** FIN-011
- **Location:** Settings → Transaction Rules → Add Rule
- **Rule Builder:**
  ```
  ┌────────────────────────────────────────┐
  │  If                                    │
  │  [Merchant name ▼]                     │
  │  [contains ▼]                          │
  │  [Starbucks]                           │
  │                                        │
  │  Then                                  │
  │  [Categorize as ▼] [Dining Out ▼]     │
  │  [Add tag ▼] [Coffee]                  │
  │                                        │
  │  Apply to:                             │
  │  ☑ Future transactions                 │
  │  ☐ Past transactions (retroactive)     │
  │                                        │
  │  [Cancel]  [Save Rule]                 │
  └────────────────────────────────────────┘
  ```
- **Conditions:**
  - Merchant name: contains / equals / starts with / ends with
  - Amount: greater than / less than / equals / between
  - Description: contains keywords
- **Actions:**
  - Categorize as [category]
  - Add tag [tag name]
  - Set merchant [standardized name]
- **Limit:** Max 20 rules per user
- **Priority:** Rules execute in order, first match wins
- **Visual:** Show "Auto" badge on auto-categorized transactions
- **Benchmark:** 55% offer this

---

# PART 3: FINANCIAL INTELLIGENCE - DATA VISUALIZATION

*Purpose: Transform raw transaction data into clear, actionable visual insights*

---

## 3.1 PRIMARY DASHBOARD METRICS

### Feature DV3.1: NEEDS/WANTS/SAVINGS Breakdown ✅ MVP
- **Priority:** P0
- **Feature ID:** VIZ-001
- **Description:** Three-bucket categorization showing master category allocation as percentages and AED amounts
- **Data Source:** `dashboard_metrics.master_category_totals`
- **User Value:** Instant clarity on spending priorities vs savings
- **Display:** Donut chart + percentage breakdown
- **Targets:** 50-60% Needs, 20-30% Wants, 20-30% Savings
- **Card Stream Location:** Home Tab → Card 1: Status Hero

### Feature DV3.2: Safe-to-Spend Amount ✅ MVP
- **Priority:** P0
- **Feature ID:** VIZ-002
- **Description:** Dynamic calculation of available spending money after bills, goals, and savings
- **Formula:** `(Income - Bills Due - Goal Contributions - Committed Savings) / Remaining Days`
- **Data Source:** `dashboard_metrics.safe_to_spend_daily`
- **User Value:** Know exactly how much can be spent today without derailing financial plans
- **Display:** Large prominent number with "per day" qualifier
- **Card Stream Location:** Home Tab → Card 1: Status Hero (Primary Number)

### Feature DV3.3: Current Month Spend Total ✅ MVP
- **Priority:** P0
- **Feature ID:** VIZ-003
- **Description:** Total spending for current calendar month
- **Data Source:** `dashboard_metrics.current_month_total`
- **User Value:** Track overall spending magnitude
- **Display:** Large number with comparison to last month
- **Card Stream Location:** Home Tab → Card 1: Status Hero

### Feature DV3.4: Income vs Expense Ratio ✅ MVP
- **Priority:** P1
- **Feature ID:** VIZ-004
- **Description:** Monthly income minus total expenses, shown as ratio or difference
- **Data Source:** `dashboard_metrics.income_expense_gap`
- **User Value:** See if living within means
- **Display:** Bar comparison or simple +/- number with color coding
- **Card Stream Location:** Home Tab → Card 1: Status Hero

### Feature DV3.5: Month-Over-Month Comparison ✅ MVP
- **Priority:** P1
- **Feature ID:** VIZ-005
- **Description:** Current month spending vs same date last month
- **Data Source:** `dashboard_metrics.mom_variance`
- **User Value:** Understand if trending up or down
- **Display:** Percentage change with up/down arrow
- **Card Stream Location:** Home Tab → Card 1: Status Hero

### Feature DV3.6: Top 3 Spending Categories ✅ MVP
- **Priority:** P1
- **Feature ID:** VIZ-006
- **Description:** Highest spending categories this month with amounts
- **Data Source:** `dashboard_metrics.top_categories`
- **User Value:** Immediately see where money is going
- **Display:** Horizontal bar chart or card stack
- **Card Stream Location:** Home Tab → Card 3: Top Spending

---

## 3.2 CATEGORY-LEVEL VISUALIZATION

### Feature DV3.7: Category Spending Breakdown ✅ MVP
- **Priority:** P0
- **Feature ID:** VIZ-007
- **Description:** Complete list of spending categories with amounts and percentages
- **Data Source:** `dashboard_metrics.category_breakdown`
- **User Value:** Detailed view of spending allocation
- **Display:** List with progress bars showing % of total
- **Card Stream Location:** Insights Tab → Card I2: Category Deep Dive

### Feature DV3.8: Category Trend Lines (6-Month) ✅ MVP
- **Priority:** P1
- **Feature ID:** VIZ-008
- **Description:** Line graph showing category spending over last 6 months
- **Data Source:** `dashboard_metrics.category_historical`
- **User Value:** Identify increasing/decreasing patterns
- **Display:** Multi-line chart with color coding per category
- **Card Stream Location:** Insights Tab → Card I1: Cash Flow Analysis

### Feature DV3.9: Category Comparison (This Month vs Last) ✅ MVP
- **Priority:** P0
- **Feature ID:** VIZ-009
- **Description:** Side-by-side bars showing current vs previous month per category
- **Data Source:** `dashboard_metrics.category_mom_comparison`
- **User Value:** Spot category-level increases/decreases quickly
- **Display:** Grouped bar chart with red (increase) / green (decrease) indicators
- **Card Stream Location:** Insights Tab → Card I2: Category Deep Dive

### Feature DV3.10: Subcategory Drill-Down ✅ MVP
- **Priority:** P1
- **Feature ID:** VIZ-010
- **Description:** Tap category to see subcategory breakdown (e.g., Dining → Coffee, Restaurants, Takeout)
- **Data Source:** `transactions.categorized_transactions` grouped by subcategory
- **User Value:** Deeper granularity on spending habits
- **Display:** List with nested hierarchy
- **Card Stream Location:** Insights Tab → Category expansion interaction

---

## 3.3 MERCHANT ANALYSIS

### Feature DV3.11: Top Merchants Report ✅ MVP
- **Priority:** P1
- **Feature ID:** VIZ-011
- **Description:** List of merchants with highest total spending
- **Data Source:** `transactions` grouped by `merchant_normalized`
- **User Value:** See which businesses receive most money
- **Display:** Ranked list with merchant name, total spend, visit count, % of category
- **Card Stream Location:** Insights Tab → Card I3: Merchant Intelligence

### Feature DV3.12: Merchant Frequency Analysis
- **Priority:** P2
- **Feature ID:** VIZ-012
- **Description:** Show visit frequency per merchant (daily, weekly, monthly)
- **Data Source:** `transactions` with visit count and average days between visits
- **User Value:** Identify habitual spending patterns
- **Display:** List with frequency labels (e.g., "3x per week")
- **Card Stream Location:** Insights Tab → Card I3: Merchant Intelligence

### Feature DV3.13: New Merchant Detection
- **Priority:** P2
- **Feature ID:** VIZ-013
- **Description:** Highlight merchants seen for first time this month
- **Data Source:** `transactions.first_seen_date`
- **User Value:** Track expansion of spending habits
- **Display:** Badge on merchant indicating "New"
- **Card Stream Location:** Insights Tab → Merchant list badge

---

## 3.4 TIME-BASED ANALYSIS

### Feature DV3.14: Spending Heatmap (Day/Time) ✅ MVP ⭐ KEY FEATURE
- **Priority:** P2
- **Feature ID:** VIZ-014
- **Description:** Grid showing when spending occurs (day of week x time of day)
- **Data Source:** `transactions` grouped by `day_of_week`, `hour`
- **User Value:** Identify emotional or habitual spending windows
- **Display:** Heat map with color intensity representing spend amount
- **Time Buckets:**
  - Morning: 6 AM - 12 PM
  - Afternoon: 12 PM - 6 PM
  - Evening: 6 PM - 10 PM
  - Night: 10 PM - 6 AM
- **Insight:** "You spend most on Friday evenings (AED 450 avg)"
- **Card Stream Location:** Insights Tab → Card I4: Spending Heatmap
- **Benchmark:** 25% offer this - **DIFFERENTIATOR**

### Feature DV3.15: Weekly Spending Pattern ✅ MVP
- **Priority:** P1
- **Feature ID:** VIZ-015
- **Description:** Bar chart showing spending by day of week
- **Data Source:** `transactions` grouped by `day_of_week`
- **User Value:** See if weekend spending is excessive
- **Display:** 7-bar chart (Mon-Sun)
- **Card Stream Location:** Insights Tab → Card I4: Spending Heatmap

### Feature DV3.16: Spending Velocity Trend ✅ MVP
- **Priority:** P1
- **Feature ID:** VIZ-016
- **Description:** Rate of spending (AED per day) over time
- **Data Source:** `dashboard_metrics.daily_spend_rate`
- **User Value:** See if spending pace is accelerating
- **Display:** Line chart showing daily average over time
- **Card Stream Location:** Home Tab → Card 4: Spending Trend + Projection

---

## 3.5 TRANSACTION VIEWS

### Feature DV3.17: Transaction List (Chronological) ✅ MVP
- **Priority:** P0
- **Feature ID:** VIZ-017
- **Description:** Scrollable list of all transactions, newest first
- **Data Source:** `transactions.categorized_transactions`
- **User Value:** Review individual purchases
- **Display:** List with date, merchant, category, amount
- **Card Stream Location:** Insights Tab → Card I6: Transaction List

### Feature DV3.18: Transaction List (By Category) ✅ MVP
- **Priority:** P1
- **Feature ID:** VIZ-018
- **Description:** Group transactions by category for focused review
- **Data Source:** `transactions.categorized_transactions` grouped by category
- **User Value:** Review all purchases in specific category
- **Display:** Grouped list with collapsible sections
- **Card Stream Location:** Insights Tab → Category drill-down

### Feature DV3.19: Uncategorized Transaction View ✅ MVP
- **Priority:** P1
- **Feature ID:** VIZ-019
- **Description:** List of transactions not yet assigned to category
- **Data Source:** `transactions.categorized_transactions WHERE category_id IS NULL`
- **User Value:** Quickly complete categorization
- **Display:** Prominent list with quick-assign buttons
- **Card Stream Location:** Insights Tab → Card I6: Transaction List (Uncategorized filter)

---

# PART 4: FINANCIAL INTELLIGENCE - ANOMALIES & INSIGHTS

*Purpose: Automatically detect patterns, outliers, and risks requiring attention*

---

## 4.1 EXPENSE LEAK DETECTION

### Feature AN4.1: Small Leak Alert ✅ MVP
- **Priority:** P0
- **Feature ID:** ANO-001
- **Description:** Detect patterns of small frequent purchases (<AED 40) that add up
- **Trigger:** >10 transactions <AED 40 in 7 days AND total >15% of category budget
- **Data Source:** `anomaly_outliers.small_leak_pattern`
- **User Value:** Awareness of "death by a thousand cuts" spending
- **Notification:** "Coffee purchases: AED 456 in 7 days (12 visits)"
- **Card Stream Location:** Home Tab → Card 6: Anomalies & Leaks

### Feature AN4.2: High-Frequency Merchant Alert ✅ MVP
- **Priority:** P1
- **Feature ID:** ANO-002
- **Description:** Flag merchants visited ≥8 times per month in non-essential categories
- **Trigger:** Visit count threshold + category type
- **Data Source:** `anomaly_outliers.merchant_frequency`
- **User Value:** Identify habitual spending that could be reduced
- **Notification:** "You visited Starbucks 14 times this month"
- **Card Stream Location:** Home Tab → Card 6: Anomalies & Leaks

### Feature AN4.3: Invisible Expense Detection ✅ MVP
- **Priority:** P1
- **Feature ID:** ANO-003
- **Description:** Flag when uncategorized transactions exceed 10% of total spend
- **Trigger:** Uncategorized percentage threshold
- **Data Source:** `dashboard_metrics.uncategorized_percentage`
- **User Value:** Complete the spending picture
- **Notification:** "8% of your spending is uncategorized (AED 680)"
- **Card Stream Location:** Home Tab → Card 6: Anomalies & Leaks

---

## 4.2 MERCHANT CONCENTRATION

### Feature AN4.4: Top Merchant Dominance ✅ MVP
- **Priority:** P1
- **Feature ID:** ANO-004
- **Description:** Alert when single merchant exceeds 30% of subcategory spend
- **Trigger:** Merchant spend / category spend >30%
- **Data Source:** `anomaly_outliers.merchant_concentration`
- **User Value:** Awareness of over-reliance on single vendor
- **Notification:** "Carrefour = 42% of your grocery spending"
- **Card Stream Location:** Insights Tab → Card I3: Merchant Intelligence

### Feature AN4.5: Merchant Diversity Score
- **Priority:** P2
- **Feature ID:** ANO-005
- **Description:** Calculate and display variety of merchants used per category
- **Calculation:** Unique merchant count relative to category size
- **Data Source:** `dashboard_metrics.merchant_diversity_index`
- **User Value:** Understand spending diversity
- **Display:** Score (1-10) with explanation

### Feature AN4.6: Three-Merchant Rule Alert ✅ MVP
- **Priority:** P1
- **Feature ID:** ANO-006
- **Description:** Flag when top 3 merchants account for >70% of category
- **Trigger:** Top 3 merchant sum / category total >70%
- **Data Source:** `anomaly_outliers.merchant_concentration_top3`
- **User Value:** Identify concentration risk
- **Notification:** "3 restaurants = 71% of dining spend"
- **Card Stream Location:** Insights Tab → Card I3: Merchant Intelligence

---

## 4.3 SPENDING PATTERN ANOMALIES

### Feature AN4.7: Category Spike Detection ✅ MVP
- **Priority:** P1
- **Feature ID:** ANO-007
- **Description:** Alert when category spending ≥30% higher than previous month
- **Trigger:** Month-over-month variance threshold
- **Data Source:** `anomaly_outliers.category_spike`
- **User Value:** Early warning of spending drift
- **Notification:** "Dining spending up 40% this month"
- **Card Stream Location:** Home Tab → Card 6: Anomalies & Leaks

### Feature AN4.8: Weekend Spending Pattern
- **Priority:** P2
- **Feature ID:** ANO-008
- **Description:** Compare weekend vs weekday spending
- **Trigger:** Weekend spend >40% higher than weekday average
- **Data Source:** `anomaly_outliers.weekend_overspend`
- **User Value:** Identify social/leisure spending issues
- **Notification:** "Weekend spending 55% higher than weekdays"
- **Card Stream Location:** Insights Tab → Card I4: Spending Heatmap

### Feature AN4.9: Emotional Spending Detection ✅ MVP
- **Priority:** P1
- **Feature ID:** ANO-009
- **Description:** Flag rapid-fire transaction clusters (3+ within 30 min)
- **Trigger:** Transaction count in time window + total amount threshold
- **Data Source:** `anomaly_outliers.emotional_spending_cluster`
- **User Value:** Awareness of impulsive spending episodes
- **Notification:** "3 purchases in 20 minutes (AED 280 total)"
- **Note:** Requires user opt-in for behavioral insights
- **Card Stream Location:** Home Tab → Card 6: Anomalies & Leaks

### Feature AN4.10: Late Night Spending Pattern
- **Priority:** P2
- **Feature ID:** ANO-010
- **Description:** Flag purchases between 10 PM - 2 AM as potential emotional spending
- **Trigger:** Time-of-day analysis
- **Data Source:** `transactions` with time analysis
- **User Value:** Identify stress/impulse spending windows
- **Display:** In spending heatmap with special highlight
- **Card Stream Location:** Insights Tab → Card I4: Spending Heatmap

### Feature AN4.11: Impulse Purchase Detection
- **Priority:** Future
- **Feature ID:** ANO-011
- **Description:** Flag purchases >AED 500 within 60 seconds of app open
- **Trigger:** Transaction timestamp vs app open timestamp
- **User Value:** Catch instant gratification purchases
- **Note:** Requires app usage tracking

---

## 4.4 CREDIT CARD RISKS

### Feature AN4.12: Credit Utilization Alerts ✅ MVP
- **Priority:** P0
- **Feature ID:** ANO-012
- **Description:** Alert at thresholds: 30%, 50%, 70%, 90% utilization
- **Calculation:** `(current_balance / credit_limit) * 100`
- **Data Source:** `financial_health_metrics.credit_utilization`
- **User Value:** Protect credit score, avoid over-leverage
- **Notification:** "Credit card 87% utilized ⚠️"
- **Card Stream Location:** Home Tab → Card 8: Financial Health

### Feature AN4.13: Interest Charges Tracking ✅ MVP
- **Priority:** P1
- **Feature ID:** ANO-013
- **Description:** Track and highlight interest charges incurred
- **Data Source:** `financial_health_metrics.interest_paid_monthly`
- **User Value:** See cost of carrying balances
- **Display:** "Interest paid this month: AED 340"
- **Card Stream Location:** Home Tab → Card 8: Financial Health

### Feature AN4.14: Late Fee Detection ✅ MVP
- **Priority:** P1
- **Feature ID:** ANO-014
- **Description:** Flag late fees incurred on credit accounts
- **Data Source:** `transactions` with fee categorization
- **User Value:** Awareness of avoidable fees
- **Notification:** "Late fee charged: AED 75"
- **Card Stream Location:** Home Tab → Card 2: Alert Banner

### Feature AN4.15: Minimum Payment Warning ✅ MVP
- **Priority:** P1
- **Feature ID:** ANO-015
- **Description:** Alert when user pays only minimum for 2+ consecutive months
- **Data Source:** `financial_health_metrics.payment_pattern`
- **User Value:** Awareness of debt accumulation pattern
- **Notification:** "2nd month of minimum payments - interest adding up"
- **Card Stream Location:** Home Tab → Card 8: Financial Health

### Feature AN4.16: Cash Advance Detection
- **Priority:** P2
- **Feature ID:** ANO-016
- **Description:** Flag cash advance transactions (high fees)
- **Data Source:** `transactions` with transaction type analysis
- **User Value:** Awareness of expensive cash access
- **Notification:** "Cash advance detected (AED 500 + AED 75 fee)"

---

# PART 5: FINANCIAL INTELLIGENCE - BUDGET MANAGEMENT

*Purpose: Enable flexible budget creation, tracking, alerts, and course-correction*

---

## 5.1 BUDGET CREATION & SETUP

### Feature BM5.1: Budget Templates (Multiple Options) ✅ MVP
- **Priority:** P0
- **Feature ID:** BUD-001
- **Description:** Pre-built budget frameworks users can apply instantly
- **Templates:**
  - 50/30/20 Rule (50% Needs, 30% Wants, 20% Savings)
  - Zero-Based Budget (every AED allocated)
  - Envelope Method (fixed per category, no overspend)
  - Conservative (60/20/20)
  - Aggressive Saver (40/20/40)
- **Data Source:** Template definitions with income-based auto-fill
- **User Value:** Easy start for budget beginners
- **Implementation:** Auto-adjust amounts based on user income
- **Card Stream Location:** Budgets Tab → Card B5: Budget Templates

### Feature BM5.2: Custom Budget Creation (From Scratch) ✅ MVP
- **Priority:** P0
- **Feature ID:** BUD-002
- **Description:** Build budget manually by setting amount per category
- **Flow:** Select category → Set amount → Set period (monthly/weekly) → Save
- **Data Source:** User inputs stored in `budgets` table
- **User Value:** Full control for advanced users
- **Validation:** Warn if total budgets exceed income
- **Card Stream Location:** Budgets Tab → Create Budget flow

### Feature BM5.3: Category Budget Assignment ✅ MVP
- **Priority:** P0
- **Feature ID:** BUD-003
- **Description:** Assign budget amounts to specific categories or subcategories
- **Granularity:** Master category, Primary category, or Subcategory level
- **Data Source:** `budgets` table with category linkage
- **User Value:** Targeted spending controls
- **Example:** "Dining Out: AED 1,000/month" or "Coffee: AED 200/month"
- **Card Stream Location:** Budgets Tab → Card B1: Budget Overview

### Feature BM5.4: Budget Period Selection ✅ MVP
- **Priority:** P1
- **Feature ID:** BUD-004
- **Description:** Choose budget timeframe: weekly, bi-weekly, monthly, quarterly
- **Data Source:** `budgets.period_type`
- **User Value:** Match budget to income cadence
- **Implementation:** Recalculate daily safe-to-spend based on period
- **Card Stream Location:** Budget creation settings

---

## 5.2 BUDGET TRACKING & MONITORING

### Feature BM5.5: Budget Progress Bars ✅ MVP
- **Priority:** P0
- **Feature ID:** BUD-005
- **Description:** Visual progress showing % of budget consumed
- **Display:** Color-coded bars (green <70%, yellow 70-90%, red >90%)
- **Data Source:** `budget_performance.utilization_percentage`
- **User Value:** At-a-glance budget status
- **Update:** Real-time after each transaction
- **Card Stream Location:** Home Tab → Card 5: Budget Status

### Feature BM5.6: Daily Safe-to-Spend per Budget ✅ MVP
- **Priority:** P0
- **Feature ID:** BUD-006
- **Description:** Calculate daily allowance within each budget
- **Formula:** `(Budget Amount - Current Spend) / Days Remaining`
- **Data Source:** `budget_performance.daily_safe_to_spend`
- **User Value:** Know exactly how much can be spent today per category
- **Display:** "AED 42/day remaining for Dining"
- **Card Stream Location:** Budgets Tab → Card B1: Budget Overview

### Feature BM5.7: Budget Utilization Percentage ✅ MVP
- **Priority:** P1
- **Feature ID:** BUD-007
- **Description:** Show percentage of budget consumed vs time elapsed
- **Calculation:** `(Spent / Budget) vs (Days Elapsed / Total Days)`
- **Data Source:** `budget_performance.utilization_vs_time`
- **User Value:** See if ahead or behind budget pace
- **Display:** "70% spent, 50% of month elapsed" → Warning
- **Card Stream Location:** Budgets Tab → Card B1: Budget Overview

### Feature BM5.8: Projected Month-End Total ✅ MVP
- **Priority:** P1
- **Feature ID:** BUD-008
- **Description:** Estimate end-of-month spending based on current pace
- **Formula:** `Current Spend / Days Elapsed * Total Days in Period`
- **Data Source:** `budget_performance.projected_total`
- **User Value:** Early warning of budget overrun
- **Display:** "On track to spend AED 1,450 (Budget: AED 1,200)"
- **Card Stream Location:** Home Tab → Card 4: Spending Trend + Projection

---

## 5.3 BUDGET ALERTS & NOTIFICATIONS

### Feature BM5.9: Budget Pace Warning (70% Rule) ✅ MVP
- **Priority:** P0
- **Feature ID:** BUD-009
- **Description:** Alert when 70% spent with 50%+ time remaining
- **Trigger:** Spending too fast relative to time remaining
- **Data Source:** `budget_performance` with pace calculation
- **User Value:** Mid-period course correction opportunity
- **Notification:** "Dining budget 70% used, 18 days left"
- **Card Stream Location:** Home Tab → Card 2: Alert Banner

### Feature BM5.10: Budget Exceeded Alert ✅ MVP
- **Priority:** P0
- **Feature ID:** BUD-010
- **Description:** Alert immediately when budget limit crossed
- **Trigger:** Current spend > budget amount
- **Data Source:** `budget_performance.alert_level = 'exceeded'`
- **User Value:** Immediate awareness of overspend
- **Notification:** "Dining budget exceeded by AED 45"
- **Card Stream Location:** Home Tab → Card 2: Alert Banner

### Feature BM5.11: Approaching Budget Limit (90%) ✅ MVP
- **Priority:** P1
- **Feature ID:** BUD-011
- **Description:** Alert when reaching 90% of budget
- **Trigger:** Utilization ≥90%
- **User Value:** Last chance to slow spending
- **Notification:** "Dining budget 90% used (AED 180 left)"
- **Card Stream Location:** Home Tab → Card 5: Budget Status

### Feature BM5.12: Budget Exhaustion Projection ✅ MVP
- **Priority:** P1
- **Feature ID:** BUD-012
- **Description:** Alert when projected to exhaust budget early
- **Trigger:** Projected total >110% of budget
- **User Value:** Proactive warning before exhaustion
- **Notification:** "At current pace, dining budget depleted by 22nd"
- **Card Stream Location:** Home Tab → Card 4: Spending Trend + Projection

---

## 5.4 BUDGET REPAIRS & ADJUSTMENTS

### Feature BM5.13: Budget Rollover ✅ MVP
- **Priority:** P1
- **Feature ID:** BUD-013
- **Description:** Carry unused budget to next period
- **Logic:** Unused amount added to next period's budget (cap at 2x original)
- **Data Source:** `budgets.rollover_enabled`, `budget_performance.rollover_amount`
- **User Value:** Reward underspending, avoid "use it or lose it" mentality
- **Display:** "+AED 200 from last month" badge
- **Card Stream Location:** Budgets Tab → Card B1: Budget Overview

### Feature BM5.14: Budget Reallocation ✅ MVP
- **Priority:** P1
- **Feature ID:** BUD-014
- **Description:** Move unused budget from one category to another
- **Flow:** Select source category → Select destination → Confirm amount
- **User Value:** Flexibility when plans change mid-month
- **Example:** Move AED 200 from "Entertainment" to "Groceries"
- **Card Stream Location:** Budgets Tab → Card B2: Budget Repair

### Feature BM5.15: Daily Pacing Plans
- **Priority:** P2
- **Feature ID:** BUD-015
- **Description:** Create reduced daily spend targets to repair overspending
- **Calculation:** `(Budget - Current Spend) / Remaining Days`
- **User Value:** Concrete action plan to get back on track
- **Display:** "Spend max AED 35/day for rest of month to stay on budget"
- **Card Stream Location:** Budgets Tab → Card B2: Budget Repair

### Feature BM5.16: Weekend Spending Caps
- **Priority:** Future
- **Feature ID:** BUD-016
- **Description:** Set separate limits for weekend spending in specific categories
- **Use Case:** Prevent social spending spikes
- **User Value:** Tactical control for high-risk periods

---

# PART 6: FINANCIAL INTELLIGENCE - FINANCIAL HEALTH CHECK

*Purpose: Provide color-coded assessment of financial wellbeing across multiple dimensions*

---

## 6.1 OVERALL HEALTH SCORE

### Feature FH6.1: Composite Health Score (0-100) ✅ MVP
- **Priority:** P0
- **Feature ID:** HLT-001
- **Description:** Single number representing overall financial health
- **Calculation:** Weighted average of component scores
- **Weights:**
  - Credit utilization: 25%
  - Savings rate: 25%
  - Cash flow health: 20%
  - Emergency fund: 15%
  - Spending patterns: 15%
- **Data Source:** `financial_health_metrics.overall_health_score`
- **Display:** Large circular gauge with color zones
- **Card Stream Location:** Home Tab → Card 8: Financial Health

### Feature FH6.2: Health Grade (A-F) ✅ MVP
- **Priority:** P1
- **Feature ID:** HLT-002
- **Description:** Letter grade for easier interpretation
- **Mapping:** 90-100=A, 80-89=B, 70-79=C, 60-69=D, <60=F
- **User Value:** Familiar grading system
- **Display:** Large letter with color
- **Card Stream Location:** Home Tab → Card 8: Financial Health

### Feature FH6.3: Health Trend (Improving/Stable/Declining) ✅ MVP
- **Priority:** P1
- **Feature ID:** HLT-003
- **Description:** Show if health is getting better or worse over time
- **Calculation:** Compare current score to 30/60/90 days ago
- **User Value:** Momentum indicator
- **Display:** Arrow icon (↑ green, → yellow, ↓ red)
- **Card Stream Location:** Home Tab → Card 8: Financial Health

---

## 6.2 COMPONENT HEALTH INDICATORS

### Feature FH6.4: Credit Utilization Health ✅ MVP
- **Priority:** P0
- **Feature ID:** HLT-004
- **Description:** Assessment of credit card usage levels
- **Thresholds:**
  - Green: <30% utilization
  - Yellow: 30-50%
  - Orange: 50-70%
  - Red: >70%
- **Data Source:** `financial_health_metrics.credit_utilization`
- **User Value:** Credit score protection
- **Display:** Percentage + color + explanation
- **Card Stream Location:** Home Tab → Card 8: Financial Health

### Feature FH6.5: Savings Rate Health ✅ MVP
- **Priority:** P0
- **Feature ID:** HLT-005
- **Description:** Assessment of monthly savings as % of income
- **Thresholds:**
  - Green: >20% savings rate
  - Yellow: 10-20%
  - Red: <10%
- **Data Source:** `financial_health_metrics.savings_rate`
- **User Value:** Long-term wealth building metric
- **Display:** Percentage + color + target comparison
- **Card Stream Location:** Home Tab → Card 8: Financial Health

### Feature FH6.6: Cash Flow Health ✅ MVP
- **Priority:** P1
- **Feature ID:** HLT-006
- **Description:** Assessment of income vs expenses balance
- **Indicators:**
  - Green: Income >expenses, surplus growing
  - Yellow: Breaking even
  - Red: Expenses >income, deficit growing
- **Data Source:** `financial_health_metrics.cash_flow_status`
- **User Value:** Sustainability check
- **Display:** Income-Expense gap with trend
- **Card Stream Location:** Home Tab → Card 8: Financial Health

### Feature FH6.7: Emergency Fund Coverage ✅ MVP
- **Priority:** P1
- **Feature ID:** HLT-007
- **Description:** Months of expenses covered by liquid savings
- **Calculation:** `Liquid Savings / Average Monthly Expenses`
- **Thresholds:**
  - Green: ≥6 months
  - Yellow: 3-6 months
  - Red: <3 months
- **Data Source:** `financial_health_metrics.emergency_fund_months`
- **User Value:** Financial security indicator
- **Display:** "4.2 months covered"
- **Card Stream Location:** Home Tab → Card 8: Financial Health

### Feature FH6.8: Housing Cost Ratio ✅ MVP
- **Priority:** P1
- **Feature ID:** HLT-008
- **Description:** Rent/mortgage as percentage of income
- **Thresholds:**
  - Green: <30% of income
  - Yellow: 30-40%
  - Red: >40%
- **Data Source:** `financial_health_metrics.housing_cost_ratio`
- **User Value:** Affordability check
- **Display:** Percentage + recommendation
- **Card Stream Location:** Home Tab → Card 8: Financial Health

### Feature FH6.9: Spending Pattern Health
- **Priority:** P2
- **Feature ID:** HLT-009
- **Description:** Assessment of spending consistency and anomalies
- **Factors:** Variance from baseline, impulsive purchases, emotional spending frequency
- **Data Source:** `financial_health_metrics.spending_pattern_score`
- **User Value:** Behavioral health indicator
- **Display:** Score with behavior flags

---

## 6.3 RISK INDICATORS

### Feature FH6.10: Interest Charges Monthly ✅ MVP
- **Priority:** P1
- **Feature ID:** HLT-010
- **Description:** Total interest paid per month on all debt
- **Threshold:** Flag if >AED 100/month
- **Data Source:** `financial_health_metrics.interest_paid_monthly`
- **User Value:** Cost of debt awareness
- **Display:** AED amount with "Opportunity cost" explanation

### Feature FH6.11: Late Fee Tracking
- **Priority:** P2
- **Feature ID:** HLT-011
- **Description:** Count and total of late fees incurred
- **User Value:** Identify avoidable costs
- **Display:** "3 late fees this year (AED 225 total)"

### Feature FH6.12: Minimum Payment Pattern
- **Priority:** P2
- **Feature ID:** HLT-012
- **Description:** Flag dangerous pattern of minimum-only payments
- **Threshold:** 2+ consecutive months of minimum payments
- **User Value:** Debt spiral warning
- **Display:** Warning badge on credit card health

### Feature FH6.13: Insufficient Funds Risk ✅ MVP
- **Priority:** P1
- **Feature ID:** HLT-013
- **Description:** Flag when upcoming bills exceed available balance
- **Calculation:** `Current Balance - Upcoming Bills (7 days) - Safety Margin`
- **User Value:** Prevent overdrafts
- **Notification:** "Bills due next week exceed current balance"
- **Card Stream Location:** Home Tab → Card 2: Alert Banner

---

# PART 7: FINANCIAL INTELLIGENCE - AI PROMPTS & GUIDANCE

*Purpose: Query-driven financial coaching with scenario analysis*

**Note:** AI Coach is targeted for FUTURE releases but foundations built in MVP

---

## 7.1 PRE-POPULATED PROMPT CARDS

### Feature AI7.1: Affordability Check Prompts ✅ MVP
- **Priority:** P1
- **Feature ID:** AI-001
- **Description:** Pre-written prompts for "Can I afford this?" questions
- **Examples:**
  - "Can I afford a AED 1,200 purchase this month?"
  - "Will buying this delay my savings goal?"
  - "Can I take a AED 5,000 vacation in 3 months?"
- **User Value:** Easy way to test major purchase decisions
- **Implementation:** Natural language processing on user financial data
- **Card Stream Location:** Coach Tab → Suggested Prompts

### Feature AI7.2: Budget Optimization Prompts ✅ MVP
- **Priority:** P1
- **Feature ID:** AI-002
- **Description:** Prompts for improving current budget
- **Examples:**
  - "How can I save AED 500 more per month?"
  - "Where should I cut spending to reach my goal?"
  - "Show me my biggest spending leaks"
- **User Value:** Actionable reduction strategies
- **Implementation:** Category analysis with reduction suggestions
- **Card Stream Location:** Coach Tab → Popular Questions

### Feature AI7.3: Financial Education Prompts
- **Priority:** P2
- **Feature ID:** AI-003
- **Description:** Learning-focused prompts
- **Examples:**
  - "Explain credit utilization to me"
  - "Why is my health score low?"
  - "What's an emergency fund?"
- **User Value:** Financial literacy building
- **Implementation:** Educational content + personal context
- **Card Stream Location:** Coach Tab → Learn Section

### Feature AI7.4: Goal Planning Prompts
- **Priority:** Future
- **Feature ID:** AI-004
- **Description:** Forward-looking scenario planning
- **Examples:**
  - "Help me plan for a car purchase in 12 months"
  - "Can I afford to increase rent by AED 500?"
  - "When can I take 6 months sabbatical?"
- **User Value:** Long-term decision support

---

## 7.2 WHAT-IF SCENARIO ANALYSIS

### Feature AI7.5: Purchase Impact Analysis
- **Priority:** Future
- **Feature ID:** AI-005
- **Description:** "If I buy X, what happens to my finances?"
- **Outputs:**
  - New safe-to-spend amount
  - Goal timeline impact
  - Budget utilization change
- **User Value:** Preview consequences before committing

### Feature AI7.6: Income Change Scenarios
- **Priority:** Future
- **Feature ID:** AI-006
- **Description:** Model impact of income increase/decrease
- **Use Cases:** Job change, pay cut, bonus
- **Outputs:** Updated budget recommendations, risk indicators

### Feature AI7.7: Goal Timeline Adjustments
- **Priority:** Future
- **Feature ID:** AI-007
- **Description:** "If I save AED X more per month, when do I hit goal?"
- **Outputs:** New goal completion date, required sacrifices

### Feature AI7.8: Debt Payoff Scenarios
- **Priority:** Future
- **Feature ID:** AI-008
- **Description:** Compare payoff strategies (avalanche vs snowball)
- **Outputs:** Timeline comparison, interest saved, recommended approach

---

# PART 8: SETUP & CONFIGURATION

*Purpose: Initial budget setup, notification preferences, and customization workflows*

---

## 8.1 BUDGET SETUP WORKFLOWS

### Feature SC8.1: Budget Onboarding Wizard ✅ MVP
- **Priority:** P0
- **Feature ID:** SET-001
- **Description:** Step-by-step flow for first-time budget creation
- **Steps:**
  1. Choose template or custom
  2. Review suggested amounts (auto-filled from spending history)
  3. Adjust amounts as needed
  4. Enable/disable notifications per budget
  5. Set rollover preferences
- **User Value:** Guided experience for beginners
- **Success Metric:** 70% complete first budget within 7 days

### Feature SC8.2: Quick Budget from Spending History ✅ MVP
- **Priority:** P1
- **Feature ID:** SET-002
- **Description:** Auto-suggest budgets based on past 3 months average
- **Logic:** Average spend per category + 10% buffer
- **User Value:** Instant realistic budgets without manual calculation
- **Display:** "Based on your spending, suggested budgets..."

### Feature SC8.3: Budget Import/Export
- **Priority:** Future
- **Feature ID:** SET-003
- **Description:** Save budget template to reuse or share
- **Use Case:** Reapply same budget next year, share with partner
- **Format:** JSON export for portability

---

## 8.2 NOTIFICATION PREFERENCES

### Feature SC8.4: Budget Alert Threshold Configuration ✅ MVP
- **Priority:** P1
- **Feature ID:** SET-004
- **Description:** Customize when budget alerts trigger
- **Options:**
  - Alert at 70%, 80%, 90%, or 100% utilization
  - Change pace warning threshold (default 70% spent at 50% time)
- **Data Source:** `user_notification_settings`
- **User Value:** Personalized warning timing

### Feature SC8.5: Notification Timing Windows ✅ MVP
- **Priority:** P0
- **Feature ID:** SET-005
- **Description:** Set quiet hours and preferred notification times
- **Options:** Morning (9 AM), Evening (6 PM), Never
- **User Value:** Control interruption timing
- **Note:** Linked to Platform Feature P1.6 (Quiet Hours)

### Feature SC8.6: Notification Tone Preferences ✅ MVP
- **Priority:** P1
- **Feature ID:** SET-006
- **Description:** Choose communication style
- **Options:**
  - Gentle: "You're close to your dining budget"
  - Direct: "Dining budget 90% used"
  - High-intrusive: "STOP: Budget exceeded!"
- **Data Source:** `user_notification_settings.tone`
- **User Value:** Match to personal preference

---

## 8.3 CATEGORY & MERCHANT MANAGEMENT

### Feature SC8.7: Custom Category Creation
- **Priority:** Future (Backlog)
- **Feature ID:** SET-007
- **Description:** Add user-defined spending categories
- **Use Case:** Pet expenses, side hustle costs, religious giving
- **User Value:** Personalization beyond defaults

### Feature SC8.8: Merchant Name Standardization ✅ MVP
- **Priority:** P1
- **Feature ID:** SET-008
- **Description:** User can correct merchant names for consistency
- **Example:** "UBER *TRIP 123" → "Uber"
- **Data Source:** `transactions.merchant_normalized`
- **User Value:** Cleaner reports and analysis

### Feature SC8.9: Transaction Rules Setup ✅ MVP
- **Priority:** P1
- **Feature ID:** SET-009
- **Description:** Create auto-categorization rules
- **Example:** "If merchant contains 'Starbucks' → Categorize as Coffee"
- **User Value:** Reduce manual categorization work
- **Note:** Linked to Financial App Feature F2.11

---

# APPENDIX A: COMPLETE FEATURE MAPPING

## By Priority Level

### P0 - Critical (32 Features)
Must ship for MVP launch:

| ID | Feature | Category |
|----|---------|----------|
| PLAT-001 | Dark Mode / Light Mode | Platform |
| PLAT-002 | App Lock / Auto-Lock | Platform |
| PLAT-003 | Granular Notification Controls | Platform |
| PLAT-005 | In-App Notification Center | Platform |
| PLAT-013 | Pull-to-Refresh | Platform |
| PLAT-016 | Global Search | Platform |
| FIN-002 | Budget Templates | Financial App |
| FIN-005 | Spending Trends Chart | Financial App |
| FIN-009 | Bill Due Date Reminders | Financial App |
| VIZ-001 | NEEDS/WANTS/SAVINGS Breakdown | Data Visualization |
| VIZ-002 | Safe-to-Spend Amount | Data Visualization |
| VIZ-003 | Current Month Spend Total | Data Visualization |
| VIZ-007 | Category Spending Breakdown | Data Visualization |
| VIZ-009 | Category Comparison | Data Visualization |
| VIZ-017 | Transaction List (Chronological) | Data Visualization |
| ANO-001 | Small Leak Alert | Anomalies |
| ANO-012 | Credit Utilization Alerts | Anomalies |
| BUD-001 | Budget Templates (Multiple) | Budget Management |
| BUD-002 | Custom Budget Creation | Budget Management |
| BUD-003 | Category Budget Assignment | Budget Management |
| BUD-005 | Budget Progress Bars | Budget Management |
| BUD-006 | Daily Safe-to-Spend per Budget | Budget Management |
| BUD-009 | Budget Pace Warning (70% Rule) | Budget Management |
| BUD-010 | Budget Exceeded Alert | Budget Management |
| HLT-001 | Composite Health Score | Financial Health |
| HLT-004 | Credit Utilization Health | Financial Health |
| HLT-005 | Savings Rate Health | Financial Health |
| SET-001 | Budget Onboarding Wizard | Setup & Config |
| SET-005 | Notification Timing Windows | Setup & Config |

### P1 - High (42 Features)
Core functionality for complete experience

### P2 - Medium (15 Features)
Enhanced features including **Spending Heatmap**

### Future (10 Features)
Post-MVP roadmap items

---

## By Card Stream Location

### Home Tab (9 Cards)
- Card 1: Status Hero → VIZ-001, VIZ-002, VIZ-003, VIZ-004, VIZ-005
- Card 2: Alert Banner → BUD-009, BUD-010, ANO-014, HLT-013
- Card 3: Top Spending → VIZ-006, FIN-007
- Card 4: Spending Trend + Projection → VIZ-016, BUD-008, BUD-012
- Card 5: Budget Status → BUD-005, BUD-007, BUD-011
- Card 6: Anomalies & Leaks → ANO-001, ANO-002, ANO-003, ANO-007, ANO-009
- Card 7: Subscriptions → FIN-010
- Card 8: Financial Health → HLT-001 through HLT-008
- Card 9: Coach Suggestion → AI-001, AI-002

### Insights Tab (6 Cards)
- Card I1: Cash Flow Analysis → VIZ-008
- Card I2: Category Deep Dive → VIZ-007, VIZ-009, VIZ-010
- Card I3: Merchant Intelligence → VIZ-011, VIZ-012, ANO-004, ANO-006
- Card I4: **Spending Heatmap** → **VIZ-014**, VIZ-015, ANO-008, ANO-010
- Card I5: Anomaly Summary → All anomaly features
- Card I6: Transaction List → VIZ-017, VIZ-018, VIZ-019

### Budgets Tab (5 Cards)
- Card B1: Budget Overview → BUD-003, BUD-006, BUD-007, BUD-013
- Card B2: Budget Repair → BUD-014, BUD-015
- Card B3: Savings Goals → FIN-004
- Card B4: Bills & Recurring → FIN-009
- Card B5: Budget Templates → BUD-001, FIN-002

### Coach Tab
- Search bar + Suggested prompts → AI-001, AI-002, AI-003
- Response cards → Affordability check, Where's my money

### More Tab (Settings)
- All Platform Features (PLAT-001 through PLAT-018)
- All Setup & Configuration features (SET-001 through SET-009)

---

# APPENDIX B: DEVELOPMENT TIMELINE

## Phase 1: MVP Core (Weeks 1-8)
- All P0 features (32 features)
- Platform foundation
- Core financial intelligence

## Phase 2: MVP Complete (Weeks 9-14)
- All P1 features (42 features)
- **Spending Heatmap (P2 - prioritized as differentiator)**
- Budget repairs
- Enhanced anomaly detection

## Phase 3: MVP Polish (Weeks 15-16)
- Remaining P2 features (14 features)
- Performance optimization
- User testing and refinement

## Phase 4: Post-MVP (Future)
- AI Coach full implementation
- Custom categories
- Advanced what-if scenarios
- Budget import/export

---

# APPENDIX C: SUCCESS METRICS

| Category | Metric | Target |
|----------|--------|--------|
| **Engagement** | DAU views dashboard | 60% |
| **Engagement** | Widget daily checks | 60% |
| **Engagement** | Session frequency | 3+/day |
| **Engagement** | Spending Heatmap views | 40% weekly |
| **Budget** | First budget created (week 1) | 70% |
| **Budget** | Budget adherence (month 1) | 60% |
| **Budget** | Repair mechanism usage | 40% |
| **Anomalies** | Action on detected anomalies | 50% |
| **Anomalies** | Accuracy (user agreement) | 80% |
| **Health** | Monthly health check views | 80% |
| **Health** | Health score improvement (3mo) | 50% |
| **Retention** | D7 retention | 80% |
| **Retention** | D30 retention | 60% |
| **Retention** | D90 retention | 40% |
| **Satisfaction** | App Store rating | 4.5+ stars |
| **Satisfaction** | Notification dismiss rate | <10% |

---

**Document Status:** Complete - Ready for UI/UX Design & Development  
**Total Features Specified:** 99  
**MVP Launch Features:** 89 (P0 + P1 + P2)  
**Post-MVP Features:** 10 (Future)  
**Estimated Development Time:** 14-16 weeks  

**Key Differentiator Features:**
- ⭐ Spending Heatmap (25% of competitors have this)
- ⭐ Goal Progress Milestones (customizable - few competitors offer)
- ⭐ Subscription Cancellation Reminders (with concierge service)
- ⭐ Budget Rollover (50% of competitors have this)

---

*End of Document*
