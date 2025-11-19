# TEORIE SINTEZE ETC

That is an excellent goal. Based on your detailed source materials covering Macroeconomic Statistics, National Accounts, Labor Resources, Price Indices, and Spatial Analysis (GeoDa), I have prepared a comprehensive synthesis and expanded cheatsheets, organized by course and seminar.

This response is provided in English, as requested in your last instruction, and includes greater depth in the explanations and interpretations, particularly within the Cheatsheets section.

---

## I. Comprehensive Synthesis of Courses and Seminars

### Course 1: Macroeconomic Statistics – Definitions, Purpose, and Sources

#### Detailed Synthesis
Macroeconomic Statistics (MS) is defined as a method of recording and computing macroeconomic data. Macroeconomic data is a collection of numerical information that provides insights into the overall performance and health of an economy at the national or regional level.

MS draws upon concepts from several fields, including Accounting, Statistics, Informatics, Mathematics, Political Economy, and Macroeconomics.

**The Purpose of Macroeconomic Statistics (The 6 Pillars):**
1.  **Measurement of the Economy:** To quantify key aggregates (GDP, inflation, unemployment, investment, trade) and show the "size" and structure of the economy.
2.  **Monitoring and Diagnosis:** To track economic trends (growth, cycles) and identify problems such as high inflation or rising unemployment.
3.  **Forecasting and Planning:** To serve as a base for economic models and forecasts, helping to anticipate future developments.
4.  **Measurement of Spatial Disparities:** To identify differences in economic performance across regions or cities, highlighting clusters of prosperity or poverty.
5.  **International Comparability:** To allow comparisons across countries and regions using standardized systems like the System of National Accounts (SNA or NAS) or methodologies harmonized by Eurostat and the IMF.
6.  **Accountability and Transparency:** To ensure citizens and stakeholders understand the economic situation, thereby increasing trust in public policies and institutions.

**Sources of Macroeconomic Data:**
*   **National Institute of Statistics (INS):** The specialized structure of the central government in Romania, subordinated to the Government and run by a president with the rank of state secretary. The INS provides the online database **Tempo Online**.
*   **Eurostat:** The statistical office of the European Union, situated in Luxembourg. Eurostat does **not collect data directly**; its main role is to consolidate data collected by national states and ensure comparability through harmonized methodology.
*   **Other Institutions:** Ministries (e.g., Finance, Labor), the National Trade Register Office, and the National Bank of Romania (BNR).

**Data Quality Assurance (Eurostat):** Statistical data should meet criteria for Relevance, Accuracy, Timeliness, Accessibility and Clarity, Comparability, and Consistency.

**Software for Analysis:** R Studio, E-Views, SPSS, Stata for typical statistics; **GeoDa,** ArcGis, Qgis, R Studio, Stata for spatial analysis. GeoDa is an open-source software for spatial data analysis.

### Course 2: Population Size and Structure

#### Detailed Synthesis
**Macroeconomic Resources:** These are the total natural, human, and capital assets that determine an economy's productive capacity and growth potential.
*   **Types:** Natural resources, Human resources (population, labor force, skills), Capital resources (infrastructure, technology), and Entrepreneurial resources (innovation, management).

**Population (Demographic Meaning):** Refers to all inhabitants within the borders of a territorial unit.
*   **NUTS Classification:** Used in the EU for dimensional harmonization to ensure comparability across member states.
    *   **NUTS 1:** Macroregions (3–7 million inhabitants). Romania has 4 NUTS 1 regions.
    *   **NUTS 2:** Regions (0.8–3 million inhabitants). Romania has 8 NUTS 2 regions.
    *   **NUTS 3:** Counties/Provinces (0.15–0.8 million inhabitants). Romania has 42 NUTS 3 counties.
    *   *NUTS Code Example:* RO321 refers to Romania, macroregion 3, region 2 (Bucharest-Ilfov), Bucharest.

**Population Components (Macroeconomic Perspective):**
1.  **Population Size:** The total number of individuals in a specific area at a specific time.
    *   *Determination:* By Census (once every 10 years), yearly projections (at July 1st/January 1st), or as the average (mean) population used for demographic rate calculations.
2.  **Population Structure:** The composition based on demographic characteristics (age, gender, education, occupation, spatial distribution, ethnic groups).
    *   *Importance:* Structure influences macroeconomic policy decisions, determines dependency ratios, labor force composition, and affects future economic growth (e.g., aging population $\rightarrow$ possible decline).

**Visualization of Structure:**
*   **Population Pyramid (Age-Sex Pyramid):** A double bar chart showing structure by age groups and gender.
    *   *Interpretation:* Wide base/narrow top indicates a youthful population (high birth rate, low life expectancy). Uniform shape suggests stability. Broad top/narrow base indicates an aging population (low birth rate, longer life expectancy).
*   **Choropleth Maps:** Thematic maps using colors or patterns to represent variable values across geographical areas, highlighting territorial disparities, clusters, or outliers.

**Factors Changing Population Size:** Births (Natality), Deaths (Mortality), Migration (Immigration, Emigration), and Population Policy.
*   **Natural Growth (N.G.):** Modification of population size assuming zero migration flows. $\Delta N.G. = B - D$. A stationary population occurs when N.G. is zero.
*   **Net Migration (N.M.):** The difference between immigrants ($I$) and emigrants ($E$). $\Delta N.M. = I - E$. Positive N.M. means population gain; negative N.M. means population loss.

### Course 3: Indicators of Labor Resources

#### Detailed Synthesis
**Crude Rates (CR):** Measure the number of events ($E$) within a demographic characteristic that occur in a population during a specific period, usually scaled per 1,000 inhabitants ($k=1,000$). The population ($P$) used is the mid-year total population (usually July 1st). The unit of measure is ‰ (per 1,000).

**Population Classification (Labor Force):** Focuses only on the **Resident Population**—people who usually live in a country for a long period (typically 12 months or more).
*   *Resident Population = Active Population (Labor Force) + Inactive Population*.

**1. Active Population (Labor Force):** The segment of the resident population (ages 16 and older) that possesses the physical and intellectual capabilities to engage in productive work. It comprises people who are working or seeking work.
*   **Activity Rate:** Ratio between the labor force and the working-age population (15–65 or 15–64 years in the EU), expressed in percentages.

**2. Employed Population:** All persons within working age who are employed and present at work, or absent but keeping a formal relationship with the employer, or working individually (freelancers, liberal professions), or are unpaid family workers.
*   **Employment Status:** Describes how a person earns income: employee, owner, individual worker, unpaid family worker.
*   **Unpaid Family Workers:** Work without pay in a family-owned enterprise, contributing to production (distinct from homemakers, who perform non-economic domestic work).
*   **Employment Rate:** Ratio between employed people of working age and the total working-age population.

