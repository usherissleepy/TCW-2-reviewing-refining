# 🧠 Technical Communication Workshop

**Goal:** Strengthen your ability to communicate technical ideas clearly, accurately, and engagingly — through reviewing past examples and applying feedback to your next SR assignment.

## 🕐 Agenda Overview

| Time | Segment | Description |
|------|---------|-------------|
| 0:00–0:10 | Opening & Data Review | Review high-level results and common feedback trends from SR-0-1 and SR-1-1. |
| 0:10–0:25 | Practice: Evaluating Sample Responses | Students analyze 2 sample responses and identify positives & negatives based on the scoring rubric. |
| 0:25–0:40 | Debrief & Group Discussion | Share key takeaways: what distinguishes a "3" from a "2" or "1"? |
| 0:40–1:00 | Launch: New Assignment (SR-2-1) | Introduce new prompt on arrays vs. objects. Model how to start and set students up for success. |

## 🧾 1. Opening: Score & Feedback Trends (10 min)

### Why we do SR Assignments
SR assignments are not just about knowing content — they test your ability to explain, structure, and present technical information clearly and professionally.

### Score Overview

| Assignment | 100% | 83% | 67% | 50% | 33% | 0% |
|------------|------|-----|-----|-----|-----|-----|
| SR-1-1 | 9 | — | ~16 | — | 2 | 8 |
| SR-0-1 | 2 | ~21 | ~8 | 2 | — | 8 |

### Observed Strengths (High Scorers)
✅ Addressed all parts of the prompt  
✅ Accurate and functional examples  
✅ Clear structure and markdown formatting  
✅ Professional tone and creative metaphors that clarified technical ideas  

### Observed Gaps (Mid-tier or Low Scorers)
⚠️ Missing required parts (definitions, MDN citation, invocation)  
⚠️ Technical inaccuracies or sloppy syntax  
⚠️ Weak structure or incomplete explanations  
⚠️ Distracting grammar/formatting issues  

### Representative Feedback Examples

**Positive Note:**
> "Functional JavaScript with thorough explanation — clear analogy (wedding invitation)."

**Improvement Note:**
> "Add MDN citation and demonstrate function invocation."

---

## ⚠️ Common Weaknesses and Model Revisions

### ⚠️ Missing Required Parts

**Example of a weak response:**

> A function is something that does something in JavaScript.

**What’s missing:**
- No definition in their own words
- No MDN citation or link
- No code example or invocation

**Revised model response:**

A function is a reusable block of code that performs a specific task when invoked.  
According to [MDN](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Guide/Functions), functions let you structure code for reuse and organization.  

```js
function greet(name) {
  return `Hello, ${name}!`;
}

console.log(greet("Marcy")); // "Hello, Marcy!"
```

---

### ⚠️ Technical Inaccuracies or Sloppy Syntax

**Example of a weak response:**

```js
const num = [1, 2, 3]
num.push = 4
console.log(num)
```

**What’s wrong:**
- Misunderstands how `.push()` works (assigning instead of invoking)
- No explanation of why `.push()` is used

**Revised model response:**

```js
const num = [1, 2, 3];
num.push(4);
console.log(num); // [1, 2, 3, 4]
```

Explanation: The `.push()` method adds an element to the end of an array. It must be invoked with parentheses, not assigned.

---

### ⚠️ Weak Structure or Incomplete Explanations

**Example of a weak response:**

> A loop repeats code.  
> Example: for loop runs stuff.  

**What’s missing:**
- No context (why loops are useful)
- No clear formatting or walkthrough
- Example isn’t tied to an explanation

**Revised model response:**

A loop lets you repeat a block of code multiple times without writing it out manually.  
For example, this `for` loop counts from 1 to 5:

```js
for (let i = 1; i <= 5; i++) {
  console.log(i);
}
```

This runs the code inside the loop 5 times, logging the numbers 1 through 5.

---

### ⚠️ Distracting Grammar / Formatting Issues

**Example of a weak response:**

```md
a Variable its when you like put a info in like a box or container. 
let a = ‘dog’
const name = “tommy”
```

**What’s wrong:**
- Grammar is inconsistent
- Code formatting is uneven
- No explanation of why you might use `let` vs. `const`

**Revised model response:**

A variable stores data so we can reuse it later in our code.  
In JavaScript, we often use `let` or `const` to declare variables.

```js
let animal = "dog";
const name = "Tommy";
```

Use `let` when you plan to change a value, and `const` when you don’t.

---

## 💬 2. Practice: Evaluate 2 Sample Responses (15 min)

### Instructions

In groups, review two sample SR responses (one strong, one weaker).

Use the checklist below to evaluate each.

Write one short paragraph per response:
- What worked well?
- What could be improved?
- How would you score it (0–3)?

### Feedback Areas to Use
- **Content Quality:** clarity, completeness, accuracy
- **Audience Fit:** terms explained, language level appropriate
- **Structure:** logical flow, organization, transitions
- **Engagement:** examples, analogies, real-world tie-ins
- **Tone/Style:** professional formatting, markdown
- **Mechanics:** grammar/spelling consistency

---

## 🧩 Sample Responses for Practice Activity

### PART 1 — SR-0-1 Example: Git Workflow Metaphor

**Prompt:**
> Explain how git status, git add, and git commit -m work together in a Git workflow. Create a short metaphor that helps a new programmer understand the relationship between these commands. Include a brief explanation of your metaphor and one example command sequence.

#### 🟢 Strong Response (3/3)

