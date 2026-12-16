# 4. useEffect: Pitfalls and Cleanup

What effects are for and when you do not need one, dependencies, cleanup, race conditions in data fetching, double execution in development, infinite loops and stale values, and `useLayoutEffect`.

[Back to contents](../README.md#contents)

---

### 1. What is `useEffect` for, and when do you not need it? `Mid`

<details>
<summary>Show answer</summary>

`useEffect` **synchronizes a component with an external system**: a subscription, a WebSocket, a timer, a third-party widget, browser APIs, analytics, or network requests that must happen because the component is displayed. It runs **after** React commits to the DOM and the browser has painted.

You do **not** need an effect for:

- **Computing values from props or state**: do it during render (see [derived state](02-state-and-props.md#5-what-is-derived-state-and-why-should-you-avoid-storing-it-mid)).
- **Handling user events**: put the logic in the event handler. "Send a request when the user clicks Buy" belongs in `onClick`, not in an effect watching a `submitted` flag.
- **Resetting state when a prop changes**: use a `key`.
- **Notifying a parent about a change**: call the parent's callback in the same event handler that changed the state.
- **Fetching data in a framework** that provides a data-loading mechanism (route loaders, Server Components).

```jsx
function ChatRoom({ roomId }) {
  useEffect(() => {
    const connection = createConnection(roomId); // external system
    connection.connect();
    return () => connection.disconnect();        // undo it
  }, [roomId]);                                  // re-sync when roomId changes
}
```

Think of an effect as "keep this external thing in sync with these values", not as "run this code on mount or on update".

</details>

### 2. How does the dependency array work? `Junior`

<details>
<summary>Show answer</summary>

- **No array**: the effect runs after **every** render.
- **`[]`**: the effect runs after the first render only (plus the extra development run in Strict Mode), and cleans up on unmount.
- **`[a, b]`**: the effect runs after the first render and after any render where `a` or `b` changed, compared with `Object.is`.

```jsx
useEffect(() => {
  document.title = `${count} new messages`;
}, [count]);
```

The dependency array is not a way to choose when the effect runs; it must list **every reactive value the effect reads**: props, state, and anything declared in the component body that is derived from them. If you think "this effect should not re-run when X changes", change the code so the effect does not need X, instead of leaving X out. The `exhaustive-deps` lint rule checks this.

Because objects and functions created during render are new on every render, putting them in dependencies makes the effect run every time (see question 6).

</details>

### 3. Why and how do you clean up an effect? `Junior`

<details>
<summary>Show answer</summary>

The function you return from an effect is its **cleanup**. React calls it:

- **before re-running** the effect with new dependencies (with the old values), and
- when the component **unmounts**.

Without cleanup you leak subscriptions and timers, keep listeners pointing at stale state, and end up with duplicate connections.

```jsx
function Clock() {
  const [now, setNow] = useState(() => new Date());

  useEffect(() => {
    const id = setInterval(() => setNow(new Date()), 1000);
    return () => clearInterval(id);
  }, []);

  return <time>{now.toLocaleTimeString()}</time>;
}

function useWindowWidth() {
  const [width, setWidth] = useState(() => window.innerWidth);
  useEffect(() => {
    const controller = new AbortController();
    window.addEventListener('resize', () => setWidth(window.innerWidth), { signal: controller.signal });
    return () => controller.abort();
  }, []);
  return width;
}
```

A useful mental check: running "setup, cleanup, setup" should leave the system in the same state as running "setup" once. That is exactly what Strict Mode tests in development.

</details>

### 4. How do you avoid race conditions when fetching data in an effect? `Mid`

<details>
<summary>Show answer</summary>

If the dependencies change quickly (typing in a search box, switching tabs), several requests can be in flight at once, and a slow, **older** response can arrive **after** a newer one and overwrite it. Fix it in the cleanup: either ignore stale results with a flag, or abort the request.

```jsx
useEffect(() => {
  const controller = new AbortController();

  fetch(`/api/search?q=${encodeURIComponent(query)}`, { signal: controller.signal })
    .then((res) => res.json())
    .then(setResults)
    .catch((error) => {
      if (error.name !== 'AbortError') setError(error);
    });

  return () => controller.abort(); // the previous request is cancelled when query changes
}, [query]);
```

The same idea in plain JavaScript, with the "ignore" flag pattern and responses arriving out of order:

```js run
const delay = (ms, value) => new Promise((resolve) => setTimeout(() => resolve(value), ms));
const fakeFetch = (query) => delay(query === 'r' ? 50 : 10, `results for "${query}"`);

function runEffect(query, setResults) {
  let ignore = false;
  fakeFetch(query).then((data) => {
    if (!ignore) setResults(data);
  });
  return () => {
    ignore = true; // cleanup: this effect's result is now stale
  };
}

let shown = null;
const setResults = (value) => (shown = value);

const cleanupFirst = runEffect('r', setResults); // slow request
cleanupFirst();                                  // query changed before it finished
runEffect('react', setResults);                  // fast request

setTimeout(() => console.log('shown:', shown), 100);
// Output:
// shown: results for "react"
```

Without the flag, the slow response for `"r"` would arrive last and overwrite the correct results. In real apps, a data library (TanStack Query, SWR) or your framework's data loading handles caching, deduplication and races for you.

</details>

### 5. Why does my effect run twice in development? `Junior`

<details>
<summary>Show answer</summary>

Because of **Strict Mode**. In development, React mounts each component, immediately runs the effect cleanups, and runs the effects again. This simulates the component being unmounted and remounted, which happens in real apps (navigating back, features that preserve state while hiding UI, Fast Refresh).

It does not happen in production. Do not "fix" it with a ref that prevents the second run: that hides missing cleanup. Instead, make the effect resilient:

- subscriptions and connections: unsubscribe or disconnect in the cleanup;
- fetches: abort or ignore the result in the cleanup;
- animations: reset to the initial values in the cleanup;
- analytics: usually fine to send twice in development; filter them out of your dev data.

Logic that must run **once per application load** (not per component mount), such as initializing an SDK, can live outside components, at module level, guarded by a flag.

</details>

### 6. How do you fix an effect that runs in an infinite loop or reads stale values? `Mid`

<details>
<summary>Show answer</summary>

**Infinite loops** usually come from an effect that sets state which changes its own dependency, or from **objects and functions created during render** used as dependencies (they are new on every render).

```jsx
// Loops: options is a new object every render, so the effect always re-runs
const options = { roomId, serverUrl };
useEffect(() => {
  const connection = createConnection(options);
  connection.connect();
  return () => connection.disconnect();
}, [options]);

// Fixed: create the object inside the effect and depend on primitives
useEffect(() => {
  const connection = createConnection({ roomId, serverUrl });
  connection.connect();
  return () => connection.disconnect();
}, [roomId, serverUrl]);
```

**Stale values** come from leaving dependencies out: the effect keeps the values from the render where it was created. Fixes:

- **Functional updates** remove the dependency on the current state: `setCount(c => c + 1)` instead of `setCount(count + 1)`.
- **Move functions inside the effect** if only the effect uses them.
- **Effect events** for logic that must read the latest values without re-running the effect. `useEffectEvent` is a stable hook in React 19.2 and later:

```jsx
import { useEffect, useEffectEvent } from 'react';

function ChatRoom({ roomId, theme }) {
  const onConnected = useEffectEvent(() => {
    showNotification('Connected!', theme); // always reads the latest theme
  });

  useEffect(() => {
    const connection = createConnection(roomId);
    connection.on('connected', () => onConnected());
    connection.connect();
    return () => connection.disconnect();
  }, [roomId]); // changing theme does not reconnect
}
```

Effect events must only be called from inside effects, and they are not listed as dependencies.

</details>

### 7. What is the difference between `useEffect` and `useLayoutEffect`? `Mid`

<details>
<summary>Show answer</summary>

| | `useEffect` | `useLayoutEffect` |
| --- | --- | --- |
| When it runs | After the browser paints (usually) | After DOM mutations, **before** the browser paints |
| Blocks painting | No | Yes |
| Typical use | Subscriptions, fetching, logging, most side effects | Measuring layout and synchronously adjusting before the user sees it (tooltips, popovers, scroll position) |

```jsx
function Tooltip({ targetRect, children }) {
  const ref = useRef(null);
  const [height, setHeight] = useState(0);

  useLayoutEffect(() => {
    setHeight(ref.current.getBoundingClientRect().height); // measure, then re-render before paint
  }, []);

  const top = targetRect.top - height < 0 ? targetRect.bottom : targetRect.top - height;
  return <div ref={ref} style={{ position: 'absolute', top }}>{children}</div>;
}
```

With `useEffect`, the user could briefly see the tooltip in the wrong position (a flicker). Use `useLayoutEffect` only when you need that guarantee, because it delays painting. It does nothing during server rendering. There is also `useInsertionEffect`, intended only for CSS-in-JS libraries that need to inject styles before layout effects run.

</details>

---

[&larr; Previous: Rules of Hooks](03-rules-of-hooks.md) | [Next: Memoization: useMemo, useCallback and memo &rarr;](05-memoization.md)