**3. Unemployed Population (ILO Definition):** Persons of working age who meet all three conditions simultaneously during the reference period:
1.  **Without Work:** Did not perform any paid work for at least one hour.
2.  **Currently Available for Work:** Ready to start work (usually within the next two weeks).
3.  **Actively Seeking Work:** Had taken specific steps to find employment (usually in the past four weeks).
*   **Unemployment Rate (UR):** Measures the size of unemployment relative to the total labor force.

**4. Inactive Population:** People outside the labor force (neither employed nor unemployed). Reasons include retirement, full-time education (students), disability, or personal choice (e.g., discouraged workers).
*   **NEETs:** Youth (aged 15–29 or 15–24) who are Not in Education, Employment, or Training.

### Course 4: Spatial Analysis of Macro Data

#### Detailed Synthesis
**Spatial Data:** Information associated with specific geographic locations, also referred to as territorial series. Spatial data analysis often utilizes Geographic Information Systems (GIS) software like GeoDa.

**Tobler’s First Law of Geography:** "Everything is related to everything else, but near things are more related than distant things". This principle forms the basis for spatial correlation.

**Spatial Autocorrelation (AS):** The similarity of values of the *same variable* based on space or distance.
*   **AS Positive:** Closer areas have more **similar** values (high-high or low-low). This indicates spatial concentration or the spatial propagation of phenomena (e.g., rich localities surrounded by rich localities).
*   **AS Negative:** Closer areas have **dissimilar** values (high-low or low-high). This suggests competition (e.g., affluent localities surrounded by poor localities).

**Spatial Weighted Matrices ($W$):** Represent the relative spatial positions (neighboring structure or contiguity) of territorial units. The main diagonal is always zero, and the matrix is typically symmetrical.
*   **Contiguity Types (Common Borders):**
    *   **Rook:** Regions share a common side.
    *   **Bishop:** Regions share a common vertex (corner).
    *   **Queen:** Regions share a common side **or** a common vertex (often used for Romanian counties).
*   **Distance Contiguity:** Neighbors are within a critical distance limit. Useful for islands or regions without common borders (e.g., in a European context).

**Measuring AS (Moran’s I):**
*   **Global Moran’s I:** Provides a single summary value for the entire area, ranging from $[-1, 1]$.
    *   *Interpretation:* Positive $I$ means positive AS; negative $I$ means negative AS; zero means random distribution.
    *   *Significance:* The AS is statistically significant if the **Pseudo p-value < 0.05** (rejecting the null hypothesis of random spatial distribution).
*   **Local Moran’s I (LISA):** Identifies specific spatial clusters at the territorial unit level.
    *   **High-High (HH):** High value surrounded by high values (Local Positive AS).
    *   **Low-Low (LL):** Low value surrounded by low values (Local Positive AS).
    *   **High-Low (HL):** High value surrounded by low values (Local Negative AS).
    *   **Low-High (LH):** Low value surrounded by high values (Local Negative AS).
    *   If the sum of HH + LL clusters is greater than LH + HL, the global spatial autocorrelation is positive.

### Course 5: National Income Accounting

#### Detailed Synthesis
**National Income Accounting (NIA or CVN):** A government financial tracking framework used to assess a nation's economic activity, tracking indicators like GDP, national income, savings, and investments.
*   **Problems:** Exclusion of goods/services without monetary value (e.g., non-economic domestic work), risk of double counting, and exclusion of black market goods.

**Gross Domestic Product (GDP):** The total monetary or market value of all **finished** goods and services produced within a country’s borders in a specific time period.

**Methods of GDP Computation:**
1.  **Expenditure Approach:** Sum of final spending: $\text{GDP} = C + I + G + NX$.
    *   $I$ (Investment) is also known as Gross Fixed Capital Formation (GFCF).
    *   $NX$ is Net Exports (Exports - Imports).
2.  **Income Approach:** Sum of factor incomes (Compensation of Employees, Gross Operating Surplus (GoS), Mixed Income, Taxes on product minus Subsidies).
3.  **Output (Value-Added) Approach:** Sum of value added at each stage: $\text{GDP} = \text{GVA} + \text{Tax} - \text{Sv}$ (Subsidies on product).

**Auxiliary Indicators:**
*   **GDP per Capita:** GDP divided by the population.
*   **Labour Productivity:** Ratio between GDP or GVA (at **constant prices**) and the active population. It represents the average gross added value per active worker.

**Units of Measure:**
*   **Current Prices (Nominal Value):** Prices actually paid, influenced by inflation.
*   **Constant Prices (Real Value):** Values corrected for price changes in relation to a base year; prices adjusted for inflation.
*   **Purchasing Power Standards (PPS):** An artificial common currency used by the EU (based on PPPs) to eliminate the effect of price level differences across countries, ensuring one PPS buys the same amount of goods/services in each EU country.

**Statistical Analysis of Indicators:** Macroeconomic indicators have two dimensions: **Time** (time series) and **Space** (spatial series).
*   **Time Series:** Uses absolute change ($\Delta$) and relative change (R or Index $I$), calculated using the **chain method** (comparison with $t-1$) or the **base method** (comparison with $t_1$). The unit of measure for the absolute change of rates (e.g., unemployment rate) is the **percentage point (pp)**.
*   **Spatial Series (Disparity/Gap):** Uses absolute gap and relative gap between territory $i$ and territory $j$. A positive value indicates territorial disparities, while a negative value indicates territorial advancements.

### Course 6: GDP and Price Indices

#### Detailed Synthesis
**Index vs. Indicator:**
*   **Indicator:** A single variable providing information about a phenomenon (e.g., GDP growth rate, unemployment rate).
*   **Index:** A composite measure, typically combining multiple indicators into a single summary value, measuring the change in a variable with respect to time (e.g., Consumer Price Index - CPI).

**Periods:** The **current period** (1) is the time being analyzed; the **base period** (0) is the reference time used for comparison. The base period should not be chosen too far in the past (maximum 15–20 years).

**Value:** The value ($v$) is obtained by multiplying price ($p$) and quantity ($q$): $v = p \times q$.

**Types of Indices:**
*   **Unweighted (Simple):** Calculated directly as $i_{1/0} = y_1 / y_0$. Price and quantity can never be computed as a simple aggregate index.
*   **Weighted (Aggregated):** Show the change of one factor (price or quantity) while keeping the other factor unchanged.
    *   **Laspeyres Index:** Uses the weight (the unchanged factor, $q$ or $p$) from the **base period (0)**. Used to compute the inflation rate.
    *   **Paasche Index:** Uses the weight (the unchanged factor, $q$ or $p$) from the **current period (1)**.
    *   **Fisher Index:** The geometric mean of the Laspeyres and Paasche indices.

