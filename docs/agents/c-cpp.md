# C and C++

Defaults for new projects: C17 or C++20, CMake, out-of-source builds.

- Format: `clang-format`. Lint: `clang-tidy`. Commit both config files.
- Warnings: `-Wall -Wextra -Wpedantic`, plus `-Werror` in CI (MSVC: `/W4 /WX`).
- Tests: GoogleTest for C++, CTest with small test programs for C.
- Run tests with AddressSanitizer and UndefinedBehaviorSanitizer.
- Benchmarks: Google Benchmark, release build.
- Layout: `src/`, `include/<project>/`, `tests/`.

C++
- Use RAII; no raw `new`/`delete`. Prefer `std::unique_ptr` over shared ownership.
- Prefer standard containers, `std::string_view` and `std::span` to raw pointers and lengths.
- Prefer the rule of zero; no C-style casts.
- Use `const` and `enum class`. No `using namespace` in headers.

C
- Check every allocation and library call. State who frees each pointer.
- Pass buffer sizes with buffers. No `gets`, `strcpy` or `sprintf`.
