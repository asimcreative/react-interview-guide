# 10. Server Components

React Server Components basics: what they are, how they differ from server-side rendering, the `'use client'` and `'use server'` directives, what can cross the server-client boundary, Server Functions and their security, when a component must be a Client Component, and hydration mismatches.

Server Components need a framework or bundler integration (for example, Next.js App Router or React Router in its RSC mode), so the examples below are illustrative.

[Back to contents](../README.md#contents)

---

### 1. What are React Server Components? `Mid`

<details>
<summary>Show answer</summary>

Server Components are components that **render ahead of time on the server** (at build time or per request) and send their rendered result to the client, **not their code**. They can be `async` and read data directly from a database, the file system or internal services.

Benefits:

- **Less JavaScript in the browser**: a Server Component and its dependencies (a Markdown parser, a date library) are never shipped to the client.
- **Data fetching next to the component** without client-server waterfalls or a separate API layer.
- **Secrets stay on the server** (API keys, database credentials).

Limitations: no state, no effects, no event handlers, no browser APIs. Those belong in Client Components, which Server Components can render.

```jsx
// A Server Component (the default in frameworks that support RSC)
import { db } from './db';
import LikeButton from './LikeButton'; // a Client Component

export default async function ProductPage({ id }) {
  const product = await db.products.find(id); // runs on the server only
  return (
    <main>
      <h1>{product.name}</h1>
      <p>{product.description}</p>
      <LikeButton productId={product.id} initialLikes={product.likes} />
    </main>
  );
}
```

</details>

### 2. What is the difference between Server Components and server-side rendering? `Mid`

<details>
<summary>Show answer</summary>

They solve different problems and are often used together.

- **Server-side rendering (SSR)** takes your component tree, including Client Components, and renders it to **HTML** for the first page load. The browser then downloads the JavaScript for all those components and **hydrates** them to make them interactive. Every component's code still ships to the client.
- **Server Components** produce a serialized description of the UI (the RSC payload), not HTML. Their code **never** ships to the client, and they can be re-fetched and merged into the existing UI on navigation without losing client state.

In a typical framework, a request renders Server Components into the RSC payload, then SSR turns the result (including Client Components) into HTML for a fast first paint, and hydration makes the Client Components interactive.

| | SSR | Server Components |
| --- | --- | --- |
| Output | HTML | RSC payload (serialized component tree) |
| Code sent to the browser | Yes, for hydration | No |
| Can use state and effects | Yes (after hydration) | No |
| When it runs | On each request (or at build time for static generation) | On the server, per request or at build time |

</details>

### 3. What do `'use client'` and `'use server'` mean? `Mid`

<details>
<summary>Show answer</summary>

- **`'use client'`** at the top of a file marks a **boundary**: that module and everything it imports become part of the client bundle. Components exported from it are Client Components when rendered from a Server Component. You do not need it in every client file, only at the entry points where server code imports client code.
- **`'use server'`** marks **Server Functions**: async functions that run on the server but can be called from the client (for example, passed to a form's `action`). It goes at the top of a file (all exports become Server Functions) or at the top of an async function body.

A very common misconception: **`'use server'` does not mark Server Components**. Server Components need no directive at all; they are the default in an RSC environment.

```jsx
// LikeButton.jsx
'use client';
import { useState } from 'react';
import { likeProduct } from './actions';

export default function LikeButton({ productId, initialLikes }) {
  const [likes, setLikes] = useState(initialLikes);
  return (
    <button onClick={async () => setLikes(await likeProduct(productId))}>
      Like ({likes})
    </button>
  );
}
```

```js
// actions.js
'use server';

export async function likeProduct(productId) {
  const user = await requireUser(); // authenticate on every call
  return db.likes.add({ productId, userId: user.id });
}
```

</details>

### 4. What can you pass from a Server Component to a Client Component? `Mid`

<details>
<summary>Show answer</summary>

Props crossing the server-client boundary must be **serializable** by React:

- **Allowed**: strings, numbers, booleans, `null`, `undefined`, bigints, plain objects and arrays of those, `Date`, `Map`, `Set`, typed arrays, **promises** (read them with `use`), **JSX elements** (including Server Components rendered as `children`), and **Server Functions**.
- **Not allowed**: regular functions (event handlers), class instances, symbols that are not globally registered.

A powerful pattern is passing Server Components **as children** to Client Components. The client component controls the layout and interactivity while the children are still rendered on the server:

```jsx
// Server Component
import Tabs from './Tabs'; // 'use client'

export default async function Dashboard() {
  return (
    <Tabs>
      <SalesReport />   {/* Server Component, rendered on the server */}
      <TrafficReport /> {/* Server Component, rendered on the server */}
    </Tabs>
  );
}
```

A Client Component **cannot import** a Server Component directly (anything it imports becomes client code), but it can render one it receives as a prop.

</details>

### 5. How do Server Functions work, and what security considerations apply? `Senior`

<details>
<summary>Show answer</summary>

When a Client Component calls a Server Function, the framework sends a network request with the serialized arguments to an endpoint that runs the function on the server and returns the serialized result. Used as a form `action`, it can work even before the JavaScript bundle loads (progressive enhancement). Server Functions used in a form or Action context are often called **Server Actions**.

Because every Server Function is effectively a **public HTTP endpoint**, treat it like one:

- **Authenticate and authorize inside the function** on every call. Do not rely on the button being hidden in the UI.
- **Validate all arguments** (with a schema), because a client can send anything, not just what your form produces.
- **Do not trust IDs from the client** for ownership: look up the record and check that the current user may modify it.
- **Do not return more data than needed**; anything returned reaches the browser.
- Keep server-only modules out of client bundles; many setups provide a `server-only` package that fails the build if such a module is imported from client code.

```js
'use server';
import { z } from 'zod';

const Input = z.object({ projectId: z.string().uuid(), name: z.string().min(1).max(100) });

export async function renameProject(input) {
  const user = await requireUser();
  const { projectId, name } = Input.parse(input);

  const project = await db.projects.find(projectId);
  if (!project || project.ownerId !== user.id) throw new Error('Not allowed');

  await db.projects.update(projectId, { name });
  return { ok: true };
}
```

Server Functions are designed for **mutations**. For reading data, fetch it in Server Components instead of calling a Server Function from the client.

</details>

### 6. When should a component be a Client Component? `Junior`

<details>
<summary>Show answer</summary>

Make a component a Client Component when it needs anything that only exists in the browser or across renders:

- **state and lifecycle**: `useState`, `useReducer`, `useEffect`, refs;
- **event handlers**: `onClick`, `onChange`, and so on;
- **browser APIs**: `window`, `localStorage`, geolocation, `IntersectionObserver`;
- **custom hooks** that use the above, and libraries that depend on them.

Keep the boundary **low in the tree**: make the small interactive leaf (a like button, a search box, a carousel) a Client Component, and keep the page, layout and data-heavy parts as Server Components. Marking a whole page `'use client'` because one button needs state ships the entire page's code to the browser.

Client Components still render on the server during SSR for the initial HTML, so their render code must not access `window` directly at the top level; use effects or check for the environment.

</details>

### 7. What causes a hydration mismatch, and how do you fix it? `Mid`

<details>
<summary>Show answer</summary>

Hydration attaches React to HTML that the server already rendered. It expects the **first client render to produce the same output** as the server. A mismatch happens when the render depends on something that differs between the two:

- `typeof window !== 'undefined'` checks, `localStorage`, `window.innerWidth` or `navigator` read during render;
- values that change every time: `Date.now()`, `new Date()`, `Math.random()`;
- locale or time zone formatting, when the server uses another locale than the visitor;
- invalid HTML nesting (a `<div>` inside a `<p>`), which the browser repairs before React sees it;
- browser extensions that change the page before React loads.

If **text or elements** differ, React throws away the server HTML up to the closest Suspense boundary (or the root), renders that part again on the client and calls `onRecoverableError`. The page works, but the fast first paint was wasted. If only an **attribute** differs, React logs an error in development and **leaves the server value in place**, so the element can stay wrong.

The fix is to render the same thing first and change it afterwards. `useSyncExternalStore` has a separate server snapshot for this, which React also uses while hydrating:

```jsx
import { useSyncExternalStore } from 'react';

function subscribe(callback) {
  window.addEventListener('online', callback);
  window.addEventListener('offline', callback);
  return () => {
    window.removeEventListener('online', callback);
    window.removeEventListener('offline', callback);
  };
}

function useOnlineStatus() {
  return useSyncExternalStore(
    subscribe,
    () => navigator.onLine, // on the client, after hydration
    () => true,             // on the server and during hydration
  );
}
```

Other options: set the value in an effect, use `useId` for generated IDs, or pass the server's value (a timestamp, the locale) to the client as a prop. For a single element whose text must differ, such as a timestamp, `suppressHydrationWarning` silences the error, but React then **keeps the server's text**. It works one level deep and is an escape hatch, not a fix.

</details>

---

[&larr; Previous: Actions and the New Hooks](09-actions-and-new-hooks.md) | [Next: Suspense and Error Boundaries &rarr;](11-suspense-and-error-boundaries.md)
