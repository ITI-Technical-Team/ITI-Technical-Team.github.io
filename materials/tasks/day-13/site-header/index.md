---
title: "Site Header"
---

# Site Header

Build a small header and a centered card with an external stylesheet.  

## Problem Setup

Open [CS50 IDE](https://cs50.dev) and run:  

```bash
cd
mkdir site-header
cd site-header
code index.html
code style.css
```

## HTML

- Link the stylesheet: `<link rel="stylesheet" href="style.css">`
- A `<header class="bar">` with an `<h1>` and a `<nav>` of three links. Use href="#"
- Under the header, a `<div class="card">` with one `<p>`

style.css — the bar  
- Group once:

  ```css
  h1, a { font-family: Arial, sans-serif; }
  ```
- Direct child: .bar > h1 sets color
- nav a : display: inline-block and text-decoration: none

- a:hover : change color and set text-decoration: underline

style.css — the card  
- .card : width: 400px , margin: 0 auto , padding , border , and background-color

## Expected RESULT

My Site  
Home      About    Contact  

- This card is centered on the page.

Link text can be your own. The three links sit on one line. Hover turns a link another color and adds an  
underline (Contact is shown in the hover state). The card is narrower than the page and sits in the center.

## Test Your Code

Open `index.html` in your browser. The card should sit in the horizontal center. Hover a link to see the color and underline change. From the `site-header` directory, run:

```bash
check50 iti-technical-team/problemset/pset/lec/13/site-header
```

## Submit Your Code

Make sure you are in the `site-header` directory, then run:

```bash
submit50 iti-technical-team/problemset/pset/lec/13/site-header
```
