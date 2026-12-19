
# 📉 India Hiring Reality Check 2025–26 — Power BI Dashboard

> **More companies than ever — yet India's IT giants stopped adding jobs.**
> A one-page interactive Power BI dashboard on real 2025–26 data: India's company ecosystem is growing fast, but hiring at its five largest IT employers is stalling.

## 🎯 The question

India now has a record number of new startups and Global Capability Centres (GCCs). **Is hiring keeping pace?**

The dashboard sets the two sides next to each other:

| ▲ The ecosystem is growing | ▼ But IT payrolls are not |
|---|---|
| 55,200+ new startups recognised in FY26 (+51.6%) | Top-5 IT net headcount: **+11,278 (FY25) → −6,443 (FY26)** |
| GCCs: 1,285 (FY19) → **2,117** (Mar 2026) | TCS alone: **−23,460** jobs in FY26 |
| Overall white-collar hiring **+5%** in 2026 | IT-sector job postings **flat (0%)** in 2026 |

---

## 📊 Dashboard layout

**Header:** title, story line, and a **company slicer** (TCS / Infosys / HCLTech / Wipro / Tech Mahindra) that filters the IT side.

**KPI cards**
- 🟢 New startups recognised (FY26)
- 🟢 Global Capability Centres (Mar 2026)
- 🔴 Top-5 IT net headcount change (FY26)
- 🔴 Quarters with net job cuts (Apr 2025 – Sep 2026)
- 🔴 IT-sector job postings, 2026 YoY

**Visuals**
1. **New startups / year**: DPIIT recognitions, FY25 vs FY26
2. **GCC count**: FY19 → FY24 → FY26
3. **Overall hiring trend**: Naukri JobSpeak index, Apr 2025 – Nov 2026
4. **Quarterly net hiring (top-5 IT)**: diverging green/red columns
5. **Who hired, who cut**: each company by FY24 / FY25 / FY26 / H1 FY27
6. **Hiring growth by segment, 2026**: Overall, IT, BFSI, Auto, AI/ML (diverging colours, notes in tooltips)

---

## 🔍 Key insights

1. **Record company formation:** 55,200+ startups were recognised in FY26, the highest since Startup India launched in 2016.
2. **GCC boom:** India hosts 2,117 GCCs, ~65% more than in FY19.
3. **IT payrolls shrank:** the top-5 IT firms went from +11,278 (FY25) to −6,443 (FY26). FY24 was −69,167.
4. **TCS led the cuts:** 6,07,979 → 5,84,519 employees (−23,460) in FY26. Wipro (+8,810) and Infosys (+5,016) grew.
5. **Half the quarters were negative:** 3 of the 6 quarters from Apr 2025 to Sep 2026 ended in net cuts. The worst was Jan–Mar 2026 (−7,140).
6. **IT is flat, the market is not:** overall white-collar postings rose ~5% in 2026, while IT stayed at 0%.
7. **AI is the exception:** AI/ML roles in IT grew +19% in 2026. Auto was +12% and BFSI −11% (H1).
8. **Early recovery:** Jul–Sep 2026 brought +13,918 net hires (HCLTech +6,450, Tech Mahindra +5,446). Worth watching, but FY26 is still in the red.

> ⚖️ **Honest framing:** the decline is specific to **IT services**. Overall white-collar hiring grew in 2026. The dashboard shows both so the story isn't overstated.

---

## 🗂️ Data model

| Table | Rows | Description |
|---|---|---|
| `ITQuarterly` | 30 | Net headcount change per company per quarter (Apr 2025 – Sep 2026) |
| `ITAnnual` | 20 | Net change per company for FY24, FY25, FY26, H1 FY27 |
| `Companies` | 5 | Dimension table that filters both IT tables |
| `JobSpeak` | 20 | Monthly Naukri JobSpeak index (Jul 2008 = 1,000) |
| `Sectors` | 5 | 2026 YoY hiring growth by segment, with period notes |
| `Growth` | 5 | DPIIT startup recognitions and GCC counts |

**Sample DAX measures**
```DAX
Quarterly Net Hiring = SUM(ITQuarterly[Net Change])

Quarters With Net Cuts =
COUNTROWS(FILTER(VALUES(ITQuarterly[Quarter]), [Quarterly Net Hiring] < 0))

FY26 Net Hiring = CALCULATE([Annual Net Hiring], ITAnnual[Period] = "FY26")

IT Hiring Growth 2026 =
CALCULATE([Hiring Growth YoY], Sectors[Segment] = "IT / software services")
```

---

## 📚 Data sources

- **Naukri JobSpeak** monthly reports (Info Edge), Apr 2025 – Nov 2026
- **DPIIT / PIB**: startup recognition, FY25 (36,400+) and FY26 (55,200+)
- **Nasscom-Zinnov**: GCC landscape reports
- **Company quarterly fact sheets**: TCS, Infosys, HCLTech, Wipro, Tech Mahindra, via Business Today, IANS, Angel One, Zee Business

**Notes**
- Quarterly figures are net changes as reported by each company. Tech Mahindra's Q1 values come from press calculations.
- Published FY26 totals range from −6,981 to −7,389 because of restatements. This project uses the sum of reported quarters (−6,443).
- Indian fiscal year: FY26 = Apr 2025 – Mar 2026.

---

## 🚀 How to open

1. Download `India_Hiring_Reality_Check_2025-26.pbit`
2. Open it in **Power BI Desktop**. The data is embedded, so there is no connection to set up.
3. **File → Save As** to get a `.pbix`

The raw CSVs and `build_pbit.py` (the script that generates the template) are in `/data`.

---

## 🧠 What I learned

- Building a dataset by hand from scattered official reports
- Reconciling numbers from different sources that don't match
- Handling fiscal year vs calendar year correctly
- Diverging conditional formatting for gain/loss storytelling
- Designing one page that makes a single, clear argument without overstating it

⭐ If you found this useful, consider starring the repo!
