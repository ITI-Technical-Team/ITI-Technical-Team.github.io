---
title: "Lab Door"
---

# Lab Door

## Objective

Write a JavaScript program that decides lab entry using comparisons, logical operators, if/else, and a  
ternary.  

## Problem Setup

Open [CS50 IDE](https://cs50.dev) and run:  

```bash
cd
mkdir lab-door
cd lab-door
code lab-door.js
```

## Requirements

Write a JavaScript program in lab-door.js that:  

- Declares let hasBadge = true (the student has an ID badge)

- Declares let late = false (the student is not late)
- Declares let role = "student" (try changing this later to "staff" to test)

- Uses an if / else with logical operators: if the person has a badge and is not late (`hasBadge && !late`), print Enter; otherwise print Wait outside

- Uses a ternary to choose a seat label from role: if role is "staff" store Staff desk, otherwise store Student PC, then print that label
- Displays the output to the console using console.log()

## Example

With the values above, running the script should output:  

- Enter
- Student PC

If you change role to "staff" , the second line should become Staff desk. If you set hasBadge to  
false or late to true , the first line should become Wait outside.

## Test Your Code

From the `lab-door` directory, run:

```bash
check50 iti-technical-team/problemset/pset/lec/14/lab-door
```

## Submit Your Code

Make sure you are in the `lab-door` directory, then run:

```bash
submit50 iti-technical-team/problemset/pset/lec/14/lab-door
```
