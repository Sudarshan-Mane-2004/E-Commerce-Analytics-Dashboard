# Calculated columns

## DimCustomer[First Purchase Date]
```DAX
CALCULATE(MIN(FactSales[Date]))
```

## DimCustomer[Cohort Month]
```DAX
IF(NOT ISBLANK(DimCustomer[First Purchase Date]), DATE(YEAR(DimCustomer[First Purchase Date]), MONTH(DimCustomer[First Purchase Date]), 1))
```

## DimCustomer[Age Band]
```DAX
SWITCH(TRUE(), DimCustomer[Age] < 25, "18-24", DimCustomer[Age] < 35, "25-34", DimCustomer[Age] < 45, "35-44", DimCustomer[Age] < 55, "45-54", "55+")
```

## DimCustomer[Customer Segment]
```DAX
VAR Orders = CALCULATE(DISTINCTCOUNT(FactSales[OrderID]))
VAR Spend = CALCULATE(SUM(FactSales[Revenue]))
RETURN SWITCH(TRUE(), Orders = 0, "No Purchase", Orders >= 4 && Spend >= 50000, "Champion", Orders >= 4, "Loyal", Orders >= 2, "Repeat", "One-time")
```

## DimProduct[Price Band]
```DAX
SWITCH(TRUE(), DimProduct[ListPrice] < 1000, "Budget", DimProduct[ListPrice] < 5000, "Mid", "Premium")
```

## DimProduct[ABC Class]
```DAX
VAR Mine = CALCULATE(SUM(FactSales[Revenue]))
VAR AllRev = SUM(FactSales[Revenue])
VAR Above = SUMX(FILTER(ALL(DimProduct[ProductKey]), CALCULATE(SUM(FactSales[Revenue])) >= Mine), CALCULATE(SUM(FactSales[Revenue])))
VAR Share = DIVIDE(Above, AllRev)
RETURN IF(Share <= 0.8, "A", IF(Share <= 0.95, "B", "C"))
```
