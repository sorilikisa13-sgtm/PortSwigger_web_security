# SQL Injection — Listing Database Contents (Non-Oracle)

**Platform:** PortSwigger Web Security Academy  
**Difficulty:** Practitioner  
**Status:** Solved  
**Lab:** [Official lab](https://portswigger.net/web-security/sql-injection/examining-the-database/lab-listing-database-contents-non-oracle)

## 1. Objective
The goal was to use SQL injection in the category filter to find the users table, identify its columns, and log in as administrator.

## 2. Tools
- Browser
- Burp Suite Community Edition

## 3. Steps

### Step 1 — Intercept the request
I opened an access lab and clicked the gift.
### Step 2 — Check the columns
I tested the query and confirmed that the original query had two columns, and both could display text.

![Intercept request](screenshots/01-intercept-category-request.png)


### Step 3 — Find the tables
I used `information_schema.tables` to view the database table names and identify the table containing user information.

### Step 4 — Find the columns
I checked `information_schema.columns` to find the username and password columns in the identified table.

### Step 5 — Get the login details
I retrieved the administrator's lab credentials and used them on the login page.

![Column testing](screenshots/02-confirm-two-text-columns.png)



### Step 6 — Confirm the result
After logging in successfully, the lab displayed the **Solved** message.

![Solved lab](screenshots/labsolut.png)

## 4. What I learned
I learned how to use Burp Repeater, check query columns, inspect database tables and columns, and understand how SQL injection can expose sensitive information.

## 5. Prevention
- Use prepared statements.
- Validate user input.
- Limit database permissions.
- Avoid exposing database errors.