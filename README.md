# Smart City Bike Sharing Analytics

An end-to-end **Microsoft Power BI Desktop** analytics solution examining station capacity, dock availability, operational uptime (`OPEN` vs. `CLOSED`), terminal infrastructure (`banking` kiosks and `bonus` stations), and chronological/geographic patterns across European bike-sharing networks including **Lyon**, **Toulouse**, **Bruxelles-Capitale**, **Valence**, **Seville**, **Luxembourg**, **Marseille**, **Nantes**, **Dublin**, and **Ljubljana**.

---

## Dashboard Preview

![Smart City Bike Sharing Analytics Dashboard](dashboard.png)

*(Note: If you save the screenshot inside a `screenshots/` folder instead of the main repository root, update the path to `screenshots/dashboard.png` and match your exact file extension such as `.png` or `.jpg`.)*

---

## Project Overview

Urban bike-sharing networks face recurring operational imbalances—such as dock saturation during peak drop-offs, empty racks during morning commutes, and reduced station availability when payment terminals require maintenance. This project builds a clean star-schema model and an interactive Power BI dashboard to help operations teams and mobility planners monitor capacity and uptime at a glance.

### Key Business Questions Addressed
* **Capacity Bottlenecks:** Where do full racks (no free stands) or empty racks (no available bikes) create user friction across cities and years?
* **Infrastructure & Uptime:** How does station availability (`OPEN` vs. `CLOSED`) compare across terminals with `banking` kiosks and `bonus` incentives?
* **Temporal & Geographic Trends:** How do available bike counts and availability percentages shift across `Year-Month` and across mapped station coordinates (`Latitude` and `Longitude`)?

---

## Data Model & Star Schema Architecture

* **Fact Table (`Fact_Station_Snapshots`):** Stores snapshot capacity telemetry (`bike_stands`, `available_bikes`, `available_bike_stands`, and related snapshot keys).
* **Staging Query (`Bike_Stations_Staging`):** Handles Power Query cleaning and shaping with **Enable load** disabled so raw staging records do not duplicate data or bloat the report model.
* **Dimension Tables:**
  * `Dim_city`: City attributes (`City Name`) linked via an active one-to-many (`1:*`) relationship.
  * `Dim_Station`: Station metadata (`Station Key`, `name`, `Number`, `address`, `status`, `banking`, `bonus`, `Latitude`, and `Longitude`), with coordinates categorized as **Latitude** and **Longitude** and set to **Don't summarize**.
  * `Dim_Date`: Calendar dimension (`Date`, `Year`, `Quarter`, `Month Number`, `Month Name` sorted by `Month Number`, and `Year-Month`).
* **Measures Table (`_Measures`):** Centralized DAX measures organized into display folders (`core capacity`, `Station Status`, and `year over year comparision`).

---

## Key DAX Measures

* **Core Capacity (`core capacity`):**
  * `Total Bike Stands` = `SUM(Fact_Station_Snapshots[bike_stands])`
  * `Total Available Bikes` = `SUM(Fact_Station_Snapshots[available_bikes])`
  * `Total Available Stands` = `SUM(Fact_Station_Snapshots[available_bike_stands])`
  * `Unaccounted Docks` = `[Total Bike Stands] - ([Total Available Bikes] + [Total Available Stands])`
  * `Bike Availability %` = `DIVIDE([Total Available Bikes], [Total Bike Stands], 0)`
  * `Dock Availability %` = `DIVIDE([Total Available Stands], [Total Bike Stands], 0)`
* **Station Status (`Station Status`):**
  * `Total Station Records` = `COUNTROWS(Fact_Station_Snapshots)`
  * `Open Station Rate %` = `DIVIDE(CALCULATE([Total Station Records], Dim_Station[status] = "OPEN"), [Total Station Records], 0)`
* **Year-over-Year (`year over year comparision`):**
  * `PY Bike Availability %` = `CALCULATE([Bike Availability %], SAMEPERIODLASTYEAR(Dim_Date[Date]))`
  * `YoY Availability Delta %` = `[Bike Availability %] - [PY Bike Availability %]`

---

## Dashboard Components

* **Interactive Slicers & Reset Filters Bookmark:** Slicers for `City Name`, `status`, `Year`, and `Month Name`, paired with a `Reset Filters` button linked to a bookmark (`Data` enabled) for one-click slicer resets.
* **KPI Cards:** Summary cards for station records (`2,856`), total bike stands, available bikes (`19,646`), available stands, bike availability %, and open station rate % (`92.8%`).
* **Top 10 Cities by Station Count:** Horizontal bar chart ranking leading hubs led by **Lyon** (`448`), **Toulouse** (`431`), **Bruxelles-Capitale** (`357`), **Valence** (`278`), and **Seville** (`271`).
* **Bike vs. Dock Availability Breakdown:** Stacked comparison of `[Total Available Bikes]`, `[Total Available Stands]`, and `[Unaccounted Docks]` across cities or years.
* **Station Status & Infrastructure Breakdown:** `OPEN` vs. `CLOSED` status comparison paired with a stepped matrix grouping `banking` and `bonus` across `[Total Station Records]`, `[Total Available Bikes]`, and `[Open Station Rate %]`.
* **Time Trend Combo Chart (`Dim_Date`):** Line and clustered column chart tracking `[Total Available Bikes]` (primary Y-axis) and `[Bike Availability %]` (secondary Y-axis) chronologically across `Year-Month`.
* **Geographic Station Distribution & Capacity Map:** Coordinate map plotting `Dim_Station[Latitude]` and `Dim_Station[Longitude]` sized by capacity with tooltips showing `name`, `Station Key`, `Total Bike Stands`, `Total Available Bikes`, and `Bike Availability %`.

---

## Key Highlights & Findings

* **Top-City Footprint:** Lyon (`448`), Toulouse (`431`), and Bruxelles-Capitale (`357`) account for over 43% of the `2,856` tracked station records.
* **Banking vs. Non-Banking Uptime:** Stations without banking kiosks (`banking = False`, `2,520` records) show a `95.4%` open rate, compared to `72.9%` for stations with banking kiosks (`banking = True`, `336` records), pointing to terminal maintenance focus areas.
* **Capacity Integrity:** Tracking `[Unaccounted Docks]` alongside active bikes and stands highlights locked, offline, or maintenance docks without skewing availability calculations.

---

## Repository Contents

* `*.pbix` — Power BI Desktop report file with star-schema model and DAX measures
* `Project_Documentation.pdf` — Full project documentation report
* `dashboard.png` — Power BI dashboard preview screenshot

---

## Tools & Skills

**Microsoft Power BI Desktop** · **Power Query** · **Star Schema Modeling** · **DAX** · **Geographic Mapping** · **Bookmarks & Interactive UX**
