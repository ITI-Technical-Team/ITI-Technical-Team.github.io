---
title: "Daily Quote"
---

# Daily Quote

Style a quote card with text properties, padding, and margin. CSS goes in an external file.  

## Problem Setup

Open [CS50 IDE](https://cs50.dev) and run:  

```bash
cd
mkdir daily-quote
cd daily-quote
code index.html
code style.css
```

## HTML

- Link the stylesheet: `<link rel="stylesheet" href="style.css">`
- An `<h1>`
- A `<div class="card">` containing one paragraph long enough to wrap onto two lines

style.css  
- `body`: `background-color`, `color`, `font-family` (end with `sans-serif`), `font-size`, and `line-height`

- h1 : color , font-weight: bold , text-align: center , and letter-spacing

- .card : width , background-color written as hex or rgb() , border , padding , and margin

> **Remember:** The card background must be a hex color (like `#3498db`) or `rgb()`. A color name is not enough for this one.

## Expected RESULT

Daily Quote

A short day becomes a good day when the lines of this quote have room to breathe. Keep writing until the text wraps.

Your colors can differ. The heading must be centered and bold, the quote must wrap, and the card must have  
space inside (padding) and space outside (margin).

## Test Your Code

Open `index.html` in your browser. From the `daily-quote` directory, run:

```bash
check50 iti-technical-team/problemset/pset/lec/13/daily-quote
```

## Submit Your Code

Make sure you are in the `daily-quote` directory, then run:

```bash
submit50 iti-technical-team/problemset/pset/lec/13/daily-quote
```
