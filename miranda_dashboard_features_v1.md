# MIRANDA DASHBOARD FEATURES SPECIFICATION
## Financial Intelligence Layer - Charts Tab

**Version:** 1.0 (Draft)  
**Status:** Awaiting User Enhancement  
**Scope:** Dashboard features only (Charts Tab)  
**Tab Location:** Charts (Bottom Navigation)  
**Total Features:** 13

---

## DOCUMENT OVERVIEW

| Section | Features | Focus |
|---------|----------|-------|
| 1. Income & Spending Overview | 4 | How money flows in and out |
| 2. Actionable Insights | 3 | What to do about it |
| 3. Spending Behavior Analysis | 6 | What kind of spender you are |

**Global Rules:**
- All widgets must display refresh date
- Section 1 features are displayed as a **widget carousel** (swipe left/right)
- Section 3 features are **hidden** when no relevant data is detected

---

## INCOME DATA SOURCE

Income is **not a feature** but a data source used in calculations (e.g., Spend Trend, Safe to Spend).

| Source | Priority | Description |
|--------|----------|-------------|
| User-provided during signup | Fallback | Manual entry during onboarding |
| Open Finance real-time feed | Preferred | Auto-detected from bank feeds |
| Bank statement uploads | Secondary | Extracted from uploaded statements |

**Usage:** Income data feeds into Spend Trend visualization and Safe to Spend calculations.

---

# SECTION 1: INCOME & SPENDING OVERVIEW

*Purpose: Provide users with a clear picture of how money flows in and how it's distributed across Need/Want/Saving categories.*

**Display Format:** Widget Carousel (4 tiles, swipeable left/right)

---

## Feature 1.1: Spend Trend

| Field | Value |
|-------|-------|
| **Feature ID** | DASH-001 |
| **Tab** | Charts |
| **Priority** | P1 |
| **Carousel Position** | Tile 1 |

### Purpose
Provide a quick, high-level view of income and total spend across the three major categories (Need/Want/Saving) for the current month. Enable projection of next month if 6+ months of historical data is available.

### User Value
Users can instantly see spending trajectory and identify if they're trending up or down compared to previous months, enabling early course correction.

### Data Source
- `dashboard_metrics.category_totals`
- `dashboard_metrics.monthly_spend_history`
- Income data (from signup, Open Finance, or statements)

### Data Mode & Refresh
| Mode | Enabled | Refresh Rate |
|------|---------|--------------|
| Real-time | ✅ | Weekly |
| Manual Upload | ✅ | Monthly |

### Display Type
**Line Graph (Stacked)**
- X-axis: One point per month
- Y-axis: Amount (AED)
- Lines: Income (gray dashed), Need (blue), Want (orange), Saving (green)
- Stacking option to show cumulative total
- % increase/decrease badge over last month

### Filters
| Filter | Default | Options |
|--------|---------|---------|
| Time Range | Last 6 months | Scroll left for historical |

### Key Metrics
- Income per month (AED)
- Total spend per category per month
- % change month-over-month
- Projected next month (if 6+ months data available)

### Calculation Logic
```
Monthly Category Total = Sum of transactions in category for month
MoM Change = ((Current Month - Previous Month) / Previous Month) × 100
Projection = Weighted moving average of last 6 months (recent months weighted higher)
```

### Empty State
If < 1 month data: "Keep tracking! Your spending trends will appear after your first full month."

### Success Metric
- 70% of users view spend trend weekly
- 50% of users scroll to view historical data

---

## Feature 1.2: Category Spend

| Field | Value |
|-------|-------|
| **Feature ID** | DASH-002 |
| **Tab** | Charts |
| **Priority** | P1 |
| **Carousel Position** | Tile 2 |

### Purpose
Allow users to quickly understand how their money was spent across the three major categories (Need/Want/Saving) with historical comparison capability.

### User Value
Users can immediately see their spending distribution and whether they're aligned with recommended ratios (e.g., 50/30/20 rule).

### Data Source
- `dashboard_metrics.master_category_totals`

### Data Mode & Refresh
| Mode | Enabled | Refresh Rate |
|------|---------|--------------|
| Real-time | ✅ | Weekly |
| Manual Upload | ✅ | Monthly |

### Display Type
**Donut Chart**
- Three segments: Need, Want, Saving
- Center displays total spend
- Each segment shows amount + percentage
- Tap segment to drill down to subcategories
- % change badge for each category vs. previous period

