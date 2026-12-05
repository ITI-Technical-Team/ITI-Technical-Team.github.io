---
title: "Lamp Switch"
---

# Lamp Switch

## Objective

Write a JavaScript program that turns a lamp on and off with a button, using click and classList .  

## Problem Setup

Open [CS50 IDE](https://cs50.dev) and run:  

```bash
cd
mkdir lamp-switch
cd lamp-switch
code index.html
code script.js
```

## Starter HTML

```html
<!DOCTYPE html>
<html lang="en">
<head>
  <title>Lamp Switch</title>
  <style>
    .lamp { width: 120px; height: 120px; border-radius: 50%; background: #444; }
    .lamp.on { background: gold; box-shadow: 0 0 40px gold; }
  </style>
</head>
<body>
  <div id="lamp" class="lamp"></div>
  <button id="switch">Turn on</button>
  <script src="script.js"></script>
</body>
</html>
```

## Requirements

Write a JavaScript program in script.js that:  

- Selects the lamp and the button with querySelector

- Listens for a click on the button with addEventListener

- On every click, toggles the class "on" on the lamp
- If the lamp now has the class "on" , changes the button text to Turn off

- Otherwise, changes the button text back to Turn on

## Example

Open the page and click the button:  

Click 1 → lamp turns gold, button says Turn off  
Click 2 → lamp turns grey, button says Turn on

## Test Your Code

From the `lamp-switch` directory, run:

```bash
check50 iti-technical-team/problemset/pset/lec/16/lamp-switch
```

## Submit Your Code

Make sure you are in the `lamp-switch` directory, then run:

```bash
submit50 iti-technical-team/problemset/pset/lec/16/lamp-switch
```
