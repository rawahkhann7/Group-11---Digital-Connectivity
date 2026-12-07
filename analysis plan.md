# Analysis Plan
## Digital Connectivity and Technology Access in Pakistan

**Course:** Introduction to Computer Applications  
**Group:** 11  
**Group members:** Rawah Khan, Zaid Shibli, Ali Abdul Khaliq, and Zainab Nawaz Sial

## 1. Research question

How does access to digital technology, including smartphones, computers, and the internet, vary across different provinces and demographic groups in Pakistan?

## 2. Overall approach

We organised the analysis around five datasets compiled from selected PBS HIES 2024–25 tables. We first checked the structure and quality of each dataset. We then used descriptive statistics and comparisons to identify differences between provinces, urban and rural areas, and males and females. We also examined the reasons reported by households without internet access.

The analysis uses percentages because the source tables present the selected indicators in that form. We kept household-level and individual-level indicators separate and interpreted each figure according to its source denominator.

## 3. Descriptive analytics

The descriptive stage focused on straightforward findings: which provinces had higher or lower access, how household internet access differed between urban and rural areas, and how mobile ownership and device use differed by gender.

Key descriptive results included:

- Household internet access was 70% nationally.
- Among provincial totals, Khyber Pakhtunkhwa had the highest household internet access at 77%, while Sindh had the lowest at 67%.
- National household internet access was 82% in urban areas and 61% in rural areas, a gap of 21 percentage points.
- Sindh had the widest urban–rural household internet access gap: 83% in urban areas compared with 47% in rural areas, or 36 percentage points.
- National individual mobile phone ownership was 69% for males and 31% for females.
- National combined desktop, laptop or tablet use was 9% for males and 5% for females, with an overall rate of 7%.

## 4. Diagnostic analytics

The diagnostic stage compared groups to identify where the gaps were particularly large. It did not treat a difference as proof of its cause.

We compared:
- household internet access across provinces;
- urban and rural household internet access;
- male and female mobile phone ownership;
- male and female mobile phone use;
- male and female combined computer-related device use; and
- reported barriers among households without internet.

Examples of patterns identified:

- The national mobile ownership gap was 38 percentage points (69% male ownership compared with 31% female ownership).
- The mobile ownership gap was largest in Balochistan among provincial totals: 65% for males and 17% for females, a 48-percentage-point difference.
- In rural Sindh, household internet access was 47%. Among households without internet in rural Sindh, 29% reported that service was unavailable, 19% reported no electricity and 22% reported service cost as a barrier.
- In Balochistan, among households without internet, 48% reported equipment cost and 45% reported service cost as barriers.

These comparisons point to areas where access gaps and reported barriers overlap. They do not establish that one factor caused another.

## 5. Visualisation plan

Four main charts were prepared using Matplotlib:

1. Household internet access by province.
2. Male and female mobile phone ownership by province.
3. Urban and rural household internet access by province.
4. Selected reported barriers to internet access by province.

The charts use clear group labels and percentage values. National aggregate rows were excluded from provincial comparison charts where including them would make the comparison less clear.

## 6. Predictive analytics decision

We did not fit a predictive model. The selected data are published aggregate percentages from one survey period, rather than a longitudinal dataset or a set of individual-level records with suitable predictor and outcome fields. A model built from these limited aggregates would not provide a reliable basis for estimating future individual or household behaviour.

The project therefore explains why prediction was not suitable and focuses on the other three forms of analytics. This is consistent with the project guide, which allows a group to explain why a model is unsuitable and concentrate on descriptive, diagnostic and prescriptive analysis.

## 7. Prescriptive analytics

Recommendations were linked to the patterns in the data. The group considered actions such as improving affordability of devices and internet packages, expanding network coverage, addressing electricity barriers and supporting women's access to mobile devices.

Each recommendation identifies:
- **What:** the proposed action;
- **Who:** the type of organisation or actor that could take it;
- **Where:** the group or area to prioritise; and
- **How we will know:** a measurable indicator to monitor.

These are proposed actions, not claims that the data have tested the effectiveness of a particular policy.

## 8. Illustrative future target

The project includes an illustrative target of increasing household internet access from the reported national baseline of 70% to 75% by 2030. This is a proposed goal for discussion, not a forecast or an official commitment. It would require action by relevant public authorities and telecommunications companies, including work on network coverage and affordability.

## 9. Software

Python was used in Jupyter Notebook. pandas was used for data loading, inspection, validation, data preparation, comparisons and CSV exports. Matplotlib was used for charts.

## 10. Interpretation safeguards

Throughout the analysis, we distinguish household measures from individual measures, ownership from usage, and device access from device use. We also describe reported barriers as reasons identified by respondents, rather than as proven causes of lower access. The results are limited to the selected published tables and survey period.
