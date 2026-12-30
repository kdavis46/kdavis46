# Karl Davis, MBA

**Applied AI · Business Intelligence · Workflow Automation · Cybersecurity**

I’m a business intelligence consultant and AI evaluator with an MBA and CompTIA Security+ certification. I integrate AI into business workflows and check model responses for factual errors and gaps in reasoning.

I build dashboards with SQL and Power BI to help finance and operations teams track revenue, costs and risk. I also built Zayis Lead Finder, an n8n workflow that ranks sales prospects across 34 communities.

As a district manager, I owned the P&L for three 24-hour restaurants with about $3M in annual sales. In one fiscal period, my team grew sales by **19.1%** and value profit by **226.5%** year over year.

## Start Here

| Project | What I found or built |
| --- | --- |
| [Credit Union Portfolio Review](https://github.com/kdavis46/mock-credit-union-bi-dashboard) | Of 232 records flagged in Power BI, only 58 were delinquent in the source data. |
| [Zayis Lead Funnel](https://github.com/kdavis46/zayis-lead-finder) | I built an n8n workflow to rank local leads. The demo narrows five listings to two prospects. |
| [Ellie Receptionist](https://github.com/kdavis46/ellie-receptionist) | Ellie uses scripted answers for service questions and directs customers to support for order lookups. |
| [Waitlist Automation](https://github.com/kdavis46/n8n-waitlist-automation) | I tested an n8n workflow that records Google Forms signups in Sheets and sends confirmations through Gmail. |
| [Identity and Access Governance](https://github.com/kdavis46/iam-access-governance) | I designed a role transfer that removes a developer’s write access before granting release approval rights. |
| [Payment Fraud Detection](https://github.com/kdavis46/financial-fraud-detection-analytics) | Rapid payment alerts caught 58 fraud cases worth $4,650. Amount spikes revealed 24 worth $21,748. |

[Cybersecurity and Risk](#cybersecurity-and-risk) · [Dashboards and Business Intelligence](#dashboards-and-business-intelligence) · [Automation and Business Analysis](#automation-and-business-analysis)

## Cybersecurity and Risk

**[Log4j Vulnerability Review and Ransomware Recovery](https://github.com/kdavis46/log4j-remediation-and-recovery)**<br>
I used a CISA advisory to identify systems that needed review and document how owners could verify a patch. In a separate lab, I used Python to attempt file recovery.<br>
[Remediation tracker](https://github.com/kdavis46/log4j-remediation-and-recovery/blob/main/remediation-tracker.csv) · [Handoff checklist](https://github.com/kdavis46/log4j-remediation-and-recovery/blob/main/handoff.md)

**[Identity and Access Governance](https://github.com/kdavis46/iam-access-governance)**<br>
I mapped HR events to application permissions and proposed six tests for transfers, departures and failed updates.<br>
[Rollout plan](https://github.com/kdavis46/iam-access-governance/blob/main/implementation.md) · [Access tests](https://github.com/kdavis46/iam-access-governance/blob/main/access-tests.csv)

**[Payment Fraud Detection and Alert Review](https://github.com/kdavis46/financial-fraud-detection-analytics)**<br>
I tested two rules on 12,515 payments using PostgreSQL and Python. In one sequence, both rules missed two fraudulent payments before the first alert flagged a legitimate purchase.<br>
[Six-payment investigation](https://github.com/kdavis46/financial-fraud-detection-analytics#a-false-alarm-worth-investigating) · [Dashboard](https://github.com/kdavis46/financial-fraud-detection-analytics/blob/main/reports/dashboard.svg)

## Dashboards and Business Intelligence

**[Walmart Sales Analysis](https://github.com/kdavis46/Walmart-Sales-Analysis)**<br>
Across 45 stores, average weekly sales were 7.8% higher in holiday weeks. At Store 35, one week’s sales exceeded the prior four-week average by 119%.<br>
[Dashboard](https://github.com/kdavis46/Walmart-Sales-Analysis/blob/main/Walmart_Sales_Project/images/Walmart_Sales_dashboard.pdf) · [Rolling averages in SQL](https://github.com/kdavis46/Walmart-Sales-Analysis/blob/main/Walmart_Sales_Project/sql/04_demand_spikes.sql)

**[School Attendance and Engagement](https://github.com/kdavis46/ImaginED-attendance-analytics)**<br>
I compared 897 attendance records across nine schools. Hapeville had the most absences, with 60 in 107 records. I recommended reviewing its schedule first.<br>
[Power BI report](https://github.com/kdavis46/ImaginED-attendance-analytics/blob/main/dashboard/ImaginED%20Dashboard.pdf) · [SQL analysis](https://github.com/kdavis46/ImaginED-attendance-analytics/blob/main/sql/analysis_queries.sql)

**[Workforce Readiness Dashboard](https://github.com/kdavis46/kitt-labs-workforce-readiness-dashboard)**<br>
Three of six milestones were in progress. The report tracks certification and partnerships ahead of the next apprenticeship intake.<br>
[Workforce report](https://github.com/kdavis46/kitt-labs-workforce-readiness-dashboard/blob/main/dashboard/Workforce_readiness_dashboard.pdf)

**[Credit Union Portfolio Review](https://github.com/kdavis46/mock-credit-union-bi-dashboard)**<br>
I reconciled 1,000 loan records in PostgreSQL. Relying on the dashboard flag alone would have missed 106 of the 164 delinquent records.<br>
[Findings](https://github.com/kdavis46/mock-credit-union-bi-dashboard/blob/main/documentation/findings_and_recommendations.md) · [SQL checks](https://github.com/kdavis46/mock-credit-union-bi-dashboard/blob/main/sql/risk_review.sql) · [Power BI report](https://github.com/kdavis46/mock-credit-union-bi-dashboard/blob/main/dashboard/mock_credit_union_dashboard.pdf)

## Automation and Business Analysis

**[Zayis Lead Finder](https://github.com/kdavis46/zayis-lead-finder)**<br>
This n8n workflow plans searches across 34 communities and 21 industries. JavaScript checks locations, removes duplicates and ranks prospects for review in Google Sheets.<br>
[n8n workflow](https://github.com/kdavis46/zayis-lead-finder/blob/main/Zayis_Lead_Finder_n8n.json) · [Offline demo](https://github.com/kdavis46/zayis-lead-finder/blob/main/demo.cjs)

**[KarithruAI](https://github.com/kdavis46/karithru-agentic-system)**<br>
This Python prototype checks customer status, stock and order value to decide which orders can proceed automatically and which need human review.<br>
[Decision rules](https://github.com/kdavis46/karithru-agentic-system/blob/main/decision_engine.py) · [11 tests](https://github.com/kdavis46/karithru-agentic-system/blob/main/tests/test_decision_engine.py)

**[Ellie Receptionist](https://github.com/kdavis46/ellie-receptionist)**<br>
The JavaScript demo uses six sample FAQs to show how Ellie handles pricing questions, uncertain matches and support requests.<br>
[Local demo](https://github.com/kdavis46/ellie-receptionist/blob/main/demo.js) · [Live assistant on Zayis.org](https://www.zayis.org/)

**[Waitlist Automation](https://github.com/kdavis46/n8n-waitlist-automation)**<br>
The offline demo prepares a confirmation draft, skips a duplicate signup and flags a missing email address.<br>
[Sample n8n workflow](https://github.com/kdavis46/n8n-waitlist-automation/blob/main/waitlist-demo.json)

**[Employee Recognition](https://github.com/kdavis46/spec-driven-feature-design-template)**<br>
I translated a request for peer recognition into rules for posting, moderation and duplicate submissions.<br>
[Feature specification](https://github.com/kdavis46/spec-driven-feature-design-template/blob/master/SPECIFICATION.md) · [Acceptance scenarios](https://github.com/kdavis46/spec-driven-feature-design-template/blob/master/TEST_CASES.md)

**[Automation Savings Calculator](https://github.com/kdavis46/zayis-business-tools)**<br>
The calculator separates hours freed from cash savings. In the example, saving six minutes on 100 monthly tasks frees 10 hours.<br>
[Calculator source](https://github.com/kdavis46/zayis-business-tools/blob/main/calculator.html)

**Credentials** · MBA, Albany State University · Google Data Analytics · HackerRank SQL (Advanced) · [CompTIA Security+](https://www.credly.com/badges/1c4f1a03-b5a0-4bc4-8b2b-262025c69d64/public_url)
