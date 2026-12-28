# DAX measures

Display folder = section. Table names and columns are listed under Depends on.

## 01 Basic

### Total Revenue
```DAX
Total Revenue =
SUM(FactSales[Revenue])
```
- What: Net sales after discount.
- Why: Core top-line KPI.
- Depends on: FactSales[Revenue]
- Filter context: Responds to all filters that reach its source tables.
- Assumptions: Cancelled orders excluded; returned items still counted.

### Gross Sales
```DAX
Gross Sales =
SUM(FactSales[GrossAmount])
```
- What: Sales before discount.
- Why: Base for discount analysis.
- Depends on: FactSales[GrossAmount]
- Filter context: Responds to all filters that reach its source tables.
- Assumptions: None beyond the synthetic data.

### Total Cost
```DAX
Total Cost =
SUM(FactSales[Cost])
```
- What: Cost of goods sold.
- Why: Needed for profit.
- Depends on: FactSales[Cost]
- Filter context: Responds to all filters that reach its source tables.
- Assumptions: None beyond the synthetic data.

### Total Profit
```DAX
Total Profit =
[Total Revenue] - [Total Cost]
```
- What: Gross profit.
- Why: Core profitability KPI.
- Depends on: [Total Revenue], [Total Cost]
- Filter context: Responds to all filters that reach its source tables.
- Assumptions: Excludes shipping and marketing.

### Total Orders
```DAX
Total Orders =
DISTINCTCOUNT(FactSales[OrderID])
```
- What: Completed orders.
- Why: Volume KPI.
- Depends on: FactSales[OrderID]
- Filter context: Responds to all filters that reach its source tables.
- Assumptions: None beyond the synthetic data.

### Total Customers
```DAX
Total Customers =
DISTINCTCOUNT(FactSales[CustomerKey])
```
- What: Unique buyers.
- Why: Reach KPI.
- Depends on: FactSales[CustomerKey]
- Filter context: Responds to all filters that reach its source tables.
- Assumptions: None beyond the synthetic data.

### Total Quantity
```DAX
Total Quantity =
SUM(FactSales[Quantity])
```
- What: Units sold.
- Why: Volume KPI.
- Depends on: FactSales[Quantity]
- Filter context: Responds to all filters that reach its source tables.
- Assumptions: None beyond the synthetic data.

### Average Order Value
```DAX
Average Order Value =
DIVIDE([Total Revenue], [Total Orders])
```
- What: Revenue per order.
- Why: Basket size.
- Depends on: [Total Revenue], [Total Orders]
- Filter context: Responds to all filters that reach its source tables.
- Assumptions: None beyond the synthetic data.

### Average Selling Price
```DAX
Average Selling Price =
DIVIDE([Total Revenue], [Total Quantity])
```
- What: Net price per unit.
- Why: Pricing check.
- Depends on: [Total Revenue], [Total Quantity]
- Filter context: Responds to all filters that reach its source tables.
- Assumptions: None beyond the synthetic data.

### Average Line Value
```DAX
Average Line Value =
AVERAGEX(FactSales, FactSales[Revenue])
```
- What: Mean revenue per order line.
- Why: Shows line-level size.
- Depends on: FactSales[Revenue]
- Filter context: Responds to all filters that reach its source tables.
- Assumptions: None beyond the synthetic data.

## 02 Profitability

### Gross Profit Margin %
```DAX
Gross Profit Margin % =
DIVIDE([Total Profit], [Total Revenue])
```
- What: Profit share of revenue.
- Why: Efficiency KPI.
- Depends on: [Total Profit], [Total Revenue]
- Filter context: Responds to all filters that reach its source tables.
- Assumptions: None beyond the synthetic data.

### Shipping Cost
```DAX
Shipping Cost =
CALCULATE(SUM(FactOrders[ShippingCost]), FactOrders[OrderStatus] = "Completed")
```
- What: Shipping cost of completed orders.
- Why: Feeds contribution.
- Depends on: FactOrders[ShippingCost], FactOrders[OrderStatus]
- Filter context: Order grain: product and category filters do not apply.
- Assumptions: None beyond the synthetic data.

### Contribution After Marketing and Shipping
```DAX
Contribution After Marketing and Shipping =
[Total Profit] - [Shipping Cost] - [Marketing Spend]
```
- What: Profit after shipping and campaigns.
- Why: Closest available to net profit.
- Depends on: [Total Profit], [Shipping Cost], [Marketing Spend]
- Filter context: Responds to all filters that reach its source tables.
- Assumptions: No overhead or tax data, so this is not net profit.

### Contribution Margin %
```DAX
Contribution Margin % =
DIVIDE([Contribution After Marketing and Shipping], [Total Revenue])
```
- What: Contribution share of revenue.
- Why: Stands in for net margin, which needs expense data.
- Depends on: [Contribution After Marketing and Shipping], [Total Revenue]
- Filter context: Responds to all filters that reach its source tables.
- Assumptions: None beyond the synthetic data.

### Profit per Order
```DAX
Profit per Order =
DIVIDE([Total Profit], [Total Orders])
```
- What: Average profit per order.
- Why: Unit economics.
- Depends on: [Total Profit], [Total Orders]
- Filter context: Responds to all filters that reach its source tables.
- Assumptions: None beyond the synthetic data.

