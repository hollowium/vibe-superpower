# Standards

## Code
- Clear names over comments. No unexplained abbreviations or magic numbers.
- One function, one job. Split it when you cannot name it simply.
- One file, one purpose. Past about 500 lines, put new code in a new module.
- Avoid unclear arguments such as `save(true, false)`; use named options or enums.
- No stubs, placeholders or fake data presented as finished work.
- Handle errors and edge cases first; keep nesting shallow.
- No abstraction, option or layer until something actually needs it.
- Remove dead and commented-out code that your change leaves behind.
- Comments explain why, not what. Document public functions and types.

## Errors and logging
- Never swallow an error. Handle it, or pass it up with context.
- Error messages say what failed, with which input, and what to do if known.
- Use the logging library, not print, for diagnostics. CLI output may use stdout.
- Levels: error (failed), warn (odd but continuing), info (key events), debug (detail).
- Never log passwords, tokens or personal data.

## Performance
- Write the simple version first. Optimise only a measured problem.
- Add benchmarks only for speed-critical code; report before and after numbers.
  Never change a benchmark to make the result look better.

## Docs
- `README.md`: what it is, requirements, setup, usage, how to test.
- Update docs in the same change that alters behaviour.
- Record each major design choice and its reason in `docs/decisions.md`.
- Keep `CHANGELOG.md` (Keep a Changelog format) for anything released to users.

## Git
- Work on a branch, not `main`. Make small commits, one logical change each.
- Use Conventional Commits: `feat:`, `fix:`, `docs:`, `refactor:`, `test:`, `chore:`.
- Never commit build output, secrets or debug prints. Never push unless asked.
