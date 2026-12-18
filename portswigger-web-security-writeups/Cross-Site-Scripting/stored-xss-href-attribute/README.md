# Stored XSS — Anchor href Attribute

**Platform:** PortSwigger Web Security Academy  
**Difficulty:** Apprentice  
**Type:** Stored XSS  
**Status:** Solved  
**Lab:** [Official lab](https://portswigger.net/web-security/cross-site-scripting/contexts/lab-href-attribute-double-quotes-html-encoded)

## 1. Objective
The goal was to test the comment form and understand how an unsafe website link can lead to stored XSS.

## 2. Tools
- Browser
- Burp Suite Community Edition

## 3. Steps

### Step 1 — Test the comment form
I opened a blog post, filled in the comment form, and submitted a test comment.

![Practice screenshot](screenshots/01-submit-practice-comment.png)

### Step 2 — Inspect the stored value
I used Burp to check the response and found that the Website value was placed inside the author's link (`href`).

### Step 3 — Test the link
I tested the lab's JavaScript URL in the Website field and submitted the comment.

### Step 4 — Verify the result
I opened the post again and clicked the author's name to confirm the lab's proof.

![Solved lab](screenshots/labsolution.png)

### Step 5 — Confirm completion
I checked the lab page and confirmed that its status was **Solved**.

## 4. What I learned
I learned how stored input can appear inside a link and why checking URL schemes is important to prevent XSS.

## 5. Prevention
- Allow only safe URL schemes.
- Validate links on the server.
- Use context-aware output encoding.
- Sanitize user-submitted content.