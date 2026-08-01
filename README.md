# Arya Banking Maven Registry

[![GitHub Packages](https://img.shields.io/badge/GitHub_Packages-2088FF?logo=github)](https://github.com/orgs/Event-Based-Banking-Application/packages)

## Overview

**Arya Banking Maven Registry** anchors the [GitHub Packages](https://docs.github.com/en/packages) Maven endpoint used by every Arya Banking service to publish and consume shared internal artifacts:

```
https://maven.pkg.github.com/Event-Based-Banking-Application/arya-banking-maven-registry
```

This repository contains **no source code** — it exists to satisfy the GitHub Packages URL convention. Internal artifacts are produced by their respective repositories and deployed to the registry that this URL resolves to.

---

## Hosted Artifacts

| Artifact | Latest | Source |
|----------|--------|--------|
| `org.arya.banking:arya-banking-common` | `1.2.3` | [arya-banking-common](https://github.com/Event-Based-Banking-Application/arya-banking-common) |
| `org.arya.banking:arya-banking-bom` | `2025.7.1` | [arya-banking-bom](https://github.com/Event-Based-Banking-Application/arya-banking-bom) |
| `org.arya.banking:arya-banking-outbox-service` | `1.0.0` | [arya-banking-outbox-service](https://github.com/Event-Based-Banking-Application/arya-banking-outbox-service) |

---

## Consuming an Artifact

Add the repository to your `pom.xml`:

```xml
<repositories>
    <repository>
        <id>github</id>
        <name>GitHub Packages</name>
        <url>https://maven.pkg.github.com/Event-Based-Banking-Application/arya-banking-maven-registry</url>
    </repository>
</repositories>
```

Authenticate via `~/.m2/settings.xml` using a GitHub PAT with `read:packages` scope, then declare the dependency:

```xml
<dependency>
    <groupId>org.arya.banking</groupId>
    <artifactId>arya-banking-common</artifactId>
    <version>1.2.3</version>
</dependency>
```

---

## Publishing an Artifact

Add the same `<repositories>` block plus a matching `<distributionManagement>` to the publishing service's `pom.xml`, then:

```sh
mvn clean deploy
```

The deploying PAT must have `write:packages` and `read:packages` scope.

---

## License

[Apache License 2.0](https://www.apache.org/licenses/LICENSE-2.0)

---

## Links

- [GitHub Packages — Apache Maven docs](https://docs.github.com/en/packages/working-with-a-github-packages-registry/working-with-the-apache-maven-registry)
- [Arya Banking Common](https://github.com/Event-Based-Banking-Application/arya-banking-common)
- [Arya Banking BOM](https://github.com/Event-Based-Banking-Application/arya-banking-bom)
- [Arya Banking Outbox Service](https://github.com/Event-Based-Banking-Application/arya-banking-outbox-service)