### Filters
| Mode | Default | Options |
|------|---------|---------|
| Real-time | Month | Week, YTD, Yearly |
| Manual Upload | Month | YTD, Yearly |

**Historical Navigation:** Bubble buttons to select previous periods

### Key Metrics
- Amount per category (AED)
- Percentage of total spend per category
- % change from previous month for each category

### Calculation Logic
```
Category Total = Sum of all transactions in category
Category % = (Category Total / Total Spend) × 100
MoM Change = ((Current - Previous) / Previous) × 100
```

### Empty State
If no data: "No spending data yet. Connect your accounts or upload a statement to see your category breakdown."

### Success Metric
- 80% of users interact with category breakdown in first week
- 40% drill down to subcategories

---

## Feature 1.3: Subcategory Spend

| Field | Value |
|-------|-------|
| **Feature ID** | DASH-003 |
| **Tab** | Charts |
| **Priority** | P1 |
| **Carousel Position** | Tile 3 |

### Purpose
Allow users to understand spending distribution across subcategories within Need and Want categories. Savings has no subcategories for now.

### User Value
Users identify specific spending areas (e.g., Dining, Groceries) driving their overall expenses, enabling targeted budget adjustments.

### Data Source
- `dashboard_metrics.subcategory_totals`

### Data Mode & Refresh
| Mode | Enabled | Refresh Rate |
|------|---------|--------------|
| Real-time | ✅ | Weekly |
| Manual Upload | ✅ | Monthly |

### Display Type
**Horizontal Bar Chart**
- Sorted by amount (highest first)
- Each bar shows: subcategory name, amount (AED), % of category
- Color-coded by parent category (Need/Want)
- % change indicator for top 5 subcategories
- Highlight badge for subcategory with highest % increase

### Subcategory Structure
| Category | Subcategories |
|----------|---------------|
| **Need** | Rent/Housing, Utilities, Groceries, Transportation, Healthcare, Education, Debt Payments, Childcare, Pets, Domestic Help |
| **Want** | Dining Out, Entertainment, Shopping, Travel/Vacation, Personal Care, Subscriptions, Gifts & Giving, Hobbies |
| **Saving** | No subcategories (displays as single item) |

### Filters
| Mode | Default | Options |
|------|---------|---------|
| Real-time | Month | Week, YTD, Yearly |
| Manual Upload | Month | YTD, Yearly |

**Historical Navigation:** Bubble buttons to select previous periods

### Key Metrics
- Amount per subcategory (AED)
- % of parent category
- % change from previous month (top 5)
- Subcategory with highest % increase (flagged)

### Calculation Logic
```
Subcategory Total = Sum of transactions in subcategory
Subcategory % = (Subcategory Total / Parent Category Total) × 100
Top Increase = MAX(MoM Change %) across all subcategories
```

### Empty State
If no data: "No subcategory data yet. Your detailed breakdown will appear once we have spending data."

### Success Metric
- 60% of users view subcategory breakdown
- 30% identify a subcategory to reduce spending on

---

## Feature 1.4: Merchant View

| Field | Value |
|-------|-------|
| **Feature ID** | DASH-004 |
| **Tab** | Charts |
| **Priority** | P1 |
| **Carousel Position** | Tile 4 |

### Purpose
Allow users to understand which merchants dominate their expenses, with focus on the Want category where discretionary spending occurs.

### User Value
Users identify merchant-level spending concentration, enabling decisions like "I spend too much at Starbucks" or negotiating better deals with frequent merchants.

### Data Source
- `dashboard_metrics.merchant_totals`
- `transactions.merchant_name`

### Data Mode & Refresh
| Mode | Enabled | Refresh Rate |
|------|---------|--------------|
| Real-time | ✅ | Weekly |
| Manual Upload | ✅ | Monthly |

### Display Type
**Horizontal Bar Chart**
- Top 5 merchants in WANT category only
- Each bar shows: merchant logo/icon, name, total spend (AED), % of subcategory
- Summary stat: "Top 3 merchants = X% of your Want spending"
- % change indicator for each merchant
- Highlight badge for merchant with highest % increase

### Filters
| Mode | Default | Options |
|------|---------|---------|
| Real-time | Month | Week, YTD, Yearly |
| Manual Upload | Month | YTD, Yearly |

**Historical Navigation:** Bubble buttons to select previous periods

### Key Metrics
- Total spend per merchant (AED)
- % of subcategory for each merchant
- % of Want category for top 3 merchants combined
- % change from previous month (per merchant)
- Merchant with highest % increase (flagged)

