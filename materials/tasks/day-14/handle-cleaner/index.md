---
title: "Handle Cleaner"
---

# Handle Cleaner

## Objective

Write a JavaScript program that cleans a messy username and extracts useful parts with string methods.  

## Problem Setup

Open [CS50 IDE](https://cs50.dev) and run:  

```bash
cd
mkdir handle-cleaner
cd handle-cleaner
code handle-cleaner.js
```

## Requirements

Write a JavaScript program in handle-cleaner.js that:  

- Declares let raw = " @Omar_Hassan.Dev "

- Stores a trimmed version in let cleaned
- Prints cleaned.length

- Prints whether cleaned starts with "@"

- Prints whether cleaned includes "."
- Prints cleaned.toLowerCase()

- Prints only the part before the first dot using slice and indexOf

- Prints the last 3 characters using slice and a negative number
- Displays the output to the console using console.log()

## Example

Running the script with the given raw value should output:

```text
16
true
true
@omar_hassan.dev
@omar_hassan
dev
```

`cleaned.slice(0, cleaned.indexOf("."))` yields `@Omar_Hassan`. Slicing the lowercased string yields `@omar_hassan`.

## Test Your Code

From the `handle-cleaner` directory, run:

```bash
check50 iti-technical-team/problemset/pset/lec/14/handle-cleaner
```

## Submit Your Code

Make sure you are in the `handle-cleaner` directory, then run:

```bash
submit50 iti-technical-team/problemset/pset/lec/14/handle-cleaner
```
