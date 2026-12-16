# 7. Context and Performance

What context is for, how it triggers re-renders and how to limit them, whether it is a state management tool, reading context with `use`, and common mistakes.

[Back to contents](../README.md#contents)

---

### 1. What problem does context solve, and how do you use it in React 19? `Junior`

<details>
<summary>Show answer</summary>

Context lets a component provide a value to **every component below it**, at any depth, without passing props through each level (prop drilling). Typical uses: theme, current user, locale, feature flags, or a store or dispatch function.

```jsx
import { createContext, useContext, useState } from 'react';

const ThemeContext = createContext('light'); // default when there is no provider above

function App() {
  const [theme, setTheme] = useState('dark');
  return (
    // React 19: render the context itself as the provider
    <ThemeContext value={theme}>
      <Toolbar />
      <button onClick={() => setTheme((t) => (t === 'dark' ? 'light' : 'dark'))}>Toggle</button>
    </ThemeContext>
  );
}

function Toolbar() {
  return <ThemedButton />; // no theme prop needed
}

function ThemedButton() {
  const theme = useContext(ThemeContext);
  return <button className={`btn-${theme}`}>Save</button>;
}
```

In React 19, `<ThemeContext value={...}>` replaces `<ThemeContext.Provider value={...}>`; the `.Provider` form still works and is planned for deprecation. Before reaching for context, consider passing props or using composition (passing JSX as `children`), which keeps data flow explicit.

</details>

### 2. Why does context cause re-renders, and how do you limit them? `Mid`

<details>
<summary>Show answer</summary>

When a provider's `value` changes (compared with `Object.is`), **every component that reads that context re-renders**, even if it only uses one field of a large object, and even if it is wrapped in `memo`.

Ways to limit the impact:

1. **Keep the value stable**: if the provider's component re-renders for unrelated reasons, a value created inline (`value={{ user, logout }}`) is a new object every time and re-renders all consumers. Memoize it.
2. **Split contexts** by how often the data changes and who needs it: for example, separate the state from the functions that update it, or separate the user from the theme.
3. **Keep fast-changing values out of context** (mouse position, input text, animation progress). Use local state or a store with selectors.
4. **Move the provider down** so it wraps only the subtree that needs it.

```jsx
const CartStateContext = createContext(null);
const CartDispatchContext = createContext(null);

function CartProvider({ children }) {
  const [state, dispatch] = useReducer(cartReducer, { items: [] });
  return (
    <CartDispatchContext value={dispatch}>   {/* dispatch never changes */}
      <CartStateContext value={state}>{children}</CartStateContext>
    </CartDispatchContext>
  );
}

// Components that only add items read the dispatch context
// and do not re-render when the cart contents change.
function AddToCartButton({ product }) {
  const dispatch = useContext(CartDispatchContext);
  return <button onClick={() => dispatch({ type: 'added', item: product })}>Add</button>;
}
```

If the value is an object built from several values, wrap it in `useMemo` (and functions in `useCallback`), or rely on the React Compiler to do so.

</details>

### 3. Is context a state management solution? `Mid`

<details>
<summary>Show answer</summary>

Not by itself. Context is a **dependency injection** mechanism: it transports a value down the tree. The state still lives in `useState` or `useReducer` in the provider component. "Context plus `useReducer`" is a perfectly good state management approach for low-frequency, app-wide state (current user, theme, permissions, a small cart).

It becomes a poor fit when:

- the state changes frequently and many components read different slices of it, because context has **no selectors**: every consumer re-renders on every change;
- you need middleware, devtools, persistence or fine-grained subscriptions;
- you are caching **server data**, which needs invalidation, refetching and deduplication.

In those cases, a dedicated store (Redux Toolkit, Zustand, Jotai and similar libraries use `useSyncExternalStore` to subscribe components to just the slice they need) or a server-state library (TanStack Query) is a better tool. See [State Management Trade-offs](15-state-management.md).

</details>

### 4. How can you read context conditionally with `use`? `Mid`

<details>
<summary>Show answer</summary>

React 19's `use(Context)` returns the same value as `useContext(Context)`, but because `use` can be called inside conditions and loops, you can read context only when you need it, for example after an early return.

```jsx
import { use } from 'react';

function Price({ amount, showCurrency }) {
  if (amount == null) return null;

  if (showCurrency) {
    const { currency, locale } = use(LocaleContext);
    return <span>{new Intl.NumberFormat(locale, { style: 'currency', currency }).format(amount)}</span>;
  }

  return <span>{amount}</span>;
}
```

Like `useContext`, it reads the value from the **closest provider above** the component, and the component re-renders when that value changes. `useContext` remains fine for the common, unconditional case.

</details>

### 5. What are common mistakes when using context? `Mid`

<details>
<summary>Show answer</summary>

- **Creating a new object as the value on every render** (`value={{ user, setUser }}`) when the provider re-renders often, re-rendering every consumer.
- **One giant "app context"** holding everything, so any change re-renders the whole app.
- **Putting high-frequency state in context**, such as form input values or scroll position.
- **Forgetting the provider**, so components silently get the default value. A common safeguard is a custom hook that throws a clear error:

```jsx
const AuthContext = createContext(null);

export function useAuth() {
  const auth = useContext(AuthContext);
  if (auth === null) throw new Error('useAuth must be used inside <AuthProvider>');
  return auth;
}
```

- **Using context to avoid passing props one or two levels**, which hides data flow and makes components harder to reuse. Props and composition are often clearer.
- **Expecting `memo` to stop context re-renders**: a memoized component that reads a context still re-renders when the context value changes.

</details>

---

[&larr; Previous: Refs](06-refs.md) | [Next: Forms: Controlled and Uncontrolled &rarr;](08-forms.md)
