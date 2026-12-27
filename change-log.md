# Change log

## [2.4.0]

Moves to rulii 2.4.0, rulii-spring 2.4.0, rulii-bean-validation 1.2.0 and rulii-explorer 1.3.0.

Adds `org.rulii:rulii-test`, the test kit, in its first release. Declare it with `test` scope: the BOM manages the
version only.

| Artifact | Version |
|---|---|
| `org.rulii:rulii` | 2.4.0 |
| `org.rulii:rulii-spring` | 2.4.0 |
| `org.rulii:rulii-bean-validation` | 1.2.0 |
| `org.rulii:rulii-test` | 2.4.0 |
| `org.rulii:rulii-explorer-core` | 1.3.0 |
| `org.rulii:rulii-explorer-ui` | 1.3.0 |
| `org.rulii:rulii-explorer-spring-boot-starter` | 1.3.0 |

## [2.3.0]

Moves to rulii 2.3.0, rulii-spring 2.3.0, rulii-bean-validation 1.1.0 and rulii-explorer 1.2.0.

From rulii-spring 2.3.0, rulii-bean-validation no longer comes with rulii-spring: an application that validates
with rulii declares `org.rulii:rulii-bean-validation` itself (without a version, as the BOM manages it).

rulii-explorer 1.2.0 fixes the start-up failure of an application on WebFlux without Spring MVC, and is built
against rulii-spring 2.3.0: its Beans section needs `org.rulii:rulii-bean-validation` in the application.

| Artifact | Version |
|---|---|
| `org.rulii:rulii` | 2.3.0 |
| `org.rulii:rulii-spring` | 2.3.0 |
| `org.rulii:rulii-bean-validation` | 1.1.0 |
| `org.rulii:rulii-explorer-core` | 1.2.0 |
| `org.rulii:rulii-explorer-ui` | 1.2.0 |
| `org.rulii:rulii-explorer-spring-boot-starter` | 1.2.0 |

## [2.2.0]

The first release. A Bill of Materials for the rulii family: import it once and declare the rulii artifacts
without versions.

| Artifact | Version |
|---|---|
| `org.rulii:rulii` | 2.2.0 |
| `org.rulii:rulii-spring` | 2.2.0 |
| `org.rulii:rulii-bean-validation` | 1.0.0 |
| `org.rulii:rulii-explorer-core` | 1.1.0 |
| `org.rulii:rulii-explorer-ui` | 1.1.0 |
| `org.rulii:rulii-explorer-spring-boot-starter` | 1.1.0 |
