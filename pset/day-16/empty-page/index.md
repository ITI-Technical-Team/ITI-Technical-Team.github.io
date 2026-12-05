---
title: "The Empty Page Challenge"
---

# The Empty Page Challenge

## Objective

Build a profile card where the HTML `<body>` is almost empty. Every element and style is created with  
JavaScript.  

## Background

### The rule of this lab

Your `<body>` may contain only this:

```html
<div id="app"></div>
<script src="script.js"></script>
```

Everything you see on the page must come from `script.js`.

## Problem Setup

Open [CS50 IDE](https://cs50.dev) and run:  

```bash
cd
mkdir empty-page
cd empty-page
code index.html
code script.js
```

## Problem

Create a Profile Card page built with JavaScript, with a working Follow button.  

## Requirements

## HTML Structure

- A page title of My Profile
- A `<style>` tag in the `<head>` that defines only one class: .following (for example a green background)
- The `<body>` contains only `<div id="app"></div>` and the script tag

## JavaScript Logic

When the page loads, your script must:  

1. Create a card div and style it with JS (width, padding, background color, border radius, text align, font family). Use camelCase style names such as backgroundColor and borderRadius
2. Create an h2 with your name and a p with your track

3. Create a link a with the text View my GitHub. Use setAttribute to set its `href` and `target="_blank"`

4. Create a Follow button and a p that shows Followers: 120

5. Add the name, track, link, button, and followers line inside the card, then add the card inside #app

6. When the Follow button is clicked:
   - Toggle the class following on the button

   - If the button now has the class, its text becomes Following and followers become 121
   - Otherwise, its text goes back to Follow and followers go back to 120

## CSS Styling

- No CSS file. The only CSS rule allowed is .following in the `<style>` tag. Every other style is written in JavaScript

## Example

The finished card shows:  

┌──────────────────────────┐  
│ Ali Amr │  
│ Frontend Track │  
│ View my GitHub │  
│ [ Follow ] │  
│ Followers: 120 │  
└──────────────────────────┘  

After clicking Follow:  

- [ Following ] (green)        Followers: 121

Clicking again goes back to Follow and Followers: 120.  

## Test Your Code

From the `empty-page` directory, run:

```bash
check50 iti-technical-team/problemset/pset/16/empty-page
```

## Submit Your Code

Make sure you are in the `empty-page` directory, then run:

```bash
submit50 iti-technical-team/problemset/pset/16/empty-page
```
