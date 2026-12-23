# HealthIQ | Healthcare Insurance Analytics

An interactive Power BI solution for exploring healthcare
insurance pricing, demographic characteristics and population
comparisons.

![Power BI](https://img.shields.io/badge/Power_BI-F2C811?style=for-the-badge)
![DAX](https://img.shields.io/badge/DAX-0078D4?style=for-the-badge)
![Power Query](https://img.shields.io/badge/Power_Query-008272?style=for-the-badge)
![Python](https://img.shields.io/badge/Python-3776AB?style=for-the-badge)
![Excel](https://img.shields.io/badge/Excel-217346?style=for-the-badge)

## Table of Contents

- [Project Overview](#project-overview)
- [Business Problem](#business-problem)
- [Project Objectives](#project-objectives)
- [Dataset Overview](#dataset-overview)
- [Tools and Technologies](#tools-and-technologies)
- [Data Preparation](#data-preparation)
- [Data Modeling](#data-modeling)
- [DAX Measures](#dax-measures)
- [Dashboard Walkthrough](#dashboard-walkthrough)
- [Key Findings](#key-findings)
- [Business Recommendations](#business-recommendations)
- [Data Privacy](#data-privacy)
- [Limitations](#limitations)
- [Author](#author)


## Project Overview
HealthIQ is an interactive healthcare insurance analytics solution developed using Microsoft Power BI, Power Query, DAX and Python.

The project explores insurance pricing patterns across demographic characteristics, BMI, smoking status, family composition and geographic regions using a reproducible synthetic dataset containing 240 individual records.

The report incorporates six interactive dashboard pages, dynamic financial thresholds, independent population comparisons and statistical measures to demonstrate analytical decision support.

| Metric | Value |
|---|---:|
| Dashboard pages | 6 |
| Synthetic records | 240 |
| DAX measures | 39 |
| Combined insurance prices | $4,671,750 |
| Average insurance price | $19,465.63 |
| Median insurance price | $19,315 |
| Interactive population selectors | 12 |
| Geographic regions | 4 |

Data transparency: This public portfolio edition uses independently generated synthetic data. All findings describe the simulated dataset.

<img width="1442" height="807" alt="Executive Overview" src="https://github.com/user-attachments/assets/c99b8deb-9ae2-47f9-b29b-73b7b21fd679" />


## Business Problem
Healthcare insurance analysts need to understand how insurance prices vary across different population segments and how demographic characteristics influence observed pricing distributions.

Without a centralized analytical reporting solution, it can be difficult to:
- Identify differences in insurance pricing across population groups.
- Understand the concentration of higher-priced records.
- Compare demographic characteristics across selected groups.
- Evaluate the sensitivity of financial thresholds.
- Communicate statistical findings to non-technical stakeholders.
HealthIQ addresses these reporting challenges through an interactive Power BI solution using simulated healthcare insurance data.

## Project Objectives
The primary objectives of this project are to:
- Analyze the distribution of healthcare insurance prices.
- Investigate pricing relationships associated with age, BMI and smoking status.
- Compare insurance prices across demographic segments.
- Examine financial concentration using adjustable price thresholds.
- Explore regional variation in insurance prices.
- Develop an interactive population comparison tool.
- Demonstrate responsible handling of healthcare-related information.

## Business questions
1. What is the average and median insurance price?
2. How do recorded insurance prices vary across age groups?
3. How do smoking groups differ in price, age and BMI?
4. What proportion of records exceed a selected financial threshold?
5. How does family composition relate to insurance pricing?
6. How do selected population segments compare?
7. How reliable are comparisons involving small sample sizes?
   
## Dataset Overview
The public portfolio dataset contains 240 synthetic healthcare insurance observations generated using Python.

The dataset was designed to reproduce the analytical structure of a healthcare insurance sample workbook while protecting the original records.

| Column | Data type | Description |
|---|---|---|
| Sample ID | Text | Unique synthetic record identifier |
| Age | Integer | Age in years |
| Gender | Text | Simulated demographic category |
| BMI | Decimal | Body mass index |
| Children | Integer | Number of children |
| Smoking | Text | Smoking status |
| Region | Text | Simulated geographic region |
| Price | Integer | Insurance price in USD |
| Age group | Text | Categorized age range |
| BMI group | Text | Categorized BMI range |
| Price band | Text | Insurance price classification |
| Bin USD | Integer | Histogram interval lower boundary |

<img width="1920" height="985" alt="dataset-preview" src="https://github.com/user-attachments/assets/88f56e06-11ca-40d5-b531-7c06f8223008" />

### Sample Dataset
[Healthcare-Insurance-Sample-Data.xlsx](https://github.com/user-attachments/files/36738885/Healthcare-Insurance-Sample-Data.xlsx)

## Tools and Technologies
| Technology | Purpose |
|---|---|
| Microsoft Power BI | Interactive dashboard development |
| Power Query | Data ingestion and transformation |
| DAX | Dynamic calculations and statistical measures |
| Microsoft Excel | Original exploratory data analysis |
| Python | Synthetic data generation and automated validation |
| Pandas | Data analysis and reporting |
| Git | Version control |
| GitHub | Project documentation and portfolio presentation |

## Data Preparation
The data preparation process involved:
- Examining the original Excel workbook structure.
- Removing unnecessary worksheet headings and blank columns during initial analysis.
- Standardizing analytical field names.
- Assigning appropriate data types.
- Generating synthetic insurance observations.
- Creating age groups, BMI categories and insurance price bands.
- Creating unique synthetic record identifiers.
- Validating the generated dataset against the Power BI semantic model.
<img width="1920" height="985" alt="dataset-preview" src="https://github.com/user-attachments/assets/ae6a8f07-6cf8-4008-9df9-9e021c958124" />

## Data Modeling
The semantic model consists of 14 tables designed to support interactive population comparisons and financial threshold analysis.
| Table group | Quantity | Purpose |
|---|---:|---|
| Insurance | 1 | Main analytical dataset |
| Threshold | 1 | Dynamic financial threshold selection |
| Population A selectors | 6 | Independent filtering for Group A |
| Population B selectors | 6 | Independent filtering for Group B |

The model uses disconnected parameter tables to allow users to independently select population characteristics without unintentionally filtering the opposing comparison group.
These tables are intentionally disconnected. The filtering is implemented through DAX. The DAX measures apply the selected conditions to the main Insurance table.

<img width="1916" height="993" alt="data-model" src="https://github.com/user-attachments/assets/6a50c8ba-6ca2-470c-beaa-4901f2464c10" />

## DAX Measures
There are 39 measures in this project. Here are five of some of the interesting calculations:
### Average insurance price
Mean price =
AVERAGE(Insurance[Price])

This calculates the average insurance price within the current filter context.
### Median insurance price
Median price =
MEDIAN(Insurance[Price])

This provides a measure of central tendency that is less sensitive to extreme values.
### Dynamic financial threshold
Cutoff =
SELECTEDVALUE(
    Threshold[Cutoff USD],
    25000
)

This allows users to select a financial threshold, with a default value of $25,000.
### Records meeting the threshold
At or above =
VAR ThresholdValue = [Cutoff]
RETURN
    CALCULATE(
        [Records],
        KEEPFILTERS(
            Insurance[Price] >= ThresholdValue
        )
    ) + 0

This calculates the number of records meeting or exceeding the selected threshold.
### Sample size validation
Sample check =
SWITCH(
    TRUE(),
    MIN([A Records], [B Records]) = 0, "Empty group",
    MIN([A Records], [B Records]) < 5, "Below five",
    "Both 5+"
)

This provides a warning when either comparison group contains fewer than five records.

## Dashboard Walkthrough
### Dashboard 1 — Executive Overview
The Executive Overview provides a consolidated summary of the healthcare insurance sample, combining financial metrics, population characteristics and insurance price distributions.

### Key features
- Dynamic KPI cards
- Insurance price histogram
- Smoking status distribution
- Age-based pricing analysis
- Interactive demographic filters
Key finding: The combined value of the 240 simulated insurance prices is $4,671,750, with a median price of $19,315.

<img width="1442" height="807" alt="Executive Overview" src="https://github.com/user-attachments/assets/f6aa3057-fd2a-499e-af96-ab876ed4ae74" />

### Dashboard 2 — Demographic Intelligence
This dashboard explores the distribution of insurance prices across age groups, gender and family composition.

### Key features
- Age-group pricing comparisons
- Gender-based clustered charts
- Family-size analysis
- Dynamic demographic filters
- Sample-size indicators
Key finding: The average simulated insurance price increases from approximately $15,157 for individuals under 30 to $22,711 for individuals aged 50 and above, reflecting the assumptions used in the synthetic data generator.

<img width="1442" height="806" alt="Demographics" src="https://github.com/user-attachments/assets/76b601b5-ae2d-429f-9465-7e3962a0df24" />

### Dashboard 3 — Health Characteristics
This dashboard explores the relationships between simulated health characteristics and insurance prices, including smoking status and body mass index.

### Key features
- BMI and insurance price scatter plot
- Smoking status comparison
- BMI category analysis
- Population distribution metrics
- Interactive filtering
Key finding: The synthetic dataset contains 53 smokers and 187 non-smokers, providing an example of how health-related characteristics can be explored through segmented analysis.

<img width="1440" height="806" alt="Health Characteristics" src="https://github.com/user-attachments/assets/7dbbb571-0e8b-472d-ba1a-6db9a960c7e0" />

### Dashboard 4 — Financial Analytics
The financial dashboard examines price concentration and distribution using descriptive statistics and an interactive financial threshold.

### Key features
- Adjustable price threshold
- Insurance price distribution
- Quartile calculations
- Standard deviation
- Financial concentration analysis
- Price-band comparisons
| Metric | Value |
|---|---:|
| Selected threshold | $25,000 |
| Qualifying records | 34 |
| Qualifying insurance prices | $948,750 |
| Percentage of records | 14.17% |
| Percentage of combined price | 20.31% |

<img width="1440" height="806" alt="Price Distribution" src="https://github.com/user-attachments/assets/b48c9d79-be8b-40b7-b244-229fd9f33b3d" />

### Dashboard 5 — Geographic Intelligence
This dashboard examines the distribution of synthetic insurance records and prices across four simulated US regions.

Key features
- Regional price comparisons
- Regional population distribution
- Price-band segmentation
- Regional demographic summaries
- Sample-size indicators
| Region | Records | Average price |
|---|---:|---:|
| Midwest | 62 | $19,294 |
| Northeast | 49 | $19,086 |
| South | 71 | $19,881 |
| West | 58 | $19,462 |

<img width="1443" height="809" alt="Regional Analysis" src="https://github.com/user-attachments/assets/3ef71d63-3bcb-4604-b16d-f8c246f06850" />

### Dashboard 6 — Population Comparison
The Population Comparison dashboard enables users to independently define and compare two population groups using disconnected slicers and dynamic DAX measures.

Users can independently filter each group using:
- Smoking status
- Age group
- BMI group
- Gender
- Number of children
- Region

### Example Comparison
| Metric | Group A — Smokers | Group B — Non-smokers |
|---|---:|---:|
| Records | 53 | 187 |
| Average insurance price | $23,899.81 | $18,208.88 |
| Median insurance price | $23,870 | $17,700 |

### Comparison Metric
| Comparison metric | Result |
|---|---:|
| Absolute price difference | $5,690.93 |
| Relative price difference | 31.25% |

The synthetic generator deliberately incorporates a smoking-related price increment, making this a demonstration of analytical functionality rather than evidence of real-world insurance pricing.

<img width="1442" height="806" alt="Population Comparison" src="https://github.com/user-attachments/assets/be1ea5ee-d2a8-4c29-a7d3-150c1c0c8bf1" />

## Key Findings
| Finding | Analytical interpretation |
|---|---|
| 14.17% of records account for 20.31% of combined prices | Higher-priced records represent a disproportionate share of the total |
| Mean insurance prices differ by $5,690.93 between smoking groups | Demonstrates the effect of the synthetic pricing assumptions and group composition |
| Average prices increase across age groups | Reflects the age component of the generated pricing formula |
| Changing the threshold from $25,000 to $20,000 increases qualifying records from 34 to 104 | Demonstrates threshold sensitivity |
| Regional averages vary despite random assignment | Illustrates sampling variation and the importance of cautious interpretation |

## Business Recommendations
Based on the analytical demonstration, the following reporting practices are recommended:
1. Monitor financial concentration.
   Track both the percentage of qualifying records and their contribution to the combined insurance price.
2. Review threshold sensitivity.
   Evaluate how changes in financial thresholds affect the number of records selected for review.
3. Compare population composition.
   Examine age, BMI and other characteristics before interpreting differences between groups.
4. Implement sample-size warnings.
   Highlight population segments containing insufficient observations for meaningful comparisons.
5. Expand the analytical dataset.
   Incorporate appropriate historical information, coverage details, claims and benefit structures for future analysis.
These recommendations concern analytical reporting and further investigation. They should not be presented as individual underwriting or medical recommendations.

## Data Privacy
> [!IMPORTANT]
> This project uses 240 independently generated synthetic
> healthcare insurance records. No original individual
> healthcare records, names or source identifiers are included
> in the public repository.
>
> All results are intended for educational and portfolio
> demonstration purposes.

## Limitations
- The dataset is synthetic and does not represent an actual insured population.
- Insurance prices have no specified payment period.
- The dataset contains no historical pricing information.
- Claims, medical expenditure and treatment records are unavailable.
- Geographic regions are randomly generated.
- Observed relationships reflect the assumptions of the synthetic generator.
- Population comparisons cannot establish causation.

## Author

**Your Full Name**

Data Analyst | Power BI Developer | Business Intelligence

I enjoy transforming complex datasets into actionable business insights through data visualization, statistical analysis and interactive reporting.

### Connect with me!!

[LinkedIn](https://www.linkedin.com/in/andre-king-mfa-19b397104)

[GitHub](https://github.com/AKPPD2783)

[Email](mailto:dwayne10000@gmail.com)

---

If you found this project interesting, feel free to explore my other data analytics projects!
