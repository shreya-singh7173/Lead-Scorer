# Lead Confidence Scorer

A web app that estimates how likely a lead is to enroll, built on a logistic regression model trained on historical lead data from an EdTech platform's LinkedIn outreach. Enter a lead's profile details and get a confidence score, a priority band and a ranking against other leads.

**Live demo:** https://shreya-singh7173.github.io/Lead-Scorer/
**Full research report (PDF):** [Research_report.pdf](Research_report.pdf)

![Lead Scorer app](screenshot.png)

---

## Overview

Outreach teams usually have more leads than time. When every lead gets the same effort, high-intent prospects wait while time goes to low-intent ones. This project asks one question: **can historical lead data be scored to identify the leads most likely to enroll, before any contact is made?**

The project covers the full workflow: data cleaning, exploratory analysis, feature identification, predictive modelling, lead prioritization, and a working scoring tool.

## Features

- **Confidence score (%)**: the estimated probability that a lead enrolls
- **Priority band**: Low, Medium or High
- **Percentile rank**: how the lead compares with all other leads
- **Band enrolment rate**: the share of past leads in the same band who actually enrolled
- Runs fully in the browser, with no installation or server

## Inputs

| Input | Options |
|---|---|
| Target designation | AI/ML Engineer, Data Analyst, Business Analyst, Data Scientist, Data Engineer, DevOps Engineer, Full Stack Developer, QA Engineer, Software Engineer |
| Profile completeness | 20% to 100% |
| LinkedIn connections | Under 100, 100 to 500, Over 500 |
| College tier | Tier 1, Tier 2, Tier 3 |
| City tier | Metro, Tier 2, Tier 3 |
| Graduation year | 2024, 2025, 2026 |
| Experience | Fresher, Too experienced |

All inputs are available before a lead is contacted, so the score can be used to plan outreach order from the start.

## Dataset

- 919 lead records from a LinkedIn outreach tracker
- 117 enrolled leads, an overall conversion rate of 12.7%
- 20 recorded fields covering profile background, message replies and session attendance
- Lead names were kept private and excluded from the model

The raw dataset is not included in this repository, to protect lead privacy.

## Method

1. **Data cleaning**: removed duplicates and verified funnel logic (no enrolment without session attendance).
2. **Exploratory analysis**: funnel analysis, chi-square tests and group comparisons across all variables.
3. **Feature encoding**: categorical features were one-hot encoded into 17 binary model inputs.
4. **Train-test split**: 80/20 stratified split, giving 735 training leads and 184 unseen test leads.
5. **Model comparison**: Logistic Regression, Decision Tree and Random Forest, with 5-fold cross-validation.
6. **Scoring and bands**: model probabilities were converted into confidence scores and grouped into three actionable bands.
7. **Dashboard**: a Power BI dashboard was built for visualizing the findings.

### Model comparison

| Model | Train AUC | Test AUC | Note |
|---|---|---|---|
| **Logistic Regression** | 0.670 | 0.648 | Cross-validation AUC 0.602, no overfitting gap |
| Decision Tree | 0.734 | 0.599 | Overfits (drop of 0.135) |
| Random Forest | 0.771 | 0.624 | Overfits (drop of 0.147) |

Logistic Regression was chosen because it generalizes best, is stable across folds, and outputs a direct probability.

## Key Findings

**Conversion funnel**
- 919 requests sent, 725 accepted (78.9%), 226 registered for a session, 180 attended, 117 enrolled
- The biggest drop-off is between connection acceptance and session registration, where 499 leads were lost

**What predicts enrolment**
- **Target designation** (p = 0.016): AI/ML Engineer (17.6%) and Data Analyst (15.0%) convert best. Full Stack Developer (4.5%), Data Engineer (3.4%) and DevOps (0.0%) convert least.
- **Profile completeness** (p = 0.013): enrolment rises from 8.2% for profiles 20 to 49% complete to 19.8% for profiles 90 to 100% complete.
- **LinkedIn connections** (p = 0.007): leads with fewer than 100 connections enroll at 18.3%, against 10.4% for 100 to 500 and 11.2% for over 500.
- **College tier and city tier**: no meaningful link to enrolment (p = 0.55 and p = 0.995), so they should not be used to filter leads.

