---
title: "Cafe Order Desk"
---

# Cafe Order Desk

## Objective

Build a small cafe page that asks the customer for an order, picks a drink price with switch , calculates  
the bill, and shows the result with alert .  

## Background

### New tools for this lab

`prompt("...")` opens a box, asks a question, and always returns a string. `alert("...")` shows a popup message to the user.

Because `prompt` returns text, convert quantity with `Number(...)` before you multiply.

```js
let name = prompt("Enter your name:");
let qty = Number(prompt("Enter quantity:"));
alert("Order ready");
```

## Problem Setup

Open [CS50 IDE](https://cs50.dev) and run:  

```bash
cd
mkdir cafe-order
cd cafe-order
code index.html
```

## Problem

Create a Cafe Order Desk page in index.html that takes an order from the user and shows a small bill.  

## Requirements

## HTML Structure

- A page title of Cafe Order Desk
- A heading `<h1>Cafe Order Desk</h1>`

- A `<script>` tag containing your JavaScript logic

## JavaScript Logic

When the page loads, your script must:  

1. Ask for the customer name with this exact prompt text: Enter your name:
2. Ask for the drink with this exact prompt text: Enter drink (latte / tea / juice):

3. Ask for the quantity and convert it to a number: Number(prompt("Enter quantity:"))

4. Clean the drink text with trim() and toLowerCase() before you compare it
5. Use a switch on the cleaned drink name to set the unit price:
   - latte → unit price 55
   - tea → unit price 25
   - juice → unit price 35
   - default → unit price 0 (invalid drink)

6. Calculate total = unitPrice * quantity
7. If the drink was invalid, show an alert that says exactly: Unknown drink
8. If the drink was valid, show one alert that includes: customer name, drink, quantity, unit price, and total

## CSS Styling

- Center the heading
- Style the heading with a custom color
- Set a custom font family and background color on the body

## Example

Imagine the user answers the prompts like this:  

- Name → Sara
- Drink → latte
- Quantity → 2

Unit price for latte is 55, so total is 55 × 2 = 110.  

Your valid-order alert should look like this idea:  

- Sara | latte x2 | unit 55 | total 110 EGP

If the user types a drink that is not latte / tea / juice, the alert should be only:  

- Unknown drink

## Test Your Code

From the `cafe-order` directory, run:

```bash
check50 iti-technical-team/problemset/pset/14/cafe-order
```

## Submit Your Code

Make sure you are in the `cafe-order` directory, then run:

```bash
submit50 iti-technical-team/problemset/pset/14/cafe-order
```
