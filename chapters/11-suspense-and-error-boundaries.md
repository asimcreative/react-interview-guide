# 11. Suspense and Error Boundaries

What `<Suspense>` does and what can trigger it, `lazy`, how transitions interact with Suspense, error boundaries and their limits, error reporting in React 19, and hiding UI with `<Activity>`.

[Back to contents](../README.md#contents)

---

### 1. What does `<Suspense>` do? `Junior`

<details>
<summary>Show answer</summary>

`<Suspense fallback={...}>` lets you declare a **loading state** for a part of the tree. If any component inside it **suspends** (is not ready to render yet, for example because it is waiting for code or data), React shows the `fallback` instead of that whole subtree, and switches to the content when everything inside is ready.

```jsx
<Suspense fallback={<PageSkeleton />}>
  <Header />
  <Suspense fallback={<p>Loading comments...</p>}>
    <Comments />
  </Suspense>
</Suspense>
```

Nested boundaries let you reveal the page progressively: the outer content appears first, inner sections stream in as they become ready. With streaming SSR, each boundary's HTML can be sent as soon as it is ready.

Design boundaries around **what the user should see together**, not around every component: too many spinners popping in at different times is worse than one well-placed skeleton.

</details>

### 2. What can trigger a Suspense boundary? `Mid`

<details>
<summary>Show answer</summary>

Only **Suspense-enabled** sources make a component suspend:

- **lazy-loaded components** created with `lazy`;
- **reading a promise with `use`**;
- **data fetching in Suspense-enabled frameworks and libraries** (for example, async Server Components, or data libraries with a Suspense mode).

Data fetched **inside an effect** or an event handler does **not** trigger Suspense: the component has already rendered by then, so you must manage loading state yourself.

```jsx
const Settings = lazy(() => import('./Settings'));

function Comments({ commentsPromise }) {
  const comments = use(commentsPromise); // suspends while pending
  return comments.map((c) => <p key={c.id}>{c.text}</p>);
}

function Profile() {
  const [data, setData] = useState(null);
  useEffect(() => {
    fetch('/api/profile').then((r) => r.json()).then(setData); // does NOT suspend
  }, []);
  if (!data) return <Spinner />; // manual loading state
  return <h1>{data.name}</h1>;
}
```

In React 19, when a component suspends, React commits the nearest fallback right away instead of first rendering its siblings, then "pre-warms" the suspended siblings in the background, so fallbacks appear sooner.

</details>

### 3. How does lazy loading with `lazy` work? `Junior`

<details>
<summary>Show answer</summary>

`lazy(load)` takes a function that returns a promise of a module with a **default export** that is a component, typically a dynamic `import()`. The bundler splits that module into a separate chunk, which is only downloaded the first time the component renders. While it loads, the component suspends.

```jsx
import { lazy, Suspense, useState } from 'react';

const MarkdownEditor = lazy(() => import('./MarkdownEditor.jsx'));
// Named export? Map it to a default:
const Chart = lazy(() => import('./charts.jsx').then((m) => ({ default: m.Chart })));

function PostEditor() {
  const [showPreview, setShowPreview] = useState(false);
  return (
    <>
      <button onClick={() => setShowPreview(true)}>Open editor</button>
      {showPreview && (
        <Suspense fallback={<p>Loading editor...</p>}>
          <MarkdownEditor />
        </Suspense>
      )}
    </>
  );
}
```

Declare lazy components at the **top level of a module**, never inside another component: a `lazy` call during render creates a new component type each time, which resets its state. Good candidates are routes and heavy, rarely used UI such as editors, charts and admin panels.

</details>

### 4. How do Suspense and transitions work together? `Senior`

<details>
<summary>Show answer</summary>

If an update causes **already visible** content to suspend, replacing it with a fallback would be jarring (the page "flashes" a spinner). When the update is marked as a **transition**, React instead keeps showing the old UI until the new content is ready, and `isPending` lets you show a subtle indicator.

```jsx
function Router() {
  const [page, setPage] = useState('/');
  const [isPending, startTransition] = useTransition();

  function navigate(url) {
    startTransition(() => setPage(url)); // keep the current page visible while the next one loads
  }

  return (
    <Layout isLoading={isPending}>
      <Suspense fallback={<PageSkeleton />}>
        {page === '/' ? <Home onNavigate={navigate} /> : <Article url={page} />}
      </Suspense>
    </Layout>
  );
}
```

Rules worth knowing:

- Transitions only avoid **hiding already revealed** content. Newly mounted Suspense boundaries still show their fallback.
- Frameworks' routers wrap navigations in transitions for this reason.
- To intentionally show the fallback again (for example, when navigating to a **different** profile), give the content a different `key` so React treats it as new content.

</details>

### 5. What is an error boundary, and what does it not catch? `Mid`

<details>
<summary>Show answer</summary>

An error boundary is a component that **catches errors thrown while rendering its children** (and in their lifecycle methods and effects), logs them, and renders a fallback UI instead of crashing the whole app. Without one, an uncaught render error unmounts the entire root.

Error boundaries must still be **class components** using `static getDerivedStateFromError` (to render the fallback) and/or `componentDidCatch` (to log). There is no hook equivalent; most apps use the `react-error-boundary` package or a framework's error files.

```jsx
class ErrorBoundary extends React.Component {
  state = { error: null };

  static getDerivedStateFromError(error) {
    return { error };
  }

  componentDidCatch(error, info) {
    reportError(error, info.componentStack);
  }

  render() {
    if (this.state.error) return this.props.fallback;
    return this.props.children;
  }
}

<ErrorBoundary fallback={<p>Something went wrong loading the chart.</p>}>
  <RevenueChart />
</ErrorBoundary>;
```

They **do not** catch:

- errors in **event handlers** (use `try`/`catch` there and set error state);
- errors in **asynchronous code** that runs outside React rendering, such as `setTimeout` callbacks or a promise you did not pass to React;
- errors thrown **in the error boundary itself** (the next boundary above catches those).

They **do** catch errors thrown inside **transitions and Actions**, and rejected promises read with `use`. Place boundaries at several levels: around the app for a last-resort screen, and around independent widgets so one failure does not take down the page.

</details>

### 6. How do you report and handle errors globally in React 19? `Mid`

<details>
<summary>Show answer</summary>

React 19 adds root-level options to `createRoot` and `hydrateRoot`:

- **`onCaughtError`**: called when an error boundary catches an error;
- **`onUncaughtError`**: called when an error is not caught by any boundary (the app unmounts);
- **`onRecoverableError`**: called when React automatically recovers from an error (for example, a hydration mismatch it fixed by client rendering).

```jsx
import { createRoot } from 'react-dom/client';

const root = createRoot(document.getElementById('root'), {
  onCaughtError(error, errorInfo) {
    monitoring.captureException(error, { componentStack: errorInfo.componentStack, handled: true });
  },
  onUncaughtError(error, errorInfo) {
    monitoring.captureException(error, { componentStack: errorInfo.componentStack, handled: false });
    showFatalErrorScreen();
  },
  onRecoverableError(error) {
    monitoring.captureMessage(`Recoverable: ${error.message}`);
  },
});

root.render(<App />);
```

React 19 also stopped re-throwing errors that a boundary has caught, which removes the duplicate console logs earlier versions produced. Errors in event handlers and async code still need your own `try`/`catch` and reporting, or global `window` error handlers.

</details>

### 7. What does `<Activity>` do, and how is it different from conditional rendering? `Senior`

<details>
<summary>Show answer</summary>

`<Activity>` (React 19.2) hides a part of the UI **without losing its state**. With `mode="hidden"`, React:

- keeps the component state and the DOM, including text typed into uncontrolled inputs;
- hides the DOM with `display: none`;
- **runs the cleanups of the effects** inside, and runs the effects again when the mode goes back to `"visible"`;
- still re-renders the hidden children on new props, but at a lower priority.

```jsx
import { Activity, useState } from 'react';

function Tabs() {
  const [tab, setTab] = useState('editor');

  return (
    <>
      <button onClick={() => setTab('editor')}>Editor</button>
      <button onClick={() => setTab('preview')}>Preview</button>

      <Activity mode={tab === 'editor' ? 'visible' : 'hidden'}>
        <Editor />
      </Activity>
      <Activity mode={tab === 'preview' ? 'visible' : 'hidden'}>
        <Preview />
      </Activity>
    </>
  );
}
```

| | `{open && <Panel />}` | `style={{ display: 'none' }}` | `<Activity mode="hidden">` |
| --- | --- | --- | --- |
| State and DOM kept | No | Yes | Yes |
| Effects while hidden | Cleaned up | **Keep running** | Cleaned up |
| Re-render priority while hidden | Not rendered | Normal | Low |

A boundary that starts hidden renders its children without running their effects, so it can prepare a tab or the next page in advance. Data is only preloaded if the children read it from a Suspense-enabled source (`use`, `lazy`, a framework), not if they fetch it in an effect.

**Common follow-up:** a hidden `<video>` keeps playing, because its DOM still exists. Pause it in an effect cleanup; `useLayoutEffect` fits here, because the cleanup belongs to the UI being hidden. In general, a component whose effects clean up correctly works inside `<Activity>` unchanged, and Strict Mode helps you find the ones that do not.

</details>

---

[&larr; Previous: Server Components](10-server-components.md) | [Next: Performance and Profiling &rarr;](12-performance-and-profiling.md)
