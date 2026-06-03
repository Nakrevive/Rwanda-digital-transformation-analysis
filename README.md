
Rwanda Digital Transformation Analysis (2010 - 2024)

 Project Overview
 
This business intelligence dashboard tracks the velocity of Rwanda's shift into a digital-first economy over a 14-year period. It evaluates infrastructure scaling, device accessibility, and systemic adoption dynamics across the country.

 Dashboard Preview
![Rwanda Digital Dashboard](dashboard_preview.png)

Note: Download the raw `.xlsx` file from this repository to view the full interactive Pivot Tables.

---

 Data Engineering & ETL Pipeline
 
The raw data arrived as a series of separate global files containing data points from hundreds of countries with highly academic, verbose metrics. 

Extraction: Engineered an automated data pipeline using Excel Power Query to aggregate multiple separate multi-country source sheets from a single root directory.

Transformation: Filtered out global data noise to precisely isolate and scope the Rwandan context. 

Normalization: Converted raw, complex meta-descriptions into database-ready, standardized metric classifications utilizing string-matching conditional logic loops (`IF/ELSE` patterns in Power Query).

---

Key Analytical Insights

Mobile-First Infrastructure: Individual internet usage scales drastically faster than structural household penetration, proving that Rwanda completely bypassed traditional landline architecture to become a mobile-first digital network.

The Device Gateway: The sharp upward inflection point in internet adoption correlates directly with the rise of mobile and smartphone accessibility across the country.

---

Interactive Dashboard Architecture

The final dashboard features independent time-series visualizations structured across a uniform grid system to isolate key performance indicators (KPIs). The system features underlying independent Pivot Tables to aggregate fragmented yearly entries into unified sum timelines.
