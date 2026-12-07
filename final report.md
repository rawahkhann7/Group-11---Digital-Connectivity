# Final Project Report
## Digital Connectivity and Technology Access in Pakistan

**Course:** Introduction to Computer Applications  
**Group:** 11  
**Group members:** Rawah Khan, Zaid Shibli, Ali Abdul Khaliq, and Zainab Nawaz Sial

## Executive summary

This project examines how access to digital technology varies across Pakistan's provinces and demographic groups. Using selected tables from the Pakistan Bureau of Statistics (PBS) Household Integrated Economic Survey (HIES) 2024–25 Social Report, we compiled five datasets covering household technology access, individual mobile phone ownership, individual mobile phone use, combined computer-related device use, and barriers reported by households without internet access.

The analysis found differences across provinces and between urban and rural areas. It also identified gender gaps in mobile phone ownership and computer-related device use. The results highlight that digital access is not one single measure: having internet access at home, owning a mobile phone and using a computer-related device are different indicators and should be interpreted separately.

## 1. Research question and purpose

**Research question:** How does access to digital technology, including smartphones, computers, and the internet, vary across different provinces and demographic groups in Pakistan?

We chose this question because digital connectivity affects access to information, education, communication and economic opportunities. By comparing official survey figures, we aimed to identify where access is relatively higher or lower and what barriers households report.

## 2. Data and sources

The primary source was the PBS HIES 2024–25 Social Report. We manually compiled figures from:

- Table 1, page 95: household access to telecommunications and digital devices.
- Table 3, page 97: barriers reported by households without internet.
- Table 4, page 98: individual mobile phone ownership by sex and area.
- Table 5, page 99: individual mobile phone use by sex and area.
- Table 6, page 100: combined desktop, laptop or tablet use by sex and area.

The survey period reported by PBS was September 2024 to June 2025. The report describes 32,814 households across 2,343 primary sampling units.

The five datasets contain published aggregate percentages, not individual-level records. Household indicators use households as their unit. The individual ownership and usage indicators relate to people aged 10 and above. Internet barriers are percentages among households without internet access.

## 3. Methodology

We used Python in Jupyter Notebook. pandas was used to read the CSV files, inspect columns and data types, check missing values and duplicates, review summary statistics, create derived comparison tables and export outputs. Matplotlib was used to prepare charts.

The five datasets were checked for expected dimensions, missing values, duplicate rows and percentage values outside the 0–100 range. The compiled figures were manually checked against the corresponding PBS tables.

The analysis used descriptive and diagnostic comparisons. We did not combine household-level and individual-level percentages, and we distinguished mobile phone ownership from mobile phone use.

## 4. Main findings

### 4.1 Household internet access

National household internet access was 70%. Among provincial totals, Khyber Pakhtunkhwa had the highest reported household internet access at 77%, while Sindh had the lowest at 67%.

At the national level, household internet access was 82% in urban areas and 61% in rural areas. This is a difference of 21 percentage points.

The urban–rural gap was especially wide in Sindh: 83% of urban households had internet access compared with 47% of rural households, a 36-percentage-point difference.

### 4.2 Mobile phone ownership and gender

National individual mobile phone ownership was 69% among males and 31% among females, a gap of 38 percentage points.

The largest provincial gender gap in the total figures was in Balochistan, where mobile phone ownership was 65% for males and 17% for females, a 48-percentage-point difference. Khyber Pakhtunkhwa had the smallest provincial total gap in the compiled comparison, at 31 percentage points.

These figures describe mobile phone ownership, not smartphone ownership alone.

### 4.3 Mobile phone use

The mobile phone use dataset showed high reported use among both males and females, but differences remained between the groups and across provinces. Use and ownership are separate indicators: a person may use a phone without being its owner, so the two measures should not be treated as interchangeable.

### 4.4 Computer-related device use

The combined desktop, laptop or tablet use indicator was 9% for males and 5% for females nationally, with an overall rate of 7%. The urban overall figure was 10%, compared with 4% in rural areas.

This is a combined measure of desktop, laptop or tablet use. It does not provide separate use rates for each device in the dataset.

### 4.5 Barriers reported by households without internet

