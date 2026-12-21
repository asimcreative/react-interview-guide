# React Interview Guide: 94 React 19 interview questions with answers

React Interview Guide is a free, open-source set of 94 React interview questions for front-end developers preparing for interviews and for interviewers, with clear, accurate answers for React 19 from junior to senior level. It is written by [Muhammad Asim Saleem](https://www.asimsaleem.dev).

**Start reading: [Rendering, Reconciliation and Keys](chapters/01-rendering-and-reconciliation.md)** · Get a local copy: `git clone https://github.com/asimcreative/react-interview-guide.git`

[![CI](https://github.com/asimcreative/react-interview-guide/actions/workflows/ci.yml/badge.svg)](https://github.com/asimcreative/react-interview-guide/actions/workflows/ci.yml)

Every answer is hidden in a collapsible block so you can test yourself first. Answers explain the *why*, show idiomatic code, and point out the pitfalls interviewers like to probe.

Answers target **React 19** (including features up to React 19.2 where noted): Actions, `useActionState`, `useOptimistic`, `use`, `ref` as a prop, ref cleanup functions, `<Context>` as a provider, Server Components and the React Compiler, as well as the fundamentals that have not changed.

## Features

- **94 questions in 15 chapters:** rendering and keys, state, hooks, `useEffect`, memoization, refs, context, forms, Actions, Server Components, Suspense, performance, testing, accessibility and state management.
- **Tagged by level:** every question is marked `Junior`, `Mid` or `Senior`.
- **Self-test format:** answers are hidden in collapsible blocks.
- **Runnable examples:** plain JavaScript examples marked `js run` are executed by `npm test`, which checks their output against the comments.
- **Checked in CI:** links, anchors, answer blocks, numbering and unique question titles are verified on every push.

## Contents

| # | Chapter | Questions | Covers |
| --- | --- | --- | --- |
| 1 | [Rendering, Reconciliation and Keys](chapters/01-rendering-and-reconciliation.md) | 8 | Render and commit, what triggers re-renders, reconciliation, the virtual DOM, keys, index keys, resetting state with `key`, Strict Mode |
| 2 | [State and Props](chapters/02-state-and-props.md) | 7 | State vs props, state as a snapshot, batching and updater functions, immutable updates, derived state, lifting state up, `useReducer` |
| 3 | [Rules of Hooks](chapters/03-rules-of-hooks.md) | 5 | The rules, why call order matters, custom hooks, how `use` differs, linting |
| 4 | [useEffect: Pitfalls and Cleanup](chapters/04-use-effect.md) | 7 | When you do not need an effect, dependencies, cleanup, fetch race conditions, double runs in development, loops and stale values, `useEffectEvent`, `useLayoutEffect` |
| 5 | [Memoization: useMemo, useCallback and memo](chapters/05-memoization.md) | 6 | What they do, when not to use them, why `memo` fails, how React compares values, the React Compiler, structural alternatives |
| 6 | [Refs](chapters/06-refs.md) | 6 | `useRef` vs state, DOM refs, `ref` as a prop in React 19, ref callbacks with cleanup, `useImperativeHandle`, when to avoid refs |
| 7 | [Context and Performance](chapters/07-context.md) | 5 | Prop drilling, `<Context value>`, re-render behaviour and splitting contexts, context vs state management, `use(Context)`, common mistakes |
| 8 | [Forms: Controlled and Uncontrolled](chapters/08-forms.md) | 6 | Controlled vs uncontrolled inputs, the mode-switch warning, form Actions, `useFormStatus`, validation, file inputs |
| 9 | [Actions and the New Hooks](chapters/09-actions-and-new-hooks.md) | 7 | Actions, async transitions, `useActionState`, `useOptimistic`, `use` with promises, `useDeferredValue`, errors in Actions |
| 10 | [Server Components](chapters/10-server-components.md) | 7 | What they are, Server Components vs SSR, `'use client'` and `'use server'`, serializable props, Server Functions and security, choosing client components, hydration mismatches |
| 11 | [Suspense and Error Boundaries](chapters/11-suspense-and-error-boundaries.md) | 7 | Suspense, what can suspend, `lazy`, transitions and Suspense, error boundaries and their limits, root error callbacks, `<Activity>` |
| 12 | [Performance and Profiling](chapters/12-performance-and-profiling.md) | 5 | Finding bottlenecks, the `<Profiler>` component, long lists and virtualization, transitions, bundle size |
| 13 | [Testing with Testing Library](chapters/13-testing.md) | 7 | Testing philosophy, query priority, user-event, async UI, MSW for data fetching, `renderHook`, `act` |
| 14 | [Accessibility](chapters/14-accessibility.md) | 5 | Semantic HTML and labels, buttons vs divs, focus management and dialogs, `useId`, live regions and accessibility testing |
| 15 | [State Management Trade-offs](chapters/15-state-management.md) | 6 | Kinds of state, when built-in state is enough, server state, Context vs Redux Toolkit vs Zustand vs Jotai, URL state, `useSyncExternalStore` |

Each question is tagged with a level: `Junior`, `Mid` or `Senior`.

## How to use this guide

- **Preparing for an interview:** read the question, answer out loud, then open the answer. Senior interviews often ask you to explain trade-offs ("when would you *not* use this?"), so pay attention to those parts.
- **Interviewing candidates:** pick a few questions per level and use the answers as a reference. Ask candidates to sketch code for the `useEffect`, forms and Actions questions.
- **Upgrading to React 19:** chapters 6 to 11 cover what changed: refs, context providers, form Actions, the new hooks, Server Components and error handling.

The answers are deliberately concise. The [official React documentation](https://react.dev) is the source of truth, and the [Testing Library docs](https://testing-library.com/docs/react-testing-library/intro/) cover testing in depth.

## FAQ

### Is the React Interview Guide free?

Yes. The text is licensed under CC BY 4.0 and the code examples under MIT, so you can read, share and adapt it, including commercially, with credit.

### Which React version do the answers cover?

React 19, including features up to React 19.2 where noted. Experimental or canary-only APIs are left out or clearly labelled.

### Does it cover the new React 19 features?

Yes. Chapters 6 to 11 cover what changed in React 19: `ref` as a prop and ref cleanup, `<Context>` as a provider, form Actions, `useActionState`, `useOptimistic`, `use`, Server Components and error handling.

### Is it for junior or senior developers?

Both. Each question is tagged `Junior`, `Mid` or `Senior`, and senior answers focus on trade-offs such as when *not* to use a feature.

### How do I report a wrong or outdated answer?

Open an issue or a pull request with a link to the relevant page on react.dev or another reliable source, and mention the React version the behaviour applies to.

## Code examples and checks

JSX examples are written as `jsx` code blocks for reading; they are not executed because they need a React environment. Examples that illustrate a concept in plain JavaScript (how React processes a state queue, why hooks depend on call order, shallow comparison, race conditions in effects, an external store) are marked `js run` and **executed by the test suite**, which checks that their output matches the comments.

```bash
npm test
```

`scripts/check.mjs` (Node 22+, no dependencies):

1. Verifies that every relative Markdown link resolves, including `#anchors` to headings.
2. Verifies that every `<details>` has a matching `</details>` and a `<summary>`, and that each question has exactly one answer.
3. Verifies that question numbering has no gaps and that no question title appears twice.
4. Runs every `js run` code block with Node and compares the real output with the expected output written in comments (`// → value`, or an `// Output:` block).
5. Verifies that the chapter table in this README lists every chapter with its real number of questions, and that the total question and chapter counts stated in the README match.

## Contributing

Corrections and new questions are welcome.

- **Found a mistake or an outdated answer?** Open an issue or a pull request with a link to the relevant page on react.dev or another reliable source. React evolves quickly, so mention the version a behaviour applies to.
- **Adding a question:** add it to the right chapter, continue the numbering, tag the level, and follow the existing format:

  ````markdown
  ### 8. Your question here? `Mid`

  <details>
  <summary>Show answer</summary>

  A concise answer, then a short example if it helps.

  ```jsx
  function Example() {
    return <p>Hello</p>;
  }
  ```

  </details>
  ````

- Only document APIs that are stable in a released React version. If something is experimental or canary-only, leave it out or label it clearly.
- If a concept can be shown in plain JavaScript, make it a `js run` block with its expected output in comments.
- Update the question count in the table above and run `npm test` before opening a pull request; it fails if a count is out of date.

## License

The guide's text is licensed under [Creative Commons Attribution 4.0 International (CC BY 4.0)](LICENSE): you may share and adapt it, including commercially, as long as you give appropriate credit. The code examples and the scripts in this repository are licensed under the [MIT License](LICENSE-CODE), so you can use the snippets freely in your own projects.

Copyright © 2026 Muhammad Asim Saleem.

Written by [Muhammad Asim Saleem](https://www.asimsaleem.dev), a senior full-stack developer. More open-source work on [GitHub](https://github.com/asimcreative).
