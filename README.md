Project Overview

This project simulates a real-world SaaS product analytics environment using SQL and Power BI.

The goal was to build an executive-level dashboard that provides insights into:

Revenue Growth (MoM)

Monthly Active Users

ARPU & Churn Rate

Subscription Performance

Geographic Revenue Distribution

Device & Genre Engagement

Fraud Detection & Revenue Leakage
Project Overview

This project simulates a real-world SaaS product analytics environment using SQL and Power BI.

The goal was to build an executive-level dashboard that provides insights into:

Revenue Growth (MoM)

Monthly Active Users

ARPU & Churn Rate

Subscription Performance

Geographic Revenue Distribution

Device & Genre Engagement

Fraud Detection & Revenue Leakage
Tech Stack

SQL Server (Data Modeling & Aggregation)

Power BI (DAX, Time Intelligence, Dashboard Design)

Custom Date Dimension (Time Intelligence)

Advanced DAX (MoM Growth, Fraud Flagging, Revenue Leakage)

📈 Key Metrics Implemented
Revenue Analytics

Total Revenue

Previous Month Revenue

MoM Growth %

ARPU

User Analytics

Monthly Active Users

Churn Rate %

Subscription Split
Fraud Intelligence

Device Count per Account

Distinct IP Count

Total Logins

Fraud Flag (Multi-device/IP detection)

Estimated Revenue Leakage

📊 Dashboard Pages
1️⃣ Executive Overview

High-level KPIs with trend analysis and business insights.

2️⃣ Fraud Intelligence Deep Dive

Account-level analysis identifying suspicious multi-device and multi-IP usage.

Business Impact Simulation

The dashboard identified:

Accounts with multi-device misuse

Potential revenue leakage due to account sharing

Subscription distribution patterns

Engagement trends across devices and genres

📂 Data Model

Fact Tables:

Payments

Login_Activity

Feature_Usage

Dimension Tables:

Users

DateTable

Relationships built using account_id and user_id.
