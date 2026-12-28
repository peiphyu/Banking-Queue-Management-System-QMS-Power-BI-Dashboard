# Banking-Queue-Management-System-QMS-Power-BI-Dashboard
## Project Overview
The Banking Queue Management System (QMS) Dashboard is an interactive Power BI solution designed to monitor and evaluate banking branch operations, customer waiting time, service efficiency, and Service Level Agreement (SLA) compliance.

The dashboard provides actionable insights into branch performance, waiting times, service durations, customer behavior, and operational bottlenecks. It enables management to identify underperforming branches, evaluate service quality, and make data-driven decisions to improve operational efficiency and customer experience.

## Objectives
 ##### • Monitor banking branch performance across regions and individual branches.
 ##### • Analyze customer queue patterns and booking channel preferences.
 ##### • Evaluate waiting times and service efficiency.
 ##### • Track SLA compliance at branch, service, and teller levels.
 ##### • Identify top-performing and underperforming branches.
 ##### • Provide management with actionable operational insights.
 ##### • Implement Dynamic Row-Level Security (RLS) to ensure secure, role-based data access.

## Dataset Overview
Dataset: Banking Queue Management System (Demo Dataset)

Period: January 2026 – December 2026

Coverage: 300+ banking branches

#### Key Data Fields:
###### Ticket ID
###### Booking Date & Time
###### Called Date & Time
###### Service Completion Date & Time
###### Branch ID and Branch Name
###### Region
###### Counter and Teller
###### Service Type
###### Customer Segment
###### Booking Channel
###### Ticket Status
###### Waiting Time
###### Serving Time
###### SLA Status

## Queue Management System (QMS) Power BI Dashboard
<a href="https://github.com/peiphyu/Banking-Queue-Management-System-QMS-Power-BI-Dashboard/blob/main/QMS_Dashboard.pbix"> View Dashboard </a>

## Key Performance Indicators (KPIs)

#### KPI :  Business Purpose
##### Total Tickets : Monitor overall customer demand and service volume
##### Tickets by Booking Channel : Understand customer booking preferences
##### Maximum Waiting Time : Identify extreme customer waiting experiences
##### Maximum Serving Time : Identify unusually long service durations
##### SLA Meet Branch Count : Monitor branches achieving SLA target
##### SLA Not Meet Branch Count : Identify branches requiring improvement
##### SLA Achievement % : Evaluate overall service compliance
##### Monthly Ticket Trend : Monitor changes in customer demand
##### Tickets by Customer Segment : Understand customer segment distribution
##### Ticket-Level Details : Investigate individual service transactions

## Key Business Questions & Insights
##### ❓Business Question : How many tickets were served across all branches?
##### 🔎 Key Finding : Approximately 60K tickets were served in 2026.

##### ❓Business Question : What was the maximum customer waiting time?
##### 🔎 Key Finding : 45 minutes.

##### ❓Business Question : Did all branches meet their SLA targets?
##### 🔎 Key Finding : No. Approximately half of the branches achieved their SLA targets.

##### ❓Business Question : How many branches failed to meet SLA?
##### 🔎 Key Finding : 320 branches were identified as not meeting their SLA targets.

##### ❓Business Question : Which booking channel was most popular?
##### 🔎 Key Finding : Walk-in.

##### ❓Business Question : Which banking service had the highest demand?
##### 🔎 Key Finding : Cash Deposit, followed by Cash Withdrawal.

##### ❓Business Question : Which region demonstrated the strongest performance?
##### 🔎 Key Finding : Yangon Region.

##### ❓Business Question : Which customer segment generated the most tickets?
##### 🔎 Key Finding : Mass Retail.

##### ❓Business Question : Which branches performed best and worst?
##### 🔎 Key Finding : Top 10 and Bottom 10 branches are available for comparison in the dashboard.

## Management Value: 
These insights help management identify service bottlenecks, prioritize underperforming branches, and develop targeted operational improvement strategies.

## Row-Level Security (RLS)
Implemented Dynamic Row-Level Security to provide secure and role-based access to banking operational data.

### User Role - Data Access 
##### Branch Manager - Respective branch data only
##### Regional Manager - All branches within the assigned region
##### Admin & Executive - Access to all authorized branch data

#### Implementation: Dynamic RLS using USERPRINCIPALNAME() and user-to-branch/region mapping tables.
##### This approach enables centralized security management without creating separate reports for different management levels.

### Technical Process & Methodology
##### Data Import: Imported raw QMS data into Power BI.
##### Data Quality Assessment: Identified missing values, duplicate records, and data inconsistencies.
##### Data Transformation: Cleaned, standardized, and transformed data using Power Query.
##### Data Modelling: Developed a structured data model using fact and dimension tables.
##### DAX Development: Created measures for ticket volume, waiting time, serving time, SLA performance, and branch rankings.
##### Dashboard Development: Designed interactive dashboards with slicers, and detailed operational analysis.
##### Security Implementation: Configured Dynamic RLS for Branch Managers, Regional Managers, Admins, and Executives.
##### Validation: Tested KPI calculations, filtering behavior, and role-based data access.

## Tools & Technologies
##### Microsoft Power BI
##### Power Query (ETL)
##### DAX (Data Analysis Expressions)
##### Data Modelling (Star Schema)
##### Dynamic Row-Level Security (RLS)
##### Microsoft Excel

## Project Conclusion

This project demonstrates an end-to-end Business Intelligence solution for banking queue management, covering data preparation, data modelling, DAX development, interactive visualization, business analysis, and role-based security.
By consolidating operational data into a centralized reporting solution, management can monitor branch performance, investigate SLA failures, identify operational bottlenecks, and make informed decisions to improve service efficiency and customer experience.

Note: This is a portfolio demonstration project using simulated banking QMS data. Business findings represent the sample dataset and do not reflect actual banking operations.

