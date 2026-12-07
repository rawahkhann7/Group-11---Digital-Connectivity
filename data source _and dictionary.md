# Data Source and Data Dictionary
## Digital Connectivity and Technology Access in Pakistan

**Course:** Introduction to Computer Applications  
**Group:** 11  
**Group members:** Rawah Khan, Zaid Shibli, Ali Abdul Khaliq, and Zainab Nawaz Sial

## 1. Main data source

Our primary source is the **Pakistan Bureau of Statistics (PBS), Household Integrated Economic Survey (HIES) 2024–25 Social Report**. The survey period reported by PBS runs from September 2024 to June 2025. The report describes a survey of 32,814 households across 2,343 primary sampling units.

We manually compiled selected percentages from the report's published tables into five separate CSV datasets. These are aggregate published results, not raw household-level survey records.

## 2. PBS tables used

| Our dataset | PBS table | Report page | What it measures |
|---|---:|---:|---|
| Household technology access | Table 1 | 95 | Household access to telecommunications and digital devices |
| Internet access barriers | Table 3 | 97 | Reasons/barriers reported by households without internet |
| Mobile phone ownership by gender | Table 4 | 98 | Individual mobile phone ownership by sex and area |
| Mobile phone usage by gender | Table 5 | 99 | Individual mobile phone use by sex and area |
| Computer-related device usage by gender | Table 6 | 100 | Individual use of desktop, laptop or tablet, combined |

The report's individual-level mobile and computer-use tables relate to people aged 10 and above. The household access table uses households as its unit. The barriers table describes households without internet access. These denominators are not interchangeable.

## 3. Dataset descriptions and dictionary

### Dataset 1 — `Pakistan_Digital_Access_Cleaned.csv`

**Source:** PBS HIES 2024–25, Table 1, page 95.  
**Unit:** Percentage of households.

| Variable | Meaning |
|---|---|
| `Province` | Pakistan total, a province, or the national urban/rural category shown in the source |
| `Area` | Total, Urban or Rural |
| `Internet` | Percentage of households with internet access |
| `Simple_Mobile_Phone` | Percentage of households reporting a simple mobile phone |
| `Smartphone` | Percentage of households reporting a smartphone |
| `Desktop` | Percentage of households reporting a desktop computer |
| `Laptop` | Percentage of households reporting a laptop |
| `Tablet` | Percentage of households reporting a tablet |

### Dataset 2 — `Pakistan_Gender_Digital_Access_Cleaned.csv`

**Source:** PBS HIES 2024–25, Table 4, page 98.  
**Unit:** Percentage of individuals aged 10 and above.  
**Indicator:** Mobile phone ownership; this is not a smartphone-only measure.

| Variable | Meaning |
|---|---|
| `Province` | Pakistan total or the province represented in the source |
| `Area` | Total, Urban or Rural |
| `Male_Ownership` | Percentage of males who own a mobile phone |
| `Female_Ownership` | Percentage of females who own a mobile phone |
| `Overall_Ownership` | Overall percentage of individuals who own a mobile phone |

### Dataset 3 — `Pakistan_Mobile_Usage_Cleaned.csv`

**Source:** PBS HIES 2024–25, Table 5, page 99.  
**Unit:** Percentage of individuals aged 10 and above.  
**Indicator:** Mobile phone use, not ownership.

| Variable | Meaning |
|---|---|
| `Province` | Pakistan total or the province represented in the source |
| `Area` | Total, Urban or Rural |
| `Male_Usage` | Percentage of males who used a mobile phone in the reference period |
| `Female_Usage` | Percentage of females who used a mobile phone in the reference period |
| `Overall_Usage` | Overall percentage of individuals who used a mobile phone |

### Dataset 4 — `Pakistan_Computer_Usage_Cleaned.csv`

**Source:** PBS HIES 2024–25, Table 6, page 100.  
**Unit:** Percentage of individuals aged 10 and above.  
**Indicator:** Combined use of a desktop, laptop or tablet. The table does not provide separate usage rates for each device in this dataset.

| Variable | Meaning |
|---|---|
| `Province` | Pakistan total or the province represented in the source |
| `Area` | Total, Urban or Rural |
| `Male_Usage` | Percentage of males using a desktop, laptop or tablet |
| `Female_Usage` | Percentage of females using a desktop, laptop or tablet |
| `Overall_Usage` | Overall percentage of individuals using one of these devices |

### Dataset 5 — `Pakistan_Internet_Barriers_Cleaned.csv`

**Source:** PBS HIES 2024–25, Table 3, page 97.  
**Unit:** Percentage of households without internet access.  
**Important:** These figures are not percentages of all households.

| Variable | Meaning |
|---|---|
| `Province` | Pakistan total or the province represented in the source |
| `Area` | Total, Urban or Rural |
| `No_Need` | Households without internet reporting that they do not need it |
| `Access_Elsewhere` | Households reporting that they access the internet elsewhere |
| `Equipment_Cost` | Households reporting the cost of equipment as a barrier |
| `Service_Cost` | Households reporting the cost of internet service as a barrier |
| `Privacy_Security` | Households reporting privacy or security concerns |
| `No_Service_Available` | Households reporting that internet service is unavailable |
| `Service_Quality` | Households reporting service quality as a barrier |
| `Cultural_Reasons` | Households reporting cultural reasons as a barrier |
| `No_Electricity` | Households reporting lack of electricity as a barrier |
| `Others` | Other reported reasons |

## 4. Software and tools

- **Python:** programming language used for the analysis.
- **Jupyter Notebook:** environment used to write and run the code.
- **pandas:** used to read CSV files, inspect data, check missing values and duplicates, create derived columns, merge and compare tables, and export results.
- **Matplotlib:** used to create charts.
- **CSV:** used to store the compiled and cleaned datasets and selected output tables.

## 5. Source and interpretation notes

The figures were transcribed from the PBS report's published tables and checked against those tables. The analysis uses selected indicators only. Provincial comparisons cover Punjab, Sindh, Khyber Pakhtunkhwa and Balochistan; AJK and Gilgit-Baltistan are not included in these selected comparisons. Household-level access percentages should not be directly compared as if they were individual ownership or usage percentages.
