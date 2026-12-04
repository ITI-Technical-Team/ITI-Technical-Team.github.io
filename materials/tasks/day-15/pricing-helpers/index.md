---
title: "Pricing Helpers"
---

# Pricing Helpers

## Objective

Write two small functions that use return , then print their results.  

## Problem Setup

Open [CS50 IDE](https://cs50.dev) and run:  

```bash
cd
mkdir pricing-helpers
cd pricing-helpers
code pricing-helpers.js
```

## Requirements

Write a JavaScript program in pricing-helpers.js that:  

- Declares function addTax(price) that returns price * 1.14
- Declares function withCoupon(price, coupon) that returns price - coupon

- Prints addTax(200)

- Prints withCoupon(200, 20)
- Prints addTax(withCoupon(200, 20)) (tax after coupon)

- Displays the output to the console using console.log()

## Example

Running the script should output:  

- 228
- 180
- 205.2

## Test Your Code

From the `pricing-helpers` directory, run:

```bash
check50 iti-technical-team/problemset/pset/lec/15/pricing-helpers
```

## Submit Your Code

Make sure you are in the `pricing-helpers` directory, then run:

```bash
submit50 iti-technical-team/problemset/pset/lec/15/pricing-helpers
```