### Revenue per Customer
```DAX
Revenue per Customer =
DIVIDE([Total Revenue], [Total Customers])
```
- What: Average revenue per buyer.
- Why: Customer value.
- Depends on: [Total Revenue], [Total Customers]
- Filter context: Responds to all filters that reach its source tables.
- Assumptions: None beyond the synthetic data.

### Discount Amount
```DAX
Discount Amount =
SUM(FactSales[DiscountAmount])
```
- What: Value given as discount.
- Why: Margin leakage.
- Depends on: FactSales[DiscountAmount]
- Filter context: Responds to all filters that reach its source tables.
- Assumptions: None beyond the synthetic data.

### Discount %
```DAX
Discount % =
DIVIDE([Discount Amount], [Gross Sales])
```
- What: Weighted discount rate.
- Why: Compare against margin.
- Depends on: [Discount Amount], [Gross Sales]
- Filter context: Responds to all filters that reach its source tables.
- Assumptions: None beyond the synthetic data.

### Line Profit (Iterator)
```DAX
Line Profit (Iterator) =
SUMX(FactSales, FactSales[Revenue] - FactSales[Cost])
```
- What: Row-by-row profit.
- Why: Reconciliation check for Total Profit.
- Depends on: FactSales[Revenue], FactSales[Cost]
- Filter context: Responds to all filters that reach its source tables.
- Assumptions: None beyond the synthetic data.

## 03 Time Intelligence

### Last Data Date
```DAX
Last Data Date =
CALCULATE(MAX(FactSales[Date]), ALL(FactSales))
```
- What: Latest sale in the whole dataset.
- Why: Stops time measures running into empty future dates.
- Depends on: FactSales[Date]
- Filter context: Ignores all filters.
- Assumptions: None beyond the synthetic data.

### Anchor Date
```DAX
Anchor Date =
MIN(MAX(DimDate[Date]), [Last Data Date])
```
- What: Selected end date capped at last data.
- Why: Reference point for period-to-date.
- Depends on: DimDate[Date], [Last Data Date]
- Filter context: Follows the date slicer.
- Assumptions: None beyond the synthetic data.

### MTD Revenue
```DAX
MTD Revenue =
VAR d = [Anchor Date]
RETURN CALCULATE(CALCULATE([Total Revenue], DATESMTD(DimDate[Date])), FILTER(ALL(DimDate), DimDate[Date] = d))
```
- What: MTD revenue at the anchor date.
- Why: Period pacing.
- Depends on: DimDate[Date], [Anchor Date], [Total Revenue]
- Filter context: Replaces date filters; keeps other filters.
- Assumptions: None beyond the synthetic data.

### QTD Revenue
```DAX
QTD Revenue =
VAR d = [Anchor Date]
RETURN CALCULATE(CALCULATE([Total Revenue], DATESQTD(DimDate[Date])), FILTER(ALL(DimDate), DimDate[Date] = d))
```
- What: QTD revenue at the anchor date.
- Why: Period pacing.
- Depends on: DimDate[Date], [Anchor Date], [Total Revenue]
- Filter context: Replaces date filters; keeps other filters.
- Assumptions: None beyond the synthetic data.

### YTD Revenue
```DAX
YTD Revenue =
VAR d = [Anchor Date]
RETURN CALCULATE(CALCULATE([Total Revenue], DATESYTD(DimDate[Date])), FILTER(ALL(DimDate), DimDate[Date] = d))
```
- What: YTD revenue at the anchor date.
- Why: Period pacing.
- Depends on: DimDate[Date], [Anchor Date], [Total Revenue]
- Filter context: Replaces date filters; keeps other filters.
- Assumptions: None beyond the synthetic data.

### Previous Month Revenue
```DAX
Previous Month Revenue =
CALCULATE([Total Revenue], DATEADD(DimDate[Date], -1, MONTH))
```
- What: Revenue one month earlier.
- Why: Monthly comparison.
- Depends on: DimDate[Date], [Total Revenue]
- Filter context: Shifts the current date selection.
- Assumptions: None beyond the synthetic data.

### Previous Year Revenue
```DAX
Previous Year Revenue =
CALCULATE([Total Revenue], SAMEPERIODLASTYEAR(CALCULATETABLE(VALUES(DimDate[Date]), KEEPFILTERS(DimDate[HasData] = 1))))
```
- What: Same dates last year.
- Why: Yearly comparison.
- Depends on: DimDate[Date], DimDate[HasData], [Total Revenue]
- Filter context: Shifts only dates that have data.
- Assumptions: None beyond the synthetic data.

### MoM Growth %
```DAX
MoM Growth % =
VAR d = [Anchor Date]
VAR Cur = CALCULATE([Total Revenue], FILTER(VALUES(DimDate[Date]), DimDate[Date] > EOMONTH(d, -1) && DimDate[Date] <= d))
VAR Prev = CALCULATE([Total Revenue], DATEADD(FILTER(VALUES(DimDate[Date]), DimDate[Date] > EOMONTH(d, -1) && DimDate[Date] <= d), -1, MONTH))
RETURN IF(Prev > 0, DIVIDE(Cur - Prev, Prev))
```
- What: Latest selected month vs the month before, same days.
- Why: Short-term momentum.
- Depends on: DimDate[Date], [Anchor Date], [Total Revenue]
- Filter context: Uses the latest month in context.
- Assumptions: None beyond the synthetic data.

