import React, { useState, useEffect } from 'react';
import { Check, X, RefreshCw, BookOpen, BarChart2, AlertCircle, Moon, Sun, Coffee, ArrowRight, Award } from 'lucide-react';

// ------------------------------------------------------------------
// DATA EXTRACTION - EXTENDED QUESTION BANK
// ------------------------------------------------------------------

const rawQuestions = [
  // --- SET 1: Spatial Analysis & GeoDa ---
  {
    id: 's1_1',
    question: "According to Tobler's First Law of Geography:",
    options: [
      "Everything is related to everything else, but distant things are more related than near things",
      "Everything is related to everything else, but near things are more related than distant things",
      "Spatial autocorrelation is always negative in economic data",
      "Geographic location has no impact on statistical variables"
    ],
    answer: 1 // b
  },
  {
    id: 's1_2',
    question: "Which spatial weights matrix definition considers neighbors to be those sharing a common border or a common vertex (corner)?",
    options: ["Rook Contiguity", "Bishop Contiguity", "Queen Contiguity", "Block Weights"],
    answer: 2 // c
  },
  {
    id: 's1_3',
    question: "In GeoDa, which file extension contains the attribute data (the table with variable values)?",
    options: [".shp", ".shx", ".dbf", ".gal"],
    answer: 2 // c
  },
  {
    id: 's1_4',
    question: "A Global Moran’s I value of -0.8 suggests:",
    options: [
      "Strong positive spatial autocorrelation (Clustering)",
      "A random spatial distribution",
      "Strong negative spatial autocorrelation (Dispersion/Checkerboard pattern)",
      "No spatial dependence"
    ],
    answer: 2 // c
  },
  {
    id: 's1_5',
    question: "Which type of map in GeoDa divides the observations so that each class contains an equal number of spatial units?",
    options: ["Equal Intervals Map", "Quantile Map", "Standard Deviation Map", "Natural Breaks Map"],
    answer: 1 // b
  },
  {
    id: 's1_6',
    question: "In a Box Map (Hinge=1.5), the 'Upper Outlier' category represents values:",
    options: [
      "Greater than Q3 + 1.5 * IQR",
      "Greater than the Mean + 2 Standard Deviations",
      "Greater than the 99th percentile",
      "Greater than the Median + 1.5 * IQR"
    ],
    answer: 0 // a
  },
  {
    id: 's1_7',
    question: "A 'High-Low' (HL) cluster in a Local Moran's I analysis indicates:",
    options: [
      "A region with high values surrounded by neighbors with high values",
      "A region with low values surrounded by neighbors with low values",
      "A region with low values surrounded by neighbors with high values",
      "A region with high values surrounded by neighbors with low values"
    ],
    answer: 3 // d
  },
  {
    id: 's1_8',
    question: "Which spatial weight matrix file extension is typically associated with distance-based weights in GeoDa?",
    options: [".gal", ".gwt", ".dbf", ".prj"],
    answer: 1 // b
  },
  {
    id: 's1_9',
    question: "When checking for spatial autocorrelation, if the p-value (pseudo p-value) is 0.35, you should:",
    options: [
      "Reject the null hypothesis and conclude there is significant spatial autocorrelation",
      "Accept the null hypothesis and conclude the distribution is likely random",
      "Conclude there is strong positive autocorrelation",
      "Change the number of permutations to 99"
    ],
    answer: 1 // b
  },
  {
    id: 's1_10',
    question: "In a Moran Scatterplot, the Upper-Right quadrant (Quadrant I) corresponds to:",
    options: [
      "High values surrounded by Low values (HL)",
      "Low values surrounded by High values (LH)",
      "Low values surrounded by Low values (LL)",
      "High values surrounded by High values (HH)"
    ],
    answer: 3 // d
  },
  // ... Part II: Population & Labour Force ...
  {
    id: 's1_11',
    question: "How is the 'Natural Population Growth' calculated?",
    options: [
      "Immigrants minus Emigrants",
      "Live Births minus Deaths",
      "(Births - Deaths) + (Immigrants - Emigrants)",
      "Total Population at end of year minus Total Population at start of year"
    ],
    answer: 1 // b
  },
  {
    id: 's1_12',
    question: "Which NUTS level corresponds to the 'Development Regions' in Romania (e.g., North-East, West, Bucharest-Ilfov)?",
    options: ["NUTS 1", "NUTS 2", "NUTS 3", "LAU 1"],
    answer: 1 // b
  },
  {
    id: 's1_13',
    question: "The 'Activity Rate' is calculated as:",
    options: [
      "(Employed Population / Total Population) * 100",
      "(Active Population / Working Age Population) * 100",
      "(Unemployed Population / Active Population) * 100",
      "(Employed Population / Active Population) * 100"
    ],
    answer: 1 // b
  },
  {
    id: 's1_14',
    question: "According to the ILO definition, a person is 'Unemployed' if they are:",
    options: [
      "Without work, available for work, and actively seeking work",
      "Without work and discouraged from finding work",
      "Working part-time but looking for full-time work",
      "Without work and registered at a university"
    ],
    answer: 0 // a
  },
  {
    id: 's1_15',
    question: "Which of the following categories is included in the 'Inactive Population'?",
    options: [
      "Members of the armed forces",
      "Self-employed persons",
      "Full-time students and retirees",
      "Unpaid family workers"
    ],
    answer: 2 // c
  },
  {
    id: 's1_16',
    question: "The 'Employment Rate' measures:",
    options: [
      "The percentage of the active population that is employed",
      "The percentage of the working-age population that is employed",
      "The percentage of the total population that is employed",
      "The ratio of employees to employers"
    ],
    answer: 1 // b
  },
  {
    id: 's1_17',
    question: "Net Migration is defined as:",
    options: [
      "The number of people entering a country (Immigration)",
      "The number of people leaving a country (Emigration)",
      "The difference between Immigration and Emigration",
      "The sum of Immigration and Emigration"
    ],
    answer: 2 // c
  },
  {
    id: 's1_18',
    question: "A population pyramid with a wide base and a narrow top indicates:",
    options: [
      "An aging population",
      "A stationary population",
      "A young population with high birth rates and lower life expectancy",
      "A population with high net migration"
    ],
    answer: 2 // c
  },
  {
    id: 's1_19',
    question: "'Crude Rates' in demography (e.g., Crude Birth Rate) are typically expressed per:",
    options: ["100 inhabitants", "1,000 inhabitants", "10,000 inhabitants", "1,000,000 inhabitants"],
    answer: 1 // b
  },
  {
    id: 's1_20',
    question: "Who are 'Unpaid family workers'?",
    options: [
      "People who do domestic work (housewives/househusbands)",
      "People volunteering for NGOs",
      "People working in a family business without a formal wage",
      "People working in the black market"
    ],
    answer: 2 // c
  },
  // ... Part III: National Accounts ...
  {
    id: 's1_21',
    question: "Which approach calculates GDP as: Consumption + Investment + Government Spending + Net Exports?",
    options: ["The Production (Output) Approach", "The Income Approach", "The Expenditure Approach", "The Value Added Approach"],
    answer: 2 // c
  },
  {
    id: 's1_22',
    question: "The difference between Nominal GDP and Real GDP is that:",
    options: [
      "Nominal GDP includes taxes, Real GDP does not",
      "Nominal GDP is measured in current prices, Real GDP is measured in constant prices (adjusted for inflation)",
      "Real GDP includes the black market, Nominal GDP does not",
      "Nominal GDP excludes exports"
    ],
    answer: 1 // b
  },
  {
    id: 's1_23',
    question: "Gross Value Added (GVA) is calculated as:",
    options: [
      "Total Output + Intermediate Consumption",
      "Total Output - Intermediate Consumption",
      "Compensation of Employees + Taxes",
      "GDP + Subsidies"
    ],
    answer: 1 // b
  },
  {
    id: 's1_24',
    question: "The 'GDP Deflator' is used to:",
    options: [
      "Measure the unemployment rate",
      "Calculate the trade balance",
      "Convert Nominal GDP into Real GDP (measure price changes)",
      "Measure the inequality of income distribution"
    ],
    answer: 2 // c
  },
  {
    id: 's1_25',
    question: "Which price index uses the quantities of the base period (q0) as weights?",
    options: ["Paasche Index", "Laspeyres Index", "Fisher Index", "Simple Aggregate Index"],
    answer: 1 // b
  },
  {
    id: 's1_26',
    question: "Inflation is defined as:",
    options: [
      "A sustained increase in the general price level of goods and services",
      "A decrease in the general price level",
      "A decrease in the unemployment rate",
      "An increase in the purchasing power of money"
    ],
    answer: 0 // a
  },
  {
    id: 's1_27',
    question: "Purchasing Power Parity (PPP) is useful for:",
    options: [
      "Calculating the exact inflation rate of a single country",
      "Comparing the economic output of countries with different price levels",
      "Determining the stock market value of companies",
      "Calculating the nominal exchange rate"
    ],
    answer: 1 // b
  },
  {
    id: 's1_28',
    question: "In the Income Approach, GDP is the sum of:",
    options: [
      "C + I + G + NX",
      "Output - Intermediate Consumption",
      "Compensation of employees + Gross Operating Surplus + Mixed Income + Taxes on production - Subsidies",
      "Wages + Rent + Interest"
    ],
    answer: 2 // c
  },
  {
    id: 's1_29',
    question: "Which NUTS level corresponds to 'Macroregions' (e.g., RO1, RO2 in Romania)?",
    options: ["NUTS 1", "NUTS 2", "NUTS 3", "NUTS 0"],
    answer: 0 // a
  },
  {
    id: 's1_30',
    question: "What does a 'Fisher' price index represent?",
    options: [
      "The sum of Laspeyres and Paasche indices",
      "The arithmetic mean of Laspeyres and Paasche indices",
      "The geometric mean of Laspeyres and Paasche indices",
      "The difference between Laspeyres and Paasche indices"
    ],
    answer: 2 // c
  },

  // --- SET 2: Spatial Analysis 1-15, Population 16-30, NA 31-50 ---
  {
    id: 's2_1',
    question: "What does the .shx file extension represent in a shapefile set used in GeoDa?",
    options: [
      "The attribute table containing data",
      "The projection information",
      "The index of the spatial geometry that links the attributes to the shapes",
      "The actual coordinates of the polygon boundaries"
    ],
    answer: 2 // c
  },
  {
    id: 's2_2',
    question: "If you want to analyze spatial autocorrelation for a variable and its neighbors' average for a different variable, which method should you use?",
    options: [
      "Univariate Global Moran's I",
      "Bivariate Global Moran's I",
      "Differential Local Moran's I",
      "Standard Deviation Map"
    ],
    answer: 1 // b
  },
  {
    id: 's2_3',
    question: "In a Box Map with a Hinge = 3.0, the 'Lower Outlier' category includes values that are:",
    options: [
      "Lower than Q1 - 1.5 * IQR",
      "Lower than Q1 - 3.0 * IQR",
      "Lower than the mean - 3 standard deviations",
      "Lower than the 1st percentile"
    ],
    answer: 1 // b
  },
  {
    id: 's2_4',
    question: "What is the purpose of the 'Randomization' (permutations) process when calculating Moran’s I?",
    options: [
      "To randomly assign neighbors to regions",
      "To test the statistical significance of the Moran's I value by generating a reference distribution",
      "To smooth the data and remove outliers",
      "To convert the spatial weights matrix from Rook to Queen"
    ],
    answer: 1 // b
  },
  {
    id: 's2_5',
    question: "Which map type is most useful for identifying 'extreme values' based on percentiles (e.g., the top 1% and bottom 1%)?",
    options: ["Quantile Map", "Percentile Map", "Equal Intervals Map", "Unique Values Map"],
    answer: 1 // b
  },
  {
    id: 's2_6',
    question: "In the context of spatial weights, if region A is a neighbor of region B, and region B is a neighbor of region A, the matrix is said to be:",
    options: ["Standardized", "Symmetric", "Row-standardized", "Asymmetric"],
    answer: 1 // b
  },
  {
    id: 's2_7',
    question: "Which of the following is NOT a valid type of spatial weight matrix in GeoDa?",
    options: ["Rook Contiguity", "Queen Contiguity", "Time-Distance Weight", "k-Nearest Neighbors"],
    answer: 2 // c
  },
  {
    id: 's2_8',
    question: "If a region has a 'Not Significant' result in a Local Moran's I Cluster Map, it means:",
    options: [
      "The region has no data",
      "The region has no neighbors",
      "The local spatial autocorrelation is not statistically different from a random distribution (p-value > 0.05)",
      "The region has a value equal to zero"
    ],
    answer: 2 // c
  },
  {
    id: 's2_9',
    question: "What is the 'Spatial Lag' of a variable?",
    options: [
      "The value of the variable in the previous time period",
      "The weighted average of the values of the variable in the neighboring locations",
      "The difference between the maximum and minimum values in the neighborhood",
      "The standard deviation of the variable across all regions"
    ],
    answer: 1 // b
  },
  {
    id: 's2_10',
    question: "In a Connectivity Map (Histogram), what does the histogram display?",
    options: [
      "The distribution of the variable values (e.g., GDP)",
      "The distribution of the number of neighbors for each observation",
      "The distribution of the distances between centroids",
      "The distribution of the Moran's I values"
    ],
    answer: 1 // b
  },
  {
    id: 's2_11',
    question: "When saving a spatial weights matrix in GeoDa, which file format preserves the neighbor structure for future use?",
    options: [".csv", ".gal or .gwt", ".shp", ".xls"],
    answer: 1 // b
  },
  {
    id: 's2_12',
    question: "A 'Low-High' (LH) spatial outlier implies:",
    options: [
      "The region is rich, but its neighbors are poor",
      "The region is poor, and its neighbors are also poor",
      "The region has a low value, while its neighbors have high values",
      "The region has a high value, and its neighbors have high values"
    ],
    answer: 2 // c
  },
  {
    id: 's2_13',
    question: "Tobler's First Law of Geography implies that spatial dependence:",
    options: [
      "Decreases as distance increases",
      "Increases as distance increases",
      "Is constant regardless of distance",
      "Only exists at the NUTS 1 level"
    ],
    answer: 0 // a
  },
  {
    id: 's2_14',
    question: "Which classification method is best for comparing values relative to the average (mean)?",
    options: ["Quantile Map", "Box Map", "Standard Deviation Map", "Natural Breaks Map"],
    answer: 2 // c
  },
  {
    id: 's2_15',
    question: "In a Quantile Map with 4 classes (Quartile Map), what percentage of observations falls into each class?",
    options: ["10%", "20%", "25%", "50%"],
    answer: 2 // c
  },
  {
    id: 's2_16',
    question: "The 'Resident Population' definition usually requires a presence in the country for at least:",
    options: ["3 months", "6 months", "12 months", "5 years"],
    answer: 2 // c
  },
  {
    id: 's2_17',
    question: "Which of the following is NOT considered a demographic event affecting natural growth?",
    options: ["Live birth", "Death", "Marriage", "Emigration"],
    answer: 3 // d
  },
  {
    id: 's2_18',
    question: "The 'Crude Marriage Rate' is calculated as:",
    options: [
      "Total Marriages / Total Population * 1000",
      "Total Marriages / Adult Population * 1000",
      "Total Marriages / Number of Divorces * 100",
      "Total Marriages / Unmarried Population * 1000"
    ],
    answer: 0 // a
  },
  {
    id: 's2_19',
    question: "A 'Stationary Population' (zero natural growth) occurs when:",
    options: [
      "Net Migration is zero",
      "Births plus Immigrants equal Deaths plus Emigrants",
      "The number of live births equals the number of deaths",
      "The fertility rate is exactly 2.1"
    ],
    answer: 2 // c
  },
  {
    id: 's2_20',
    question: "Which indicator measures the 'intensity' of births within a population?",
    options: ["Crude Death Rate", "Crude Birth Rate", "Infant Mortality Rate", "Net Migration Rate"],
    answer: 1 // b
  },
  {
    id: 's2_21',
    question: "'Labour Resources' are typically calculated as:",
    options: [
      "Working Age Population - Inactive Population",
      "Working Age Population + Working Population outside working age - Inactive Working Age Population",
      "Employed + Unemployed",
      "Total Population - Pensioners"
    ],
    answer: 1 // b
  },
  {
    id: 's2_22',
    question: "Which NUTS level corresponds to 'Basic regions for the application of regional policies' (e.g., South-Muntenia in Romania)?",
    options: ["NUTS 1", "NUTS 2", "NUTS 3", "LAU 2"],
    answer: 1 // b
  },
  {
    id: 's2_23',
    question: "The 'Employment Status' that refers to a person working in their own enterprise with employees is:",
    options: ["Employee", "Employer (Owner)", "Self-employed (Own-account worker)", "Unpaid family worker"],
    answer: 1 // b
  },
  {
    id: 's2_24',
    question: "In the context of the Labour Force Balance, 'Civil Employment' excludes:",
    options: ["Self-employed persons", "Members of the armed forces", "Public sector employees", "Part-time workers"],
    answer: 1 // b
  },
  {
    id: 's2_25',
    question: "A 'Pro-natalist' population policy aims to:",
    options: ["Reduce the number of immigrants", "Encourage higher birth rates", "Increase the retirement age", "Reduce the mortality rate"],
    answer: 1 // b
  },
  {
    id: 's2_26',
    question: "The 'Dependency Ratio' usually compares:",
    options: [
      "The number of unemployed to the employed",
      "The dependent population (young <15 and elderly >64) to the working-age population (15-64)",
      "The number of pensioners to the number of children",
      "The inactive population to the active population"
    ],
    answer: 1 // b
  },
  {
    id: 's2_27',
    question: "Which age group is typically defined as 'Youth' for specific unemployment statistics (Youth Unemployment Rate)?",
    options: ["15-24 years", "18-30 years", "20-29 years", "Under 18 years"],
    answer: 0 // a
  },
  {
    id: 's2_28',
    question: "Net Migration is negative when:",
    options: ["Immigration > Emigration", "Emigration > Immigration", "Births > Deaths", "Deaths > Births"],
    answer: 1 // b
  },
  {
    id: 's2_29',
    question: "What is a 'Territorial Enclave' in macroeconomic statistics?",
    options: [
      "A region completely surrounded by water",
      "An embassy or military base located in another country's territory",
      "A free trade zone within a country",
      "A NUTS 3 region with high autonomy"
    ],
    answer: 1 // b
  },
  {
    id: 's2_30',
    question: "The 'Inactive Rate' is calculated as:",
    options: [
      "(Inactive Population / Total Population) * 100",
      "(Inactive Population / Working Age Population) * 100",
      "(Unemployed / Active Population) * 100",
      "(Pensioners / Total Population) * 100"
    ],
    answer: 1 // b
  },
  {
    id: 's2_31',
    question: "Which GDP calculation method involves summing 'Gross Value Added' (GVA) + Taxes - Subsidies?",
    options: ["Income Approach", "Expenditure Approach", "Production (Output) Approach", "Cost Approach"],
    answer: 2 // c
  },
  {
    id: 's2_32',
    question: "'Gross Fixed Capital Formation' (GFCF) is another term for:",
    options: ["Government Spending", "Investment", "Savings", "Depreciation"],
    answer: 1 // b
  },
  {
    id: 's2_33',
    question: "Which of the following is considered an 'intermediate consumption' and excluded from GDP to avoid double counting?",
    options: [
      "A consumer buying a car",
      "A bakery buying flour to make bread",
      "The government buying military equipment",
      "A company buying a new machine for its factory"
    ],
    answer: 1 // b
  },
  {
    id: 's2_34',
    question: "The 'GDP Deflator' is calculated as:",
    options: [
      "(Nominal GDP / Real GDP) * 100",
      "(Real GDP / Nominal GDP) * 100",
      "(CPI / PPI) * 100",
      "(Nominal GDP - Real GDP) / 100"
    ],
    answer: 0 // a
  },
  {
    id: 's2_35',
    question: "Which price index tends to overstate inflation because it uses a fixed basket of goods (base weights)?",
    options: ["Paasche Index", "Laspeyres Index", "Fisher Index", "GDP Deflator"],
    answer: 1 // b
  },
  {
    id: 's2_36',
    question: "'Hyperinflation' is typically defined as:",
    options: [
      "Inflation exceeding 2% per year",
      "Inflation exceeding 10% per year",
      "Extremely rapid and out-of-control inflation (e.g., >50% per month)",
      "A decrease in the general price level"
    ],
    answer: 2 // c
  },
  {
    id: 's2_37',
    question: "Purchasing Power Standards (PPS) are an artificial currency unit used by:",
    options: ["The World Bank", "The IMF", "Eurostat (European Union)", "The United Nations"],
    answer: 2 // c
  },
  {
    id: 's2_38',
    question: "If the Nominal GDP increases by 5% and the Inflation Rate is 5%, what happens to the Real GDP?",
    options: [
      "It increases by 5%",
      "It increases by 10%",
      "It remains approximately constant (0% growth)",
      "It decreases by 5%"
    ],
    answer: 2 // c
  },
  {
    id: 's2_39',
    question: "Which component is the largest part of GDP in most modern economies?",
    options: ["Investment (I)", "Government Spending (G)", "Private Consumption (C)", "Net Exports (NX)"],
    answer: 2 // c
  },
  {
    id: 's2_40',
    question: "The 'Chain Method' for calculating indices compares the current period (t) to:",
    options: ["A fixed base period (0)", "The previous period (t-1)", "The average of all periods", "The next period (t+1)"],
    answer: 1 // b
  },
  {
    id: 's2_41',
    question: "Real GDP is expressed in:",
    options: ["Current prices", "Constant prices (base year prices)", "Foreign currency", "Future prices"],
    answer: 1 // b
  },
  {
    id: 's2_42',
    question: "The 'Gross Operating Surplus' is a component of GDP in the:",
    options: ["Expenditure Approach", "Income Approach", "Production Approach", "Balance of Payments"],
    answer: 1 // b
  },
  {
    id: 's2_43',
    question: "'Deflation' occurs when:",
    options: [
      "The inflation rate is positive but decreasing (e.g., from 5% to 2%)",
      "The inflation rate is zero",
      "The inflation rate is negative (prices are falling)",
      "The GDP growth rate is negative"
    ],
    answer: 2 // c
  },
  {
    id: 's2_44',
    question: "The Fisher Price Index is considered 'ideal' because:",
    options: [
      "It is easier to calculate than Laspeyres",
      "It balances the biases of the Laspeyres and Paasche indices (geometric mean)",
      "It only uses current quantities",
      "It does not require price data"
    ],
    answer: 1 // b
  },
  {
    id: 's2_45',
    question: "If the 'Terms of Trade' (Export Prices / Import Prices) improve, it means:",
    options: [
      "A country gets fewer imports for the same amount of exports",
      "A country gets more imports for the same amount of exports",
      "The trade balance must be negative",
      "The currency has depreciated"
    ],
    answer: 1 // b
  },
  {
    id: 's2_46',
    question: "Which of the following is a 'stock' variable?",
    options: ["GDP", "Inflation rate", "National Wealth", "Annual Savings"],
    answer: 2 // c
  },
  {
    id: 's2_47',
    question: "'Taxes on products' (like VAT) are added to GVA to calculate GDP in the Production approach because:",
    options: [
      "They represent government production",
      "GDP is measured at market prices, while GVA is often at basic prices",
      "They are subsidies",
      "They represent the income of the black market"
    ],
    answer: 1 // b
  },
  {
    id: 's2_48',
    question: "An 'Individual Volume Index' (iq) is calculated as:",
    options: ["p1 / p0", "q1 / q0", "v1 / v0", "(q1 - q0) / q0"],
    answer: 1 // b
  },
  {
    id: 's2_49',
    question: "If the Consumer Price Index (CPI) is 120 (base = 100), the purchasing power of the currency has:",
    options: ["Increased", "Decreased", "Stayed the same", "Doubled"],
    answer: 1 // b
  },
  {
    id: 's2_50',
    question: "'Subsistence production' (producing for own consumption) is:",
    options: [
      "Fully excluded from GDP",
      "Included in GDP as part of household production estimates",
      "Only included if sold on the market",
      "Considered part of the black market"
    ],
    answer: 1 // b
  },

  // --- SET 3: Questions 51-100 (Advanced GeoDa, Macro Concepts, Demography) ---
  {
    id: 's3_51',
    question: "When merging a new dataset (e.g., from Excel) into an existing shapefile in GeoDa, what is the critical requirement for the 'Key' variable?",
    options: [
      "It must be a numeric variable",
      "It must have the exact same name in both files",
      "It must contain unique, identical values in both files to match the records",
      "It must be the first column in both tables"
    ],
    answer: 2 // c
  },
  {
    id: 's3_52',
    question: "What does the 'Calculator' function in the GeoDa Table menu allow you to do?",
    options: [
      "Calculate the Global Moran’s I",
      "Create new variables based on existing ones (e.g., calculating density = population/area)",
      "Calculate the distance between centroids",
      "Perform a regression analysis"
    ],
    answer: 1 // b
  },
  {
    id: 's3_53',
    question: "If you want to focus your analysis only on a specific subset of regions (e.g., remove islands), which sequence of steps is correct in GeoDa?",
    options: [
      "Select regions on map > Table > Delete",
      "Select regions > File > Save Project",
      "Select regions > Table > Selection Tool > Invert Selection > File > Save Selected As",
      "You cannot remove regions in GeoDa"
    ],
    answer: 2 // c
  },
  {
    id: 's3_54',
    question: "In a 'Connectivity Map' (obtained from the Weights Manager), what does the map display when you click on a specific region?",
    options: [
      "The value of the variable for that region",
      "The region itself and all its defined neighbors highlighted",
      "The distance to the nearest neighbor",
      "The local cluster type (High-High, Low-Low, etc.)"
    ],
    answer: 1 // b
  },
  {
    id: 's3_55',
    question: "Which file type is created when you save a spatial weights matrix based on 'Contiguity' (Rook/Queen) in GeoDa?",
    options: [".shp", ".gal", ".gwt", ".dbf"],
    answer: 1 // b
  },
  {
    id: 's3_56',
    question: "Which file type is created when you save a spatial weights matrix based on 'Distance' in GeoDa?",
    options: [".shp", ".gal", ".gwt", ".xml"],
    answer: 2 // c
  },
  {
    id: 's3_57',
    question: "When creating a distance-based weights matrix for European countries, why might you see a warning about 'unknown projection information'?",
    options: [
      "Because the data is corrupted",
      "Because the distance calculation on a sphere (earth) requires a projected coordinate system for accuracy",
      "Because GeoDa only works with US data",
      "Because you selected the wrong variable ID"
    ],
    answer: 1 // b
  },
  {
    id: 's3_58',
    question: "In the 'Variable Settings' dialog in GeoDa, if a numeric variable (like GDP) is imported as 'string' (text), what must you do?",
    options: [
      "It will work automatically",
      "Delete the variable and re-import",
      "Change the data type from 'string' to 'integer' or 'real' in the properties menu",
      "Rename the variable"
    ],
    answer: 2 // c
  },
  {
    id: 's3_59',
    question: "What is the purpose of 'Row Standardization' in a spatial weights matrix?",
    options: [
      "To ensure all weights sum to 1 for each location (creating a weighted average)",
      "To make the matrix symmetric",
      "To convert distance weights to contiguity weights",
      "To remove isolates from the analysis"
    ],
    answer: 0 // a
  },
  {
    id: 's3_60',
    question: "In a 'Map Movie' in GeoDa, the animation allows you to visualize:",
    options: [
      "The change in spatial neighbors over time",
      "The spatial distribution of a variable changing over sequential time periods (e.g., years)",
      "A 3D rotation of the map",
      "The regression line moving"
    ],
    answer: 1 // b
  },
  {
    id: 's3_61',
    question: "Which option in GeoDa allows you to view multiple maps for different time periods or variables side-by-side?",
    options: ["Map Movie", "Conditional Map", "Cartogram", "Standard Deviation Map"],
    answer: 1 // b
  },
  {
    id: 's3_62',
    question: "If you perform a 'Permutation Test' (Randomization) for Moran’s I and get a pseudo p-value of 0.001, this means:",
    options: [
      "The pattern is perfectly random",
      "The result is highly significant; there is a 0.1% chance of obtaining this result by randomness",
      "The Moran's I value is 0.001",
      "You used only 99 permutations"
    ],
    answer: 1 // b
  },
  {
    id: 's3_63',
    question: "A 'Cartogram' in GeoDa distorts the shape of the regions based on:",
    options: [
      "Their geographical area",
      "The value of a selected variable (e.g., regions with higher GDP appear larger)",
      "The number of neighbors",
      "The distance from the capital city"
    ],
    answer: 1 // b
  },
  {
    id: 's3_64',
    question: "When using 'K-Nearest Neighbors' to define weights, what does 'K' represent?",
    options: [
      "The distance threshold in kilometers",
      "The exact number of neighbors assigned to each region (e.g., the 4 closest)",
      "The minimum number of border points shared",
      "The kernel bandwidth"
    ],
    answer: 1 // b
  },
  {
    id: 's3_65',
    question: "Which graph in GeoDa displays the distribution of values for a single variable?",
    options: ["Scatterplot", "Histogram", "Box Plot", "Parallel Coordinate Plot"],
    answer: 1 // b
  },
  {
    id: 's3_66',
    question: "In the calculation of GDP by the Income Approach, 'Mixed Income' refers to:",
    options: [
      "The income of corporations",
      "The income of the government",
      "The income of self-employed persons/unincorporated enterprises (combining labor and capital return)",
      "The income from foreign investments"
    ],
    answer: 2 // c
  },
  {
    id: 's3_67',
    question: "The 'Terms of Trade' index represents:",
    options: [
      "The ratio of Export Prices to Import Prices",
      "The ratio of Exports to GDP",
      "The balance of trade (Exports - Imports)",
      "The exchange rate between two currencies"
    ],
    answer: 0 // a
  },
  {
    id: 's3_68',
    question: "If Nominal GDP grows by 10% and Real GDP grows by 3%, the approximate Inflation Rate (GDP Deflator change) is:",
    options: ["13%", "30%", "7% (10% - 3%)", "-7%"],
    answer: 2 // c
  },
  {
    id: 's3_69',
    question: "Why is the Laspeyres Price Index considered to have an 'upward bias' (overstating inflation)?",
    options: [
      "It assumes consumers do not substitute expensive goods for cheaper ones (uses fixed base basket)",
      "It uses current quantities which reflect substitution",
      "It excludes services",
      "It only includes raw materials"
    ],
    answer: 0 // a
  },
  {
    id: 's3_70',
    question: "Which indicator is best for comparing the 'Standard of Living' between two countries?",
    options: ["Nominal GDP", "Real GDP", "GDP per capita in PPS (Purchasing Power Standards)", "Total National Wealth"],
    answer: 2 // c
  },
  {
    id: 's3_71',
    question: "'Intermediate Consumption' consists of:",
    options: [
      "Goods bought by households for final use",
      "Goods and services consumed as inputs by a process of production",
      "Capital goods (machinery) bought by firms",
      "Government transfer payments"
    ],
    answer: 1 // b
  },
  {
    id: 's3_72',
    question: "The 'Unit Labour Cost' is defined as:",
    options: ["Total Labour Cost / Real Output", "Total Wages / Number of Employees", "Real Output / Total Hours Worked", "CPI / Nominal Wage"],
    answer: 0 // a
  },
  {
    id: 's3_73',
    question: "Which of the following is a 'Flow' variable?",
    options: [
      "The total debt of a country on Dec 31st",
      "The number of houses in a city",
      "The Gross Domestic Product (GDP) generated in 2023",
      "The unemployment rate at a specific moment"
    ],
    answer: 2 // c
  },
  {
    id: 's3_74',
    question: "Which of the following is a 'Stock' variable?",
    options: ["Annual Inflation Rate", "National Wealth", "Monthly Exports", "Daily Consumer Spending"],
    answer: 1 // b
  },
  {
    id: 's3_75',
    question: "What is the 'Natural Rate of Unemployment'?",
    options: [
      "Zero unemployment",
      "The rate of unemployment when the economy is in a recession",
      "The rate of unemployment consistent with stable inflation (includes frictional and structural unemployment)",
      "The rate of unemployment among the youth only"
    ],
    answer: 2 // c
  },
  {
    id: 's3_76',
    question: "'Frictional Unemployment' is caused by:",
    options: [
      "A general economic downturn (recession)",
      "People moving between jobs or entering the workforce for the first time",
      "A mismatch between worker skills and job requirements",
      "Seasonal changes in demand"
    ],
    answer: 1 // b
  },
  {
    id: 's3_77',
    question: "'Structural Unemployment' arises from:",
    options: [
      "Temporary transitions between jobs",
      "A lack of aggregate demand in the economy",
      "Fundamental changes in the economy (e.g., technology) making certain skills obsolete",
      "Short-term contract expirations"
    ],
    answer: 2 // c
  },
  {
    id: 's3_78',
    question: "The 'Gini Coefficient' measures:",
    options: ["The rate of inflation", "The level of income inequality in a population", "The spatial autocorrelation of income", "The growth of GDP"],
    answer: 1 // b
  },
  {
    id: 's3_79',
    question: "In the equation of exchange MV = PQ, what does V stand for?",
    options: ["Value of goods", "Velocity of money", "Volume of trade", "Variance of prices"],
    answer: 1 // b
  },
  {
    id: 's3_80',
    question: "A 'Deflationary Gap' occurs when:",
    options: [
      "Actual output is above potential output",
      "Actual output is below potential output (demand is insufficient)",
      "Inflation is rising",
      "Exports exceed imports"
    ],
    answer: 1 // b
  },
  {
    id: 's3_81',
    question: "The 'Infant Mortality Rate' is calculated as:",
    options: [
      "(Deaths of infants under 1 year / Total Live Births) * 1000",
      "(Deaths of infants under 1 year / Total Population) * 1000",
      "(Deaths of children under 5 / Total Live Births) * 1000",
      "(Stillbirths / Total Live Births) * 1000"
    ],
    answer: 0 // a
  },
  {
    id: 's3_82',
    question: "'Life Expectancy at Birth' represents:",
    options: [
      "The average age at which people currently die",
      "The average number of years a newborn is expected to live if current mortality rates continue",
      "The maximum age reported in the census",
      "The age at which 50% of the population has died"
    ],
    answer: 1 // b
  },
  {
    id: 's3_83',
    question: "The 'Total Fertility Rate' (TFR) is:",
    options: [
      "The number of births per 1,000 women",
      "The average number of children a woman would have over her lifetime given current age-specific fertility rates",
      "The percentage of women who have children",
      "The natural growth rate of the population"
    ],
    answer: 1 // b
  },
  {
    id: 's3_84',
    question: "Which population pyramid shape indicates a 'declining' population?",
    options: [
      "Wide base, narrow top (Triangle)",
      "Straight sides (Rectangle)",
      "Narrow base, wider middle/top (Urn/Coffin shape)",
      "Wide base, wide top"
    ],
    answer: 2 // c
  },
  {
    id: 's3_85',
    question: "'Urbanization Rate' measures:",
    options: [
      "The speed at which cities are built",
      "The percentage of the total population living in urban areas",
      "The number of cities in a country",
      "The ratio of rural to urban income"
    ],
    answer: 1 // b
  },
  {
    id: 's3_86',
    question: "A 'Mega-city' is typically defined as a metropolitan area with a population in excess of:",
    options: ["1 million", "5 million", "10 million", "20 million"],
    answer: 2 // c
  },
  {
    id: 's3_87',
    question: "'Brain Drain' refers to:",
    options: [
      "The loss of memory in aging populations",
      "The emigration of highly educated and skilled individuals from a country",
      "The movement of students to universities",
      "The decline in education quality"
    ],
    answer: 1 // b
  },
  {
    id: 's3_88',
    question: "'Remittances' are:",
    options: [
      "Taxes paid by immigrants",
      "Funds transferred by migrants to their home country",
      "Government subsidies for migration",
      "Payments for visa applications"
    ],
    answer: 1 // b
  },
  {
    id: 's3_89',
    question: "Which NUTS level is most commonly used for analyzing 'small regions for specific diagnoses'?",
    options: ["NUTS 1", "NUTS 2", "NUTS 3", "LAU 2"],
    answer: 2 // c
  },
  {
    id: 's3_90',
    question: "In the European Union, the 'Cohesion Policy' aims to:",
    options: [
      "Reduce disparities between the levels of development of various regions",
      "Create a single European army",
      "Standardize the language spoken in all regions",
      "Increase the number of NUTS 1 regions"
    ],
    answer: 0 // a
  },
  {
    id: 's3_91',
    question: "The 'Old Age Dependency Ratio' is calculated as:",
    options: [
      "(Population 65+ / Population 15-64) * 100",
      "(Population 65+ / Total Population) * 100",
      "(Population 65+ / Population 0-14) * 100",
      "(Population 0-14 / Population 65+) * 100"
    ],
    answer: 0 // a
  },
  {
    id: 's3_92',
    question: "What is a 'Commuter Belt'?",
    options: [
      "A zone of industrial factories",
      "The area surrounding a city from which people travel daily to work in the city",
      "A region with high unemployment",
      "A green zone where no building is allowed"
    ],
    answer: 1 // b
  },
  {
    id: 's3_93',
    question: "'Population Density' is calculated as:",
    options: [
      "Total Population / Total Land Area",
      "Total Land Area / Total Population",
      "Urban Population / Rural Population",
      "Number of Households / Total Land Area"
    ],
    answer: 0 // a
  },
  {
    id: 's3_94',
    question: "'Spatial Segregation' refers to:",
    options: [
      "The even distribution of population groups across space",
      "The unequal distribution of different social groups across space (clustering of groups)",
      "The administrative division of a country",
      "The process of urbanization"
    ],
    answer: 1 // b
  },
  {
    id: 's3_95',
    question: "Which of the following is a 'Pull Factor' in migration?",
    options: [
      "War in the home country",
      "High unemployment in the home country",
      "Better job opportunities in the destination country",
      "Natural disasters in the home country"
    ],
    answer: 2 // c
  },
  {
    id: 's3_96',
    question: "Which of the following is a 'Push Factor' in migration?",
    options: [
      "Political stability in the destination country",
      "Higher wages in the destination country",
      "Poverty and lack of jobs in the home country",
      "Better education systems in the destination country"
    ],
    answer: 2 // c
  },
  {
    id: 's3_97',
    question: "'Daily Urban Systems' or 'Functional Urban Areas' are defined based on:",
    options: [
      "Historical city walls",
      "Commuting flows and economic integration",
      "Political voting districts",
      "Telephone area codes"
    ],
    answer: 1 // b
  },
  {
    id: 's3_98',
    question: "'Gentrification' describes:",
    options: [
      "The decline of inner-city neighborhoods",
      "The movement of wealthy people into deteriorating urban areas, improving housing but displacing low-income residents",
      "The expansion of suburbs",
      "The process of industrialization"
    ],
    answer: 1 // b
  },
  {
    id: 's3_99',
    question: "'Suburbanization' is the process of:",
    options: [
      "Population moving from rural areas to city centers",
      "Population moving from city centers to the outskirts (suburbs)",
      "Population moving from one country to another",
      "The decline of small towns"
    ],
    answer: 1 // b
  },
  {
    id: 's3_100',
    question: "The 'Demographic Transition Model' describes:",
    options: [
      "The migration of people from East to West",
      "The transition from high birth/death rates to low birth/death rates as a country develops",
      "The change in government political parties",
      "The transition from an industrial to a service economy"
    ],
    answer: 1 // b
  },

  // --- SET 4: Questions 101-150 (GeoDa Operations, Indicators, Mixed) ---
  {
    id: 's4_101',
    question: "In GeoDa, when you want to create a spatial weights matrix, which menu icon do you click?",
    options: ["The 'Table' icon", "The 'W' (Weights Manager) icon", "The 'Map' icon", "The 'Scatterplot' icon"],
    answer: 1 // b
  },
  {
    id: 's4_102',
    question: "What is the minimum number of observations required to calculate a valid Moran's I in GeoDa?",
    options: [
      "2",
      "10",
      "30",
      "There is no strict software limit, but statistical validity requires a sufficient sample size"
    ],
    answer: 2 // c
  },
  {
    id: 's4_103',
    question: "If you have a shapefile of European countries and you want to include islands like Iceland and Malta in your spatial analysis, which weight matrix is least suitable?",
    options: [
      "Distance-based (k-nearest neighbors)",
      "Distance-based (threshold distance)",
      "Rook Contiguity",
      "Kernel weights"
    ],
    answer: 2 // c
  },
  {
    id: 's4_104',
    question: "In a 'Percentile Map', the class corresponding to the '> 99%' percentile represents:",
    options: [
      "The top 1% of observations with the highest values",
      "The top 99% of observations",
      "The observations with values greater than 99",
      "The average of the top 1%"
    ],
    answer: 0 // a
  },
  {
    id: 's4_105',
    question: "When performing a 'Univariate Local Moran's I' analysis, which of the following windows is not typically an output option?",
    options: ["Cluster Map", "Significance Map", "Moran Scatter Plot", "Regression Residuals Plot"],
    answer: 3 // d
  },
  {
    id: 's4_106',
    question: "In the context of spatial lag, if W is row-standardized, what does the spatial lag Wy represent?",
    options: [
      "The sum of the neighbors' values",
      "The weighted average of the neighbors' values",
      "The variance of the neighbors' values",
      "The maximum value among neighbors"
    ],
    answer: 1 // b
  },
  {
    id: 's4_107',
    question: "A 'Natural Breaks (Jenks)' classification method in mapping aims to:",
    options: [
      "Create classes with an equal number of features",
      "Create classes with equal range intervals",
      "Maximize the variance between classes and minimize the variance within classes",
      "Align class breaks with standard deviation units"
    ],
    answer: 2 // c
  },
  {
    id: 's4_108',
    question: "If the Global Moran’s I is statistically significant and positive, what does the 'Randomization' histogram typically look like?",
    options: [
      "The observed I value (vertical line) is in the middle of the distribution",
      "The observed I value is far to the right of the reference distribution",
      "The observed I value is far to the left of the reference distribution",
      "The distribution is flat (uniform)"
    ],
    answer: 1 // b
  },
  {
    id: 's4_109',
    question: "In GeoDa, if you want to check if two variables are spatially correlated (e.g., GDP in one region and Education in its neighbors), you use:",
    options: ["Univariate Moran's I", "Bivariate Moran's I", "Spatial Regression", "Principal Component Analysis"],
    answer: 1 // b
  },
  {
    id: 's4_110',
    question: "Which of the following is a requirement for the 'Key Variable' when merging a .dbf file with a .csv file in GeoDa?",
    options: [
      "It must be a continuous variable",
      "It must be unique for every observation (no duplicates)",
      "It must be text-only",
      "It must be the 'ID' column automatically generated by GeoDa"
    ],
    answer: 1 // b
  },
  {
    id: 's4_111',
    question: "What does a 'Lisa Cluster Map' display?",
    options: [
      "Only the statistically significant local clusters (HH, LL, HL, LH)",
      "All regions colored by their GDP value",
      "The distance between capital cities",
      "The raw values of the Moran's I coefficient"
    ],
    answer: 0 // a
  },
  {
    id: 's4_112',
    question: "The 'Hinge' in a Box Map determines:",
    options: [
      "The number of classes in the map",
      "The threshold for identifying outliers (e.g., 1.5 or 3.0 times the IQR)",
      "The center of the map projection",
      "The color scheme used"
    ],
    answer: 1 // b
  },
  {
    id: 's4_113',
    question: "In spatial analysis, 'Isolates' refers to:",
    options: [
      "Regions with extremely high values",
      "Regions with zero values",
      "Regions that have no neighbors based on the defined weights matrix",
      "Variables that are not correlated with any other variable"
    ],
    answer: 2 // c
  },
  {
    id: 's4_114',
    question: "When calculating a distance-based weight matrix, the 'Euclidean Distance' is calculated based on:",
    options: [
      "The driving distance between regions",
      "The straight-line distance between the centroids (geometric centers) of the regions",
      "The length of the shared border",
      "The difference in population size"
    ],
    answer: 1 // b
  },
  {
    id: 's4_115',
    question: "If a spatial weights matrix is 'Row-Standardized', the sum of weights for each row equals:",
    options: ["0", "1", "The number of neighbors", "N (the total number of observations)"],
    answer: 1 // b
  },
  {
    id: 's4_116',
    question: "'Gross National Income' (GNI) differs from GDP because:",
    options: [
      "GNI includes net primary income from abroad (wages, property income)",
      "GNI excludes government spending",
      "GNI is always smaller than GDP",
      "GNI measures the value of stocks, while GDP measures flows"
    ],
    answer: 0 // a
  },
  {
    id: 's4_117',
    question: "The 'Potential GDP' of an economy refers to:",
    options: [
      "The maximum possible output an economy can sustain without generating inflation",
      "The GDP recorded in the most successful year",
      "The GDP forecasted for the next 10 years",
      "The GDP if everyone worked 24 hours a day"
    ],
    answer: 0 // a
  },
  {
    id: 's4_118',
    question: "Which of the following would be included in the calculation of GDP?",
    options: [
      "The sale of a used car between two neighbors",
      "The value of vegetables grown in a garden for personal consumption (in standard non-imputed GDP)",
      "The commission paid to a real estate agent for selling a used house",
      "Social security payments made by the government to retirees"
    ],
    answer: 2 // c
  },
  {
    id: 's4_119',
    question: "'Structural Change' in an economy typically involves:",
    options: [
      "A temporary dip in GDP due to seasonality",
      "A long-term shift in the fundamental structure of the economy (e.g., from agriculture to services)",
      "A change in the currency exchange rate",
      "An increase in the inflation rate for one month"
    ],
    answer: 1 // b
  },
  {
    id: 's4_120',
    question: "The 'Dependency Ratio' is considered a measure of:",
    options: [
      "Economic growth",
      "The economic burden the productive portion of the population must support",
      "The number of students in a country",
      "The ratio of exports to imports"
    ],
    answer: 1 // b
  },
  {
    id: 's4_121',
    question: "In the equation GDP = C + I + G + (X - M), what does 'I' stand for?",
    options: ["Income", "Interest Rates", "Investment (Gross Capital Formation)", "Imports"],
    answer: 2 // c
  },
  {
    id: 's4_122',
    question: "Which index is used to adjust the poverty line for inflation?",
    options: ["The GDP Deflator", "The Consumer Price Index (CPI)", "The Producer Price Index (PPI)", "The House Price Index"],
    answer: 1 // b
  },
  {
    id: 's4_123',
    question: "'Cost-Push Inflation' is caused by:",
    options: [
      "An increase in aggregate demand",
      "An increase in the costs of production (e.g., rising oil prices or wages)",
      "Printing too much money",
      "A decrease in taxes"
    ],
    answer: 1 // b
  },
  {
    id: 's4_124',
    question: "The 'Participation Rate' (or Activity Rate) typically:",
    options: [
      "Increases when more students decide to work part-time",
      "Decreases when the retirement age is raised",
      "Is 100% in most developed countries",
      "Is unrelated to demographic aging"
    ],
    answer: 0 // a
  },
  {
    id: 's4_125',
    question: "'Gross Capital Formation' consists of:",
    options: [
      "Gross Fixed Capital Formation + Changes in Inventories",
      "Government Spending + Taxes",
      "Savings + Investment",
      "Exports - Imports"
    ],
    answer: 0 // a
  },
  {
    id: 's4_126',
    question: "If the Nominal GDP is 1000 and the Real GDP is 800, the GDP Deflator is:",
    options: ["80", "120", "125", "200"],
    answer: 2 // c
  },
  {
    id: 's4_127',
    question: "The 'Underemployment Rate' includes:",
    options: [
      "Only people who have no job",
      "People who are working part-time but would prefer to work full-time",
      "People who are retired",
      "Students who do not want to work"
    ],
    answer: 1 // b
  },
  {
    id: 's4_128',
    question: "'Remittances' are significant for some economies because:",
    options: [
      "They increase the GDP directly",
      "They represent a flow of income from workers abroad to their home country, increasing GNI",
      "They are a tax paid to the government",
      "They reduce the local inflation rate"
    ],
    answer: 1 // b
  },
  {
    id: 's4_129',
    question: "Which of the following is a 'Lagging Indicator' of the economy?",
    options: [
      "Stock market returns",
      "Unemployment rate (tends to rise after a recession has started)",
      "New building permits",
      "Consumer confidence"
    ],
    answer: 1 // b
  },
  {
    id: 's4_130',
    question: "The 'Shadow Economy' (or Underground Economy) refers to:",
    options: [
      "Economic activities that are illegal or legal but unreported for tax purposes",
      "The economy of shadow puppetry",
      "The agricultural sector only",
      "The mining sector"
    ],
    answer: 0 // a
  },
  {
    id: 's4_131',
    question: "The 'Replacement Level Fertility' is generally considered to be:",
    options: ["1.0 children per woman", "2.1 children per woman", "3.0 children per woman", "4.5 children per woman"],
    answer: 1 // b
  },
  {
    id: 's4_132',
    question: "'Life Expectancy' is usually higher for:",
    options: [
      "Men than women",
      "Women than men",
      "It is exactly the same for both",
      "Rural populations compared to urban populations in all countries"
    ],
    answer: 1 // b
  },
  {
    id: 's4_133',
    question: "Which of the following is a 'NUTS 2' region in Romania?",
    options: ["Nord-Est", "Suceava", "Romania", "Bacau"],
    answer: 0 // a
  },
  {
    id: 's4_134',
    question: "A 'Population Pyramid' that looks like a rectangle (vertical sides) suggests:",
    options: ["Rapid population growth", "Slow or zero population growth", "A baby boom", "High mortality rates"],
    answer: 1 // b
  },
  {
    id: 's4_135',
    question: "'Internal Migration' refers to:",
    options: [
      "Moving from one country to another",
      "Moving from one region to another within the same country",
      "Commuting to work daily",
      "Tourists visiting a different city"
    ],
    answer: 1 // b
  },
  {
    id: 's4_136',
    question: "The 'Old-Age Dependency Ratio' is calculated as:",
    options: [
      "(Population 65+ / Population 15-64) * 100",
      "(Population 65+ / Total Population) * 100",
      "(Population 0-14 / Population 65+) * 100",
      "(Population 15-64 / Population 65+) * 100"
    ],
    answer: 0 // a
  },
  {
    id: 's4_137',
    question: "Which factor does NOT directly affect the size of the labor force?",
    options: [
      "Population aging",
      "Migration flows",
      "The inflation rate",
      "Labor market participation of women"
    ],
    answer: 2 // c
  },
  {
    id: 's4_138',
    question: "'Urban Sprawl' refers to:",
    options: [
      "The vertical growth of skyscrapers in city centers",
      "The uncontrolled expansion of urban areas into the surrounding countryside",
      "The decrease in urban population",
      "The improvement of public transport"
    ],
    answer: 1 // b
  },
  {
    id: 's4_139',
    question: "The 'Sex Ratio' at birth is typically:",
    options: [
      "50 boys to 50 girls",
      "Approximately 105 boys to 100 girls",
      "Approximately 100 boys to 105 girls",
      "90 boys to 100 girls"
    ],
    answer: 1 // b
  },
  {
    id: 's4_140',
    question: "A 'Demographic Dividend' occurs when:",
    options: [
      "The birth rate is very high",
      "The working-age population is large relative to the dependent population",
      "The elderly population is the largest group",
      "The government pays a dividend to all citizens"
    ],
    answer: 1 // b
  },
  {
    id: 's4_141',
    question: "If you want to map the 'Unemployment Rate' in GeoDa to see which regions are above or below the national average in standard deviation units, you use:",
    options: ["A Standard Deviation Map", "A Quantile Map", "A Natural Breaks Map", "A Raw Rate Map"],
    answer: 0 // a
  },
  {
    id: 's4_142',
    question: "To calculate the 'Real Wage Index', you need:",
    options: [
      "The Nominal Wage Index and the GDP Deflator",
      "The Nominal Wage Index and the Consumer Price Index (CPI)",
      "The Unemployment Rate and the CPI",
      "The Nominal Wage Index and the Exchange Rate"
    ],
    answer: 1 // b
  },
  {
    id: 's4_143',
    question: "Which of the following is a qualitative variable often used in regional analysis?",
    options: ["GDP per capita", "Region Name / ID", "Population Density", "Unemployment Rate"],
    answer: 1 // b
  },
  {
    id: 's4_144',
    question: "If specific regions in a dataset have missing values (e.g., -999), how does this affect the Quantile Map in GeoDa?",
    options: [
      "It treats -999 as a very low value and puts it in the first quantile",
      "It automatically imputes the mean",
      "It ignores them or categorizes them separately if defined as missing value codes",
      "It crashes the software"
    ],
    answer: 2 // c
  },
  {
    id: 's4_145',
    question: "The 'Rate of Natural Increase' is negative when:",
    options: ["Deaths exceed Births", "Births exceed Deaths", "Emigration exceeds Immigration", "Immigration exceeds Emigration"],
    answer: 0 // a
  },
  {
    id: 's4_146',
    question: "Which NUTS level is typically used for EU cohesion policy funding eligibility?",
    options: ["NUTS 1", "NUTS 2", "NUTS 3", "LAU"],
    answer: 1 // b
  },
  {
    id: 's4_147',
    question: "In a 'Scatterplot Matrix' in GeoDa, you can visualize:",
    options: [
      "The relationship between multiple pairs of variables simultaneously",
      "The spatial location of all variables",
      "The time series of one variable",
      "The 3D structure of the data"
    ],
    answer: 0 // a
  },
  {
    id: 's4_148',
    question: "'Purchasing Power Parity' (PPP) GDP is usually higher than Nominal GDP in:",
    options: [
      "Developed countries with high price levels",
      "Developing countries with low price levels (because the cost of living is lower)",
      "Countries with high inflation",
      "Countries with large populations"
    ],
    answer: 1 // b
  },
  {
    id: 's4_149',
    question: "If the Global Moran's I is 0.4 with a p-value of 0.30, you should conclude:",
    options: [
      "There is significant positive autocorrelation",
      "There is significant negative autocorrelation",
      "There is insufficient evidence to reject the null hypothesis of random distribution",
      "The data is perfectly clustered"
    ],
    answer: 2 // c
  },
  {
    id: 's4_150',
    question: "Which of the following best describes 'Frictional Unemployment'?",
    options: [
      "Unemployment caused by workers changing jobs or entering the labor force",
      "Unemployment caused by a recession",
      "Unemployment caused by automation",
      "Unemployment caused by seasonal weather"
    ],
    answer: 0 // a
  }
];

