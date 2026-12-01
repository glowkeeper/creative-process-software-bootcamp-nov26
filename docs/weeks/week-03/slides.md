---
marp: true
paginate: true
footer: Week 3
---

# Software Development Bootcamp

## Week 3

Adding Behaviour

Dr Steve Huckle

steve@huckle.studio

---

# Today, the interface will respond

- Connect JavaScript to a web page
- Follow one action from click to visible change
- Make film selection work in the Programme Builder
- Add one meaningful interaction to your prototype

---

<!-- _class: mentimeter-slide -->

# Two clicks

## Mentimeter Activity

---

<!-- _class: recap section-slide -->

# Review

## What last week gave your project

---

# Retrieve Week 2 before looking at the code

Let’s recall together:

1. What did HTML contribute?
2. What did CSS contribute?
3. Which selectors did you use?
4. How did the layout respond when the browser narrowed?

---

# HTML gave the interface structure and meaning

```html
<article class="film-card">
  <h3>The Quiet Cartographer</h3>
  <p>A mapmaker records disappearing paths...</p>
  <button type="button">Add to programme</button>
</article>
```

---

# CSS gave the interface presentation and layout

```css
.film-grid {
  display: grid;
  grid-template-columns: repeat(
    auto-fit,
    minmax(250px, 1fr)
  );
}
```

---

# Week 2 produced a meaningful user interface

- Visitors could understand its purpose
- Semantic HTML organised the content
- CSS established hierarchy and identity
- Responsive layout adapted to available space

## But the interface remained static

---

# A static interface can suggest an action

```text
The visitor can see six films
The visitor can see an action
The visitor cannot perform that action yet
```

## Today, we connect the action to a response

---

<!-- _class: big-idea -->

# Big Idea

## Make the page do something

---

# Three technologies have different jobs

```text
HTML        what exists
CSS         how it appears
JavaScript  what happens
```

---

# JavaScript is a programming language

It lets developers give the browser instructions that can:

- run in a particular order
- respond to events
- make decisions
- remember changing values while the page is open
- update what the visitor sees

---

# Behaviour makes an interface responsive to people

```text
User action          Possible response
click                select or reveal
typing               validate or suggest
change               filter or recalculate
submit               process and give feedback
```

---

# JavaScript supports familiar interface behaviour

- Menus and controls
- Forms and validation
- Search and filtering
- Recommendations
- Media controls
- Feedback and changing information

---

# The browser represents the HTML as objects

```text
HTML file
   ↓ browser reads it
DOM
   ↓ JavaScript can find and change it
Visible page
```

## DOM = Document Object Model

---

# One mental model is enough for today

```text
Find something
      ↓
Listen for an action
      ↓
Run instructions
      ↓
Change something visible
```

---

# A small interaction contains four connected ideas

```js
const button = document.querySelector("button");

button.addEventListener("click", function () {
  button.textContent = "Added";
});
```

```text
select -> event -> instructions -> visible change
```

---

<!-- _class: section-slide -->

# Guided Build

## Make film selection work

---

# Part 1 · Connect JavaScript

```text
starter/
├── index.html
├── styles/
│   └── style.css
└── scripts/
    └── script.js
```

---

# Ask the page to load the script

```html
<script src="scripts/script.js"></script>
</body>
```

Place the script immediately before the closing `body` tag.

---

# Part 2 · Find one button

```js
const filmButton = document.querySelector(
  ".film-card button"
);
```

```text
document          the page
querySelector()   find the first match
const             give the result a name
```

---

# Part 3 · Respond to one click

```js
filmButton.addEventListener("click", function () {
  filmButton.textContent = "Added";
});
```

---

# Read the code as a sentence

```text
For this film button,
listen for a click.
When the click happens,
change its visible text to “Added”.
```

---

# Part 4 · Change the film card

```js
const filmCard = filmButton.closest(".film-card");
filmCard.classList.add("film-card--selected");
```

