---
marp: true
paginate: true
footer: Week 4
---

# Software Development Bootcamp

## Week 4

Organising Larger Applications

Dr Steve Huckle

steve@huckle.studio

---

# First, start the download

```bash
cd src/week-04/starter
npm ci
```

Leave it running and look away from your screen.

---

# Today, the interface gets organised

- Look at what happens when an application grows
- Meet components as reusable pieces of interface
- Build one film card component and use it six times
- Give it different information using props
- Start React in your own project

---

<!-- _class: mentimeter-slide -->

# Find the component

## Mentimeter Activity

---

<!-- _class: recap section-slide -->

# Review

## What last week gave your project

---

# Retrieve Week 3 before looking at any React

Let's recall together:

1. What did the visitor do?
2. How did JavaScript notice?
3. What changed on the page?
4. What did you have to repeat for every film?

---

# Week 3 made the interface respond

```js
filmButtons.forEach(function (button) {
  button.addEventListener("click", function () {
    // the same setup, once for every film
  });
});
```

## And then you started adding more

---

# Look at what six film cards actually cost

```jsx
<article className="film-card">
  <p className="film-meta">Documentary · Ireland · 2023</p>
  <h3>The Quiet Cartographer</h3>
  <p>A mapmaker records disappearing paths...</p>
  <button type="button">Add to programme</button>
</article>
```

## Now imagine that five more times

---

# Four questions that make the problem real

- What if the archive had sixty films?
- What if every card needed a new button?
- Where would you make that change?
- How many places could you get it wrong?

---

<!-- _class: big-idea -->

# Big Idea

## Component-based development helps us organise larger applications

---

# A component describes a repeated shape once

```text
Six film cards
      ↓
one description of what a film card is
      ↓
used six times, with different information
```

---

# Three things a component is not

```text
React does not replace JavaScript. React is JavaScript.

A component is not a page. It is any reusable piece of interface.

Not everything needs to be a component.
```

---

# Week 3 instructed; React describes

```text
Week 3    find an element, then change it

Week 4    describe what the interface should look like
          for this information
```

---

<!-- _class: section-slide -->

# Guided Build

## One component, six films

---

# Part 1 · Meet a React project

```bash
npm run dev
```

The application already looks exactly like Week 3.

---

# Three files matter today

```text
index.html     one nearly empty page
src/main.jsx   starts React and puts App inside that page
src/App.jsx    the whole interface, for now
```

---

# Part 2 · Read JSX

## It looks like HTML, but it is JavaScript

```jsx
className="film-card"    // not class

<>...</>                 // one wrapper around everything returned

{2023}                   // braces mean "a JavaScript value goes here"
```

---

# Part 3 · Create the first component

```jsx
function SiteHeader() {
  return (
    <header className="site-header">
      <h1>Short Film Programme Builder</h1>
    </header>
  );
}

export default SiteHeader;
```

---

# Then use it inside App

```jsx
import SiteHeader from "./components/SiteHeader.jsx";
```

```jsx
<SiteHeader />
```

## The page looks completely unchanged

---

# Checkpoint · A running server and one component

```text
npm run dev is running
the browser shows the application
SiteHeader.jsx exists
App.jsx uses <SiteHeader />
```

---

# Part 4 · Move one film card into a component

```jsx
function FilmCard() {
  return (
    <article className="film-card">
      <p className="film-meta">Documentary · Ireland · 2023</p>
      <h3>The Quiet Cartographer</h3>
      ...
    </article>
  );
}
```

## Still hard-coded, still unchanged

---

# Part 5 · Give the component information

```jsx
function FilmCard(props) {
  return (
    <article className="film-card">
      <p className="film-meta">
        {props.form} · {props.country} · {props.year}
      </p>
      <h3>{props.title}</h3>
      <p>{props.synopsis}</p>
      ...
```

---

# And pass that information in

```jsx
<FilmCard
  title="The Quiet Cartographer"
  synopsis="A mapmaker records disappearing paths..."
  form="Documentary"
  country="Ireland"
  year={2023}
/>
```