The barriers data show that the reasons reported by households differ by province and area.

In Balochistan, among households without internet, 48% reported equipment cost and 45% reported internet service cost as barriers.

In rural Sindh, 29% of households without internet reported that service was unavailable, 19% reported no electricity and 22% reported service cost as a barrier.

These percentages refer to households without internet access, not to all households. They describe reported barriers and do not prove that any one barrier alone caused the access gap.

## 5. Diagnostic interpretation

The comparisons suggest that digital access gaps vary by location and indicator. Sindh's particularly wide urban–rural household internet gap appears alongside substantial reported infrastructure-related barriers among rural households without internet. Balochistan's low female mobile ownership figure appears alongside a large gender gap in ownership. Cost is also a commonly reported barrier among households without internet in Balochistan.

These patterns help identify where further investigation and targeted support may be useful. However, the data are aggregate survey percentages, so they do not allow us to establish individual-level explanations or causal relationships.

## 6. Predictive analytics

We did not build a predictive model. The selected tables contain aggregate percentages from one survey period rather than a time series or individual-level dataset with suitable predictor and outcome variables. A model built from these limited data would risk giving a misleading impression of predictive accuracy.

The project guide allows groups to explain when a model is unsuitable and focus on the other three forms of analytics. We therefore documented this limitation rather than presenting an unsupported forecast.

## 7. Recommendations

Based on the findings, we propose the following actions for consideration:

1. **Improve device affordability:** Public authorities and technology providers could explore affordable smartphones and computers in areas where equipment cost is a frequently reported barrier, particularly Balochistan.
2. **Improve internet affordability:** Telecommunications providers and relevant regulators could consider more affordable packages for households facing service-cost barriers.
3. **Expand network availability:** Telecommunications companies and public authorities could prioritise underserved rural areas, including rural Sindh, where lack of service was frequently reported.
4. **Address electricity barriers:** Relevant government bodies and electricity providers could consider reliable electricity access in areas where households report lack of power as a barrier.
5. **Support women's access:** Public bodies and community organisations could support affordable and practical access to mobile devices for women, particularly in areas with large ownership gaps.

These are proposed actions linked to the observed patterns. The project has not evaluated the impact or cost-effectiveness of these interventions.

## 8. Illustrative future target

The project sets an illustrative national goal of increasing household internet access from the reported baseline of 70% to 75% by 2030. This is a proposed target for discussion, not a forecast, model output or official commitment. Progress would require action by relevant public authorities and telecommunications companies, including improvements in coverage and affordability.

## 9. Limitations

- The analysis uses one survey period and cannot establish long-term trends.
- The datasets contain aggregate percentages, not household-level or individual-level records.
- Household indicators and individual indicators have different denominators.
- Mobile phone ownership is not the same as smartphone ownership.
- The computer-use indicator combines desktop, laptop and tablet use.
- The barriers percentages apply to households without internet.
- The selected provincial comparisons cover Punjab, Sindh, Khyber Pakhtunkhwa and Balochistan; AJK and Gilgit-Baltistan are not included.
- The project examines selected indicators and does not cover every aspect of digital inclusion.

## 10. Conclusion

The analysis shows that digital connectivity in Pakistan varies by province, location and gender. National averages are useful, but they can hide substantial differences, such as the urban–rural internet access gap in Sindh and the gender gap in mobile phone ownership in Balochistan. The reported barriers also differ across areas, which suggests that a single solution may not address every access problem.

Using official PBS tables and basic Python analysis helped us organise these comparisons and present evidence-based suggestions. The results should be understood within the limits of the published aggregate data and the selected survey indicators.

## 11. Generative AI disclosure

Generative AI was used moderately to explain Python code, help troubleshoot errors, suggest data validation checks and visualisations, and improve the clarity of written explanations. Code was run in Jupyter Notebook, and the compiled values were checked against the relevant PBS tables. The group's final analytical choices and interpretations were reviewed by the members.

## 12. Main outputs

The project outputs include the Jupyter Notebook, five cleaned dataset CSV files, a key findings CSV, a recommendations CSV, an illustrative future target CSV and four chart PNG files. The group poster and short presentation are the remaining communication deliverables.
