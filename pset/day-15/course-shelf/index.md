---
title: "Course Shelf"
---

# Course Shelf

## Objective

Build a page that stores courses as objects in an array, prints labels with a function and a loop, then  
keeps only open courses with filter .  

## Background

### Array of objects

Each course is one object. The shelf is an array of those objects.

```js
let courses = [
  { title: "HTML Basics", hours: 4, open: true },
  { title: "CSS Flex Nav", hours: 3, open: false }
];
console.log(courses[0].title);
```

## Problem Setup

Open [CS50 IDE](https://cs50.dev) and run:  

```bash
cd
mkdir course-shelf
cd course-shelf
code index.html
```

## Problem

Create a Course Shelf page in index.html that lists courses and filters the open ones.  

## Requirements

## HTML Structure

- A page title of Course Shelf
- A heading `<h1>Course Shelf</h1>`

- A `<script>` tag containing your JavaScript logic

## JavaScript Logic

When the page loads, your script must:  

1. Create this array:

   ```js
   let courses = [
     { title: "HTML Basics", hours: 4, open: true },
     { title: "CSS Flex Nav", hours: 3, open: false },
     { title: "JS Power Tools", hours: 5, open: true },
     { title: "Git for Teams", hours: 2, open: true }
   ];
   ```

2. Declare function labelCourse(course) that returns `course.title + " (" + course.hours + "h)"`

3. Use a classic for loop to print a label for every course using labelCourse

4. Use filter to create let openCourses with only courses where open is true , then print `openCourses`

5. Print how many open courses there are ( openCourses.length )

## CSS Styling

- Center the heading
- Style the heading with a custom color
- Set a custom font family and background color on the body

> **Tip:** Inside `filter`, return a yes/no test, for example `course.open === true` (or just `course.open`).

## Example

Labels printed by the loop:  

HTML Basics (4h)  
CSS Flex Nav (3h)  
JS Power Tools (5h)  
Git for Teams (2h)  

Open courses (3 items), then the count:  

```text
[{ title: "HTML Basics", ... }, { title: "JS Power Tools", ... }, { title: "Git for Teams", ... }]
3
```

## Test Your Code

From the `course-shelf` directory, run:

```bash
check50 iti-technical-team/problemset/pset/15/course-shelf
```

## Submit Your Code

Make sure you are in the `course-shelf` directory, then run:

```bash
submit50 iti-technical-team/problemset/pset/15/course-shelf
```