---

# Part 6 · The same component, six times

```jsx
<FilmCard title="The Quiet Cartographer" ... />
<FilmCard title="Borrowed Weather" ... />
<FilmCard title="Soft Machines" ... />
<FilmCard title="A Song for the Underpass" ... />
<FilmCard title="Tuesday's Orbit" ... />
<FilmCard title="Salt Library" ... />
```

## One description, six films

---

# Two more pieces of the page

```jsx
<ProgrammeSummary count={0} />
```

```jsx
<SiteFooter />
```

## Same steps: new file, move the markup, import, use

---

# Checkpoint · Compare App.jsx with where you started

```text
Starter      the whole page, six cards written out
Complete     a short file describing the shape of the page
```

---

# Part 7 · Let a card remember something

```jsx
import { useState } from "react";
```

```jsx
const [isSelected, setIsSelected] = useState(false);
```

---

# Choose what to show from what it remembers

```jsx
const buttonLabel = isSelected
  ? "Remove from programme"
  : "Add to programme";
```

```jsx
<button onClick={() => setIsSelected(!isSelected)}>
  {buttonLabel}
</button>
```

---

# Every card remembers separately

```text
Click three cards.
Three cards change.
The others do not.
```

## Why?

---

# Part 8 · Review what we built

- Where is the component defined?
- What props does one card receive?
- Where is the same component used with different information?
- What does a card remember about itself?
- How much shorter did `App.jsx` become?

---

# The application is now a tree

```text
App
├── SiteHeader
├── ProgrammeSummary
├── FilmCard × 6
└── SiteFooter
```

---

# But look at the summary

```text
Click four films.

The summary still says 0 films selected.
```

## Why?

---

# Each card keeps its answer to itself

```text
FilmCard knows whether it is selected.
ProgrammeSummary is given the number 0.
Nothing connects them.
```

## That is Week 5

---

# Showcase shows where the repetition goes

- The films in a data file
- `map()` producing one card for each
- Poster artwork, and a fallback when there is none
- Props pulled apart in the parameter list

## Inspect it; it is not today's checklist

---

<!-- _class: section-slide -->

# Developer Studio

## One reusable component in your own project

---

# Create a React app in your own repository

```bash
npm create vite@latest app
```

Answer `React`, then `JavaScript`, then let it install.

Your Week 2 and Week 3 files stay exactly where they are.

---

# Find the part of your interface that repeats

- A film card in a discovery or archive prototype
- A filmmaker or profile entry
- An award or festival row
- A related-film suggestion
- A readiness-check item

## What is different each time? Those are your props

---

# Your Week 4 minimum outcome

- A React application running at `app/`
- One component in its own file
- Information passed in through props
- The same component used at least three times
- Your Week 2 CSS carried across
- Code you can explain, and a clear commit

---

# When something breaks

1. Is the dev server still running?
2. Read the error overlay in the browser
3. Which file and line does it name?
4. Capital letter at the start of the component name?
5. `export default` at the bottom?
6. Does the import path start with `./` and end with `.jsx`?

---

# Understanding the organisation

With or without AI, ask:

- What does this line of JSX produce?
- What does the error overlay actually say?
- What could be a prop, and what should not?
- Is this component doing too much?

AI can explain, translate and review. The documentation and a peer can too.

Keep only code you can read, test and explain.

---

<!-- _class: reflection section-slide -->

# Reflection

## Look back at today

---

# What does your component describe, and what is it given?

---

<!-- _class: mentimeter-slide -->

# Find the component

## Mentimeter Activity

---

# Week 4 complete

## You described a repeated shape once and reused it

- A React project runs in your own repository
- One component describes a film card
- Props give it different information each time
- The application is organised as a tree

---

# Next week

## Read, review and restore

We will find out why the summary cannot see what the cards know.

---

# Thank you

Dr Steve Huckle

steve@huckle.studio
