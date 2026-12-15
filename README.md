# Sleep, Health, & Lifestyle Analytics: A Power BI Study of How Sleep Duration, Stress, Physical Activity, BMI, and Occupation Relate to Sleep Disorders and Cardiovascular Health.

<details>
 
<summary> <h2>Project Overview</h2> </summary>

Sleep is central to physical and mental health. Poor sleep quality and sleep disorders such as insomnia and sleep apnea are common, and they are often linked to stress, inactivity, body weight, and demanding work. Sleep is closely tied to cardiovascular health, since irregular or insufficient sleep may affect blood pressure and heart rate. This project analyzes the `Sleep, Health and Lifestyle Dataset`, which has 374 individuals aged between 27 and 59 across different occupations. It examines how lifestyle, demographic, and clinical factors relate to sleep outcomes and cardiovascular indicators.


<h3>Objectives</h3>

<h4>Primary Objective</h4>
- To analyze how occupation, physical activity level, and daily steps are associated with sleep duration and sleep quality.

 <h4>Secondary Objective</h4>
 - To evaluate how sleep duration and sleep quality are associated with the prevalence of sleep disorders.

<h4>Tertiary Objective</h4>
- To examine the relationship between sleep disorders and cardiovascular/metabolic indicators such as heart rate, blood pressure, and BMI category.

<h3>Approach</h3>

The data is cleaned and modeled in Power BI using Power Query and DAX. This includes removing inconsistencies in the BMI category column and generating fact and dimension tables. The findings will be represented in an interactive dashboard.

</details>

<details>

<summary><h2>Data Source</h2></summary>

