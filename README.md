# Monthly Cohort Analysis

## Table of Contents
- [What is Cohort Analysis?](#What-is-Cohort-Analysis?)
- [Project Overview](#project-Overview)
- [Data Sources](#Data-Sources)
- [Tools Used](#Tools-Used)
- [Data Cleaning and Preparation](#Data-Cleaning-and-Preparation)
- [DAX Measures Used in the Report](#DAX-Measures-Used-in-the-Report)
- [Business Problem](#Business-Problem)
- [Dashboard Overview](#Dashboard-Overview)
- [Recommendations](#Recommendations)

## What is Cohort Analysis?

Cohort analysis is a behavioral-analytics technique that groups users who share a trait, usually the date they signed up or purchased, and follows their behavior over time. It surfaces trends in retention, churn, engagement, conversion, and customer lifetime value that overall averages can mask.

## Cohort Analysis Helps organizations to:
- Measure customer retention and churn.
- Evaluate marketing channels and campaigns.
- Identify when users disengage.
- Assess the effect of product or pricing changes.
- Design more targeted retention and engagements Strategies.

## Project Overview

This project is a monthly cohort analysis of customer activity during 2009–2011. It examines whether the company keeps customers buying its products, or whether churn rises over time.
The analysis tracks retention and churn rates month by month. It also follows the trends in three customer groups: new customers, resurrected (returning) customers, and lost customers.
The project ends with data-driven recommendations for the marketing team. They aim to improve retention, win back lost customers, and make acquisition spending more effective.

## Data Sources 

The primary dataset used for this analysis is the "online_retail_ll.xlsx" containing customer transaction

### Dataset includes:
 - Invoice
 - Stock Code
 - Description
 - Quantity
 - Invoice Date
 - Price
 - CustomerID
 - Country

## Tools Used
| Tool | Used For |
|---|---|
| Power Query | Data Cleaning and Transformation |
| Power BI | Data visualization and interactive dashboard development |
| DAX | Creating measures and calculating key performance indicators |
|Excel | Source Dataset |
## Data Cleaning and Preparation

Before proceeding with the analysis, it is important to thoroughly examine and understand the dataset. Accordingly, I performed a number of data cleaning procedures prior to the analysis. These steps are described below:

1- Corrected the datatype of the data for each coulmn.

2- Set a new table called DimCustomer which contains (CustomerID and First Transaction Date).

3- Set a new table called DimDate which contains (Dates and Start of Month).

## DAX Measures Used in the Report

| Measure Name | DAX Function |
|---|---|
| Months Since First Transaction | DATEDIFF( RELATED(DimCustomers[First Transaction Month]),RELATED(DimDate[Start of Month]),MONTH) |
| Active Customers |  DISTINCTCOUNT(FactSales[Customer ID]) |
| New Customers | CALCULATE([Active Customers],FactSales[Month Since First Transcation] = 0) |
| Cohort Performance | VAR mindate = MIN(DimDate[Start of Month])  VAR maxdate = MAX(DimDate[Start of Month])  Return  CALCULATE([Active Customers], REMOVEFILTERS(DimDate[Start of Month]),    RELATEDTABLE(DimCustomers),     DimCustomers[First Transaction Month]>=mindate  && DimCustomers[First Transaction Month]<=maxdate)
| Churned Customers | SWITCH(  TRUE(),  ISBLANK([Retention Rate]),    BLANK(),   [New Customers]-[Cohort Performance] )
| Churn Rate | DIVIDE([Churned Customers],[New Customers]) |
| Number of Lost Customers |  VAR CustomersThisMonth = VALUES(FactSales[Customer ID]) VAR CustomersLastMonth = CALCULATETABLE(VALUES(FactSales[Customer ID]) , PREVIOUSMONTH(DimDate[Start of Month]))   VAR LostCustomers = EXCEPT(CustomersLastMonth,CustomersThisMonth) RETURN  COUNTROWS(LostCustomers)
| Resurrected Customers | VAR CustomersThisMonth =VALUES(FactSales[Customer ID])   VAR CustomersLastMonth =CALCULATETABLE(VALUES(FactSales[Customer ID]),PREVIOUSMONTH(DimDate[Start of Month])) VAR NewCustomers = CALCULATETABLE(VALUES(FactSales[Customer ID]),  FactSales[Month Since First Transcation] = 0) VAR ResurrectedCustomers = EXCEPT( EXCEPT(CustomersThisMonth,CustomersLastMonth), NewCustomers) RETURN COUNTROWS(ResurrectedCustomers)
| Retained Customers | VAR  CustomersThisMonth = VALUES(FactSales[Customer ID]) VAR  CustomersLastMonth = CALCULATETABLE(VALUES(FactSales[Customer ID]),PREVIOUSMONTH(DimDate[Start of Month])) VAR  RetainedCustomers  = INTERSECT(CustomersLastMonth,CustomersThisMonth) RETURN COUNTROWS(RetainedCustomers)
| Retention Rate | DIVIDE([Cohort Performance],[New Customers]) |
                    
                    
                    
                                                        
                                                        
                    
                          
                    
                                               
                                               

                    
                                                      
                     
                                                    
                                         



## Business Problem

In most cases higher revenues doesn't mean that the business is managing to keep its old customers.
This dashboard helps us understand more about the customers trends over time and answering questions such as :

 1- Is the company retaining its existing customers?
 
 2- Are we attracting new customers? 
 
 3- What do the retention and churn rate look like over time?
 
 4- How does customer retention change in the months following their first purchase?
 
 5- How many customers are lost each months and how many are coming back (resurrected customers)?

 6- Are new customers enough to make up for the lost customers?

 ## Dashboard Overview
 
<img width="1071" height="662" alt="Screenshot 2026-12-12 185937" src="https://github.com/user-attachments/assets/8352af95-ad4c-465d-bc56-f4d6fb5178ee" />


Looking at the matrix above, the (New Customers) highlighted column represents the number of customers who made their first purchase in that specific month. Meanwhile, the highlighted row (1-24) represents the number of months that have passed since their first transaction.
The chart displays a 24-month cohort analysis, tracking the retained count of customers who signed up for a retail business (online store/ platform). The data is grouped into cohorts based on their sign-up month. Each row represents a specific month since the initial purchase.

This matrix shows how many customers from each group remained active ( had not churned) in each given month. Take the first row for instance, we can see that the cohort that signed up in January 2010: 383 of the customers made their first purchase, but by the 10th month, that number had fallen to 116.

The matrix also highlights changes in customer retention over time, allowing comparisons between cohorts to identify which acquisition months generated stronger customer engagement. The fluctuations in active customer counts also suggest potential customer reactivation after periods of inactivity. These insights can help the business develop targeted retention strategies, such as loyalty programs, personalized offers, and re-engagement campaigns to encourage repeat purchases and reduce customer churn.


<img width="542" height="301" alt="Screenshot 2026-12-12 202408" src="https://github.com/user-attachments/assets/678d67ed-7c86-46fa-826f-bb1e8df67333" />

An analysis comparing Lost Customers with Resurrected Customers reveals a fluctuating trend for the company. The number of lost customers peaked in December 2010, while the resurrected customers reached their highest point later, in November 2011.

Overall, the trend of lost customers consistently surpassed that of resurrected customers for most of the period. Nevertheless, entering 2011, the number of lost customers started to decrease gradually, which enabled the company to achieve higher rates of customer resurrection. 


<img width="491" height="317" alt="Screenshot 2026-12-12 204755" src="https://github.com/user-attachments/assets/a4b0e56f-a839-48f3-87ae-1c6b6d5023a4" />

Looking at the area chart above, we can observe that the number of new customers tends to decline over time compared to lost customers. This trend indicates that the company is failing to acquire enough new customers to offset the losses, as new customers are not making up for the churned ones. Although the number of lost customers exceeded new customers in several months, the inclusion of resurrected customers resulted in a positive net customer change which is equal to 6K customers. This suggests that customer reactivation played an important role in maintaining and growing the active customer base, highlighting the importance of balancing customer acquisition, retention, and reactivation strategies.

This also aligns with our earlier finding that resurrected customers peaked in November 2011, highlighting the growing importance of customer reactivation. Although new customer acquisition declined over time, the contribution of resurrected customers helped maintain a positive net customer change. This suggests that customer reactivation played an important role in supporting the company’s active customer base, emphasizing the need to balance customer acquisition with retention and reactivation strategies.


<img width="1070" height="352" alt="Screenshot 2026-12-12 204811" src="https://github.com/user-attachments/assets/02a61b4a-4756-454c-8403-c2a24d137731" />

This stacked column chart shows the monthly composition of active customers by new, retained and resurrected groups. The share of new customers gradually declines, while the share of retained customers grows, indicating that existing customers account for a larger portion of monthly activity. The share of resurrected customers fluctuates, suggesting inconsistent reactivation levels. These patterns highlight the importance of retention and reactivation strategies. 

Based on the monthly trends, new customers are not enough to offset the customers we lose. In most months, the number of lost customers exceeds the number of new customers, which means the active customer base is shrinking over time.

Connecting Cohort Analysis with Customer Distribution:

Combining the Cohort Analysis with the monthly customer distribution provides a deeper understanding of customer behavior over time. While the Cohort Analysis tracks how customer activity changes after their first purchase, the stacked column chart illustrates the monthly contribution of new, retained, and resurrected customers.

Together, these analyses help identify whether the business relies more on acquiring new customers or retaining existing ones, while highlighting the importance of customer reactivation. The declining proportion of new customers, alongside the growing relative contribution of retained customers, emphasizes the need to balance customer acquisition with retention strategies. These findings, combined with the cohort retention rates, provide a clearer understanding of customer loyalty and purchasing behavior over time, helping the business identify opportunities to improve customer retention and reactivation.


## Recommendations:

 Business Recommendations

* Investigating Increasing Churn: We need to investigate the reasons behind the increasing customer churn rate. Is it related to product quality, pricing, customer satisfaction, delivery experience, or competitors’ offers? Understanding the main reasons will help the company develop effective strategies to reduce customer churn.
* Improving Customer Acquisition: The declining trend in new customer acquisition raises concerns about the effectiveness of the company’s marketing strategies. The company should evaluate its marketing campaigns, acquisition channels, and promotional activities to identify opportunities to attract more customers.
* Analyzing December 2010 Retention Performance: December 2010 showed a relatively higher customer retention rate. The company should investigate the factors that contributed to this performance and determine whether any successful practices can be replicated to improve customer retention in other periods.
* Strengthening Customer Reactivation: Since resurrected customers contribute to monthly customer activity, the company should consider targeted re-engagement campaigns, personalized offers, and loyalty incentives to encourage inactive customers to return and make repeat purchases.
* Monitoring Customer Retention: The company should continuously monitor cohort retention rates to identify periods of declining customer engagement and take proactive measures to maintain long-term customer relationships.