### Calculation Logic
```
Merchant Total = Sum of transactions for merchant
Merchant % of Subcategory = (Merchant Total / Subcategory Total) × 100
Top 3 Concentration = (Sum of Top 3 Merchants / Want Category Total) × 100
```

### Empty State
If no Want category spending: "No discretionary spending detected yet. Your top merchants will appear here."

### Success Metric
- 50% of users view merchant breakdown
- 20% take action on a high-concentration merchant

---

# SECTION 2: ACTIONABLE INSIGHTS

*Purpose: Transition from understanding to action. What should users do with this information?*

---

## Feature 2.1: Safe to Spend

| Field | Value |
|-------|-------|
| **Feature ID** | DASH-005 |
| **Tab** | Charts |
| **Priority** | P1 |

### Purpose
Show users exactly how much money they can spend without going into the red, accounting for upcoming bills and commitments.

### User Value
Eliminates guesswork about "Can I afford this?" by providing a single, real-time number that accounts for future obligations.

### Data Source
- `dashboard_metrics.safe_to_spend_daily`
- `budgets.monthly_limit` or `budgets.weekly_limit`
- `bills.upcoming_amount`
- `dashboard_metrics.historical_averages`
- Income data (from signup, Open Finance, or statements)

### Data Mode & Refresh
| Mode | Enabled | Refresh Rate |
|------|---------|--------------|
| Real-time | ✅ | Weekly |
| Manual Upload | ❌ | N/A |

### Display Type
**Prominent Number Card**
- Large currency display (AED X,XXX)
- Subtext: "Safe to spend this [week/month]"
- Color coding: Green (>50% remaining), Yellow (20-50%), Red (<20%)
- Secondary line: "After upcoming bills and commitments"
- Tap to see breakdown

### Filters
None (always shows current calculation)

### Key Metrics
- Safe to spend amount (AED)
- Days remaining in period
- Daily safe-to-spend rate (amount ÷ remaining days)

### Calculation Logic

**Scenario 1: Explicit Monthly Budget Set**
```
Safe to Spend = Monthly Budget 
                - Spent So Far 
                - Weekly Need Expenses (projected) 
                - Weekly Recurring Bills (Want category)
```

**Scenario 2: Explicit Weekly Budget Set**
```
Safe to Spend = Weekly Budget 
                - Spent So Far This Week 
                - Monthly Need Expenses (prorated) 
                - Weekly Recurring Bills (Want category)
```

**Scenario 3: No Explicit Budget (Implicit)**
```
Implicit Budget = Previous Month Total Expense
                  OR Smooth Average (if multiple months available)
                  
Safe to Spend = Implicit Budget 
                - Spent So Far 
                - Monthly Need Expenses (projected) 
                - Monthly Recurring Bills (Want category)
```

### Empty State
Not applicable for real-time mode (always has calculation). For users without Open Finance: "Connect your accounts to see your Safe to Spend amount"

### Success Metric
- 80% of users check Safe to Spend at least 3x per week
- 60% of users stay within Safe to Spend limits

---

## Feature 2.2: Upcoming Bills

| Field | Value |
|-------|-------|
| **Feature ID** | DASH-006 |
| **Tab** | Charts |
| **Priority** | P1 |

### Purpose
Provide a quick view of bills projected for the next 4 weeks based on historical payment patterns.

### User Value
Users never miss a bill payment, can plan cash flow around due dates, and avoid late fees.

### Data Source
- `bills.detected_recurring`
- `transactions.historical_patterns`

### Data Mode & Refresh
| Mode | Enabled | Refresh Rate |
|------|---------|--------------|
| Real-time | ✅ | Weekly |
| Manual Upload | ✅ | Monthly |

### Display Type
**Horizontal Icon Row + Calendar Link**
- 5 circular icons in a single row (merchant logo or category icon)
- Each icon shows: merchant name, amount, due date
- "New" badge on bills identified this month vs. last month
- Link: "View calendar" → opens monthly calendar with payment days marked as stars
- Calendar drill-down: tap a starred day to see bills due that day

### Filters
None (always shows next 4 weeks)

### Key Metrics
- Number of bills in next 4 weeks
- Total amount due (AED)
- New bills detected vs. last month
- Days until next bill

### Calculation Logic
```
Upcoming Bills = Bills with predicted due date within next 28 days
Prediction = Based on historical payment dates (same day each month)
New Bill Flag = Bill appears this month but not in previous 3 months
```

### Empty State
"No upcoming bills detected. Keep tracking and we'll identify your recurring payments."

