# Banking Parent POM

This repository contains the shared Maven parent for the banking services and libraries. It imports the banking dependencies BOM and centralizes build settings such as the Java 21 compiler target, UTF-8 encoding, compiler parameter metadata, annotation processors, and Maven plugin versions.

The BOM controls dependency versions; this parent controls how projects build. It is not a root aggregator for the sibling repositories.

## Inherit the parent

```xml
<parent>
    <groupId>com.benjaminwong.portfolio</groupId>
    <artifactId>banking-parent-pom</artifactId>
    <version>0.0.1-SNAPSHOT</version>
    <relativePath/>
</parent>
```

An empty `relativePath` uses the installed or published parent. A service can use an explicit relative path if its workspace layout includes the parent as a sibling checkout.

## Local development

Install `banking-dependencies-bom` first, then run `mvn install` from this repository. Use JDK 21 when compiling the consumers. See [pom.xml](pom.xml) for current compiler and plugin settings. This repository produces a POM artifact, not a runnable application.