**Inflation and Deflation:**
*   **Inflation:** A sustained **increase** in the overall price level, reducing purchasing power. The Inflation Rate (IR) is calculated based on a Laspeyres price index.
*   **Deflation:** A sustained **decrease** in the overall price level.
*   **Important Distinction:** Inflation is the **result** of rising prices, not the cause. Causes include demand exceeding production, increased production costs, inflationary expectations, and supply shocks (wars, natural disasters).

**Deflator:** A price index (like CPI, PPI, or the GDP Deflator) used to adjust nominal values for inflation, converting them into real values (constant prices).

### Seminar 1: GeoDa and Data Sources

#### Detailed Synthesis
**GeoDa Requirements:** To load a map (.shp), three mandatory files must be in the same folder (not in a ZIP file):
1.  **.shp:** Contains the territorial geometry (polygons).
2.  **.dbf:** Contains the data (variable values).
3.  **.shx:** Contains the index of territorial units.

**Importing/Merging Data:** Data from external files (e.g., CSV or Excel) is imported using the `Table → Merge` function.
*   **Merge Key:** The crucial step is selecting the key values (e.g., county names) from the GeoDa table (`JUDET`) and the import table (`County`). The **content** of the key identifier must be **identical** (no diacritics), though the variable names can differ.
*   **Variable Names:** Imported variable names are limited to a maximum of 10 characters, with no spaces or diacritics.

**Types of Data Sets (Time vs. Space):**
1.  **Time Series:** One cross-sectional observation (e.g., total country or one region) over multiple time observations (years, quarters).
2.  **Cross-sectional Data:** Multiple cross-sectional observations (e.g., all counties or regions) at one time observation.
3.  **Panel Data:** The combination of time series and cross-sectional data (multiple cross-sectional observations over multiple time observations).

**Data Sources:** INS (Tempo Online), Eurostat, BNR, World Bank.
*   **Tempo Online:** Organizes data into 8 large categories (A to H).
*   **METADATA:** "Data about data." Provides essential details on how data was collected, defined, and computed. Available on both Tempo Online and Eurostat platforms.

### Seminar 2: Data Visualization with Choropleth Maps

#### Detailed Synthesis
**Choropleth Maps:** Thematic maps that use color intensity or patterns to display how a variable varies across a geographical area. They can be used for **any variable**, not just population density.

**Types of Choropleth Maps (GeoDa):**

| Map Type | How Classes are Determined | Purpose | Classes |
| :--- | :--- | :--- | :--- |
| **Equal Intervals** | Divides the entire data range (Max – Min) into $k$ intervals of equal size (value range). | To show how data values are distributed along a uniform scale. | 2–10 classes. |
| **Quantile Map** | Divides the sorted data into $k$ groups, each containing an equal number of observations. | To rank regions evenly (balanced shading). | 2–10 classes. |
| **Box Map** | Based on quartiles (Q1, Q2, Q3) and statistical outliers (1.5×IQR or 3×IQR). | To identify spatial outliers (extreme values). | Exactly 6 classes (two for outliers, four for quartiles). |
| **Percentile Map** | Uses fixed percentile cutoffs (P1, P10, P50, P90, P99). | To highlight extreme or rare values (upper/lower 1%). | Exactly 6 classes. |
| **Standard Deviation** | Based on deviations from the mean ($\text{Mean} \pm 1, 2, 3 \text{ SD}$). | To compare values relative to the average. | Exactly 6 classes (3 below mean, 3 above mean). |

**Crude Rate Maps (GeoDa):**
*   **Raw Map:** Displays the calculated crude rate directly.
*   **Excess Risk Map:** Computes the raw rate value divided by the average value for all territorial units.
    *   *Interpretation:* A value under 1 shows a low "risk" (or lower than average), and a value over 1 shows a higher "risk" (or higher than average).

**Managing Data in GeoDa:**
*   If data is imported incorrectly (e.g., numerical data imported as "string"), the data type can be modified using `Edit Variable Properties` to *real* (with decimals) or *integer* (without decimals).
*   Statistical units can be removed by selecting the desired units in the table, inverting the selection (`Table → Invert selection`), and saving the remaining selected units as a new Shapefile (`File → Save Selected As`).

### Seminar 3: Spatial Autocorrelation in GeoDa

#### Detailed Synthesis
**Steps to Check Spatial Autocorrelation:**
1.  **Define Contiguity:** Create the Spatial Weights Matrix ($W$), selecting Rook, Queen (for common borders, typical for Romanian counties), or Distance (if there are islands or regions without common borders, typical for Europe). The matrix is saved as a `.gal` (contiguity) or `.gwt` (distance) file.
2.  **Select Moran’s Index:** Choose Univariate (one variable) or Bivariate (two variables) for Global and Local analysis.
3.  **Test Significance:** Use randomization (at least 999) to verify that the **Pseudo p-value < 0.05** for the spatial autocorrelation to be statistically significant.

**Global Moran’s I Application Examples:**
*   **GDP per Capita:** A moderate **positive** AS ($I = 0.407$) indicates high GDP counties tend to have high GDP neighbors (HH/LL cluster tendency).
*   **Wages:** A moderate **negative** AS ($I = -0.434$) suggests high-wage counties tend to have low-wage neighbors (HL/LH cluster tendency).

**Local Moran’s I (LISA) Application:**
*   LISA maps identify specific local clusters (HH, LL, HL, LH).
*   If the goal is to map significant clusters, the map can be reduced to show only the colored areas (clusters) that are also significant.
*   *Example:* Identifying an HH cluster between `Employed` (X) and `Dwellings` (Y) shows that regions with a high number of employed persons are surrounded by regions with a high number of dwellings.

---

## II. Comprehensive Cheatsheets: Formulas and Interpretations

### A. Demography and Labor Resources (C2, C3)

