# 9. Actions and the New Hooks

React 19's Actions: async transitions with `useTransition`, `useActionState`, `useOptimistic`, the `use` API for promises, `useDeferredValue`, and how errors in Actions are handled.

[Back to contents](../README.md#contents)

---

### 1. What are Actions in React 19? `Mid`

<details>
<summary>Show answer</summary>

By convention, an **Action** is a function that triggers a transition, usually an `async` function that performs a mutation (saving a form, liking a post) and then updates the UI. React 19 builds first-class support around them:

- **`startTransition` accepts async functions**, and `isPending` stays `true` until the whole async function finishes.
- **`<form action={fn}>`** and `formAction` accept functions and run them as Actions (see [Forms](08-forms.md#3-how-do-forms-work-with-actions-in-react-19-mid)).
- **`useActionState`** tracks an Action's result and pending state.
- **`useOptimistic`** shows an optimistic result while the Action runs.
- **`useFormStatus`** (from `react-dom`) reads the pending state of a parent form.

What you get for free: a pending state, errors surfaced to error boundaries, optimistic updates that revert automatically, and forms that reset after success. Before React 19 you typically hand-wrote `isLoading`, `error` and "reset on success" state for every mutation.

</details>

### 2. How does `useTransition` work with async functions? `Mid`

<details>
<summary>Show answer</summary>

`useTransition()` returns `[isPending, startTransition]`. Updates inside `startTransition` are marked as **non-urgent**: React can interrupt them to handle more urgent updates (like typing), and it keeps showing the current UI instead of a Suspense fallback while the transition renders.

In React 19 the function can be `async`, and `isPending` is `true` from the moment you start the transition until the async work finishes:

```jsx
function UpdateName() {
  const [name, setName] = useState('');
  const [error, setError] = useState(null);
  const [isPending, startTransition] = useTransition();

  function handleSubmit() {
    startTransition(async () => {
      const result = await updateName(name);
      // State updates after an await need their own startTransition
      startTransition(() => {
        if (result.error) setError(result.error);
        else setError(null);
      });
    });
  }

  return (
    <div>
      <input value={name} onChange={(e) => setName(e.target.value)} />
      <button onClick={handleSubmit} disabled={isPending}>
        {isPending ? 'Saving...' : 'Update'}
      </button>
      {error && <p role="alert">{error}</p>}
    </div>
  );
}
```

The nested `startTransition` after `await` is a current limitation: React cannot yet track the async context across `await`, so updates that run after it would otherwise not be part of the transition. Also note that the input itself stays a normal, urgent state update; you cannot use transitions to control text inputs.

</details>

### 3. How does `useActionState` work? `Mid`

<details>
<summary>Show answer</summary>

`useActionState(action, initialState)` wraps an Action and returns `[state, dispatchAction, isPending]`:

- your `action` is called as `action(previousState, payload)` and **returns the next state** (or a promise of it);
- `state` is the last returned value (initially `initialState`);
- `dispatchAction` is what you pass to `<form action>` (it then receives the `FormData` as `payload`) or call inside a transition;
- `isPending` is `true` while the action runs.

```jsx
import { useActionState } from 'react';

async function subscribe(previousState, formData) {
  const email = formData.get('email');
  if (!email.includes('@')) {
    return { status: 'error', message: 'Please enter a valid email.', email };
  }
  const response = await fetch('/api/subscribe', { method: 'POST', body: formData });
  if (!response.ok) return { status: 'error', message: 'Could not subscribe. Try again.', email };
  return { status: 'success', message: 'Thanks for subscribing!', email: '' };
}

function NewsletterForm() {
  const [state, formAction, isPending] = useActionState(subscribe, { status: 'idle', message: '', email: '' });

  return (
    <form action={formAction}>
      <input name="email" type="email" defaultValue={state.email} aria-describedby="newsletter-status" />
      <button disabled={isPending}>{isPending ? 'Subscribing...' : 'Subscribe'}</button>
      <p id="newsletter-status" role="status">{state.message}</p>
    </form>
  );
}
```

Because each call receives the previous state, multiple dispatches are **queued and run in order**. Returning errors as state (instead of throwing) is the recommended way to handle **expected** failures like validation errors. The optional third argument, a permalink, is used with Server Functions so that a form can submit before JavaScript loads.

</details>

### 4. How does `useOptimistic` work? `Mid`

<details>
<summary>Show answer</summary>

`useOptimistic(state, updateFn)` returns `[optimisticState, addOptimistic]`. While an Action is running, calling `addOptimistic(value)` immediately shows `updateFn(currentState, value)`. When the Action finishes, React drops the optimistic value and shows the real `state` again, which by then should include the confirmed change. If the Action fails, the UI **automatically reverts** to the real state.

```jsx
import { useOptimistic } from 'react';

function Thread({ messages, sendMessage }) {
  const [optimisticMessages, addOptimisticMessage] = useOptimistic(
    messages,
    (current, text) => [...current, { id: `temp-${current.length}`, text, sending: true }],
  );

  async function formAction(formData) {
    const text = formData.get('message');
    addOptimisticMessage(text);  // shown instantly
    await sendMessage(text);     // the parent updates `messages` when this succeeds
  }

  return (
    <>
      <ul>
        {optimisticMessages.map((m) => (
          <li key={m.id} style={{ opacity: m.sending ? 0.6 : 1 }}>{m.text}</li>
        ))}
      </ul>
      <form action={formAction}>
        <input name="message" aria-label="Message" />
        <button>Send</button>
      </form>
    </>
  );
}
```

`addOptimistic` must be called inside an Action (a form action or `startTransition`). Conceptually, the displayed value is the real state with all pending optimistic updates applied on top:

```js run
const updateFn = (current, text) => [...current, `${text} (sending)`];

const confirmed = ['Hi'];
const pending = ['How are you?', 'Free for lunch?'];

const shown = pending.reduce(updateFn, confirmed);
console.log(shown.join(' | ')); // → Hi | How are you? (sending) | Free for lunch? (sending)

// When the actions settle, pending updates are dropped and the confirmed state is shown
const confirmedAfterServer = ['Hi', 'How are you?', 'Free for lunch?'];
console.log([].reduce(updateFn, confirmedAfterServer).join(' | ')); // → Hi | How are you? | Free for lunch?
```

Use optimistic updates for actions that almost always succeed (likes, sending messages, toggles), and make failures visible when they do happen.

</details>

### 5. What is the `use` API, and how does it work with promises? `Mid`

<details>
<summary>Show answer</summary>

`use(promise)` reads the value of a promise during render. If the promise is pending, the component **suspends** and the nearest `<Suspense>` boundary shows its fallback; when it resolves, React renders again with the value. If it rejects, the nearest **error boundary** handles it.

The key rule: **the promise must be stable across renders**. A promise created during render in a Client Component is new on every render, so it would suspend forever. Create promises outside rendering: in a Server Component (and pass them down), in a router loader, or through a Suspense-compatible cache or data library.

```jsx
// Server Component: start the request, do not await it
import { Suspense } from 'react';
import Comments from './Comments';

export default async function PostPage({ postId }) {
  const post = await getPost(postId);          // needed for the first paint
  const commentsPromise = getComments(postId); // streamed in later

  return (
    <article>
      <h1>{post.title}</h1>
      <Suspense fallback={<p>Loading comments...</p>}>
        <Comments commentsPromise={commentsPromise} />
      </Suspense>
    </article>
  );
}
```

```jsx
// Comments.jsx
'use client';
import { use } from 'react';

export default function Comments({ commentsPromise }) {
  const comments = use(commentsPromise);
  return comments.map((c) => <p key={c.id}>{c.text}</p>);
}
```

`use` can also read context, and unlike other hooks it can be called conditionally. It cannot be called inside `try`/`catch`.

</details>

### 6. What is `useDeferredValue`, and how is it different from debouncing? `Mid`

<details>
<summary>Show answer</summary>

`useDeferredValue(value)` returns a version of `value` that may **lag behind** during urgent updates. React first re-renders with the old deferred value (so the input stays responsive), then tries a background render with the new value, which it abandons if the value changes again. React 19 added an optional **initial value**: `useDeferredValue(value, initialValue)` is used for the first render.

```jsx
function SearchPage() {
  const [query, setQuery] = useState('');
  const deferredQuery = useDeferredValue(query, '');
  const isStale = query !== deferredQuery;

  return (
    <>
      <input value={query} onChange={(e) => setQuery(e.target.value)} aria-label="Search" />
      <div style={{ opacity: isStale ? 0.6 : 1 }}>
        <SlowResults query={deferredQuery} /> {/* should be wrapped in memo to benefit */}
      </div>
    </>
  );
}
```

Compared with debouncing:

- there is **no fixed delay**: on a fast device the deferred render happens almost immediately, on a slow device it waits as needed;
- the background render is **interruptible**, so keystrokes are never blocked by a slow render;
- it does **not** reduce the number of network requests by itself. Debounce or throttle is still the right tool to limit requests.

</details>

### 7. How should you handle errors in Actions? `Mid`

<details>
<summary>Show answer</summary>

Separate **expected** errors from **unexpected** ones:

- **Expected errors** (validation failures, "email already registered", a 409 conflict): return them as data. With `useActionState`, return an error state and render it next to the form.
- **Unexpected errors** (bugs, the server being down): let them throw. An error thrown inside a transition, including a form Action, is rendered by the **nearest error boundary**, and optimistic updates made with `useOptimistic` revert automatically.

```jsx
async function createProject(prevState, formData) {
  const name = String(formData.get('name') ?? '').trim();
  if (!name) return { error: 'Name is required' };      // expected: show in the form

  const response = await fetch('/api/projects', { method: 'POST', body: formData });
  if (response.status === 409) return { error: 'A project with this name already exists' };
  if (!response.ok) throw new Error(`Unexpected response: ${response.status}`); // error boundary

  return { error: null };
}
```

Also report unexpected errors to your monitoring service, for example with the root-level `onCaughtError` and `onUncaughtError` options of `createRoot` (see [Suspense and Error Boundaries](11-suspense-and-error-boundaries.md)).

</details>

---

[&larr; Previous: Forms: Controlled and Uncontrolled](08-forms.md) | [Next: Server Components &rarr;](10-server-components.md)
