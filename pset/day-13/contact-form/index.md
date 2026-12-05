---
title: "Contact Form"
---

# Contact Form

Build a contact form and style the fields so each label sits above its box. display: block on a  
label puts it on its own line. box-sizing: border-box keeps padding inside the width, so a field  
set to width: 100% does not spill out of the form.  

## Problem Setup

Open [CS50 IDE](https://cs50.dev) and run:  

```bash
cd
mkdir contact-form
cd contact-form
code index.html
code style.css
```

## HTML

- Link the stylesheet: `<link rel="stylesheet" href="style.css">`
- A `<form class="contact">` that contains:
  - A `<label>` and an `<input type="text">` for Name
  - A `<label>` and an `<input type="email">` for Email
  - A `<label>` and a `<textarea>` for Message
  - A `<button type="submit">` with the text Send

- Connect every label to its field with `for` on the label and `id` on the field. The two values must match.

style.css  
- .contact has max-width: 400px and margin: 0 auto

- label has display: block , font-weight: bold , and margin-bottom

- `input` and `textarea` have `width: 100%`, `padding`, `margin-bottom`, `border`, and `box-sizing: border-box`

- button has a custom background-color , color: white , padding , and border: none

- button:hover changes the background-color

## Expected RESULT

- Name

- Enter your name

- Email

- Enter your email

- Message

- Write your message

- Send

Each label sits above its field. The fields stretch to the width of the form. Send is a colored button with white  
text, and its background changes on hover.

## Test Your Code

Open `index.html` in your browser. Click each label: the cursor should jump into its field.

From the `contact-form` directory, run:

```bash
check50 iti-technical-team/problemset/pset/13/contact-form
```

## Submit Your Code

Make sure you are in the `contact-form` directory, then run:

```bash
submit50 iti-technical-team/problemset/pset/13/contact-form
```