**Behaviour after contact**
- Leads who replied "Interested" registered at 70.5%, against 2.0% for leads who did not reply
- "Interested" replies account for 97.3% of all session registrations
- Attendees who stayed over 60 minutes enrolled at 86.4%

**Strongest model drivers (odds ratios)**
- Under 100 connections: 1.91 (nearly doubles the odds of enrolment)
- Profile completeness: 1.24 per additional 10% above 70%
- AI/ML target designation: 1.27
- Data Engineer designation: 0.33
- Full Stack Developer designation: 0.40

## Charts

## Charts

### Enrolment Factors
![Enrolment factors](images/Enrolment_Factors.png)

### Enrolment Rate by Target Designation
![Designation score](images/Designation_Score.png)

### Enrolment Rate by LinkedIn Connections
![LinkedIn connections](images/LinkedIn_Connections.png)

### Connection Score
![Connection score](images/Connection_Score.png)

### Profile Completeness Score
![Profile score](images/Profile_Score.png)

### Model Performance
![Model performance](images/Model_Performance.png)

### Score Distribution
![Score distribution](images/Score_Distribution.png)

### Score Groups
![Score groups](images/Score_Groups.png)

### Registration Response
![Registration response](images/Registration_Response.png)

### Attendance Duration
![Attendance duration](images/Attendance_Duration.png)

### Feedback Score
![Feedback score](images/Feedback_Score.png)

### Power BI Dashboard
![Power BI dashboard](Power_BI_dashboard.png)

[View the full dashboard (PDF)](Power_BI_dashboard.pdf)

## Score Bands

| Band | Score range | Leads | Enrolled | Actual enrolment rate |
|---|---|---|---|---|
| Low | 1.9% to 8.8% | 307 | 23 | 7.5% |
| Medium | 8.8% to 14.5% | 306 | 40 | 13.1% |
| High | 14.6% to 45.4% | 306 | 54 | 17.6% |

The top-scoring 10% of leads enrolled at 20.7%, against 7.6% for the lowest 10%. Contacting leads in score order captures 44% of all enrolments within the top 30% of leads, which is 1.45 times as efficient as random order.

## Business Impact

| Scenario | Random order | Score order | Result |
|---|---|---|---|
| Reach half of all enrolments | 1,500 leads contacted | 1,209 leads contacted | About 19% less outreach time |
| Fixed outreach time (900 leads) | About 115 enrolments | About 166 enrolments | About 45% more enrolments |

## Recommendations

1. Send registration links right after a connection is accepted, to close the registration gap.
2. Reply immediately to "Interested" messages.
3. Focus campaigns on AI/ML and Data Analyst roles, and write tailored messaging for Full Stack and Data Engineer leads.
4. Do not screen leads by college tier or city tier.
5. Use the score together with human judgement, to decide outreach order rather than to deny anyone access.

## Tech Stack

- **Analysis and modelling:** Python (pandas, scikit-learn, statistical tests)
- **Visualization:** Power BI
- **Web app:** HTML, CSS and JavaScript, with the trained model coefficients embedded in the page

## How to Run

1. Download `index.html`.
2. Open it in any modern web browser.

Or use the live demo link at the top of this page.

## Limitations

- The data comes from LinkedIn tracker records only, and rejected connection requests were not logged.
- With 117 enrolments in total, small groups such as DevOps have wide uncertainty.
- The model's test AUC of 0.648 is moderate. It is a guide for ordering outreach, not an exact predictor.

## Future Work

- Validate the model on new, future lead batches
- Add inputs such as lead budget, employment status and time taken to reply
- Run controlled A/B tests on messaging for different target roles

## Repository Contents

## Repository Contents

| File | Description |
|---|---|
| `index.html` | The Lead Confidence Scorer web app |
| `Lead_score_analysis.ipynb` | Python notebook with data cleaning, analysis and model building |
| `Research_report.pdf` | Full report with methodology, analysis and results |
| `Power_BI_dashboard.pdf` | Power BI dashboard (PDF) |
| `Power_BI_dashboard.png` | Power BI dashboard (image) |
| `screenshot.png` | Screenshot of the web app |
| `images/` | Charts used in the analysis |
| `README.md` | Project documentation |

## Author

**Shreya Singh**
[GitHub](https://github.com/shreya-singh7173)
