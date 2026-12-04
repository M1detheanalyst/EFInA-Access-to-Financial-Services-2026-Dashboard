# 🇳🇬 Financial Inclusion in Nigeria: EFInA Access to Financial Services 2026 Dashboard

![Power BI](https://img.shields.io/badge/Power%20BI-Dashboard-F2C811?logo=powerbi&logoColor=black)
![DAX](https://img.shields.io/badge/DAX-Measures-1F9D6F)
![Survey](https://img.shields.io/badge/Survey-EFInA%20A2F%202026-0B6E4F)
![Respondents](https://img.shields.io/badge/Respondents-24%2C916-blue)
![Pages](https://img.shields.io/badge/Report%20Pages-5-informational)
![Status](https://img.shields.io/badge/Status-Complete-success)

> **A five-page, executive-grade Power BI report that turns the EFInA Access to Financial Services in Nigeria (A2F) 2026 survey into a decision-ready view of financial health, product usage, vulnerability hotspots and resilience gaps across 24,916 Nigerian adults.**

<img width="1884" height="1080" alt="EFInA A2F 2026 Dashboard" src="https://github.com/user-attachments/assets/a30f82ea-8fef-4af0-9d51-b3caab2363e3" />

---

## 📑 Table of Contents

1. [Executive Summary](#-executive-summary)
2. [Business Problem & Objectives](#-business-problem--objectives)
3. [Key Questions Answered](#-key-questions-answered)
4. [Dataset Overview](#-dataset-overview)
5. [Dashboard Architecture](#-dashboard-architecture)
6. [Page-by-Page Walkthrough](#-page-by-page-walkthrough)
7. [Headline Findings](#-headline-findings)
8. [KPI & Metric Definitions](#-kpi--metric-definitions)
9. [Design & UX Decisions](#-design--ux-decisions)
10. [Repository Structure](#-repository-structure)
11. [How to Use This Dashboard](#-how-to-use-this-dashboard)
12. [Tools & Skills Demonstrated](#-tools--skills-demonstrated)
13. [About the Author](#-about-the-author)

---

## 🎯 Executive Summary

Financial inclusion in Nigeria is not just about *having an account*. It is about whether people can **manage day-to-day money, build opportunity, withstand shocks and act on financial decisions**. This dashboard analyses the EFInA A2F 2026 survey through that lens, combining **product access and usage** with a composite **Financial Health Index** and its sub-dimensions.

**The headline picture:**

| Metric | Value | What it means |
|---|---|---|
| **Total Survey Respondents** | **24,916** | Nationally spread sample across Nigerian states |
| **Financial Health Index** | **62.49%** | Composite score across four dimensions |
| **Financial Capability** | **48.51%** | The weakest of the three measured dimensions, below half of the index maximum |
| **Financial Resilience** | **51.90%** | 10.59 pp below overall financial health |
| **Healthy Segment** | **16.10%** | Fewer than 1 in 6 adults |
| **Fragile or Worse Segment** | **52.55%** | More than half of adults |
| **Own ≥ 1 Financial Product** | **51.79%** | 12,904 of 24,916 respondents |

> **Bottom line:** Fragile-or-worse respondents outnumber healthy respondents by roughly **3.26 : 1**. Vulnerability is concentrated among **women, the less-educated, passive earners and specific northern and north-eastern states**, and financial participation is skewed toward *transacting and storing* money rather than *building long-term protection*.

---

## 🧩 Business Problem & Objectives

**Business problem.** Account ownership figures alone can overstate progress on financial inclusion. Policymakers, regulators, financial service providers and development partners need a view that shows **who is still excluded, how financially healthy the included actually are, and where interventions will have the most impact**.

**Objectives**

- Establish a defensible **baseline of financial health** for Nigerian adults.
- Measure **product penetration and depth of usage** (ownership versus meaningful use).
- Identify **demographic, livelihood and geographic gaps** against a sample benchmark.
- Link **behaviours** (saving, budgeting, tracking, planning) and **resilience components** to financial health outcomes.
- Provide **drill-through, respondent-level detail** for validation and targeting.

---

## ❓ Key Questions Answered

| # | Question | Page |
|---|---|---|
| 1 | Where does financial health stand across Nigerian adults surveyed? | Executive Overview |
| 2 | How far does access translate into meaningful, broader product usage? | Access to Usage |
| 3 | Which groups and places sit above or below the sample benchmark? | Segment & Geography |
| 4 | Which habits and buffers are associated with healthier outcomes? | Behaviour & Resilience |
| 5 | Which combinations of groups explain the weakest outcomes, and what needs validation? | Drivers & Detail |

---

## 🗂 Dataset Overview

| Attribute | Detail |
|---|---|
| **Source** | EFInA Access to Financial Services in Nigeria (A2F) 2026 |
| **Grain** | One row per survey respondent |
| **Records** | 24,916 respondents (17,042 households for the bank-account KPI) |
| **Geography** | Nigerian states plus FCT, with sector split (Urban / Rural) |
| **Demographics** | Gender, age group (18–24 to 65+), education group, livelihood group |
| **Outcome measures** | Financial Health, Financial Capability, Financial Resilience (all as % of index maximum) |
| **Segments** | Critical, Vulnerable, Fragile, Emerging, Healthy |
| **Product holdings** | ATM/debit card, savings, pension, fixed deposits, current account, cryptocurrency and others |

**Respondent counts by key group** (from the dashboard)

| Group | n |
|---|---|
| Male | 11,109 |
| Female | 13,807 |
| Urban | 12,201 |
| Rural | 12,715 |
| Tertiary education | 4,204 |
| No education | 2,856 |

---

## 🏗 Dashboard Architecture

```
EFInA_A2F_2026_Dashboard.pbix
│
├── 1. Executive Overview        → "Where does financial health stand?"
├── 2. Access to Usage           → "Does access become meaningful usage?"
├── 3. Segment & Geography       → "Who and where are the gaps?"
├── 4. Behaviour & Resilience    → "Which habits and buffers matter?"
└── 5. Drivers & Detail          → "What explains the weakest outcomes?"
```

**Global interactivity**

- 🔄 **Reset** button restores all filters in one click.
- 🔽 **Filter pane** for ad-hoc slicing.
- 🎛 **Field-parameter slicers** (Respondent Groups, Product Groups, Financial Metric, Financial Behaviour) let one visual serve many views.
- 🔗 **Top-tab navigation** keeps the story flow: *overview → usage → gaps → behaviour → drivers*.

---

## 📊 Page-by-Page Walkthrough

### 1️⃣ Executive Overview

*Where does financial health stand across Nigerian adults surveyed?*

<img width="6150" height="3525" alt="EFInA A2F 2026 Dashboard_page-0001" src="https://github.com/user-attachments/assets/36005ef1-0db2-4d7f-af75-10b4b0664d8c" />

**KPI cards:** Total Survey Respondents · Financial Health · Healthy Segment · Fragile or Worse Segment · Financial Capability · Financial Resilience (each with a pp-vs-average indicator that responds to slicer selection).

**Visuals**

- **Financial health segment distribution**

  | Critical | Vulnerable | Fragile | Emerging | Healthy |
  |---|---|---|---|---|
  | 0.17% | 14.85% | 37.53% | 31.35% | 16.10% |

- **Financial Health by state** (bubble map)
- **Livelihood × health segment** (100% stacked bar, switchable via *Respondent Groups*)
- **Resilience vs Financial Health** (scatter with average reference lines at 51.90% and 62.49%)
- **Capability group × health segment** (100% stacked column)

**Key reads**

- Only **16.10%** of adults are Healthy, while **37.53%** sit in the Fragile band, the single largest segment.
- **Formally Employed** respondents have the strongest mix (**31.86%** Healthy), versus **Agricultural Livelihoods** (14.61%) and **Self-Employed** (18.64%). Passive Earners have **35.07%** Vulnerable.
- Capability matters: **35.03%** of *High Capability* respondents are Healthy, versus a very small share of *Low Capability* respondents, of whom **28.43%** are Vulnerable and **43.58%** Fragile.

---

### 2️⃣ Access to Usage

*How far does access translate into meaningful, broader product usage?*

<img width="6150" height="3525" alt="EFInA A2F 2026 Dashboard_page-0002" src="https://github.com/user-attachments/assets/e0ce43ef-5e73-4ba4-9a76-a6e617a85ef2" />

**KPI cards**

| KPI | Value | Base |
|---|---|---|
| With Bank Account Holder | **67.37%** | 11,481 of 17,042 households |
| Own at Least One Product | **51.79%** | 12,904 of 24,916 |
| Deposit Account Owners | **49.99%** | 12,456 of 24,916 |
| Investment Owners | **7.93%** | 1,976 of 24,916 |
| Pension Owners | **7.84%** | 1,953 of 24,916 |
| Credit Options | **2.52%** | 629 of 24,916 |

**Visuals:** Financial Inclusion Funnel · % of respondents by product · products-held distribution · age group × ownership status · product penetration table (holders, % of all, % of those asked, asked n).

**Product penetration snapshot**

| Product | Category | Holders (n) | % of all respondents | % of those asked |
|---|---|---|---|---|
| ATM or Debit Card | Banking | 11,018 | 44.22% | 88.00% |
| Savings Account | Savings | 9,087 | 36.47% | 72.57% |
| Pension / Retirement Savings | Pension | 1,891 | 7.59% | 7.59% |
| Fixed Deposits | Investment | 1,047 | 4.20% | 4.20% |
| Current Account | Banking | 917 | 3.68% | 7.32% |
| Cryptocurrency | Investment | 588 | 2.36% | 2.36% |

**Key reads**

- The funnel narrows sharply beyond deposits: **49.99%** hold a deposit account, but only **9.3%** hold *other* financial products.
- **2 products** is the modal holding (**25.95%**); **6+ products** is just **1.84%**.
- **18–24s are the most excluded** (only **25.38%** own a product), while 35–44 and 45–54 lead at around **37%**.

---

### 3️⃣ Segment & Geography

*Which groups and places sit above or below the sample benchmark (Fragile or Worse = 52.55%)?*

<img width="6150" height="3525" alt="EFInA A2F 2026 Dashboard_page-0003" src="https://github.com/user-attachments/assets/d725178e-bd6f-4e9d-867d-23860fd2e997" />

**Gap KPI cards**

| Gap | Value | Detail |
|---|---|---|
| Gender Gap | **−17.38 pp** | Male 42.9% vs Female 60.3% |
| Sector Gap | **+8.28 pp** | Urban 56.8% vs Rural 48.5% |
| Education Gap | **−37.76 pp** | Tertiary 29.7% vs No Education 67.5% |
| Age Group Spread | **18.50 pp** | 18–24: 65.1% vs 35–44: 46.6% |
| Livelihood Spread | **44.73 pp** | Passive Earners 75.7% vs Formally Employed 30.9% |
| State Spread | **57.27 pp** | Taraba 76.0% vs Bayelsa 18.7% |

**Visuals:** Fragile-or-Worse % by age × gender · by education · by livelihood · by state (each with benchmark line) · state table with Respondents, Financial Health, Healthy %, Emerging % and Fragile-or-Worse % (heat-mapped).

**Key reads**

- **Education is the strongest single divider.** Fragile-or-Worse falls from **67.47%** (No Education) to **29.71%** (Tertiary).
- **Highest-risk states:** Taraba (76.00%), Adamawa (75.35%), Plateau (72.84%), Borno (70.60%), Oyo (70.47%), Ebonyi (69.09%).
- **Strongest states** include Abia (71.61% health, 42.04% Healthy), Bayelsa, FCT and Lagos.
- **The gender gap persists across every age band**, with women consistently more fragile than men.
- **Urban is not automatically safer.** Urban Fragile-or-Worse (56.8%) is *above* Rural (48.5%), which warrants deeper investigation.

*Use the **Financial Metric** slicer to re-run every chart on a different metric.*

---

### 4️⃣ Behaviour & Resilience

*Which habits and buffers are associated with healthier outcomes?*

<img width="6150" height="3525" alt="EFInA A2F 2026 Dashboard_page-0004" src="https://github.com/user-attachments/assets/f10748bf-11ef-45e0-9b1b-cfe5c7bdbf85" />

**Behaviour KPIs**

| Saved (12 mo.) | Budgets | Tracks Money | Plans Money Use | Investment Score | Emergency Fund Score |
|---|---|---|---|---|---|
| 43.91% | 55.31% | 40.58% | 88.61% | 34.04% | 32.31% |

**Visuals**

- **Financial Health Waterfall.** Composite build-up to **62.49%**:

  | Day-to-day mgt | Opportunity | Resilience | Act Score | **Total** |
  |---|---|---|---|---|
  | 15.23% | 13.15% | 11.53% | 22.58% | **62.49%** |

- **Behaviour × age × segment** (switchable via *Financial Behaviour* slicer)
- **Capability vs Health scatter** with trend line (strong positive relationship)
- **Resilience components by age:** Emergency Fund (≈25–29%), Shock Response (≈35–38%), Medical Resilience (≈34–37%)

**Key reads**

- **Planning is near-universal (88.61%)**, but **tracking (40.58%)** and **emergency-fund readiness (32.31%)** lag, a classic *intent-vs-execution* gap.
- **Emergency Fund is the weakest resilience component at every age**, and weakest among the youngest (18–24: 25.28%).
- Capability and health move together almost linearly at respondent-segment level.

---

### 5️⃣ Drivers & Detail

*Which combinations of groups explain the weakest outcomes, and what needs validation?*

<img width="6150" height="3525" alt="EFInA A2F 2026 Dashboard_page-0005" src="https://github.com/user-attachments/assets/c0d27bdd-26f0-4ebc-844c-83258717b547" />

**Visuals**

- **Decomposition Tree** with **Sector → Livelihood → Age group → Gender → Education → State**, so users can chase the drivers of vulnerability layer by layer. Example path: *Urban → Agricultural Livelihoods → 45–54 → Female → Primary Education* reaches **62.60%** Fragile-or-Worse.
- **Respondent-level table** (ID, State, Sector, Gender, Age, Education, Livelihood, Segment, Health, Capability, Resilience) sorted to the extremes for validation and targeting.

---

## 🔍 Headline Findings

1. Financially fragile or worse respondents outnumber financially healthy respondents by approximately 3.26 to 1, highlighting widespread financial vulnerability and limited financial well-being within the surveyed population.

2. Financial capability trails overall financial health by 13.98 percentage points, while financial resilience trails by 10.59 percentage points making capability the weakest of the three measured dimensions, scoring below half of its maximum possible index value. This highlights weaknesses in financial management, planning and decision-making, alongside limited preparedness for unexpected financial shocks.

3. The 10.59 percentage-point difference between financial resilience and overall financial health suggests that respondents' preparedness for financial shocks is weaker than their broader financial health performance. This distinction is particularly important because managing everyday financial obligations and maintaining financial stability during unexpected economic disruptions are different challenges.

4. ATM or debit card ownership stands at 44.22% that's approximately 5.8 times pension or retirement savings account ownership, 10.5 times fixed deposit ownership, 18.7 times cryptocurrency ownership. This concentration suggests that financial participation is predominantly oriented towards accessing, storing and transacting with money rather than building long-term wealth and financial protection.

5. Respondents with tertiary education record an average financial health score of 69.27%, compared with 59.55% among respondents without formal education. This represents a 9.72 percentage-point disparity highlighting the importance of ensuring that limited formal education does not become a barrier to effective financial participation and improved financial well-being.

6. Groups exhibiting relatively high capability (more than the average) but poor financial health (way below average) could indicate that financial knowledge alone is insufficient to overcome economic constraints such as irregular income, unemployment or limited financial opportunities. Conversely, groups exhibiting stronger financial health despite weaker capability may benefit from other economic advantages.

7. Financial vulnerability ranges from 76.00% in Taraba to 18.73% in Bayelsa, representing a substantial disparity of 57.27 percentage points. Furthermore, despite Lagos recording an above-benchmark financial health score of 68.48%, 31.35% of its respondents still remain financially fragile or worse. This implies that financial vulnerability is not only unevenly distributed across states but can also persist within comparatively better-performing economies

8. Act Score contributes 22.58 percentage points to overall financial health, nearly twice the contribution of resilience (11.53 percentage points). What this implies is that respondents’ financial health is more heavily supported by their financial decision-making and planning than by their ability to withstand unexpected financial shocks. This is further reflected in the fact that 88.61% of respondents plan how to use their money, yet the emergency fund score stands at only 32.31%, suggesting a disconnect between financial intentions and actual financial preparedness. Consequently, respondents may demonstrate sound financial planning while remaining economically vulnerable to income disruptions, medical emergencies and unforeseen expenses.

---

## 📐 KPI & Metric Definitions

| Metric | Definition |
|---|---|
| **Financial Health** | Index (% of maximum) refleting financial health |
| **Financial Capability** | Index (% of maximum) reflecting money-management skills, planning and decision-making |
| **Financial Resilience** | Index (% of maximum) reflecting emergency fund, shock response and medical resilience |
| **Healthy Segment %** | Share of respondents classified *Healthy* |
| **Fragile or Worse %** | Share classified *Fragile + Vulnerable + Critical* |
| **Own ≥ 1 Product %** | Respondents holding at least one tracked financial product ÷ all respondents |
| **% of all respondents / % of those asked** | Product holders ÷ total sample *versus* ÷ only those asked the product question |
| **pp vs average** | Percentage-point difference between the current selection and the full-sample average |
| **Gap / Spread (pp)** | Difference between the highest- and lowest-performing (or compared) groups on the selected metric |
| **Benchmark** | Full-sample value of the selected metric (e.g. 52.55% for Fragile or Worse) |

---

## 🎨 Design & UX Decisions

- **Green financial-inclusion palette** with a semantic **red → amber → green** segment scale (Critical → Healthy) used consistently across every page.
- **Question-led visual titles.** Every visual carries an analytical question as its subtitle, so the audience knows *what to look for*.
- **Benchmark lines** on all gap charts make above/below comparisons instant.
- **Field parameters** keep the report compact: one chart, many cuts.
- **Narrative layer** (Notable Insights panel) translates analytics into executive language.
- **Consistent KPI card pattern** (value, base and variance vs average).

---

## 📁 Repository Structure

```
📦 EFInA-A2F-2026-Dashboard
 ┣ 📂 dashboard
 ┃ ┣ 📄 EFInA_A2F_2026_Dashboard.pbix
 ┃ ┗ 📄 EFInA_A2F_2026_Dashboard.pdf
 ┣ 📂 screenshots
 ┃ ┣ 🖼 01_executive_overview.png
 ┃ ┣ 🖼 02_access_to_usage.png
 ┃ ┣ 🖼 03_segment_geography.png
 ┃ ┣ 🖼 04_behaviour_resilience.png
 ┃ ┗ 🖼 05_drivers_detail.png
 ┗ 📄 README.md
```

---

## 🚀 How to Use This Dashboard

1. **Clone or download** this repository.
2. Open `EFInA_A2F_2026_Dashboard.pbix` in **Power BI Desktop** (latest version recommended).
3. Navigate using the **top tabs**; use **Reset** to clear filters between views.
4. Use the **slicer dropdowns** (Respondent Groups, Product Groups, Financial Metric, Financial Behaviour) to change the lens of the visuals.
5. On **Drivers & Detail**, click **+** on the decomposition tree to expand the next driver, and scroll the respondent table for record-level validation.

---

## 🧰 Tools & Skills Demonstrated

| Area | Detail |
|---|---|
| **BI & Visualisation** | Power BI Desktop, multi-page navigation, bookmarks, field parameters, conditional formatting, decomposition tree, waterfall, funnel, 100% stacked charts, scatter with reference lines, map visuals |
| **Data Modelling** | Respondent-grain model, segment classification, group dimensions |
| **DAX** | Dynamic KPIs, % of total, variance vs average, benchmark and gap calculations, parameter-driven measures |
| **Analytical Storytelling** | Question-led design, executive insights, recommendation framing |
| **Domain** | Financial inclusion, financial health, capability and resilience |

---

## 👤 About the Author

**M1deTheAnalyst**

[![LinkedIn](https://img.shields.io/badge/LinkedIn-Connect-0077B5?style=for-the-badge&logo=linkedin)](https://www.linkedin.com/in/m1detheanalyst)
[![GitHub](https://img.shields.io/badge/GitHub-Profile-181717?style=for-the-badge&logo=github)](https://github.com/M1deTheAnalyst)
[![X](https://img.shields.io/badge/X-Follow-000000?style=for-the-badge&logo=twitter&logoColor=white)](https://x.com/M1deTheAnalyst)

---

### 🙏 Acknowledgements

Data sourced from the **EFInA Access to Financial Services in Nigeria (A2F) 2026** survey. This is an independent analytical portfolio project and is not an official EFInA publication.

---

⭐ *If you found this project useful, please consider starring the repository.*