```md
### Understanding the Git Workflow

In Git, three commands — `git status`, `git add`, and `git commit -m` — help you track and save your work in stages.

- **`git status`** tells you what's changed in your working directory.
- **`git add`** stages those changes, preparing them for a commit.
- **`git commit -m "message"`** saves a snapshot of the staged changes to your repository history.

### 🎻 Metaphor: The Orchestra Rehearsal

Think of your project like an orchestra:
- `git status` is the **conductor checking** which musicians (files) are ready.
- `git add` is the **musicians tuning up and getting on stage** — they're now ready to perform.
- `git commit -m` is the **performance** — you're recording the final version for the archive.

### 💻 Example


git status  
git add index.html style.css  
git commit -m "Add homepage layout"


This sequence checks your current work, stages the relevant files, and permanently saves that version.

Each command plays a role in keeping your codebase organized and your project history meaningful.
```

**Strengths to Highlight:**
- ✅ *Completeness:* Explains all three commands and their relationship.
- ✅ *Accuracy:* Commands and descriptions are technically correct.
- ✅ *Metaphor Quality:* Coherent, creative, enhances understanding.
- ✅ *Formatting:* Uses markdown structure, code fences, and emphasis effectively.
- ✅ *Tone:* Professional but approachable.

#### 🔴 Weaker Response (1–1.5/3)

```md
Git has three commands you use a lot. You do `git add` and `git commit` and then check with `git status`.  
It's kind of like taking a picture. You add what you want in the frame and commit when you're done.

`git add file.txt`
`git commit -m done`
```

**Areas for Improvement:**
- ⚠️ Inaccurate sequence: The workflow order is wrong — git status should come first.
- ⚠️ Incomplete metaphor: The "picture" analogy is underdeveloped; doesn't explain what git status represents.
- ⚠️ Minimal explanation: Commands are listed but not clearly defined.
- ⚠️ Formatting: No headings, missing code fences, unclear structure.
- ⚠️ Tone: Casual and vague ("you do this and that"), lacking professional precision.

### PART 2 — SR-1-1 Example: Arrow Function Definition

**Prompt:**
> Define an arrow function in JavaScript. Include a code example and explain how it differs from a regular function declaration.

#### 🟢 Strong Response (3/3)

```md
### Arrow Functions in JavaScript

An **arrow function** is a concise way to write a function expression.  
It's introduced in ES6 and often used for short, single-purpose callbacks.

```js
const greet = name => `Hello, ${name}!`
```

This arrow function takes one parameter and returns a string.

Key Difference: Arrow functions do not have their own this context — they inherit it from the surrounding scope.
That makes them great for callbacks, but you should avoid them for methods or constructors.

MDN Reference:
[Arrow functions – MDN Docs](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Functions/Arrow_functions)
```

**Strengths to Highlight:**
- ✅ *Accuracy:* Definition and code are correct; includes `this` behavior.
- ✅ *Completeness:* Defines, explains, and distinguishes clearly.
- ✅ *Structure:* Logical flow (definition → example → difference → citation).
- ✅ *Formatting:* Clean markdown, consistent tone, and professional presentation.
- ✅ *Professionalism:* Cites MDN, uses clear voice and organized explanation.

#### 🟡 Mid-Tier Response (2/3)

```md
Arrow functions are a shorter way to write regular functions.


let sum = (a, b) => {
  return a + b
}


They are useful because they take up less space, but sometimes they don't work the same.
For example, they can't do everything that a normal function does.
```

**Areas for Improvement:**
- ⚠️ *Incomplete explanation:* Doesn't specify *how* they differ — missing `this` context or constructor explanation.
- ⚠️ *Lacks citation:* No MDN or credible reference.
- ⚠️ *Formatting:* Code block fine, but missing headings and structure.
- ⚠️ *Tone:* Informal phrasing ("take up less space").
- ✅ *Partial accuracy:* Code itself works and syntax is correct — partial credit for technical functionality.

---

## 🗣️ 3. Debrief Discussion (15 min)

### Group Share Prompts
- What distinguished the 3-point response from the 2-point one?
- How did markdown, tone, or structure affect clarity?
- Which types of feedback from your past SRs do you see reflected here?

### Key Takeaway to Reinforce
Strong technical communication is not just correctness — it's accuracy + clarity + professionalism.

### Guided Discussion Flow

| Step | Instructor Move | Example Questions |
|------|-----------------|-------------------|
| 1 | **Compare** strong vs. weak responses | "What's the first thing you notice about formatting and tone?" |
| 2 | **Identify** feedback areas | "How do clarity, completeness, and accuracy show up in the strong response?" |
| 3 | **Apply** the rubric | "What score would you give the weaker response and why?" |
| 4 | **Connect** to personal writing | "Which of these strengths or mistakes have you made before?" |

---

## 💻 4. Launch: New SR Assignment (20 min)

### Prompt

```js
const usersArray = [
  { id: 214, username: 'Spongebob', password: 'dandelion' },
  { id: 592, username: 'Squidward', password: 'clarinet' },
  { id: 723, username: 'Patrick', password: 'whoareyoupeople???' }
]

const usersObject = {
  Spongebob: { id: 214, username: 'Spongebob', password: 'dandelion' },
  Squidward: { id: 592, username: 'Squidward', password: 'clarinet' },
  Patrick: { id: 723, username: 'Patrick', password: 'whoareyoupeople???' }
}
```

**Question:**
Compare and contrast these two options. Which would you choose and why? What are the tradeoffs of each container?
Consider how each structure affects finding a user, iterating through users, etc.
