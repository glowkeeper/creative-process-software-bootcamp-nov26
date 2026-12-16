---
marp: true
paginate: true
footer: Week 5
---

# Software Development Bootcamp

## Week 5

Consolidating React Development

Dr Steve Huckle

steve@huckle.studio

---

# First, start the application

```bash
cd src/week-05/starter
npm ci
npm run dev
```

Open it in your browser and click a few films.

---

# Today, the summary starts telling the truth

- Read an application before anyone explains it
- Find out why the summary cannot see what the cards know
- Move information to where it can be shared
- Let a card report back to the page
- Work numbers out instead of storing them

---

<!-- _class: mentimeter-slide -->

# Where is the bug?

## Mentimeter Activity

---

<!-- _class: big-idea -->

# Big Idea

## Developers improve software by reading, reviewing, and extending existing applications

---

<!-- _class: section-slide -->

# Guided Build

## Read the code, then make the summary tell the truth

---

# Part 1 · Read it before anyone explains it

```text
src/App.jsx
src/data/films.js
src/components/FilmCard.jsx
src/components/ProgrammeSummary.jsx
```

## Ten minutes, no typing

---

# Questions to answer while you read

- Where does this application start?
- What is different since last week?
- `App.jsx` writes one `FilmCard`. Why are there twelve on the page?
- Which component holds state, and what does it remember?
- Which component needs that information but does not have it?

---

# Props, written another way

```jsx
function FilmCard(props) {          // Week 4
  return <h3>{props.title}</h3>;
}
```

```jsx
function FilmCard({ title }) {      // Week 5
  return <h3>{title}</h3>;
}
```

## The same props, unpacked by name

---

# The films moved out of the components

```jsx
import films from "./data/films.js";

{films.map((film) => (
  <FilmCard key={film.id} title={film.title} ... />
))}
```

## Adding a thirteenth film means editing only the data

---

# Why every card needs a key

```jsx
<FilmCard key={film.id} ... />
```

React uses it to tell one card from another between updates.

---

# Part 2 · The question we left last week

```text
Why can the film card remember something
that the programme summary cannot see?
```

---

# The information exists twelve times over

```text
FilmCard  isSelected: true
FilmCard  isSelected: false
FilmCard  isSelected: true
...
ProgrammeSummary  count: 0
```

## None of it is anywhere the summary can reach

---

# So where does it have to live?

If the cards need it, and the summary needs it...

## Somewhere above both of them

---

# The rule that answers it

## State belongs in the closest component that contains everything which needs it

---

# Last week was not a mistake

Each card owning its own state was right for what Week 4 was doing.

## The requirement changed, so the design changes with it

---

# Part 3 · Move the answer upward

```jsx
function App() {
  const [selectedIds, setSelectedIds] = useState([]);
```

An array of ids, not twelve separate answers.

---

# One function decides what selecting means

```jsx
function handleToggleSelect(id) {
  if (selectedIds.includes(id)) {
    setSelectedIds(selectedIds.filter((selectedId) => selectedId !== id));
  } else {
    setSelectedIds([...selectedIds, id]);
  }
}
```

---

# Always a new array, never a changed one

```jsx
setSelectedIds([...selectedIds, id]);   // React notices
selectedIds.push(id);                   // React does not
```

---

# Part 4 · The card stops keeping secrets

```jsx
function FilmCard({ id, title, isSelected, onToggleSelect, ... }) {
```

## The `useState` line is gone

---

# A component just got simpler by knowing less

`FilmCard` no longer has an opinion about selection.

## It displays what it is given

---

# Tell the card what it needs to know

```jsx
<FilmCard
  key={film.id}
  isSelected={selectedIds.includes(film.id)}
  ...
/>
```

---

# Part 5 · Give the card a way to report back

```jsx
<FilmCard
  onToggleSelect={handleToggleSelect}
  ...
/>
```

A function, passed down like any other prop.

---

