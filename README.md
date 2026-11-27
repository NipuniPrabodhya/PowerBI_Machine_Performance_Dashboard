# 🏭 Industrial Machine Performance & OEE Dashboard

![Power BI](https://img.shields.io/badge/Power%20BI-Data%20Visualization-F2C811?logo=powerbi&logoColor=black)
![DAX](https://img.shields.io/badge/DAX-KPI%20Measures-2563EB)
![Power Query](https://img.shields.io/badge/Power%20Query-Data%20Preparation-008272)
![Industry 4.0](https://img.shields.io/badge/Industry%204.0-Smart%20Manufacturing-16A085)

An interactive **Microsoft Power BI dashboard** for monitoring industrial machine performance, production efficiency, downtime, quality, energy consumption, and **Overall Equipment Effectiveness (OEE)**. The project uses a simulated manufacturing dataset covering multiple machines, production lines, and shifts to support data-driven operational analysis.

## 📌 Project Overview

Manufacturing operations rely on reliable performance indicators to identify production losses, reduce unplanned downtime, and improve equipment utilization. This dashboard brings key production and machine KPIs into one interactive report, allowing users to compare performance and explore operational trends.

**Project objectives:**
- Evaluate machine efficiency using OEE and its Availability, Performance, and Quality components.
- Compare actual production output against planned targets.
- Identify major downtime reasons and monitor runtime versus downtime.
- Track defects and energy usage to support operational improvements.
- Analyze results by machine, production line, and shift.

## ✨ Key Features

| Area | Dashboard capability |
| --- | --- |
| **OEE Monitoring** | Calculate and compare equipment effectiveness across machines. |
| **Production Analysis** | Compare target quantities with actual production and review trends. |
| **Availability Tracking** | Analyze runtime, planned time, and downtime. |
| **Quality Monitoring** | Evaluate good output and defect quantities. |
| **Downtime Analysis** | Examine downtime events and reasons. |
| **Energy Monitoring** | Review energy consumption as part of operational performance. |
| **Interactive Analysis** | Filter dashboard visuals by machine, production line, and shift. |

## 🖼️ Dashboard Preview

Dashboard screenshots are available in the [`screenshots/`](./screenshots/) folder.

> To display screenshots directly in this README, add Markdown image links using the **exact filenames** uploaded to that folder. Example: `![Dashboard Overview](screenshots/your-screenshot-filename.png)`.

## 🛠️ Tools & Technologies

- **Microsoft Power BI Desktop** — interactive reports, charts, and slicers.
- **Power Query** — data preparation and transformation.
- **DAX (Data Analysis Expressions)** — calculated KPIs and OEE measures.
- **CSV** — source data for the simulated manufacturing environment.
- **Manufacturing analytics** — OEE, downtime, production, quality, and energy performance analysis.

## 📐 Key DAX Measures

The dashboard calculates OEE from three supporting measures. The following formulas reflect the project's documented implementation.

**Availability** — share of planned production time spent running:

```dax
Availability % =
DIVIDE(
    SUM(machine_production_data[Runtime_Min]),
    SUM(machine_production_data[Planned_Time_Min]),
    0
)
```

**Performance** — actual production relative to the target:

```dax
Performance % =
DIVIDE(
    SUM(machine_production_data[Actual_Quantity]),
    SUM(machine_production_data[Target_Quantity]),
    0
)
```

**Quality** — proportion of output that is not defective:

```dax
Quality % =
DIVIDE(
    SUM(machine_production_data[Actual_Quantity])
        - SUM(machine_production_data[Defect_Quantity]),
    SUM(machine_production_data[Actual_Quantity]),
    0
)
```

**Overall Equipment Effectiveness:**

```dax
OEE % =
[Availability %] * [Performance %] * [Quality %]
```

> **Formatting note:** These measures return ratios (for example, `0.85`). Format them as **Percentage** in Power BI to display `85%`. The Performance formula measures target attainment; standard OEE performance calculations may additionally consider ideal cycle time, depending on the dataset.

## 📁 Repository Structure

```text
PowerBI_Machine_Performance_Dashboard/
├── dashboard/       # Power BI report files
├── data/            # Manufacturing data files
├── screenshots/     # Dashboard images
└── README.md        # Project documentation
```

## 🚀 Getting Started

1. **Clone the repository:**

   ```bash
   git clone https://github.com/NipuniPrabodhya/PowerBI_Machine_Performance_Dashboard.git
   ```

2. **Open the Power BI report:** Find the `.pbix` file inside the `dashboard/` folder and open it with [Microsoft Power BI Desktop](https://www.microsoft.com/en-us/power-platform/products/power-bi/desktop).
3. **Update the data source if necessary:** If Power BI reports a missing CSV path, open **Transform data → Data source settings** and point it to the dataset in `data/`.
4. **Explore the report:** Review KPIs, compare machine performance, and use slicers to filter production lines and shifts.

## 💡 Practical Applications

This project demonstrates how business intelligence can support **smart manufacturing and Industry 4.0** initiatives through:

- Operational performance monitoring and reporting.
- Data-driven identification of downtime and production losses.
- Equipment effectiveness benchmarking.
- Production quality and energy consumption tracking.

**Scope:** This is a dashboard built around a *simulated manufacturing dataset*. It is not presented as a live industrial sensor integration or predictive-maintenance system.

## 🔮 Potential Enhancements

- Connect live data from PLCs, IoT gateways, or manufacturing databases.
- Schedule automated refreshes through Power BI Service.
- Add predictive maintenance indicators and anomaly detection.
- Introduce more detailed energy-efficiency and shift-level comparisons.

## 👩‍💻 Author

**Nipuni Prabodhya**  
GitHub: [@NipuniPrabodhya](https://github.com/NipuniPrabodhya)

---

*Built to demonstrate Power BI reporting, DAX-based KPI development, and manufacturing performance analysis.*
