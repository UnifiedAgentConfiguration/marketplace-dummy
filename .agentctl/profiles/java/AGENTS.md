## Java development

- Work from this module's directory. Check for `mvnw` and the Maven plugins configured in `pom.xml` before choosing commands.
- Run the unit tests with `./mvnw test` when the Maven wrapper exists, or `mvn test` otherwise.
- If Spotless is configured, check formatting with `./mvnw spotless:check` (or `mvn spotless:check`). If the project uses Checkstyle instead, run `./mvnw checkstyle:check` (or its `mvn` equivalent).
- Run the relevant test class first when changing a small area, then the full module test suite before finishing. Report any configured lint or test command that fails.
