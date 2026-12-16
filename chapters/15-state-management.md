# 15. State Management Trade-offs

Kinds of state in a React app, when built-in state is enough, why server data needs different tools, choosing between context and external stores, keeping state in the URL, and how `useSyncExternalStore` works.

[Back to contents](../README.md#contents)

---

### 1. What kinds of state exist in a React app? `Mid`

<details>
<summary>Show answer</summary>

"State management" covers several different problems, and each has a natural home:

| Kind | Examples | Usual home |
| --- | --- | --- |
| **Local UI state** | Is the dropdown open, the current input text | `useState`/`useReducer` in the component |
| **Shared client state** | Current user, theme, shopping cart, multi-step wizard data | Lifted state, context, or a client store |
| **Server state (cache)** | Products, orders, comments fetched from an API | A server-state library or framework data loading |
| **URL state** | Current page, filters, sort order, selected tab | The URL (path and query string) |
| **Form state** | Field values, validation errors, dirty/touched flags | Uncontrolled inputs, form Actions, or a form library |

Many "we need Redux" problems disappear once server data moves to a data-fetching library and filters move to the URL: what remains is usually small enough for built-in state and context.

</details>

### 2. When is React's built-in state enough? `Mid`

<details>
<summary>Show answer</summary>

Built-in tools (`useState`, `useReducer`, lifting state up, context, and composition) are enough for most applications when:

- shared state changes **infrequently** (user session, theme, locale, permissions);
- state is shared by a **subtree** rather than the whole app;
- server data is handled by a dedicated tool or the framework.

Signs you may need more:

- many distant components read **different slices** of frequently changing state, and context causes too many re-renders;
- complex update logic spread across many components that would benefit from centralization, middleware or devtools (time-travel debugging);
- state must be read or updated **outside React** (from a WebSocket handler, a non-React widget).

Start with the simplest thing and introduce a library when a concrete pain appears, not because the app might grow.

</details>

### 3. Why should server data be managed differently from client state? `Mid`

<details>
<summary>Show answer</summary>

Server data is not really "your" state; it is a **cache of data owned by the server**. Managing it with `useState` and `useEffect` means re-implementing a lot of hard problems:

- caching and **deduplicating** identical requests from several components;
- deciding when data is **stale** and refetching (on focus, on reconnect, on an interval);
- **invalidating** related data after a mutation;
- loading and error states, retries with backoff, pagination and infinite scrolling;
- avoiding race conditions and memory leaks.

Libraries such as **TanStack Query**, **SWR**, **RTK Query** and **Apollo Client** solve these, and frameworks with loaders or Server Components move data fetching to the server.

```jsx
import { useMutation, useQuery, useQueryClient } from '@tanstack/react-query';

function TodoList() {
  const queryClient = useQueryClient();
  const { data: todos = [], isPending, error } = useQuery({
    queryKey: ['todos'],
    queryFn: () => fetch('/api/todos').then((r) => r.json()),
  });

  const addTodo = useMutation({
    mutationFn: (text) => fetch('/api/todos', { method: 'POST', body: JSON.stringify({ text }) }),
    onSuccess: () => queryClient.invalidateQueries({ queryKey: ['todos'] }), // refetch the list
  });

  if (isPending) return <p>Loading...</p>;
  if (error) return <p role="alert">Could not load todos.</p>;
  return (
    <>
      <ul>{todos.map((t) => <li key={t.id}>{t.text}</li>)}</ul>
      <button onClick={() => addTodo.mutate('New todo')}>Add</button>
    </>
  );
}
```

</details>

### 4. How do you choose between Context, Redux Toolkit, Zustand and Jotai? `Senior`

<details>
<summary>Show answer</summary>

| Option | Model | Strengths | Trade-offs |
| --- | --- | --- | --- |
| **Context + `useReducer`** | Value passed down the tree | Built in, no dependency, good for low-frequency global state | No selectors: every consumer re-renders on change |
| **Redux Toolkit** | Single store, actions and reducers (with Immer) | Predictable, excellent devtools, middleware, RTK Query for server data, well known in large teams | More concepts and structure |
| **Zustand** | Small store with hooks and selectors | Minimal API, components subscribe to slices, usable outside React | Less structure; conventions are up to the team |
| **Jotai** (or Recoil-style atoms) | Many small atoms composed bottom-up | Fine-grained updates, derived atoms, good for highly interactive UIs | State spread across many atoms can be harder to trace |

How to decide in an interview: describe the **kinds of state** first (see question 1), move server data to a server-state tool, and then pick the lightest client-state tool that handles the remaining needs: team familiarity, debugging needs, and how frequently and widely the state changes. All of the external stores above subscribe components through `useSyncExternalStore`, so they work correctly with concurrent rendering.

</details>

### 5. Why and when should you keep state in the URL? `Mid`

<details>
<summary>Show answer</summary>

State that describes **what the user is looking at** belongs in the URL: the current page, search query, filters, sort order, pagination, the selected tab, an open item. Benefits:

- the page can be **shared, bookmarked and reloaded** without losing the view;
- the **back and forward buttons** work as users expect;
- server rendering can produce the right page from the URL alone.

```jsx
// Framework-agnostic example with the URLSearchParams API
function useSearchParam(name, defaultValue = '') {
  const [value, setValue] = useState(
    () => new URLSearchParams(window.location.search).get(name) ?? defaultValue,
  );

  function update(next) {
    const params = new URLSearchParams(window.location.search);
    if (next) params.set(name, next);
    else params.delete(name);
    window.history.pushState(null, '', `?${params}`);
    setValue(next);
  }

  return [value, update];
}
```

In practice, use your router's search-param hooks (React Router, Next.js, TanStack Router), which also handle back and forward navigation. Do not put sensitive data or large blobs in the URL, and use `replaceState` (or the router's equivalent) for rapid changes such as typing, to avoid flooding the history.

