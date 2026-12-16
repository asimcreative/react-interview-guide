# 14. Accessibility

Building accessible React apps: semantic HTML first, buttons vs clickable divs, focus management in single-page apps and dialogs, `useId`, live regions for dynamic updates, and testing accessibility.

[Back to contents](../README.md#contents)

---

### 1. How do you make a React app accessible? `Junior`

<details>
<summary>Show answer</summary>

React renders regular HTML, so the same rules apply as anywhere on the web. Start with the basics, which solve most problems:

- **Semantic elements**: `<button>`, `<a href>`, `<nav>`, `<main>`, `<header>`, headings in order, `<ul>`/`<li>` for lists, `<table>` for tabular data.
- **Labels for every form control**: `<label htmlFor={id}>` (JSX uses `htmlFor` and `className` instead of `for` and `class`), or a visually hidden label; `aria-label` when there is no visible text.
- **Text alternatives**: meaningful `alt` text for informative images, `alt=""` for decorative ones.
- **Keyboard support**: everything clickable must be reachable with Tab and usable with Enter or Space; never remove focus outlines without a visible replacement.
- **Colour contrast** and not relying on colour alone to convey meaning.
- **A `lang` attribute** on `<html>` and a descriptive `<title>` per page. In React 19 you can render `<title>` and `<meta>` inside components and React hoists them into the document `<head>`.

Use **ARIA only to fill gaps** that HTML cannot express ("no ARIA is better than bad ARIA"): roles and attributes change what assistive technology announces, but they add no behaviour.

</details>

### 2. Why should you use a `<button>` instead of a clickable `<div>`? `Junior`

<details>
<summary>Show answer</summary>

A `<button>` gives you, for free: keyboard focus, activation with **Enter and Space**, the `button` role announced by screen readers, the `disabled` state, form submission behaviour, and correct behaviour with voice control software. A `<div onClick>` has none of these.

```jsx
// Inaccessible: no focus, no keyboard support, announced as plain text
<div className="btn" onClick={save}>Save</div>

// What it takes to fix the div properly... and it is still incomplete
<div role="button" tabIndex={0} onClick={save}
  onKeyDown={(e) => { if (e.key === 'Enter' || e.key === ' ') { e.preventDefault(); save(); } }}>
  Save
</div>

// Correct
<button type="button" onClick={save}>Save</button>
```

Similarly, use `<a href>` for navigation (it supports opening in a new tab, copying the link and the browser's history) and `<button>` for actions. Inside a form, set `type="button"` on buttons that should not submit it, because the default type is `submit`. The `eslint-plugin-jsx-a11y` plugin flags clickable non-interactive elements.

</details>

### 3. How do you manage focus in a single-page app and in dialogs? `Mid`

<details>
<summary>Show answer</summary>

In a traditional website, every navigation loads a new page and screen readers start reading from the top. In a single-page app, React swaps content without a page load, so you must manage focus yourself:

- **Route changes**: move focus to the new page's main heading (or the main region) and update the document title, so screen reader users know the page changed. Many routers have built-in support or recipes for this.
- **Dialogs**: move focus into the dialog when it opens, **trap** focus inside while it is open, close it with Escape, and **return focus** to the element that opened it when it closes. The native `<dialog>` element opened with `showModal()` handles focus trapping, Escape and the inert background for you.
- **After deleting an item or submitting a form**, put focus somewhere sensible (the next item, a success message) instead of letting it fall back to `<body>`.

```jsx
function ConfirmDialog({ open, onClose, children }) {
  const dialogRef = useRef(null);

  useEffect(() => {
    const dialog = dialogRef.current;
    if (open && !dialog.open) dialog.showModal(); // focus moves inside, background becomes inert
    if (!open && dialog.open) dialog.close();     // focus returns to the previously focused element
  }, [open]);

  return (
    <dialog ref={dialogRef} onClose={onClose} aria-labelledby="confirm-title">
      <h2 id="confirm-title">Delete project?</h2>
      {children}
      <button type="button" onClick={onClose}>Cancel</button>
    </dialog>
  );
}
```

In real code, generate the heading ID with `useId` (see the next question) so several dialogs can coexist.

</details>

### 4. What is `useId` for? `Junior`

<details>
<summary>Show answer</summary>

`useId()` generates a **unique ID that is stable across server and client rendering**, for linking elements with accessibility attributes: `htmlFor`/`id`, `aria-describedby`, `aria-labelledby`, `aria-controls`.

Hard-coded IDs break when a component is rendered more than once on a page, and IDs made with a counter or `Math.random()` do not match between the server-rendered HTML and the client, causing hydration errors.

```jsx
import { useId } from 'react';

function PasswordField() {
  const id = useId();
  return (
    <>
      <label htmlFor={id}>Password</label>
      <input id={id} type="password" aria-describedby={`${id}-hint`} />
      <p id={`${id}-hint`}>At least 12 characters.</p>
    </>
  );
}
```

Call it once per component and derive related IDs with suffixes. Do not use `useId` to generate **keys** for lists; keys should come from your data.

</details>

### 5. How do you announce dynamic content changes, and how do you test accessibility? `Mid`

<details>
<summary>Show answer</summary>

Screen readers do not automatically announce content that changes without a focus change ("3 results found", "Saved", form errors). Use **live regions**:

- `role="status"` (polite: announced when the user is idle) for confirmations and result counts;
- `role="alert"` (assertive: interrupts) for important errors only.

The live region element should **already exist in the DOM** before its content changes; inserting a new element that contains text is announced less reliably across screen readers.

```jsx
function SearchResults({ results, isLoading }) {
  return (
    <>
      <p role="status">{isLoading ? 'Searching...' : `${results.length} results found`}</p>
      <ul>{results.map((r) => <li key={r.id}>{r.title}</li>)}</ul>
    </>
  );
}
```

Testing accessibility in layers:

1. **Linting**: `eslint-plugin-jsx-a11y` catches many issues while you type.
2. **Automated checks**: axe (through browser extensions, `jest-axe`/`vitest-axe`, or Playwright integrations) finds missing labels, contrast problems and invalid ARIA. Automated tools catch only part of the problems.
3. **Testing Library queries by role and label** fail when elements are not accessible.
4. **Manual testing**: navigate with only the keyboard, and try a screen reader (VoiceOver on macOS and iOS, NVDA on Windows, TalkBack on Android) for key flows.

</details>

---

[&larr; Previous: Testing with Testing Library](13-testing.md) | [Next: State Management Trade-offs &rarr;](15-state-management.md)
