# 13. Testing with Testing Library

The philosophy of React Testing Library, choosing queries, simulating user interaction, testing asynchronous UI and data fetching, custom hooks, and what `act` does. Examples use Vitest syntax; Jest is nearly identical.

[Back to contents](../README.md#contents)

---

### 1. What is the philosophy of React Testing Library? `Junior`

<details>
<summary>Show answer</summary>

"The more your tests resemble the way your software is used, the more confidence they can give you." React Testing Library (RTL) renders components into a real DOM (usually jsdom or happy-dom in Node) and encourages you to interact with them **the way a user does**: find elements by their role, label or text, type and click, and assert on what appears on the screen.

It deliberately avoids testing **implementation details**: component state, internal methods, the number of renders or the component tree structure. Tests written that way survive refactoring (switching from `useState` to `useReducer`, splitting components) and fail only when behaviour actually breaks.

```jsx
import { render, screen } from '@testing-library/react';
import userEvent from '@testing-library/user-event';
import { expect, test } from 'vitest';
import Counter from './Counter';

test('increments the count when the button is clicked', async () => {
  const user = userEvent.setup();
  render(<Counter />);

  await user.click(screen.getByRole('button', { name: /increment/i }));

  expect(screen.getByText('Count: 1')).toBeInTheDocument(); // matcher from @testing-library/jest-dom
});
```

A side benefit: queries based on roles and labels push you towards accessible markup.

</details>

### 2. Which Testing Library queries should you prefer? `Junior`

<details>
<summary>Show answer</summary>

Prefer queries that reflect how users (including screen reader users) find elements, in roughly this order:

1. **`getByRole`** with a `name` option: `getByRole('button', { name: 'Save' })`, `getByRole('heading', { level: 2 })`, `getByRole('textbox', { name: 'Email' })`.
2. **`getByLabelText`** for form fields.
3. **`getByPlaceholderText`** (a placeholder is not a label substitute), **`getByText`** for non-interactive content, **`getByDisplayValue`** for filled-in inputs.
4. **`getByAltText`** and **`getByTitle`**.
5. **`getByTestId`** as a last resort, when there is no accessible way to find the element.

Each query comes in three variants:

| Variant | No match | Use for |
| --- | --- | --- |
| `getBy...` | Throws | Elements that should be there now |
| `queryBy...` | Returns `null` | Asserting that something is **not** there |
| `findBy...` | Rejects after a timeout | Elements that appear **asynchronously** (returns a promise) |

Plus `getAllBy`, `queryAllBy` and `findAllBy` for multiple matches.

```jsx
expect(screen.queryByRole('alert')).not.toBeInTheDocument();
expect(await screen.findByText('Saved!')).toBeInTheDocument();
```

Use `screen` rather than destructuring queries from `render`, and use the Testing Playground or `screen.logTestingPlaygroundURL()` to find the best query.

</details>

### 3. How do you simulate user interactions in tests? `Mid`

<details>
<summary>Show answer</summary>

Use **`@testing-library/user-event`**. Create an instance with `userEvent.setup()` and **await** each interaction. It simulates full interactions as a browser would: `user.type` focuses the element and fires keydown, keypress, input and keyup for each character; `user.click` fires pointer, mouse and focus events in the right order and respects `disabled` elements and `pointer-events: none`.

```jsx
test('submits the login form', async () => {
  const user = userEvent.setup();
  const onSubmit = vi.fn();
  render(<LoginForm onSubmit={onSubmit} />);

  await user.type(screen.getByLabelText('Email'), 'asim@example.com');
  await user.type(screen.getByLabelText('Password'), 'correct horse');
  await user.click(screen.getByRole('button', { name: 'Sign in' }));

  expect(onSubmit).toHaveBeenCalledWith({ email: 'asim@example.com', password: 'correct horse' });
});

test('can be used with the keyboard', async () => {
  const user = userEvent.setup();
  render(<Menu />);
  await user.tab();                // focus moves like a real Tab press
  await user.keyboard('{Enter}');  // open the menu
  expect(screen.getByRole('menu')).toBeVisible();
});
```

`fireEvent` dispatches a single DOM event. It is still useful for events user-event does not cover, but for clicks and typing it misses events a real user would trigger, so tests can pass while the real interaction is broken.

</details>

### 4. How do you test asynchronous UI? `Mid`

<details>
<summary>Show answer</summary>

Wait for the **result the user sees**, not for internal promises:

- **`findBy...`** queries retry until the element appears (default timeout 1000 ms), which covers most cases.
- **`waitFor(callback)`** retries an assertion until it passes; use it for things that are not "an element appears", such as a mock being called.
- **`waitForElementToBeRemoved`** for loading indicators that disappear.

```jsx
test('shows search results', async () => {
  const user = userEvent.setup();
  render(<Search />);

  await user.type(screen.getByRole('searchbox'), 'react');

  expect(await screen.findByRole('list', { name: 'Results' })).toBeInTheDocument();
  expect(screen.getAllByRole('listitem')).toHaveLength(3);
});

test('reports the search to analytics', async () => {
  // ...
  await waitFor(() => expect(trackSearch).toHaveBeenCalledWith('react'));
});
```

Common mistakes: putting side effects (clicks, typing) inside `waitFor` (the callback may run many times), using `waitFor` plus `getBy` when `findBy` is simpler, adding arbitrary `sleep` calls, and asserting on loading states without awaiting the final state (which causes "not wrapped in act" warnings).

</details>

### 5. How do you test components that fetch data? `Mid`

<details>
<summary>Show answer</summary>

Mock at the **network level** rather than mocking `fetch` calls or your data hooks. **Mock Service Worker (MSW)** intercepts requests in Node (and in the browser), so components use their real data-fetching code, and tests exercise the same paths as production.

```jsx
import { http, HttpResponse } from 'msw';
import { setupServer } from 'msw/node';

const server = setupServer(
  http.get('/api/users/:id', ({ params }) => HttpResponse.json({ id: params.id, name: 'Ayesha' })),
);

beforeAll(() => server.listen({ onUnhandledRequest: 'error' }));
afterEach(() => server.resetHandlers());
afterAll(() => server.close());

test('shows the user name', async () => {
  render(<UserProfile id="42" />);
  expect(await screen.findByRole('heading', { name: 'Ayesha' })).toBeInTheDocument();
});

test('shows an error message when the request fails', async () => {
  server.use(http.get('/api/users/:id', () => new HttpResponse(null, { status: 500 })));
  render(<UserProfile id="42" />);
  expect(await screen.findByRole('alert')).toHaveTextContent(/could not load/i);
});
```

If the component uses a data library with a cache (TanStack Query, SWR), create a **fresh client per test** (with retries disabled) so tests do not share cached data. Test the loading, success, empty and error states.

</details>

### 6. How do you test a custom hook? `Mid`

<details>
<summary>Show answer</summary>

Prefer testing a hook **through a component that uses it**, as users would. When a hook is a reusable unit with its own API (a library hook, a complex state machine), test it directly with **`renderHook`** from `@testing-library/react`.

```jsx
import { act, renderHook } from '@testing-library/react';

function useCounter(initial = 0) {
  const [count, setCount] = useState(initial);
  const increment = useCallback(() => setCount((c) => c + 1), []);
  return { count, increment };
}

test('increments the counter', () => {
  const { result } = renderHook(() => useCounter(5));

  act(() => result.current.increment());

  expect(result.current.count).toBe(6);
});

test('reacts to new props', () => {
  const { result, rerender } = renderHook(({ initial }) => useCounter(initial), {
    initialProps: { initial: 1 },
  });
  rerender({ initial: 10 }); // useState ignores a new initial value: count stays 1
  expect(result.current.count).toBe(1);
});
```

Always read `result.current` after the update: it is replaced on every render, so a value destructured earlier is stale. If the hook needs context, pass a `wrapper` component that renders the providers.

</details>

### 7. What does `act` do, and when do you need it? `Senior`

<details>
<summary>Show answer</summary>

`act(callback)` makes sure that all updates caused by the callback, and the resulting renders and effects, are **processed before your assertions run**, mimicking how React behaves in the browser. In React 19, import it from **`react`** (the old `react-dom/test-utils` export is deprecated).

You rarely call it directly when using Testing Library: `render`, `fireEvent`, user-event interactions, `findBy` and `waitFor` already wrap their work in `act`.

You do need it when **you** trigger updates outside those helpers, for example when calling a hook's function from `renderHook`, advancing fake timers, or pushing a value into a mocked subscription:

```jsx
import { act } from 'react';

test('closes the toast after 3 seconds', async () => {
  vi.useFakeTimers();
  render(<Toast message="Saved" />);

  await act(async () => {
    vi.advanceTimersByTime(3000);
  });

  expect(screen.queryByText('Saved')).not.toBeInTheDocument();
  vi.useRealTimers();
});
```

The warning "An update to X inside a test was not wrapped in act(...)" usually means an asynchronous update happened after the test stopped waiting. The fix is typically to **await the final UI state** (`await screen.findBy...`), not to sprinkle `act` around.

</details>

---

[&larr; Previous: Performance and Profiling](12-performance-and-profiling.md) | [Next: Accessibility &rarr;](14-accessibility.md)
