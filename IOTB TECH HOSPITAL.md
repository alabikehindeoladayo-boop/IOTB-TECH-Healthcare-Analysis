**IOTB TECH HOSPITAL**

Healthcare Data Analytics Report

# **Executive Summary**

Doubtless, IOTB Tech Hospital has experienced significant patient volume over a five-year period (2019–2024), with 54,966 unique patient admissions generating total revenue of approximately ₦1.404 billion. This report presents a comprehensive data-driven analysis of patient demographics, medical conditions, revenue patterns, admission types, and medication usage derived from the hospital's Excel-based healthcare records.

The analysis was conducted using data cleaning, Pivot Table summarization, and Pivot Chart visualization techniques in Microsoft Excel. Key findings are presented across six analytical dimensions, supported by 15 summary tables and 15 visualizations.

 

## **Report Structure**

•       Part 1: Data Preparation — Cleaning, formatting, and feature engineering

•       Part 2: Patient Analysis — Demographics and blood type distribution

•       Part 3: Medical Condition Analysis — Prevalence, revenue, and length of stay

•       Part 4: Revenue & Billing Analysis — Financial trends by insurer and admission type

•       Part 5: Admission & Test Analysis — Admission patterns and diagnostic results

•       Part 6: Medication Analysis — Prescription patterns and associated billing

•       Part 7: Key Insights & Recommendations

 

# **Part 1 — Data Preparation**

## **1.1 Data Cleaning**

Before analysis, the following data quality checks were performed:

![][image1]

