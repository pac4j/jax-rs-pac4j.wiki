The current stable release is **8.0.0**. Use the [released dependencies](Dependencies) for normal application builds.

Development snapshots are published by GitHub Actions. Check the [project POM](https://github.com/pac4j/jax-rs-pac4j/blob/master/pom.xml) for the development version; this page does not assume a post-8.0.0 version number before it is selected.

Maven artifacts are built via GitHub Actions and available in the Central Portal Snapshots repository. This repository must be added in the Maven `pom.xml` file for example:

```xml
<repositories>
  <repository>
    <name>Central Portal Snapshots</name>
    <id>central-portal-snapshots</id>
    <url>https://central.sonatype.com/repository/maven-snapshots/</url>
    <releases>
      <enabled>false</enabled>
    </releases>
    <snapshots>
      <enabled>true</enabled>
    </snapshots>
  </repository>
</repositories>
```