### Success Metric
- 70% of users view upcoming bills weekly
- 50% reduction in late payments for active users

---

## Feature 2.3: Recurring Subscriptions

| Field | Value |
|-------|-------|
| **Feature ID** | DASH-007 |
| **Tab** | Charts |
| **Priority** | P1 |

### Purpose
Surface recurring subscriptions that are often overlooked, add up over time, and may provide little value compared to cost.

### User Value
Users discover forgotten subscriptions (gym memberships, streaming services, apps) and can cancel unused ones to save money.

### Data Source
- `subscriptions.detected`
- `transactions.recurring_patterns`

### Data Mode & Refresh
| Mode | Enabled | Refresh Rate |
|------|---------|--------------|
| Real-time | ✅ | Weekly |
| Manual Upload | ✅ | Monthly |

### Display Type
**Subscription Cards (Vertical Stack)**
- Each card shows: service logo, name, amount, billing frequency, last charged date
- "New" badge on subscriptions identified this month vs. last month
- Annual cost projection badge (monthly × 12)
- Swipe actions: "Keep" / "Review" / "Cancel"
- Summary header: "X subscriptions = AED X/month (AED X/year)"

**Relationship to Upcoming Bills:** Subscriptions are a subset of Upcoming Bills. Subscriptions appear in both views but with different emphasis:
- Upcoming Bills: Focus on timing ("what's due when")
- Recurring Subscriptions: Focus on value ("is this worth it")

### Filters
None (shows all detected subscriptions)

### Key Metrics
- Number of active subscriptions
- Total monthly subscription cost (AED)
- Total annual subscription cost (AED)
- New subscriptions detected vs. last month
- Subscriptions marked for review/cancellation

### Calculation Logic
```
Subscription Detection = Transactions matching:
  - Same merchant
  - Similar amount (±10%)
  - Regular interval (weekly, monthly, quarterly, annual)
  - Minimum 2 occurrences

New Subscription = Detected this month, not in previous 3 months
Annual Projection = Monthly Amount × 12 (or actual for non-monthly)
```

### Empty State
"No recurring subscriptions detected. Your subscriptions will appear here once we identify regular payments."

### Success Metric
- 60% of users review subscriptions monthly
- 25% of users cancel at least 1 subscription within 90 days
- Average savings: AED 150/month from cancelled subscriptions

---

# SECTION 3: SPENDING BEHAVIOR ANALYSIS

*Purpose: Help users understand what kind of spender they are. Features in this section only display when relevant data is detected.*

**Global Rule for Section 3:** If no data is detected for a behavior, the feature card is **hidden** (not displayed). This is a positive signal—absence means no concerning behavior detected.

---

## Feature 3.1: Spending Heatmap

| Field | Value |
|-------|-------|
| **Feature ID** | DASH-008 |
| **Tab** | Charts |
| **Priority** | P1 |

### Purpose
Allow users to understand what day and time they spend the most, revealing spending patterns tied to routines or emotions.

### User Value
Users discover patterns like "I overspend on Friday evenings" or "Late-night shopping is my weakness," enabling targeted behavior change.

### Data Source
- `transactions.timestamp`
- `transactions.amount`

### Data Mode & Refresh
| Mode | Enabled | Refresh Rate |
|------|---------|--------------|
| Real-time | ✅ | Weekly |
| Manual Upload | ✅ | Monthly |

### Display Type
**Heatmap Grid**
- X-axis: Days of week (Mon-Sun)
- Y-axis: Time buckets (Morning, Afternoon, Evening, Night)
- Cell color intensity: Spending volume (light = low, dark = high)
- Tap cell for details (transactions in that slot)
- Insight text: "You spend most on [Day] [Time Bucket] (AED X avg)"

### Time Buckets
| Bucket | Hours |
|--------|-------|
| Morning | 6 AM - 12 PM |
| Afternoon | 12 PM - 6 PM |
| Evening | 6 PM - 10 PM |
| Night | 10 PM - 6 AM |

### Filters
| Filter | Default | Options |
|--------|---------|---------|
| Time Range | Month | Week, Month, Year (bubble buttons) |

### Key Metrics
- Total spend per cell (day × time bucket)
- Average transaction amount per cell
- Peak spending cell (day + time)
- Number of transactions per cell

### Calculation Logic
```
Cell Value = Sum of transactions in (Day, Time Bucket)
Peak Cell = Cell with MAX(Cell Value)
Insight Generation = "You spend most on {Peak Day} {Peak Time Bucket} (AED {Average} avg)"
```

