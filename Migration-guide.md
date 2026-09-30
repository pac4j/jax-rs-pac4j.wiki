## -> 8.1

Version 8.1.0 is a drop-in upgrade of 8.0.0 for most applications: update the version of your integration to `8.1.0`. Check the following behavior changes:

- `AbstractFilter.isSkipResponse()` previously returned the opposite of the `skipResponse` setting. It now returns `true` when the pac4j response is skipped: invert your condition if you call it from a custom filter.
- `DefaultJaxRsHttpActionAdapter` now applies the pac4j HTTP action when it is called outside of a pac4j filter, instead of silently ignoring it.
- `CallbackFilter.isRenewSession()` is deprecated: use `getRenewSession()`, which returns `null` when the pac4j default applies.
- A relative `@Pac4JLogout(defaultUrl = "/...")` is resolved against the JAX-RS application base path again (as before 7.0), like `@Pac4JCallback`. If you compensated by including the context path in the URL, remove it.
- The cookies set by pac4j now carry their `HttpOnly` and `SameSite` attributes.
- `GrizzlySessionStore` no longer creates a session when pac4j only reads from it. Custom subclasses should override `getSession(WebContext, boolean)`.
- With Jersey, `@Pac4JProfile` parameters of type `Optional<X>` are now validated at startup: `X` must be a profile type (or a supertype such as `UserProfile` or `Object`).
- `@Pac4JLogout` fails at startup if `localLogout`, `destroySession` or `centralLogout` has more than one value.

## -> 8.0

Version 8.0.0 keeps **Java 17** and supports the full **pac4j 6.x** series.

### Choose the integration for your runtime

- Jersey 3.1: keep `org.pac4j:jersey3-pac4j`, update its version to `8.0.0`.
- Jersey 4.0: use the new `org.pac4j:jersey4-pac4j:8.0.0`.
- RESTEasy 6.2: keep `org.pac4j:resteasy6-pac4j`, update its version to `8.0.0` and align the runtime with RESTEasy 6.2 / Jakarta REST 3.1.
- RESTEasy 7.0: use the new `org.pac4j:resteasy7-pac4j:8.0.0` for Jakarta REST 4.0.

Do not combine both generations of the same integration: their Java package names are unchanged. Existing pac4j clients and security annotations can be retained. See [Dependencies](Dependencies) for the complete module matrix.

### Align the RESTEasy runtime

The RESTEasy 6 test setup moves from RESTEasy 6.0, Servlet 5, CDI 3 and Weld 4 to RESTEasy 6.2, Servlet 6.0, CDI 4.0 and Weld 5.1. The RESTEasy 7 setup uses Servlet 6.1, CDI 4.1 and Weld 6.0. Use a matching server or embedded runtime; avoid independently mixing these API and implementation generations.

For embedded Undertow, RESTEasy 6 tests use `io.undertow:undertow-servlet:2.3.26.Final`. RESTEasy 7 tests use `io.undertow.ee:undertow-servlet:2.0.2.Final` with `io.undertow:undertow-core:2.4.3.Final` and exclude the legacy Servlet artifact pulled in by `resteasy-undertow`. These are test container choices, not Undertow dependencies exported to your application.

### Register features with the current API

Pass the `Config` to `Pac4JServletFeature`, `Pac4JGrizzlyFeature` or `Pac4JJaxRsFeature`. `Pac4JSecurityFeature` has a no-argument constructor.

With RESTEasy and CDI, register `Pac4JSecurityFeature.class` in `Application.getClasses()` and the configured `new Pac4JServletFeature(config)` in `getSingletons()`. Register `Pac4JProfileInjectorFactory.class` for profile parameter injection. See [complete examples](Security-configuration).

For a sessionless API, configure `NoOpSessionStoreFactory` with `Pac4JJaxRsFeature`. For Servlet or Grizzly sessions, let the appropriate feature install its default factory; it will not override a no-op factory you set explicitly.

### Build and dependency cleanup

Grizzly dependencies are aligned on 4.0.2. Jersey tests now run through JUnit Vintage, and the suite contains 214 tests including a Servlet 6.1 integration test. The unused Log4j 1 dependency-management entry has been removed. These changes do not require applications to use the same test infrastructure.

### -> 7.0

Version 6.x of pac4j is now required as well as JDK 17.

### -> 4.0

Version 4.x of pac4j is now required.