### YoY Growth %
```DAX
YoY Growth % =
VAR d = [Anchor Date]
VAR Cur = CALCULATE([Total Revenue], FILTER(VALUES(DimDate[Date]), YEAR(DimDate[Date]) = YEAR(d) && DimDate[Date] <= d))
VAR Prev = CALCULATE([Total Revenue], SAMEPERIODLASTYEAR(FILTER(VALUES(DimDate[Date]), YEAR(DimDate[Date]) = YEAR(d) && DimDate[Date] <= d)))
RETURN IF(Prev > 0, DIVIDE(Cur - Prev, Prev))
```
- What: Latest selected year vs same dates a year earlier.
- Why: Growth KPI.
- Depends on: DimDate[Date], [Anchor Date], [Total Revenue]
- Filter context: Uses the latest year in context.
- Assumptions: None beyond the synthetic data.

### Profit YoY Growth %
```DAX
Profit YoY Growth % =
VAR d = [Anchor Date]
VAR Cur = CALCULATE([Total Profit], FILTER(VALUES(DimDate[Date]), YEAR(DimDate[Date]) = YEAR(d) && DimDate[Date] <= d))
VAR Prev = CALCULATE([Total Profit], SAMEPERIODLASTYEAR(FILTER(VALUES(DimDate[Date]), YEAR(DimDate[Date]) = YEAR(d) && DimDate[Date] <= d)))
RETURN IF(Prev > 0, DIVIDE(Cur - Prev, Prev))
```
- What: Latest selected year vs same dates a year earlier.
- Why: Growth KPI.
- Depends on: DimDate[Date], [Anchor Date], [Total Profit]
- Filter context: Uses the latest year in context.
- Assumptions: None beyond the synthetic data.

### Rolling 3M Revenue
```DAX
Rolling 3M Revenue =
VAR d = [Anchor Date]
RETURN CALCULATE([Total Revenue], DATESINPERIOD(DimDate[Date], d, -3, MONTH))
```
- What: Revenue in the last 3 months.
- Why: Smooths seasonality.
- Depends on: DimDate[Date], [Anchor Date], [Total Revenue]
- Filter context: Window ends at the anchor date.
- Assumptions: None beyond the synthetic data.

### Rolling 6M Revenue
```DAX
Rolling 6M Revenue =
VAR d = [Anchor Date]
RETURN CALCULATE([Total Revenue], DATESINPERIOD(DimDate[Date], d, -6, MONTH))
```
- What: Revenue in the last 6 months.
- Why: Smooths seasonality.
- Depends on: DimDate[Date], [Anchor Date], [Total Revenue]
- Filter context: Window ends at the anchor date.
- Assumptions: None beyond the synthetic data.

### Rolling 12M Revenue
```DAX
Rolling 12M Revenue =
VAR d = [Anchor Date]
RETURN CALCULATE([Total Revenue], DATESINPERIOD(DimDate[Date], d, -12, MONTH))
```
- What: Revenue in the last 12 months.
- Why: Smooths seasonality.
- Depends on: DimDate[Date], [Anchor Date], [Total Revenue]
- Filter context: Window ends at the anchor date.
- Assumptions: None beyond the synthetic data.

## 04 Ranking

### Product Rank
```DAX
Product Rank =
IF(HASONEVALUE(DimProduct[ProductName]) && [Total Revenue] > 0, RANKX(ALLSELECTED(DimProduct[ProductName]), [Total Revenue]))
```
- What: Product position by revenue.
- Why: Ranking tables.
- Depends on: DimProduct[ProductName], [Total Revenue]
- Filter context: Ranks within the slicer selection.
- Assumptions: None beyond the synthetic data.

### Customer Rank
```DAX
Customer Rank =
IF(HASONEVALUE(DimCustomer[CustomerName]) && [Total Revenue] > 0, RANKX(ALLSELECTED(DimCustomer[CustomerName]), [Total Revenue]))
```
- What: Customer position by revenue.
- Why: Key account view.
- Depends on: DimCustomer[CustomerName], [Total Revenue]
- Filter context: Ranks within selection.
- Assumptions: None beyond the synthetic data.

### Category Rank
```DAX
Category Rank =
IF(ISINSCOPE(DimCategory[Category]), RANKX(ALLSELECTED(DimCategory[Category]), [Total Revenue]))
```
- What: Category position.
- Why: Category ordering.
- Depends on: DimCategory[Category], [Total Revenue]
- Filter context: Blank on totals.
- Assumptions: None beyond the synthetic data.

### Top 5 Product Revenue
```DAX
Top 5 Product Revenue =
CALCULATE([Total Revenue], KEEPFILTERS(TOPN(5, ALLSELECTED(DimProduct[ProductName]), [Total Revenue], DESC)))
```
- What: Revenue of top 5 products only.
- Why: Focuses charts.
- Depends on: DimProduct[ProductName], [Total Revenue]
- Filter context: Other products return blank.
- Assumptions: None beyond the synthetic data.

