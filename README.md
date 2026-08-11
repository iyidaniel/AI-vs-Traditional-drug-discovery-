# AI vs Traditional Drug Discovery — Comparative Analysis Dashboard

An interactive dashboard comparing AI-assisted and traditional drug discovery pipelines across development timelines, cost, success rates, and investment trends — built from data synthesised across peer-reviewed literature and industry reports (2019–2025).

**[View the live dashboard →](#)** *(https://iyidaniel.github.io/AI-vs-Traditional-drug-discovery-/)*

![Dashboard preview](#) *(add a screenshot of the Overview tab here)*

## Why this project

Drug discovery is one of the clearest test cases for AI's real-world impact in healthcare — it's slow, expensive, and high-failure-rate by nature, which makes it a good place to ask a specific question: where does AI actually move the numbers, and where is the claim overstated? This project pulls together primary literature and industry data to answer that with real figures rather than headlines.

## Key findings

| Metric | Traditional | AI-Assisted |
|---|---|---|
| Timeline (target ID → approval) | 10–15 yrs | 4–6 yrs |
| Total cost per approved drug | $2.80B | $1.60B (43% reduction) |
| Phase I success rate | 52% | 87.5% |
| Failed oncology R&D spend | $50–60B/yr industry-wide | — |

## What's in the dashboard

The dashboard is organised into seven sections:

- **Overview** — headline comparison metrics across timeline, cost, and success rate
- **Timelines** — phase-by-phase development time comparison, from target identification through to approval
- **Cost Analysis** — phase-by-phase cost breakdown and savings, benchmarked against Insilico Medicine's AI-only pipeline
- **Success Rates** — stage-by-stage success rate comparison and improvement
- **Investment** — global AI drug discovery VC funding and market size growth, 2019–2025
- **Case Studies** — landmark AI-discovered drug programmes, including Insilico Medicine's INS018_055 (first AI-generated novel target and molecule to reach clinical trials)
- **Sources** — full literature reference list

## How it was built

- **Data collection:** literature retrieved via the PubMed MCP connector, cross-referenced with industry reports (Grand View Research, MarketsandMarkets) and structured into a 7-sheet Excel workbook (`AI_vs_Traditional_Drug_Discovery.xlsx`) covering timelines, cost, success rates, investment trends, and case studies, each sheet citing its sources with DOIs
- **Dashboard:** built as a standalone HTML/CSS/JavaScript page using [Chart.js](https://www.chartjs.org/) for the charts, rather than a static export — chosen so the comparisons are explorable (tabbed sections, hoverable chart detail) rather than fixed to one view
- **Stack:** HTML, CSS, JavaScript, Chart.js

## Files

- `AI_vs_Traditional_Drug_Discovery_Dashboard.html` — the interactive dashboard
- `AI_vs_Traditional_Drug_Discovery.xlsx` — underlying data, organised by topic, with full source citations per sheet

## Sources

Data is drawn from peer-reviewed journals including *JAMA Network Open*, *Chemical Biology & Drug Design*, and *MDPI Pharmaceutics*, alongside industry reports. Full citations with DOIs are listed in the workbook's Literature Sources sheet and the dashboard's Sources tab.
