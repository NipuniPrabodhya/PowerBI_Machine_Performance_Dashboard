\# Industrial Machine Performance \& OEE Dashboard



\## Overview

A Power BI dashboard developed to monitor industrial machine performance, production efficiency, downtime, energy consumption, and OEE.



The project simulates a smart manufacturing environment with multiple machines, production lines, and shifts.



\## Key Features

\- Overall Equipment Effectiveness (OEE)

\- Availability, Performance, and Quality KPIs

\- Machine runtime vs downtime analysis

\- Production target vs actual output

\- Downtime reason analysis

\- Energy consumption monitoring

\- Defect rate monitoring

\- Machine-level OEE comparison

\- Production trend analysis

\- Interactive filters for machine, production line, and shift



\## Tools \& Technologies

\- Microsoft Power BI

\- Power Query

\- DAX

\- CSV dataset



\## Key DAX Measures



```DAX

Availability % =

DIVIDE(

&#x20;   SUM(machine\_production\_data\[Runtime\_Min]),

&#x20;   SUM(machine\_production\_data\[Planned\_Time\_Min]),

&#x20;   0

)



Performance % =

DIVIDE(

&#x20;   SUM(machine\_production\_data\[Actual\_Quantity]),

&#x20;   SUM(machine\_production\_data\[Target\_Quantity]),

&#x20;   0

)



Quality % =

DIVIDE(

&#x20;   SUM(machine\_production\_data\[Actual\_Quantity]) -

&#x20;   SUM(machine\_production\_data\[Defect\_Quantity]),

&#x20;   SUM(machine\_production\_data\[Actual\_Quantity]),

&#x20;   0

)



OEE % =

\[Availability %] \* \[Performance %] \* \[Quality %]





Skills



Power BI | DAX | Power Query | Data Visualization | Manufacturing Analytics | OEE | KPI Development | Data Analysis