// ------------------------------------------------------------------
// APP LOGIC
// ------------------------------------------------------------------

export default function App() {
  const [appState, setAppState] = useState('setup'); // 'setup' | 'test' | 'results'
  const [numQuestions, setNumQuestions] = useState(20);
  const [selectedQuestions, setSelectedQuestions] = useState([]);
  const [userAnswers, setUserAnswers] = useState({}); // { questionId: optionIndex }
  const [score, setScore] = useState({ correct: 0, wrong: 0, total: 0 });
  const [darkMode, setDarkMode] = useState(false);

  // Effect to toggle dark class on body/html if needed, but here we wrap in a div
  useEffect(() => {
    if (darkMode) {
      document.documentElement.classList.add('dark');
    } else {
      document.documentElement.classList.remove('dark');
    }
  }, [darkMode]);

  const startTest = () => {
    const shuffled = [...rawQuestions].sort(() => 0.5 - Math.random());
    const actualNum = Math.min(numQuestions, rawQuestions.length);
    const subset = shuffled.slice(0, actualNum);
    
    setSelectedQuestions(subset);
    setUserAnswers({});
    setScore({ correct: 0, wrong: 0, total: actualNum });
    setAppState('test');
    window.scrollTo(0, 0);
  };

  const handleAnswer = (qId, optionIndex) => {
    setUserAnswers(prev => ({
      ...prev,
      [qId]: optionIndex
    }));
  };

  const finishTest = () => {
    let correctCount = 0;
    let wrongCount = 0;

    selectedQuestions.forEach(q => {
      if (userAnswers[q.id] === q.answer) {
        correctCount++;
      } else {
        wrongCount++;
      }
    });

    setScore({
      correct: correctCount,
      wrong: wrongCount,
      total: selectedQuestions.length
    });
    setAppState('results');
    window.scrollTo(0, 0);
  };

  const resetApp = () => {
    setAppState('setup');
    setUserAnswers({});
  };

  const getOptionClass = (q, optIndex) => {
    if (appState !== 'results') {
      return userAnswers[q.id] === optIndex
        ? "bg-indigo-100 border-indigo-500 text-indigo-800 dark:bg-indigo-900/50 dark:border-indigo-400 dark:text-indigo-100 ring-1 ring-indigo-500 dark:ring-indigo-400"
        : "bg-white dark:bg-gray-800 hover:bg-gray-50 dark:hover:bg-gray-700 border-gray-200 dark:border-gray-700 text-gray-700 dark:text-gray-200";
    } else {
      const isSelected = userAnswers[q.id] === optIndex;
      const isCorrect = q.answer === optIndex;

      if (isCorrect) {
        return "bg-emerald-100 border-emerald-500 text-emerald-800 dark:bg-emerald-900/40 dark:text-emerald-100 dark:border-emerald-400 font-medium ring-1 ring-emerald-500";
      }
      if (isSelected && !isCorrect) {
        return "bg-rose-100 border-rose-500 text-rose-800 dark:bg-rose-900/40 dark:text-rose-100 dark:border-rose-400 ring-1 ring-rose-500";
      }
      return "bg-gray-50 dark:bg-gray-800/50 border-gray-200 dark:border-gray-700 text-gray-400 dark:text-gray-500 opacity-60";
    }
  };

  // ------------------------------------------------------------------
  // REUSABLE COMPONENTS
  // ------------------------------------------------------------------

  const ThemeToggle = () => (
    <button 
      onClick={() => setDarkMode(!darkMode)}
      className="p-2 rounded-full bg-gray-100 dark:bg-gray-700 text-gray-600 dark:text-yellow-300 hover:bg-gray-200 dark:hover:bg-gray-600 transition-colors"
      title="Toggle Dark Mode"
    >
      {darkMode ? <Sun className="w-5 h-5" /> : <Moon className="w-5 h-5" />}
    </button>
  );

  // Sidebar / Right Column Content
  const SidebarContent = () => (
    <div className="bg-white dark:bg-gray-800 rounded-2xl shadow-sm border border-gray-200 dark:border-gray-700 p-6 sticky top-24">
      <div className="mb-6 text-center">
        <div className="w-16 h-16 bg-indigo-100 dark:bg-indigo-900/50 rounded-full flex items-center justify-center mx-auto mb-3">
          {appState === 'results' ? <Award className="w-8 h-8 text-indigo-600 dark:text-indigo-400" /> : <Coffee className="w-8 h-8 text-indigo-600 dark:text-indigo-400" />}
        </div>
        <h3 className="text-lg font-bold text-gray-900 dark:text-white">
          {appState === 'results' ? 'Great Job!' : 'Study Session'}
        </h3>
        <p className="text-sm text-gray-500 dark:text-gray-400 mt-1">
          {appState === 'results' ? 'Here is how you did' : 'Stay focused, you got this!'}
        </p>
      </div>

      <div className="space-y-4">
        <div className="bg-gray-50 dark:bg-gray-700/50 rounded-xl p-4 flex justify-between items-center">
          <span className="text-sm text-gray-600 dark:text-gray-300">Progress</span>
          <span className="font-bold text-indigo-600 dark:text-indigo-400">
            {appState === 'results' ? '100%' : `${Math.round((Object.keys(userAnswers).length / score.total) * 100)}%`}
          </span>
        </div>
        
        {appState === 'test' && (
          <div className="w-full bg-gray-200 dark:bg-gray-700 rounded-full h-2.5 mb-6">
            <div 
              className="bg-indigo-600 h-2.5 rounded-full transition-all duration-500" 
              style={{ width: `${(Object.keys(userAnswers).length / score.total) * 100}%` }}
            ></div>
          </div>
        )}

        {appState === 'results' && (
           <div className="grid grid-cols-2 gap-3 mb-4">
             <div className="p-3 bg-green-50 dark:bg-green-900/20 rounded-lg text-center border border-green-100 dark:border-green-800">
                <div className="text-2xl font-bold text-green-600 dark:text-green-400">{score.correct}</div>
                <div className="text-xs text-green-800 dark:text-green-300 uppercase font-semibold tracking-wider">Correct</div>
             </div>
             <div className="p-3 bg-red-50 dark:bg-red-900/20 rounded-lg text-center border border-red-100 dark:border-red-800">
                <div className="text-2xl font-bold text-red-600 dark:text-red-400">{score.wrong}</div>
                <div className="text-xs text-red-800 dark:text-red-300 uppercase font-semibold tracking-wider">Wrong</div>
             </div>
           </div>
        )}

        <div className="pt-2 space-y-3">
          {appState === 'test' ? (
            <button
              onClick={finishTest}
              className="w-full py-3 bg-gray-900 dark:bg-indigo-600 hover:bg-black dark:hover:bg-indigo-700 text-white rounded-xl font-semibold transition-all shadow-md flex items-center justify-center gap-2"
            >
              Finish Test <Check className="w-4 h-4" />
            </button>
          ) : (
            <button
              onClick={resetApp}
              className="w-full py-3 bg-indigo-600 hover:bg-indigo-700 text-white rounded-xl font-semibold transition-all shadow-md flex items-center justify-center gap-2"
            >
              New Test <RefreshCw className="w-4 h-4" />
            </button>
          )}
        </div>
      </div>
    </div>
  );

  // ------------------------------------------------------------------
  // MAIN RENDER
  // ------------------------------------------------------------------

  return (
    <div className={`min-h-screen transition-colors duration-300 bg-gray-50 dark:bg-gray-900 font-sans text-gray-900 dark:text-gray-100 ${darkMode ? 'dark' : ''}`}>
      
      {/* Header */}
      <header className="bg-white/80 dark:bg-gray-800/80 backdrop-blur-md border-b border-gray-200 dark:border-gray-700 sticky top-0 z-20">
        <div className="max-w-6xl mx-auto px-4 py-4 flex items-center justify-between">
          <div className="flex items-center gap-3">
            <div className="bg-indigo-600 p-2 rounded-lg">
              <BookOpen className="text-white w-5 h-5" />
            </div>
            <span className="font-bold text-xl tracking-tight text-gray-800 dark:text-white hidden sm:block">
              MacroStats<span className="text-indigo-600 dark:text-indigo-400">Prep</span>
            </span>
          </div>
          <div className="flex items-center gap-4">
            <ThemeToggle />
          </div>
        </div>
      </header>

      {/* Setup Screen */}
      {appState === 'setup' && (
        <div className="max-w-md mx-auto mt-12 px-4">
          <div className="bg-white dark:bg-gray-800 rounded-3xl shadow-xl border border-gray-100 dark:border-gray-700 overflow-hidden">
            <div className="bg-gradient-to-br from-indigo-600 to-purple-700 p-10 text-center relative overflow-hidden">
              <div className="absolute top-0 left-0 w-full h-full opacity-10 bg-[url('https://www.transparenttextures.com/patterns/cubes.png')]"></div>
              <Coffee className="w-16 h-16 text-white/90 mx-auto mb-4" />
              <h1 className="text-3xl font-bold text-white mb-2">Study Time!</h1>
              <p className="text-indigo-100 text-sm font-medium">Grab a coffee, get comfy, and let's ace this.</p>
            </div>
            
            <div className="p-8 space-y-8">
              <div className="bg-indigo-50 dark:bg-indigo-900/30 p-4 rounded-2xl border border-indigo-100 dark:border-indigo-800 text-sm text-indigo-800 dark:text-indigo-200">
                <p className="flex items-center gap-3">
                  <AlertCircle className="w-5 h-5 shrink-0" />
                  <span>
                    Bank contains <strong>{rawQuestions.length}</strong> questions from all your uploaded PDFs.
                  </span>
                </p>
              </div>

              <div>
                <label className="flex justify-between text-sm font-bold text-gray-700 dark:text-gray-300 mb-4">
                  <span>Question Count</span>
                  <span className="text-indigo-600 dark:text-indigo-400 bg-indigo-50 dark:bg-indigo-900/50 px-3 py-1 rounded-full">
                    {numQuestions}
                  </span>
                </label>
                <input 
                  type="range" 
                  min="5" 
                  max={rawQuestions.length} 
                  step="1"
                  value={numQuestions}
                  onChange={(e) => setNumQuestions(parseInt(e.target.value))}
                  className="w-full h-2 bg-gray-200 dark:bg-gray-700 rounded-lg appearance-none cursor-pointer accent-indigo-600"
                />
                <div className="flex justify-between text-xs text-gray-400 mt-2 font-medium">
                  <span>5</span>
                  <span>{rawQuestions.length}</span>
                </div>
              </div>

              <button 
                onClick={startTest}
                className="w-full py-4 bg-gray-900 dark:bg-indigo-600 hover:bg-black dark:hover:bg-indigo-700 text-white text-lg font-bold rounded-2xl shadow-lg hover:shadow-xl transition-all transform hover:-translate-y-0.5 flex items-center justify-center gap-2"
              >
                Start Practice <ArrowRight className="w-5 h-5" />
              </button>
            </div>
          </div>
        </div>
      )}

      {/* Test & Results Screen */}
      {appState !== 'setup' && (
        <div className="max-w-6xl mx-auto px-4 py-8">
          <div className="grid grid-cols-1 lg:grid-cols-3 gap-8">
            
            {/* Left Column: Questions */}
            <div className="lg:col-span-2 space-y-6">
              {selectedQuestions.map((q, idx) => (
                <div 
                  key={q.id} 
                  className={`bg-white dark:bg-gray-800 rounded-2xl shadow-sm border p-6 sm:p-8 transition-all ${
                    appState === 'results' 
                      ? (userAnswers[q.id] === q.answer ? 'border-emerald-200 dark:border-emerald-800 ring-1 ring-emerald-100 dark:ring-emerald-900' : 'border-rose-200 dark:border-rose-800 ring-1 ring-rose-100 dark:ring-rose-900') 
                      : 'border-gray-200 dark:border-gray-700 hover:border-indigo-200 dark:hover:border-indigo-800'
                  }`}
                >
                  <div className="flex gap-5">
                    <div className="shrink-0">
                      <span className={`flex items-center justify-center w-10 h-10 rounded-xl text-sm font-bold transition-colors ${
                        appState === 'results'
                          ? (userAnswers[q.id] === q.answer 
                              ? 'bg-emerald-100 text-emerald-700 dark:bg-emerald-900 dark:text-emerald-300' 
                              : 'bg-rose-100 text-rose-700 dark:bg-rose-900 dark:text-rose-300')
                          : (userAnswers[q.id] !== undefined 
                              ? 'bg-indigo-600 text-white shadow-indigo-200 shadow-lg' 
                              : 'bg-gray-100 dark:bg-gray-700 text-gray-500 dark:text-gray-400')
                      }`}>
                        {idx + 1}
                      </span>
                    </div>
                    <div className="flex-1">
                      <h3 className="text-lg sm:text-xl font-medium text-gray-900 dark:text-gray-100 mb-6 leading-relaxed">
                        {q.question}
                      </h3>
                      
                      <div className="space-y-3">
                        {q.options.map((opt, optIdx) => (
                          <button
                            key={optIdx}
                            disabled={appState === 'results'}
                            onClick={() => handleAnswer(q.id, optIdx)}
                            className={`w-full text-left px-5 py-4 rounded-xl border text-[15px] transition-all duration-200 group ${getOptionClass(q, optIdx)}`}
                          >
                            <div className="flex items-start gap-3">
                              <div className={`mt-0.5 w-5 h-5 rounded-full border flex items-center justify-center shrink-0 transition-colors ${
                                userAnswers[q.id] === optIdx 
                                  ? (appState === 'results' 
                                      ? (q.answer === optIdx ? 'border-emerald-500 bg-emerald-500' : 'border-rose-500 bg-rose-500')
                                      : 'border-indigo-500 bg-indigo-500')
                                  : (appState === 'results' && q.answer === optIdx ? 'border-emerald-500 bg-emerald-500' : 'border-gray-300 dark:border-gray-600 group-hover:border-indigo-300')
                              }`}>
                                {(userAnswers[q.id] === optIdx || (appState === 'results' && q.answer === optIdx)) && (
                                  <div className="w-2 h-2 bg-white rounded-full" />
                                )}
                              </div>
                              <span className="leading-snug">{opt}</span>
                            </div>
                          </button>
                        ))}
                      </div>

                      {/* Feedback Area */}
                      {appState === 'results' && (
                        <div className={`mt-6 p-4 rounded-xl flex items-start gap-3 ${
                          userAnswers[q.id] === q.answer 
                            ? 'bg-emerald-50 dark:bg-emerald-900/20 text-emerald-800 dark:text-emerald-200' 
                            : 'bg-rose-50 dark:bg-rose-900/20 text-rose-800 dark:text-rose-200'
                        }`}>
                          {userAnswers[q.id] === q.answer ? (
                            <>
                              <Check className="w-5 h-5 mt-0.5 shrink-0" />
                              <div>
                                <p className="font-bold">Correct!</p>
                                <p className="text-sm opacity-90 mt-1">You nailed this one.</p>
                              </div>
                            </>
                          ) : (
                            <>
                              <X className="w-5 h-5 mt-0.5 shrink-0" />
                              <div>
                                <p className="font-bold">Not quite.</p>
                                <p className="text-sm opacity-90 mt-1">
                                  The correct answer is: <span className="font-bold underline decoration-rose-400/50">{q.options[q.answer]}</span>
                                </p>
                              </div>
                            </>
                          )}
                        </div>
                      )}
                    </div>
                  </div>
                </div>
              ))}

              {/* Bottom Action Buttons (Mobile/Desktop) */}
              <div className="py-8 flex flex-col items-center justify-center gap-4">
                {appState === 'test' ? (
                  <button
                    onClick={finishTest}
                    className="w-full sm:w-auto px-12 py-4 bg-gray-900 dark:bg-indigo-600 hover:bg-black dark:hover:bg-indigo-700 text-white text-lg font-bold rounded-2xl shadow-xl hover:shadow-2xl transition-all transform hover:-translate-y-1 flex items-center justify-center gap-2"
                  >
                    Submit & Finish Test <Check className="w-5 h-5" />
                  </button>
                ) : (
                  <div className="text-center space-y-4 w-full">
                    <p className="text-gray-500 dark:text-gray-400">Ready for another round?</p>
                    <button
                      onClick={resetApp}
                      className="w-full sm:w-auto px-12 py-4 bg-indigo-600 hover:bg-indigo-700 text-white text-lg font-bold rounded-2xl shadow-xl hover:shadow-2xl transition-all transform hover:-translate-y-1 flex items-center justify-center gap-2"
                    >
                      Start New Test <RefreshCw className="w-5 h-5" />
                    </button>
                  </div>
                )}
              </div>
            </div>

            {/* Right Column: Sidebar */}
            <div className="hidden lg:block lg:col-span-1">
              <SidebarContent />
            </div>

          </div>
        </div>
      )}
    </div>
  );
}
