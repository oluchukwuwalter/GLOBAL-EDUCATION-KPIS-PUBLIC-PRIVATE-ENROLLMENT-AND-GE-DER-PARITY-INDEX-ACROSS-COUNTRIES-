# GLOBAL-EDUCATION-KPIS-PUBLIC-PRIVATE-ENROLLMENT-AND-GENDER-PARITY-INDEX-ACROSS-COUNTRIES-
An insight into the UNECO Education Dataset (Edstat.csv) for Public/Private Enrollment and Gender Parity Index using Python. MS Power BI

# DATA ANALYSIS AND VISUALIZATION (COMP11108) COURSEWORK

## GLOBAL INSIGHT OF UNESCO DATASET FOR THE PUBLIC/PRIVATE ENROLLMENT AND GENDER PARITY INDEX 

### Group Members Details

| S/N | Student ID | Student Name                    | Email                                                                     | Campus  |
| --- | ---------- | ------------------------------- | ------------------------------------------------------------------------- | ------- |
| 1   | B01830658  | Walter Oluchukwu Ugwueze        | [b01830658@studentmail.uws.ac.uk](mailto:b01830658@studentmail.uws.ac.uk) | Paisley |
| 2   | B01827671  | Stephen Ojeabgase Agun          | [b01827671@studentmail.uws.ac.uk](mailto:b01827671@studentmail.uws.ac.uk) | Paisley |
| 3   | B01644210  | Alexander Ogheneochuko Omonigho | [b01644210@studentmail.uws.ac.uk](mailto:b01644210@studentmail.uws.ac.uk) | Paisley |

---

## Chapter One - Task 1: Data Selection

**Dataset Name:** EdStatData.CSV
**Source:** World Bank Education Statistics
**Description:** Provides global education statistics including enrollment, learning outcomes, gender parity, public/private participation, and projections to 2100.

**Scope and Focus:**

* Countries: Bangladesh, India, UK, US, Nigeria, Japan, China, Canada, Australia
* Education Levels: Pre-primary, primary, lower secondary, upper secondary
* Focus: Public vs. private enrollment, gender parity, regional comparisons

**Analytical Questions:**

1. Private education reliance across regions and income groups.
2. Countries with improved secondary education access since 2014.
3. Correlation between private sector participation and gender disparity.
4. Factors for private sector variations in Sub-Saharan Africa.
5. Gender parity indices trends by country, region, and income group.

**Analytical Approaches:**

* Time series analysis (2014–2024)
* Cross-regional comparisons
* Correlation and cluster analysis

---

## Chapter Two - Task 2: Data Exploration

**EDA Tool:** Microsoft Power BI

**Dataset:** 318MB, 886,930 rows, 70 columns, wide format (1970–2100)

**EDA Procedures:**

1. Preprocessing: Convert wide to long format.
2. Data Profiling: Examine structure, key variables, and relationships.

**Key Variables:**

* Country Name, Country Code, Year, Indicator Name, Indicator Code, Indicator Value

**Distributions:**

* Country-based: Clustered Column Chart
* Sector-based: Stacked Column Chart
* Gender Parity Index: Map + Box Plot
* Time Series Trends: Line Chart
* Enrollment vs GPI: Scatter Chart
* Indicator Distribution: Bar Chart

**Trends & Outliers:**

* Regional similarities, progression patterns, gender parity trends
* Extreme values identified via box plots and scatter plots

---

## Chapter Three - Task 3: Data Cleaning and Transformation

**Steps:**

1. Promote first row as column headers.
2. Remove unnecessary columns.
3. Unpivot years (1970–2100) into long format.
4. Change data types (Year → Whole Number, Indicator Value → Decimal Number).
5. Remove null/empty values.
6. Filter countries of interest (Australia, Bangladesh, Canada, China, India, Japan, Nigeria, South Africa, UK, US).

---

## Chapter Four - Task 4: Visualization Design

**Key Visualizations:**

1. **Time Series Analysis (Line Chart):** Enrollment trends (GIR, male, female, GPI) by country
2. **Private vs Public Enrollment (Stacked Column Chart):** Compare sectors by country and level
3. **Regional Comparison (Clustered Column Chart):** Lower secondary completion by gender across regions
4. **Correlation Analysis (Scatter Plot):** Relationship between enrollment and gender parity
5. **Gender Parity Trends (Line Chart):** Upper secondary GPI over years by country

---

## Chapter Five - Task 5: Interactive Dashboard

**KPIs:**

* Private Enrollment: Pre-primary, primary, secondary (% private)
* Gender Parity: Upper secondary (male, female, GPI)

**Dashboard Design:**

* Page 1: 4 visuals (Trend + Comparative Analysis)
* Page 2: 3 visuals + slicers (Year, KPI, Country Name)
* Relationships established using `SelectedCountries` table
* Published on Power BI Service [Dashboard Link](https://app.powerbi.com/links/At5DoImkrs?ctid=f89944b7-4a4e-4ea7-9156-3299f3411647&pbi_source=linkShare&bookmarkGuid=4790fc72-2126-4a10-ad5d-d2bcdff3200b)

**Insights Addressed:**

1. Private education reliance
2. Secondary education access progress
3. Private sector and gender parity correlation
4. Sub-Saharan Africa private sector variations
5. Global/regional gender parity trends

---

## Chapter Six - Task 6: Data Storytelling

Develop narratives connecting visuals and findings, explaining implications and significance for general audiences.

---

## Chapter Seven - Task 7: Presentation and Reflection

Reflective summary covering:

* Analytical process
* Tool selection
* Challenges and solutions
* Lessons learned
* Strengths and weaknesses of the approach

---

## References

* Natrella, M. (2010). NIST/SEMATECH e-Handbook of Statistical Methods.
* [World Bank Education Statistics](https://databank.worldbank.org/indicator/SE.PRM.ENRL.FE?id=c755d342&report_name=EdStats_Indicators_Report&populartype=series#)
