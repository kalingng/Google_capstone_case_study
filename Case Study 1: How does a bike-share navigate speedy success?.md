## Google Data Analytics Capstone: Complete a Case Study
#### Case Study 1: How does a bike-share navigate speedy success?

## Introduction
Cyclistic is a  bike-share programme that features more than 5,800 bicycles and 600
docking stations. Cyclistic sets itself apart by also offering reclining bikes, hand
tricycles, and cargo bikes. The majority of riders opt for traditional bikes; about 8% of riders use the assistive options. Cyclistic users are more likely to ride for leisure, but about 30% use the bikes to commute to work each day.

Cyclistic has three pricing plans: single-ride passes, full-day passes, and annual memberships. Customers who purchase single-ride or full-day passes are referred to as casual riders. Customers who purchase annual memberships are Cyclistic members.


## Scenario
I am a junior data analyst on the marketing analytics team at Cyclistic, a bike-share company in Chicago. The director of marketing believes the company's future success depends on maximising the number of annual memberships. Therefore, my team wants to understand how casual riders and annual members use Cyclistic bikes differently. From these insights, my team will design a new marketing strategy to convert casual riders into annual members. But first, Cyclistic executives must approve my recommendations, so they must be backed up with compelling data insights and professional data visualisations.

##Data Analysis Process
#### Step 1: Ask
The  future marketing programme will be guided with the following three questions:
Q1: How do annual members and casual riders use Cyclistic bikes differently?
Q2: Why would casual riders buy Cyclistic annual memberships?
Q3: How can Cyclistic use digital media to influence casual riders to become members?

Moreno, the director of marketing and my manager,has assigned me the first question to answer (i.e. Q1).

#### Step 2: Prepare
**Data Source: **The previous 12 months of trip data from November 2025 to October 2026 are used. The data is obtained from the official Motivate International Inc. repository under the Divvy Data Licence Agreement, permitting non-exclusive, royalty-free use for analysis and reporting purposes.

**Data Organisation:** The 12 CSV files are duplicated and stored in Google Drive, ensuring they are backed up before making changes. Each CSV file represents one calendar month, with the following columns:
- ride_id
- rideable_type
- started_at 
- ended_at 
- start_station_name
- start_station_id 
- end_station_name
- end_station_id
- start_lat
- start_lng
- end_lat
- end_lng
- member_casual

**Credibility (ROCCC):**  As the data comes from the company's internal tracking, it is Reliable, Original, Comprehensive, Current and Cited.

**Privacy:** All personally identifiable information (PII), such as rider names, addresses, and credit card details, has been stripped prior to publication. While this protects rider anonymity, it prevents linking multiple trips to a single individual or determining whether casual riders live in the local service area.

**Accessibility: **
The data is published in standard CSV format, making it open, machine-readable, and accessible across major analytical tools (R, Python, SQL, and Excel) without proprietary software.