The data was downloaded from Kaggle. It is available in both CSV and XLSX formats. [Click Here](https://l1nk.dev/yt5pt4j) to download the data in XLSX format. I will be using the same format in Power BI.

The columns available in this dataset are:-

- `Person ID` - Unique identifier
- `Gender` -  Has `Male` and `Female`
- `Age` - The age of persons in years. `27 and 54.`
- `Occupation` - `Accountant`, `Doctor`, `Engineer`, `Lawyer`, `Manager`, `Nurse`, `Sales Representative`, `Salesperson`, `Scientist`, `Software Engineer`, `Teacher`
- `Sleep Duration` - Number of hours a person sleeps per day
- `Quality of Sleep` - subjective rating on a scale of 1-10
- `Physical Activity Level` - Number of minutes a person engages in physical activity per day.
- `Stress Level`- On a scale of 1-10
- `BMI Category` - Has the values `Normal`, `Normal Weight`, `Overweight`, `Obese`
- `Blood Pressure` - has the systolic and diastolic numbers
- `Heart Rate` - Number of times a resting heart beats, in beats per minute. Normal range: 60-100 
- `Daily Steps` - The number of steps a person takes per day.
- `Sleep Disorder`- The presence or absence of a sleep disorder. (`None`, `Insomnia`, & `Sleep Apnea`)

</details>

<details>

<summary><h2>Tools</h2></summary>

This project's data cleaning, modeling, analysis, and visualization were done in **Microsoft Power BI Desktop `Version: 2.156.951.0 64-bit (July 2026)`** ![Power BI](https://img.shields.io/badge/Power_BI-F2C811?logo=powerbi&logoColor=black).

</details>

<details>

<summary><h2>Data Cleaning and Modeling</h2></summary>

The data cleaning was done in the `Power Query Editor in Microsoft Power BI`. There were no changes in the raw data. All the steps were recorded and properly labeled in the ***Applied Steps*** panel, making the process **reproducible**. A summary of the data cleaning process is in Table 1. 

|Table 1: Issues Identified and Action Taken|
|----------------------------------|

|**Column**|**Issue**|**Action**|**# of Rows Affected**|
|----------|---------|----------|----------------------|
|Occupation|*Sales Representative* and *Salesperson* are similar roles under different labels|Replace *Sales Representative* with *Salesperson*|2|
|BMI Category|Inconsistency in *Normal Weight* and *Normal*|Standardize to Normal Weight|195|
|Blood Pressure|Stored as text. *No aggregation or numerical analysis can be done*|Split the numbers based on `/` into `Systolic` and `Diastolic` whole numbers|374|

<h3>Data Modeling</h3> 

This step involves creating a *star schema*. I created one fact table and three dimension tables, commonly referred to as the **Lookup Tables**. The four tables and their contents are shown in the table below, Table2. 

|Table 2: Dimension Modeling|
|---------------------------|

|**Fact Table**|**Personal Information**|**BMI Table**|**Sleep Disorder**|
|--------------|------------------------|-------------|------------------|
|Person ID|P_ID|BMI_ID|Sleep_ID|
|P_ID|Age|BMI Category|Sleep Disorder|
|BMI_ID|Age Bin|
|Sleep_ID|Gender|
|Daily Steps|Occupation|
|Diastolic|
|Systolic|
|Physical Activity Level|
|Stress Level|
|Quality of Sleep|
|Sleep Duration|
|Heart Rate|

The schema ended up as shown below. The Lookup Tables at the top and the fact table at the bottom. 

<img width="1355" height="839" alt="image" src="https://github.com/user-attachments/assets/ab1003e3-daaf-4a9e-9050-3fa14ac00c37" />

</details>

<details>

<summary><h2>EDA</h2></summary>

Before building the dashboard, I explored the cleaned dataset to understand its structure, quality, and the main relationships between variables.

<h3>Dataset Overview</h3>

- 374 **records** and 13 columns (15 after splitting blood pressure into systolic and diastolic).
- 185 `female` and 189 `male` participants
- `Age` 27 to 59.
- 10 `occupations` after merging Sales Representative into Salesperson
- 3 `BMI categories` (Normal Weight, Overweight, Obese)
- 3 `sleep disorder` (None, Insomnia, Sleep Apnea).

<h3>Data Quality Checks</h3>
Label inconsistencies and the blood pressure format were resolved during cleaning (see **Data Cleaning and Modeling**). Additional checks before analysis:

|Table 3: Summary|
|---------------------------|

| Check | Finding |
|---|---|
| Duplicates | 242 of 374 rows (65%) repeat another record's values apart from Person ID; retained and noted under Limitations |
| Range checks | All measures fall within plausible ranges; no records removed |

|Table 4: Numerical Summary|
|---------------------------|

| Measure | Min | Max | Mean | Median |
|:--------|----:|----:|-----:|-------:|
| Age (years) | 27 | 59 | 42.2 | 43 |
| Sleep duration (hrs) | 5.8 | 8.5 | 7.13 | 7.2 |
| Quality of sleep (/10) | 4 | 9 | 7.31 | 7 |
| Stress level (/10) | 3 | 8 | 5.39 | 5 |
| Physical activity (min/day) | 30 | 90 | 59.17 | 60 |
| Daily steps | 3,000 | 10,000 | 6,817 | 7,000 |
| Heart rate (bpm) | 65 | 86 | 70.2 | 70 |
| Systolic BP (mmHg) | 115 | 142 | 128.6 | 130 |
| Diastolic BP (mmHg) | 75 | 95 | 84.7 | 85 |

<h3>Relationships Explored</h3>

- ***Correlation with sleep quality:*** stress -0.90, heart rate -0.66, age +0.47, physical activity +0.19, daily steps +0.02, systolic BP -0.12, diastolic BP -0.11.

<h3>Key Observations</h3>

- Stress is by far the strongest correlate of sleep quality and duration (-0.90 and -0.81).
- Physical activity and daily steps show a weak relationship with sleep.
- 41% of participants have a sleep disorder, and the rate varies sharply by BMI category and occupation.
- Several groups are very small (Manager n=1, Scientist n=4, Software Engineer n=4), so their results should be treated cautiously.
- The ranges are narrow (stress 3 to 8, systolic 115 to 142), and many rows repeat, which suggests the data may be synthetic or heavily templated.

</details>

<details>

<summary><h2>Data Analysis</h2></summary>

The analysis was carried out in Power BI using DAX measures and an interactive report of three pages: **Overview**, **Lifestyle Drivers**, and **Cardio Health**. 
Slicers for occupation, BMI category, and gender filter every KPI and chart, so each result can be examined for any subgroup.

<h3>Analytical Approach</h3>

1. **Define the outcomes:** sleep duration, sleep quality, sleep disorder (Insomnia or Sleep Apnea), and blood pressure.
2. **Convert measures into shares:** thresholds turn numeric scores into proportions, such as the percentage of people sleeping under 7 hours.
3. **Compare groups:** disorder rates are compared across BMI category, age group, and occupation.
4. **Check relationships:** correlations and a scatter plot show how stress and other factors relate to sleep quality.
5. **Count people consistently:** all counts come from the fact table, because the personal information dimension holds unique profiles and not one row per person.

<h3>Thresholds and Definitions</h3>

|Table 5: Thresholds Used in the Analysis|
|:--------|

| Concept | Definition | Source |
|:--------|:-----------|:-------|
| Sleep disorder | Sleep Apnea or Insomnia | Dataset |
| Short sleep | Sleep duration below 7 hours | Commonly recommended minimum for adults |
| Good sleep quality | Score of 7 or more (out of 10) | Analyst-defined (median score) |
| High stress | Score of 7 or more (out of 10) | Analyst-defined |
| Blood pressure categories | Normal, Elevated, Stage 1, Stage 2, Severe Hypertension | American Heart Association |

Analyst-defined thresholds are not clinical standards. They were chosen from the scale and the data distribution before looking at outcomes.

<h3>Key Measures</h3>

|Table 6: Main DAX Measures|
|:--------|

| Measure | Purpose |
|:--------|:--------|
| `Total People` | Distinct count of people from the fact table |
| `Percentage pple with Sleep Disorder` | People with Insomnia or Sleep Apnea ÷ total people |
| `Total People (All BMI)` | Denominator that ignores the BMI filter, for BMI shares |
| `% Sleeping Below 7 Hrs` | Share of people sleeping under 7 hours |
| `% Good Sleep Quality (7+)` | Share with a quality score of 7 or more |
| `% High Stress (7+)` | Share with a stress score of 7 or more |
| `Correlation Quality vs Stress` | Pearson correlation between sleep quality and stress |
| `Blood Pressure Category` (column) | Classifies each reading from systolic and diastolic values |
| `Occupation Group` (column) | Combines occupations with fewer than 5 people into "Others" |

Because a boolean filter inside `CALCULATE` replaces a slicer on the same column, the BMI shares divide by `Total People (All BMI)`, so numerators and denominators stay consistent.

<h3>Page 1: Overview</h3>

- **KPI cards:** average sleep duration, sleep quality, and stress, each with a share above or below its threshold, plus the share with no sleep disorder, split into Apnea and Insomnia.
- **Disorder type by BMI category:** a 100% stacked column chart showing how disorder types are distributed within each BMI group.
- **Stress vs sleep quality:** a scatter plot coloured by disorder type, with the correlation coefficient in the title.
- **Disorder rate by age group and by occupation:** bar charts of the disorder rate in each group. Occupations with fewer than 5 people are combined into "Others".
- **Key insights panel:** a short summary of the main patterns.

<h3>Page 2: Lifestyle Drivers</h3>

- **KPI cards:** average daily steps, average physical activity (minutes per day), average stress level, and average sleep quality.
- **Daily Steps: Obese Group Lowest:** average daily steps by sleep disorder type and BMI category.
- **Activity and Sleep Quality: A Weak Link Exists:** a bubble chart of sleep quality against physical activity, with each bubble a group of people coloured by BMI category.
- **Most Active ≠ Leanest:** BMI mix by occupation, with average physical activity as a line and the overall average (59.17 minutes per day) as a reference line.
- **Occupation Profile: Stress, Sleep Quality, Disorder Type:** counts by disorder type for each occupation, with average stress and average sleep quality as lines.
- **Key insights panel:** a short summary of the main patterns.

</details>

<details>

<summary><h2>Results</h2></summary>
 
<h3>Page 1: Overview Page</h3>

<img width="1500" height="850" alt="Overview" src="https://github.com/user-attachments/assets/bb6a2102-da6f-432a-b7f1-7fed04782b52" />


The Overview page summarises **sleep health** across all **374 participants**. The findings below describe associations in this dataset and do not establish cause.

<h4>Headline Findings</h4>

|Table 7: Summary of Key Results|
|----------------------------------|

| Area | Result |
|:-----|:-------|
| Sleep duration | Average 7.13 hours; 41.44% sleep under 7 hours |
| Sleep quality | Average 7.31 out of 10; 68.72% rate 7 or more |
| Stress | Average 5.39 out of 10; 32.09% report 7 or more |
| Sleep disorders | 41.44% have a disorder (20.86% Sleep Apnea, 20.59% Insomnia) |
| BMI | Disorder rate rises from 7.41% (normal weight) to 87.16% (overweight) and 100% (obese) |
| Stress and quality | Strong negative correlation (r = -0.90) |
| Age | Disorder rate is 14% under 40 and 62% at 40 and over |
| Occupation | Ranges from 94.12% (Salesperson) to 9.52% (Engineer) |

<h4>1. Sleep Duration and Quality</h4>

- Participants sleep **7.13 hours** on average. **58.56%** sleep 7 hours or more and **41.44%** sleep less.
- Average sleep quality is **7.31 out of 10**. **68.72%** report good quality (7 or more) and **31.28%** report poor quality (below 7).
- *Supporting analysis:* Among people sleeping under 7 hours, about 70% have a sleep disorder, compared with 21% of those sleeping 7 hours or more.

<h4>2. Prevalence of Sleep Disorders</h4>

- **58.56%** of participants have no sleep disorder.
- **41.44%** have one, split almost evenly between **Sleep Apnea (20.86%)** and **Insomnia (20.59%)**.

<h4>3. BMI and Sleep Disorders</h4>

<img width="570" height="285" alt="BMI category and sleep disorders" src="https://github.com/user-attachments/assets/69635461-3d2b-4119-b69e-e5a5f5395007" />

The strongest pattern in the dataset is between BMI category and sleep disorders.

|Table 8: Sleep Disorder Type by BMI Category|
|----------------------------------|

| BMI Category | People | No Disorder | Sleep Apnea | Insomnia |
|:-------------|-------:|------------:|------------:|---------:|
| Normal Weight | 216 | 92.59% | | |
| Overweight | 148 | 12.84% | 43.92% | 43.24% |
| Obese | 10 | 0.00% | 60.00% | 40.00% |

- **92.59%** of normal-weight people have no disorder, which means only **7.41%** do.
- **87.16%** of overweight people and **100%** of obese people have a disorder.
- Sleep Apnea is the most common disorder among obese participants (60%).
- Only 10 participants are obese, so the obese figures should be read cautiously.

<h4>4. Stress and Sleep Quality</h4>

<img width="570" height="286" alt="Stress and Sleep Quality" src="https://github.com/user-attachments/assets/a3bd15fd-d565-420b-8298-1e23825f6c32" />

- Average stress is **5.39 out of 10**, and **32.09%** of participants report high stress (7 or more).
- Stress and sleep quality have a **strong negative correlation (r = -0.90)**: the higher the stress, the lower the sleep quality.
- *Supporting analysis:* average sleep quality falls from about 9.0 at stress level 3 to about 5.9 at stress level 8.
- Points on the scatter plot are coloured by disorder type, so the distribution of Insomnia, Sleep Apnea, and no disorder can be seen across the stress and quality range.

<h4>5. Age</h4>

<img width="570" height="330" alt="Sleep Disorder Rate by Age Group" src="https://github.com/user-attachments/assets/720e5167-a84c-49cb-966f-9d6ea7fc91eb" />

|Table 9: Sleep Disorder Rate by Age Group|
|----------------------------------|

| Age Group | People | % with Sleep Disorder |
|:----------|-------:|----------------------:|
| 20-29 | 19 | 36.84% |
| 30-39 | 142 | 10.56% |
| 40-49 | 117 | 64.10% |
| 50-60 | 96 | 60.42% |

- The disorder rate is **low at 30 to 39 (10.56%)** and **high from 40 onwards (about 60% to 64%)**.
- The 20 to 29 group has only 19 people, so its rate is less reliable.
- *Supporting analysis:* among normal-weight people, the rate is about 7% at any age, so the higher rate after 40 largely reflects body weight. The share of overweight or obese people rises from about 9% at 30 to 39 to about 68% at 40 to 49.

<h4>6. Occupation</h4>

<img width="570" height="325" alt="Sleep Disorder Rate by Occupation" src="https://github.com/user-attachments/assets/7fdc754f-3228-418c-8ccf-ac71c6f719df" />

|Table 10: Sleep Disorder Rate by Occupation|
|----------------------------------|

| Occupation | People | % with Sleep Disorder |
|:-----------|-------:|----------------------:|
| Salesperson | 34 | 94.12% |
| Nurse | 73 | 87.67% |
| Teacher | 40 | 77.50% |
| Others* | 9 | 33.33% |
| Accountant | 37 | 18.92% |
| Lawyer | 47 | 10.64% |
| Doctor | 71 | 9.86% |
| Engineer | 63 | 9.52% |

\*Others - combines Manager, Scientist, and Software Engineer, each with fewer than 5 people.

- Three occupations stand out: **Salesperson (94.12%), Nurse (87.67%), and Teacher (77.50%)**.
- Engineers, doctors, and lawyers have the lowest rates, all around 10%.
- The disorder type differs by occupation: most nurses with a disorder have Sleep Apnea, while most salespeople and teachers with a disorder have Insomnia.

<h3>Interpretation</h3>

- **Body weight** is the clearest marker of sleep disorders, especially Sleep Apnea.
- **Stress** is the clearest marker of lower sleep quality.
- The occupations with the highest disorder rates are also those with the highest share of overweight participants, which is consistent with the BMI finding.

<h3>Notes on Interpretation</h3>

- These are **associations**, not causes. Occupation, age, and BMI overlap in this sample.
- Some groups are small (Others, obese, ages 20 to 29), so their percentages are less reliable.
- The dataset contains many repeated records and narrow value ranges, so results describe this sample and may not generalise (see **Limitations**).

<h3>Page 2: Lifestyle Drivers</h3>

<img width="1500" height="850" alt="image" src="https://github.com/user-attachments/assets/8882e5e2-331d-4499-8a6f-e9d7a9a4d2d6" />

The Lifestyle Drivers page examines whether physical activity, daily steps, and stress relate to sleep outcomes, and how these differ by BMI and occupation. The findings describe associations in this dataset and do not establish cause.

<h4>Headline Findings</h4>

|Table 11: Summary of Key Results|
|----------------------------------|

| Area | Result |
|:-----|:-------|
| Average lifestyle levels | 6,817 steps per day; 59.17 minutes of activity per day |
| Daily steps | Similar for normal-weight (6,875) and overweight (6,966) people; far lower for obese people (3,350, only 10 people) |
| Steps and sleep | Almost no relationship (correlation 0.02 with quality, -0.04 with duration) |
| Activity and sleep quality | Weak positive link (correlation 0.19) |
| Activity and BMI | Nurses are the most active (78.59 min/day) yet 90% are overweight and none are obese |
| Stress by occupation | Salespeople have the highest stress (7.06) and lowest sleep quality (5.88); engineers have the lowest stress (3.89) and highest quality (8.41) |

<h4>1. Average Lifestyle Levels</h4>

- Participants average **6,817 steps per day** and **59.17 minutes** of physical activity per day.
- Average stress is **5.39 out of 10** and average sleep quality is **7.31 out of 10**.

<h4>2. Daily Steps by Sleep Disorder and BMI</h4>

|Table 12: Average Daily Steps by BMI Category and Sleep Disorder|
|----------------------------------------------------------------|

| BMI Category | Sleep Disorder | People | Avg Daily Steps |
|:-------------|:---------------|-------:|----------------:|
| Normal Weight | None | 200 | 6,904 |
| Normal Weight | Insomnia | 9 | 6,344 |
| Normal Weight | Sleep Apnea | 7 | 6,729 |
| Overweight | None | 19 | 6,311 |
| Overweight | Insomnia | 64 | 5,997 |
| Overweight | Sleep Apnea | 65 | 8,111 |
| Obese | Insomnia | 4 | 3,375 |
| Obese | Sleep Apnea | 6 | 3,333 |

- Average steps are similar for normal-weight (6,875) and overweight (6,966) people. **Obese people average far fewer steps (3,350)**, but there are only 10 of them.
- By disorder type, average steps are 6,853 (no disorder), 5,901 (Insomnia), and 7,619 (Sleep Apnea).
- Overweight people with Sleep Apnea have the highest average (8,111), but this group is dominated by occupations that are also physically active (see section 4).
- Steps show **almost no relationship with sleep quality or duration** (supporting analysis).

<h4>3. Physical Activity and Sleep Quality</h4>

- Physical activity has a **weak positive association** with sleep quality (correlation 0.19 across all participants).
- *Supporting analysis:* grouping people by activity shows only a small difference in average quality.

|Table 13: Sleep Quality and Disorder Rate by Activity Band (supporting analysis)|
|--------------------------------------------------------------------------------|

| Activity band | People | Avg sleep quality | % with sleep disorder |
|:--------------|-------:|------------------:|----------------------:|
| Under 45 min/day | 82 | 7.01 | 22% |
| 45 to 74 min/day | 154 | 7.23 | 45% |
| 75 min/day and over | 138 | 7.59 | 49% |

- Sleep quality rises by about half a point from the least to the most active band.
- The most active band also has the **highest disorder rate**, which is largely explained by nurses (the most active occupation, with a very high Sleep Apnea rate).
- Average activity is almost the same across BMI categories (about 58 for normal weight, 61 for overweight, 55 for obese), so activity does not separate BMI groups.

<h4>4. Activity, BMI, and Occupation</h4>

|Table 14: BMI Mix and Average Activity by Occupation|
|----------------------------------------------------|

| Occupation | People | % Overweight or Obese | Avg Activity (min/day) |
|:-----------|-------:|----------------------:|-----------------------:|
| Nurse | 73 | 90% | 78.59 |
| Lawyer | 47 | 9% | 70.43 |
| Accountant | 37 | 16% | 58.11 |
| Doctor | 71 | 6% | 55.35 |
| Engineer | 63 | 5% | 51.86 |
| Others* | 9 | 78% | 45.67 |
| Teacher | 40 | 85% | 45.63 |
| Salesperson | 34 | 100% | 44.12 |

\*Others combines Manager, Scientist, and Software Engineer.

- Only **Nurse and Lawyer** are clearly above the overall average of 59.17 minutes per day.
- Nurses are the **most active** occupation yet **90% are overweight** (none are obese). Doctors have the most obese people (4).
- Salespeople and teachers are the least active and almost entirely overweight or obese.
- Doctors and engineers are only moderately active but about 95% are normal weight.
- Activity therefore does not explain BMI differences by occupation.

<h4>5. Occupation Profile: Stress, Sleep Quality, and Disorder Type</h4>

|Table 15: Stress, Sleep Quality, and Disorder Rate by Occupation|
|----------------------------------------------------------------|

| Occupation | Avg Stress | Avg Sleep Quality | % with Sleep Disorder | Most common disorder |
|:-----------|-----------:|------------------:|----------------------:|:---------------------|
| Salesperson | 7.06 | 5.88 | 94.12% | Insomnia |
| Nurse | 5.55 | 7.37 | 87.67% | Sleep Apnea |
| Teacher | 4.53 | 6.98 | 77.50% | Insomnia |
| Others* | 6.33 | 5.89 | 33.33% | Mixed |
| Accountant | 4.59 | 7.89 | 18.92% | Insomnia |
| Lawyer | 5.06 | 7.89 | 10.64% | Mixed |
| Doctor | 6.73 | 6.65 | 9.86% | Mixed |
| Engineer | 3.89 | 8.41 | 9.52% | Mixed |

- **Stress and sleep quality move in opposite directions** across occupations: salespeople have the highest stress and lowest quality, and engineers have the lowest stress and highest quality.
- **The disorder type depends on the occupation.** 61 of the 78 Sleep Apnea cases are nurses (84% of nurses), and 56 of the 77 Insomnia cases are salespeople or teachers.
- **Disorder rates do not follow stress closely.** Doctors have the second-highest stress (6.73) and low quality (6.65), yet only 9.86% have a disorder. Teachers have low stress (4.53) but a 77.50% disorder rate. Nurses have high quality (7.37) despite an 87.67% disorder rate.
- Average sleep quality is lowest among people with Insomnia (6.53), then Sleep Apnea (7.21), and highest with no disorder (7.63), so the quality score reflects Insomnia more than Sleep Apnea (supporting analysis).

<h3>Interpretation</h3>

- **Physical activity and daily steps show little relationship with sleep outcomes** in this dataset.
- **Stress** lines up with sleep quality, and **body weight** lines up with sleep disorders, as on the Overview page.
- Two routes appear: weight-related Sleep Apnea (nurses) and stress-related poor sleep and Insomnia (salespeople), with exceptions such as teachers.

<h3>Notes on Interpretation</h3>

- These are **associations**, not causes. Occupation, BMI, and activity overlap in this sample.
- Averages by occupation hide variation within each occupation, and some groups are small.

</details>

<details>

<summary><h2>Recomendation</h2></summary>

<h3>Page 1: Overview Page</h3>

The recommendations below follow from the Overview findings. They are based on associations in a small sample and are intended to guide screening, programme design, and further analysis. **They are not medical advice**, and individuals with sleep concerns should consult a healthcare professional.

<h4>Summary of Recommendations</h4>

|Table 16: Recommendations, Evidence, and Target Groups|
|------------------------------------------------------|

| Priority | Recommendation | Evidence from the dashboard | Target group |
|:--------:|:---------------|:----------------------------|:-------------|
| 1 | Prioritise sleep apnea screening for people who are overweight or obese | 87.16% of overweight and 100% of obese participants have a sleep disorder, against 7.41% of normal-weight participants | Overweight and obese individuals |
| 2 | Introduce stress management support | Stress and sleep quality correlate strongly (r = -0.90); 32.09% report high stress | High-stress groups, especially sales roles |
| 3 | Run occupation-specific sleep health programmes | Salesperson (94.12%), Nurse (87.67%), and Teacher (77.50%) have the highest disorder rates | Sales, nursing, and teaching staff |
| 4 | Encourage at least 7 hours of sleep | 41.44% of participants sleep under 7 hours | All participants, especially short sleepers |
| 5 | Begin routine sleep health checks from age 40 | Disorder rate is about 60% to 64% from age 40, against 10.56% at 30 to 39 | People aged 40 and over |
| 6 | Track the dashboard KPIs regularly | The dashboard summarises duration, quality, stress, and disorder rates | Programme owners and analysts |

<h4>1. Prioritise Screening Linked to Body Weight</h4>

BMI category shows the strongest association with sleep disorders in the dataset.

- Offer **sleep apnea screening** to people who are overweight or obese, since Sleep Apnea is the most common disorder among obese participants (60%) and a large share of overweight participants.
- Combine screening with **weight management support**, as weight appears to be the main factor behind the higher disorder rates in the older age groups.
- Use BMI as a first-level indicator for deciding who to refer, since it is simple to measure.

<h4>2. Address Stress to Improve Sleep Quality</h4>

Stress is the factor most closely linked to lower sleep quality.

- Provide **stress management resources**, such as workload review, relaxation training, and access to counselling.
- Give priority to **high-stress groups**. About one third of participants report high stress (7 or more out of 10).
- For people with **Insomnia**, encourage evidence-based approaches such as cognitive behavioural therapy for insomnia, delivered through a professional.

<h4>3. Target Occupations with the Highest Disorder Rates</h4>

The rate of sleep disorders varies widely by occupation, so programmes should be targeted instead of general.

| Occupation | Main disorder type | Suggested focus |
|:-----------|:-------------------|:----------------|
| Nurse | Mostly Sleep Apnea | Apnea screening and weight health support, review of shift patterns |
| Salesperson | Mostly Insomnia | Stress management, workload and target pressure, sleep habits |
| Teacher | Mostly Insomnia | Stress management and sleep habits |

- Engineers, doctors, and lawyers show low rates (about 10%). They need only general awareness, unless other data suggests otherwise.
- Share findings with employers or programme managers in the highest-rate occupations.

<h4>4. Promote Adequate Sleep Duration</h4>

- Encourage adults to aim for **at least 7 hours** of sleep, since 41.44% of participants fall short.
- Combine this with sleep hygiene guidance, such as regular sleep times and limiting screens before bed.
- Prioritise short sleepers, who also show a higher share of sleep disorders (supporting analysis).

<h4>5. Start Sleep Health Checks from Age 40</h4>

- The disorder rate rises sharply from age 40, so **routine sleep checks from 40** are a sensible threshold.
- Because body weight explains much of the age difference, pair these checks with weight and cardiovascular screening.
- Younger adults with a high BMI or high stress should not wait until 40.

<h4>6. Monitor with the Dashboard</h4>

Track these indicators over time, and compare them after any intervention:

| Indicator | Current value | Direction to aim for |
|:----------|--------------:|:---------------------|
| % with a sleep disorder | 41.44% | Lower |
| % sleeping under 7 hours | 41.44% | Lower |
| % with poor sleep quality | 31.28% | Lower |
| % with high stress | 32.09% | Lower |

<h3>Recommendations for Further Analysis</h3>

- **Collect more data,** such as work shifts, hours worked, sleep apnea and insomnia diagnosis dates, and diet.
- **Increase the sample,** especially for obese participants (10 people), the 20 to 29 age group (19), and small occupation groups.
- **Test causes properly.** This dataset cannot show whether weight, stress, or occupation causes sleep disorders. Follow-up studies or controlled comparisons would be needed.
- **Check for repeated records** in the source data before using these results for decisions.

<h3>Caution</h3>

These recommendations rest on associations in a single, small dataset with many repeated records. Use them as starting points for investigation and planning, not as proof of what works.

<h3>Page 2: Lifestyle Drivers Page</h3>

These recommendations follow from the Lifestyle Drivers findings. They are based on associations in a small sample and are not medical advice.

|Table 19: Recommendations, Evidence, and Target Groups|
|------------------------------------------------------|

| Priority | Recommendation | Evidence | Target group |
|:--------:|:---------------|:---------|:-------------|
| 1 | Focus sleep programmes on stress and body weight, not on steps or activity alone | Steps show almost no link with sleep; activity shows a weak link (0.19); stress goes with sleep quality | Programme designers |
| 2 | Tailor support by occupation | Nurses mostly have Sleep Apnea; salespeople and teachers mostly have Insomnia | Nursing, sales, and teaching staff |
| 3 | Reduce stress in high-stress roles | Salespeople average 7.06 stress and 5.88 sleep quality | Sales teams and managers |
| 4 | Screen for Sleep Apnea in occupations with high overweight rates | 90% of nurses are overweight and have the highest Apnea rate | Nurses and employers |
| 5 | Support activity for the obese group | Obese participants average 3,350 steps, against about 6,900 for others (10 people) | Obese individuals |
| 6 | Collect richer lifestyle data | Activity and steps are recorded as rounded daily figures | Data owners |

<h4>1. Do Not Rely on Steps or Activity Alone</h4>

- Encourage activity for general health, but do not present steps or exercise minutes as a main fix for sleep disorders, because the data shows little link.
- Combine activity advice with **stress reduction** and **weight management**, which show clearer links.

<h4>2. Tailor by Occupation</h4>

| Occupation | Pattern | Suggested focus |
|:-----------|:--------|:----------------|
| Nurse | Most active, 90% overweight, mostly Sleep Apnea | Apnea screening, weight support, review of shift patterns |
| Salesperson | Highest stress, lowest sleep quality, mostly Insomnia | Workload and target pressure, stress management |
| Teacher | Low reported stress but 77.50% disorder rate, mostly Insomnia | Review of work demands, sleep habits, and support access |

<h4>3. Support the Obese Group</h4>

- Obese participants take far fewer steps, but there are only 10 of them, so treat this as a signal to investigate in a larger sample.
- Pair any activity programme with medical guidance.

<h4>4. Improve Measurement</h4>

- Record activity **type, intensity, and timing**, not only minutes.
- Record **shift patterns, work hours, and sleep apnea or insomnia diagnosis details**.
- Use a larger and verified sample.

</details>

<details>

<summary><h2>Limitation</h2></summary>

<h3>Page 1: Overview</h3>

The findings on the Overview page should be read with the following limitations in mind.

<h4>Summary</h4>

|Table 12: Main Limitations and How They Were Handled|
|----------------------------------------------------|

| Limitation | Why it matters | How it was handled |
|:-----------|:---------------|:-------------------|
| Association, not causation | Results cannot show that weight, stress, or occupation cause sleep disorders | Wording uses "associated with" and "linked to" |
| Repeated records | 242 of 374 rows (65%) repeat another record's values apart from Person ID, which may overstate certainty | Records were kept and the issue is disclosed |
| Small groups | Some percentages rest on very few people | Occupations under 5 people were grouped as "Others"; sample sizes are reported |
| Overlapping factors | Age, BMI, occupation, and gender are intertwined in this sample | Supporting checks were run where possible, and results are not attributed to one factor |
| Analyst-defined thresholds | Cut-offs such as 7+ for stress and quality are not clinical standards | Thresholds are documented in Table 4 |
| Unknown data origin | The source and collection method are not verified | Results are described as applying to this sample only |

<h4>1. Data Limitations</h4>

- **Repeated records.** 242 of the 374 rows duplicate another row's values apart from Person ID. Because Person ID differs, they were treated as separate people, but if they are true duplicates, sample sizes and percentages would change.
- **Unverified origin.** The narrow value ranges (for example, stress 3 to 8, systolic 115 to 142) and the many repeated records suggest the data may be synthetic or heavily templated. The collection method is not documented.
- **Small sample.** There are 374 participants across 10 occupations, 3 BMI categories, and 4 age groups, so many subgroups are small.
- **Self-reported scores.** Sleep quality and stress are scores out of 10 whose measurement method is not stated. They are likely subjective, and different people may rate the same experience differently.
- **Limited disorder detail.** Sleep disorder is recorded only as None, Insomnia, or Sleep Apnea. There is no information on severity, diagnosis method, or date.
- **Assumption about blanks.** The 219 blank `Sleep Disorder` values were interpreted as "None". If some were simply unrecorded, the disorder rate is understated.
- **BMI as categories.** BMI is available only as Normal Weight, Overweight, or Obese, so differences within a category cannot be examined.

<h4>2. Sample Coverage</h4>

- **Age range.** All participants are aged 27 to 59, so the results say nothing about younger or older adults. The "20-29" group actually covers ages 27 to 29 and has only 19 people.
- **Gender and age imbalance.** There are no men aged 50 or over in the dataset, so gender and age effects cannot be separated for that group.
- **Occupation mix.** Only 10 occupations are represented, and age groups differ in their occupation mix (for example, most doctors are aged 30 to 39 and most teachers 40 to 49).
- **Very small groups.** Only 10 participants are obese, and "Others" contains 9 people (Manager 1, Scientist 4, Software Engineer 4). Percentages for these groups can change a lot with one additional person.
- **Limited generalisation.** The sample is not shown to be representative of any wider population.

<h4>3. Analytical Limitations</h4>

- **No causal inference.** The data is a single snapshot, so the direction of relationships is unknown. Poor sleep could raise stress as easily as stress lowering sleep quality.
- **Confounding.** Higher disorder rates in the older groups largely track a higher share of overweight people, and occupation overlaps with both. No single factor can be isolated with the methods used.
- **No statistical testing.** Differences between groups were described, not tested for significance, so some may be due to chance, particularly in small groups.
- **Correlation on rating scales.** The correlation (r = -0.90) is a linear measure applied to integer scores from 1 to 10. It shows that the two move together strongly, but it is sensitive to the limited range of values.
- **Analyst-defined thresholds.** The cut-offs for high stress (7 or more) and good sleep quality (7 or more) were chosen from the scale and data distribution. A different cut-off would change the percentages. The 7-hour sleep threshold follows common guidance but is applied uniformly to everyone.
- **Grouping decisions.** Merging Sales Representative into Salesperson and combining small occupations into "Others" hides differences within those groups. For example, Scientists (50%) and Software Engineers (25%) have different disorder rates, but they appear together.

<h4>4. Dashboard Limitations</h4>

- **Percentages hide group size.** A rate such as 36.84% for ages 20 to 29 is based on 19 people. Tooltips and the tables in the Results section give the sample sizes.
- **Key insights are static text.** They describe all 374 people and do not update when filters are applied.
- **Correlation under filters.** The correlation shown in the scatter plot title is recalculated for the selected group, so it becomes unreliable when a selection contains very few people.
- **No trend line.** The scatter plot is coloured by disorder type, which prevents Power BI from adding a trend line, so the relationship is shown by the correlation coefficient and bubble pattern.

<h3>Implications</h3>

Use the Overview results to identify patterns worth investigating, not to make firm conclusions about individuals or populations. The strongest patterns, such as BMI and disorder rates and stress and sleep quality, appear consistently across the page, which gives more confidence than any single small-group figure. They should still be confirmed with a larger, verified dataset and appropriate statistical testing.

<h3>Part 2: Lifestyle Drivers</h3>

|Table 18: Main Limitations and How They Were Handled|
|----------------------------------------------------|

| Limitation | Why it matters | How it was handled |
|:-----------|:---------------|:-------------------|
| Rounded lifestyle values | About 91% of people share one of five step values (5,000 to 10,000) and one of five activity levels (30, 45, 60, 75, 90), which suggests rounded or templated data | Results are described as patterns, not precise measurements |
| Averages by group | Group averages hide variation within groups | Group sizes are reported in the tables |
| Small groups | Obese (10), and BMI and disorder cells of 4 to 9 people | Treated as indicative only |
| Overlapping factors | BMI, occupation, activity, and stress overlap | No single factor is credited with an effect |
| Association only | Cross-sectional data cannot show cause | Wording uses "linked to" and "associated with" |
| Repeated records | 242 of 374 rows (65%) repeat another record's values apart from Person ID | Records were kept and the issue is disclosed |

<h4>1. Measurement Limitations</h4>

- **Unit and meaning.** Physical activity is interpreted as **minutes per day**, based on the dataset description. It does not say whether this is exercise, work activity, or both.
- **No intensity or type.** All minutes are treated equally.
- **Rounded values.** Steps and activity take very few distinct values, so averages move in large steps and small groups can swing widely.
- **Self-reported scores.** Stress and sleep quality are ratings out of 10 whose measurement method is not stated.
- **Limited disorder detail.** There is no severity, diagnosis method, or date.

<h4>2. Sample Limitations</h4>

- **Small sample and small cells.** There are 374 participants, and only 10 are obese. Several BMI and disorder combinations have between 4 and 9 people (for example, obese people with Insomnia: 4).
- **Occupation-linked patterns.** Some results may reflect the occupations in the sample (for example nurses driving the high Sleep Apnea rate among the most active people) and not activity itself.
- **Narrow age range.** All participants are aged 27 to 59.
- **Unverified origin.** The narrow value ranges and repeated records suggest the data may be synthetic or templated, and the collection method is not documented.

<h4>3. Analytical Limitations</h4>

- **No causal inference.** A single snapshot cannot show whether stress, weight, or activity affects sleep or the reverse.
- **Confounding.** Activity, BMI, occupation, and disorder type are tied together, so their effects cannot be separated here.
- **Aggregated bubble chart.** Showing groups of people instead of individuals can make a relationship look stronger than it is. The individual-level correlation between activity and sleep quality is only 0.19.
- **No statistical testing.** Group differences were described, not tested for significance.
- **Analyst-defined bands.** The activity bands used in the supporting analysis (under 45, 45 to 74, 75 and over) are chosen from the data distribution and are not clinical standards.
- **Grouped occupations.** "Others" combines Manager, Scientist, and Software Engineer (9 people), which hides differences within it.

<h4>4. Dashboard Limitations</h4>

- **Dense combination charts.** The occupation charts combine counts, averages, and reference lines on two scales, which can be hard to read.
- **Static key insights.** They describe all 374 people and do not update with filters.
- **Averages shown without spread.** Cards and line labels show means only, with no variation.

<h3>Implications</h3>

Use the Lifestyle Drivers results to identify patterns worth investigating. The strongest signals (stress with sleep quality, weight with disorders) match the Overview page, while the weak links for steps and activity should not be over-interpreted. Confirm them with a larger verified dataset and appropriate statistical testing.

</details>

<details>
 
<summary><h2>References</h2></summary>

</details>
 
