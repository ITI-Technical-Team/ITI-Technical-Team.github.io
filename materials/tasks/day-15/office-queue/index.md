---
title: "Office Hour Queue"
---

# Office Hour Queue

## Objective

Write a JavaScript program that manages a short student queue with array add, remove, and search  
tools.  

## Problem Setup

Open [CS50 IDE](https://cs50.dev) and run:  

```bash
cd
mkdir office-queue
cd office-queue
code office-queue.js
```

## Requirements

Write a JavaScript program in office-queue.js that:  

- Starts with let queue = ["Mona", "Karim"]

- Uses push to add "Nour" at the end
- Uses unshift to add "TA-Hany" at the start

- Prints queue.includes("Karim")
- Uses pop once and prints who left from the end

- Uses shift once and prints who left from the start

- Prints queue.join(" -> ")
- Uses slice(0, 1) and prints it without destroying queue

- Uses splice to replace the first remaining name with "Yara" , then prints queue

- Displays the output to the console using console.log()

## Example

If you follow the steps above, running the script should output:  

- true
- Nour
- TA-Hany
- Mona -> Karim
- ["Mona"]
- ["Yara", "Karim"]

## Test Your Code

From the `office-queue` directory, run:

```bash
check50 iti-technical-team/problemset/pset/lec/15/office-queue
```

## Submit Your Code

Make sure you are in the `office-queue` directory, then run:

```bash
submit50 iti-technical-team/problemset/pset/lec/15/office-queue
```
