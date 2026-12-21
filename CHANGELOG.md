# Changelog

All notable changes to this project are documented in this file. The format follows [Keep a Changelog](https://keepachangelog.com/en/1.1.0/) and the project uses [Semantic Versioning](https://semver.org/).

## [1.1.0] - 2026-12-21

### Added

- `npm test` now checks the README: the chapter table must list every chapter with its real number of questions, and the "N questions" and "N chapters" totals must match the chapters. The contributing guide asked contributors to update these counts by hand, with nothing to catch a missed one.
- Chapter 10: "What causes a hydration mismatch, and how do you fix it?", a common interview question the guide only mentioned in passing: typical causes, what React does with differing text and attributes, `useSyncExternalStore` with a server snapshot, and the limits of `suppressHydrationWarning`.
- Chapter 11: "What does `<Activity>` do, and how is it different from conditional rendering?", covering React 19.2's component for hiding UI while keeping its state: what happens to effects and the DOM, and how it compares with conditional rendering and `display: none`.

## [1.0.0] - 2026-12-16

### Added

- 15 chapters with 92 questions and answers for React 19, from junior to senior level: rendering and reconciliation, state and props, rules of hooks, `useEffect`, memoization and the React Compiler, refs, context, forms, Actions and the new hooks, Server Components, Suspense and error boundaries, performance and profiling, testing with Testing Library, accessibility, and state management trade-offs.
- Answers in collapsible `<details>` blocks for self-testing.
- Plain JavaScript examples marked `js run`, whose output is verified against Node.js 22.
- `scripts/check.mjs` (`npm test`): validates relative links and heading anchors, `<details>` balance, question numbering and unique titles, and runs every `js run` example to compare its real output with the documented output.
- Text licensed under CC BY 4.0; code examples and scripts under MIT.
