# 5. Memoization: useMemo, useCallback and memo

What `useMemo`, `useCallback` and `memo` actually do, when **not** to use them, why `memo` often fails, how React compares values, what the React Compiler changes, and cheaper alternatives.

[Back to contents](../README.md#contents)

---

### 1. What do `useMemo` and `useCallback` do? `Junior`

<details>
<summary>Show answer</summary>

- **`useMemo(calculate, deps)`** caches the **result** of a calculation between renders. It re-runs `calculate` only when a dependency changes.
- **`useCallback(fn, deps)`** caches a **function** itself, so the same function reference is returned until a dependency changes. It is equivalent to `useMemo(() => fn, deps)`.

```jsx
function ProductList({ products, query, onSelect }) {
  // Skip an expensive filter when unrelated state changes
  const visible = useMemo(
    () => products.filter((p) => p.name.toLowerCase().includes(query.toLowerCase())),
    [products, query],
  );

  // Keep the same function reference so a memoized child does not re-render
  const handleSelect = useCallback((id) => onSelect(id), [onSelect]);

  return <MemoizedGrid items={visible} onSelect={handleSelect} />;
}
```

Both are **performance optimizations only**. Your code must still work correctly without them, because React may discard cached values (for example, during development or for offscreen components).

</details>

### 2. When should you not use `useMemo` or `useCallback`? `Mid`

<details>
<summary>Show answer</summary>

Memoization has a cost: extra code, dependency arrays to maintain (and get wrong), memory for cached values, and comparing dependencies on every render. It only pays off when it prevents meaningful work. Skip it when:

- **The calculation is cheap**: filtering or mapping a few dozen items, string formatting, simple arithmetic. Measure: if the calculation takes well under a millisecond, memoizing it does not matter.
- **The function is passed to a regular DOM element or a non-memoized component**: a stable `onClick` for a `<button>` changes nothing, because the button re-renders anyway with its parent.
- **The dependencies change on almost every render**: the cache never hits.
- **You are memoizing to fix a correctness bug**, such as an effect running too often. Fix the effect's dependencies instead (see [useEffect](04-use-effect.md#6-how-do-you-fix-an-effect-that-runs-in-an-infinite-loop-or-reads-stale-values-mid)).

Use them when:

- a calculation is noticeably slow (confirm with the Profiler or `console.time`);
- a value or function is passed to a component wrapped in `memo`;
- a value or function is a dependency of another hook, and a new reference would make it re-run.

If your project uses the React Compiler, it inserts this memoization automatically and you rarely need to write it by hand.

</details>

### 3. What does `memo` do, and why does it often fail to prevent re-renders? `Mid`

<details>
<summary>Show answer</summary>

`memo(Component)` returns a component that **skips re-rendering when its props are shallowly equal** to the previous props (each prop compared with `Object.is`). It does not prevent re-renders caused by the component's own state or by context it reads.

It often "does nothing" because a prop is a **new reference** on every parent render:

```jsx
const Chart = memo(function Chart({ data, options, onPointClick, children }) {
  // expensive rendering
});

function Dashboard({ rawData }) {
  return (
    <Chart
      data={rawData.map(normalize)}       // new array every render
      options={{ animate: true }}          // new object every render
      onPointClick={(p) => console.log(p)} // new function every render
    >
      <Legend />                           {/* new JSX element every render */}
    </Chart>
  );
}
```

Each of these props defeats `memo`. To make it work: move constants outside the component, memoize derived values with `useMemo` and callbacks with `useCallback`, and be aware that `children` written as JSX is a new element each time. Or let the React Compiler handle it.

A custom comparison function can be passed as the second argument (`memo(Component, arePropsEqual)`), but it is easy to get wrong (for example, ignoring a callback prop that changed, leading to stale closures).

</details>

### 4. How does React compare props and dependencies? `Mid`

<details>
<summary>Show answer</summary>

React uses `Object.is` for each dependency in `useEffect`, `useMemo` and `useCallback` arrays, and a **shallow comparison** of props for `memo`: same keys, and each value `Object.is`-equal. Nested objects are compared by reference, not deeply.

```js run
function shallowEqual(a, b) {
  if (Object.is(a, b)) return true;
  const keysA = Object.keys(a);
  const keysB = Object.keys(b);
  if (keysA.length !== keysB.length) return false;
  return keysA.every((key) => Object.hasOwn(b, key) && Object.is(a[key], b[key]));
}

const onClick = () => {};
const style = { color: 'red' };

console.log(shallowEqual({ id: 1, onClick }, { id: 1, onClick }));          // → true
console.log(shallowEqual({ id: 1, style }, { id: 1, style: { color: 'red' } })); // → false
console.log(shallowEqual({ id: 1, onClick }, { id: 1, onClick: () => {} })); // → false

// Every render creates new functions and objects:
const render = () => ({ handler: () => {}, config: { size: 2 }, label: 'Save' });
const first = render();
const second = render();
console.log(Object.is(first.handler, second.handler)); // → false
console.log(Object.is(first.label, second.label));     // → true
```

Primitives with the same value are always equal, which is why depending on `user.id` instead of the `user` object is often the simplest fix for unwanted re-runs.

</details>

### 5. What is the React Compiler, and how does it change memoization? `Mid`

<details>
<summary>Show answer</summary>

The React Compiler is a **build-time tool** (a Babel plugin, also integrated into several frameworks and bundlers) that analyses your components and hooks and **automatically memoizes** values, callbacks and JSX at a fine-grained level, including in places where manual `useMemo` would be impossible (such as after a conditional return). It reached a stable 1.0 release in 2025.

What it means in practice:

- You write plain components without `useMemo`, `useCallback` or `memo`, and get the benefits of memoization.
- It relies on your code **following the Rules of React**: pure rendering, no mutation of props or state, hooks called correctly. Components that break the rules are skipped (left unoptimized) rather than miscompiled, and the ESLint plugin reports the problems.
- Existing manual memoization keeps working, so you can adopt it gradually, per directory or per component.

Interview-level takeaway: manual memoization is becoming a tool for specific cases (for example, keeping an effect dependency stable or integrating with a non-React library), while the default for new code with the compiler is not to memoize by hand.

</details>

### 6. What are better alternatives to memoization for render performance? `Mid`

<details>
<summary>Show answer</summary>

Often the cheapest fix is to change the component structure so that less of the tree re-renders:

1. **Move state down**: keep state in the smallest component that needs it, so changes do not re-render unrelated siblings.
2. **Lift content up and pass it as `children`**: elements created by a parent and passed as `children` are not re-created when the wrapper's state changes.
3. **Split contexts** so consumers only re-render for the data they use (see [Context](07-context.md)).
4. **Avoid effects that update state in chains**; derive values during render instead.
5. **Virtualize long lists** and use **transitions** for expensive updates.

```jsx
// Before: typing re-renders ExpensiveTree on every keystroke
function Page() {
  const [text, setText] = useState('');
  return (
    <>
      <input value={text} onChange={(e) => setText(e.target.value)} />
      <ExpensiveTree />
    </>
  );
}

// After: state moved into its own component; ExpensiveTree no longer re-renders
function Page() {
  return (
    <>
      <SearchInput />
      <ExpensiveTree />
    </>
  );
}

function SearchInput() {
  const [text, setText] = useState('');
  return <input value={text} onChange={(e) => setText(e.target.value)} />;
}

// Passing children: ExpensiveTree is created by Page, so ScrollTracker's state changes don't re-render it
function ScrollTracker({ children }) {
  const [y, setY] = useState(0);
  // ...subscribe to scroll and setY
  return <div data-scroll={y}>{children}</div>;
}
```

</details>

---

[&larr; Previous: useEffect: Pitfalls and Cleanup](04-use-effect.md) | [Next: Refs &rarr;](06-refs.md)
