---
title: Lecture Tasks
permalink: /materials/tasks/
---

# Lecture Tasks

Here you can find the lecture-specific tasks and practice exercises for each day of the course.

<style>
.track-header {
    margin-top: 2rem;
    margin-bottom: 1.25rem;
    font-size: 1.25rem;
    font-weight: 600;
    border-bottom: 1px solid var(--bs-border-color);
    padding-bottom: 0.5rem;
}
.resource-row {
    display: flex;
    padding: 1rem 1.25rem;
    margin-bottom: 0.75rem;
    background-color: rgba(var(--bs-body-color-rgb), 0.02);
    border: 1px solid var(--bs-border-color);
    border-radius: 6px;
    transition: all 0.2s ease;
}
.resource-row:hover {
    background-color: rgba(var(--bs-body-color-rgb), 0.04);
    border-color: rgba(var(--bs-body-color-rgb), 0.15);
}
.track-foundations {
    border-left: 4px solid #e74c3c;
}
.track-algorithms {
    border-left: 4px solid #2ecc71;
}
.track-databases {
    border-left: 4px solid #9b59b6;
}
.track-web {
    border-left: 4px solid #3498db;
}
.bg-purple {
    background-color: #9b59b6 !important;
}
.day-title {
    margin: 0 !important;
    padding: 0 !important;
    font-weight: 600;
    font-size: 1.1rem;
    line-height: 1.2 !important;
}
.badge-day {
    min-width: 65px;
    text-align: center;
    font-size: 0.75rem;
    padding: 0.35em 0.65em;
    font-weight: 700;
    border-radius: 4px;
    line-height: 1.2 !important;
    color: #fff !important; /* Keep badge text white */
}
.task-link {
    color: var(--bs-body-color) !important;
    opacity: 0.8;
    text-decoration: none;
    transition: opacity 0.15s ease, color 0.15s ease, padding-left 0.15s ease;
    display: inline-block;
}
.task-link:hover {
    opacity: 1;
    color: var(--bs-link-color) !important;
    padding-left: 4px;
}
.collapse-chevron {
    transition: transform 0.2s ease;
}
.row-header[aria-expanded="true"] .collapse-chevron {
    transform: rotate(180deg);
}
.task-list-container {
    padding-left: calc(65px + 1rem) !important;
}
.row-header {
    cursor: pointer;
}
</style>

