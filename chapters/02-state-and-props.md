# 2. State and Props

The difference between state and props, state as a snapshot, batching and updater functions, immutable updates, derived state, where state should live, and when to reach for `useReducer`.

[Back to contents](../README.md#contents)

---

### 1. What is the difference between state and props? `Junior`

<details>
<summary>Show answer</summary>

| | Props | State |
| --- | --- | --- |
| Owned by | The **parent** that renders the component | The **component itself** |
| Who can change it | Only the parent (by rendering with new props) | The component, through its setter or `dispatch` |
| Purpose | Configure a component, pass data and callbacks down | Remember information that changes over time due to interaction |
| Mutability | Read-only inside the component | Replaced (never mutated) with a setter |

```jsx
function Counter({ step = 1, label }) {   // props: given by the parent
  const [count, setCount] = useState(0);  // state: owned by Counter
  return (
    <button onClick={() => setCount(count + step)}>
      {label}: {count}
    </button>
  );
}

<Counter label="Likes" step={2} />;
```

Data flows **down** through props; changes flow **up** through callback props (`onChange`, `onSubmit`). Props in React 19 can also include `ref` for function components.

</details>

### 2. Why don't you see the new state value right after calling the setter? `Junior`

<details>
<summary>Show answer</summary>

State behaves like a **snapshot**. During a render, `count` is a constant for that render. Calling `setCount` does not change the variable; it **queues** an update and asks React for a new render, in which `useState` returns the new value.

```jsx
function handleClick() {
  setCount(count + 1);
  console.log(count); // still the old value: this render's snapshot
}
```

Event handlers and effects created during a render also "see" that render's values, even if they run later (for example in a `setTimeout`). If you need the next value right away, compute it into a variable first: `const next = count + 1; setCount(next); doSomething(next);`.

</details>

### 3. What is automatic batching, and when should you use an updater function? `Junior`

<details>
<summary>Show answer</summary>

React **batches** state updates: all updates queued during the same event (and, since React 18, also inside promises, timeouts and native event handlers) are processed together in a single re-render.

When processing the queue, React treats each entry in order: a **value** replaces the state, and an **updater function** (`c => c + 1`) receives the result of the previous entry. So if the next state depends on the previous state, and you update it more than once before the next render, use an updater.

The simulation below follows the same algorithm React uses to process a state queue:

```js run
function processQueue(baseState, queue) {
  let state = baseState;
  for (const update of queue) {
    state = typeof update === 'function' ? update(state) : update;
  }
  return state;
}

const count = 0; // the snapshot value during this render

// setCount(count + 1) three times: each call queues "replace with 1"
console.log(processQueue(count, [count + 1, count + 1, count + 1])); // → 1

// setCount(c => c + 1) three times: each call receives the previous result
console.log(processQueue(count, [(c) => c + 1, (c) => c + 1, (c) => c + 1])); // → 3

// setCount(count + 5) then setCount(c => c + 1)
console.log(processQueue(count, [count + 5, (c) => c + 1])); // → 6
```

Updater functions must be pure, because Strict Mode calls them twice in development. A common naming convention is the first letter of the state variable (`setCount(c => c + 1)`) or a `prev` prefix.

If you ever need to apply an update to the DOM synchronously (for example, to scroll to a newly added item right away), `flushSync` from `react-dom` forces it, but use it rarely because it hurts performance.

</details>

### 4. Why must you treat state as immutable? `Junior`

<details>
<summary>Show answer</summary>

React decides whether state changed with `Object.is(oldValue, newValue)`. If you **mutate** an object or array and pass the same reference to the setter, React sees "no change" and may skip the re-render. Even when something else causes a render, mutation breaks memoized children, effects with that dependency, and features that rely on comparing previous and next state.

Always create a new object or array with the change applied:

```js run
const state = {
  user: { name: 'Ali', city: 'Lahore' },
  todos: [{ id: 1, text: 'Learn React', done: false }],
};

// Update a nested field: copy every level on the path to the change
const next = { ...state, user: { ...state.user, city: 'Karachi' } };

// Arrays: add, remove and update without mutating
const added = [...state.todos, { id: 2, text: 'Write tests', done: false }];
const toggled = added.map((t) => (t.id === 1 ? { ...t, done: !t.done } : t));
const removed = toggled.filter((t) => t.id !== 2);

console.log(state.user.city, next.user.city);          // → Lahore Karachi
console.log(state.todos.length, added.length);         // → 1 2
console.log(state.todos[0].done, toggled[0].done);     // → false true
console.log(removed.length, next.todos === state.todos); // → 1 true
```

Unchanged branches (`next.todos`) keep their reference, which lets memoized children skip work. For deeply nested updates, flatten the state shape or use a helper such as Immer (`useImmer`), which lets you write mutating code that produces a new object.

</details>

### 5. What is derived state, and why should you avoid storing it? `Mid`

<details>
<summary>Show answer</summary>

Derived state is any value that can be **computed from existing props or state**. Storing it in its own `useState` and keeping it in sync with an effect causes an extra render, a frame with stale values, and bugs when you forget to sync.

```jsx
// Avoid: redundant state synchronized by an effect
function TodoList({ todos, filter }) {
  const [visibleTodos, setVisibleTodos] = useState([]);
  useEffect(() => {
    setVisibleTodos(todos.filter((t) => matches(t, filter)));
  }, [todos, filter]);
  // ...
}

// Prefer: compute during render
function TodoList({ todos, filter }) {
  const visibleTodos = todos.filter((t) => matches(t, filter));
  // If profiling shows the filter is expensive:
  // const visibleTodos = useMemo(() => todos.filter((t) => matches(t, filter)), [todos, filter]);
  // ...
}
```

The same applies to values like `fullName` from `firstName` and `lastName`, or `selectedItem` when you could store `selectedId` and look the item up. A good rule: store the **minimal** state, and derive everything else.

</details>

### 6. Where should state live, and what does "lifting state up" mean? `Junior`

<details>
<summary>Show answer</summary>

Keep state **as close as possible to where it is used** (colocation). When two sibling components need the same state, **lift it up** to their closest common parent, and pass the value and an update callback down as props. The parent becomes the single source of truth.

```jsx
function Accordion() {
  const [openIndex, setOpenIndex] = useState(0); // lifted: only one panel can be open

  return (
    <>
      <Panel title="Shipping" isOpen={openIndex === 0} onOpen={() => setOpenIndex(0)} />
      <Panel title="Returns" isOpen={openIndex === 1} onOpen={() => setOpenIndex(1)} />
    </>
  );
}

function Panel({ title, isOpen, onOpen }) {
  return (
    <section>
      <h3>{title}</h3>
      {isOpen ? <p>...</p> : <button onClick={onOpen}>Show</button>}
    </section>
  );
}
```

Lifting too high makes large parts of the tree re-render on every change, so lift only as far as needed. When many distant components need the same state, consider context or a store (see [State Management Trade-offs](15-state-management.md)).

</details>

### 7. When should you use `useReducer` instead of `useState`? `Mid`

<details>
<summary>Show answer</summary>

`useReducer(reducer, initialState)` moves update logic into a **pure function** `(state, action) => newState`, and components `dispatch` actions that describe **what happened**. Prefer it when:

- the next state depends on the previous state in non-trivial ways;
- several pieces of state change together (form status, data and error);
- many event handlers update the same state in different ways;
- you want to test the update logic without rendering anything.

```js run
function cartReducer(state, action) {
  switch (action.type) {
    case 'added': {
      const existing = state.items.find((i) => i.id === action.item.id);
      const items = existing
        ? state.items.map((i) => (i.id === action.item.id ? { ...i, qty: i.qty + 1 } : i))
        : [...state.items, { ...action.item, qty: 1 }];
      return { ...state, items };
    }
    case 'removed':
      return { ...state, items: state.items.filter((i) => i.id !== action.id) };
    default:
      throw new Error(`Unknown action: ${action.type}`);
  }
}

// A reducer is plain JavaScript, so you can test it without React
let state = { items: [] };
state = cartReducer(state, { type: 'added', item: { id: 'book', price: 20 } });
state = cartReducer(state, { type: 'added', item: { id: 'book', price: 20 } });
state = cartReducer(state, { type: 'added', item: { id: 'pen', price: 2 } });
state = cartReducer(state, { type: 'removed', id: 'pen' });
console.log(JSON.stringify(state.items)); // → [{"id":"book","price":20,"qty":2}]
```

```jsx
const [state, dispatch] = useReducer(cartReducer, { items: [] });
<button onClick={() => dispatch({ type: 'added', item: product })}>Add to cart</button>;
```

`dispatch` has a stable identity, so it is safe to pass down or put in context. For one or two independent values, `useState` is simpler.

</details>

---

[&larr; Previous: Rendering, Reconciliation and Keys](01-rendering-and-reconciliation.md) | [Next: Rules of Hooks &rarr;](03-rules-of-hooks.md)
