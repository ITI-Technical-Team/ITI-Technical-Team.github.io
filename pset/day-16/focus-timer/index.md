---
title: "Focus Timer"
---

# Focus Timer

## Objective

Build a focus timer that counts down from 1:00, can be started, paused, and reset, and remembers how  
many rounds you completed.  

## Background

### Showing time as minutes:seconds

Keep the time in one number of seconds, then format it for the screen:

```js
let seconds = 75;
let m = Math.floor(seconds / 60); // 1
let s = seconds % 60; // 15
let text = m + ":" + (s < 10 ? "0" + s : s); // "1:15"
```

## Problem Setup

Open [CS50 IDE](https://cs50.dev) and run:  

```bash
cd
mkdir focus-timer
cd focus-timer
code index.html
code script.js
```

Paste the starter HTML below into `index.html`. Write your logic only in `script.js`.

## Starter HTML

```html
<!DOCTYPE html>
<html lang="en">
  <head>
    <title>Focus Timer</title>
    <style>
      body {
        font-family: Arial, sans-serif;
        background: #eef2ff;
        color: #1b2333;
        text-align: center;
        margin: 0;
        padding: 40px 20px;
      }
      h1 { color: #2b5cff; margin-bottom: 24px; }
      #display {
        font-size: 72px;
        font-weight: bold;
        margin: 20px 0;
      }
      #display.ending { color: #c1266d; }
      .buttons { margin: 20px 0; }
      button {
        background: #2b5cff;
        color: white;
        border: none;
        border-radius: 8px;
        padding: 10px 18px;
        margin: 0 6px;
        font-size: 16px;
        cursor: pointer;
      }
      #rounds, #message { margin-top: 16px; color: #5a6480; }
    </style>
  </head>
  <body>
    <h1>Focus Timer</h1>
    <p id="display">1:00</p>
    <div class="buttons">
      <button id="start">Start</button>
      <button id="pause">Pause</button>
      <button id="reset">Reset</button>
    </div>
    <p id="rounds">Rounds completed: 0</p>
    <p id="message"></p>
    <script src="script.js"></script>
  </body>
</html>
```

## Problem

Create a Focus Timer that runs a 60-second focus round. Focus on the JavaScript only.  

## Requirements

## JavaScript Logic

When the page loads, your script must:  

1. Read "rounds" from localStorage (convert with Number(...) ) and show Rounds completed: followed by the number
2. Start: begins a countdown with setInterval that removes one second every 1000 ms and updates the display. Clicking Start again while the timer runs must not start a second interval
3. Pause: stops the countdown with clearInterval . Start continues from the same time

4. Reset: stops the countdown, sets the time back to 1:00, and clears the message
5. In the last 10 seconds, add a class "ending" to the display (red text). Remove it on Reset
6. When the time reaches 0:00:
   - Stop the interval

   - Show the message Round complete! Take a break.
   - Increase the rounds by 1, save it in localStorage , and update the rounds line

## Example

Page loads → 1:00      Rounds completed: 0  
Click Start → 0:59, 0:58, 0:57 …  
Click Pause at 0:42 → time stays 0:42  
Click Start → continues 0:41, 0:40 …  
At 0:10 → display turns red  
At 0:00 → Round complete! Take a break.   Rounds completed: 1  
Refresh the page → Rounds completed is still 1  

> **Note:** The countdown stops at `0:00` and never goes negative. Clicking Start at `0:00` does nothing until Reset is clicked.

## Test Your Code

From the `focus-timer` directory, run:

```bash
check50 iti-technical-team/problemset/pset/16/focus-timer
```

## Submit Your Code

Make sure you are in the `focus-timer` directory, then run:

```bash
submit50 iti-technical-team/problemset/pset/16/focus-timer
```
