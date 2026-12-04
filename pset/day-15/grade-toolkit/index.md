---
title: "Grade Toolkit"
---

# Grade Toolkit

## Objective

Build a page with small functions that return values, then use them to show a student report with  
alert (or console.log ).  

## Background

### Functions must return

Use `return` so one function can use another function’s result.

```js
function toPercent(correct, total) {
  return Math.round((correct / total) * 100);
}
```

## Problem Setup

Open [CS50 IDE](https://cs50.dev) and run:  

```bash
cd
mkdir grade-toolkit
cd grade-toolkit
code index.html
```

## Problem

Create a Grade Toolkit page in index.html that builds a grade report using functions.  

## Requirements

## HTML Structure

- A page title of Grade Toolkit
- A heading `<h1>Grade Toolkit</h1>`
- A `<script>` tag containing your JavaScript logic

## JavaScript Logic

When the page loads, your script must:  

1. Declare function toPercent(correct, total) that returns `Math.round((correct / total) * 100)`

2. Declare function letterFromPercent(p) that returns:
   - A if percent >= 90
   - B if percent >= 80

   - C if percent >= 60
   - F otherwise

3. Declare function report(name, correct, total) that:
   - Uses toPercent and letterFromPercent

   - Returns a string in this shape: Nour: 85% (B) - Pass or Karim: 45% (F) - Fail
   - Use Pass for A / B / C and Fail for F

4. Ask with prompts (convert numbers with Number(...) ):
   - Enter student name:
   - Enter correct answers:
   - Enter total questions:

5. Show one alert (or console.log ) with report(...) using the answers

## CSS Styling

- Center the heading
- Style the heading with a custom color
- Set a custom font family and background color on the body

> **Tip:** `report` should call your other functions. Do not copy the percent math again inside `report`.

## Example

If the user answers:  

- Name → Nour
- Correct → 17
- Total → 20

Then percent is 85, letter is B, result is Pass.  

- Nour: 85% (B) - Pass

Another check: name Karim, correct 9, total 20 →  

- Karim: 45% (F) - Fail

## Test Your Code

From the `grade-toolkit` directory, run:

```bash
check50 iti-technical-team/problemset/pset/15/grade-toolkit
```

## Submit Your Code

Make sure you are in the `grade-toolkit` directory, then run:

```bash
submit50 iti-technical-team/problemset/pset/15/grade-toolkit
```
