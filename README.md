# Arya Banking Maven Registry

GitHub Packages Maven endpoint for internal Arya Banking artifacts, deployed by their respective repositories:

```
https://maven.pkg.github.com/Event-Based-Banking-Application/arya-banking-maven-registry
```

## Quick Start

Add the repository and dependency to your `pom.xml`:

```xml
<repositories>
    <repository>
        <id>github</id>
        <url>https://maven.pkg.github.com/Event-Based-Banking-Application/arya-banking-maven-registry</url>
    </repository>
</repositories>

<dependency>
    <groupId>org.arya.banking</groupId>
    <artifactId>arya-banking-common</artifactId>
    <version>1.2.3</version>
</dependency>
```

Authenticate with a GitHub PAT with `read:packages` scope in `~/.m2/settings.xml`.

## Links

- [Local Development Setup](https://event-based-banking-application.github.io/arya-banking/docs/local-development/)
- [Maven Registry Docs](https://event-based-banking-application.github.io/arya-banking/docs/maven-registry/)
