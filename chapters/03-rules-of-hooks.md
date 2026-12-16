# 3. Rules of Hooks

The rules of hooks, why React depends on call order, custom hooks, how `use` differs, and how tooling enforces the rules.

[Back to contents](../README.md#contents)

---

### 1. What are the rules of hooks? `Junior`

<details>
<summary>Show answer</summary>

1. **Only call hooks at the top level** of a component or custom hook: not inside conditions, loops, nested functions, `try`/`catch` blocks, or after an early `return`.
2. **Only call hooks from React functions**: function components and custom hooks. Not from regular JavaScript functions, class components or event handlers.

```jsx
function Profile({ userId }) {
  if (!userId) return null;          // early return...
  const [tab, setTab] = useState(0); // ...before a hook: breaks the rules

  if (tab === 1) {
    useEffect(() => {});             // conditional hook: breaks the rules
  }
}

// Fixed: hooks first, conditions inside them or after them
function Profile({ userId }) {
  const [tab, setTab] = useState(0);
  useEffect(() => {
    if (tab === 1) {
      // conditional logic goes inside the effect
    }
  }, [tab]);
  if (!userId) return null;
  // ...
}
```

The one exception is `use`, which can be called conditionally (see question 4).

</details>

### 2. Why must hooks be called in the same order on every render? `Mid`

<details>
<summary>Show answer</summary>

Hooks have no names or keys. React stores each component's hook state in a list and matches each call to its slot **by call order**: the first `useState` call gets slot 0, the second gets slot 1, and so on. If a hook is skipped on one render, every later hook reads the wrong slot.

This simplified model shows the mechanism:

```js run
// A tiny model of how React stores hook state per component
function createComponentInstance(component) {
  const slots = [];
  let index = 0;

  function useState(initial) {
    const i = index++;
    if (!(i in slots)) slots[i] = initial;
    return [slots[i], (value) => (slots[i] = value)];
  }

  return {
    render(props) {
      index = 0; // every render walks the slots from the start
      return component(props, useState);
    },
  };
}

function Form({ showAge }, useState) {
  const [name] = useState('Ali');
  if (showAge) {
    const [age] = useState(30); // conditional: breaks the rules
  }
  const [city] = useState('Lahore');
  return `name=${name}, city=${city}`;
}

const form = createComponentInstance(Form);
console.log(form.render({ showAge: true }));  // → name=Ali, city=Lahore
console.log(form.render({ showAge: false })); // → name=Ali, city=30
```

On the second render the `age` hook is skipped, so `city` reads slot 1, which holds `30`. Real React detects this and warns that the order of hooks changed, but the underlying problem is the same: state gets attached to the wrong hook.

</details>

### 3. What is a custom hook, and when should you write one? `Mid`

<details>
<summary>Show answer</summary>

A custom hook is a function whose name starts with **`use`** and that calls other hooks. It lets components **share stateful logic**, not state itself: each component that calls the hook gets its own independent state.

```jsx
function useOnlineStatus() {
  const [isOnline, setIsOnline] = useState(() => navigator.onLine);

  useEffect(() => {
    const update = () => setIsOnline(navigator.onLine);
    window.addEventListener('online', update);
    window.addEventListener('offline', update);
    return () => {
      window.removeEventListener('online', update);
      window.removeEventListener('offline', update);
    };
  }, []);

  return isOnline;
}

function SaveButton() {
  const isOnline = useOnlineStatus();
  return <button disabled={!isOnline}>{isOnline ? 'Save' : 'Offline'}</button>;
}
```

Write one when the same combination of state and effects appears in several components, or when extracting it gives a complex component a clearer, intention-revealing name (`useChatRoom`, `useMediaQuery`). Avoid lifecycle-style wrappers like `useMount` that hide what is being synchronized. The `use` prefix matters: it tells people and the linter that the rules of hooks apply inside. A function that calls no hooks should not be named `useSomething`.

</details>

### 4. How is `use` different from other hooks? `Mid`

<details>
<summary>Show answer</summary>

`use` (React 19) reads the value of a **resource**: a promise or a context. Unlike other hooks, it **can be called conditionally and inside loops**, because it does not store state in a hook slot.

It still must be called from a component or a hook, and it cannot be called inside a `try`/`catch` block (use an error boundary to handle a rejected promise).

```jsx
import { use } from 'react';

function Heading({ children, highlighted }) {
  if (!children) return null;
  // Allowed: use after an early return, inside a condition
  const theme = highlighted ? use(ThemeContext) : null;
  return <h1 className={theme?.heading}>{children}</h1>;
}

function Comments({ commentsPromise }) {
  const comments = use(commentsPromise); // suspends until the promise resolves
  return comments.map((c) => <p key={c.id}>{c.text}</p>);
}
```

See [Actions and the New Hooks](09-actions-and-new-hooks.md) for how `use` works with promises and Suspense.

</details>

### 5. How do you enforce the rules of hooks in a codebase? `Junior`

<details>
<summary>Show answer</summary>

Use **`eslint-plugin-react-hooks`**:

- `rules-of-hooks` reports hooks called conditionally, in loops, or outside components and hooks;
- `exhaustive-deps` reports missing or unnecessary dependencies in `useEffect`, `useMemo`, `useCallback` and similar hooks.

Recent versions of the plugin also include rules that check code for patterns the React Compiler cannot optimize safely, such as mutating props or state, or reading refs during render. Treat its warnings as bugs rather than style issues; silencing `exhaustive-deps` with a comment is usually a sign the effect should be restructured (see [useEffect](04-use-effect.md)).

React's development build also warns at runtime when the hook order changes between renders.

</details>

---

[&larr; Previous: State and Props](02-state-and-props.md) | [Next: useEffect: Pitfalls and Cleanup &rarr;](04-use-effect.md)
