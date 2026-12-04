---
title: "Quiz Review Pass"
---

# Quiz Review Pass

## Objective

Write a JavaScript program that walks an array of quiz scores with a classic for loop, using break and  
continue .  

## Problem Setup

Open [CS50 IDE](https://cs50.dev) and run:  

```bash
cd
mkdir quiz-review
cd quiz-review
code quiz-review.js
```

## Requirements

Write a JavaScript program in quiz-review.js that:  

- Declares let scores = [14, 19, 11, -2, 17, 20]
- Loops with a classic for over the array

- If a score is negative, prints Invalid score — stop and uses break

- If a score is below 12, uses continue (skip printing it)
- Otherwise prints Keep: followed by the score
- Displays the output to the console using console.log()

## Example

With the scores above, running the script should output:  

Keep: 14  
Keep: 19  
Invalid score — stop

## Test Your Code

From the `quiz-review` directory, run:

```bash
check50 iti-technical-team/problemset/pset/lec/15/quiz-review
```

## Submit Your Code

Make sure you are in the `quiz-review` directory, then run:

```bash
submit50 iti-technical-team/problemset/pset/lec/15/quiz-review
```