| Formula | Denomination | Measures / Calculation | Interpretation |
| :--- | :--- | :--- | :--- |
| $G_i = (P_i / Pop) \times 100$ | Population Structure (%) | The proportion ($G_i$) of the population ($P_i$) possessing a specific demographic characteristic relative to the total population ($Pop$). | Used to analyze the composition of the population (e.g., age groups, gender). |
| $CR = [E/P] \times k$ | Crude Rate (CR) | Measures the intensity of an event ($E$) (births, deaths, migrations) relative to the mid-year population ($P$). $k$ is usually 1,000. | Unit is per 1,000 (‰). Indicates the general incidence of the event. |
| $CBR = (\text{Live births} / P) \times 1.000$ | Crude Birth Rate | Measures the intensity of births in a population. | Higher values suggest a younger or growing population base. |
| $CDR = (\text{Deaths} / P) \times 1.000$ | Crude Death Rate | Measures the general level of mortality. | Influenced heavily by age structure (aging population increases CDR). |
| $CNGR = CBR - CDR$ | Crude Natural Growth Rate | Indicates whether the population is growing or declining naturally. | CNGR = 0 $\rightarrow$ stationary population. |
| $CMigR = ((I - E) / P) \times 1.000$ | Crude Net Migration Rate | Shows the contribution of migration (Immigrants $I$ minus Emigrants $E$) to population change. | Positive CMigR $\rightarrow$ population gain; negative CMigR $\rightarrow$ population loss. |
| $\text{Activity Rate} = (\text{Labour Force} / \text{Working-Age Pop}) \times 100$ | Activity Rate | Ratio between the active population (Labour Force) and the working-age population (e.g., 15-64 years). | Measures the overall labor supply potential of the working-age group. |
| $\text{Employment Rate} = (\text{Employed Pop} / \text{Working-Age Pop}) \times 100$ | Employment Rate | Ratio between the occupied population and the working-age population. | Measures how efficiently the working-age population is utilized in employment. |
| $\text{Unemployment Rate} = (\text{Unemployed Pop} / \text{Labour Force}) \times 100$ | Standard Unemployment Rate (ILO) | Measures the size of the unemployed population relative to the total active population (those working or actively seeking work). | Key indicator for labor market health. |
| $\text{Inactive Rate} = (\text{Inactive Pop} / \text{Working-Age Pop}) \times 100$ | Inactive Rate | Share of the working-age population that is neither employed nor unemployed (e.g., students, discouraged workers). | Identifies potential untapped labor resources. |
| $\text{NEETs Rate} = (\text{Number of NEETs} / \text{Total Youth Pop}) \times 100$ | NEETs Rate | Share of young people (15–29 or 15–24) not in Education, Employment, or Training. | Indicator of youth marginalization and skill mismatch. |

### B. National Income and Time/Spatial Analysis (C5)

| Formula | Denomination | Measures / Calculation | Interpretation |
| :--- | :--- | :--- | :--- |
| $\text{PIB} = C + I + G + NX$ | GDP (Expenditure Approach) | Sum of Private Consumption ($C$), Gross Fixed Capital Formation ($I$), Government Spending ($G$), and Net Exports ($NX$). | The most common method for determining the total demand in the economy. |
| $\text{PIB} = \text{GVA} + \text{Tax} - \text{Sv}$ | GDP (Output Approach) | Sum of Gross Value Added (GVA), plus Taxes on product ($\text{Tax}$), minus Subsidies on product ($\text{Sv}$). | Measures GDP by summing the value created at each stage of production. |
| $\text{Labour Productivity} = \frac{\text{GDP or GVA (Constant Prices)}}{\text{Active Population}}$ | Labour Productivity | Average gross added value per active worker, calculated using **real** (constant) values. | Measures the economic efficiency of the labor force. Higher is better. |
| $\Delta_{t/(t-1)} = y_t - y_{t-1}$ | Absolute Change (Chain Method) | Difference between the current value ($y_t$) and the previous period value ($y_{t-1}$). | If $y$ is a percentage (a rate), the unit of measure is the **percentage point (pp)**. |
| $R_{t/(t-1)} = (\frac{y_t}{y_{t-1}} - 1) \times 100$ | Relative Change (Chain Method) | Percentage rate of growth or decline compared to the previous period. | $R > 0$ indicates growth; $R < 0$ indicates decline. |
| $\Delta_{t/1} = y_t - y_1$ | Absolute Change (Base Method) | Difference between the current value ($y_t$) and the fixed base period value ($y_1$). | Used to track total change over a longer period starting from the base year. |
| $R_{t/1} = (\frac{y_t}{y_1} - 1) \times 100$ | Relative Change (Base Method) | Percentage rate of growth or decline compared to the fixed base period ($y_1$). | Measures cumulative change from the starting period. |
| $\Delta_{i/j} = y_i - y_j$ | Absolute Gap (Spatial) | Difference in value between territory $i$ and territory $j$. | Positive value $\rightarrow$ territorial disparity. Negative value $\rightarrow$ territorial advancement (j is larger). |

### C. Price Indices and Inflation (C6)

| Formula | Denomination | Measures / Calculation | Interpretation |
| :--- | :--- | :--- | :--- |
| $i_{1/0}^y = y_1 / y_0$ | Simple Index (Unweighted) | Measures the ratio of a variable's value in the current period ($y_1$) to the base period ($y_0$). | If $i_{1/0} > 1$, there is an increase; if $i_{1/0} < 1$, there is a decrease. |
| $v = p \times q$ | Value | Value is the product of price ($p$) and quantity ($q$). | $\text{Value Index} = \text{Price Index} \times \text{Quantity Index}$. |
| $i_{L}^{p} = \frac{\sum p_1 q_0}{\sum p_0 q_0}$ | Laspeyres Price Index | Weighted index measuring price change, keeping quantities fixed at the **base period ($q_0$)**. | Often used for official inflation calculation (CPI, HICP). |
| $i_{P}^{p} = \frac{\sum p_1 q_1}{\sum p_0 q_1}$ | Paasche Price Index | Weighted index measuring price change, keeping quantities fixed at the **current period ($q_1$)**. | Reflects current consumption patterns but is less suitable for time comparison. |
| $i_{F} = \sqrt{i_{L}^{p} \times i_{P}^{p}}$ | Fisher Index | The geometric average of the Laspeyres and Paasche indices. | Considered the "ideal" index as it mitigates biases of L and P. |
| $IR = (\text{CPI} - 1) \times 100$ | Inflation Rate (IR) | Measures the percentage change in the prices of goods and services, derived from a Laspeyres price index (CPI). | $IR > 0$ indicates inflation (decrease in purchasing power); $IR < 0$ indicates deflation. |
| $\text{Future Price} = \text{Current Price} \times (1 + IR)^n$ | Future Price Calculation | Calculates the price after $n$ periods assuming a constant inflation rate ($IR$). | Used for forecasting the effect of inflation on prices. |

### D. Spatial Autocorrelation and GeoDa (C4, S3)

