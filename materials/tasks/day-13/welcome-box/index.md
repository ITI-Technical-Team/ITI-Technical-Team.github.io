---
title: "Welcome Box"
---

# Welcome Box

Style a small page with element, class, and id selectors, and draw one box. CSS goes in an external  
file.  

## Problem Setup

Open [CS50 IDE](https://cs50.dev) and run:  

```bash
cd
mkdir welcome-box
cd welcome-box
code index.html
code style.css
```

## HTML

- Link the stylesheet: `<link rel="stylesheet" href="style.css">`
- An `<h1>` with any title
- Two `<p>` elements. The second has class="note"
- A `<div id="banner">` with a short sentence inside it

style.css  
- h1 : set color

- p : set a different color

- .note : set a third color

- #banner : set width , height , background-color , and a border

> **Tip:** The border can be three properties (`border-width`, `border-style`, `border-color`) or the border shorthand.

## Expected RESULT

Welcome  
This paragraph uses the p color.  
This paragraph uses the note color.  

- I am the banner box

Colors can be your own. The three text colors must be different, and the banner must look like a box with a  
size, a fill, and a border.

## Test Your Code

Open `index.html` in your browser. From the `welcome-box` directory, run:

```bash
check50 iti-technical-team/problemset/pset/lec/13/welcome-box
```

## Submit Your Code

Make sure you are in the `welcome-box` directory, then run:

```bash
submit50 iti-technical-team/problemset/pset/lec/13/welcome-box
```