### Empty State
Hidden if insufficient data (< 10 transactions in period)

### Success Metric
- 40% of users view heatmap weekly
- 20% of users modify spending behavior based on heatmap insights

---

## Feature 3.2: Small Leaks vs Big Items

| Field | Value |
|-------|-------|
| **Feature ID** | DASH-009 |
| **Tab** | Charts |
| **Priority** | P1 |

### Purpose
Reveal whether user spending is dominated by frequent small purchases (< AED 40) that "leak" money, or larger planned purchases (> AED 100).

### User Value
Users understand their spending personality: "Death by a thousand cuts" (small leaks) vs. "Big ticket buyer" (large purchases), enabling appropriate saving strategies.

### Data Source
- `transactions.amount`
- `transactions.category`

### Data Mode & Refresh
| Mode | Enabled | Refresh Rate |
|------|---------|--------------|
| Real-time | ✅ | Weekly |
| Manual Upload | ✅ | Monthly |

### Display Type
**Split Gauge / Comparison Bar**
- Visual: Horizontal bar split into two segments (Small Leaks vs Big Items)
- Left segment (red/orange): Small purchases < AED 40
- Right segment (blue): Big purchases > AED 100
- Middle zone (gray): Medium purchases AED 40-100
- Percentage labels on each segment
- Insight text based on dominant pattern
- Breakdown by subcategory available on tap

### Thresholds
| Category | Amount |
|----------|--------|
| Small Leak | < AED 40 |
| Medium | AED 40 - 100 |
| Big Item | > AED 100 |

### Filters
| Filter | Default | Options |
|--------|---------|---------|
| Time Range | Month | Week, Month, Year (bubble buttons) |

### Key Metrics
- Total small leaks (AED + count)
- Total big items (AED + count)
- Percentage of total spend in each category
- Top subcategory for small leaks
- Top subcategory for big items

### Calculation Logic
```
Small Leaks Total = Sum of transactions < AED 40
Big Items Total = Sum of transactions > AED 100
Small Leaks % = (Small Leaks Total / Total Spend) × 100

Insight Logic:
  IF Small Leaks % > 40% → "Small purchases are adding up! AED {X} in {count} transactions"
  IF Big Items % > 60% → "Your spending is driven by big purchases"
  ELSE → "Your spending is balanced between small and large purchases"
```

### Empty State
Hidden if < 10 transactions in period

### Success Metric
- 30% of users view this insight
- 15% of users reduce small leak spending after viewing

---

## Feature 3.3: High-Frequency Merchant

| Field | Value |
|-------|-------|
| **Feature ID** | DASH-010 |
| **Tab** | Charts |
| **Priority** | P1 |

### Purpose
Identify merchants where users transact unusually frequently, indicating potential habit-driven spending.

### User Value
Users discover habitual spending patterns like "I visit Starbucks 6 times a week" and can decide if the frequency aligns with their values.

### Data Source
- `transactions.merchant_name`
- `transactions.timestamp`

### Data Mode & Refresh
| Mode | Enabled | Refresh Rate |
|------|---------|--------------|
| Real-time | ✅ | Weekly |
| Manual Upload | ✅ | Monthly |

### Display Type
**Frequency Cards**
- Card per high-frequency merchant
- Shows: merchant logo, name, visit count, total spent, average per visit
- Visual: mini bar chart showing visits per week/month
- Insight text: "You visited {Merchant} {X} times this {period}"
- Comparison: "That's {Y} times more than average"

### Frequency Thresholds
| Mode | High-Frequency Definition |
|------|---------------------------|
| Real-time | > 5 visits per week |
| Manual Upload | > 20 visits per month |

### Filters
| Filter | Default | Options |
|--------|---------|---------|
| Time Range | Month | Week, Month, Year (bubble buttons) |

### Key Metrics
- Visit count per merchant
- Total spend at merchant (AED)
- Average spend per visit (AED)
- Frequency rank (most visited merchants)

### Calculation Logic
```
Visit Count = COUNT(transactions) per merchant in period
High Frequency Flag = Visit Count > Threshold

Insight Generation:
  "You visited {Merchant} {Visit Count} times this {period}, spending AED {Total}"
  "Average of AED {Average} per visit"
```

### Empty State
Hidden if no merchant exceeds frequency threshold

### Success Metric
- 25% of users view high-frequency merchant insights
- 10% of users reduce frequency at flagged merchants

---

## Feature 3.4: Emotional Spending Detection

