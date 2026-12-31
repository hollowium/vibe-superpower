# Web

Defaults for new projects: TypeScript in strict mode, `pnpm`, committed lock file.
Use plain HTML and CSS for simple sites; add a framework only when needed.

- Format and lint: Biome (`pnpm biome check .`). Types: `pnpm tsc --noEmit`.
- Tests: Vitest for units, Playwright for key user flows.
- No `any` or `@ts-ignore` without a comment explaining why.
- Await or handle every promise.
- Validate data from outside at runtime.
- Small components, one job each. Keep logic out of markup.
- HTML: semantic elements, labelled inputs, `alt` text, keyboard access.
- CSS: mobile first, shared variables for colour and spacing.
- Handle loading, empty and error states.
- Never put user data into `innerHTML`. Keep secrets on the server.
- Check authorisation on the server, not only in the UI.
