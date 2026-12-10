# Student Portal

This repository contains the static student portal website and a small Java student
management demo.

## Build and test the Java demo

Requires Java 21 and Maven:

```shell
mvn -B clean verify
```

## Jenkins

Create a Jenkins Pipeline job pointing at this repository and use the `main` branch.
The `Jenkinsfile` builds and tests the Java demo, prints `Student Portal/index.html`
and the student record in the build log, and archives the portal files as build
artifacts.