</details>

### 6. What is `useSyncExternalStore` for? `Senior`

<details>
<summary>Show answer</summary>

`useSyncExternalStore(subscribe, getSnapshot, getServerSnapshot?)` subscribes a component to a store that lives **outside React** (a state library, browser APIs such as `navigator.onLine` or `matchMedia`, a WebSocket cache). It guarantees that all components see a **consistent** value during concurrent rendering (no "tearing" where different parts of the UI show different versions).

The contract: `subscribe(callback)` registers a listener and returns an unsubscribe function, and `getSnapshot()` returns the current value, which must return **the same reference** when nothing changed (otherwise React re-renders in a loop).

A minimal store with that contract, in plain JavaScript:

```js run
function createStore(initialState) {
  let state = initialState;
  const listeners = new Set();
  return {
    getSnapshot: () => state,
    subscribe(listener) {
      listeners.add(listener);
      return () => listeners.delete(listener);
    },
    setState(update) {
      const next = typeof update === 'function' ? update(state) : update;
      if (Object.is(next, state)) return; // no change, no notification
      state = next;
      listeners.forEach((listener) => listener());
    },
  };
}

const store = createStore({ count: 0, theme: 'light' });
const unsubscribe = store.subscribe(() => console.log('changed:', JSON.stringify(store.getSnapshot())));

store.setState((s) => ({ ...s, count: s.count + 1 })); // → changed: {"count":1,"theme":"light"}
store.setState((s) => s);                              // same reference: no notification
unsubscribe();
store.setState((s) => ({ ...s, theme: 'dark' }));      // no listeners left
console.log(store.getSnapshot().theme);                // → dark
```

```jsx
import { useSyncExternalStore } from 'react';

function useStore(store, selector) {
  return useSyncExternalStore(store.subscribe, () => selector(store.getSnapshot()));
}

function Counter() {
  const count = useStore(store, (s) => s.count); // a primitive, so the snapshot is stable
  return <button onClick={() => store.setState((s) => ({ ...s, count: s.count + 1 }))}>{count}</button>;
}
```

Pass a **stable** `subscribe` function (defined outside the component or memoized); a new function on every render makes React resubscribe each time. Selectors that build new objects need memoization, because a new object on every call breaks the "same reference" rule.

</details>

---

[&larr; Previous: Accessibility](14-accessibility.md) | [Back to contents](../README.md#contents)