### Top 10 Product Revenue
```DAX
Top 10 Product Revenue =
CALCULATE([Total Revenue], KEEPFILTERS(TOPN(10, ALLSELECTED(DimProduct[ProductName]), [Total Revenue], DESC)))
```
- What: Revenue of top 10 products only.
- Why: Focuses charts.
- Depends on: DimProduct[ProductName], [Total Revenue]
- Filter context: Other products return blank.
- Assumptions: None beyond the synthetic data.

### Bottom 10 Product Revenue
```DAX
Bottom 10 Product Revenue =
CALCULATE([Total Revenue], KEEPFILTERS(TOPN(10, FILTER(ALLSELECTED(DimProduct[ProductName]), [Total Revenue] > 0), [Total Revenue], ASC)))
```
- What: Revenue of weakest 10 selling products.
- Why: Finds laggards.
- Depends on: DimProduct[ProductName], [Total Revenue]
- Filter context: Unsold products excluded.
- Assumptions: None beyond the synthetic data.

### Top 10 Customer Revenue
```DAX
Top 10 Customer Revenue =
CALCULATE([Total Revenue], KEEPFILTERS(TOPN(10, ALLSELECTED(DimCustomer[CustomerName]), [Total Revenue], DESC)))
```
- What: Revenue of top 10 customers.
- Why: Concentration view.
- Depends on: DimCustomer[CustomerName], [Total Revenue]
- Filter context: Other customers return blank.
- Assumptions: None beyond the synthetic data.

### Selected Top N
```DAX
Selected Top N =
SELECTEDVALUE('Top N'[N], 10)
```
- What: Chosen N.
- Why: Drives dynamic Top N.
- Depends on: Top N[N]
- Filter context: Reads the Top N slicer.
- Assumptions: None beyond the synthetic data.

### Top N Revenue
```DAX
Top N Revenue =
IF([Product Rank] <= [Selected Top N], [Total Revenue])
```
- What: Revenue for products within N.
- Why: Dynamic Top N chart.
- Depends on: [Product Rank], [Selected Top N], [Total Revenue]
- Filter context: Needs product on the axis.
- Assumptions: None beyond the synthetic data.

### Sales Contribution %
```DAX
Sales Contribution % =
DIVIDE([Total Revenue], CALCULATE([Total Revenue], ALLSELECTED()))
```
- What: Share of selected total.
- Why: Mix analysis.
- Depends on: [Total Revenue]
- Filter context: Denominator keeps slicers only.
- Assumptions: None beyond the synthetic data.

### Share within Subcategory %
```DAX
Share within Subcategory % =
IF(ISINSCOPE(DimProduct[ProductName]), DIVIDE([Total Revenue], CALCULATE([Total Revenue], ALLEXCEPT(DimProduct, DimProduct[SubCategoryKey]))))
```
- What: Product share of its subcategory.
- Why: Fair peer comparison.
- Depends on: DimProduct[ProductName], DimProduct[SubCategoryKey], [Total Revenue]
- Filter context: Keeps only the subcategory key filter on product.
- Assumptions: None beyond the synthetic data.

### Pareto Cumulative %
```DAX
Pareto Cumulative % =
VAR r = [Total Revenue]
RETURN IF(r > 0, DIVIDE(SUMX(FILTER(ALLSELECTED(DimProduct[ProductName]), [Total Revenue] >= r), [Total Revenue]), CALCULATE([Total Revenue], ALLSELECTED(DimProduct[ProductName]))))
```
- What: Running revenue share by product rank.
- Why: 80/20 analysis.
- Depends on: DimProduct[ProductName], [Total Revenue]
- Filter context: Needs product on the axis.
- Assumptions: None beyond the synthetic data.

## 05 Customer

### New Customers
```DAX
New Customers =
VAR StartD = MIN(DimDate[Date])
RETURN COUNTROWS(FILTER(VALUES(FactSales[CustomerKey]), LOOKUPVALUE(DimCustomer[First Purchase Date], DimCustomer[CustomerKey], FactSales[CustomerKey]) >= StartD))
```
- What: Buyers whose first purchase falls in the period.
- Why: Acquisition.
- Depends on: DimDate[Date], FactSales[CustomerKey], DimCustomer[First Purchase Date], DimCustomer[CustomerKey]
- Filter context: Responds to all filters that reach its source tables.
- Assumptions: None beyond the synthetic data.

### Returning Customers
```DAX
Returning Customers =
[Total Customers] - [New Customers]
```
- What: Buyers who had bought before the period.
- Why: Retention signal.
- Depends on: [Total Customers], [New Customers]
- Filter context: Responds to all filters that reach its source tables.
- Assumptions: None beyond the synthetic data.

### Repeat Purchase Rate %
```DAX
Repeat Purchase Rate % =
DIVIDE(COUNTROWS(FILTER(VALUES(FactSales[CustomerKey]), CALCULATE(DISTINCTCOUNT(FactSales[OrderID])) > 1)), [Total Customers])
```
- What: Buyers with 2+ orders.
- Why: Loyalty.
- Depends on: FactSales[CustomerKey], FactSales[OrderID], [Total Customers]
- Filter context: Responds to all filters that reach its source tables.
- Assumptions: None beyond the synthetic data.

