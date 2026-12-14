# Haardick-shaw-spss-project
# Crime Data Analysis Using IBM SPSS Modeler

## 1. Project Overview

This project focuses on analysing an India Crime Dataset using IBM SPSS Modeler. The main purpose is to organize, process, transform, and summarize crime-related information using different data-processing techniques.

IBM SPSS Modeler provides a visual workflow environment that allows users to perform data preparation and analysis through connected nodes without requiring extensive programming knowledge.

The project uses different operations such as data selection, resolution days preparation, year and month extraction, aggregation, sorting, and table generation.

## 2. Problem Statement

Crime-related datasets often contain large amounts of information that can be difficult to understand and analyse manually. Raw data may include different records, dates, categories, and other variables that require proper organization before meaningful analysis can be performed.

This project addresses the challenge of processing and organizing India crime data using IBM SPSS Modeler. It aims to transform raw crime information into structured data, prepare resolution-days information, identify crime records by year and month, and generate summarized outputs.

By applying data selection, field operations, aggregation, and sorting techniques, the project creates an organized workflow that makes crime-related information easier to examine and interpret.

## 3. Objectives

- To import the India Crime Dataset into IBM SPSS Modeler.
- To select the required records and fields.
- To prepare Resolution Days information.
- To extract Crime Year from the date field.
- To extract Crime Month from the date field.
- To aggregate crime-related information.
- To sort the summarized results.
- To generate tables for viewing and verification.

## 4. Tools and Technologies

- **IBM SPSS Modeler:** Data processing and analytics.
- **Microsoft Excel:** Dataset storage and input.
- **GitHub:** Project documentation and version management.

## 5. Dataset Description

**Dataset Name:** India Crime Dataset

**File Format:** Excel (.xlsx / .xls)

The dataset is used as the input source for the project. It contains crime-related records that are processed using IBM SPSS Modeler.

The actual fields and their meanings should be documented according to the dataset used.

## 6. Workflow and Methodology

The project follows these steps:

### Step 1: Excel Source
Import the India Crime Dataset into IBM SPSS Modeler using the Excel Source node.

### Step 2: Select
Use the Select node to retain the required records and fields for further processing.

### Step 3: Resolution Days
Prepare the resolution-days information using the field operation shown in the workflow.

### Step 4: Crime Year
Extract or derive the year from the relevant crime date field.

### Step 5: Crime Month
Extract or derive the month from the relevant crime date field.

### Step 6: Aggregate
Summarize the crime information by selecting suitable grouping fields and summary functions.

### Step 7: Sort
Arrange the aggregated results in the required ascending or descending order.

### Step 8: Second Aggregate Branch
Create another summary using the Resolution Days branch.

### Step 9: Second Sort Branch
Sort the second aggregated output.

### Step 10: Table Output
Generate and inspect tables to verify the processed information.

## 7. Expected Outcomes

- Organized crime-related dataset.
- Prepared resolution-days information.
- Year-wise crime summaries.
- Month-wise crime summaries.
- Aggregated crime information.
- Sorted analytical outputs.
- Improved understanding of data preparation using IBM SPSS Modeler.

## 8. Repository Structure

```text
Crime-Data-Analysis/
│
├── README.md
│
├── data/
│   └── crime_dataset_india.xlsx
│
├── screenshots/
│   └── modeler-stream.png
│
└── model/
    └── crime_analysis.str
```

## 9. How to Run the Project

1. Install IBM SPSS Modeler.
2. Download or clone this repository.
3. Open IBM SPSS Modeler.
4. Load the saved Modeler stream file.
5. Connect the Excel Source node to the dataset.
6. Check the configurations of all processing nodes.
7. Run the complete workflow.
8. Open the Table nodes to examine the results.

## 10. Conclusion

This project demonstrates how IBM SPSS Modeler can be used to process and organize an India Crime Dataset. By applying data selection, field operations, aggregation, and sorting, raw crime information can be converted into structured outputs.

The project provides practical knowledge of data preparation and analytical workflow development. It also demonstrates how visual data-mining tools can help users manage and summarize large datasets more efficiently.

## 11. Author

**Name:** Hardicl shaw 
**Subject:** BBA
**Project:** Crime Data Analysis Using IBM SPSS Modeler