| Field | Value |
|-------|-------|
| **Feature ID** | DASH-011 |
| **Tab** | Charts |
| **Priority** | P1 |

### Purpose
Detect patterns that suggest emotional or impulsive spending, particularly frequent online purchases.

### User Value
Users gain awareness of potentially impulsive behavior, enabling mindful spending decisions and avoiding buyer's remorse.

### Data Source
- `transactions.merchant_category` (online/e-commerce)
- `transactions.timestamp`
- `transactions.channel` (online vs in-store)

### Data Mode & Refresh
| Mode | Enabled | Refresh Rate |
|------|---------|--------------|
| Real-time | ✅ | Weekly |
| Manual Upload | ✅ | Monthly |

### Display Type
**Alert Card with Trend Line**
- Alert-style card (yellow/orange background for warning)
- Shows: online purchase count, total spent, trend vs. previous period
- Mini line chart showing online purchases over last 4 weeks
- Insight text: "You made {X} online purchases this {period}"
- Tip: "Consider a 24-hour waiting rule before online purchases"

### Detection Thresholds
| Mode | Emotional Spending Flag |
|------|-------------------------|
| Real-time | > 8 online purchases per week |
| Manual Upload | > 32 online purchases per month |

### Filters
| Filter | Default | Options |
|--------|---------|---------|
| Time Range | Month | Week, Month, Year (bubble buttons) |

### Key Metrics
- Online purchase count
- Total online spend (AED)
- % of total spend that is online
- Trend vs. previous period
- Peak online shopping day/time

### Calculation Logic
```
Online Purchases = COUNT(transactions WHERE channel = 'online')
Emotional Flag = Online Purchases > Threshold

Insight Generation:
  IF flagged → "You made {Count} online purchases ({Total AED}) this {period}. That's {X}% of your spending."
  Trend: "Up/Down {Y}% from last {period}"
```

### Empty State
Hidden if online purchases below threshold (feature not displayed = good news)

### Success Metric
- 20% of flagged users reduce online purchase frequency
- Awareness: 40% of flagged users acknowledge the insight

---

## Feature 3.5: Late Fees Detection

| Field | Value |
|-------|-------|
| **Feature ID** | DASH-012 |
| **Tab** | Charts |
| **Priority** | P1 |

### Purpose
Detect and surface late fees paid on any service, highlighting avoidable costs.

### User Value
Users see exactly how much money they're losing to late fees, motivating timely payments and potential automation.

### Data Source
- `transactions.description` (keyword matching: "late fee", "penalty", "overdue")
- `transactions.merchant_category`

### Data Mode & Refresh
| Mode | Enabled | Refresh Rate |
|------|---------|--------------|
| Real-time | ✅ | Weekly |
| Manual Upload | ✅ | Monthly |

### Display Type
**Cost Card with Annual Projection**
- Alert-style card (red background for cost awareness)
- Shows: total late fees this period, count of late payments, annual projection
- List of services with late fees
- Insight: "You paid AED {X} in late fees. That's AED {Y} per year."
- CTA: "Set up reminders" or "Enable auto-pay"

### Filters
| Filter | Default | Options |
|--------|---------|---------|
| Time Range | Month | Week, Month, Year (bubble buttons) |

### Key Metrics
- Total late fees paid (AED)
- Number of late payments
- Services with late fees
- Annual projection (monthly × 12)
- Trend vs. previous period

### Calculation Logic
```
Late Fee Detection = Transactions matching keywords:
  - "late fee", "late charge", "penalty", "overdue charge"
  - OR merchant category = "Fee/Penalty"

Total Late Fees = Sum of detected late fee transactions
Annual Projection = Monthly Average × 12

Insight: "You've paid AED {Total} in late fees across {Count} payments"
```

### Empty State
Hidden if no late fees detected (feature not displayed = good news)

### Success Metric
- 50% of users with late fees set up reminders
- 30% reduction in late fees for users who view this insight

---

## Feature 3.6: Credit Card Behavior

| Field | Value |
|-------|-------|
| **Feature ID** | DASH-013 |
| **Tab** | Charts |
| **Priority** | P1 |

### Purpose
Surface risky credit card behaviors: cash advances, high-interest loans, and minimum-only payments.

### User Value
Users understand the true cost of credit card misuse and can take action to avoid debt traps.

### Data Source
- `transactions.type` (cash advance)
- `transactions.description` (interest, minimum payment)
- `credit_card.statement_data`

