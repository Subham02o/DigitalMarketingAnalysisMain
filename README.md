# Digital Marketing Conversion Analysis — Exploratory Data Analysis

![Python](https://img.shields.io/badge/Python-3.12-3776AB?logo=python&logoColor=white)
![Pandas](https://img.shields.io/badge/Pandas-150458?logo=pandas&logoColor=white)
![Matplotlib](https://img.shields.io/badge/Matplotlib-11557C)
![Seaborn](https://img.shields.io/badge/Seaborn-4C72B0)
![Jupyter](https://img.shields.io/badge/Jupyter-F37626?logo=jupyter&logoColor=white)

## Problem Statement

**What drives a customer to convert after a digital marketing campaign?** This project identifies the channels, campaign stages, behaviors and customer segments associated with conversion, and turns them into testable budget and targeting actions.

**Dataset:** 8,000 customers × 20 columns covering demographics, campaign channel and type, ad spend, web and email engagement, purchase history, loyalty points and the binary `Conversion` target.

## Approach

| Stage | What was done |
|---|---|
| Data cleaning | Audited types, missing values, duplicates, constant columns and logical anomalies |
| Feature engineering | Built 4 derived features plus a data-quality flag |
| Univariate | Target balance, income, ad spend, web engagement and channel mix |
| Bivariate | Channel, spend, income, email and website behavior vs. outcomes |
| Multivariate | Segment profiles, spend × channel × campaign type, interaction tests |
| Sequential / funnel | Purchase history, engagement gaps and funnel-stage comparisons |
| Hypothesis testing | Chi-square, Mann-Whitney U, Welch t-test, Kruskal-Wallis, logistic regression, Holm correction |

No missing values or duplicates were found. Two constant columns (`AdvertisingPlatform`, `AdvertisingTool`) were excluded from analysis.

## Engineered Features

| Feature | Formula | Purpose |
|---|---|---|
| `Total_Engagement_Index` | Mean of min-max scaled `WebsiteVisits`, `SocialShares`, `EmailOpens`, `EmailClicks` | Single 0–1 engagement score |
| `CTOR` | `EmailClicks / EmailOpens`, capped at 1.0; set to 0 when opens = 0 | Email click-to-open rate. `CTOR_Anomaly_Flag = 1` when clicks exceed opens |
| `Income_Brackets` | Income quartiles: Low, Medium, High, Luxury | Compare segments of equal size (2,000 each) |
| `Ad_Efficiency_Ratio` | `AdSpend / (PreviousPurchases + 1)` | Spend relative to purchase history (lower = more efficient) |

## Key Findings

### Baseline and channels
- **87.65% conversion rate:** 7,012 converters vs. 988 non-converters (7.10 : 1). The maximum possible lift is only 1.14x.
- **Channels perform alike:** 86.83% (Social Media) to 88.31% (Referral), chi-square p = 0.59, Cramér's V = 0.019.
- **Cost per conversion is similar too:** $5,612 (PPC) to $5,809 (Email).

### Ad spend
- **Higher spend goes with higher conversion, weakly** (r = 0.125). Spend deciles 1–5 convert at 81–85%, deciles 6–10 at 91–93%.
- **Cost rises steeply:** average cost per conversion goes from $757 (lowest decile) to $10,182 (highest).

### Engagement
- **Engagement is the strongest separator** (AUC 0.633). Conversion rises from 79.8% in the lowest quartile to 92.5% in the highest.
- **Email volume beats CTOR:** AUC 0.614 for clicks vs. 0.539 for CTOR.
- **Time on site matters:** converters average 7.93 vs. 6.27 (minutes assumed).
- **Shallow sessions are a warning sign:** customers in the bottom quartile for both time and pages convert at 66.6% (n = 524).

### Segments
- **Campaign type is the biggest lever:** `Conversion` campaigns convert at 93.4% vs. about 85.6–85.8% for the other types.
- **Low-income customers respond differently by campaign type:** 94.9% (`Conversion`) vs. 81.6% (`Retention`).
- **Micro-segments are unreliable:** the top 10 four-way profiles fell from 97.0% to 90.4% on a hold-out half.

### No meaningful effect found
- Website visits and social shares do not predict loyalty points.
- Loyalty points do not scale with previous purchases or age.
- Time on site and pages per visit do not change across funnel stages.

### Data quality
- **1,777 rows (22.2%)** record more email clicks than opens, including 362 with clicks and zero opens.

## Hypothesis Test Results

| Hypothesis | Evidence | Verdict |
|---|---|---|
| **H1:** Higher engagement converts more | Adjusted odds ratio 1.70 per SD (95% CI 1.58–1.82) | ✅ Supported |
| **H2:** CTOR is more predictive than email volume | Odds ratios: clicks 1.58, opens 1.46, CTOR 0.94 (p = 0.20) | ❌ Rejected |
| **H3:** Income tiers respond differently to channels and campaign types | Income × type p = 0.029; income × channel p = 0.30 | ⚠️ Partly supported |
| **H4:** Higher spend per prior purchase does not guarantee conversion | Least efficient quartile converts lowest (85.0%) | ✅ Supported |

Campaign type is the only categorical variable tested that is associated with conversion (chi-square = 84.45, Cramér's V = 0.103).

## Business Recommendations

| # | Action | Evidence | How to validate |
|---|---|---|---|
| 1 | **Shift budget by funnel stage, not channel:** pilot moving 10% of non-`Conversion` spend ($2.97M) to `Conversion` campaigns | 93.4% vs. 85.6% conversion; $5,312 vs. $5,856 per conversion | At most about +52 conversions if costs stay constant; test incrementality |
| 2 | **Send low-income customers more conversion-oriented offers** in place of some `Retention` and `Consideration` messaging | 94.9% vs. 81.6% and 82.3% | A/B test within the low-income tier |
| 3 | **Retarget low-intent customers:** shallow sessions and 0–1 previous purchases | 66.6% vs. 89.1% (session depth); 76.4% vs. about 90% (purchases) | Closing a quarter of the session gap adds about 30 conversions |
| 4 | **Test a $5,000 per-record spend cap**, starting with `Conversion` campaigns | Spend of $5k+ lifts conversion from 91.7% to 95.0%, but cost goes from $2,625 to $7,851 per conversion | Randomize spend above and below the cap |
| 5 | **Fix email tracking** and stop using CTOR as a KPI until then | 22.2% of rows have clicks exceeding opens | Audit open and click logging, then re-test H2 |

## Limitations

- Results are **associations** from observational data, not proof of cause.
- There are no timestamps, so funnel and behavior comparisons are between different customers.
- There are no revenue or margin fields, so return on investment cannot be measured.
- Unusually flat distributions suggest the data may be simulated or resampled. Confirm its origin before acting on the results.

## Repository Structure

```text
DigitalMarketingAnalysis_TMP/
├── data/
│   └── digital_marketing_campaign_dataset.csv
├── notebooks/
│   └── Digital_Marketing_Conversion_Analysis_Final.ipynb
├── presentation/            # Pitch deck (PPTX / PDF)
├── README.md
└── requirements.txt
```

## How to Run Locally

**Prerequisites:** Python 3.12, Git, and VS Code with the Python and Jupyter extensions.

**1. Clone the repository** (replace `<your-username>`)

```bash
git clone https://github.com/<your-username>/DigitalMarketingAnalysis_TMP.git
cd DigitalMarketingAnalysis_TMP
```

**2. Create and activate a virtual environment**

```bash
# macOS / Linux
python3 -m venv .venv
source .venv/bin/activate
```

```powershell
# Windows (PowerShell)
python -m venv .venv
.venv\Scripts\Activate.ps1
```

**3. Install dependencies**

```bash
pip install -r requirements.txt
```

**4. Open in VS Code**

```bash
code .
```

Open `notebooks/Digital_Marketing_Conversion_Analysis_Final.ipynb`, select the `.venv` kernel, then click **Restart** and **Run All**.
