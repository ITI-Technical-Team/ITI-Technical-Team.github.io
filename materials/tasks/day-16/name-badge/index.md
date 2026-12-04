---
title: "Live Name Badge"
---

# Live Name Badge

## Objective

Write a JavaScript program that updates a name badge while the user types, using the input event.  

## Problem Setup

Open [CS50 IDE](https://cs50.dev) and run:  

```bash
cd
mkdir name-badge
cd name-badge
code index.html
code script.js
```

## Starter HTML

```html
<!DOCTYPE html>
<html lang="en">
<head>
  <title>Live Name Badge</title>
  <style>
    .warn { color: red; font-weight: bold; }
  </style>
</head>
<body>
  <input id="name" type="text" maxlength="20" placeholder="Type your name">
  <p id="badge">Your name</p>
  <p id="counter">0 / 20</p>
  <script src="script.js"></script>
</body>
</html>
```

## Requirements

Write a JavaScript program in script.js that:  

- Selects the input, the badge, and the counter
- Listens for the input event on the input

- Shows the typed name inside the badge. If the input is empty, the badge shows Your name
- Updates the counter to show the number of characters, in this shape: 7 / 20
- If the name is longer than 15 characters, adds the class "warn" to the counter; otherwise removes it

## Example

While the user types:  

Types "Sara" → badge: Sara, counter: 4 / 20  
Types "Mohamed Abdelrahman" → counter: 19 / 20 in red  
Deletes everything → badge: Your name, counter: 0 / 20

## Test Your Code

From the `name-badge` directory, run:

```bash
check50 iti-technical-team/problemset/pset/lec/16/name-badge
```

## Submit Your Code

Make sure you are in the `name-badge` directory, then run:

```bash
submit50 iti-technical-team/problemset/pset/lec/16/name-badge
```