### Data Mode & Refresh
| Mode | Enabled | Refresh Rate |
|------|---------|--------------|
| Real-time | ✅ | Weekly |
| Manual Upload | ✅ | Monthly |

### Display Type
**Risk Assessment Card (Traffic Light)**
- Three-indicator card showing credit health:
  1. **Cash Advance:** 🔴 Red if used, 🟢 Green if not
  2. **Interest Charges:** 🔴 Red if paying interest, 🟢 Green if paying full
  3. **Minimum Payment:** 🔴 Red if only minimum, 🟢 Green if above minimum
- Total cost of credit card fees/interest this period
- Annual projection
- Educational tip based on detected behavior

### Risk Behaviors Detected
| Behavior | Detection Method | Risk Level |
|----------|------------------|------------|
| Cash Advance | Transaction type = "Cash Advance" | High |
| Interest Charges | Description contains "interest", "finance charge" | Medium |
| Minimum Payment Only | Payment amount = statement minimum | High |

### Filters
| Filter | Default | Options |
|--------|---------|---------|
| Time Range | Month | Week, Month, Year (bubble buttons) |

### Key Metrics
- Cash advance amount (AED) + count
- Interest charges paid (AED)
- Number of minimum-only payments
- Total credit card costs (AED)
- Annual projection

### Calculation Logic
```
Cash Advance = SUM(transactions WHERE type = 'cash_advance')
Interest Paid = SUM(transactions WHERE description LIKE '%interest%' OR '%finance charge%')
Minimum Payment Flag = Payment amount within 5% of statement minimum

Risk Score:
  - Cash Advance used → High Risk
  - Interest charges > 0 → Medium Risk
  - Minimum payment only → High Risk
  - None of above → Low Risk (feature may be hidden)

Insight Examples:
  - "Cash advances cost you AED {X} in fees this month"
  - "You're paying AED {Y} in credit card interest. Paying full balance saves AED {Z}/year"
  - "Minimum payments only? Your balance will take {N} months to pay off"
```

### Empty State
Hidden if no risky behaviors detected (feature not displayed = good news)

### Success Metric
- 30% of users with risky behavior take corrective action
- 20% reduction in cash advance usage
- 15% increase in full balance payments

---

# SUMMARY

## Feature Inventory

| ID | Feature | Section | Display Type | Real-time | Manual | Refresh |
|----|---------|---------|--------------|-----------|--------|---------|
| DASH-001 | Spend Trend | 1 (Carousel Tile 1) | Line Graph (Stacked) | ✅ | ✅ | Weekly/Monthly |
| DASH-002 | Category Spend | 1 (Carousel Tile 2) | Donut Chart | ✅ | ✅ | Weekly/Monthly |
| DASH-003 | Subcategory Spend | 1 (Carousel Tile 3) | Horizontal Bars | ✅ | ✅ | Weekly/Monthly |
| DASH-004 | Merchant View | 1 (Carousel Tile 4) | Horizontal Bars | ✅ | ✅ | Weekly/Monthly |
| DASH-005 | Safe to Spend | 2 | Number Card | ✅ | ❌ | Weekly |
| DASH-006 | Upcoming Bills | 2 | Icon Row + Calendar | ✅ | ✅ | Weekly/Monthly |
| DASH-007 | Recurring Subscriptions | 2 | Subscription Cards | ✅ | ✅ | Weekly/Monthly |
| DASH-008 | Spending Heatmap | 3 | Heatmap Grid | ✅ | ✅ | Weekly/Monthly |
| DASH-009 | Small Leaks vs Big Items | 3 | Split Gauge | ✅ | ✅ | Weekly/Monthly |
| DASH-010 | High-Frequency Merchant | 3 | Frequency Cards | ✅ | ✅ | Weekly/Monthly |
| DASH-011 | Emotional Spending | 3 | Alert Card + Trend | ✅ | ✅ | Weekly/Monthly |
| DASH-012 | Late Fees Detection | 3 | Cost Card | ✅ | ✅ | Weekly/Monthly |
| DASH-013 | Credit Card Behavior | 3 | Traffic Light Card | ✅ | ✅ | Weekly/Monthly |

## Section Display Rules

| Section | Display Format | Empty State Behavior |
|---------|----------------|---------------------|
| Section 1 (Overview) | **Widget Carousel** (swipe left/right, 4 tiles) | Show placeholder with prompt to connect/upload |
| Section 2 (Actionable) | Standard cards | Show "No data found" message |
| Section 3 (Behavior) | Conditional cards | **Hide feature entirely** if no relevant behavior detected |

