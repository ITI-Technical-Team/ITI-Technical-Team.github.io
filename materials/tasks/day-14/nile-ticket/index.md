---
title: "Nile Screen Ticket"
---

# Nile Screen Ticket

## Objective

Write a JavaScript program that calculates a cinema ticket total and shows why string numbers must be  
converted before adding.  

## Problem Setup

Open [CS50 IDE](https://cs50.dev) and run:  

```bash
cd
mkdir nile-ticket
cd nile-ticket
code nile-ticket.js
```

## Requirements

Write a JavaScript program in nile-ticket.js that:  

- Declares const cinema = "Nile Screen"

- Declares let adultPrice = "150" as a string on purpose
- Declares let childPrice = 90 as a number

- Declares let adults = 2 and let children = 1
- Prints the wrong total once by concatenating without converting (to see the bug)
- Prints the correct total using Number(adultPrice) or unary +

- Prints one template message in this shape: Nile Screen | tickets total: 390 EGP
- Displays the output to the console using console.log()

## Example

If you use the values above, running the script should output:  

150901  
390  
Nile Screen | tickets total: 390 EGP

For the concatenation bug, `adultPrice + childPrice + children` yields `"150901"`. The numeric calculation `Number(adultPrice) * adults + childPrice * children` yields `390`.

## Test Your Code

From the `nile-ticket` directory, run:

```bash
check50 iti-technical-team/problemset/pset/lec/14/nile-ticket
```

## Submit Your Code

Make sure you are in the `nile-ticket` directory, then run:

```bash
submit50 iti-technical-team/problemset/pset/lec/14/nile-ticket
```
