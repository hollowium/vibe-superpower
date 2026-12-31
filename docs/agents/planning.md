# Planning

## New projects
Before planning or writing code, ask me the questions below in one message. Skip
what I already told you, and suggest an answer for each so I can just agree.
1. What problem does it solve, and who uses it?
2. What must the first version do, and what is out of scope?
3. Where does it run (web, desktop, command line, library)?
4. Any language, tool or hosting preference?
5. What data does it store? Are there accounts, secrets or personal data?
6. Any limits: deadline, budget, offline use, contest or platform rules on AI?
7. How will we know it works?

Write the agreed answers in `docs/brief.md`, then plan.

## Planning
- Plan first for a new project, or a change that touches more than 3 files,
  adds a dependency or changes the architecture. Otherwise just do it.
- Before planning, read the related code. Ask your questions all at once.
- A plan says: the goal, what is out of scope, the structure, tools and files,
  small steps with a check for each, and any risks.
- Wait for approval. Then do one step at a time and run its check.
- For work that may outlast one session, save the plan in `docs/plans/`
  and tick off steps as they pass.
- If the plan turns out to be wrong, stop and say so before changing course.

## Repository layout
- Follow the language or framework convention first.
- Otherwise: source in `src/`, tests in `tests/`, extra docs in `docs/`.
- Every project has a `README.md` and a `.gitignore` suited to its tools.
- Ask which license to use before adding `LICENSE`.
- No empty folders, unused templates or files named `utils2` or `final_new`.