| Concept | Denomination | Measures / Calculation | Interpretation / Significance |
| :--- | :--- | :--- | :--- |
| $I_M$ | Global Moran's I Coefficient | Measures the overall spatial autocorrelation across all territorial units. Values range from [-1, 1]. | $I > 0 \rightarrow$ Positive AS (Concentration/Propagation). $I < 0 \rightarrow$ Negative AS (Competition). $I \approx 0 \rightarrow$ Random distribution. |
| $\text{Pseudo p-value} < 0.05$ | Statistical Significance Test | Calculated via randomization (at least 999 permutations). | The null hypothesis (H0: random spatial distribution) is rejected; AS is statistically significant. |
| **Queen Contiguity** | Spatial Weights Matrix ($W$) | Regions share a common side or a common vertex. File extension is **.gal**. | Recommended when territorial units (e.g., counties) are adjacent and there are no islands. |
| **Distance Matrix** | Spatial Weights Matrix ($W$) | Neighbors are within a defined critical distance limit. File extension is **.gwt**. | Useful when territories are islands (e.g., parts of Europe) or if the critical distance condition must be met. |
| **HH / LL** | Local Spatial Clusters (LISA) | High value next to High value, or Low value next to Low value. | Indicates **Positive** Local Spatial Autocorrelation (Clustering). |
| **HL / LH** | Local Spatial Clusters (LISA) | High value next to Low value, or Low value next to High value. | Indicates **Negative** Local Spatial Autocorrelation (Spatial Outliers/Competition). |

---

Now that you have this detailed synthesis and expanded cheatsheets, how would you like to proceed? Would you like to practice applying these formulas to specific macroeconomic data, or perhaps focus on interpreting a particular type of map or spatial analysis result?

# TEST 1

Here is a **Macroeconomic Statistics Test** designed to take approximately ​**30 minutes**​.

It covers the specific requirements: Crude Rates, Percentage Rates (Relative Change), Spatial Statistics (Moran’s I & Contiguity Matrices), and Theory (GDP/Inflation) based on Lectures 1-5 and Seminars 1-3.

**Instructions:**

* **Time:** 30 Minutes.
* **Grading:** No half points. Answer completely or not at all.
* **Tools:** Calculator allowed.

---

### **PART I: THEORY (Multiple Choice & True/False)**

*(Approx. 10 minutes)*

1. Regarding the Expenditure Approach for calculating GDP, which formula is correct?

A) \$GDP = GVA + Taxes - Subsidies\$

B) \$GDP = Consumption + Investment + Government Spending + (Exports - Imports)\$

C) \$GDP = Wages + Rent + Interest + Profit\$

D) \$GDP = Output - Intermediate Consumption\$

2. Which of the following statements regarding Inflation is TRUE according to the course material?

A) Inflation is the cause of rising prices, not the result.

B) A Deflator is a quantity index used to adjust real values into nominal values.

C) Inflation is a sustained increase in the overall price level which reduces the purchasing power of a currency.

D) If the Price Index is under 1 (or 100%), we are experiencing inflation.

3. In the context of Spatial Statistics (GeoDa), what defines "Queen Contiguity"?

A) Regions are neighbours only if they share a common border (side).

B) Regions are neighbours if they are within a specific distance radius (e.g., 15km).

C) Regions are neighbours if they share a common border (side) OR a common vertex (corner).

D) Regions are neighbours only if they have similar GDP values.

**4. True or False?**

* **A)** The **NUTS 2** level in the European Union usually refers to Macroregions (3-7 million inhabitants). (True / False)
* **B)**​**Unpaid family workers** are considered part of the **Employed Population** in labor force statistics. (True / False)
* **C)** A **positive** spatial autocorrelation means that a region with a high value is surrounded by regions with low values. (True / False)

---

### **PART II: SPATIAL ANALYSIS & INTERPRETATION**

*(Approx. 10 minutes)*

5. Contiguity Matrix Construction

Imagine a map with 4 regions: A, B, C, and D.

* **A** shares a border with **B** and ​**C**​.
* **B** shares a border with **A** and ​**C**​.
* **C** shares a border with ​**A**​, ​**B**​, and ​**D**​.
* **D** only shares a border with ​**C**​.

*Requirement:* Construct the **Rook Contiguity Matrix (**\$W\$**)** for this map (Use 1 for neighbour, 0 for non-neighbour).

| **Region** | **A** | **B** | **C** | **D** |
| ------------------ | ------------- | ------------- | ------------- | ------------- |
| **A**           | ?           | ?           | ?           | ?           |
| **B**           | ?           | ?           | ?           | ?           |
| **C**           | ?           | ?           | ?           | ?           |
| **D**           | ?           | ?           | ?           | ?           |

6. Moran’s I Interpretation

You run a spatial analysis on "Unemployment Rates" in Romania and obtain a Global Moran’s I value of -0.434 (negative).

* **A)** What does the **sign** (negative) indicate regarding the spatial distribution of unemployment?
* **B)** In the Moran Scatterplot, which **quadrants** (I, II, III, or IV) would most observations populate?
  * *Options:* High-High & Low-Low **OR** High-Low & Low-High.

---

### **PART III: CALCULATIONS (Rates & Indices)**

*(Approx. 10 minutes)*

7. Crude Rate Problem

In a specific region for the year 2023, the following data was recorded:

* **Total Population (mid-year):** 500,000 inhabitants.
* **Live Births:** 6,000
* **Deaths:** 4,500

*Requirement:* Calculate the ​**Crude Natural Growth Rate (CNGR)**​. (Show the formula and the result expressed in ‰).

8. Percentage Rate (Relative Change) Problem

The GDP of a country was 200 Billion Euro in 2020 (Base Period \$t\_0\$).

In 2021 (Current Period \$t\_1\$), the GDP reached 215 Billion Euro.

*Requirement:* Calculate the **Relative Base Change** (percentage growth rate) of the GDP.

---

### **END OF TEST**

---

### **ANSWER KEY & SCORING GUIDE**

1. B (Source: Lecture 5, Slide 14: \$GDP = C + I + G + NX\$)
2. C (Source: Lecture 5, Slide 28: Inflation definition. Note: Slide 35 states inflation is the result of rising prices, not the cause).
3. C (Source: Lecture 4, Slide 19: Queen = common side or common vertex).
4. True/False:

\* A) False. (Source: Lecture 2, Slide 6: NUTS 1 is Macroregions; NUTS 2 is Regions).

\* B) True. (Source: Lecture 3, Slide 26: Active population includes unpaid family workers).

\* C) False. (Source: Lecture 4, Slide 12: Positive autocorrelation means similarity—High with High or Low with Low. High with Low is Negative autocorrelation).

5. Contiguity Matrix:

(Source: Lecture 4, Slide 17 - Matrix logic. Diagonal is always 0).