| Check Performed | Finding | Action Taken |
| :---- | :---: | :---: |
| Blank rows | None found | No action required |
| Duplicate records | 534 duplicates detected | All 534 removed; 54,966 clean records retained |
| Missing values | None across all 14 columns | No action required |
| Data types | Date columns stored as numbers | Reformatted to DD/MM/YYYY date format |
| Billing Amount | Plain decimal format | Reformatted to Currency (₦\#,\#\#0.00) |
| Incorrect entries | None identified | No action required |

 

## **1.2 New Column — Length of Stay**

A new calculated column Length of Stay was added using the formula:

**\=Discharge Date − Date of Admission**

This column, measured in whole days, enables analysis of hospital stay duration by condition, admission type, and demographics. Average length of stay ranged from 15.4 to 15.7 days across all conditions.

 

# 

# **Part 2 — Patient Analysis**

## **2.1 Total Patient Count & Gender Distribution**

After removing 534 duplicate records, the dataset contains 54,966 unique patients — 27,496 male and 27,470 female, indicating a near-perfect gender balance.

 

| Gender | Count |
| :---- | :---: |
| Male | 27,496 |
| Female | 27,470 |
| Total | 54,966 |

 

## **2.2 Blood Type Distribution**

Blood type distribution across patients is remarkably uniform, with each group ranging from 6,804 to 6,898 patients. A- is the most common type (6,898), while O- is the least common (6,804).

 

| Blood Type | Count | Blood Type | Count |
| :---- | :---: | :---: | :---: |
| A- | 6,898 | A+ | 6,896 |
| B+ | 6,885 | AB+ | 6,882 |
| AB- | 6,874 | B- | 6,872 |
| O+ | 6,855 | O- | 6,804 |

 

## **2.3 Age Group Distribution**

Patients aged 60 and above represent the single largest group at 20,172 (36.7%), followed by those aged 46–60 (12,273) and 31–45 (12,116). The youngest cohort (0–18) accounts for only 886 patients (1.6%), confirming that IOTB Tech Hospital primarily serves an adult and elderly population.

 

| Age Group | Count | % Share |
| :---- | :---: | :---: |
| 0–18 | 886 | 1.6% |
| 19–30 | 9,519 | 17.3% |
| 31–45 | 12,116 | 22.0% |
| 46–60 | 12,273 | 22.3% |
| 60+ | 20,172 | 36.7% |

 

# **Part 3 — Medical Condition Analysis**

## **3.1 Condition Prevalence**

All six medical conditions are represented at roughly equal frequency, with Arthritis being the most common (9,218) and Asthma the least (9,095). The narrow spread (123 cases) across conditions suggests no single condition dominates patient volume.

 

| Medical Condition | Patient Count | % of Total |
| :---- | :---: | :---: |
| Arthritis | 9,218 | 16.8% |
| Diabetes | 9,216 | 16.8% |
| Hypertension | 9,151 | 16.6% |
| Obesity | 9,146 | 16.6% |
| Cancer | 9,140 | 16.6% |
| Asthma | 9,095 | 16.5% |

 

## **3.2 Revenue by Medical Condition**

While Arthritis leads in patient count, Diabetes generates the highest total billing (₦236.5M), followed closely by Obesity (₦236.0M) and Arthritis (₦235.2M). Cancer produces the lowest billing (₦229.9M), which may reflect shorter hospitalizations or different treatment protocols.

 

| Medical Condition | Total Billing |
| :---- | :---: |
| Diabetes | ₦236,487,000 |
| Obesity | ₦236,007,000 |
| Arthritis | ₦235,168,000 |
| Hypertension | ₦233,379,000 |
| Asthma | ₦233,136,000 |
| Cancer | ₦229,892,000 |

 

## **3.3 Average Length of Stay by Condition**

Asthma patients have the longest average stay at 15.7 days, suggesting more intensive or prolonged respiratory treatment. Diabetes patients have the shortest average (15.4 days), still a substantial inpatient burden.

 

| Medical Condition | Avg Days |
| :---- | :---: |
| Asthma | 15.7 |
| Arthritis | 15.5 |
| Cancer | 15.5 |
| Obesity | 15.4 |
| Hypertension | 15.4 |
| Diabetes | 15.4 |

 

# **Part 4 — Revenue & Billing Analysis**

## **4.1 Total Hospital Revenue**

The total revenue across all 54,966 patient admissions amounts to ₦1,404,068,339 (approximately ₦1.404 billion), equating to an average billing of ₦25,543 per patient.

 

## **4.2 Revenue by Insurance Provider**

Cigna leads all insurers with ₦284.3M in total billing, followed by Medicare (₦282.9M) and Blue Cross (₦280.4M). Aetna contributes the least (₦276.5M). The narrow range across providers (₦7.8M spread) indicates balanced insurance coverage.

 

| Insurance Provider | Total Billing | % Share |
| :---- | :---: | :---: |
| Cigna | ₦284,334,000 | 20.2% |
| Medicare | ₦282,911,000 | 20.1% |
| Blue Cross | ₦280,409,000 | 20.0% |
| UnitedHealthcare | ₦279,915,000 | 19.9% |
| Aetna | ₦276,499,000 | 19.7% |

 

## **4.3 Revenue by Admission Type**

Elective admissions generate the highest total revenue (₦473.1M), followed by Urgent (₦469.2M) and Emergency (₦461.7M). While Elective leads, the gap is relatively small — all three types contribute meaningfully and should be resourced appropriately.

 

| Admission Type | Total Revenue | % Share |
| :---- | :---: | :---: |
| Elective | ₦473,133,000 | 33.7% |
| Urgent | ₦469,238,000 | 33.4% |
| Emergency | ₦461,698,000 | 32.9% |


# **Part 5 — Admission & Test Result Analysis**

## **5.1 Admission Type Distribution**

The three admission types are evenly distributed: Elective (18,473 — 33.6%), Urgent (18,391 — 33.5%), and Emergency (18,102 — 32.9%). This balanced spread suggests the hospital handles a wide mix of planned and unplanned care.

 

## **5.2 Monthly Admissions**

August records the highest admissions (4,785), closely followed by July (4,765) and January (4,655). These peaks suggest increased demand in summer and post-holiday periods, likely driven by seasonal illnesses, sports injuries, and acute care needs.

 

## **5.3 Emergency Admissions by Gender**

Female patients account for slightly more emergency admissions (9,166) than male patients (8,936), representing a 50.6% to 49.4% split. This finding warrants further investigation into the nature of emergency presentations by gender.

 

## 

## **5.4 Test Results Analysis**

Abnormal test results are the most frequent outcome (18,437 — 33.5%), closely followed by Normal (18,331 — 33.3%) and Inconclusive (18,198 — 33.1%). The near-equal split across all three result categories is unusual and may reflect the diversity of conditions treated.

 

| Test Result | Count | % Share |
| :---- | :---: | :---: |
| Abnormal | 18,437 | 33.5% |
| Normal | 18,331 | 33.3% |
| Inconclusive | 18,198 | 33.1% |

 

## **5.5 Abnormal Results by Condition**

Arthritis generates the most abnormal test results (3,156), followed by Diabetes (3,131) and Obesity (3,104). Hypertension has the fewest abnormal results (2,977) — potentially due to better-managed chronic care. These figures underscore the importance of targeted monitoring programs for Arthritis and Diabetes patients.

 

# **Part 6 — Medication Analysis**

## **6.1 Most Prescribed Medications**

Lipitor is the most frequently prescribed medication (11,038 prescriptions), followed by Ibuprofen (11,023) and Aspirin (10,984). All five medications are prescribed in broadly similar volumes, suggesting no single drug dominates the formulary.

 

| Medication | Prescription Count |
| :---- | :---: |
| Lipitor | 11,038 |
| Ibuprofen | 11,023 |
| Aspirin | 10,984 |
| Paracetamol | 10,965 |
| Penicillin | 10,956 |

 

## 

## **6.2 Billing Amount by Medication**

Despite being the second-most prescribed drug, Ibuprofen is associated with the highest total billing (₦283.8M), suggesting it is used for more complex or prolonged treatments. Penicillin has the lowest total billing (₦279.2M), potentially indicating shorter treatment courses or lower-cost regimens.

 

| Medication | Total Billing |
| :---- | :---: |
| Ibuprofen | ₦283,785,000 |
| Aspirin | ₦281,163,000 |
| Paracetamol | ₦280,233,000 |
| Lipitor | ₦279,682,000 |
| Penicillin | ₦279,205,000 |

 

# **Part 7 — Key Insights & Recommendations**

## **10 Key Insights**

 

|  | Insight | Implication |
| :---- | :---: | :---: |
| 1 | 60+ age group has the highest admissions (20,172 — 36.7%) | Expand geriatric wards and specialist staffing to meet growing elderly care demand |
| 2 | Diabetes generates the highest revenue (₦236.5M) despite not being the most common condition | Invest in diabetes management and complication-prevention programs to reduce costly hospitalizations |
| 3 | Asthma has the longest average stay (15.7 days) | Review respiratory care pathways; earlier intervention could reduce inpatient days and free up beds |
| 4 | Cigna is the top billing insurer (₦284.3M); all 5 insurers contribute \~20% each | Maintain diversified insurer relationships; no over-reliance on a single payer reduces financial risk |
| 5 | Elective admissions generate the most revenue (33.7%) but Emergency nearly matches (32.9%) | Allocate resources for both planned and emergency care; optimize scheduling to maximize elective throughput |
| 6 | Abnormal test results are the most common outcome (33.5%) | Investigate root causes; consider enhanced pre-admission screening to detect abnormalities earlier |
| 7 | Arthritis leads in abnormal test results (3,156) | Introduce dedicated Arthritis monitoring clinics and early-stage treatment protocols |
| 8 | August & July are peak admission months | Increase staffing, bed availability, and medication inventory from June through August annually |
| 9 | Female patients account for 50.6% of all Emergency admissions | Analyze the nature of female emergency presentations to tailor emergency response programs |
| 10 | Ibuprofen has highest billing despite being 2nd in prescription volume | Audit Ibuprofen usage patterns; explore whether generic alternatives could reduce treatment costs |

 

## **Business Recommendations**

                 .

* CHRONIC DISEASE MANAGEMENT: Create structured outpatient programs for Diabetes, Arthritis, and Hypertension to reduce repeat hospitalizations and ease inpatient bed pressure.  
*  DATA QUALITY: Establish an automated deduplication check upon patient registration to prevent the recurrence of the 534 duplicates identified in this dataset.  
* REVENUE OPTIMIZATION: With Elective admissions generating the most revenue, streamline scheduling systems and reduce wait times to increase elective case throughput.  
*  SEASONAL PLANNING: Build a Summer Surge Protocol for June–August, including temporary staff contracts, backup supply agreements, and enhanced bed management.  
  

[image1]: <data:image/png;base64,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>