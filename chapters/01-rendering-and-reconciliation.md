# 1. Rendering, Reconciliation and Keys

What "rendering" really means in React, what triggers it, how reconciliation decides what to change in the DOM, why keys matter, and what Strict Mode does in development.

[Back to contents](../README.md#contents)

---

### 1. What happens when React renders a component? `Junior`

<details>
<summary>Show answer</summary>

Updating the screen happens in three steps:

1. **Trigger**: something requests a render, either the initial `root.render(<App />)` or a state update.
2. **Render**: React **calls your component functions** to find out what the UI should look like. Components return React elements (plain objects describing the UI). This phase must be **pure**: no DOM changes, no subscriptions, no network requests.
3. **Commit**: React compares the new result with the previous one and applies the **minimal set of changes** to the DOM. Then it runs layout effects, the browser paints, and React runs regular effects (`useEffect`).

"Rendering" therefore does not mean "updating the DOM". A component can render and produce exactly the same output, in which case React commits nothing to the DOM for it.

```jsx
function Greeting({ name }) {
  console.log('render'); // runs during the render phase, possibly more than once
  return <h1>Hello, {name}</h1>; // describes the UI; React decides what to change
}
```

Because React may render a component, pause, throw the result away and render again (with concurrent features such as transitions), the render phase must not have side effects. Put side effects in event handlers or effects.

</details>

### 2. What causes a component to re-render? `Junior`

<details>
<summary>Show answer</summary>

A component re-renders when:

1. **Its own state changes** (a `useState` setter or `useReducer` dispatch with a new value).
2. **Its parent re-renders**. By default, React re-renders all children of a component that rendered, whether or not their props changed.
3. **A context it reads changes** (through `useContext` or `use`).
4. **An external store it subscribes to changes** (via `useSyncExternalStore`, which libraries like Redux and Zustand use).

A common misconception is "a component re-renders when its props change". Props changing is a consequence of the parent re-rendering; a child wrapped in `memo` is the only case where React compares props to decide whether to skip.

React skips a state update if the new value is the **same** as the current one, compared with `Object.is`:

```js run
// The comparison React uses for state, props in memo, and hook dependencies
console.log(Object.is(5, 5));                 // → true
console.log(Object.is('a', 'a'));             // → true
console.log(Object.is({ a: 1 }, { a: 1 }));   // → false
console.log(Object.is(NaN, NaN));             // → true

const items = [1, 2];
items.push(3); // mutated: same reference, so setItems(items) would be skipped
console.log(Object.is(items, items));         // → true
console.log(Object.is(items, [...items]));    // → false
```

That is why you must create new objects and arrays when updating state, instead of mutating them.

</details>

### 3. What is reconciliation, and how does React's diffing work? `Mid`

<details>
<summary>Show answer</summary>

Reconciliation is the process of comparing the new element tree with the previous one to work out the DOM changes. A general tree diff is O(n³), so React uses heuristics that make it O(n):

1. **Different element type at the same position**: React **destroys** the old subtree (unmounting components and losing their state) and builds a new one. `<div>` replaced by `<section>`, or `<Counter>` replaced by `<Timer>`, resets everything below.
2. **Same element type**: React keeps the DOM node or component instance (and its **state**) and only updates the changed props.
3. **Lists of children**: React matches children by **key**, so it can tell when items were inserted, removed or reordered.

State is tied to a **position in the tree** (plus the key), not to the component function. Two consequences that come up in interviews:

```jsx
// Both branches render <Counter> at the same position: state is preserved when isFancy toggles
{isFancy ? <Counter color="gold" /> : <Counter color="gray" />}

// Never define components inside components: Inner is a new type on every render,
// so React unmounts and remounts it each time, losing state and focus
function Parent() {
  function Inner() {
    return <input />;
  }
  return <Inner />;
}
```

</details>

### 4. What is the virtual DOM, and is it what makes React fast? `Mid`

<details>
<summary>Show answer</summary>

"Virtual DOM" is an informal name for the tree of **React elements**: lightweight JavaScript objects (`{ type, props, key, ... }`) that describe the UI. JSX compiles to function calls that create these objects. React compares the new tree with the previous one and updates the real DOM only where they differ.

The virtual DOM is **not** inherently faster than carefully written direct DOM manipulation; it is extra work on top of it. What it gives you is a **declarative model**: you describe the UI for the current state, and React figures out the updates efficiently enough for most apps. Performance comes from rendering less (good state placement, keys, memoization where it helps) rather than from the virtual DOM itself.

Other frameworks reach similar goals differently, for example by compiling templates to direct DOM updates or using fine-grained reactive signals. React's own answer to "rendering too much" is the React Compiler, which memoizes automatically (see [Memoization](05-memoization.md)).

</details>

### 5. Why do lists need keys, and what makes a good key? `Junior`

<details>
<summary>Show answer</summary>

When rendering a list, React needs to know which item is which between renders, so it can **preserve the state and DOM node** of each item and apply insertions, deletions and reorders correctly. The `key` prop gives each item a stable identity among its siblings.

A good key is:

- **Stable**: the same item gets the same key on every render.
- **Unique among siblings** (it does not need to be globally unique).
- **Derived from the data**: a database ID, a slug, or an ID assigned once when the item is created.

```jsx
function TodoList({ todos }) {
  return (
    <ul>
      {todos.map((todo) => (
        <TodoItem key={todo.id} todo={todo} />
      ))}
    </ul>
  );
}
```

Bad keys: `Math.random()` or `crypto.randomUUID()` called during render (every render creates new keys, so every item remounts and loses state and focus), and the array index when the list can change order. The key goes on the outermost element returned from `map`, and components do not receive `key` as a prop.

</details>

### 6. Why is using the array index as a key a problem? `Mid`

<details>
<summary>Show answer</summary>

With index keys, identity is tied to **position**. When you insert at the start, remove from the middle, sort or filter, the items shift positions, so React reuses the component instance at index 0 for what is now a different item. Any **state** held by item components (input values, checkbox state, expanded or collapsed state, focus) stays with the position and ends up attached to the wrong item.

The simulation below models how React associates per-item state with keys:

```js run
// Each key owns a piece of state, like a component instance would
function render(items, getKey, stateByKey) {
  return items.map((item, index) => {
    const key = getKey(item, index);
    if (!stateByKey.has(key)) stateByKey.set(key, { draft: `note for ${item.name}` });
    return `${item.name}: ${stateByKey.get(key).draft}`;
  });
}

const before = [{ id: 'b', name: 'Bilal' }, { id: 'c', name: 'Chand' }];
const after = [{ id: 'a', name: 'Ayesha' }, ...before]; // insert at the start

const byIndex = new Map();
render(before, (_, i) => i, byIndex);
console.log(render(after, (_, i) => i, byIndex).join(' | '));
// → Ayesha: note for Bilal | Bilal: note for Chand | Chand: note for Chand

const byId = new Map();
render(before, (item) => item.id, byId);
console.log(render(after, (item) => item.id, byId).join(' | '));
// → Ayesha: note for Ayesha | Bilal: note for Bilal | Chand: note for Chand
```

With index keys, Ayesha shows Bilal's note. Index keys are acceptable only when the list is **static** (never reordered, filtered or inserted into) and items have no state of their own.

</details>

### 7. How can you use a `key` to reset a component's state? `Mid`

<details>
<summary>Show answer</summary>

Changing a component's `key` tells React it is a **different component instance**, so React unmounts the old one and mounts a fresh one with initial state. This is the cleanest way to reset all state when an identity changes, instead of syncing state with an effect.

```jsx
function ProfilePage({ userId }) {
  // When userId changes, EditProfileForm starts fresh: no stale draft from the previous user
  return <EditProfileForm key={userId} userId={userId} />;
}

// Avoid: resetting state in an effect renders once with stale values, then again
function EditProfileFormBad({ userId }) {
  const [draft, setDraft] = useState('');
  useEffect(() => {
    setDraft('');
  }, [userId]);
  // ...
}
```

Keep in mind that remounting also recreates DOM nodes and reruns effects, so use it when you really want a fresh instance.

</details>

### 8. What does Strict Mode do in development? `Mid`

<details>
<summary>Show answer</summary>

`<StrictMode>` enables **development-only** checks that surface bugs early. It has no effect in production builds.

- **Renders components twice** (and calls initializer and updater functions twice) to expose impure rendering. If double rendering changes the result, the component has a side effect during render.
- **Runs effects an extra time** on mount (mount, cleanup, mount) to expose effects without proper cleanup.
- **Runs ref callbacks an extra time** on mount (new in React 19), to check that ref cleanup works.
- **Warns about deprecated APIs**.

```jsx
import { StrictMode } from 'react';
import { createRoot } from 'react-dom/client';

createRoot(document.getElementById('root')).render(
  <StrictMode>
    <App />
  </StrictMode>,
);
```

If you see "my effect runs twice" or "my request is sent twice" in development, Strict Mode is doing its job: the effect needs cleanup (unsubscribe, abort the request, ignore stale results). In React 19, during the double render, `useMemo` and `useCallback` reuse the result from the first render.

</details>

---

[Back to contents](../README.md#contents) | [Next: State and Props &rarr;](02-state-and-props.md)
