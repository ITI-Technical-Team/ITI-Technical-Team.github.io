---
title: "Course Registration Page"
---

# Course Registration Page

Create a registration page with a proper semantic layout and a form.  

## Problem Setup

Open [CS50 IDE](https://cs50.dev) and run:  

```bash
cd
mkdir course-registration
cd course-registration
code index.html
```

1. Header

- A `<header>` containing the academy name using `<h1>`

2. Navigation

- A `<nav>` with 3 links: Home, Courses, Register
- Use href="#" for all of them

3. Registration Form

- A `<main>` containing a `<form>` with:
  - Name input ( type="text" )
  - Email input ( type="email" )
  - Track dropdown `<select>` with the options: Frontend, Backend, Full Stack
  - A submit button using `<button type="submit">`
  - Every field must have a `<label>` connected to it using for and id

4. Footer

- A `<footer>` with a paragraph: Copyright 2026 followed by your name

> **Tip:** Click each label text. The cursor should jump into its field.

## Test Your Code

Open `index.html` in your browser. From the `course-registration` directory, run:

```bash
check50 iti-technical-team/problemset/pset/lec/12/course-registration
```

## Submit Your Code

Make sure you are in the `course-registration` directory, then run:

```bash
submit50 iti-technical-team/problemset/pset/lec/12/course-registration
```
