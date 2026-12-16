# 6. Refs

`useRef` vs state, DOM refs, passing refs as props in React 19, ref callbacks with cleanup, `useImperativeHandle`, and when not to use refs.

[Back to contents](../README.md#contents)

---

### 1. What is `useRef`, and how is it different from state? `Junior`

<details>
<summary>Show answer</summary>

`useRef(initialValue)` returns a plain object `{ current: initialValue }` that React keeps **for the whole lifetime of the component**. You can read and write `ref.current` freely.

| | `useRef` | `useState` |
| --- | --- | --- |
| Changing it re-renders | No | Yes |
| Mutable | Yes, `ref.current = x` | No, use the setter |
| Read during render | Should not (except for lazy initialization) | Yes |
| Typical use | DOM nodes, timer IDs, previous values, instances of non-React libraries | Anything that affects what is rendered |

```jsx
function Stopwatch() {
  const [elapsed, setElapsed] = useState(0);
  const intervalRef = useRef(null); // the interval ID is not displayed, so it does not need state

  function start() {
    const startedAt = Date.now() - elapsed;
    clearInterval(intervalRef.current);
    intervalRef.current = setInterval(() => setElapsed(Date.now() - startedAt), 100);
  }

  function stop() {
    clearInterval(intervalRef.current);
  }

  return (
    <>
      <output>{(elapsed / 1000).toFixed(1)}s</output>
      <button onClick={start}>Start</button>
      <button onClick={stop}>Stop</button>
    </>
  );
}
```

Rule of thumb: if changing the value should update the screen, it is state; if it is information the component needs to remember without affecting the output, a ref fits. In React 19's TypeScript types, `useRef` requires an argument (`useRef(null)`).

</details>

### 2. How do you access a DOM element with a ref? `Junior`

<details>
<summary>Show answer</summary>

Create a ref and pass it to the `ref` attribute of a built-in element. After React creates the DOM node, it sets `ref.current` to the node; when the node is removed, it sets it back to `null`. Use the node in **event handlers or effects**, not during render (during render it may not exist yet).

```jsx
function SearchBox() {
  const inputRef = useRef(null);

  return (
    <>
      <input ref={inputRef} type="search" aria-label="Search" />
      <button onClick={() => inputRef.current.focus()}>Focus search</button>
    </>
  );
}
```

Common uses: focusing inputs, scrolling an element into view, measuring size and position, playing media, and integrating with non-React libraries (maps, charts, editors) that need a container node.

</details>

### 3. How do you pass a ref to a child component in React 19? `Mid`

<details>
<summary>Show answer</summary>

In React 19, function components receive **`ref` as a regular prop**, so you can pass it straight through to a DOM element. `forwardRef` is no longer needed for function components (it still works, and is planned for deprecation in a future version).

```jsx
// React 19
function TextField({ label, ref, ...props }) {
  return (
    <label>
      {label}
      <input ref={ref} {...props} />
    </label>
  );
}

function SignupForm() {
  const emailRef = useRef(null);
  return (
    <form onSubmit={(e) => { e.preventDefault(); emailRef.current.focus(); }}>
      <TextField label="Email" type="email" ref={emailRef} />
    </form>
  );
}

// Before React 19, the same component needed forwardRef:
const TextFieldLegacy = forwardRef(function TextField({ label, ...props }, ref) {
  return <input ref={ref} {...props} />;
});
```

Class components still do not receive `ref` as a prop; a ref on a class component points to the instance.

</details>

### 4. What are ref callbacks, and what changed about them in React 19? `Mid`

<details>
<summary>Show answer</summary>

Instead of a ref object, you can pass a **function** to `ref`. React calls it with the DOM node when the node is attached. This is useful when you need to run code at that moment, or manage a dynamic number of refs (for example, one per list item).

React 19 lets a ref callback **return a cleanup function**, which React calls when the node is detached, similar to effect cleanup:

```jsx
function ImageGallery({ images }) {
  const nodesRef = useRef(new Map());

  return (
    <ul>
      {images.map((image) => (
        <li
          key={image.id}
          ref={(node) => {
            nodesRef.current.set(image.id, node);
            const observer = new IntersectionObserver(([entry]) => {
              if (entry.isIntersecting) loadImage(image.id);
            });
            observer.observe(node);

            return () => {
              observer.disconnect();
              nodesRef.current.delete(image.id);
            };
          }}
        >
          {image.alt}
        </li>
      ))}
    </ul>
  );
}
```

When a cleanup function is returned, React calls it on detach instead of calling the callback with `null`. Two details: an inline ref callback is a new function on every render, so React detaches and re-attaches it after each render (use a stable function if that is expensive); and in TypeScript, implicitly returning something from a ref callback (`ref={(node) => (instance = node)}`) is now rejected, because the return value is treated as a cleanup function. Use a block body instead.

</details>

### 5. What is `useImperativeHandle` for? `Senior`

<details>
<summary>Show answer</summary>

`useImperativeHandle(ref, createHandle, deps)` customizes **what a parent receives** through a ref. Instead of exposing the whole DOM node, you expose a small, intentional API.

```jsx
function VideoPlayer({ src, ref }) {
  const videoRef = useRef(null);

  useImperativeHandle(ref, () => ({
    play: () => videoRef.current.play(),
    pause: () => videoRef.current.pause(),
    seek: (seconds) => {
      videoRef.current.currentTime = seconds;
    },
  }), []);

  return <video ref={videoRef} src={src} />;
}

function Lesson() {
  const playerRef = useRef(null);
  return (
    <>
      <VideoPlayer ref={playerRef} src="/intro.mp4" />
      <button onClick={() => playerRef.current.seek(0)}>Restart</button>
    </>
  );
}
```

Use it sparingly. Most interactions should be expressed with props (`isPlaying`, `onEnded`); imperative handles fit actions that are not naturally state, such as focusing, scrolling, playing media or triggering an animation.

</details>

### 6. When should you avoid using refs? `Mid`

<details>
<summary>Show answer</summary>

- **Do not read or write `ref.current` during render** (except to lazily initialize it once). React does not know about ref changes, so the output becomes unpredictable, and the React Compiler cannot optimize such components.
- **Do not use a ref for values that should update the UI**: the screen will not change when the ref does. Use state.
- **Do not manipulate DOM that React manages**: removing or reordering nodes that React rendered leads to crashes when React tries to update them. Limit DOM manipulation to non-destructive actions (focus, scroll, measure) or to nodes React leaves empty for a third-party library.
- **Do not use refs to "escape" the dependency rules** of effects as a habit. For effects that need the latest value without re-running, `useEffectEvent` is the dedicated tool.

```jsx
function Bad() {
  const renders = useRef(0);
  renders.current++;                 // mutation during render: avoid
  return <p>{renders.current}</p>;   // reading during render: avoid
}

function LazyInit() {
  const playerRef = useRef(null);
  if (playerRef.current === null) {
    playerRef.current = new VideoPlayerEngine(); // allowed: one-time lazy initialization
  }
  // ...
}
```

</details>

---

[&larr; Previous: Memoization: useMemo, useCallback and memo](05-memoization.md) | [Next: Context and Performance &rarr;](07-context.md)