<div class="mt-4">
  <h3 class="track-header">Programming Foundations</h3>
  <div class="resource-row track-foundations flex-column align-items-start">
    <div class="d-flex align-items-center justify-content-between w-100 row-header" data-bs-toggle="collapse" data-bs-target="#collapse-day-1" aria-expanded="false">
      <div class="d-flex align-items-center">
        <span class="badge bg-danger badge-day me-3">Day 1</span>
        <h5 class="day-title">Scratch I</h5>
      </div>
      <div class="d-flex align-items-center">
        <span class="text-secondary small me-2">4 Tasks</span>
        <i class="fas fa-chevron-down text-secondary collapse-chevron"></i>
      </div>
    </div>
    <div class="collapse w-100 task-list-container mt-3" id="collapse-day-1">
      <ul class="list-unstyled mb-0">
        <li class="mb-2">
          <a href="{{ '/materials/tasks/day-1/ask-user' | relative_url }}" class="task-link">
            <i class="fas fa-tasks me-2" style="color: #e74c3c;"></i>Task 1: Ask and Print
          </a>
        </li>
        <li class="mb-2">
          <a href="{{ '/materials/tasks/day-1/one-loop' | relative_url }}" class="task-link">
            <i class="fas fa-tasks me-2" style="color: #e74c3c;"></i>Task 2: One Loop
          </a>
        </li>
        <li class="mb-2">
          <a href="{{ '/materials/tasks/day-1/one-function' | relative_url }}" class="task-link">
            <i class="fas fa-tasks me-2" style="color: #e74c3c;"></i>Task 3: One Function
          </a>
        </li>
        <li class="mb-2">
          <a href="{{ '/materials/tasks/day-1/one-condition' | relative_url }}" class="task-link">
            <i class="fas fa-tasks me-2" style="color: #e74c3c;"></i>Task 4: One Condition
          </a>
        </li>
      </ul>
    </div>
  </div>
  <div class="resource-row track-foundations flex-column align-items-start">
    <div class="d-flex align-items-center justify-content-between w-100 row-header" data-bs-toggle="collapse" data-bs-target="#collapse-day-2" aria-expanded="false">
      <div class="d-flex align-items-center">
        <span class="badge bg-danger badge-day me-3">Day 2</span>
        <h5 class="day-title">Scratch II</h5>
      </div>
      <div class="d-flex align-items-center">
        <span class="text-secondary small me-2">3 Tasks</span>
        <i class="fas fa-chevron-down text-secondary collapse-chevron"></i>
      </div>
    </div>
    <div class="collapse w-100 task-list-container mt-3" id="collapse-day-2">
      <ul class="list-unstyled mb-0">
        <li class="mb-2">
          <a href="{{ '/materials/tasks/day-2/odd-numbers' | relative_url }}" class="task-link">
            <i class="fas fa-tasks me-2" style="color: #e74c3c;"></i>Task 1: Odd Numbers
          </a>
        </li>
        <li class="mb-2">
          <a href="{{ '/materials/tasks/day-2/space-sound' | relative_url }}" class="task-link">
            <i class="fas fa-tasks me-2" style="color: #e74c3c;"></i>Task 2: Space Sound
          </a>
        </li>
        <li class="mb-2">
          <a href="{{ '/materials/tasks/day-2/scratch-age-in-days' | relative_url }}" class="task-link">
            <i class="fas fa-tasks me-2" style="color: #e74c3c;"></i>Task 3: Age in Days (Scratch)
          </a>
        </li>
      </ul>
    </div>
  </div>
  <div class="resource-row track-foundations flex-column align-items-start">
    <div class="d-flex align-items-center justify-content-between w-100 row-header" data-bs-toggle="collapse" data-bs-target="#collapse-day-3" aria-expanded="false">
      <div class="d-flex align-items-center">
        <span class="badge bg-danger badge-day me-3">Day 3</span>
        <h5 class="day-title">C++ Basics I</h5>
      </div>
      <div class="d-flex align-items-center">
        <span class="text-secondary small me-2">7 Tasks</span>
        <i class="fas fa-chevron-down text-secondary collapse-chevron"></i>
      </div>
    </div>
    <div class="collapse w-100 task-list-container mt-3" id="collapse-day-3">
      <ul class="list-unstyled mb-0">
        <li class="mb-2">
          <a href="{{ '/materials/tasks/day-3/calculator' | relative_url }}" class="task-link">
            <i class="fas fa-tasks me-2" style="color: #e74c3c;"></i>Task 1: Calculator
          </a>
        </li>
        <li class="mb-2">
          <a href="{{ '/materials/tasks/day-3/rectangle-area' | relative_url }}" class="task-link">
            <i class="fas fa-tasks me-2" style="color: #e74c3c;"></i>Task 2: Rectangle Area
          </a>
        </li>
        <li class="mb-2">
          <a href="{{ '/materials/tasks/day-3/circle' | relative_url }}" class="task-link">
            <i class="fas fa-tasks me-2" style="color: #e74c3c;"></i>Task 3: Circle Properties
          </a>
        </li>
        <li class="mb-2">
          <a href="{{ '/materials/tasks/day-3/compare-numbers' | relative_url }}" class="task-link">
            <i class="fas fa-tasks me-2" style="color: #e74c3c;"></i>Task 4: Compare Numbers
          </a>
        </li>
        <li class="mb-2">
          <a href="{{ '/materials/tasks/day-3/yes-no' | relative_url }}" class="task-link">
            <i class="fas fa-tasks me-2" style="color: #e74c3c;"></i>Task 5: Yes or No
          </a>
        </li>
        <li class="mb-2">
          <a href="{{ '/materials/tasks/day-3/guess-number' | relative_url }}" class="task-link">
            <i class="fas fa-tasks me-2" style="color: #e74c3c;"></i>Task 6: Guess Number Type
          </a>
        </li>
        <li class="mb-2">
          <a href="{{ '/materials/tasks/day-3/min-max' | relative_url }}" class="task-link">
            <i class="fas fa-tasks me-2" style="color: #e74c3c;"></i>Task 7: Min Max of Three
          </a>
        </li>
      </ul>
    </div>
  </div>
  <div class="resource-row track-foundations flex-column align-items-start">
    <div class="d-flex align-items-center justify-content-between w-100 row-header" data-bs-toggle="collapse" data-bs-target="#collapse-day-4" aria-expanded="false">
      <div class="d-flex align-items-center">
        <span class="badge bg-danger badge-day me-3">Day 4</span>
        <h5 class="day-title">C++ Basics II</h5>
      </div>
      <div class="d-flex align-items-center">
        <span class="text-secondary small me-2">4 Tasks</span>
        <i class="fas fa-chevron-down text-secondary collapse-chevron"></i>
      </div>
    </div>
    <div class="collapse w-100 task-list-container mt-3" id="collapse-day-4">
      <ul class="list-unstyled mb-0">
        <li class="mb-2">
          <a href="{{ '/materials/tasks/day-4/hashes' | relative_url }}" class="task-link">
            <i class="fas fa-tasks me-2" style="color: #e74c3c;"></i>Task 1: Hashes
          </a>
        </li>
        <li class="mb-2">
          <a href="{{ '/materials/tasks/day-4/min-function' | relative_url }}" class="task-link">
            <i class="fas fa-tasks me-2" style="color: #e74c3c;"></i>Task 2: Minimum Function
          </a>
        </li>
        <li class="mb-2">
          <a href="{{ '/materials/tasks/day-4/print-hello' | relative_url }}" class="task-link">
            <i class="fas fa-tasks me-2" style="color: #e74c3c;"></i>Task 3: Hello Loop Function
          </a>
        </li>
        <li class="mb-2">
          <a href="{{ '/materials/tasks/day-4/even-odd' | relative_url }}" class="task-link">
            <i class="fas fa-tasks me-2" style="color: #e74c3c;"></i>Task 4: Even or Odd Function
          </a>
        </li>
      </ul>
    </div>
  </div>
  <div class="resource-row track-foundations flex-column align-items-start">
    <div class="d-flex align-items-center justify-content-between w-100 row-header" data-bs-toggle="collapse" data-bs-target="#collapse-day-5" aria-expanded="false">
      <div class="d-flex align-items-center">
        <span class="badge bg-danger badge-day me-3">Day 5</span>
        <h5 class="day-title">Arrays</h5>
      </div>
      <div class="d-flex align-items-center">
        <span class="text-secondary small me-2">3 Tasks</span>
        <i class="fas fa-chevron-down text-secondary collapse-chevron"></i>
      </div>
    </div>
    <div class="collapse w-100 task-list-container mt-3" id="collapse-day-5">
      <ul class="list-unstyled mb-0">
        <li class="mb-2">
          <a href="{{ '/materials/tasks/day-5/scores-greater-than-10' | relative_url }}" class="task-link">
            <i class="fas fa-tasks me-2" style="color: #e74c3c;"></i>Task 1: Scores Greater than 10
          </a>
        </li>
        <li class="mb-2">
          <a href="{{ '/materials/tasks/day-5/score-average' | relative_url }}" class="task-link">
            <i class="fas fa-tasks me-2" style="color: #e74c3c;"></i>Task 2: Score Average
          </a>
        </li>
        <li class="mb-2">
          <a href="{{ '/materials/tasks/day-5/sort-descending' | relative_url }}" class="task-link">
            <i class="fas fa-tasks me-2" style="color: #e74c3c;"></i>Task 3: Sort Descending
          </a>
        </li>
      </ul>
    </div>
  </div>
  <div class="resource-row track-foundations flex-column align-items-start">
    <div class="d-flex align-items-center justify-content-between w-100 row-header" data-bs-toggle="collapse" data-bs-target="#collapse-day-6" aria-expanded="false">
      <div class="d-flex align-items-center">
        <span class="badge bg-danger badge-day me-3">Day 6</span>
        <h5 class="day-title">Strings</h5>
      </div>
      <div class="d-flex align-items-center">
        <span class="text-secondary small me-2">4 Tasks</span>
        <i class="fas fa-chevron-down text-secondary collapse-chevron"></i>
      </div>
    </div>
    <div class="collapse w-100 task-list-container mt-3" id="collapse-day-6">
      <ul class="list-unstyled mb-0">
        <li class="mb-2">
          <a href="{{ '/materials/tasks/day-6/substring-extractor' | relative_url }}" class="task-link">
            <i class="fas fa-tasks me-2" style="color: #e74c3c;"></i>Task 1: Substring Extractor
          </a>
        </li>
        <li class="mb-2">
          <a href="{{ '/materials/tasks/day-6/word-search' | relative_url }}" class="task-link">
            <i class="fas fa-tasks me-2" style="color: #e74c3c;"></i>Task 2: Word Search
          </a>
        </li>
        <li class="mb-2">
          <a href="{{ '/materials/tasks/day-6/censor-word' | relative_url }}" class="task-link">
            <i class="fas fa-tasks me-2" style="color: #e74c3c;"></i>Task 3: Censor Word
          </a>
        </li>
        <li class="mb-2">
          <a href="{{ '/materials/tasks/day-6/remove-vowels' | relative_url }}" class="task-link">
            <i class="fas fa-tasks me-2" style="color: #e74c3c;"></i>Task 4: Remove Vowels
          </a>
        </li>
      </ul>
    </div>
  </div>
  <h3 class="track-header">Algorithms & Data Structures</h3>
  <div class="resource-row track-algorithms flex-column align-items-start">
    <div class="d-flex align-items-center justify-content-between w-100 row-header" data-bs-toggle="collapse" data-bs-target="#collapse-day-7" aria-expanded="false">
      <div class="d-flex align-items-center">
        <span class="badge bg-success badge-day me-3">Day 7</span>
        <h5 class="day-title">Algorithms I</h5>
      </div>
      <div class="d-flex align-items-center">
        <span class="text-secondary small me-2">4 Tasks</span>
        <i class="fas fa-chevron-down text-secondary collapse-chevron"></i>
      </div>
    </div>
    <div class="collapse w-100 task-list-container mt-3" id="collapse-day-7">
      <ul class="list-unstyled mb-0">
        <li class="mb-2">
          <a href="{{ '/materials/tasks/day-7/count-even' | relative_url }}" class="task-link">
            <i class="fas fa-tasks me-2" style="color: #2ecc71;"></i>Task 1: Count Even Numbers
          </a>
        </li>
        <li class="mb-2">
          <a href="{{ '/materials/tasks/day-7/find-minimum' | relative_url }}" class="task-link">
            <i class="fas fa-tasks me-2" style="color: #2ecc71;"></i>Task 2: Find Minimum
          </a>
        </li>
        <li class="mb-2">
          <a href="{{ '/materials/tasks/day-7/first-occurrence' | relative_url }}" class="task-link">
            <i class="fas fa-tasks me-2" style="color: #2ecc71;"></i>Task 3: Find First Occurrence
          </a>
        </li>
        <li class="mb-2">
          <a href="{{ '/materials/tasks/day-7/smallest-greater' | relative_url }}" class="task-link">
            <i class="fas fa-tasks me-2" style="color: #2ecc71;"></i>Task 4: Find Smallest Element Greater Than
          </a>
        </li>
      </ul>
    </div>
  </div>
  <div class="resource-row track-algorithms flex-column align-items-start">
    <div class="d-flex align-items-center justify-content-between w-100 row-header" data-bs-toggle="collapse" data-bs-target="#collapse-day-8" aria-expanded="false">
      <div class="d-flex align-items-center">
        <span class="badge bg-success badge-day me-3">Day 8</span>
        <h5 class="day-title">Algorithms II</h5>
      </div>
      <div class="d-flex align-items-center">
        <span class="text-secondary small me-2">4 Tasks</span>
        <i class="fas fa-chevron-down text-secondary collapse-chevron"></i>
      </div>
    </div>
    <div class="collapse w-100 task-list-container mt-3" id="collapse-day-8">
      <ul class="list-unstyled mb-0">
        <li class="mb-2">
          <a href="{{ '/materials/tasks/day-8/largest-smallest' | relative_url }}" class="task-link">
            <i class="fas fa-tasks me-2" style="color: #2ecc71;"></i>Task 1: Find Largest and Smallest Element
          </a>
        </li>
        <li class="mb-2">
          <a href="{{ '/materials/tasks/day-8/is-sorted' | relative_url }}" class="task-link">
            <i class="fas fa-tasks me-2" style="color: #2ecc71;"></i>Task 2: Determine if Array is Sorted
          </a>
        </li>
        <li class="mb-2">
          <a href="{{ '/materials/tasks/day-8/insertion-sort-swaps' | relative_url }}" class="task-link">
            <i class="fas fa-tasks me-2" style="color: #2ecc71;"></i>Task 3: Count Insertion Sort Swaps
          </a>
        </li>
        <li class="mb-2">
          <a href="{{ '/materials/tasks/day-8/find-duplicates' | relative_url }}" class="task-link">
            <i class="fas fa-tasks me-2" style="color: #2ecc71;"></i>Task 4: Find Duplicate Elements
          </a>
        </li>
      </ul>
    </div>
  </div>
  <div class="resource-row track-algorithms flex-column align-items-start">
    <div class="d-flex align-items-center justify-content-between w-100 row-header" data-bs-toggle="collapse" data-bs-target="#collapse-day-9" aria-expanded="false">
      <div class="d-flex align-items-center">
        <span class="badge bg-success badge-day me-3">Day 9</span>
        <h5 class="day-title">DSA (Data Structures & Algorithms)</h5>
      </div>
      <div class="d-flex align-items-center">
        <span class="text-secondary small me-2">3 Tasks</span>
        <i class="fas fa-chevron-down text-secondary collapse-chevron"></i>
      </div>
    </div>
    <div class="collapse w-100 task-list-container mt-3" id="collapse-day-9">
      <ul class="list-unstyled mb-0">
        <li class="mb-2">
          <a href="{{ '/materials/tasks/day-9/vector-remove-even' | relative_url }}" class="task-link">
            <i class="fas fa-tasks me-2" style="color: #2ecc71;"></i>Task 1: Remove Even Numbers (Vector)
          </a>
        </li>
        <li class="mb-2">
          <a href="{{ '/materials/tasks/day-9/reverse-string' | relative_url }}" class="task-link">
            <i class="fas fa-tasks me-2" style="color: #2ecc71;"></i>Task 2: Reverse a String (Stack)
          </a>
        </li>
        <li class="mb-2">
          <a href="{{ '/materials/tasks/day-9/queue-line' | relative_url }}" class="task-link">
            <i class="fas fa-tasks me-2" style="color: #2ecc71;"></i>Task 3: Simulate a Line of People (Queue)
          </a>
        </li>
      </ul>
    </div>
  </div>
  <h3 class="track-header">Databases</h3>
  <div class="resource-row track-databases flex-column align-items-start">
    <div class="d-flex align-items-center justify-content-between w-100 row-header" data-bs-toggle="collapse" data-bs-target="#collapse-day-10" aria-expanded="false">
      <div class="d-flex align-items-center">
        <span class="badge bg-purple badge-day me-3">Day 10</span>
        <h5 class="day-title">Python & CSV</h5>
      </div>
      <div class="d-flex align-items-center">
        <span class="text-secondary small me-2">3 Tasks</span>
        <i class="fas fa-chevron-down text-secondary collapse-chevron"></i>
      </div>
    </div>
    <div class="collapse w-100 task-list-container mt-3" id="collapse-day-10">
      <ul class="list-unstyled mb-0">
        <li class="mb-2">
          <a href="{{ '/materials/tasks/day-10/csv-reader' | relative_url }}" class="task-link">
            <i class="fas fa-tasks me-2" style="color: #9b59b6;"></i>Task 1: Read CSV Problem Column
          </a>
        </li>
        <li class="mb-2">
          <a href="{{ '/materials/tasks/day-10/csv-dictreader' | relative_url }}" class="task-link">
            <i class="fas fa-tasks me-2" style="color: #9b59b6;"></i>Task 2: Count Languages with DictReader
          </a>
        </li>
        <li class="mb-2">
          <a href="{{ '/materials/tasks/day-10/csv-sorted' | relative_url }}" class="task-link">
            <i class="fas fa-tasks me-2" style="color: #9b59b6;"></i>Task 3: Sort Language Frequencies
          </a>
        </li>
      </ul>
    </div>
  </div>
  <div class="resource-row track-databases flex-column align-items-start">
    <div class="d-flex align-items-center justify-content-between w-100 row-header" data-bs-toggle="collapse" data-bs-target="#collapse-day-11" aria-expanded="false">
      <div class="d-flex align-items-center">
        <span class="badge bg-purple badge-day me-3">Day 11</span>
        <h5 class="day-title">SQL</h5>
      </div>
      <div class="d-flex align-items-center">
        <span class="text-secondary small me-2">5 Tasks</span>
        <i class="fas fa-chevron-down text-secondary collapse-chevron"></i>
      </div>
    </div>
    <div class="collapse w-100 task-list-container mt-3" id="collapse-day-11">
      <ul class="list-unstyled mb-0">
        <li class="mb-2">
          <a href="{{ '/materials/tasks/day-11/usa-customers' | relative_url }}" class="task-link">
            <i class="fas fa-tasks me-2" style="color: #9b59b6;"></i>Task 1: Retrieve USA Customers
          </a>
        </li>
        <li class="mb-2">
          <a href="{{ '/materials/tasks/day-11/order-amount' | relative_url }}" class="task-link">
            <i class="fas fa-tasks me-2" style="color: #9b59b6;"></i>Task 2: Filter Orders by Amount
          </a>
        </li>
        <li class="mb-2">
          <a href="{{ '/materials/tasks/day-11/j-customers' | relative_url }}" class="task-link">
            <i class="fas fa-tasks me-2" style="color: #9b59b6;"></i>Task 3: Find Customers Starting with J
          </a>
        </li>
        <li class="mb-2">
          <a href="{{ '/materials/tasks/day-11/total-spent' | relative_url }}" class="task-link">
            <i class="fas fa-tasks me-2" style="color: #9b59b6;"></i>Task 4: Calculate Total Spent
          </a>
        </li>
        <li class="mb-2">
          <a href="{{ '/materials/tasks/day-11/customer-orders' | relative_url }}" class="task-link">
            <i class="fas fa-tasks me-2" style="color: #9b59b6;"></i>Task 5: Display Customer Orders
          </a>
        </li>
      </ul>
    </div>
  </div>
  <h3 class="track-header">Web Development</h3>
  <div class="resource-row track-web flex-column align-items-start">
    <div class="d-flex align-items-center justify-content-between w-100 row-header" data-bs-toggle="collapse" data-bs-target="#collapse-day-12" aria-expanded="false">
      <div class="d-flex align-items-center">
        <span class="badge bg-primary badge-day me-3">Day 12</span>
        <h5 class="day-title">HTML</h5>
      </div>
      <div class="d-flex align-items-center">
        <span class="text-secondary small me-2">3 Tasks</span>
        <i class="fas fa-chevron-down text-secondary collapse-chevron"></i>
      </div>
    </div>
    <div class="collapse w-100 task-list-container mt-3" id="collapse-day-12">
      <ul class="list-unstyled mb-0">
        <li class="mb-2">
          <a href="{{ '/materials/tasks/day-12/about-me' | relative_url }}" class="task-link">
            <i class="fas fa-tasks me-2" style="color: #3498db;"></i>Task 1: About Me Card
          </a>
        </li>
        <li class="mb-2">
          <a href="{{ '/materials/tasks/day-12/course-catalog' | relative_url }}" class="task-link">
            <i class="fas fa-tasks me-2" style="color: #3498db;"></i>Task 2: Course Catalog
          </a>
        </li>
        <li class="mb-2">
          <a href="{{ '/materials/tasks/day-12/course-registration' | relative_url }}" class="task-link">
            <i class="fas fa-tasks me-2" style="color: #3498db;"></i>Task 3: Course Registration Page
          </a>
        </li>
      </ul>
    </div>
  </div>
  <div class="resource-row track-web flex-column align-items-start">
    <div class="d-flex align-items-center justify-content-between w-100 row-header" data-bs-toggle="collapse" data-bs-target="#collapse-day-13" aria-expanded="false">
      <div class="d-flex align-items-center">
        <span class="badge bg-primary badge-day me-3">Day 13</span>
        <h5 class="day-title">CSS</h5>
      </div>
      <div class="d-flex align-items-center">
        <span class="text-secondary small me-2">3 Tasks</span>
        <i class="fas fa-chevron-down text-secondary collapse-chevron"></i>
      </div>
    </div>
    <div class="collapse w-100 task-list-container mt-3" id="collapse-day-13">
      <ul class="list-unstyled mb-0">
        <li class="mb-2">
          <a href="{{ '/materials/tasks/day-13/welcome-box' | relative_url }}" class="task-link">
            <i class="fas fa-tasks me-2" style="color: #3498db;"></i>Task 1: Welcome Box
          </a>
        </li>
        <li class="mb-2">
          <a href="{{ '/materials/tasks/day-13/daily-quote' | relative_url }}" class="task-link">
            <i class="fas fa-tasks me-2" style="color: #3498db;"></i>Task 2: Daily Quote
          </a>
        </li>
        <li class="mb-2">
          <a href="{{ '/materials/tasks/day-13/site-header' | relative_url }}" class="task-link">
            <i class="fas fa-tasks me-2" style="color: #3498db;"></i>Task 3: Site Header
          </a>
        </li>
      </ul>
    </div>
  </div>
  <div class="resource-row track-web flex-column align-items-start">
    <div class="d-flex align-items-center justify-content-between w-100 row-header" data-bs-toggle="collapse" data-bs-target="#collapse-day-14" aria-expanded="false">
      <div class="d-flex align-items-center">
        <span class="badge bg-primary badge-day me-3">Day 14</span>
        <h5 class="day-title">JavaScript I</h5>
      </div>
      <div class="d-flex align-items-center">
        <span class="text-secondary small me-2">3 Tasks</span>
        <i class="fas fa-chevron-down text-secondary collapse-chevron"></i>
      </div>
    </div>
    <div class="collapse w-100 task-list-container mt-3" id="collapse-day-14">
      <ul class="list-unstyled mb-0">
        <li class="mb-2">
          <a href="{{ '/materials/tasks/day-14/nile-ticket' | relative_url }}" class="task-link">
            <i class="fas fa-tasks me-2" style="color: #3498db;"></i>Task 1: Nile Screen Ticket
          </a>
        </li>
        <li class="mb-2">
          <a href="{{ '/materials/tasks/day-14/handle-cleaner' | relative_url }}" class="task-link">
            <i class="fas fa-tasks me-2" style="color: #3498db;"></i>Task 2: Handle Cleaner
          </a>
        </li>
        <li class="mb-2">
          <a href="{{ '/materials/tasks/day-14/lab-door' | relative_url }}" class="task-link">
            <i class="fas fa-tasks me-2" style="color: #3498db;"></i>Task 3: Lab Door
          </a>
        </li>
      </ul>
    </div>
  </div>
  <div class="resource-row track-web flex-column align-items-start">
    <div class="d-flex align-items-center justify-content-between w-100 row-header" data-bs-toggle="collapse" data-bs-target="#collapse-day-15" aria-expanded="false">
      <div class="d-flex align-items-center">
        <span class="badge bg-primary badge-day me-3">Day 15</span>
        <h5 class="day-title">JavaScript II</h5>
      </div>
      <div class="d-flex align-items-center">
        <span class="text-secondary small me-2">3 Tasks</span>
        <i class="fas fa-chevron-down text-secondary collapse-chevron"></i>
      </div>
    </div>
    <div class="collapse w-100 task-list-container mt-3" id="collapse-day-15">
      <ul class="list-unstyled mb-0">
        <li class="mb-2">
          <a href="{{ '/materials/tasks/day-15/office-queue' | relative_url }}" class="task-link">
            <i class="fas fa-tasks me-2" style="color: #3498db;"></i>Task 1: Office Hour Queue
          </a>
        </li>
        <li class="mb-2">
          <a href="{{ '/materials/tasks/day-15/quiz-review' | relative_url }}" class="task-link">
            <i class="fas fa-tasks me-2" style="color: #3498db;"></i>Task 2: Quiz Review Pass
          </a>
        </li>
        <li class="mb-2">
          <a href="{{ '/materials/tasks/day-15/pricing-helpers' | relative_url }}" class="task-link">
            <i class="fas fa-tasks me-2" style="color: #3498db;"></i>Task 3: Pricing Helpers
          </a>
        </li>
      </ul>
    </div>
  </div>
  <div class="resource-row track-web flex-column align-items-start">
    <div class="d-flex align-items-center justify-content-between w-100 row-header" data-bs-toggle="collapse" data-bs-target="#collapse-day-16" aria-expanded="false">
      <div class="d-flex align-items-center">
        <span class="badge bg-primary badge-day me-3">Day 16</span>
        <h5 class="day-title">JavaScript III</h5>
      </div>
      <div class="d-flex align-items-center">
        <span class="text-secondary small me-2">3 Tasks</span>
        <i class="fas fa-chevron-down text-secondary collapse-chevron"></i>
      </div>
    </div>
    <div class="collapse w-100 task-list-container mt-3" id="collapse-day-16">
      <ul class="list-unstyled mb-0">
        <li class="mb-2">
          <a href="{{ '/materials/tasks/day-16/lamp-switch' | relative_url }}" class="task-link">
            <i class="fas fa-tasks me-2" style="color: #3498db;"></i>Task 1: Lamp Switch
          </a>
        </li>
        <li class="mb-2">
          <a href="{{ '/materials/tasks/day-16/name-badge' | relative_url }}" class="task-link">
            <i class="fas fa-tasks me-2" style="color: #3498db;"></i>Task 2: Live Name Badge
          </a>
        </li>
        <li class="mb-2">
          <a href="{{ '/materials/tasks/day-16/remember-me' | relative_url }}" class="task-link">
            <i class="fas fa-tasks me-2" style="color: #3498db;"></i>Task 3: Remember Me
          </a>
        </li>
      </ul>
    </div>
  </div>
</div>
