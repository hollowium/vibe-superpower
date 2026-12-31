# Java

Defaults for new projects: current LTS JDK (25), Gradle with Kotlin DSL and the wrapper.

- Format: Spotless with google-java-format (`./gradlew spotlessCheck`).
- Lint: compile with `-Xlint:all -Werror`.
- Tests: JUnit (`./gradlew test`). Benchmarks: JMH.
- Logging: SLF4J. No `System.out` for diagnostics.
- Prefer records, immutability and composition over inheritance.
- Use try-with-resources. Never catch `Exception` and ignore it.
- Return empty collections, not `null`. Use `Optional` only for return values.
- Organise packages by feature, not by layer.
