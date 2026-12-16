# 8. Forms: Controlled and Uncontrolled

Controlled vs uncontrolled inputs, the "changing an uncontrolled input to be controlled" warning, React 19 form Actions, `useFormStatus`, validation, and file inputs.

[Back to contents](../README.md#contents)

---

### 1. What is the difference between controlled and uncontrolled inputs? `Junior`

<details>
<summary>Show answer</summary>

- A **controlled** input gets its value from React state (`value` plus `onChange`). React is the single source of truth, so you can validate, format or disable things on every keystroke.
- An **uncontrolled** input keeps its own value in the DOM. You set an initial value with `defaultValue` (or `defaultChecked`) and read the current value when you need it: from `FormData` on submit, or through a ref.

```jsx
// Controlled: state drives the input
function Search() {
  const [query, setQuery] = useState('');
  return (
    <>
      <input value={query} onChange={(e) => setQuery(e.target.value)} />
      <p>{query.length} characters</p>
    </>
  );
}

// Uncontrolled: the DOM holds the value, read on submit
function Newsletter() {
  function subscribe(formData) {
    console.log(formData.get('email'));
  }
  return (
    <form action={subscribe}>
      <input name="email" type="email" defaultValue="" required />
      <button>Subscribe</button>
    </form>
  );
}
```

Choose **controlled** when the UI must react to each change (live validation, character counters, dependent fields, input masks). Choose **uncontrolled** for simple forms you only read on submit; it means less code and fewer re-renders, and it works naturally with React 19 form Actions and progressive enhancement.

</details>

### 2. Why does React warn that an input is changing from uncontrolled to controlled? `Junior`

<details>
<summary>Show answer</summary>

React decides whether an input is controlled by whether `value` is **defined**. If the first render passes `value={undefined}` (or `null`) and a later render passes a string, the input switches modes, which React warns about because the behaviour becomes ambiguous.

```jsx
// user is undefined until data loads, so value starts as undefined
<input value={user?.name} onChange={handleChange} />

// Fix: always pass a defined value
<input value={user?.name ?? ''} onChange={handleChange} />
```

The related warning, "You provided a `value` prop to a form field without an `onChange` handler", means you made a read-only controlled input. Add `onChange`, use `defaultValue` if you meant an uncontrolled input, or add `readOnly` if it really is read-only.

</details>

### 3. How do forms work with Actions in React 19? `Mid`

<details>
<summary>Show answer</summary>

In React 19 you can pass a **function** to a `<form>`'s `action` prop (or to a button's `formAction`). When the form is submitted, React calls the function with the form's **`FormData`**, so you do not need `preventDefault` or controlled inputs. The function can be `async`, and it runs inside a **transition**, so you can track its pending state.

After the action **completes successfully**, React automatically **resets uncontrolled fields** in the form. To reset manually, use `requestFormReset(formElement)` from `react-dom`.

```jsx
function AddComment({ postId }) {
  async function addComment(formData) {
    await saveComment(postId, formData.get('text'));
  }

  return (
    <form action={addComment}>
      <textarea name="text" required />
      <button>Post comment</button>
    </form>
  );
}
```

Form Actions combine well with `useActionState` (to get a result or error back from the action) and `useOptimistic` (to show the result immediately). With Server Functions in a framework that supports them, the form can even work **before JavaScript has loaded**. See [Actions and the New Hooks](09-actions-and-new-hooks.md).

</details>

### 4. What does `useFormStatus` do? `Mid`

<details>
<summary>Show answer</summary>

`useFormStatus()` (imported from **`react-dom`**) returns the status of the **parent `<form>`**'s last submission: `{ pending, data, method, action }`. It lets a design-system component, such as a submit button, show a pending state without the form passing props to it.

```jsx
import { useFormStatus } from 'react-dom';

function SubmitButton({ children }) {
  const { pending } = useFormStatus();
  return (
    <button type="submit" disabled={pending} aria-disabled={pending}>
      {pending ? 'Saving...' : children}
    </button>
  );
}

function ProfileForm() {
  return (
    <form action={updateProfile}>
      <input name="displayName" />
      <SubmitButton>Save</SubmitButton>
    </form>
  );
}
```

The important gotcha: it must be called from a component **rendered inside** the `<form>`. Calling it in the same component that renders the form does not work, because there is no parent form for that component.

</details>

### 5. How should you validate forms in React? `Mid`

<details>
<summary>Show answer</summary>

Layer the validation:

1. **Native HTML constraints** first: `required`, `type="email"`, `min`, `max`, `minLength`, `pattern`. They are free, accessible and work without JavaScript.
2. **Client-side validation** for better feedback: validate on blur or submit (validating on every keystroke from the first character is usually annoying). Schema libraries such as Zod or Valibot let you share the rules with the server.
3. **Server-side validation, always.** Client validation is a convenience; anyone can bypass it. Return field errors from the server and display them.

Display errors accessibly: associate the message with the field via `aria-describedby`, set `aria-invalid`, and move focus to the first invalid field on submit.

```jsx
function EmailField({ error }) {
  const id = useId();
  return (
    <div>
      <label htmlFor={id}>Email</label>
      <input
        id={id}
        name="email"
        type="email"
        required
        aria-invalid={error ? true : undefined}
        aria-describedby={error ? `${id}-error` : undefined}
      />
      {error && <p id={`${id}-error`} role="alert">{error}</p>}
    </div>
  );
}
```

For large forms, libraries like React Hook Form use uncontrolled inputs and refs to avoid re-rendering the whole form on each keystroke.

</details>

### 6. How do you handle file inputs in React? `Junior`

<details>
<summary>Show answer</summary>

`<input type="file">` is **always uncontrolled**: its value can only be set by the user, for security reasons. Read the selected files from the change event, from a ref, or from `FormData` on submit.

```jsx
function AvatarUpload() {
  const [preview, setPreview] = useState(null);

  useEffect(() => {
    // Revoke the object URL when it changes or the component unmounts, to free memory
    return () => {
      if (preview) URL.revokeObjectURL(preview);
    };
  }, [preview]);

  function handleChange(event) {
    const file = event.target.files[0];
    if (!file) return;
    if (!file.type.startsWith('image/')) return alert('Please choose an image');
    setPreview(URL.createObjectURL(file));
  }

  async function upload(formData) {
    await fetch('/api/avatar', { method: 'POST', body: formData }); // the browser sets the multipart boundary
  }

  return (
    <form action={upload}>
      <input type="file" name="avatar" accept="image/*" onChange={handleChange} />
      {preview && <img src={preview} alt="Avatar preview" width={96} />}
      <button>Upload</button>
    </form>
  );
}
```

Do not set the `Content-Type` header yourself when sending `FormData`; the browser must add the multipart boundary. And always validate type and size on the server too.

</details>

---

[&larr; Previous: Context and Performance](07-context.md) | [Next: Actions and the New Hooks &rarr;](09-actions-and-new-hooks.md)
