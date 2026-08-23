# MASTER BUILD PROMPT — python.detleng.com

## Mission

Build `python.detleng.com` as a complete interactive Python learning platform with **100 locked lessons**.

The central principle is:

> **Learn Python by running Python.**

This is not a normal tutorial site. Each lesson must let the learner read a short explanation, edit code, run Python in the browser, see output, change the code, solve a challenge, check a mini quiz, and mark the lesson complete.

---

# CRITICAL ARCHITECTURE RULE

## DO NOT create 100 HTML lesson pages.

There must be only one shared lesson engine.

Recommended repository structure:

```text
python-detleng/
│
├── index.html
├── lesson.html
├── lessons.js
├── course.js
├── styles.css
├── CNAME
└── README.md
```

Optional later structure if `lessons.js` becomes too large:

```text
data/
├── lessons-01-10.js
├── lessons-11-20.js
├── lessons-21-30.js
...
└── lessons-91-100.js
```

These are **lesson data files, not separate web pages**.

All lessons use the same:

```text
lesson.html?id=1
lesson.html?id=2
lesson.html?id=31
lesson.html?id=100
```

`lesson.html` is the single visual/interactive engine.

The lesson ID determines which lesson object is loaded from the lesson data.

---

# LOCKED WEBSITE ARCHITECTURE

## `index.html`

Course homepage containing:

- premium hero
- “Learn Python by running Python”
- 100 Lessons · One Working Lab
- 10 learning stages
- 1–100 lesson navigator
- overall progress
- Continue Learning
- course explanation
- live-code visual/demo
- DeTLeng + AapKaUstaad ecosystem links
- current site `python.detleng.com` included in the ecosystem

## `lesson.html`

One master lesson page containing:

- Lesson X / 100
- lesson stage
- title
- difficulty
- estimated time
- progress
- explanation
- editable code
- Run Python
- Reset Code
- Copy Code
- Clear Output
- actual output
- “What happened?” explanation
- Change It task
- Challenge
- Hint
- Solution
- Mini Quiz
- Complete Lesson
- Previous / Next navigation

## `lessons.js`

Contains the lesson content only.

Example structure:

```js
const lessons = {
  1: {
    title: "Welcome to Python",
    stage: "Foundations",
    level: "Beginner",
    time: "10 min",
    intro: "...",
    explanation: "...",
    starterCode: `print("Hello, Python!")`,
    expectedOutput: `Hello, Python!`,
    lineByLine: [
      "...",
      "..."
    ],
    changeIt: "...",
    challenge: "...",
    hint: "...",
    solution: `...`,
    quiz: {
      question: "...",
      options: ["...", "...", "...", "..."],
      correct: 1,
      explanation: "..."
    }
  }
};
```

Do not put page design inside each lesson object.

---

# BROWSER PYTHON ENGINE

Use one shared browser-side Python runtime such as Pyodide.

Normal lessons should run real Python in the browser.

The engine belongs to the shared lesson page — not to each lesson.

Never place secret API keys in public JavaScript.

If a lesson covers functionality that cannot safely or realistically run in the browser, such as unrestricted operating-system access, subprocesses, sockets, native packages or external-network operations:

- explain the limitation clearly
- teach the real Python concept
- provide safe executable examples where possible
- never fake execution

---

# STUDENT PROGRESS

Use browser `localStorage`.

Store:

- completed lessons
- current lesson
- overall completion percentage
- optional quiz success
- last visited lesson

Suggested keys:

```text
python.detleng.completed
python.detleng.current
python.detleng.lastVisited
```

A lesson must **not** become complete merely because the page was opened.

The learner should interact with the lesson and/or complete the lesson check.

Include:

- Continue Learning
- Reset Progress
- completed lesson ✓
- current lesson indicator
- 1–100 navigator

No login is required for the initial version.

---

# LOCKED LEARNING EXPERIENCE

Every lesson follows:

> **Understand → See → Run → Change → Challenge → Check → Complete**

More specifically:

## 1. Understand

Short, clear explanation.

Do not overwhelm the learner with theory.

## 2. See

Show a small working example.

## 3. Run

The learner can edit and execute the code.

## 4. Understand the Output

Explain what each important line did.

## 5. Change It

Ask the learner to make a small modification and run again.

## 6. Challenge