## Open Questions

1. **Projection Algorithm:** Confirm weighted moving average approach for spend projections
2. **Subscription vs Bills UI:** Consider combined view or clear visual differentiation

---

## NEXT STEPS

1. User to review and enhance this specification
2. Finalize subcategory taxonomy
3. Create wireframes for each display type
4. Map features to API endpoints (Ariel data pipeline)

---

*Document Status: Draft - Awaiting User Enhancement*

---

# APPENDIX A: SUBCATEGORY TAXONOMY (RECOMMENDED)

## Overview

This taxonomy is tailored for young professionals (25-35) in the UAE/GCC market. Categories reflect local spending patterns including Salik tolls, DEWA utilities, food delivery apps popular in the region, and cultural expenses like Eid giving and Hajj planning.

## Master Categories & Subcategories

### NEED (Essential Spending)
*Expenses required for basic living and obligations*

| Subcategory | Description | Example Merchants/Transactions |
|-------------|-------------|-------------------------------|
| **Rent/Housing** | Monthly rent, housing deposits, maintenance | Landlord payments, Ejari fees, building maintenance |
| **Utilities** | Electricity, water, internet, mobile | DEWA, Etisalat, du, district cooling |
| **Groceries** | Food and household essentials for home | Carrefour, Lulu, Spinneys, Co-op, Choithrams |
| **Transportation** | Daily commute and vehicle costs | Salik, petrol (ADNOC, ENOC), RTA parking, metro, car insurance |
| **Healthcare** | Medical expenses and insurance | Clinics, pharmacies, hospital co-pays, dental |
| **Education** | Learning and professional development | Courses, certifications, tuition, books |
| **Debt Payments** | Loan and credit obligations | Personal loan EMI, car loan EMI, credit card principal |
| **Childcare** | Children-related expenses | Nursery, daycare, babysitting, school supplies |
| **Pets** | Pet care and maintenance | Vet visits, pet food, grooming, pet insurance |
| **Domestic Help** | Household staff | Maid, nanny, driver, cleaning services |

**Total NEED Subcategories: 10**

---

### WANT (Discretionary Spending)
*Lifestyle choices and non-essential expenses*

| Subcategory | Description | Example Merchants/Transactions |
|-------------|-------------|-------------------------------|
| **Dining Out** | Restaurants, cafes, food delivery | Talabat, Deliveroo, Zomato, restaurants, coffee shops |
| **Entertainment** | Leisure and recreation | VOX Cinema, concerts, gaming, theme parks, streaming |
| **Shopping** | Retail purchases (non-grocery) | Amazon, Noon, malls, clothing, electronics, home goods |
| **Travel/Vacation** | Trips and holidays | Emirates, hotels, Airbnb, tourist activities |
| **Personal Care** | Grooming and wellness | Salons, spas, gym memberships, skincare |
| **Subscriptions** | Recurring digital services | Netflix, Spotify, Apple, app subscriptions, memberships |
| **Gifts & Giving** | Cultural and family obligations | Eid gifts, family support, charity (Zakat/Sadaqah) |
| **Hobbies** | Personal interests | Sports equipment, crafts, books, collectibles |

**Total WANT Subcategories: 8**

---

### SAVING (Money Set Aside)
*Savings has no subcategories in the dashboard view, but can be tagged for goal tracking*

| Tag (Optional) | Description |
|----------------|-------------|
| Emergency Fund | 3-6 months liquid buffer |
| Goal-Based | Car, home down payment, wedding, Hajj/Umrah |
| Investments | Transferred to investment accounts |

**Note:** Saving appears as a single item in Category Spend (DASH-002). Goal tagging is a future feature.

---

## Taxonomy Rules

1. **Each transaction maps to exactly one subcategory**
2. **Subcategories roll up to master categories** (Need/Want/Saving)
3. **User can override AI categorization** (stored as user preference)
4. **Uncategorized transactions** flagged for user review if >10% of spend

## GCC-Specific Considerations

| Local Pattern | Handling |
|---------------|----------|
| **Salik (road tolls)** | Auto-categorize → Transportation |
| **DEWA** | Auto-categorize → Utilities |
| **Talabat/Deliveroo** | Auto-categorize → Dining Out |
| **Family remittances** | Prompt user: Gift or Debt Payment? |
| **Eid/Ramadan spending spikes** | Expected seasonal pattern, not flagged as anomaly |
| **Hajj/Umrah savings** | Goal-based saving tag |

---

*Taxonomy Version: 1.0 - Approved*
