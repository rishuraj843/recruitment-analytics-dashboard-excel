# Recruitment Analytics Dashboard (Excel)

An end-to-end recruitment analytics project built in Microsoft Excel: raw candidate data is cleaned with Power Query, modelled with PivotTables and KPI formulas, and presented in an interactive dashboard with slicers and a timeline.

The dataset covers **10,000 candidate applications** (Jan 2025 to Jul 2026) across 5 departments, 7 locations, 7 hiring sources and 8 recruiters.

> **Data note:** the dataset is **synthetic** and was created for portfolio purposes. Names, IDs and figures do not represent real people or a real organisation.

![Recruitment Analytics Dashboard: KPI cards, hiring funnel, monthly trend, source and recruiter performance](https://github.com/user-attachments/assets/9e71f227-6f9a-4f67-b43e-9fe2243a6fc3)

---

## What the dashboard answers

- How many candidates move through each stage of the hiring funnel, and where do we lose them?
- Which hiring sources deliver joiners at the lowest cost?
- How fast do we hire (application to offer) and how long do selected candidates take to join?
- How do recruiters, departments, experience bands and job families compare?

Every visual responds to the slicers (Department, Location, Experience Band, Hiring Source, Status, Offer Accepted) and to the Application Date timeline.

---

## Headline results (all data, no filters)

| Metric | Value |
|---|---|
| Applications | 10,000 |
| Screened | 8,680 (86.8%) |
| Reached HR interview | 6,797 (68.0%) |
| Offers released | 5,992 (59.9%) |
| Offers accepted | 3,945 (65.8% of offers) |
| Joined | 1,953 (49.5% of accepted) |
| Average time to hire (application to offer) | 15 days |
| Average time to join (offer to joining) | 45 days |
| Cost per hire | ₹32,149 |

**Full funnel:** 10,000 applied → 8,680 screened → 7,980 L1 → 7,330 L2 → 6,797 HR → 5,992 offered → 3,945 accepted → 1,953 joined.

---

## Key insights

1. **Offer-to-join drop-off is the biggest leak.** Only 49.5% of candidates who accept an offer actually join. In a real organisation this would be the first area to investigate (counter-offers, long notice periods, pre-joining engagement).
2. **Long joining timelines.** 748 of 1,953 joiners (38%) took more than 60 days from offer to joining, which lines up with the offer-to-join drop-off.
3. **Cost per hire varies by source even though cost per application is similar.** Consultancy is the most expensive source at about ₹35,400 per hire and has the lowest join rate (17.9%). Careers page (₹29,600) and Referral (₹29,700) are the cheapest, with the highest join rates (21.4% and 20.8%).
4. **Offer acceptance is consistent across sources** (about 64% to 68%), so the cost difference comes from conversion earlier in the funnel, not from offer acceptance.
5. **Recruiter output ranges from 201 to 264 joins.** Recruiter 2 has the lowest join rate (17.2%) and would be the first candidate for a pipeline review.

---

## How it is built

### 1. Data cleaning (Power Query)
Source: `Raw Data` sheet → cleaned output: `Standardized` table.
- Standardised department names (`Engg`, `Analytic`, `HR Dept`, `Human Resources` → `Engineering`, `Analytics`, `HR`)
- Trimmed and proper-cased text, set data types, removed duplicate Candidate IDs
- Fresher rule: candidates with 0 years of experience are marked `Fresher` with current CTC 0. Records where the company field said "Fresher" but experience was above 0 keep their experience and CTC, and the company is set to `Not Specified`
- `Offer_Accepted` kept as `Yes` or blank (declined offers are identified by `Status = Offer Rejected`)

### 2. Calculated columns (in the `Standardized` table)
Age group, experience band, salary hike %, salary hike band, offer gap, stage-to-stage durations (time to screen, L1, L2, HR, offer), total time to hire, time to join, joining delay category, interview score band, candidate quality, and join/offer flags. Duration columns return blank when a stage was not reached.

### 3. Model (`KPI_Calculations` and `Pivot_Tables` sheets)
- **Column C on KPI_Calculations** calculates every KPI on the full dataset and ignores slicers (a fixed reference).
- **Columns F to N** read the PivotTables with `GETPIVOTDATA`. These follow the slicers and timeline and feed the dashboard tiles. With no filters applied, both blocks match exactly.
- A metric definitions table sits on the same sheet.

### 4. Dashboard (`Dashboard` sheet)
KPI cards, recruitment funnel, monthly hiring trend, source performance table, joining by department, time to hire by department, offer acceptance rate by source, experience band hires, recruiter performance, offers vs joins trend, joining delay analysis and job family hires.

---

## KPI definitions

| KPI | Definition |
|---|---|
| Total Applications | Candidate records (one per Candidate_ID) |
| Screened | Candidates with a Screening_Date |
| Interviews Conducted | Candidates with an HR_Date (reached the final HR round) |
| Offers Released | Candidates with an Offer_Date |
| Offer Accepted | Candidates with Offer_Accepted = Yes |
| Joined | Candidates with a Joining_Date (Status = Joined) |
| Offer Acceptance Rate | Accepted ÷ Offers Released |
| Joining Rate | Joined ÷ Accepted |
| Join Rate (source and recruiter tables) | Joined ÷ Applications |
| Average Time to Hire | Offer_Date − Application_Date, candidates with an offer |
| Average Time to Join | Joining_Date − Offer_Date, joined candidates |
| Cost Per Hire | Total Source_Cost of all applications ÷ Joined |

A blank stage date means the candidate did not reach that stage. Stage drop-off for rejected and in-process candidates was generated by rule as part of the synthetic data (for example, skill or experience mismatch rejections stop at the application or screening stage, and low-score rejections stop after L1 or L2).

Full column list: [docs/DATA_DICTIONARY.md](docs/DATA_DICTIONARY.md)

---

## What I fixed along the way

Reviewing the first version taught me more than building it. The main corrections:

- **Cost per hire was really cost per application.** My first formula averaged source cost across all applicants (about ₹6,300). Cost per hire is total sourcing cost divided by joiners, which gives ₹32,149.
- **Two charts were misleading.** The Offers vs Joins trend was a stacked line chart, so the Joins line sat on top of Offers and looked bigger than it was. The Offer Acceptance chart had its axis capped at 45%, so every bar hit the ceiling.
- **Some visuals ignored the filters.** One pivot was not connected to any slicer, and the source table broke with #REF! when a source was filtered out. Every visual now follows the slicers and timeline.
- **Conversion percentages broke under filters.** They divided filtered pivot values by unfiltered totals. Both sides now come from the pivots.
- **A cleaning rule overwrote real data.** Candidates whose company field said "Fresher" had their experience set to 0, even when they had years of experience. Experience is now trusted, and only 0 years counts as a fresher.

## Tools and skills

- Microsoft Excel: Power Query, PivotTables, PivotCharts, slicers and timeline, structured table references, GETPIVOTDATA, dynamic array formulas, conditional formatting
- Recruitment metrics: funnel conversion, time to hire, time to join, offer acceptance, cost per hire, source and recruiter effectiveness

## How to use

1. Download `Recruitment_Analytics_Dashboard.xlsx` (GitHub cannot preview Excel files in the browser).
2. Open it in **Excel for Microsoft 365 or Excel 2021 or later**. Some dashboard tables use dynamic array (spill) formulas that older versions do not support.
3. If prompted, enable content. Use the slicers and the timeline on the left of the Dashboard sheet to filter.
4. To clear filters, use the clear-filter icon on each slicer and the timeline.

## Repository structure

```
├── Recruitment_Analytics_Dashboard.xlsx
├── README.md
└── docs/
    └── DATA_DICTIONARY.md
```

## Author

**Rishu Raj**, HR professional (people operations, recruitment, payroll) building HR analytics skills.
