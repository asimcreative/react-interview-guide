# 12. Performance and Profiling

Finding real performance problems with the React DevTools Profiler and the browser, the `<Profiler>` component, rendering long lists, keeping the UI responsive with transitions, and reducing bundle size.

[Back to contents](../README.md#contents)

---

### 1. How do you find performance problems in a React app? `Mid`

<details>
<summary>Show answer</summary>

Measure before optimizing, using a **production build** (development builds are much slower and include extra checks such as Strict Mode double rendering).

1. **React DevTools Profiler**: record an interaction and inspect each commit. The flame graph shows which components rendered and how long they took, and "Why did this render?" (enable it in the settings) tells you whether props, state, hooks or the parent caused it.
2. **"Highlight updates when components render"** in React DevTools shows re-renders visually as you use the app.
3. **Browser Performance panel**: shows long tasks, layout and paint costs, and JavaScript outside React. React 19.2 adds React-specific tracks to it (scheduler priorities and component work).
4. **Real-user metrics**: Core Web Vitals, especially **INP** (Interaction to Next Paint) for responsiveness, collected from real users with the `web-vitals` library.

Typical findings, from most to least common: a component high in the tree re-rendering everything on each keystroke, an expensive calculation repeated on every render, a long list rendered in full, effects that trigger extra render passes, and large bundles delaying interactivity.

</details>

### 2. What is the `<Profiler>` component used for? `Mid`

<details>
<summary>Show answer</summary>

`<Profiler id onRender>` measures rendering performance of a subtree **programmatically**. React calls `onRender` after every commit of that subtree with timing information.

```jsx
import { Profiler } from 'react';

function onRender(id, phase, actualDuration, baseDuration, startTime, commitTime) {
  // phase: "mount", "update" or "nested-update"
  // actualDuration: time spent rendering this commit (lower with good memoization)
  // baseDuration: estimated time to re-render the whole subtree without memoization
  if (actualDuration > 16) {
    analytics.track('slow-render', { id, phase, actualDuration: Math.round(actualDuration) });
  }
}

export default function App() {
  return (
    <Profiler id="ProductGrid" onRender={onRender}>
      <ProductGrid />
    </Profiler>
  );
}
```

Profiling adds overhead, so it is disabled in the default production build; a special profiling build enables it when you need production measurements. For day-to-day investigation, the DevTools Profiler is more convenient.

</details>

### 3. How do you render long lists efficiently? `Mid`

<details>
<summary>Show answer</summary>

Rendering thousands of rows creates thousands of DOM nodes and components, which makes the initial render, every update and even scrolling slow. Options:

1. **Virtualization (windowing)**: render only the rows visible in the viewport, plus a small buffer, and simulate the full height with spacers. Libraries such as TanStack Virtual and react-window do this.
2. **Pagination or "load more"**, which is often the better UX anyway.
3. **Stable keys and memoized rows**, so updating one item does not re-render the others.
4. **CSS `content-visibility: auto`** for long, mostly static content, which lets the browser skip rendering work for offscreen sections.

```jsx
import { useVirtualizer } from '@tanstack/react-virtual';

function VirtualList({ rows }) {
  const parentRef = useRef(null);
  const virtualizer = useVirtualizer({
    count: rows.length,
    getScrollElement: () => parentRef.current,
    estimateSize: () => 40,
  });

  return (
    <div ref={parentRef} style={{ height: 400, overflow: 'auto' }}>
      <div style={{ height: virtualizer.getTotalSize(), position: 'relative' }}>
        {virtualizer.getVirtualItems().map((item) => (
          <div
            key={rows[item.index].id}
            style={{ position: 'absolute', top: 0, transform: `translateY(${item.start}px)`, height: item.size }}
          >
            {rows[item.index].name}
          </div>
        ))}
      </div>
    </div>
  );
}
```

Virtualization trade-offs: the browser's find-in-page cannot see unrendered rows, and accessibility needs care (announce the total count, keep focus stable while scrolling).

</details>

### 4. How do transitions keep the UI responsive? `Mid`

<details>
<summary>Show answer</summary>

React distinguishes **urgent updates** (typing, clicking, pressing) from **transition updates** (showing results, switching tabs). Rendering for a transition is **interruptible**: if the user types again while React is rendering a slow list for the previous keystroke, React abandons that work, handles the input first, and restarts with the latest value. The input never feels blocked.

```jsx
function FilterableList({ items }) {
  const [text, setText] = useState('');
  const [filter, setFilter] = useState('');
  const [isPending, startTransition] = useTransition();

  function handleChange(e) {
    setText(e.target.value);                         // urgent: the input updates immediately
    startTransition(() => setFilter(e.target.value)); // non-urgent: may be interrupted
  }

  return (
    <>
      <input value={text} onChange={handleChange} aria-label="Filter" />
      {isPending && <small>Updating...</small>}
      <SlowList items={items} filter={filter} />
    </>
  );
}
```

`useDeferredValue` achieves the same when you do not control the state update (for example, the value comes in as a prop). Transitions make slow renders feel better; they do not make them faster, so combine them with the other techniques in this chapter.

</details>

### 5. How do you reduce the bundle size of a React app? `Mid`

<details>
<summary>Show answer</summary>

- **Analyse first** with a bundle visualizer to find the largest dependencies.
- **Split code by route** and lazy-load heavy, rarely used components with `lazy` and dynamic `import()`.
- **Move non-interactive parts to Server Components** where your framework supports them, so their code and dependencies never ship to the browser.
- **Replace heavy dependencies**: native `Intl` instead of large date or number formatting libraries, smaller alternatives, or importing only the functions you use from tree-shakable packages.
- **Avoid accidental imports**: a barrel file (`index.js` re-exporting a whole design system) or a server-only library imported into a client module can pull in far more than intended.
- **Load third-party scripts lazily** (chat widgets, analytics) after the page becomes interactive.

Check the result with Lighthouse and real-user metrics, not just the bundle size number: what matters is how quickly users can see and use the page.

</details>

---

[&larr; Previous: Suspense and Error Boundaries](11-suspense-and-error-boundaries.md) | [Next: Testing with Testing Library &rarr;](13-testing.md)
