# Exploratory data analysis

## Description

This project involves exploratory data analysis for telecom service provider Databel Churn rate using of calculated fields,bins,dynamic parameters visualization with insights,dashboards with interactive filters and story creation

## 1.Created calculated fields to identify customers distinction

Number of customers and number unique customers within Dataset 

![distinction between Customers](images/customers distinction.PNG)

## 2.Creating customer churned column

Before creating churn label column into numeric

![Churn label](images/ChurnLabel_before_conversion.PNG)

After converting into numeric column

![Customer label Conversion](images/ChurnLabel_before_conversion.PNG)

## 3.Creating Number of Churned customers

Number of Churned Customers

![Number of churned Customers](images/numberofChurnedCustomers.PNG)

## 4.Churn rate

![Churned Rate](images/ChurnedRate.PNG)

## 5.Reasons behind Customer Churn.

![ReasonbehindCustomerChurn](images/reasons behind customer churn.PNG)

## 6.Finding each category wise reasons for customer churn.

![reasonaccordingtocategory](images/customerchurnreasonandcategory.PNG)

## 7.Churn Rate of senior citizens compared to the average churn rate.

![churnRateaccordingtoseniorcitizens](images/ChurnRatebySeniorCitizens.PNG)

While average churn rate holds 27% senior citizens tend to churn most about 38% which is 14% more than non senior citizens

## 8.Churn out rate comparing Age bins with number of customers in the age group.

![Agebinvsnumberofcustomers](images/Agechurnvsnumberofcustomers.PNG)

![churnrateAgebinvsnumberofcustomersdualaxis](images/agechurnvsnumberofcustomersdualaxis.PNG)

people getting older churn more than the people at younger ages

## 9.Churn rate for people in group vs people who are not in the group.

![PeopleinGroup](images/NumberofcustomersinGroup.PNG)

Churn Rate for people in the groups is drastically low compared to churn rate for the people not in the group it means people tend to move out from service when they are not in the groups which indicates that more promotions need to take place to bring the people into group by Databel telecom group.

## 10.A parameter is used for dynamically selecting multiple visuals on the group interaction with churnrate for Avg monthly charges,Number of customers,Number of churned customers,customer service calls.

![dynamic filter](images/created a dynamic parameter showing each visual.PNG)

### Dynamic parameter filter for average monthly charges compared with churn rate for various group size.

![dynamic filter for Avg Monthly charges](images/Avg Monthly charges compared to number of customers and churnrate.PNG)

### Dynamic parameter filter for number of customers compared with churn rate for various group size.

![dynamic filter for number of customers] (images/Number of customers compared to churnrate in group.PNG)

### Dynamic parameter filter for number of churned customers compared with churn rate for various group size.

![dynamic filter for number of churned customers](images/Number of churned customers against the groups.PNG)

### Dynamic parameter filter for customer service calls compared with churn rate for various group size.

![dynamic filter for customer service calls](images/customers service calls vs churn rate of groups .PNG)

## 11.Unlimited Plan influence over churn rate categorizing with the calculated field Grouped monthly GB data plan.

![Grouped monthly dataplan churnrate](images/Customers with unlimited plan Churn Rate.PNG)

Unlimited Plan customers with monthly usage of 5GB or less tend to churn out more than all of others this means though they subscribed for unlimited plan using 5GB or less data may be the charge is on high for unlimited plan and their consumption is low so they tend to churn out

## 12.Customers with international plan and active subscription analysis with churn rate.

![international customers plan(images/churnrateintlplanintnlactive.PNG)

Customers with international calling and not having active subscrpition tend to churn out more 

## 13.Churn Rate for customers with average account length and number of customers who churned out most.

![churnrate_for_customers_with_avgaccountlength](images/churnrate_for_customers_with_averagelength.PNG)

The customers with 18.82 account length having churn rate of 54.40% and having maximum number of customers who churned that is 1141

# Building dashboards

## 14.Dashboard which shows churnrate,Number of customers, churn category,churn reasons,churn by state and contract type as filter.

![dashboard1](images/overview.PNG)

## 15.Dashboard which shows Number of service calls,average service calls, scatter plot with payment mode and contract type,account length,point annotate,interactive filters.

![dashboard2](images/customerserviceDashboard.PNG)

## 16.Dashboard which shows churn by age,churn by group with dynamic filters,interactive filters.

![Dashboard3](images/Dashboardforageandgroup.PNG)

## 17.Dashboard which shows for international plans and monthly usage by GB dashboard.

![international usage and monthly plans](images/InternationplancombinedmothlydatausageeDashboard.PNG)

## 18.Story creation with all four dashboards built.

![story creation with all dashboards built](images/story creation.PNG)