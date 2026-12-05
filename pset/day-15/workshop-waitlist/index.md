---
title: "Workshop Waitlist"
---

# Workshop Waitlist

## Objective

Build a page that manages a workshop waitlist with array tools and a classic for loop (including  
break ). Show results in the console.  

## Background

### Array tools you will use

`push` / `pop` / `unshift` / `shift` change the list. `includes`, `join`, and `slice` help you read it.

```js
let names = ["Omar", "Sara"];
names.push("Ali");
console.log(names.join(" | "));
```

## Problem Setup

Open [CS50 IDE](https://cs50.dev) and run:  

```bash
cd
mkdir workshop-waitlist
cd workshop-waitlist
code index.html
```

## Problem

Create a Workshop Waitlist page in index.html that updates a waitlist and prints the steps to the  
console.  

## Requirements

## HTML Structure

- A page title of Workshop Waitlist
- A heading `<h1>Workshop Waitlist</h1>`

- A `<script>` tag containing your JavaScript logic

## JavaScript Logic

When the page loads, your script must:  

1. Start with let waitlist = ["Omar", "Sara", "Ali", "Mona", "Ziad"]

2. Print the length, the first name, and the last name
3. Someone cancels at the end: use pop and print the canceled name

4. A VIP arrives at the front: unshift("VIP-Lina")

5. Print whether "Ali" is still waiting with includes

6. Print one board line with join(" | ")
7. Use slice to get the first three names ["VIP-Lina", "Omar", "Sara"] and print that result

8. Loop those three accepted names with a classic for and print Seat + (i + 1) + : + the name

9. Loop the full waitlist : if you meet "Mona" , print Mona found — stop scan and break

## CSS Styling

- Center the heading
- Style the heading with a custom color
- Set a custom font family and background color on the body

## Example

After the steps above, the console should look like this idea:  

- 5
- Omar
- Ziad
- Ziad
- true
- VIP-Lina | Omar | Sara | Ali | Mona
- ["VIP-Lina", "Omar", "Sara"]
- Seat 1: VIP-Lina
- Seat 2: Omar
- Seat 3: Sara
- Mona found — stop scan

## Test Your Code

From the `workshop-waitlist` directory, run:

```bash
check50 iti-technical-team/problemset/pset/15/workshop-waitlist
```

## Submit Your Code

Make sure you are in the `workshop-waitlist` directory, then run:

```bash
submit50 iti-technical-team/problemset/pset/15/workshop-waitlist
```