Give one focused practical task.

## 7. Hint

Hidden until requested.

## 8. Solution

Hidden until requested.

## 9. Mini Quiz

At least one meaningful question checking the lesson concept.

## 10. Complete

Mark lesson complete and direct to the next lesson.

---

# QUALITY RULES FOR EVERY LESSON

Each lesson must:

1. Teach one clear main concept.
2. Contain executable Python wherever technically possible.
3. Use beginner-friendly language appropriate to that lesson's stage.
4. Build naturally on previous lessons.
5. Avoid unexplained advanced syntax.
6. Show expected output when useful.
7. Include a “Change It” interaction.
8. Include a challenge.
9. Include a hint.
10. Include a reviewed solution.
11. Include a mini quiz.
12. Avoid duplicate teaching unless revision is intentional.
13. Keep examples practical and memorable.
14. Never invent Python behaviour.
15. Be technically correct.
16. Keep the visual design untouched unless explicitly instructed.
17. Never create a new HTML page for the lesson.

---

# DESIGN SYSTEM — LOCKED

Do not redesign the site lesson by lesson.

Maintain the shared premium visual identity:

- bright ivory / clean white learning surfaces
- deep emerald / midnight-green main typography
- Python-inspired yellow for primary actions
- cyan for interactive/run states
- coral for challenges
- violet for concepts/quizzes
- mint for success/completion
- strong readable contrast
- generous spacing
- modern editorial typography
- polished desktop and mobile layouts

The site must feel like:

> **Premium digital classroom + live coding laboratory**

Not:

- generic dark coding tutorial
- cluttered LMS
- developer documentation site
- cheap template
- childish school website

Readability is more important than decoration.

---

# RESPONSIVE RULE

Desktop:

```text
Explanation | Code / Output
```

where useful.

Mobile:

```text
Explanation
↓
Code
↓
Run
↓
Output
↓
Challenge
↓
Quiz
```

No horizontal page overflow.

---

# LOCKED 100-LESSON CURRICULUM

Do not rename, reorder, remove or add lessons unless there is a genuine technical reason and it is explicitly approved.

## Foundations

1. Welcome to Python
2. How Python Code Runs
3. Comments & Code Readability
4. Variables
5. Numbers
6. Arithmetic Operators
7. Strings
8. String Operations
9. String Indexing
10. String Slicing

## Input, Text & Decisions

11. Useful String Methods
12. String Formatting
13. Booleans
14. Comparison Operators
15. Logical Operators
16. Getting User Input
17. Type Conversion
18. Your First Mini Calculator
19. If Statements
20. If / Else

## Loops & Logic

21. Elif
22. Nested Conditions
23. Conditional Expressions
24. While Loops
25. For Loops
26. The `range()` Function
27. Break
28. Continue
29. Nested Loops
30. Loop Challenges

## Data Structures

31. Lists
32. List Indexing & Slicing
33. Adding & Removing List Items
34. Sorting and Reversing Lists
35. Looping Through Lists
36. List Comprehensions
37. Tuples
38. Sets
39. Set Operations
40. Dictionaries
41. Reading & Updating Dictionaries
42. Looping Through Dictionaries
43. Nested Data Structures

## Functions & Modules

44. Functions
45. Function Parameters
46. Return Values
47. Default Parameters
48. Keyword Arguments
49. Variable-Length Arguments — `*args`
50. Keyword Variable Arguments — `**kwargs`
51. Scope
52. Lambda Functions
53. Higher-Order Functions
54. `map()`, `filter()` and `zip()`
55. Modules
56. Importing Modules
57. Python Standard Library
58. The `math` Module
59. Random Numbers
60. Dates and Times

## Files & Reliability

61. Working With Files
62. Reading Text Files
63. Writing Text Files
64. CSV Files
65. JSON Data
66. Errors and Exceptions
67. `try`, `except`, `else`, `finally`
68. Raising Your Own Exceptions
69. Debugging Python Code
70. Assertions

## Object-Oriented & Advanced Python

71. Object-Oriented Programming Introduction
72. Creating Classes and Objects
73. Instance Attributes
74. Methods
75. Constructors — `__init__`
76. Class Attributes and Class Methods
77. Inheritance
78. Method Overriding
79. Polymorphism
80. Encapsulation & Properties
81. Magic / Dunder Methods
82. Iterators
83. Generators and `yield`
84. Decorators
85. Context Managers and `with`