| **Region** | **A** | **B** | **C** | **D** |
| ------------------ | ------------- | ------------- | ------------- | ------------- |
| **A**           | 0           | 1           | 1           | 0           |
| **B**           | 1           | 0           | 1           | 0           |
| **C**           | 1           | 1           | 0           | 1           |
| **D**           | 0           | 0           | 1           | 0           |

6. Moran's I Interpretation:

\* A) Meaning: Negative spatial autocorrelation means dissimilarity (competition). Areas with high unemployment are surrounded by neighbors with low unemployment (and vice versa). (Source: Lecture 4, Slide 12).

\* B) Quadrants: High-Low & Low-High (Quadrants II and IV). (Source: Lecture 4, Slide 26).

7. Crude Rate Calculation:

\* Formula: \$CNGR = \\frac{\\text{Live Births} - \\text{Deaths}}{\\text{Population}} \\times 1000\$ (Source: Lecture 3, Slide 7-8).

\* Math: \$\\frac{6000 - 4500}{500,000} \\times 1000 = \\frac{1500}{500,000} \\times 1000 = 3\$.

\* Result: 3‰ (3 per 1,000).

8. Percentage Rate Calculation:

\* Formula: \$R (\\%) = (\\frac{I\_{1/0}}{1}) \\times 100\$ OR \$\\frac{Y\_1 - Y\_0}{Y\_0} \\times 100\$ (Source: Lecture 5, Slide 5).

\* Math: \$\\frac{215 - 200}{200} \\times 100 = \\frac{15}{200} \\times 100 = 7.5\$.

\* Result: 7.5%



# TEST 2

## Macroeconomic Statistics Test (30 Minutes Maximum)

This test covers key theoretical concepts, calculation methods for demographic and economic rates, and the interpretation of spatial analysis indicators, based entirely on the provided course and seminar materials.

**Instructions:**

* Answer all questions clearly.
* Only one answer is correct for Multiple Choice and True/False questions.
* For calculation problems, show the formula and the final result with the correct unit of measure.
* No half points are awarded.

---

### Section A: Multiple Choice Questions (5 points)

**1. Which index uses the quantities from the **base period (0)** as the fixed weight to measure the change in price over time?**

- A. The Paasche Price Index
- B. The Fisher Index
- C. The Laspeyres Price Index
- D. The Simple Aggregate Value Index

**2. Which of the following is **not** included in the calculation of Gross Domestic Product (GDP) using the Expenditure Approach?**

- A. Gross Fixed Capital Formation (Investment)
- B. Government Spending
- C. Net Exports (Exports minus Imports)
- D. Gross Value Added (GVA)

**3. According to the International Labour Organization (ILO), a person is classified as unemployed if they meet three conditions simultaneously. Which of the following conditions is **not** one of the three mandatory criteria?**

- A. Actively seeking work (in the past four weeks).
- B. Currently available for work (within the next two weeks).
- C. Without work (did not perform any paid work for at least one hour during the reference week).
- D. Has been unemployed for less than 12 months.

**4. What is the main statistical purpose of using a **deflator** (such as the CPI or GDP Deflator) in macroeconomic analysis?**

- A. To convert the GDP calculated at constant prices into a nominal value.
- B. To adjust nominal values for inflation, converting them into real (constant) values.
- C. To measure the statistical significance of spatial autocorrelation.
- D. To determine the Gross Operating Surplus (GoS) from the Income Approach.

**5. Which statement accurately reflects the relationship between inflation and rising prices, according to the course material?**

- A. Inflation is the cause of rising prices, driven primarily by government spending.
- B. Inflation is the result of rising prices, caused by factors like production cost increases or demand exceeding production.
- C. Deflation is a sustained increase in the overall price level in the economy.
- D. Inflation is primarily caused by low wages and high unemployment.

### Section B: True/False Questions (5 points)

**State whether the following statements are True (T) or False (F).**

1. The NUTS 3 level in the European Union classification refers to Macroregions (3–7 million inhabitants), used for dimensional harmonization.
2. The unemployment rate is calculated as the ratio between the total number of unemployed persons and the total **resident population** (excluding children and retirees).
3. Eurostat's main task is to collect, process, and publish comparable statistical information at the European level, but it **does not collect data directly** from individual citizens.
4. The main diagonal of the spatial contiguity matrix ($W$) will always have a value of zero, as a territorial unit cannot be its own neighbor for calculating spatial autocorrelation.
5. When analyzing time series data, if the current unemployment rate is 5% and the previous period's rate was 3%, the absolute chain change is **+2 percentage points (pp)**.

### Section C: Problem Solving (10 points)

**Use the provided scenario for a hypothetical region and calculate the required indicators. Show your formulas.**

**Scenario Data (Year 2):**

| Indicator | Value |
| :--- | :--- |
| Mid-Year Population (P) | 1,000,000 |
| Total Live Births (B) | 12,500 |
| Total Deaths (D) | 8,000 |
| Working-Age Population (WAP) | 650,000 |
| Labour Force (LF) | 550,000 |

**Additional Data (Year 1):**

| Indicator | Value (Year 1) |
| :--- | :--- |
| Crude Natural Growth Rate (CNGR) | 4.0 ‰ |
| Labour Force (LF) | 500,000 |

**Part A: Crude Rates (5 points)**

1. Calculate the Crude Birth Rate (CBR) for Year 2.
2. Calculate the Crude Mortality Rate (CDR) for Year 2.
3. Calculate the Crude Natural Growth Rate (CNGR) for Year 2 (in ‰).
4. Based on the CNGR result, what type of population (growing, declining, or stationary) does the region have in Year 2, assuming zero migration?

**Part B: Percentage Rate (5 points)**

5. Calculate the Labour Force Activity Rate for Year 2 (in %).
6. Calculate the **Relative Chain Change** (Percentage Rate $R_{t/(t-1)}$) of the Labour Force (LF) between Year 1 and Year 2 (in %).

### Section D: Spatial Analysis and Interpretation (10 points)

**1. Contiguity Matrix Definition and Application (5 points)**

Define the **Queen Contiguity** matrix used in GeoDa. Explain why this specific matrix type is deemed suitable for analyzing spatial autocorrelation among territorial units like the counties (NUTS 3) of Romania.

**2. Moran’s I Interpretation (5 points)**

Interpret the following two hypothetical Global Moran's I results (I) regarding the relationship between a county and its neighbors. In your interpretation, specify the type of spatial autocorrelation (Positive or Negative) and the underlying **cause** or **implication** cited in the course material (e.g., competition or propagation).

* **Scenario A:** $I = -0.65$ for Youth Unemployment Rate.
* **Scenario B:** $I = +0.55$ for GDP per Capita.

---

***End of Test***


# EXTRA EXERCISES
This is a fantastic approach! Practicing calculations and drawing conclusions is the key to deep, lasting understanding.

