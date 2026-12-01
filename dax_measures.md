# Week 3 – Day 2: DAX Basics

## DAX Expressions

### Expression 1: CALCULATE()

CALCULATE() evaluates an expression after applying specific filters.

dax
Total Sales =
SUM(Orders[Sales])

Sales in 2025 =
CALCULATE(
    [Total Sales],
    YEAR(Orders[Order Date]) = 2025
)


The first expression calculates total sales. The second uses CALCULATE() to calculate sales for 2025 only.

### Expression 2: Year-to-Date Sales (DATESYTD)

Calculates total sales from the beginning of the year up to the selected date.

dax
YTD Sales =
CALCULATE(
    [Total Sales],
    DATESYTD('Date'[Date])
)

This measure calculates cumulative sales from January 1 up to the current date in the selected filter context.


### Expression 3: Running Total Measure

Calculates cumulative sales over time.

dax
Running Total Sales =
CALCULATE(
    [Total Sales],
    FILTER(
        ALL('Date'[Date]),
        'Date'[Date] <= MAX('Date'[Date])
    )
)

This measure adds sales from the earliest available date up to the current date. It is useful for tracking business growth over time.

### Expression 4: Running Total Using EARLIER()

Creates a cumulative sales calculated column using row context.

dax
Running Total Column =
SUMX(
    FILTER(
        Orders,
        Orders[Order Date] <= EARLIER(Orders[Order Date])
    ),
    Orders[Sales]
)


EARLIER() accesses the value from an earlier row context. It helps compare the current row's date with other rows to calculate cumulative sales.


### Expression 5: Profit Margin Percentage
Calculates the percentage of sales that represents profit.

dax
Profit Margin % =
DIVIDE(
    Orders[Profit],
    Orders[Sales],
    0
) * 100


This calculated column divides profit by sales and multiplies the result by 100 to get the profit margin percentage. DIVIDE() safely handles division by zero.



## Context Transition in DAX

### Row Context
Row context evaluates an expression for each individual
row in a table. It is commonly used in calculated columns.

### Filter Context
Filter context evaluates an expression based on active
filters, slicers and report selections.

### Context Transition
Context transition occurs when CALCULATE() converts
an existing row context into a filter context.

For example, CALCULATE() inside a calculated column
converts the current row into filters before evaluating
the expression.

### Difference Between Measures and Calculated Columns

- Measures are calculated dynamically based on report filters.
- Calculated columns are evaluated for each row and stored
  in the data model.
- Measures are useful for KPIs and aggregated calculations.
- Calculated columns are useful for row-level calculations
  and categorisation.


## Real-World Applications

DAX is widely used in business reporting and analytics.

- Sales teams use it to calculate total and monthly sales.
- Finance teams use it to track profit and profit margins.
- HR teams use it to calculate employee counts and attrition rates.
- Management teams use YTD and running totals to monitor business performance.
