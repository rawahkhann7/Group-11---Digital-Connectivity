# Data Quality Log
## Digital Connectivity and Technology Access in Pakistan

**Course:** Introduction to Computer Applications  
**Group:** 11  
**Group members:** Rawah Khan, Zaid Shibli, Ali Abdul Khaliq, and Zainab Nawaz Sial

## 1. Purpose

This log records the checks carried out after compiling the selected figures from the PBS HIES 2024–25 Social Report. The aim was to make sure the datasets were structured correctly and that values were suitable for comparison and analysis.

## 2. Datasets checked

| Dataset | Expected shape (rows, columns) | Missing values | Duplicate rows |
|---|---:|---:|---:|
| Household technology access (`df`) | 15 × 8 | 0 | 0 |
| Mobile phone ownership (`df2`) | 15 × 5 | 0 | 0 |
| Mobile phone usage (`df3`) | 15 × 5 | 0 | 0 |
| Computer-related device usage (`df4`) | 15 × 5 | 0 | 0 |
| Internet access barriers (`df5`) | 15 × 12 | 0 | 0 |

The dimensions and checks above were confirmed in the Jupyter notebook.

## 3. Quality checks performed

| Check | Method / tool | Recorded result |
|---|---|---|
| File loading | `pandas.read_csv()` | CSV files loaded into pandas DataFrames |
| Dataset dimensions | `.shape` | Expected row and column counts confirmed |
| Column review | `.columns` and `.info()` | Column names and data types inspected |
| Missing values | `.isna().sum()` | Zero missing values in each compiled dataset |
| Duplicate rows | `.duplicated().sum()` | Zero duplicate rows in each compiled dataset |
| Numeric summaries | `.describe()` | Summary statistics reviewed |
| Percentage range | Numeric range checks | Percentage values were within 0–100 |
| Source verification | Manual comparison with PBS tables | Compiled values checked against the relevant published tables |

## 4. Cleaning and preparation decisions

The work focused on checking and preparing manually compiled aggregate data. The original published percentages were not changed simply to improve a result. Values were retained as reported in the source, including zero values where the PBS table reported zero. A zero was treated as a valid reported value, not as a missing value.

The datasets were kept separate because they measure different things. Household access figures were not mixed with individual ownership or usage figures. The barriers dataset was interpreted using its correct denominator: households without internet access.

Additional analytical columns and tables were created for comparisons, including mobile ownership gender gaps, computer-use gender gaps, and urban–rural household internet access gaps. These were derived from the source percentages and did not replace the original indicators.

## 5. Issues and limitations noted

- The datasets contain published aggregate percentages rather than individual-level observations.
- The household and individual datasets have different units and denominators.
- Mobile phone ownership is not the same as smartphone ownership.
- The computer-use indicator combines desktop, laptop and tablet use.
- The barriers percentages apply to households without internet, not to all households.
- The selected provincial comparisons do not include AJK or Gilgit-Baltistan.
- The data represent one survey period and do not provide a time series for trend analysis.

## 6. Quality conclusion

The compiled datasets passed the structural and validation checks recorded above: expected dimensions, no missing values, no duplicate rows and valid percentage ranges. The values were also checked against the relevant PBS tables. These checks support the use of the datasets for the descriptive and comparative analysis in this project. They do not remove the limitations of working with aggregate published data.
