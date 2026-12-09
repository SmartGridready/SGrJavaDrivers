# AGENTS.md

This file provides guidance to AI agents when working with code in this repository.

SGrJavaDrivers holds four **independently versioned, independently built** Gradle libraries that adapt the SmartGridready commhandler (`GenDeviceApi`) to concrete transports.

## Layout — this is NOT a Gradle multi-project build

There is no root `settings.gradle` and no root `gradlew`. Each subdirectory is its own Gradle build with its own wrapper, `gradle.properties`, and `build.gradle`:

| Dir | Transport | Published artifactId |
| --- | --- | --- |
| `j2mod` | Modbus (recommended driver) | `sgr-driver-j2mod` |
| `EasyModbus` | Modbus; vendors upstream `de.re.easymodbus` sources | `easymodbus` |
| `ApacheHttp` | HTTP/REST | `sgr-driver-apachehttp` |
| `HiveMq` | MQTT (HiveMQ client) | `sgr-driver-hivemq` |

- Always `cd` into the subproject before running Gradle; a root-level `./gradlew` does not exist.
- On Windows use `.\gradlew.bat` (the checked-in `gradlew` is LF-only, `*.bat` is CRLF per `.gitattributes`).
- In `EasyModbus`, only the `de.re.easymodbus.adapter` package is SGr code. The rest of `de.re.easymodbus.**` is vendored upstream source — do not "modernize" or delete it.
- Each project has its own `CHANGELOG.md` (Keep a Changelog format) and `version` in its own `gradle.properties`.

## Build & test (run inside a subproject)

```bash
./gradlew clean build          # compile + test + javadoc; the CI command
./gradlew test                 # tests only
./gradlew test --tests "com.smartgridready.driver.j2mod.J2ModModbusClientTcpTest"   # single test
./gradlew javadoc              # CI publishes build/docs/javadoc to gh-pages
```

- Source/target is **Java 11** (`VERSION_11`); CI uses Temurin JDK 11. README says JDK >= 11.
- JUnit 5 (`useJUnitPlatform()`). `build.gradle` already adds `--add-opens java.base/java.util=ALL-UNNAMED`, required for `EqualsBuilder.reflectionEquals` on JDK > 17 — keep it.
- Test prerequisites: Modbus tests start in-process slave/socket servers (no external hardware). `HiveMq` tests connect to a **real public HiveMQ Cloud broker** (needs network); one test is `@Disabled` for flakiness.

## Dependency on `sgr-driver-api` (SGrJava)

- Each project declares `com.smartgridready:sgr-driver-api` as an `api` dependency with a **version range** `[2.4, 3.0)`, resolved from the SmartGridready Nexus (release/snapshot repos) plus `mavenLocal`.
- `build.gradle` **rejects any snapshot** that was not explicitly opted in. To build against a local API: clone `SGrJava` as a sibling of this repo, run `./gradlew publishToMavenLocal` in `SGrJava/GenDriverAPI`, then opt in with `-Psnapshots=sgr-driver-api` (or `snapshots=sgr-driver-api` in that project's `gradle.properties`).
- Non-SGr dependencies are pinned to a minor range; bump them deliberately.

## Publishing & releases

- Publish task: `./gradlew publishMavenJavaPublicationToNexusRepository -Pnexus.username=... -Pnexus.password=...`. Target repo (releases vs snapshots) is chosen automatically from whether `version` contains `SNAPSHOT`.
- CI (`.github/workflows/{j2mod,easymodbus,apachehttp,hivemq}-ci.yaml`) builds on push touching the subdir, then publishes on `master` or on a tag prefixed `j2mod-`, `easymodbus-`, `apachehttp-`, `hivemq-`.
- Release steps are documented in each `gradle.properties` header: from a detached checkout, drop `-SNAPSHOT` from `version`, update `CHANGELOG.md`, commit, create and push tag `{project}-{version}`, let CI publish, then resume on the branch and re-increment.

## Driver SPI registration

- Drivers are auto-discovered via `ServiceLoader`. Factory classes are registered in `src/main/resources/META-INF/services/<factory-interface>` (e.g. `com.smartgridready.driver.api.modbus.GenDriverAPI4ModbusFactory`).
- The commhandler expects **only one** driver implementation per interface on the classpath. Adding a new driver means adding the matching `META-INF/services` file, not editing central config.
