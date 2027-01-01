# Release Notes — v1.3.0 (2026-12-31)

The full version history is in [CHANGELOG.md](CHANGELOG.md). This file
covers the most recent release only and is intended for use as the body of a
GitHub release.

This is a maintenance release: dependency, build, and CI updates, with no
changes to the template's source code.

## Highlights

- **Vapi4k 1.9.0**, **Ktor 3.6.3**, and **Kotlin 2.5.0.** Vapi4k 1.9.0 has no API
  or wire-format changes. See the
  [Vapi4k release notes](https://github.com/vapi4k/vapi4k/releases/tag/1.9.0).
- **PostgreSQL JDBC 42.7.15.** This security release arrives through
  `vapi4k-dbms`, which the template includes.
- **Gradle 9.9.4 wrapper**, and the Gradle versions plugin moves to **0.67.0**.
- **Wrapper version check in CI.** The build now fails when `gradle-wrapper` in
  `gradle/libs.versions.toml` does not match `gradle-wrapper.properties`.
  Dependabot updates only the latter, and a stale catalog entry would make
  `make upgrade-wrapper` downgrade the wrapper.
- **Newer CI actions.** setup-java moves to **v6.3.0** and gradle/actions to
  **v6.5.0**, both still pinned to commit SHAs.

## Upgrade notes

To bring a fork or downstream copy of this template up to this release:

1. Pull the dependency versions from `gradle/libs.versions.toml` (Vapi4k
   **1.9.0**, Ktor **3.6.3**, Kotlin **2.5.0**, versions plugin **0.67.0**).
   Vapi4k 1.9.0 needs Kotlin **2.4** or newer.
2. Upgrade the Gradle wrapper: set `gradle-wrapper = "9.9.4"` in
   `gradle/libs.versions.toml`, then run `make upgrade-wrapper`.
3. If your code or its libraries use common-utils directly, recompile or upgrade
   them. Vapi4k 1.9.0 moves from common-utils 5.x to 6.x, which is not binary
   compatible and removes the `JsonElementUtils` object. `parseJson()` works as
   before, except that its errors no longer quote the input.
4. If you use Dependabot, copy the "Check Gradle wrapper version matches catalog"
   step from `.github/workflows/ci.yml`.

## Build & run

```bash
./gradlew buildFatJar
java -jar build/libs/vapi4k-template.jar
```

Or via the Makefile:

```bash
make jar
make run-jar
```
