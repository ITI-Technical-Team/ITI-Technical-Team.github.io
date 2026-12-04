---
title: "Student Grade Calculator"
---

# Student Grade Calculator

## Objective

Build a page that asks for a student name and three grades, calculates total and average, then shows  
Pass or Fail.  

## Background

### Convert prompt inputs to numbers

`prompt()` always returns a string. Convert before you add:

```js
let grade1 = Number(prompt("Enter grade for Subject 1:"));
```

### Pass or Fail

Use `if / else` or a ternary. Average 50 or more means Pass:

```js
let result = average >= 50 ? "Pass" : "Fail";
```

### Two decimal places

Format the average with `.toFixed(2)` before you show it:

```js
let averageText = average.toFixed(2);
```

## Problem Setup

Open [CS50 IDE](https://cs50.dev) and run:  

```bash
cd
mkdir dom-magic
cd dom-magic
code index.html
```

## Problem

Create a Student Grade Calculator page in index.html .  

## Requirements

## HTML Structure

- A page title of Student Grade Calculator
- A heading `<h1>Student Grade Calculator</h1>`
- A `<script>` tag containing your JavaScript logic

## JavaScript Logic

When the page loads, your script must:  

1. Ask for the student’s name: Enter student name:
2. Ask for 3 subject grades using three separate prompts (convert each answer with Number(...) )
3. Calculate the total = grade1 + grade2 + grade3
4. Calculate the average = total / 3
5. Decide Pass or Fail:
   - Average >= 50 → Pass
   - Average < 50 → Fail

6. Show one alert() (you may also use console.log() ) that includes:
   - Student’s name
   - The 3 grades
   - Total score
   - Average score with 2 decimal places
   - Final result (Pass or Fail)

## CSS Styling

- Center the heading
- Style the heading with a custom color (e.g. darkred)
- Set a custom font family (e.g. Arial) and background color on the body

> **Tip:** If you forget `Number(...)`, grades stay as strings and `"80" + "70" + "90"` becomes `"807090"` instead of 240.

## Example

Imagine the user answers like this:  

- Name → Omar
- Subject 1 → 80
- Subject 2 → 70
- Subject 3 → 90

Then total is 240 and average is 80.00, so the result is Pass.  

Your alert can look like this idea:  

- Omar
- Grades: 80, 70, 90

- Total: 240
- Average: 80.00
- Result: Pass

If the average is less than 50, the final line should say Fail instead.  

## Test Your Code

From the `dom-magic` directory, run:

```bash
check50 iti-technical-team/problemset/pset/14/dom-magic
```

## Submit Your Code

Make sure you are in the `dom-magic` directory, then run:

```bash
submit50 iti-technical-team/problemset/pset/14/dom-magic
```
