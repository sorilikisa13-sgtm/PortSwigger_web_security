# Reflected XSS — JavaScript String Context

**Platform:** PortSwigger Web Security Academy  
**Difficulty:** Apprentice  
**Type:** Reflected XSS  
**Status:** Solved  
**Lab:** [Official lab](https://portswigger.net/web-security/cross-site-scripting/contexts/lab-javascript-string-angle-brackets-html-encoded)

## 1. Objective
The goal was to inspect how the search input is placed inside a JavaScript string and understand the XSS vulnerability.

## 2. Tools
- Browser
- Chrome Developer Tools
- Burp Suite Community Edition

## 3. Steps

### Step 1 — Submit a search term
I entered a simple search term (`imamo`) and submitted it.

![JavaScript inspection](screenshots/01-search-and-inspect.png)

### Step 2 — Inspect the DOM
I opened Chrome DevTools, selected Elements, and searched for `imamo` to find where the value appeared in the page.

### Step 3 — Identify the context
I found the search term inside a single-quoted JavaScript string. This helped me understand where the input was being reflected.

### Step 4 — Test the lab
I tested the lab's proof of concept and observed the expected alert.

### Step 5 — Confirm completion
I closed the alert and checked that the lab status changed to **Solved**.

![Solved lab](screenshots/solution.png)

## 4. What I learned
I learned how to inspect reflected input with DevTools and why HTML encoding alone does not protect JavaScript strings.