### Average Purchase Frequency
```DAX
Average Purchase Frequency =
DIVIDE([Total Orders], [Total Customers])
```
- What: Orders per buyer.
- Why: Loyalty depth.
- Depends on: [Total Orders], [Total Customers]
- Filter context: Responds to all filters that reach its source tables.
- Assumptions: None beyond the synthetic data.

### Customer Lifetime Value
```DAX
Customer Lifetime Value =
CALCULATE(DIVIDE([Total Profit], [Total Customers]), REMOVEFILTERS(DimDate))
```
- What: Historical profit per buyer.
- Why: Value vs acquisition cost.
- Depends on: [Total Profit], [Total Customers]
- Filter context: Ignores dates.
- Assumptions: Historical, not predictive.

### Customer Retention Rate %
```DAX
Customer Retention Rate % =
VAR d = [Anchor Date]
VAR Cur = CALCULATETABLE(VALUES(FactSales[CustomerKey]), DATESINPERIOD(DimDate[Date], d, -3, MONTH))
VAR Prev = CALCULATETABLE(VALUES(FactSales[CustomerKey]), DATESINPERIOD(DimDate[Date], EDATE(d, -3), -3, MONTH))
RETURN DIVIDE(COUNTROWS(INTERSECT(Prev, Cur)), COUNTROWS(Prev))
```
- What: Previous quarter buyers who bought again in the latest quarter.
- Why: Retention.
- Depends on: FactSales[CustomerKey], DimDate[Date], [Anchor Date]
- Filter context: Rolling windows ending at anchor date.
- Assumptions: None beyond the synthetic data.

### Cohort Retention %
```DAX
Cohort Retention % =
VAR o = SELECTEDVALUE('Cohort Offset'[Offset])
VAR c = SELECTEDVALUE(DimCustomer[Cohort Month])
VAR t = EDATE(c, o)
VAR Size = CALCULATE([Total Customers], REMOVEFILTERS(DimDate))
VAR Active = CALCULATE([Total Customers], FILTER(ALL(DimDate), YEAR(DimDate[Date]) = YEAR(t) && MONTH(DimDate[Date]) = MONTH(t)))
RETURN IF(NOT ISBLANK(c) && t <= [Last Data Date], DIVIDE(Active, Size))
```
- What: Share of a cohort buying N months after first purchase.
- Why: Cohort analysis.
- Depends on: Cohort Offset[Offset], DimCustomer[Cohort Month], DimDate[Date], [Total Customers], [Last Data Date]
- Filter context: Needs cohort on rows and offset on columns.
- Assumptions: None beyond the synthetic data.

### Signups
```DAX
Signups =
CALCULATE(COUNTROWS(DimCustomer), USERELATIONSHIP(DimCustomer[SignupDate], DimDate[Date]))
```
- What: Accounts created.
- Why: Top of customer lifecycle.
- Depends on: DimCustomer[SignupDate], DimDate[Date]
- Filter context: Activates the inactive signup date link.
- Assumptions: None beyond the synthetic data.

### Active Users
```DAX
Active Users =
DISTINCTCOUNT(FactCustomerActivity[CustomerKey])
```
- What: Customers with any activity.
- Why: Engagement.
- Depends on: FactCustomerActivity[CustomerKey]
- Filter context: Date and customer filters only.
- Assumptions: None beyond the synthetic data.

### Support Tickets
```DAX
Support Tickets =
CALCULATE(COUNTROWS(FactCustomerActivity), FactCustomerActivity[ActivityType] = "Support Ticket")
```
- What: Tickets raised.
- Why: Service quality.
- Depends on: FactCustomerActivity[ActivityType]
- Filter context: Date and customer filters only.
- Assumptions: None beyond the synthetic data.

## 06 Funnel

### Total Visitors
```DAX
Total Visitors =
COUNTROWS(FactWebsiteSessions)
```
- What: Website sessions.
- Why: Funnel top.
- Depends on: none
- Filter context: Date, region, channel, campaign; not product.
- Assumptions: One row is one session, not one unique person.

### Product Views
```DAX
Product Views =
SUM(FactWebsiteSessions[ProductViewed])
```
- What: Sessions reaching Product Views.
- Why: Funnel stage.
- Depends on: FactWebsiteSessions[ProductViewed]
- Filter context: Session filters only.
- Assumptions: Synthetic event data.

### Add to Cart
```DAX
Add to Cart =
SUM(FactWebsiteSessions[AddedToCart])
```
- What: Sessions reaching Add to Cart.
- Why: Funnel stage.
- Depends on: FactWebsiteSessions[AddedToCart]
- Filter context: Session filters only.
- Assumptions: Synthetic event data.

### Checkout Initiated
```DAX
Checkout Initiated =
SUM(FactWebsiteSessions[CheckoutStarted])
```
- What: Sessions reaching Checkout Initiated.
- Why: Funnel stage.
- Depends on: FactWebsiteSessions[CheckoutStarted]
- Filter context: Session filters only.
- Assumptions: Synthetic event data.

### Payment Initiated
```DAX
Payment Initiated =
SUM(FactWebsiteSessions[PaymentStarted])
```
- What: Sessions reaching Payment Initiated.
- Why: Funnel stage.
- Depends on: FactWebsiteSessions[PaymentStarted]
- Filter context: Session filters only.
- Assumptions: Synthetic event data.

