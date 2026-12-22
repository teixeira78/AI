---
name: frontend-standards
description: "Apply frontend engineering standards when building, changing, reviewing, or testing a web frontend. Defer to repository-specific conventions where they differ."
---

# Frontend Standards

Use this skill for frontend work. First read the repository's `README.md`, `package.json`, configuration files, and nearby implementation. Repository-specific conventions take precedence; do not make unrelated migrations to the stack, routing, state-management, or styling approach.

## Required frontend architecture conformance

When the repository explicitly requires the shared frontend architecture, load `$frontend-architecture` before changing code. It is the source of truth for the required feature-folder layout, per-component files, JSON locales and message descriptors, shared UI-package composition, Radix composition, arrow-function React components, and Vitest coverage. Do not infer this requirement for unrelated projects.

## Architecture and dependencies

- Frontends commonly use React and TypeScript. Keep compiler strictness aligned with the repository, and type route parameters, loaders, search parameters, and route-level data where practical.
- Use the repository's package manager. `pnpm` is preferred for new or migrated projects; some existing projects use `npm`. Use the Node version specified by the repository; Node.js 24 LTS is the onboarding baseline when none is documented.
- Retain the project's established routing approach. When TanStack Router is used, preserve its existing file- or code-based pattern.
- Keep API and service functions separate from UI components where the project structure supports it. With TanStack Query, centralise query keys and follow the established cache and invalidation conventions.
- Use React Hook Form and Zod for forms and schema validation when they are already part of the project. Validate at the frontend boundary, while treating backend validation as authoritative.
- Prefer local component state or server-state tools unless state must be shared across unrelated areas. Follow the repository's existing Redux or other state-management pattern.
- Reuse existing project dependencies, design-system components, and shared packages before adding a library. Read a shared package's README before adding or configuring it.

## Code structure and UI

- Give each component a focused purpose. Extract business logic into hooks or services, and split complex UI into smaller components.
- Do not use `useEffect` to derive values that can be calculated during rendering; reserve it for synchronising with external systems.
- Move reusable literals, URLs, keys, and domain values into clearly named constants. Never hardcode secrets.
- Prefer clear immutable code. Use `const` and functional collection methods where they improve clarity.
- Use PascalCase for components and component files, `useSomething` for hooks, camelCase for functions and variables, SCREAMING_SNAKE_CASE for constants, and kebab-case for other files.
- Use SCSS Modules for new styling unless an approved repository convention differs. Do not introduce Tailwind CSS as the default.
- In projects with localisation, follow the existing `react-intl` translation structure for user-facing text. Do not hardcode translated UI text.

- Keep stylesheet imports (`*.module.scss`) as the final import in each component or route file.

## Validation

- Use the repository's scripts for linting, formatting, type checking, building, and testing.
- Add or update tests for user-visible behaviour and outcomes, not internal implementation details.
- Use Jest and React Testing Library where configured. Prefer accessible queries such as roles and labels, and cover loading, success, validation, and error states.
- Use Playwright only where the repository already has an end-to-end setup, keeping coverage focused on important user journeys.
- Before opening a pull request, run the relevant test scripts and any available type-checking, linting, and formatting scripts. Do not commit `.env` files, credentials, or other local configuration.

## Git and pull requests

When creating branches, commits, or pull requests:

- Never develop or commit directly on `main`; when `develop` is the integration branch, treat it the same way.
- Start from the current integration branch—usually `develop`, or `main` in repositories that use it—and create a feature branch using the repository convention, such as `feature/FE-123`.
- Write short, clear English commit messages in imperative form.
- Target the integration branch, include the Jira ID in the pull-request title, describe the change and testing performed, resolve review feedback, and merge only after required approval and checks pass.
