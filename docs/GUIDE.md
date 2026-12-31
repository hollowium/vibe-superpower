# User guide

How to use these rules with a coding agent. This guide is for you, not the agent.

## Install

Run this in the root folder of your project:

    unzip -n /path/to/agent-dropin.zip

Existing files are not overwritten. If you already have any of these, merge
them by hand:

- `AGENTS.md`: add the rules you want to your file.
- `CLAUDE.md`: add the line `@AGENTS.md`.
- `.editorconfig`: add the missing sections.

## Start

Open your agent in the project folder and send one of these.

For a new project:

    Read AGENTS.md. I want to build: (your idea). Start with the project questions.

For an existing project:

    Read AGENTS.md. Study this project, fill in the Project section and run the
    checks. Do not change any code. Tell me what fails.

For a new project or a large change, the agent should show a plan first. Read
it, ask about anything unclear, then approve it.

## Give a task

Use a new session for each task.

    Task: (what you want)
    Done when: (what you should see)

For a bug:

    What I did:
    What happened:
    What should happen:
    Error message:

## Check the result

1. Ask the agent what it checked and what it did not.
2. Run the program and try the change yourself.
3. Review the changes with `git status` and `git diff`.
4. Commit only when you understand them.

## Set up automatic checks

Do this once per project:

    Create one command that runs formatting, linting and tests. Run it in CI on
    every push. Show me that it fails when a test is broken, then restore the test.

Written rules can be ignored. Automatic checks catch more.

## When the agent makes a mistake

- If it may happen again, ask for a test or lint rule. If neither fits, add one
  line to `AGENTS.md`.
- If it is stuck, ask for a summary and start a new session with it.

## Keep costs low

- Name the file and paste the error message.
- Use a cheaper model for simple edits.
- Turn off tools you are not using.

## What is included

| File | Purpose |
| --- | --- |
| `AGENTS.md` | Main rules |
| `docs/agents/` | Planning, standards and language rules |
| `CLAUDE.md` | Points Claude Code to `AGENTS.md` |
| `.editorconfig` | Editor settings |

These rules have not yet been tested on a real project. Try them on a small one
first and remove any rule that does not help.
