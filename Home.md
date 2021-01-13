Welcome to the SuiteApp-BudgetOnAnything User Guide Wiki!

# SET UP A NEW BUDGET
There are two custom records that you need to understand to be able to set up any kind of budget with Alterview BOA<br><br>
**Alterview BOA Budget on Anything:** <br>This record has two functions:<br>
* Register Budget
* Define records to create budget on
<!---->
**Alterview BOA Budget Type:** <br>This record has one function:<br> Define the budget types you like to use. There are several pre defined included, but you can create as many as you like.


## How to Set up a New Budget Type
**Alterview BOA Budget on Anything:** <br>
This record includes 5 list/records that gives you possibility to create budget based on: <br>
* CLASS
* DEPARTMENT
* EMPLOYEE
* CUSTOMER
* ENTITY
<!-----> 
<br>If you like to create a Budget based on a record that is not defined above, for example a Custom Record, just click on New Field and add another field. The field should be of the type List/record and point on the record type you like to base your budget on. <br> **Follow the naming standard for the internal id: custrecord_avns_boa_\<customrecord\>.** <br><br>When the list/record that you like to base your budget on is defined above you go to the record Alterview BOA Budget Type.<br><br>If the budget type you like to have is not defined you have to set it up.<br>
To define a new budget type click on “New Alterview BOA Budget Type”.<br><br>The budget type Customer Sales Budget is a budget based on customer, therefor I fill in custrecord_avns_boa_customer in the field ID in this example.

## How to Set up a new budget
Now you are ready to set up a budget. Go to Alterview BOA Budget on Anything and click on “New Alterview BOA Budget on Anything”<br><br>**Budget For:** Chose the budget type you like to use.<br>
**Customer:** In this case the budget type is based on customer record and therefor the field customer is showing (if the budget type would have been based on a custom record or department or any other list/record, that list/record should have been send  here instead). Chose the customer you like to set up a budget for.<br>
**Period Type:** You can chose Day, Week, Month or Year. If you choose month, 12 budget rows will be created, if you chose week, 52 rows will be created (if start date is 1 of January  and End Date is 31 of December).<br> **Start Date:** Chose start date. Usually 1 of January<br> **End Date:** Chose end date. Usually 31 of December, same year as start date <br> **Amount:** Chose the budget amount for the full period. Your amount will be even distributed among the created budget rows. You use this field if your budget is based on money (example sales by sales rep per month). <br> **Number:** Chose the budget number. Your number will be even distributed among the created budget rows. You use this field if your budget is based on numbers (example nr of phone calls made per month).<br><br>When you are done, click on Save<br><br>When the record is saved click on the update button.<br><br>Now the Amont is distributed even amongs the budget rows. If you need you can go in and move the amount between the different months to better fit your budget plan.

# FOLLOW UP ON YOUR BUDGET
There are several ways to follow up on a budget. In this chapter we gone show you 2 ways to do it.<br>
## Budget tab
A logic place to find your budget is on the record you have created your budget for. In the above example it is on the customer record. <br><br>Step 1: Create a Saved Search: BOA Customer Sales Budget<br> **Search Title:** Give the search a title (we suggest you follow naming standard BOA + budget type)<br> **Available as Sublist View:** Check this checkbox to be able to include on tab on customer record.<br><br>Criteria<br>
**Filter:**  Budget For:  Chose your budget type<br>Sort by: Start Date<br><br>**Fields:** <br>Start Date<br>Amount (if the budget is based on money)<br>Number (if budget is based on numbers)<br>Filter: Customer (if budget is based on customer you chose customer here)<br><br>Create a Search for Actual Result