### Completed Purchases
```DAX
Completed Purchases =
SUM(FactWebsiteSessions[Purchased])
```
- What: Sessions reaching Completed Purchases.
- Why: Funnel stage.
- Depends on: FactWebsiteSessions[Purchased]
- Filter context: Session filters only.
- Assumptions: Synthetic event data.

### Visitor to View %
```DAX
Visitor to View % =
DIVIDE([Product Views], [Total Visitors])
```
- What: Product Views divided by Total Visitors.
- Why: Locates funnel leaks.
- Depends on: [Product Views], [Total Visitors]
- Filter context: Session filters only.
- Assumptions: None beyond the synthetic data.

### View to Cart %
```DAX
View to Cart % =
DIVIDE([Add to Cart], [Product Views])
```
- What: Add to Cart divided by Product Views.
- Why: Locates funnel leaks.
- Depends on: [Add to Cart], [Product Views]
- Filter context: Session filters only.
- Assumptions: None beyond the synthetic data.

### Cart to Checkout %
```DAX
Cart to Checkout % =
DIVIDE([Checkout Initiated], [Add to Cart])
```
- What: Checkout Initiated divided by Add to Cart.
- Why: Locates funnel leaks.
- Depends on: [Checkout Initiated], [Add to Cart]
- Filter context: Session filters only.
- Assumptions: None beyond the synthetic data.

### Checkout to Payment %
```DAX
Checkout to Payment % =
DIVIDE([Payment Initiated], [Checkout Initiated])
```
- What: Payment Initiated divided by Checkout Initiated.
- Why: Locates funnel leaks.
- Depends on: [Payment Initiated], [Checkout Initiated]
- Filter context: Session filters only.
- Assumptions: None beyond the synthetic data.

### Payment to Purchase %
```DAX
Payment to Purchase % =
DIVIDE([Completed Purchases], [Payment Initiated])
```
- What: Completed Purchases divided by Payment Initiated.
- Why: Locates funnel leaks.
- Depends on: [Completed Purchases], [Payment Initiated]
- Filter context: Session filters only.
- Assumptions: None beyond the synthetic data.

### Overall Conversion %
```DAX
Overall Conversion % =
DIVIDE([Completed Purchases], [Total Visitors])
```
- What: Completed Purchases divided by Total Visitors.
- Why: Locates funnel leaks.
- Depends on: [Completed Purchases], [Total Visitors]
- Filter context: Session filters only.
- Assumptions: None beyond the synthetic data.

### Cart Abandonment %
```DAX
Cart Abandonment % =
1 - DIVIDE([Completed Purchases], [Add to Cart])
```
- What: Carts that never purchase.
- Why: Key leak.
- Depends on: [Completed Purchases], [Add to Cart]
- Filter context: Session filters only.
- Assumptions: None beyond the synthetic data.

### Checkout Abandonment %
```DAX
Checkout Abandonment % =
1 - DIVIDE([Completed Purchases], [Checkout Initiated])
```
- What: Checkouts that never purchase.
- Why: Checkout friction.
- Depends on: [Completed Purchases], [Checkout Initiated]
- Filter context: Session filters only.
- Assumptions: None beyond the synthetic data.

### Funnel Value
```DAX
Funnel Value =
SWITCH(SELECTEDVALUE('Funnel Stage'[StageNo]), 1, [Total Visitors], 2, [Product Views], 3, [Add to Cart], 4, [Checkout Initiated], 5, [Payment Initiated], 6, [Completed Purchases])
```
- What: Count for the current stage.
- Why: Drives the funnel visual.
- Depends on: Funnel Stage[StageNo], [Total Visitors], [Product Views], [Add to Cart], [Checkout Initiated], [Payment Initiated], [Completed Purchases]
- Filter context: Needs Stage on the axis.
- Assumptions: None beyond the synthetic data.

### Stage Conversion %
```DAX
Stage Conversion % =
VAR s = SELECTEDVALUE('Funnel Stage'[StageNo])
RETURN IF(s > 1, DIVIDE([Funnel Value], CALCULATE([Funnel Value], REMOVEFILTERS('Funnel Stage'), 'Funnel Stage'[StageNo] = s - 1)))
```
- What: Conversion from previous stage.
- Why: Stage comparison.
- Depends on: Funnel Stage[StageNo], [Funnel Value]
- Filter context: Blank for first stage.
- Assumptions: None beyond the synthetic data.

### Funnel Drop-off %
```DAX
Funnel Drop-off % =
IF(NOT ISBLANK([Stage Conversion %]), 1 - [Stage Conversion %])
```
- What: Loss from previous stage.
- Why: Prioritises fixes.
- Depends on: [Stage Conversion %]
- Filter context: Blank for first stage.
- Assumptions: None beyond the synthetic data.

## 07 Marketing

