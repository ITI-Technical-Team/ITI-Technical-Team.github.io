---
title: "Access Code Gate"
---

# Access Code Gate

## Objective

Build a gate page that asks for an access code and a staff answer, cleans the text, then decides entry  
with if / else if / else and shows one alert . No CSS is required for this task.  

## Background

### Clean before you compare

Users often type extra spaces or mixed case. Clean the text first, then compare.

```js
let code = prompt("Enter access code:");
code = code.trim().toUpperCase();
```

## Problem Setup

Open [CS50 IDE](https://cs50.dev) and run:  

```bash
cd
mkdir access-gate
cd access-gate
code index.html
```

## Problem

Create an Access Code Gate page in index.html that validates a typed code and shows a clear  
decision.  

## Requirements

## HTML Structure

- Title: Access Code Gate
- Heading `<h1>Access Code Gate</h1>`
- A `<script>` tag with your logic

## JavaScript Logic

When the page loads, your script must:  

1. Ask: Enter access code:
2. Ask: Are you staff? (yes/no):
3. Clean the access code with trim() and toUpperCase() (example: " iti-lab " becomes "ITI-LAB" )

4. Clean the staff answer with trim() and toLowerCase() (example: " Yes " becomes "yes" )

5. Decide access with if / else if / else in this order:
   - If cleaned code is `ITI-LAB` and staff is `yes` → alert `Staff access granted`
   - Else if cleaned code is `ITI-LAB` and staff is `no` → alert `Student access granted`
   - Else if cleaned code starts with `startsWith("ITI")` and is not `ITI-LAB` → alert `Code format ok, but not authorized`
   - Else → alert `Access denied` (wrong code, or correct code with a weird staff answer like `maybe`)

Detailed examples  

## Example 1 — student with correct code

- User types code:       iti-lab
- User types staff: no
- After cleaning → code = ITI-LAB, staff = no
- Staff case fails. Student case succeeds.
- Alert:

Student access granted  

## Example 2 — staff with correct code

- User types code: ITI-LAB
- User types staff: yes
- After cleaning → code = ITI-LAB, staff = yes
- Staff case succeeds.
- Alert:

Staff access granted  

## Example 3 — ITI-looking code, but not authorized

- User types code: iti-room
- Staff answer can be anything ( yes , no , …) — it is not required here, because the code is not exactly ITI-LAB , so we do not care about the second value
- After cleaning → code = ITI-ROOM
- Not exactly ITI-LAB , but startsWith("ITI") is true.
- Alert:

Code format ok, but not authorized  

## Example 4 — wrong code

- User types code: guest
- User types staff: yes
- After cleaning → code = GUEST, staff = yes
- Not ITI-LAB , and does not start with ITI .
- Alert:

- Access denied

## Example 5 — correct code, weird staff answer

- User types code: ITI-LAB
- User types staff: maybe
- After cleaning → code = ITI-LAB, staff = maybe
- Not exact yes or no , so staff/student cases fail. Because code is exactly ITI-LAB , the “format ok” case must also fail.
- Alert:

- Access denied

Test / submit:  

## Test Your Code

From the `access-gate` directory, run:

```bash
check50 iti-technical-team/problemset/pset/14/access-gate
```

## Submit Your Code

Make sure you are in the `access-gate` directory, then run:

```bash
submit50 iti-technical-team/problemset/pset/14/access-gate
```
