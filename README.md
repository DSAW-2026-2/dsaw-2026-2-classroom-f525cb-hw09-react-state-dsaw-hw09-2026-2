# HW09 — React State

**Week 9 · DSAW · Universidad de La Sabana**

## Objective

Implement the **main feature of your project** in React with correct state and effect management.

## Deliverables

### Main project feature

Build the central component of your application. Not a generic example — the real functionality your project needs.

**Requirements:**

#### `useState`
- At least 2 distinct pieces of state — not just a single boolean flag
- State treated as immutable: never mutate arrays or objects directly — use spread or methods that return a new array

#### `useEffect`
- Fetch data on component mount (`[]` as dependency)
- Dependency array is correct — if the effect depends on a value, that value must be in the array
- If the effect starts a fetch, handle the case where the component unmounts before the response arrives

#### Controlled form
- `<input>` values are bound to state via `value` + `onChange`
- The form resets after a successful submission
- **Inline validation:** error messages appear next to the relevant field, not as `alert()`

## Layer 2

Implement at least one validation rule beyond "field is empty": email format, minimum length, or a business rule specific to your project.

## AI Log (`AI-LOG.md`)

- Did you ask AI for the `useEffect` with cleanup logic? Do you understand what the return function does?
- How did you verify your dependency array is correct?

## Deployment

GitHub Pages.

## Autograding

The pipeline will check:
- ✅ `package.json`, `src/App.jsx`, `src/` and `src/components/` folders
- ✅ ESLint passes with no errors
- ✅ GitHub Pages responds
- ✅ useState, useEffect with dependencies, controlled form, inline validation (reviewed by Claude)

> **Submission rule:** If it is not deployed and public, it cannot be graded.