### Marketing Spend
```DAX
Marketing Spend =
VAR Visible = CALCULATETABLE(DimCampaign, TREATAS(VALUES(DimMarketingChannel[ChannelKey]), DimCampaign[ChannelKey]))
RETURN SUMX(Visible, VAR s = DimCampaign[StartDate] VAR e = DimCampaign[EndDate]
    VAR Days = COUNTROWS(FILTER(VALUES(DimDate[Date]), DimDate[Date] >= s && DimDate[Date] <= e))
    RETURN DIVIDE(DimCampaign[Spend] * Days, INT(e - s) + 1))
```
- What: Campaign spend pro-rated by selected days.
- Why: ROI and CAC.
- Depends on: DimMarketingChannel[ChannelKey], DimCampaign[ChannelKey], DimCampaign[StartDate], DimCampaign[EndDate], DimDate[Date], DimCampaign[Spend]
- Filter context: Date, channel, campaign. Region and product do not split spend.
- Assumptions: Spend is synthetic and even across campaign days.

### Campaign Revenue
```DAX
Campaign Revenue =
CALCULATE([Total Revenue], KEEPFILTERS(DimCampaign[CampaignKey] <> 0))
```
- What: Revenue tagged to a campaign.
- Why: Campaign impact.
- Depends on: DimCampaign[CampaignKey], [Total Revenue]
- Filter context: Responds to all filters that reach its source tables.
- Assumptions: Attributed, not incremental.

### Campaign Profit
```DAX
Campaign Profit =
CALCULATE([Total Profit], KEEPFILTERS(DimCampaign[CampaignKey] <> 0))
```
- What: Profit tagged to a campaign.
- Why: ROI numerator.
- Depends on: DimCampaign[CampaignKey], [Total Profit]
- Filter context: Responds to all filters that reach its source tables.
- Assumptions: None beyond the synthetic data.

### Marketing ROI %
```DAX
Marketing ROI % =
DIVIDE([Campaign Profit] - [Marketing Spend], [Marketing Spend])
```
- What: Return on campaign spend.
- Why: Budget allocation.
- Depends on: [Campaign Profit], [Marketing Spend]
- Filter context: Responds to all filters that reach its source tables.
- Assumptions: Last-touch attribution.

### Customer Acquisition Cost
```DAX
Customer Acquisition Cost =
DIVIDE([Marketing Spend], [New Customers])
```
- What: Spend per new buyer.
- Why: Compare with lifetime value.
- Depends on: [Marketing Spend], [New Customers]
- Filter context: Responds to all filters that reach its source tables.
- Assumptions: Blended: all new buyers, not only campaign ones.

## 08 Advanced

### Revenue Forecast
```DAX
Revenue Forecast =
VAR LastD = [Last Data Date]
VAR Recent = CALCULATE([Total Revenue], FILTER(ALL(DimDate), DimDate[Date] > EDATE(LastD, -12) && DimDate[Date] <= LastD))
VAR Prior = CALCULATE([Total Revenue], FILTER(ALL(DimDate), DimDate[Date] > EDATE(LastD, -24) && DimDate[Date] <= EDATE(LastD, -12)))
VAR g = DIVIDE(Recent, Prior, 1)
VAR Future = FILTER(VALUES(DimDate[Date]), DimDate[Date] > LastD)
RETURN IF(NOT ISEMPTY(Future), SUMX(Future, VAR x = DimDate[Date] RETURN CALCULATE([Total Revenue], FILTER(ALL(DimDate), DimDate[Date] = EDATE(x, -12))) * g))
```
- What: Seasonal forecast: last year times trailing growth.
- Why: Planning.
- Depends on: DimDate[Date], [Last Data Date], [Total Revenue]
- Filter context: Only future dates.
- Assumptions: Simple method, not a statistical model.

### Profit Forecast
```DAX
Profit Forecast =
VAR LastD = [Last Data Date]
VAR Recent = CALCULATE([Total Profit], FILTER(ALL(DimDate), DimDate[Date] > EDATE(LastD, -12) && DimDate[Date] <= LastD))
VAR Prior = CALCULATE([Total Profit], FILTER(ALL(DimDate), DimDate[Date] > EDATE(LastD, -24) && DimDate[Date] <= EDATE(LastD, -12)))
VAR g = DIVIDE(Recent, Prior, 1)
VAR Future = FILTER(VALUES(DimDate[Date]), DimDate[Date] > LastD)
RETURN IF(NOT ISEMPTY(Future), SUMX(Future, VAR x = DimDate[Date] RETURN CALCULATE([Total Profit], FILTER(ALL(DimDate), DimDate[Date] = EDATE(x, -12))) * g))
```
- What: Seasonal forecast: last year times trailing growth.
- Why: Planning.
- Depends on: DimDate[Date], [Last Data Date], [Total Profit]
- Filter context: Only future dates.
- Assumptions: Simple method, not a statistical model.

### Returned Units
```DAX
Returned Units =
CALCULATE([Total Quantity], FactSales[IsReturned] = 1)
```
- What: Units returned.
- Why: Quality signal.
- Depends on: FactSales[IsReturned], [Total Quantity]
- Filter context: Responds to all filters that reach its source tables.
- Assumptions: None beyond the synthetic data.

### Return Rate %
```DAX
Return Rate % =
DIVIDE([Returned Units], [Total Quantity])
```
- What: Returned share of units.
- Why: Product quality.
- Depends on: [Returned Units], [Total Quantity]
- Filter context: Responds to all filters that reach its source tables.
- Assumptions: None beyond the synthetic data.

