# Customer Retention & Service Response Time Analytics

A Power BI analytics solution that uncovers how call-center wait times and service responsiveness shape customer satisfaction and retention — turning raw operational data into actionable customer-experience and marketing insights.

![Power BI](https://img.shields.io/badge/Power%20BI-F2C811?style=flat&logo=powerbi&logoColor=black)
![DAX](https://img.shields.io/badge/DAX-2E5EAA?style=flat)
![Status](https://img.shields.io/badge/status-complete-27AE60?style=flat)

---

## Table of Contents

- [Overview](#overview)
- [Business Problem](#business-problem)
- [Dataset](#dataset)
- [Tech Stack](#tech-stack)
- [Report Structure](#report-structure)
- [Data Cleaning & Transformation](#data-cleaning--transformation)
- [Key Insights](#key-insights)
- [Screenshots](#screenshots)
- [How to Use](#how-to-use)
- [Future Improvements](#future-improvements)

---

## Overview

This is an end-to-end Power BI dashboard built to answer one question for a telecom call center: *does how fast and how well we respond to customers actually move the needle on satisfaction and retention — and if so, where should we act first?*

The report is built as a 4-page interactive dashboard that moves from a high-level executive summary down to root-cause analysis by topic, time of day, and individual agent — so the same file works both as a management-facing scorecard and an operational triage tool.

## Business Problem

A call-center manager needs transparency into:
- How long customers actually wait before being answered, versus the internal SLA target
- How many customers hang up before being helped (abandonment)
- Whether issues get resolved, and whether resolution actually improves satisfaction
- Which agents, topics, and time windows are driving poor outcomes

The goal was to turn this into a numeric, result-oriented story — not just "here are some charts," but a dashboard that can state, in hard numbers, whether service responsiveness is improving and what's driving the gap.

## Dataset

**Source:** PwC Switzerland "Call Center Dataset" (public, widely used for Power BI case studies)
**File:** `01 Call-Center-Dataset.xlsx` — 5,000 call records, Q1 2021 (Jan–Mar)
**Fields:** Call Id, Agent, Date, Time, Topic, Answered (Y/N), Resolved, Speed of Answer (sec), Avg Talk Duration, Satisfaction Rating

Public mirror: [`globalsmile/Call-Center-Analysis`](https://github.com/globalsmile/Call-Center-Analysis)

## Tech Stack

| Tool | Purpose |
|---|---|
| **Power BI Desktop** | Data modeling, DAX measures, report design |
| **Power Query** | Data cleaning & transformation |
| **DAX** | KPI, trend, and ranking measures |
| **Excel (.xlsx)** | Source data format |

## Report Structure

| Page | Focus |
|---|---|
| **1. Executive Summary** | Headline KPIs (Avg Speed of Answer, Abandonment Rate, Resolution Rate, Satisfaction), wait-time trend vs. target, and a Baseline → Current → % Change impact snapshot |
| **2. Abandonment & Wait-Time Deep Dive** | Root-cause breakdown by topic, time bucket, and wait-time distribution, plus a drill-through table of abandoned calls |
| **3. Agent Performance** | Agent quadrant (volume vs. talk duration), top/bottom performers, and a full agent scorecard matrix |
| **4. Topic & Resolution Analysis** | Call volume and resolution rate by topic, satisfaction vs. resolution outcome, and a topic-level KPI strip |

## Data Cleaning & Transformation

Performed in Power Query prior to modeling:
- Fixed data types (Call Id → Text, Speed of Answer → Decimal, Satisfaction → Whole Number, etc.)
- Trimmed/cleaned text fields and standardized Y/N casing in `Answered` and `Resolved`
- Preserved blanks (not zeros) in `Speed of Answer` and `Talk Duration` for abandoned calls, so averages aren't artificially deflated
- Removed duplicate Call Ids and blank rows
- Built a `Time Bucket` column (Morning/Afternoon/Evening) for time-of-day analysis
- Created and marked a dedicated **Date dimension table** for accurate time-intelligence DAX (`DATEADD`, period-over-period comparisons)

## Key Insights

- **Wait time hasn't improved, and the cause is center-wide, not isolated.** Average speed of answer is 68.05 sec — 127% above the 30-sec target — with a flat-to-worse quarterly trend (67.22 → 67.83 sec). Every topic and every agent clusters around this same high average, ruling out a single bottleneck and pointing to a structural capacity shortfall.
- **Abandonment is severe and consistent across the day, ruling out a scheduling fix.** ~19% of all 5,000 calls are abandoned, running 3–4x the 5% target in every time bucket — there's no quiet period to redistribute staff into.
- **Resolution is already strong, but it isn't what's driving satisfaction — wait time is.** Resolution sits at ~90% and is flat across topics, yet satisfaction is nearly identical for resolved and unresolved calls. Reducing wait time is the higher-leverage fix.

## Screenshots

| Page 1 — Executive Summary | Page 2 — Abandonment & Wait-Time Deep Dive |
|---|---|
| ![Executive Summary](images/Call_Centre_page-0001.jpg) | ![Abandonment Deep Dive](images/Call_Centre_page-0002.jpg) |
 
| Page 3 — Agent Performance | Page 4 — Topic & Resolution Analysis |
|---|---|
| ![Agent Performance](images/Call_Centre_page-0003.jpg) | ![Topic & Resolution](images/Call_Centre_page-0004.jpg) |

## How to Use

1. Clone this repo.
2. Download the dataset (see [Dataset](#dataset)) and place it in `/data`.
3. Open `EngageIQ.pbix` in Power BI Desktop.
4. If prompted, repoint the data source to your local `/data` folder (**Transform Data → Data Source Settings**).
5. Refresh the data model.

## Future Improvements

- Add a rolling 4-week moving average to the wait-time trend line to smooth day-to-day noise
- Align the resolution-rate denominator used in the Page 4 KPI strip with the one used in the stacked bar chart, so both report the same basis (resolved/answered vs. resolved/total)
- Incorporate a real staffing/roster dataset to test whether abandonment correlates with agent headcount per shift
- Publish to Power BI Service with a scheduled refresh once a live data source is available

## License
 
This project is released under the terms in [`LICENSE`](LICENSE).

---

Built by **Bhavin** — a Business Intelligence project exploring how operational responsiveness (wait time) shapes customer experience and retention. Feedback and connections welcome.
