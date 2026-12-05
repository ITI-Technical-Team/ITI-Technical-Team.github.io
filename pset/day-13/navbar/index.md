---
title: "Navigation Bar"
---

# Navigation Bar

Build a navbar with a logo on one side and the links grouped on the other. justify-content: space-between pushes the logo left and the links right. align-items: center lines the logo up with the links. A second flex container keeps Home, About, and Contact next to each other.

## Problem Setup

Open [CS50 IDE](https://cs50.dev) and run:  

```bash
cd
mkdir navbar
cd navbar
code index.html
code style.css
```

## HTML

- Link the stylesheet: `<link rel="stylesheet" href="style.css">`
- A `<nav class="navbar">` that contains:
  - An `<img>` logo with `src` and `alt`. Any image URL is fine.
  - A `<div class="links">` with three links, in this order: Home, About, Contact. Use `href="#"`.

style.css — the bar  
- `.navbar` has `display: flex`, `justify-content: space-between`, `align-items: center`, a dark `background-color`, and `padding`
- .navbar img has a set height so the logo stays small

style.css — the links  

- .links has display: flex and align-items: center

- .links a has color: white , text-decoration: none , and margin-left

- .links a:hover changes the color and sets text-decoration: underline

## Expected RESULT

- Home     About     Contact

The logo is on the left. The three links are on the right, on one line. Contact is shown in the hover state. A link  
has no underline until the mouse is over it.

## Test Your Code

Open `index.html` in your browser.

From the `navbar` directory, run:

```bash
check50 iti-technical-team/problemset/pset/13/navbar
```

## Submit Your Code

Make sure you are in the `navbar` directory, then run:

```bash
submit50 iti-technical-team/problemset/pset/13/navbar
```
