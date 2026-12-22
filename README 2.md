# India Mobility, NRI & Personal Tax Workpapers (FY 2025-26 / AY 2026-27)

I built this workbook to show how I actually approach Indian personal tax and cross-border mobility files—not just the theory, but the day-count checks, reconciliation habits, and post-filing follow-through that keep returns clean.

Over the last three years at Sri Ramajayam Consultancy, I filed 100+ personal income tax returns (including salary, rental income, and capital gains), handled NRI/returning-Indian situations, and replied to ITR notices and AIS mismatches. This repository turns that workflow into a clean, reviewable Excel package.

> **Note:** Every taxpayer name, figure, exchange rate, and notice case in this file is **100% fictional/mock data**. Nothing here comes from real client records, and it is meant strictly as a technical portfolio sample.

---

## What's Inside `India_NRI_Mobility_Tax_Workpapers.xlsx`

1. **`1_Residency_FEMA` — Residency & FEMA Determination**
   - Breaks down physical presence year by year instead of hiding totals in one cell.
   - Uses Excel logic (`IF`, `AND`, `OR`) to test **Section 6(1)** (`182-day`, `60+365`, and `120+365` citizen/PIO rules) and **Section 6(6)** to output `ROR`, `RNOR`, or `NR`.
   - Flags **FEMA status (`PRII` vs. `PROI`)** alongside Income Tax status, with a short reviewer note on why the two diverge for a returning Indian.

2. **`2_Returning_Indian_Tax` — AY 2026-27 Tax Computation (New Regime u/s 115BAC)**
   - Works through a mid-year returning Indian (`RNOR`) earning Indian salary, Bengaluru flat rental income, bank interest, and listed equity capital gains (`STCG u/s 111A @ 20%`, `LTCG u/s 112A @ 12.5%` above ₹1.25 lakh).
   - Links directly to Tab 1 and ends with an independent recalculation check showing a **`₹0.00` variance**.
   - Includes a bar chart visualizing the taxable income mix.

3. **`3_DTAA_Form67_FTC` — Cross-Border DTAA & Form 67 (FTC) Model**
   - Models a separate illustrative **ROR** case under the India–US DTAA applying **Rule 128** (credit capped at the lower of foreign tax paid or Indian tax attributable, converted using prescribed **SBI TT Buying Rates**).
   - Tracks lapsed excess credit, includes a practical Form 67 filing checklist tying back to Schedules FSI and TR, and visualizes the Rule 128 FTC cap.

4. **`4_Notices_LabourCodes` — Notice Resolution Log & Labour Codes Checklist**
   - Documents realistic handling steps for `Sec 143(1)` TDS mismatches, AIS equity queries, and `Sec 139(9)` defective-return notices.
   - Adds a compact Labour Codes / International Worker social security checklist (Code on Wages 50% rule, EPF/SSA CoC checks, gratuity, and leave encashment).

---

## Author
**Vishwa Muthuraman**  
Tax & Accounting Analyst | ACCA Part-Qualified (9/13) | CA Intermediate (Group I)  
Chennai, India (Open to relocating to Bengaluru)  
- Other Tax Portfolio: [uk-tax-workpapers](https://github.com/vishwam29-dot/uk-tax-workpapers)
