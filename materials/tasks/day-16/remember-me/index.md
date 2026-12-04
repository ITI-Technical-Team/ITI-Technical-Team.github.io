---
title: "Remember Me"
---

# Remember Me

## Objective

Write a JavaScript program that saves the user's name from a form in localStorage and greets them  
again after a page refresh.  

## Problem Setup

Open [CS50 IDE](https://cs50.dev) and run:  

```bash
cd
mkdir remember-me
cd remember-me
code index.html
code script.js
```

## Starter HTML

```html
<!DOCTYPE html>
<html lang="en">
<head>
  <title>Remember Me</title>
</head>
<body>
  <form id="welcome-form">
    <input id="username" type="text" placeholder="Your name">
    <button type="submit">Save</button>
  </form>
  <p id="greeting"></p>
  <script src="script.js"></script>
</body>
</html>
```

## Requirements

Write a JavaScript program in script.js that:  

- When the page loads, reads "username" from localStorage. If a name exists, shows `Welcome back, <name>` in the greeting
- Listens for the form's submit event and calls e.preventDefault()
- Cleans the typed name with trim()

- If the name is empty, shows Please enter your name in the greeting and stops

- Otherwise, saves the name in localStorage under the key "username" and shows `Welcome, <name>`

## Example

First visit, type "Sara" and click Save → Welcome, Sara  
Refresh the page → Welcome back, Sara  
Click Save with an empty box → Please enter your name

## Test Your Code

From the `remember-me` directory, run:

```bash
check50 iti-technical-team/problemset/pset/lec/16/remember-me
```

## Submit Your Code

Make sure you are in the `remember-me` directory, then run:

```bash
submit50 iti-technical-team/problemset/pset/lec/16/remember-me
```
