# DAX ölçüləri

## Measures1_

### Active Employees
```dax
Active Employees = CALCULATE(COUNT(Employees[Employee Status]), Employees[Employee Status] = "Active")
```

### Approved Headcount
```dax
Approved Headcount = CALCULATE(sum(Quota[Approved Headcount]), Quota[Year]= 2026)
```

### Vacancies
```dax
Vacancies = CALCULATE([Approved Headcount]- [Active Employees])
```

### Vacancy %
```dax
Vacancy % = Divide([Vacancies],[Approved Headcount])
```

### Vacancy Status
```dax
Vacancy Status = SWITCH(true,
    [Vacancy %]>= 0.1, "Kritik",
    [Vacancy %]>= 0.07, "Diqqət",
    "Normal")
```

### Avg Salary
```dax
Avg Salary = AVERAGEX(Employees, IF(AND(Employees[Employee Status]="Active", Employees[Salary Check]<>"Invalid"),Employees[Salary],BLANK()))
```

### Total Payroll
```dax
Total Payroll = Sumx(Employees, IF(AND(Employees[Employee Status]="Active", Employees[Salary Check]<>"Invalid"), Employees[Salary], 0 ))
```

### Female %
```dax
Female % = Divide(SUMX(Employees,If(AND(Employees[Gender] = "Female", Employees[Employee Status]= "Active"),1,0)),[Active Employees])
```

## Measures2_

### Hiring Quota 2026
```dax
Hiring Quota 2026 = CALCULATE(SUM(Quota[Hiring Quota]), Quota[Year] = 2026)
```

### Hires 2026
```dax
Hires 2026 = SUMX(Employees, IF(Employees[Hire Year]= 2026,1,0))
```

### Quota FIll %
```dax
Quota FIll % = DIVIDE([Hires 2026],[Hiring Quota 2026])
```

### LinkedIn Hires
```dax
LinkedIn Hires = SUMX(Employees,IF(AND(Employees[Recruitment Channel]= "LinkedIn",Employees[Hire Year]=2026),1,0))
```

### LinkedIn Share %
```dax
LinkedIn Share % = DIVIDE([LinkedIn Hires], [Hires 2026])
```

### Quota Status
```dax
Quota Status = SWITCH(true,
    [Quota FIll %]= 1,"Plan dolub",
    [Quota FIll %]= 0.7, "Normal",
    "Geri qalır")
```

### Hires This Month
```dax
Hires This Month = SUMX(Employees, IF(AND(Employees[Hire Date].[Year]=2026, Employees[Hire Date].[MonthNo]=10),1,0))
```

### Exits This Month
```dax
Exits This Month = SUMX(Employees, IF(AND(Employees[Termination Date].[Year]=2026, Employees[Termination Date].[MonthNo]=10),1,0))
```

### Active Hires 2026
```dax
Active Hires 2026 = SUMX(Employees,If(And(Employees[Hire Date].[Year]=2026,Employees[Employee Status]= "Active"),1,0))
```

### Retention %
```dax
Retention % = DIVIDE([Active Hires 2026],[Hires 2026])
```

### Retention Status
```dax
Retention Status = If([Retention %]< 0.8, "Risk",
    "Normal")
```

## Measures3_

### Hires 2025
```dax
Hires 2025 = SUMX(Employees, IF(Employees[Hire Year]= 2025,1,0))
```

### Accepted Count
```dax
Accepted Count = COUNT(Quota[Hiring Quota])
```

### Hires 2025 YTD
```dax
Hires 2025 YTD = CALCULATE (
    DISTINCTCOUNT ( Employees[Employee ID] ),
    Employees[Hire Date] >= DATE ( 2025, 1, 1 ),
    Employees[Hire Date] <= DATE ( 2025, 10, 19 )
)
```

### Hires Fərq %
```dax
Hires Fərq % = DIVIDE(CALCULATE (
    DISTINCTCOUNT ( Employees[Employee ID] ),
    Employees[Hire Date] >= DATE ( 2026, 1, 1 ),
    Employees[Hire Date] <= DATE ( 2026, 10, 19 )
),[Hires 2025 YTD]) - 1
```

### Hires Trend
```dax
Hires Trend = If([Hires 2025 YTD]<[Hires 2026],"▲ artım", "▲ azalma")
```

### Exits 2026
```dax
Exits 2026 = SUMX(Employees, IF((Employees[Termination Date].[Year]=2026),1))
```

### Exit 2025 YTD
```dax
Exit 2025 YTD = CALCULATE (
    DISTINCTCOUNT ( Employees[Employee ID] ),
    Employees[Termination Date] >= DATE ( 2025, 1, 1 ),
    Employees[Termination Date] <= DATE ( 2025, 10, 19 )
)
```

### Exits 2025
```dax
Exits 2025 = SUMX(Employees, IF((Employees[Termination Date].[Year]=2025),1,0))
```

### Exits Fərq
```dax
Exits Fərq = DIVIDE([Exits 2026],[Exit 2025 YTD]) -1
```

### Exits Trend
```dax
Exits Trend = If([Exit 2025 YTD]<[Exits 2026],"▲ artım", "▲ azalma")
```

### Net Growth 2026
```dax
Net Growth 2026 = [Hires 2026] - [Exits 2026]
```

### Net Growth 2025
```dax
Net Growth 2025 = [Hires 2025 YTD] - [Exit 2025 YTD]
```

### Net Fərq %
```dax
Net Fərq % = DIVIDE([Net Growth 2026],[Net Growth 2025]) - 1
```

### Net Trend
```dax
Net Trend = If([Net Growth 2025]<[Net Growth 2026],"▲ artım", "▲ azalma")
```

### Exit Rate %
```dax
Exit Rate % = DIVIDE([Exits 2026],[Active Employees])
```
