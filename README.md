# Microbiome Data Visualization Dashboard | Power BI

## 1. Project Overview

The **Microbiome Data Visualization Dashboard** is a data analytics project developed using Microsoft Power BI to explore microbiome data across different host groups.

The project focuses on analysing bacterial relative abundance, microbial diversity, and the number of observed Amplicon Sequence Variants (ASVs).

An interactive dashboard was developed using Power BI to present key metrics, compare host groups, and explore bacterial genus-level abundance through visualizations and slicers.

**Note:** This project uses a simulated microbiome dataset created for learning and dashboard development purposes. It does not represent actual experimental or clinical findings.

## 2. Project Objectives

- Analyse bacterial relative abundance across different bacterial genera.
- Compare microbial diversity across host groups.
- Explore the distribution of observed ASVs.
- Create meaningful Key Performance Indicators (KPIs).
- Develop interactive visualizations using Power BI.
- Practise data cleaning, transformation, DAX calculations, and data visualization.

## 3. Dataset Description

The project uses a simulated microbiome dataset containing 300 records and 6 columns.

| Column | Description |
|---|---|
| Sample_ID | Unique identifier for each sample |
| Host | Host category (Human, Mouse, Soil) |
| Bacterial_Genus | Name of the bacterial genus |
| Relative_Abundance | Relative abundance of each bacterial genus |
| Diversity_Index | Shannon diversity index for each sample |
| Number_of_ASVs | Number of observed ASVs in each sample |

**Dataset Summary:**
- Total records: 300
- Unique samples: 30
- Host groups: 3
- Bacterial genera: 10
- Samples per host: 10

## 4. Tools and Technologies

- **Microsoft Power BI Desktop** – Dashboard development and data visualization.
- **Power Query** – Data cleaning and transformation.
- **DAX (Data Analysis Expressions)** – Measures and calculations.
- **Microsoft Excel** – Dataset preparation and storage.

## 5. Data Cleaning and Transformation

Data preprocessing was performed using Power Query.

The following checks were carried out:

- Verified column data types.
- Checked missing and empty values.
- Checked duplicate records.
- Validated relative abundance values.
- Verified relative abundance totals for each sample.
- Checked diversity index values.
- Checked the range of observed ASV counts.

The dataset was validated before loading it into Power BI.

## 6. DAX Measures

The following DAX measures were created for the dashboard.

### Total Samples

```dax
Total Samples =
DISTINCTCOUNT(Microbiome_Data[Sample_ID])
```

Counts the number of unique microbiome samples.

### Unique Genera

```dax
Unique Genera =
DISTINCTCOUNT(Microbiome_Data[Bacterial_Genus])
```

Calculates the number of distinct bacterial genera.

### Average Diversity

```dax
Average Diversity =
AVERAGEX(
    VALUES(Microbiome_Data[Sample_ID]),
    CALCULATE(MAX(Microbiome_Data[Diversity_Index]))
)
```

Calculates the average Shannon diversity index across unique samples.

### Average ASVs

```dax
Average ASVs =
AVERAGEX(
    VALUES(Microbiome_Data[Sample_ID]),
    CALCULATE(MAX(Microbiome_Data[Number_of_ASVs]))
)
```

Calculates the average number of observed ASVs across unique samples.

## 7. Dashboard Features

The interactive dashboard includes:

### KPI Cards
- Total Samples
- Unique Genera
- Average Diversity
- Average ASVs

### Visualizations

1. **Average Relative Abundance by Bacterial Genus:** Compares average relative abundance across bacterial genera.
2. **Sample Distribution by Host:** Displays the distribution of samples across Human, Mouse, and Soil groups.
3. **Average Diversity by Host:** Compares average microbial diversity across host groups.
4. **Average ASVs by Host:** Compares the average number of observed ASVs across host groups.

### Interactive Slicers

- Host
- Bacterial Genus

These slicers allow users to filter the dashboard and explore different subsets of the dataset.

## 8. Key Observations

Based on the simulated dataset:

- The dataset contains 30 unique samples across three host groups.
- Each host group contains 10 samples.
- A total of 10 bacterial genera are represented.
- The overall average diversity index is approximately 2.08.
- The overall average ASV count is 56.50.

These observations describe the simulated dataset and should not be interpreted as biological conclusions.

## 9. Project Structure
```
Microbiome-Data-Visualization-Power-BI/
│
├── Dashboard_Image.png
│
├── Microbiome_Data_Visualization_Dashboard.pbix
│
├── Microbiome_Sample_Dataset.xlsx
│
└── README.md
```

## 10. Learning Outcomes

Through this project, I gained practical experience in:

- Data cleaning and validation using Power Query.
- Creating DAX measures.
- Using aggregation functions and distinct counts.
- Designing interactive Power BI dashboards.
- Creating KPI cards, bar charts, column charts, and donut charts.
- Using slicers for interactive data exploration.
- Presenting structured data through visual analytics.

## 11. Future Improvements

- Explore more microbiome datasets additional microbial diversity metrics.
- Include more detailed comparisons across microbial communities.
- Develop additional analytical visualizations.

## 12. Conclusion

This project demonstrates the application of Power BI for microbiome data exploration and visualization. It provided practical experience in data preprocessing, DAX calculations, dashboard development, and interactive data analysis.

---

**Project:** Microbiome Data Visualization Dashboard  
**Domain:** Bioinformatics | Data Analytics  
**Tools:** Power BI, Power Query, DAX, Excel  
**Project Type:** Practice/ Portfolio Project  
**Dataset:** Simulated Microbiome Dataset