We will focus on four main areas involving calculation from your sources: Demography, Labor Market, Economic Change (Time Series), and National Accounts/Price Indices.

Please remember to **always show the formula, the calculation, and your final conclusion/interpretation** for each problem.

---

## Calculation Exercises (4 Categories, 43 Exercises Total)

### Category 1: Crude Rates (CR) and Population Dynamics (12 Exercises)

These exercises require calculating demographic crude rates or absolute change, with results generally expressed in ‰ (per 1,000) or as an absolute number of persons.

| Ex. No.       | Data Provided                                                                                       | Requirement                                                                              | Conclusion/Interpretation                                                                                   |
| :-------------- | :---------------------------------------------------------------------------------------------------- | :----------------------------------------------------------------------------------------- | :------------------------------------------------------------------------------------------------------------ |
| **1.**  | Mid-Year Population (P): 12,500,000; Total Live Births (B): 162,500.                                | Calculate the Crude Birth Rate (CBR).                                                    | Does the result indicate a high or low birth intensity?                                                     |
| **2.**  | Mid-Year Population (P): 8,000,000; Total Deaths (D): 64,000.                                       | Calculate the Crude Death Rate (CDR).                                                    | What level of general mortality does this represent?                                                        |
| **3.**  | CBR: 14.5 ‰; CDR: 10.1 ‰.                                                                         | Calculate the Crude Natural Growth Rate (CNGR).                                          | Is this population growing, stationary, or naturally declining?                                             |
| **4.**  | CNGR: -3.2 ‰; CDR: 9.8 ‰.                                                                         | Calculate the required Crude Birth Rate (CBR) for this region.                           | If migration is zero, is the population size increasing or decreasing overall?                              |
| **5.**  | Population (P): 4,000,000; Immigrants (I): 15,000; Emigrants (E): 23,000.                           | Calculate the Crude Net Migration Rate (CMigR).                                          | Does migration contribute to population gain or population loss?                                            |
| **6.**  | Total Population (P): 6,500,000; Total Marriages: 45,500.                                           | Calculate the Crude Marriage Rate (CMarR).                                               | What is the intensity of marriage formation?                                                                |
| **7.**  | Total Population (P): 18,000,000; Total Divorces: 54,000.                                           | Calculate the Crude Divorce Rate (CDivR).                                                | What is the frequency of divorces per 1,000 people?                                                         |
| **8.**  | P at Jan 1: 10,000,000; Births: 105,000; Deaths: 85,000; Net Migration (\$\\Delta N.M.\$): -5,000.  | Calculate the**absolute total change**in population size over the year.            | What is the final population size at the end of the year?                                                   |
| **9.**  | A population is​**stationary**​. Total Deaths (D) = 9,500.                                  | What is the total number of Live Births (B)?                                             | What is the implication for the overall population size, assuming migration is zero?                        |
| **10.** | P: 20,000,000; \$\\Delta N.G.\$: 60,000 people; Net Migration (\$\\Delta N.M.\$): 10,000 people.    | Calculate the Crude Natural Growth Rate (CNGR) and the Crude Net Migration Rate (CMigR). | Which factor (natural change or migration) is contributing more to the total population growth?             |
| **11.** | The CDR is 11.5 ‰. The population size is \$5,000,000\$.                                           | Calculate the absolute number of Deaths (D).                                             | If the CBR is 10.0 ‰, what conclusion can be drawn about the demographic transition phase of this country? |
| **12.** | P: 15,000,000. Natural Growth (\$\\Delta N.G.\$): 15,000. Net Migration (\$\\Delta N.M.\$): 30,000. | Calculate the total absolute population growth and the total growth rate (in ‰).        | What is the overall driver of population change?                                                            |

---

### Category 2: Labour Force Ratios (11 Exercises)

These exercises calculate indicators of labor market health, expressed in percentages (%). (WAP = Working-Age Population, LF = Labour Force, U = Unemployed).

| Ex. No.       | Data Provided                                                                 | Requirement                                                                                           | Conclusion/Interpretation                                                                        |
| :-------------- | :------------------------------------------------------------------------------ | :------------------------------------------------------------------------------------------------------ | :------------------------------------------------------------------------------------------------- |
| **1.**  | Working-Age Population (WAP): 14,000,000; Labour Force (LF): 8,400,000.       | Calculate the Activity Rate.                                                                          | What percentage of the working-age population is available for work?                             |
| **2.**  | WAP: 18,000,000; Employed Persons (E): 12,960,000.                            | Calculate the Employment Rate.                                                                        | What is the efficiency of utilization of the working-age population in employment?               |
| **3.**  | LF: 9,500,000; Unemployed Persons (U): 760,000.                               | Calculate the Total Unemployment Rate (UR).                                                           | Is this UR considered low or high (use general economic context knowledge)?                      |
| **4.**  | WAP: 7,000,000; LF: 4,500,000.                                                | Calculate the size of the**Inactive Population**(IP) within the working age.                    | Calculate the Inactive Rate.                                                                     |
| **5.**  | Total Pop: 20,000,000; Employed: 11,000,000; LF: 12,000,000.                  | Calculate the UR and the percentage of**Employed Persons**relative to the Total Population.     | What conclusion can you draw about the availability of workers versus the total population size? |
| **6.**  | UR: 7.5%; LF: 10,000,000.                                                     | Calculate the total number of​**Unemployed Persons (U)**​.                                    | Based on the ILO definition, list the three criteria these 750,000 people must satisfy.          |
| **7.**  | WAP: 16,000,000; Inactive Rate: 35%.                                          | Calculate the size of the​**Labour Force (LF)**​.                                             |                                                                                                  |
| **8.**  | Youth Pop (15-24): 3,000,000; Youth LF: 1,500,000; Youth Unemployed: 375,000. | Calculate the Youth Unemployment Rate (15–24).                                                       | How does this rate typically compare to the general UR, and why?                                 |
| **9.**  | Total Youth Pop (15-29): 4,000,000; NEETs: 600,000.                           | Calculate the NEETs Rate.                                                                             | Interpret what it means for a young person to be classified as a NEET.                           |
| **10.** | Unemployed Long-Term (\$\\geq 12\$ months): 200,000; LF: 10,000,000.          | Calculate the Long-Term Unemployment Rate.                                                            | What does a high long-term UR suggest about the persistence of labor market problems?            |
| **11.** | A person works in the family farm without receiving a salary.                 | State their**Employment Status**and their classification in the​**Active Population**​. | Explain why this individual is**not**classified as a "homemaker".                          |

---

### Category 3: Time Series Analysis (Absolute & Relative Change) (10 Exercises)

