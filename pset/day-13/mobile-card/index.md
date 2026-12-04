---
title: "Mobile Card"
---

# Mobile Card

Build one product card for a mobile phone, the kind of block a shop page repeats for every phone.  
Two properties are new: max-width: 400px stops the card from stretching across the page, and  
border-radius: 10px rounds the corners.  

## Problem Setup

Open [CS50 IDE](https://cs50.dev) and run:  

```bash
cd
mkdir mobile-card
cd mobile-card
code index.html
code style.css
```

## HTML

- Link the stylesheet: `<link rel="stylesheet" href="style.css">`
- One `<div class="card">` only. Inside it, in this order:
  - An `<img>` of a mobile phone, with `src` and `alt`. Any image URL is fine.
  - An `<h2>` with the brand name
  - A `<p>` with one sentence describing the phone
  - A `<p class="price">` with a price, such as $499
  - A `<button type="button">` with the text Buy

style.css — the card  
- `.card` has `max-width: 400px`, `margin: 0 auto`, `padding`, `border`, `border-radius`, and `background-color`

- .card > img has width: 100% and display: block

style.css — the text and the button  
- h2, p share one font-family that ends with sans-serif

- .price has color and font-weight: bold

- button has background-color , color , padding , border: none , and cursor: pointer

- button:hover changes the background-color

## Expected RESULT

- phone image

- Samsung
- A short sentence about this phone.

- $499

- Buy

The photo, brand, description, price, and Buy button are inside the same card. Buy looks like a button, and its  
background changes on hover. The card stays narrow and sits in the horizontal center.

## Test Your Code

Open `index.html` in your browser.

From the `mobile-card` directory, run:

```bash
check50 iti-technical-team/problemset/pset/13/mobile-card
```

## Submit Your Code

Make sure you are in the `mobile-card` directory, then run:

```bash
submit50 iti-technical-team/problemset/pset/13/mobile-card
```
