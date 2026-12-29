# CHANGELOG

All notable changes to this project are documented in this file.
The format is based on [Keep a Changelog](http://keepachangelog.com/en/1.0.0/)
and adheres to [Semantic Versioning](http://semver.org/spec/v2.0.0.html).

## 2.8.1

### Updated

- Bump `commons-codec:commons-codec` from `1.22.1` to `1.23.0` to
  address [CVE-2026-119078](https://www.mend.io/vulnerability-database/CVE-2026-119078/).
- Bump `org.apache.commons:commons-lang3` from `3.20.0` to `3.22.0` to
  address [CVE-2026-159125](https://www.mend.io/vulnerability-database/CVE-2026-159125/).
- Bump `com.google.guava:guava` from `33.7.2-jre` to `33.8.0-jre` to
  address [CVE-2026-118042](https://www.mend.io/vulnerability-database/CVE-2026-118042/).
- Bump `com.fasterxml.jackson:jackson-bom` from `2.23.0` to `2.23.1` to
  address [CVE-2026-110879](https://www.mend.io/vulnerability-database/CVE-2026-110879/).
- Bump `org.wiremock:wiremock-standalone` from `3.13.2` to `3.13.3`.
- Bump `org.apache.maven.plugins:maven-surefire-plugin` from `3.6.1` to `3.7.0`.
- Bump `org.codehaus.mojo:versions-maven-plugin` from `2.25.3` to `2.26.0`.
- Bump `org.apache.maven.plugins:maven-source-plugin` from `3.4.0` to `3.5.0`.
- Document the existing `org.bouncycastle:bcpkix-jdk18on:1.87` pin for
  [CVE-2026-103605](https://www.mend.io/vulnerability-database/CVE-2026-103605/).

## 2.8.0

### Updated

- Refreshed project dependencies.
- Bump `com.fasterxml.jackson:jackson-bom` from `2.22.3` to `2.23.0`.
- Bump `io.github.jopenlibs:vault-java-driver` from `6.2.3` to `7.0.0`.
- Bump `org.apache.maven.plugins:maven-surefire-plugin` from `3.6.0` to `3.6.1`.
- Bump `org.bouncycastle:bcpkix-jdk18on` from `1.86` to `1.87`.
- Bump `org.codehaus.mojo:versions-maven-plugin` from `2.22.0` to `2.25.3`.

## 2.7.0

### Updated

- Upgraded KeePass support to `KeePassJava2.kdbx.database` `3.1.0`.

### Changed

- Migrated KeePass configuration loading to the newer KDBX database API and updated password property access.
- Simplified the configuration abstractions by removing the `EnvConfigConfiguration` interface and consolidating shared
  base behavior in `AbstractEnvConfigConfiguration`.
- Kept Vault token validation retries internal while preserving the existing retry behavior.

## 2.6.0

### Changed

- Refactored configuration handling by introducing `AbstractEnvConfigConfiguration` to streamline environment
  configuration handling and reduce code duplication.
- Improved variable naming throughout the codebase for better clarity:
  - Renamed `configDir` to `configDirPath` in `EnvConfigProperties` for improved clarity.
  - Enhanced variable naming in `EnvConfigLoader` and other configuration classes.
- Streamlined configuration loading and retrieval logic across `EnvConfigLoader` and related classes for improved
  maintainability.
- Enhanced `EnvConfigConfiguration` as a functional interface to improve code consistency.
- Improved error handling in `EnvConfigVaultConfiguration` for better exception management.
- Streamlined key handling by trimming keys in `EnvConfigKeepassConfiguration` and `EnvConfigVaultConfiguration` for
  consistency.
- Replaced `StringUtils` with `Strings` for improved consistency in `EnvConfigVaultConfiguration`.
- Removed unnecessary whitespace and improved formatting throughout configuration and test files.
- Reorganized configuration classes with new implementations:
  - New `EnvConfigFileConfiguration` implementation for file-based configuration.
  - New `EnvConfigFileProfileConfiguration` for profile-based file configuration.
  - Renamed `VaultConfiguration` to `EnvConfigVaultConfiguration` for naming consistency.
  - Renamed `EnvironmentVariables` to `EnvConfigSystemConfiguration` for improved naming.
- Enhanced test coverage with new test classes for configuration implementations.

## 2.5.0

### Updated

- Refreshed runtime and build dependencies.
- Bump `org.slf4j:slf4j-api` from `2.0.18` to `2.0.20`.
- Bump `io.github.jopenlibs:vault-java-driver` from `6.2.2` to `6.2.3`.
- Bump `org.junit:junit-bom` from `6.1.0` to `6.1.3`.
- Bump `org.apache.maven.plugins:maven-compiler-plugin` from `3.15.0` to `3.16.0`.
- Bump `org.apache.maven.plugins:maven-jar-plugin` from `3.5.0` to `3.5.1`.
- Bump `org.apache.maven.plugins:maven-surefire-plugin` from `3.5.6` to `3.6.0`.
- Bump `org.codehaus.mojo:versions-maven-plugin` from `2.21.0` to `2.22.0`.
- Adds `com.fasterxml.jackson:jackson-bom` override to address [GHSA-72hv-8253-57qq](https://github.com/advisories/GHSA-72hv-8253-57qq).
- Updates `org.bouncycastle:bcpkix-jdk18on` from `1.84` to `1.86` to
  address [CVE-2025-8916](https://www.mend.io/vulnerability-database/CVE-2025-8916/).
- Updates GitHub Actions workflow dependencies:
  - `actions/checkout` from `v6` to `v7`
  - `actions/setup-java` from `v5` to `v6`

## 2.4.0

### Updated

- Refreshed project dependencies.
- Bump `org.apache.commons:commons-configuration2` from `2.13.0` to `2.15.0`.
- Bump `org.slf4j:slf4j-api` from `2.0.17` to `2.0.18`.
- Bump `io.github.jopenlibs:vault-java-driver` from `6.2.1` to `6.2.2`.
- Bump `org.junit:junit-bom` from `6.0.3` to `6.1.0`.
- Bump `org.bouncycastle:bcpkix-jdk18on` from `1.83` to `1.84`.
- Bump `org.apache.maven.plugins:maven-dependency-plugin` from `3.10.0` to `3.11.0`.
- Bump `org.apache.maven.plugins:maven-surefire-plugin` from `3.5.5` to `3.5.6`.

## 2.3.0

### Updated

- overriding bcpkix-jdk18on to address [CVE-2025-8916](https://www.mend.io/vulnerability-database/CVE-2025-8916/).

## 2.2.0

### Updated

- Refreshed project dependencies.
- Bump `com.puppycrawl.tools:checkstyle` from `11.1.0` to `12.3.1`.
- Bump `org.junit:junit-bom` from `6.0.0` to `6.0.2`.
- Bump `org.apache.commons:commons-configuration2` from `2.12.0` to `2.13.0`.
- Bump `org.apache.maven.plugins:maven-source-plugin` from `3.3.1` to `3.4.0`.
- Bump `org.apache.maven.plugins:maven-jar-plugin` from `3.4.2` to `3.5.0`.
- Bump `io.github.jopenlibs:vault-java-driver` from `6.2.0` to `6.2.1`.
- Bump `org.codehaus.mojo:versions-maven-plugin` from `2.19.1` to `2.21.0`.
- Bump `org.apache.maven.plugins:maven-pmd-plugin` from `3.27.0` to `3.28.0`.
- Bump `org.apache.maven.plugins:maven-dependency-plugin`.
- Updates GitHub Actions workflow dependencies:
  - `actions/checkout` from `v5` to `v6`.

## 2.1.0

### Updated

- Bump `org.junit:junit-bom` from `5.13.4` to `6.0.0` (JUnit 6).
- Bump `com.puppycrawl.tools:checkstyle` from `11.0.0` to `11.1.0`.
- Bump `org.apache.maven.plugins:maven-compiler-plugin`.
- Bump `org.apache.maven.plugins:maven-surefire-plugin` from `3.5.3` to `3.5.4`.
- Bump `org.apache.maven.plugins:maven-javadoc-plugin` from `3.11.3` to `3.12.0`.
- Bump `org.assertj:assertj-core` from `3.27.4` to `3.27.5`.
- Bump `org.codehaus.mojo:versions-maven-plugin` from `2.18.0` to `2.19.0`.
- Bump `com.github.valfirst:slf4j-test` from `3.0.1` to `3.0.3`.
- Updates GitHub Actions workflow dependencies:
  - `actions/setup-java` from `v4` to `v5`.

### Changed

- Applies changes from OpenRewrite Java 17 recipe for better Java language feature usage.

## 2.0.0

### Updated

- Bump minimal required JDK version to 17.
- Bump `org.apache.maven.plugins:maven-javadoc-plugin` from `3.11.2` to `3.11.3`.
- Bump `org.junit:junit-bom` from `5.13.2` to `5.13.4`.
- Bump `org.assertj:assertj-core` from `3.27.3` to `3.27.4`.
- Bump `org.apache.maven.plugins:maven-gpg-plugin` from `3.2.7` to `3.2.8`.
- Updates GitHub Actions workflow dependencies:
  - `actions/checkout` from `v4` to `v5`.

### Changed

- Updates Maven configuration for publishing to Maven Central Repository.

## 1.15.0

### Updated

- Refreshed project dependencies.
- Bump `com.puppycrawl.tools:checkstyle` from `10.22.0` to `10.26.1`.
- Bump `org.junit:junit-bom` from `5.12.1` to `5.13.2`.
- Bump `commons-beanutils:commons-beanutils` from `1.10.1` to `1.11.0`.
- Bump `org.apache.commons:commons-configuration2` from `2.11.0` to `2.12.0`.
- Bump `org.apache.maven.plugins:maven-pmd-plugin` from `3.26.0` to `3.27.0`.
- Bump `uk.org.webcompere:system-stubs-core` and `system-stubs-jupiter` from `2.1.7` to `2.1.8`.

### Fixed

- Adds missing property to fix a Java compiler warning.

## 1.14.0

### Updated

- Refreshed project dependencies.
- Bump `org.apache.maven.plugins:maven-surefire-plugin` from `3.5.2` to `3.5.3`.
- Bump `com.puppycrawl.tools:checkstyle` from `10.21.2` to `10.22.0`.
- Bump `org.slf4j:slf4j-api` from `2.0.16` to `2.0.17`.
- Bump `org.linguafranca.pwdb:KeePassJava2-jackson` from `2.2.3` to `2.2.4`.
- Bump `org.wiremock:wiremock-standalone` from `3.10.0` to `3.12.1`.
- Bump `org.junit:junit-bom` from `5.12.0` to `5.12.1`.
- Bump `org.apache.maven.plugins:maven-compiler-plugin`.
- Bump `commons-beanutils:commons-beanutils` from `1.10.0` to `1.10.1`.

### Changed

- Updates kdbx test files to speed up unit tests.

## 1.13.1

### Updated

- Excludes org.linguafranca.pwdb:util dependency

## 1.13.0

### Fixes

- Updates to jorabin/KeePassJava2 2.2.3 to resolve https://github.com/jorabin/KeePassJava2/issues/70

## 1.12.1

### Fixes 

- Fixes an issue with resolving config properties

## 1.12.0

### Updates

- Excluding commons-collections dependency to resolve vulnerabilities

## 1.11.0

### Updates

- [openkeepass](https://github.com/cternes/openkeepass) is now deprecated, 
  - Updates to use jorabin/KeePassJava2 for reading keepass files

## 1.10.0

- locks maven-jar plugin for reproducible builds
- Updates to use pluginManagement

## 1.9.0

### Updates

- Adds ability to specify a default secret path when loading from vault.

## 1.8.0

### Updates

- Updates to latest version of pmd plugin

## 1.7.0

### Updated

- Updates the Vault configuration to retry token validation which is prone to initial fail due to Vaults eventual consistency approach

## 1.6.0

### Added

- Adds reproducible builds configuration based on https://maven.apache.org/guides/mini/guide-reproducible-builds.html
- Adds support for reading secrets from Vault

## 1.5.0

### Updated

- Bump commons-configuration2 from 2.8.0 to 2.9.0
- Bump slf4j.version from 2.0.6 to 2.0.7
- Bump checkstyle from 10.6.0 to 10.9.3
- Bump maven-surefire-plugin from 3.0.0-M8 to 3.0.0
- Bump maven-compiler-plugin from 3.10.1 to 3.11.0

## 1.4.0

### Updated

- Adds additional test coverage for config precedence
- Updates for following Gauge specific scenarios:
  - when env var value and default config file value is same and does not contain in env config file then it should ignore the env var
  - when env var value and env config file value is same and does not exist in default then value from env var takes priority

## 1.3.0

### Updated

- Ignore env vars if key=value pair in env/properties are same

## 1.2.4

### Fixed

- Fixes an issue getting value from keepass when key in env and default properties are same

## 1.2.3

### Fixed

- System environment should now take precedence over keepass

## 1.2.2

### Fixed

- Removes duplicate exception from EnvConfigLoader

## 1.2.1

### Fixed

- Fixes an issue with returning value when using parent-env

## 1.2.0

### Updated

- Bump slf4j-api from 1.7.36 to 2.0.0

### Fixed

- Fixes an issue when env var and parent/default env values are same
- Fixes an issue with flaky unit tests

## 1.1.1

### Added

- Adding missing used undeclared dependency

## 1.1.0

### Added

- Adds a new configuration item `env.config.profiles.path` to load profiles from another directory.
- Now throws an EnvConfigException on non-existing `env.config.path` and `env.config.profiles.path`.

### Fixed

- Fixes an issue with default environment loading more than once.
- Resolve env.config.path only once at the start.

## 1.0.0

### Updated

- Updates package name from `com.github.sitture.env.config` to `com.github.sitture.envconfig`
- Updates the version of checkstyle to 10.3
- Updates the configuration properties prefix from `config.*` to `env.config.*`
  - `config.dir` to `env.config.path`
  - `config.env` to `env.config.environment`
  - `config.env.profile` to `env.config.profile`
  - `config.keepass.enabled` to `env.config.keepass.enabled`
  - `config.keepass.filename` to `env.config.keepass.filename`
  - `config.keepass.masterkey` to `env.config.keepass.masterkey`

## 0.10.1

### Fixed

- Fixes an issue with env var override when there's no parent environment

## 0.10.0

### Updated

- Upgrade minimal required jdk version to 11
- Updates Unit tests to use Junit5 and system-stubs

## 0.9.1

### Updated

- Updates maven plugin dependency versions

## 0.9.0

### Updated

- Adds the ability to specify relative and absolute config dir paths

## 0.8.4

### Fixed

- Fixes an issue with keepass opening multiple times

## 0.8.3

### Fixed

- Changes the way that we get the filename to fix an issue in Windows

## 0.8.2

### Updated

- Updating to the latest version of checkstyle and pmd

## 0.8.1

### Fixed

- Fixes an issue with getting properties from parent environments with key format of my.property.

## 0.8.0

### Added

- Adds the ability to load in profiles using `CONFIG_ENV_PROFILE`

## 0.7.2

### Updated

- Adds ability to show the configuration asMap

## 0.7.1

### Fixed

- Fixes an issue with env vars priority

## 0.7.0

### Added

- Adds the ability to supply multiple environments. E.g. `config.env=env1,env2` where env2 takes precedence.

## 0.6.1

### Updated

- Bumps junit from 4.12 to 4.13.1

## 0.6.0

### Added

- Adds a method to get a list of delimiter/comma separated items from a key. `EnvConfig.getList(property)`

## 0.5.9

### Updated

- Updates javadoc for `getOrThrow(property)` method.

### Fixed

- Fixes an issue with trailing spaces in env name.

## 0.5.8

### Updated

- Updates method to `getOrThrow(property)` for getting a required property.

## 0.5.7

### Updated

- Migrating to use GitHub actions
- Publishing to both maven central and GitHub packages

## 0.5.6

### Updated

- Updates to the latest version of checkstyle/pmd.
- Updates the version of compiler plugin

## 0.5.5

### Fixed

- Updates the version of commons-configurations for security.

## 0.5.4

### Fixed

- Ignore leading and trailing spaces when gathering keys from keepass entries.

## 0.5.3

### Changed

- Now adds the raw environments as well as processed lowercase keys

E.g. TEST_VAR can either be retrieved with `EnvConfig.get("TEST_VAR")` or `EnvConfig.get("test.var")`

## 0.5.2

### Fixed

- Env vars now loaded after the keePass configurations.

### Changed

- KeePass title instead of username is now used as the key in the map.

## 0.5.1

### Changed

- Now adds the property from keepass configuration keys in original format as well as lower-cased.

E.g. For property `TEST_PROPERTY`, should now be able to get by `EnvConfig.get("TEST_PROPERTY")` or `EnvConfig.get("test.property")`.

- Keepass properties now take precedence over the environment variables.

## 0.5.0

### Added

- Ability to read [keepass](https://keepass.info) database file.

## 0.4.0

### Added

- Ability to clear a specified property with `EnvConfig.clear(...)`

## 0.3.0

### Added

- Adds the ability to set/update an existing property with `EnvConfig.set(...)`

## 0.2.0

### Added

- Adds the `EnvConfig.add(...)` method to add key/value pairs into the config

## 0.1.0

### Added

- Initial release of the package to manage environment configs
