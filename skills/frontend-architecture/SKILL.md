---
name: frontend-architecture
description: Apply the required frontend architecture, shared UI, localisation, Radix composition, component, and Vitest conventions to explicitly conforming frontends.
---

# Frontend Architecture Standards

Use this skill when a repository explicitly requires this frontend architecture. It supplements the repository's own stack and conventions rather than replacing them.

## Establish the reference first

- Read any architecture documentation supplied for the project before deciding structure.
- Inspect an equivalent mature feature and the relevant shared UI primitive when the repository points to an internal reference implementation.
- Follow the target repository's configured stack and routing. Do not port dependencies or implementation details solely because they exist in another project.

## Feature and component structure

- Keep route entries thin: compose the feature page and route concerns only.
- Co-locate a feature in its route folder. Use private `-components`, `-hooks`, `-models`, `-queries`, `-services`, and `-schema` folders only when each responsibility is genuinely needed.
- Give every visual component its own PascalCase `.tsx` file and, when it owns styles, its own `.module.scss` file. Keep each component focused.
- Export React components as arrow functions. This includes route and page components.
- Put reusable UI primitives in `packages/ui` first, then compose feature pages from those exports. Tables, drawers, modals, buttons, inputs, avatars, navigation primitives, and other cross-feature controls belong there rather than in a route.
- Structure each shared component as a focused component folder with its implementation, module stylesheet, colocated Vitest spec, story where Storybook is used, and a deliberate public export. Keep feature-specific layout and business content in the route.
- Start a shared component with the installed Radix UI primitive when Radix provides one. Wrap and style primitives such as `Dialog`, `Avatar`, `Tabs`, `Select`, and `Switch`; do not recreate their keyboard, focus, overlay, or ARIA behaviour manually.
- Build package components directly only when Radix has no equivalent, such as application-specific data tables.
- When `@radix-ui/themes` is installed, make its app-level `Theme` provider the authority for light/dark appearance and semantic colour tokens. Put provider and theme state in `packages/ui`, compose themed components before adding custom styles, and avoid a parallel hand-authored dark palette.

- Keep stylesheet imports (`*.module.scss`) as the final import in each component or route file.

## Functional code and utilities

- Use `const`; do not use `let`. Prefer immutable collection operations, pure calculations, and functional state setters whenever the next state depends on the current state.
- Extract utility logic from components even before it has a second caller. Keep module-specific helpers in that module's private `-utils` folder.
- When a utility may be reused across modules or applications, put it in `packages/utils` rather than a feature folder. Give shared utilities deliberate exports and focused tests.

## Localisation

- Do not leave user-facing literals in route or UI components.
- Define feature message descriptors using stable message IDs.
- Keep matching translations in `src/i18n/locales/en.json`, `pt.json`, and `french.json`. Every descriptor must have a translation in all three files.
- Domain fixture values may remain data, but controls, headings, helper text, statuses, empty states, validation text, and accessible labels must be localised.

## Tests and validation

- Add colocated Vitest and React Testing Library tests for user-visible feature behaviour. Test outcomes and accessible interaction rather than implementation details.
- Add focused tests for feature hooks, data transforms, or shared UI primitives when they contain behaviour.
- Run the feature tests, typecheck, lint, formatting check, and build commands provided by the repository.

## Completion evidence

Report the internal reference inspected, the feature and locale files changed, the component specs changed, and the validation commands actually run.
