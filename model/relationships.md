# Cədvəl əlaqələri

| From | To | Kardinallıq | Filter istiqaməti | Aktiv |
|---|---|---|---|---|
| Employees[Department] | Departments[Department] | Many to one | Single | Bəli |
| Quota[Department] | Departments[Department] | Many to one | Single | Bəli |
| Employees[Birth Date] | LocalDateTable[Date] | Many to one | Single | Bəli |
| Employees[Hire Date] | LocalDateTable[Date] | Many to one | Single | Bəli |
| Employees[Termination Date] | LocalDateTable[Date] | Many to one | Single | Bəli |
| Employees[Updated On] | LocalDateTable[Date] | Many to one | Single | Bəli |

![Data modeli](model.svg)
