# K-12 Enrollment Dashboard  

### **Table of Contents:**
- [Executive Summary](#executive-summary)
- [Dataset Schema](#dataset-schema)
- [Work Highlights](#work-highlights)
- [Technologies Used](#technologies-used)
- [Dashboard Preview](#dashboard-preview)

## Executive Summary
The Philippine Enrollment Dashboard project was developed to support the Department of Education’s initiative to better understand nationwide enrollment trends. Traditionally, analyzing annual enrollment data required manual extraction and processing, slowing down data-driven decision-making.

This project automates the entire workflow — from data ingestion to visualization — using a Pandas-based ETL pipeline and a Plotly Dash web application. Stakeholders can now seamlessly upload large CSV files (27M+ records) and instantly explore key statistics across 60,000+ schools.

The interactive dashboard enables users to:

- Filter data by region, school attributes, gender, grade level, and education track
- View real-time visualizations for deeper insights into enrollment patterns
- liminate manual processing delays, reducing analysis time from days to minutes

This end-to-end solution empowers education leaders to make timely, evidence-based decisions for strategic planning and policy development.

## Dataset Schema
Enrollment database structure as seen below consists of 67 columns with a total row count of 60,172 records.

⚠️ **Privacy Notice**: Due to data privacy policies, the enrollment dataset used is confidential and not available for public distribution.

![alt text](Enrollment_ERD.png)

## Work Highlights 

### Data Cleaning *(Python)*  
- Removed unnecessary rows to maintain dataset relevance  
- Replaced null values with **"Not Applicable"** instead of dropping rows  
- Identified and removed **duplicate records** for data integrity  
- Handled invalid entries (e.g., **"n/a," empty strings**)  
- Dropped columns with excessive missing data that had minimal impact on dashboarding  
- Standardized data formatting:  
  - Converted text to **uppercase** for consistency  
  - Resolved inconsistent abbreviations  
  - Removed unnecessary punctuation  
- Reshaped the dataset from **wide to long format** for better analysis  
- Exported data with special character handling to prevent encoding issues

*See data cleaning details [here](data_cleaning_tableau-dashboarding.ipynb).*

### Data Verification *(Excel)*
- Utilized pivot tables and slicers in Excel to cross-check data computations used in Plotly Dash and Tableau.

### Dashboard Development *(Plotly-Dash and Tableau)*
- Built an **interactive dashboard** to allow DepEd personnel to:  
  - Quickly explore and analyze enrollment trends
  - Apply **filters** for education program and policy planning

#### Plotly-Dash Dashboard Preview  

![alt text](Plotly-Dash_Dashboard.png)

*See Plotly-Dash dashboard [here](Enrollment_Plotly-Dash_Script.py) or [here](https://colab.research.google.com/drive/1eInwSKU5U3cEhUWB2QCnxyKeMdwsA62G?usp=sharing).*

#### Tableau Dashboard Preview
![alt text](Tableau_Dashboard.png)

*See Tableau dashboard [here](https://public.tableau.com/views/try_17425717667680/Dashboard1?:language=en-US&:sid=&:redirect=auth&:display_count=n&:origin=viz_share_link).*