# Transportation & Mobility Dashboard (Power BI)

An operations view of a regional delivery fleet with five depots. It shows where vehicles stand idle, where deliveries run late, and which vehicle types cost the most per kilometre.

![Overview page](images/01_overview.jpg)

## The business question
Fleet utilisation and on-time delivery are both just below target. Should the fleet buy more vehicles, or use the ones it has better?

## Dataset
This is **synthetic data**. Vehicles (VH-0001…), drivers (DRV-001…) and depots are fictional codes, and there are no real companies, brands or people.
- **TMS trip extracts:** 24 monthly CSV files (Dec 2024 – Nov 2026), about 74,000 trips: planned and actual km, stops, on-time stops, driver hours, fuel or energy cost
- **Fleet days:** each vehicle's status (Active or Idle) on every working day
- **Maintenance work orders:** 2,305 jobs, with cost and downtime hours
- **Master data:** 5 depots, 4 vehicle types, 201 vehicles, 222 drivers
- **Documentation:** a data dictionary and KPI definitions are included in the Excel workbook

## How it was built
- **Power Query:** the monthly trip CSVs are combined with "From Folder", and fields are renamed to business names.
- **Data model:** a star schema. Trips, Fleet Days and Maintenance share Calendar, Depot, Vehicle Type and Vehicle dimensions through 13 one-to-many relationships.
- **Period Selector:** a helper table drives 3M, 6M, 12M and 24M buttons, counting back from the latest month.
- **DAX:** around 20 measures, including utilisation, on-time delivery, route efficiency, fuel and total cost per km, downtime and driver productivity, plus traffic-light colour measures.

## Pages
| Page | What it shows |
|---|---|
| Overview | 7 KPIs, utilisation and on-time trend, km by vehicle type, on-time by depot, cost per km, downtime |
| Depots & Vehicles | Utilisation and route efficiency by depot, depot scorecard |
| About the data | Sources, model, measure definitions and key findings |

## Key findings (Dec 2025 – Nov 2026)
- **Service:** utilisation is **74.3%** against a 75% target, and on-time delivery **92.8%** against 95%.
- **Berlin South is overloaded:** it has the highest utilisation (78.2%) but the worst on-time rate (89.9%) and route efficiency (86.7%).
- **Leipzig has spare capacity:** its utilisation is only 67.8%.
- **Cost:** electric vans cost **€0.09 per km**, against €0.46 for 18t trucks.
- **Seasonality:** winter brings more downtime and lower punctuality across all depots.

## Recommendations
1. Move under-used vehicles from Leipzig to Berlin South before leasing new ones.
2. Re-plan Berlin South routes, and track planned against actual km weekly.
3. Expand electric vans on dense urban routes, and schedule preventive maintenance in autumn.

## Files
| File | Description |
|---|---|
| `Transport_Fleet_Dashboard.pbix` | Power BI report (open with Power BI Desktop, which is free) |
| `Transport_Fleet_Dashboard.pdf` | All three pages as a PDF |
| `Transport_Fleet_Data.zip` | Trip CSVs plus the master workbook with its data dictionary |
| `Transport_Portfolio_Theme.json` | Power BI theme file |
| `images/` | Screenshots of each page |

To refresh the report on your own computer, unzip the data and update the folder path in Power Query (**Transform data → Data source settings**).

## Author
**Biji Chellappan**, Business & Data Analytics Professional
[LinkedIn](https://www.linkedin.com/in/biji-chellappan-801b0a24/) · [Portfolio](https://biji-sales-coordinator.netlify.app/)
