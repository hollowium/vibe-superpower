# Python

Defaults for new projects: `uv`, `pyproject.toml`, `src/` layout, committed `uv.lock`.

- Format and lint: `uv run ruff format .` and `uv run ruff check .`
- Types: `uv run ty check`. Type hints on all function signatures.
- Tests: `uv run pytest`. Benchmarks: `pytest-benchmark`.
- No `Any` or `# type: ignore` without a comment saying why.
- Use `pathlib`, `logging`, f-strings and dataclasses.
- Use context managers for files and connections.
- No bare `except`, mutable default arguments or wildcard imports.
- `subprocess`: pass a list, use `check=True`, avoid `shell=True`.