These exercises use time series data and the chain/base methods. Pay close attention to the required unit for the absolute change of rates.

| Ex. No.       | Indicator                   | Year 1 (\$y\_1\$) | Year 2 (\$y\_2\$) | Year 3 (\$y\_3\$) | Requirement                                                                                                                                                   | Conclusion/Interpretation                                                                     |
| :-------------- | :---------------------------- | :------------------ | :------------------ | :------------------ | :-------------------------------------------------------------------------------------------------------------------------------------------------------------- | :---------------------------------------------------------------------------------------------- |
| **1.**  | GDP (bil RON)               | 800               | 850               | 920               | Calculate the**Absolute Chain Change**of GDP between Y2 and Y3.                                                                                         | Did the absolute size of the economy increase or decrease between Y2 and Y3?                  |
| **2.**  | GDP (bil RON)               | 800               | 850               | 920               | Calculate the**Relative Chain Change**(\$R\_{t/(t-1)}\$) of GDP between Y2 and Y3.                                                                      | What was the percentage growth rate?                                                          |
| **3.**  | Unemployment Rate (%)       | 6.5               | 5.0               | 5.2               | Calculate the**Absolute Chain Change**of the UR between Y2 and Y3.                                                                                      | State the result using the correct unit (​**pp**​).                                   |
| **4.**  | Unemployment Rate (%)       | 6.5               | 5.0               | 5.2               | Calculate the**Relative Chain Change**(\$R\_{t/(t-1)}\$) of the UR between Y2 and Y3.                                                                   | Was the change in the unemployment rate size growth or decline?                               |
| **5.**  | Labour Productivity (Euros) | 55,000            | 58,000            | 60,000            | Calculate the**Absolute Base Change**(\$\\Delta\_{t/1}\$) of Labour Productivity for Y3, using Y1 as the base.                                          | What does the change indicate about the efficiency of the labor force over the entire period? |
| **6.**  | Activity Rate (%)           | 65.0              | 66.5              | 67.0              | Calculate the**Relative Base Change**(\$R\_{t/1}\$) of the Activity Rate for Y3, using Y1 as the base.                                                  | What was the total percentage increase in the Activity Rate from the base year?               |
| **7.**  | FDI Inflow (mil Euros)      | 1,000             | 1,200             | 1,150             | Calculate the**Index**(\$I\_{t/(t-1)}\$) of FDI Inflow between Y2 and Y3.                                                                               | Interpret the index result (growth or decline).                                               |
| **8.**  | GDP Nominal (mil RON)       | 500,000           | 540,000           | 594,000           | Calculate the**Average Annual Growth Rate**(AAGR) based on the total growth from Y1 to Y3 (assuming only two periods of change: Y1 to Y2 and Y2 to Y3). |                                                                                               |
| **9.**  | Inflation Rate (%)          | 3.0               | 5.0               | 7.0               | Calculate the**Absolute Change**of the Inflation Rate between Y2 and Y3.                                                                                | If inflation is the result of rising prices, what does this acceleration suggest?             |
| **10.** | Employed Persons (mil)      | 8.0               | 8.1               | 7.9               | Calculate the**Relative Chain Change**for the decline in Employed Persons between Y2 and Y3.                                                            | What was the percentage shrinkage in the employed population?                                 |

---

### Category 4: GDP, Productivity, and Price Indices (10 Exercises)

These exercises focus on core national accounts, index types, and inflation.

| Ex. No.       | Data Provided                                                                                                                                   | Requirement                                                                                                    | Conclusion/Interpretation                                                                         |
| :-------------- | :------------------------------------------------------------------------------------------------------------------------------------------------ | :--------------------------------------------------------------------------------------------------------------- | :-------------------------------------------------------------------------------------------------- |
| **1.**  | Private Consumption (C): 180; Investment (I): 50; Government Spending (G): 40; Exports (E): 35; Imports (I): 45. (All in bil. currency)         | Calculate GDP using the​**Expenditure Approach**​.                                                     | What is the contribution of Net Exports (\$NX\$) to the total GDP?                                |
| **2.**  | Gross Value Added (GVA): 200; Taxes on Product (Tax): 20; Subsidies on Product (Sv): 10. (All in bil. currency)                                 | Calculate GDP using the​**Output Approach**​.                                                          | What does the result indicate about the relationship between GVA and GDP in this case?            |
| **3.**  | GDP (Constant Prices): 400 bil; Active Population (LF): 10,000,000.                                                                             | Calculate the Labour Productivity per active worker.                                                           | Is the Labour Productivity expressed in Nominal or Real value?                                    |
| **4.**  | Item X Price 2020 (\$p\_0\$): 10; Item X Price 2023 (\$p\_1\$): 12. Item X Quantity 2020 (\$q\_0\$): 100; Item X Quantity 2023 (\$q\_1\$): 110. | Calculate the**Simple Value Index**(\$i\_{1/0}^v\$) for Item X.                                          | Explain how this index relates to the Simple Price and Quantity Indices for Item X.               |
| **5.**  | Laspeyres Price Index (\$i\_L^p\$) for Year 2: 1.05. Paasche Price Index (\$i\_P^p\$) for Year 2: 1.03.                                         | Calculate the Inflation Rate (IR) using the​**Laspeyres Index**​.                                      | What does the index result (above 1) imply about the overall price level?                         |
| **6.**  | Current Price of Coffee: 25 RON. Assumed Constant Inflation Rate (IR): 6% annually.                                                             | Calculate the price of the coffee after 8 years.                                                               | What conclusion can you draw about the impact of sustained inflation on purchasing power?         |
| **7.**  | Nominal GDP: 600 bil; GDP Deflator: 1.20 (2015=1.00).                                                                                           | Calculate the**Real GDP**(Constant Prices).                                                              | Why is calculating Real GDP necessary for economic analysis?                                      |
| **8.**  | An index measuring price change uses quantities from the**base period (0)**as the fixed weight.                                           | Identify this specific index type.                                                                             | Which index type (Laspeyres or Paasche) is typically used to compute the official Inflation Rate? |
| **9.**  | An index measuring quantity change uses prices from the**current period (1)**as the fixed weight.                                         | Identify this specific index type.                                                                             |                                                                                                   |
| **10.** | You are comparing Romania's GDP per capita (in national currency) with Hungary's GDP per capita.                                                | What specific unit (e.g., PPS or USD) should be used to ensure valid​**International Comparability**​? | Why are simple exchange rates (EXR) insufficient for a meaningful comparison of living standards? |

---

Your learning journey is going great! Once you've completed these calculations, we can move on to the complex theoretical concepts like spatial autocorrelation and NUTS classifications.

Which category do you want to start with?

