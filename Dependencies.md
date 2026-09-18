## Version 8.0.0

Use **Java 17 or later** and **pac4j 6.x**. All versions in the 6.x series are supported. Choose the integration matching the Jakarta REST runtime supplied by your application or application server:

| Maven artifact (`org.pac4j`) | Runtime | Jakarta REST API |
|---|---|---|
| `jersey3-pac4j` | Jersey 3.1 | 3.1 |
| `jersey4-pac4j` | Jersey 4.0 | 4.0 |
| `resteasy6-pac4j` | RESTEasy 6.2 | 3.1 |
| `resteasy7-pac4j` | RESTEasy 7.0 | 4.0 |

For example, for Jersey 4 and HTTP authentication:

```xml
<dependency>
  <groupId>org.pac4j</groupId>
  <artifactId>jersey4-pac4j</artifactId>
  <version>8.0.0</version>
</dependency>
<dependency>
  <groupId>org.pac4j</groupId>
  <artifactId>pac4j-http</artifactId>
  <version>6.5.8</version>
</dependency>
```

For RESTEasy 7, replace `jersey4-pac4j` with `resteasy7-pac4j`. All four integrations use version `8.0.0`.

Add the appropriate [pac4j modules](https://www.pac4j.org/docs/clients.html) for your authentication mechanisms: `pac4j-oidc` for OpenID Connect, `pac4j-saml` for SAML, `pac4j-cas` for CAS, `pac4j-jwt` for JWT, etc. Use the same pac4j 6.x version for all pac4j modules.

The shared `org.pac4j.jax-rs:core` dependency is included transitively. The Jersey and RESTEasy runtime dependencies are provided by your application or server. Do not put both Jersey integrations, or both RESTEasy integrations, on the same classpath: each pair shares its Java package names.

Released artifacts are available from [Maven Central](https://repo.maven.apache.org/maven2/org/pac4j/). No snapshot repository is needed for version 8.0.0.

## Dependency sets used by the integration tests

These are the tested versions for v8.0.0, not extra dependencies that every application must declare:

| Module | Runtime | Servlet API in tests | CDI / Weld | HTTP server in tests |
|---|---|---|---|---|
| `jersey3-pac4j` | Jersey 3.1.12 | 6.0.0 | — | Grizzly 4.0.2 |
| `jersey4-pac4j` | Jersey 4.0.2 | 6.1.0 | — | Grizzly 4.0.2 |
| `resteasy6-pac4j` | RESTEasy 6.2.19.Final | 6.0.0 | 4.0.1 / 5.1.7.Final | Undertow 2.3.26.Final |
| `resteasy7-pac4j` | RESTEasy 7.0.5.Final | 6.1.0 | 4.1.0 / 6.0.4.Final | Undertow Core 2.4.3.Final + EE 2.0.2.Final |

Jersey tests cover in-memory, Grizzly and Grizzly Servlet containers. The Servlet API column records the resolved API dependency; it is not a claim of full Servlet specification compliance for each test container.

For RESTEasy with CDI, ensure `resteasy-cdi` and a compatible CDI implementation are available. An application server may supply them; an embedded setup must provide them explicitly. See [runtime registration](Security-configuration#resteasy-62-and-70-with-servlet-and-cdi).

The RESTEasy 7 test setup excludes `io.undertow:undertow-servlet` from `resteasy-undertow` and adds `io.undertow.ee:undertow-servlet:2.0.2.Final`. Undertow Core and Undertow EE have separate version numbers. Merely changing the old shared Undertow version to 2.4 cannot resolve the legacy Servlet artifact.

Undertow, Weld and the Jersey test clients are test dependencies of the integrations, not runtime dependencies imposed on consuming applications. Follow your application server's supported dependency set when deploying.

## Maintaining these dependency sets

Renovate groups the RESTEasy runtime and test dependencies separately for `resteasy6` and `resteasy7`. Updates stay within the configured version families. A migration to a new family must update the relevant POM and `renovate.json` together. Automatic CDI 5 coordinate replacements are excluded until the CDI implementation is migrated too.

These rules apply to Renovate; Dependabot is configured independently.

## Earlier release lines

| jax-rs-pac4j | Java baseline | pac4j generation |
|---|---|---|
| 7.x | 17 | 6.x |
| 6.x | 11 | 5.x |
| 5.x | 11 | 5.x |
| 4.x | 8 | 4.x |

Version 6 introduced Jakarta REST 3 and Servlet 5; version 5 uses the older JAX-RS 2 / Servlet 4 APIs. See the [release notes](Release-notes) and [migration guide](Migration-guide) when moving between these generations.
