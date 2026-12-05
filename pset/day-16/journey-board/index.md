---
title: "My CS50 Journey Board"
---

# My CS50 Journey Board

## Objective

Show course topics on a board. Mark them done, update a progress bar, and show a certificate when all  
topics are done.  

## Background

### Your data is an array of objects

```js
let topics = [
  { title: "HTML", done: false },
  { title: "CSS", done: false }
];
```

### Today's date

```js
let today = new Date().toLocaleDateString();
```

## Problem Setup

Open [CS50 IDE](https://cs50.dev) and run:  

```bash
cd
mkdir journey-board
cd journey-board
code index.html
code script.js
```

Paste the starter HTML below into `index.html`. Write your logic only in `script.js`.

## Starter HTML

```html
<!DOCTYPE html>
<html lang="en">
  <head>
    <title>My CS50 Journey</title>
    <style>
      body {
        font-family: Arial, sans-serif;
        background: #eef2ff;
        color: #1b2333;
        margin: 0;
        padding: 40px 20px;
        max-width: 600px;
        margin-left: auto;
        margin-right: auto;
      }
      h1 {
        color: #2b5cff;
        text-align: center;
        margin-bottom: 24px;
      }
      #progress-track {
        background: #d5dbe8;
        border-radius: 8px;
        height: 16px;
        overflow: hidden;
        margin-bottom: 8px;
      }
      #bar {
        background: #2b5cff;
        height: 100%;
        width: 0%;
        border-radius: 8px;
      }
      #progress {
        text-align: center;
        color: #5a6480;
        margin-bottom: 24px;
      }
      #board {
        list-style: none;
        padding: 0;
        margin: 0 0 24px;
      }
      #board li {
        display: flex;
        justify-content: space-between;
        align-items: center;
        background: white;
        border: 1px solid #d5dbe8;
        border-radius: 8px;
        padding: 12px 14px;
        margin-bottom: 8px;
      }
      #board li.done {
        text-decoration: line-through;
        color: #9aa5c2;
        background: #f7f8fc;
      }
      button {
        background: #2b5cff;
        color: white;
        border: none;
        border-radius: 6px;
        padding: 8px 14px;
        cursor: pointer;
      }
      #certificate {
        text-align: center;
        margin-top: 20px;
      }
    </style>
  </head>
  <body>
    <h1>My CS50 Journey</h1>
    <div id="progress-track">
      <div id="bar"></div>
    </div>
    <p id="progress">0 / 6 topics (0%)</p>
    <ul id="board"></ul>
    <div id="certificate"></div>
    <script src="script.js"></script>
  </body>
</html>
```

## Problem

Create a My CS50 Journey board. Focus on the JavaScript only.  

## Requirements

## JavaScript Logic

When the page loads, your script must:  

1. Create let topics with these 6 topics (all done: false ): HTML, CSS, Flexbox, JavaScript Basics, Arrays & Functions, DOM & BOM
2. Write a function updateProgress() that:
   - Counts done topics with filter

   - Updates #progress text, for example 3 / 6 topics (50%)
   - Sets the bar width style to the percent using Math.round

   - If all topics are done, shows a certificate in #certificate with Certificate Unlocked and today’s date
   - If not all are done, keeps #certificate empty

3. Build the list once with forEach : each topic becomes an li with the title and a Done button, then append it to #board
4. When a Done / Undo button is clicked:
   - Flip that topic’s done

   - If done: add class done to the li , button text becomes Undo
   - If not done: remove class done , button text becomes Done

   - Call updateProgress()

5. Call updateProgress() once after building the list

> **Tip:** Build the list once. On each click, update that one `li`, then call `updateProgress()`. For the bar: `percent = Math.round((doneCount / topics.length) * 100)`, then `bar.style.width = percent + "%"`.

## Example

Page loads  

HTML [Done]  
CSS [Done]  
Flexbox [Done]  
JavaScript Basics [Done]  
Arrays & Functions [Done]  
DOM & BOM [Done]  
0 / 6 topics (0%)  
certificate empty  

After Done on HTML, CSS, and Flexbox  

HTML [Undo]  
CSS [Undo]  
Flexbox [Undo]  
JavaScript Basics [Done]  
Arrays & Functions [Done]  
DOM & BOM [Done]  
3 / 6 topics (50%)  
certificate empty  

After all 6 are done  

6 / 6 topics (100%)  
Certificate Unlocked  
12/11/2026  

If you click Undo on one topic, the certificate becomes empty again.  

## Test Your Code

From the `journey-board` directory, run:

```bash
check50 iti-technical-team/problemset/pset/16/journey-board
```

## Submit Your Code

Make sure you are in the `journey-board` directory, then run:

```bash
submit50 iti-technical-team/problemset/pset/16/journey-board
```