# And call it when the button is clicked

```jsx
<button type="button" onClick={() => onToggleSelect(id)}>
  {isSelected ? "Remove from programme" : "Add to programme"}
</button>
```

---

# Why the arrow matters

```jsx
onClick={onToggleSelect(id)}        // runs now, during render
onClick={() => onToggleSelect(id)}  // runs later, on click
```

---

# Checkpoint · Selection works again

```text
clicking a card changes its appearance
the button label changes
selectedIds grows and shrinks in React DevTools
the summary still says 0
```

---

# The pattern you just built

```text
Information travels down as props.
Events travel up as function calls.
```

## A child never reaches upward

---

# Part 6 · Where should the count be stored?

```jsx
const [count, setCount] = useState(0);
```

## What goes wrong with this?

---

# Work it out from what you already have

```jsx
const selectedFilms = films.filter((film) =>
  selectedIds.includes(film.id)
);
```

```jsx
count={selectedFilms.length}
```

---

# The same trick gives us the running time

```jsx
let totalMinutes = 0;

for (const film of selectedFilms) {
  totalMinutes = totalMinutes + film.runtimeMinutes;
}
```

---

# And the summary can answer the real question

```jsx
const meetsTarget = totalMinutes >= 30 && totalMinutes <= 45;
```

## Select films until the programme fits

---

# The rule worth remembering

```text
Could I work this out from something I already have?
If so, do not store it.
```

---

# Part 7 · The application as a tree

```text
App  ── holds selectedIds
├── SiteHeader
├── ProgrammeSummary   ← count, totalMinutes
├── FilmCard × 12      ← isSelected, onToggleSelect
│                      → onToggleSelect(id)
└── SiteFooter
```

---

# When something renders but does nothing

```text
1. Where is this information stored?
2. Which components receive it?
3. What does the child actually receive right now?
4. What happens when the event fires?
```

---

# You can see props and state directly

React DevTools · Components tab

Select a `FilmCard` and watch its props change as you click.

---

<!-- _class: section-slide -->

# Developer Studio

## The rest of the day is yours

---

# Your Week 5 minimum outcome

```text
One behaviour that changes something outside
the component that triggered it
```

---

# Pick the one your project actually needs

- A category filter that changes which items are shown
- A search field that narrows a list
- Clicking an item to show its detail elsewhere
- A checklist that reports its own progress
- A selection that updates a counter or summary

---

# Plan yours before you read ours

1. Say what should change, and where
2. Work out which component contains both parts
3. Then open the reference and see how it solved its own version

---

# Make it smaller than you think

| You want | Start with |
| --- | --- |
| Search with several filters | One filter, three options |
| A detail page per film | One panel showing the last click |
| Sorting by four fields | A single sort toggle |
| Remembering choices | That is Week 6 |

---

# If your React never ran last week

Getting it running in **your** repository is your first task today.

## That is Week 5 work, not catching up

---

# Three bugs that will cost you the afternoon

```jsx
onClick={onToggleSelect}       // never gets the id
onClick={onToggleSelect(id)}   // fires during render
selectedIds.push(id)           // React never notices
```

---

# AI can explain, and it can draft, but you decide

Good: *why does this component re-render when I click?*

Also fine: *draft one small piece, and tell me why it works*

Risky: *write the state management for my app*

## You still have to say where the state belongs

---

<!-- _class: reflection section-slide -->

# Reflection

## Look back at today

---

# Something in your application changed today

## Where does that information live, and who is told about it?

---

<!-- _class: mentimeter-slide -->

# Where is the bug?

## Mentimeter Activity

---

# Week 5 complete

## You moved information to where it could be shared

- You read an application before anyone explained it
- State moved up; events travel back down as functions
- A component got simpler by knowing less
- Numbers are worked out, not stored

---

# Next week

## Your application forgets everything when the tab closes

We will fix that.

---

# Thank you

Dr Steve Huckle

steve@huckle.studio