## Professional Python

86. Regular Expressions
87. Useful Collections — `Counter`, `defaultdict`, `deque`
88. Type Hints
89. Dataclasses
90. Testing Python Code
91. Project Structure
92. Virtual Environments & Packages
93. Working With APIs
94. Databases With SQLite

## Real Applications

95. CRUD Applications
96. Concurrency Basics
97. Async Python
98. Performance & Pythonic Code
99. Building a Complete Python Application

## Final Project

100. Final Programmer Project

---

# FINAL PROJECT INTENT

The learner begins the course with:

```python
print("Hello")
```

and finishes by combining major course concepts into a real application.

Suggested final application:

## Personal Expense Manager

Potential features:

- add expense
- categories
- totals/statistics
- search/filter
- classes/functions
- error handling
- persistent data
- CSV export
- clean project structure
- tests where appropriate

The exact final project can be refined later without changing Lesson 100's role.

---

# COURSE STAGES

Homepage visually groups the course into:

1. Lessons 01–10 — Foundations
2. Lessons 11–20 — Input & Decisions
3. Lessons 21–30 — Loops & Logic
4. Lessons 31–43 — Data Structures
5. Lessons 44–60 — Functions & Modules
6. Lessons 61–70 — Files & Reliability
7. Lessons 71–85 — Object-Oriented & Advanced Python
8. Lessons 86–94 — Professional Python
9. Lessons 95–99 — Real Applications
10. Lesson 100 — Final Programmer Project

---

# ECOSYSTEM LINKS

Keep the wider ecosystem visible but tasteful.

Include:

- https://www.detleng.com/
- https://solutions.detleng.com/
- https://platform.detleng.com/
- https://insights.detleng.com/
- https://casestudy.detleng.com/
- https://inteligencia.detleng.com/
- https://agents.detleng.com/
- https://automation.detleng.com/
- https://naveed.detleng.com/
- https://mni.detleng.com/
- https://lfds.detleng.com/
- https://qr.detleng.com/
- https://csv.detleng.com/
- https://mcq.detleng.com/
- https://python.detleng.com/
- https://naveed.aapkaustaad.com/
- https://alnoor.aapkaustaad.com/

`python.detleng.com` itself must appear as the current ecosystem site.

Promotion must never interrupt the learning experience.

---

# WORKING METHOD FOR THE AI / DEVELOPER

Work **one lesson at a time**.

For each lesson:

1. Read the locked lesson number/title.
2. Review the previous lesson so progression is natural.
3. Write the lesson data object only.
4. Verify every Python example mentally and, where possible, execute/test it.
5. Check the challenge and solution match.
6. Check the quiz answer is unambiguous.
7. Add the lesson to the existing lesson-data structure.
8. Do not alter shared HTML/CSS unless a genuine engine bug requires it.
9. Do not create a new page.
10. Report exactly what lesson was completed.

After every 10 lessons:

- review progression
- check duplication
- check navigation
- test mobile/desktop shared engine
- test progress saving
- test all runnable examples
- commit a stable milestone

---

# IMPORTANT HAND-OFF RULE

If this repository is given to another AI or developer:

## Their job is CONTENT EXPANSION, not redesign.

They should not:

- replace the homepage
- rebuild the lesson engine
- create 100 HTML pages
- change branding
- change colours arbitrarily
- rewrite the curriculum
- remove ecosystem links
- add paid APIs without approval

They should primarily populate and verify lesson data.

---

# REPOSITORY MILESTONES

Recommended commits:

```text
01-engine-and-design
02-lessons-01-10
03-lessons-11-20
04-lessons-21-30
05-lessons-31-40
06-lessons-41-50
07-lessons-51-60
08-lessons-61-70
09-lessons-71-80
10-lessons-81-90
11-lessons-91-100
12-full-course-qa
```

---

# SUCCESS CONDITION

The finished site must allow a learner to:

> Open one course homepage → choose any lesson → use one shared lesson engine → edit/run real Python → understand the result → solve a challenge → answer a quiz → save progress → move to the next lesson.

No 100-page maintenance problem.

One engine.

One design system.

One curriculum.

100 pieces of lesson content.

# **Learn Python by running Python.**
