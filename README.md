# RxMen – Data Analyst Assignment

Full funnel analysis for a D2C healthcare startup. The pipeline goes from raw lead URLs and ad spend data all the way to a clean funnel report broken down by channel, campaign, and ad.

---

## What this does

Takes 5 messy raw files and builds a complete marketing funnel:

```
Lead → Consultation Booked → Consultation Completed → Payment Success
```

Broken down by:
- Source / Channel (Google vs Meta)
- Campaign
- Ad name (Meta only, since Google data is campaign-level)

---

## Files in this repo

```
├── rxmen_analysis.ipynb       # main notebook — run this
├── rxmen_funnel_report.xlsx   # final output report (5 sheets)
├── leads.xlsx                 # raw leads data (10,000 rows)
├── consultations.csv          # consultation records
├── payments.csv               # payment records
├── google_ads.csv             # Google campaign-level spend
├── meta_ads.csv               # Meta ad-level spend
└── README.md
```

---

## How to run

**1. Clone the repo**
```bash
git clone https://github.com/yourusername/rxmen-funnel-analysis.git
cd rxmen-funnel-analysis
```

**2. Install dependencies**
```bash
pip install pandas numpy matplotlib openpyxl
```

**3. Open the notebook**
```bash
jupyter notebook rxmen_analysis.ipynb
```

**4. Run all cells top to bottom**

The Excel report `rxmen_funnel_report.xlsx` gets generated automatically in the same folder.

---

## What's inside the notebook

| Section | Description |
|---|---|
| 1. Load Raw Data | Reads all 5 files |
| 2. Parse URLs | Extracts UTM params from lead URLs using `urllib.parse` |
| 3. Clean & Standardise | Fixes corrupt names, unifies sources, fills missing values |
| 4. Clean Ads Spend | Preps Google and Meta spend data for merging |
| 5. Build Funnel | Tags each user across all 4 funnel stages |
| 6. Overall Funnel Chart | Horizontal bar chart with stage-wise conversion rates |
| 7. By Channel | Funnel + revenue breakdown for Google vs Meta |
| 8. By Campaign | Full table with spend, CPL, and conversion % per campaign |
| 9. Meta Ad Level | Ad-level breakdown (only possible for Meta) |
| 10. Conversion Heatmap | Heatmap of conversion rates at each stage per campaign |
| 11. Export to Excel | Writes the 5-sheet report |
| 12. Key Insights | Printed summary — best campaign, best ad, data issues fixed |

---

## Excel Report — Sheet breakdown

| Sheet | What's in it |
|---|---|
| Overall Funnel | High-level stage counts and conversion rates |
| By Channel | Google vs Meta comparison |
| By Campaign | Campaign-level funnel with spend and CPL |
| Meta – By Ad | Ad-level funnel for Meta campaigns |
| Cleaned Leads | Full cleaned leads table with all UTM fields |

---

## Data Cleaning — what was fixed

- **Corrupt campaign name prefixes** — some URLs had garbled characters like `%Test_CBO...` or unicode junk at the start. Stripped them and mapped to the correct campaign name.
- **Split Meta sources** — leads came in as `utm_source=ig` or `utm_source=fb`. Both unified to `meta`.
- **Percent-encoded URLs** — campaign names like `%2726` decoded to `'26` using `urllib.parse.unquote`.
- **Missing UTM params** — rows with no campaign or ad name filled with `unknown` so they still count in the funnel.
- **No duplicates** — confirmed zero duplicate `user_id` entries across all files.
- **No orphan records** — every `user_id` in consultations and payments exists in leads.

---

## Key findings

- **10,000 leads** total across Google and Meta
- Google drives more leads in volume; Meta has more granular ad-level data
- A small number of leads convert all the way to payment — typical for D2C healthcare
- Best performing campaigns and ads are visible in the `By Campaign` and `Meta – By Ad` sheets

---

## Dependencies

```
pandas
numpy
matplotlib
openpyxl
urllib (standard library)
```

---

## Notes

- Google Ads data in `google_ads.csv` has 2 header rows — skipped during import with `skiprows=2`
- Meta spend is at ad level; Google spend is at campaign level only
- Revenue figures are in INR