---

# JavaScript changes the class; CSS changes the appearance

```css
.film-card--selected {
  border-color: var(--accent);
  box-shadow: 0 0 0 0.2rem rgba(179, 58, 47, 0.18);
}
```

---

# Checkpoint · One button now works

```text
Click
  ↓
event listener runs
  ↓
button text changes
  ↓
selected class changes the card
```

---

# Part 5 · Apply the pattern to every film

```js
const filmButtons = document.querySelectorAll(
  ".film-card button"
);

filmButtons.forEach(function (button) {
  // Give this button the click behaviour
});
```

---

# Put the understood interaction inside the pattern

```js
filmButtons.forEach(function (button) {
  button.addEventListener("click", function () {
    const filmCard = button.closest(".film-card");
    filmCard.classList.add("film-card--selected");
    button.textContent = "Added";
  });
});
```

---

# Part 6 · Add and remove films

```js
filmCard.classList.toggle("film-card--selected");
```

`toggle()` adds the class when absent and removes it when present.

---

# Choose the label from the current state

```js
if (filmCard.classList.contains("film-card--selected")) {
  button.textContent = "Remove from programme";
} else {
  button.textContent = "Add to programme";
}
```

---

# Part 7 · Build the count from an issue

```text
Before        what does the visitor see first?
Action        what changes after one click?
Undo          what happens when they reverse it?
Repeat        is it still right after many clicks?
```

## Done when describes behaviour

---

# One way to build it · the HTML

```html
<p id="programme-count" aria-live="polite">
  0 films selected
</p>
```

```js
const programmeCount = document.querySelector(
  "#programme-count"
);
```

---

# One way to build it · the JavaScript

```js
const selectedFilms = document.querySelectorAll(
  ".film-card--selected"
);

programmeCount.textContent =
  selectedFilms.length + " films selected";
```

---

# Part 8 · Review what we built

- What does the visitor do?
- Where does JavaScript listen?
- Which element changes?
- Which CSS class represents selection?
- What does the `if/else` decide?
- How is the count updated?

---

# Complete is one coherent interaction

```text
select or remove a film
        ↓
change the card and button
        ↓
update the selected-film count
```

---

# Showcase maps further JavaScript possibilities

- Programme list and total runtime
- Useful programme-length feedback
- Filtering by film form
- A guest-film form and validation
- Dynamically created film cards

## Inspect it; do not treat it as today's checklist

---

<!-- _class: section-slide -->

# Developer Studio

## Add one interaction to your prototype

---

# Describe the interaction before coding

> When the visitor **does this**,
>
> the interface **changes like this**.

Examples:

- reveal or hide existing information
- select or deselect an item
- display a prepared result
- switch between two prepared views

---

# Your Week 3 minimum outcome

- One user action
- One clear visible response
- One external JavaScript file
- A manual test of both states
- Code you can explain
- A clear Git commit

---

# When nothing happens

1. Save and refresh
2. Read the first Console error
3. Check its file and line number
4. Check the script path
5. Check the selector against the HTML
6. Change one thing and test again

---

# Understanding the interaction

With or without AI, check the same things:

- What should happen when the visitor acts?
- What actually happens? Look in the console
- Which line connects the action to the response?

AI can explain a line, translate an error or compare two small options.
Developer Tools and the documentation can too.

Keep only code you can read, test and explain.

---

<!-- _class: reflection section-slide -->

# Reflection

## Look back at today

---

# What can a visitor do now that they could not do before?

---

<!-- _class: mentimeter-slide -->

# Two clicks

## Mentimeter Activity

---

# Week 3 complete

## You connected a user action to a visible response

- JavaScript found existing HTML
- An event listener responded to a click
- The interface communicated its changed state
- Your prototype can now do something

---

# Next week

## Organise a growing interface with React components and props

The migration will be deliberately partial.

---

# Thank you

Dr Steve Huckle

steve@huckle.studio