### Cancelled Orders
```DAX
Cancelled Orders =
CALCULATE(COUNTROWS(FactOrders), FactOrders[OrderStatus] = "Cancelled")
```
- What: Orders cancelled.
- Why: Lost sales.
- Depends on: FactOrders[OrderStatus]
- Filter context: Order grain: no product filter.
- Assumptions: None beyond the synthetic data.

### Cancellation Rate %
```DAX
Cancellation Rate % =
DIVIDE([Cancelled Orders], COUNTROWS(FactOrders))
```
- What: Cancelled share of orders.
- Why: Operations.
- Depends on: [Cancelled Orders]
- Filter context: No product filter.
- Assumptions: None beyond the synthetic data.

### Ordered Units (All Status)
```DAX
Ordered Units (All Status) =
SUM(FactOrderItems[Quantity])
```
- What: Units ordered including cancelled.
- Why: Demand view.
- Depends on: FactOrderItems[Quantity]
- Filter context: Responds to all filters that reach its source tables.
- Assumptions: None beyond the synthetic data.

### Shipped Orders
```DAX
Shipped Orders =
CALCULATE(COUNTROWS(FactOrders), USERELATIONSHIP(FactOrders[ShipDate], DimDate[Date]), NOT ISBLANK(FactOrders[ShipDate]))
```
- What: Orders by ship date.
- Why: Fulfilment.
- Depends on: FactOrders[ShipDate], DimDate[Date]
- Filter context: Activates the ship date link.
- Assumptions: None beyond the synthetic data.

### Selected KPI
```DAX
Selected KPI =
SWITCH(SELECTEDVALUE('KPI Selector'[KPI], "Revenue"), "Revenue", [Total Revenue], "Profit", [Total Profit], "Orders", [Total Orders], "Customers", [Total Customers], "Units", [Total Quantity])
```
- What: Metric chosen in the slicer.
- Why: Dynamic KPI switching.
- Depends on: KPI Selector[KPI], [Total Revenue], [Total Profit], [Total Orders], [Total Customers], [Total Quantity]
- Filter context: Reads the KPI slicer.
- Assumptions: None beyond the synthetic data.

### Scenario Extra Discount
```DAX
Scenario Extra Discount =
SELECTEDVALUE('Discount Scenario'[Discount], 0)
```
- What: What-if value.
- Why: Scenario input.
- Depends on: Discount Scenario[Discount]
- Filter context: Reads the what-if slicer.
- Assumptions: None beyond the synthetic data.

### Scenario Revenue
```DAX
Scenario Revenue =
[Total Revenue] - [Gross Sales] * [Scenario Extra Discount]
```
- What: Revenue with extra discount.
- Why: What-if.
- Depends on: [Total Revenue], [Gross Sales], [Scenario Extra Discount]
- Filter context: Responds to all filters that reach its source tables.
- Assumptions: Sales volume stays the same.

### Scenario Profit
```DAX
Scenario Profit =
[Scenario Revenue] - [Total Cost]
```
- What: Profit with extra discount.
- Why: What-if.
- Depends on: [Scenario Revenue], [Total Cost]
- Filter context: Responds to all filters that reach its source tables.
- Assumptions: Sales volume stays the same.

## 09 Titles

### Title Page 1
```DAX
Title Page 1 =
"Executive Sales Overview | " & FORMAT(MIN(DimDate[Date]), "mmm yyyy") & " to " & FORMAT([Anchor Date], "mmm yyyy")
```
- What: Page heading with period.
- Why: Dynamic title.
- Depends on: DimDate[Date], [Anchor Date]
- Filter context: Follows the date slicer.
- Assumptions: None beyond the synthetic data.

### Title Page 2
```DAX
Title Page 2 =
"Sales and Product Performance | " & FORMAT(MIN(DimDate[Date]), "mmm yyyy") & " to " & FORMAT([Anchor Date], "mmm yyyy")
```
- What: Page heading with period.
- Why: Dynamic title.
- Depends on: DimDate[Date], [Anchor Date]
- Filter context: Follows the date slicer.
- Assumptions: None beyond the synthetic data.

### Title Page 3
```DAX
Title Page 3 =
"Customer and Funnel Analysis | " & FORMAT(MIN(DimDate[Date]), "mmm yyyy") & " to " & FORMAT([Anchor Date], "mmm yyyy")
```
- What: Page heading with period.
- Why: Dynamic title.
- Depends on: DimDate[Date], [Anchor Date]
- Filter context: Follows the date slicer.
- Assumptions: None beyond the synthetic data.

### Title Page 4
```DAX
Title Page 4 =
"Advanced Business Intelligence | " & FORMAT(MIN(DimDate[Date]), "mmm yyyy") & " to " & FORMAT([Anchor Date], "mmm yyyy")
```
- What: Page heading with period.
- Why: Dynamic title.
- Depends on: DimDate[Date], [Anchor Date]
- Filter context: Follows the date slicer.
- Assumptions: None beyond the synthetic data.

### Title Product Detail
```DAX
Title Product Detail =
"Product Detail: " & SELECTEDVALUE(DimProduct[ProductName], "All products")
```
- What: Drill-through heading.
- Why: Dynamic title.
- Depends on: DimProduct[ProductName]
- Filter context: Follows the drilled product.
- Assumptions: None beyond the synthetic data.
