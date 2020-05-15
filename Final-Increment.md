# Daily Expense Tracker

This web portal would help people of every age, be it, college students, people earning money in any field since the web portal would be modifiable and can be altered according to the specific person’s personal budget. They can easily manage it and keep a check on their expenses on a daily, weekly or monthly basis as well.

# Team Members

* Dhairya Chandra - 5
* Tanvi Jain - 11
* Ashish Pant - 19
* Josh Qguntimehin - 18 

# Objectives

The main objective of Expense Tracker is to gain a deeper knowledge of Web Development technologies.
We use using these web technologies to develop this project:

* FRONTEND - HTML, CSS, BootStrap, Javascript
* BACKEND - PHP
* DATABASE - MySQL

We have also integrated currency convertor by using [exchangeratesapi.io](http://exchangeratesapi.io) API.

# Features of Daily Expense Manager

* Easy and simple to use user interface
* Login and Register feature so that expenses are managed for multiple profiles
* Dashboard where users can check their expense report daily, monthly and yearly basis
* Expenses page where users can add their expenses which has the following fields: Date, Item, Price
* Reports page where users can check their report of expenses daily, monthly or yearly.
* Profile page where users can manage their profile which has multiple fields like email, username, password, change password, etc.
* We have also integrated Currency Convertor using [exchangeratesapi.io](http://exchangeratesapi.io) API. Here are the list of currency:

 Australian Dollar (AUD)
 Brazilian Real (BRL)
 British Pound Sterline (GBP)
 Bulgarian Lev (BGN)
 Canadian Dollar (CAD)
 Chinese Yuan Renminbi (CNY)
 Croatian Kuna (HRK)
 Czech Koruna (CZK)
 Danish Krone (DKK)
 Euro (EUR)
 Hong Kong Dollar (HKD)
 Hungarian Forint (HUF)
 Icelandic Krona (ISK)
 Indonesian Rupiah (IDR)
 Indian Rupee (INR)
 Israeli Shekel (ILS)
 Japanese Yen (JPY)
 Malaysian Ringgit (MYR)
 Mexican Peso (MXN)
 New Zealand Dollar (NZD)
 Norwegian Krone (NOK)
 Philippine Peso (PHP)
 Polish Zloty (PLN)
 Romanian Leu (RON)
 Russian Rouble (RUB)
 Singapore Dollar (SGD)
 South African Rand (ZAR)
 South Korean Won (KRW)
 Swedish Krona (SEK)
 Swiss Franc (CHF)
 Thai Baht (THB)
 Turkish Lira (TRY)
 US Dollar (USD)

# Database

We have used MySQL database. We have created 2 tables:
* User table where all registration details will be stored
* Expense table where expenses will be stored

Here is the ER diagram of our database

![](https://github.com/dhairyachandra/daily-expense-tracker/blob/master/Documentation/Screenshot%202020-05-14%20at%206.34.26%20PM.png)

# Login/Register 

This is our first page of our website where user has to register so that they can access their dashboard.

This is the User table in our database which have 6 columns:

![](https://github.com/dhairyachandra/daily-expense-tracker/blob/master/Documentation/Screenshot%202020-05-14%20at%206.32.45%20PM.png)

This is our login page:

![](https://github.com/dhairyachandra/daily-expense-tracker/blob/master/Documentation/log.png)

Registration Page

![](https://github.com/dhairyachandra/daily-expense-tracker/blob/master/Documentation/register.png)

# Dashboard

This is the main page which user gets when they log in to their account. This page will show a brief into of user expenses base on Today, Yesterday, Last 7 days, Current Year, Total Expense. 

![](https://github.com/dhairyachandra/daily-expense-tracker/blob/master/Documentation/Screenshot%202020-05-14%20at%206.28.26%20PM.png)

On left side there are multiple option which user can do on their dashboard:
* Add Expense
* Manage Expense
* Daywise Expense Report
* Monthly Report
* Yearly Report
* Currency Convertor 
* Profile 
* Change Password
* Logout

## Add Expense

On this page user can add their expenses on current, past or future date. This page has 3 options:
* Date of expense
* Item
* Cost

When user fills this form and click on Add the data gets stored in the database with user session ID.

![](https://github.com/dhairyachandra/daily-expense-tracker/blob/master/Documentation/Screenshot%202020-05-14%20at%206.28.51%20PM.png)

## Manage Expense
Here user can see the list of all expenses also they can delete any of them.

![](https://github.com/dhairyachandra/daily-expense-tracker/blob/master/Documentation/Screenshot%202020-05-14%20at%206.30.58%20PM.png)

## Expense Report

On this page user can generate report of their expense based on 3 categories:
* Day Wise 
* Month Wise
* Year Wise

![](https://github.com/dhairyachandra/daily-expense-tracker/blob/master/Documentation/Screenshot%202020-05-14%20at%206.28.26%20PM.png)

## Currency Convertor 

We have used [exchangeratesapi.io](http://exchangeratesapi.io) API to display latest currency rates and user can also convert their currency simply by entering amount and currency type

![](https://github.com/dhairyachandra/daily-expense-tracker/blob/master/Documentation/Screenshot%202020-05-14%20at%206.31.33%20PM.png)

We have called the API using PHP

![](https://github.com/dhairyachandra/daily-expense-tracker/blob/master/Documentation/Screen%20Shot%202020-05-14%20at%208.45.05%20PM.png)

## Profile Page

On this page details of the login user will be displayed where user can modify their profile.

![](https://github.com/dhairyachandra/daily-expense-tracker/blob/master/Documentation/Screenshot%202020-05-14%20at%206.31.42%20PM.png)

# Conclusion

We have learned many web development technologies during this project. We have used HTML,CSS and Bootstrap for front end and PHP for backend. Doing this project also helped us to get basic concepts of database that how to insert, delete or update any data. We have also learned how to integrate API using PHP.
