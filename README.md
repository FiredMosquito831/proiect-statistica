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

