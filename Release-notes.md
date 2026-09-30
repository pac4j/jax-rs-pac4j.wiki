See the [pac4j release notes](http://www.pac4j.org/docs/release-notes.html) as well.

### Version 8.1.0

- Upgrade to pac4j v6.5.9 and Grizzly 4.1.0.
- Fix back-channel logout with the Servlet session store: the trackable session is the `HttpSession` again.
- Resolve a relative `@Pac4JLogout(defaultUrl)` against the application base path again, like `@Pac4JCallback`.
- Keep the `HttpOnly` and `SameSite` attributes of the cookies set by pac4j.
- Do not create Grizzly sessions when pac4j only reads from the session.
- Use the configured `SessionStore` for `@Pac4JProfileManager` injection with RESTEasy.
- Allow the injection of `UserProfile` and `Optional<UserProfile>` with Jersey, and check the type argument of `Optional`.
- Return the default port (80 or 443) when the request URL has no explicit port.
- Read the request content without a content type, keep its line breaks and default to UTF-8.
- Do not duplicate response cookies when several pac4j filters apply to the same resource.
- `AbstractFilter.isSkipResponse()` returns the actual `skipResponse` setting; `CallbackFilter.isRenewSession()` is deprecated in favor of `getRenewSession()`.
- Reject several values for `localLogout`, `destroySession` and `centralLogout` in `@Pac4JLogout`.

See the [v8.1 migration notes](Migration-guide).

### Version 8.0.0

- Add `jersey4-pac4j` for Jersey 4.0 / Jakarta REST 4.0.
- Add `resteasy7-pac4j` for RESTEasy 7.0 / Jakarta REST 4.0.
- Retain `jersey3-pac4j` and upgrade `resteasy6-pac4j` to RESTEasy 6.2.19.Final / Jakarta REST 3.1.
- Use RESTEasy 7.0.5.Final and align the separate RESTEasy test runtimes with Servlet 6.0 / CDI 4.0 and Servlet 6.1 / CDI 4.1 respectively.
- Use Undertow EE for the RESTEasy 7 Servlet 6.1 test container.
- Align Grizzly dependencies on 4.0.2 and restore execution of the Jersey test suites with JUnit Vintage.
- Run 214 tests across the integrations and shared core, including a Servlet 6.1 integration test.
- Remove the unused Log4j 1 dependency-management entry.
- Keep Java 17 and compatibility with the full pac4j 6.x series.

See the [v8 migration guide](Migration-guide) and [dependency matrix](Dependencies).

### Version 7.0.1
- Upgrade to pac4j v6.5.8
- `SessionStore` can be overridden

### Version 7.0.0
- Upgrade to pac4j v6

### Version 6.0.1

- Fix an exception on session creation

### Version 6.0.0

- Update to JAX-RS v3 and servlet v5

### Version 5.0.1

- Fix an exception on session creation

### Version 5.0.0

- Update to pac4j v5.x

### Version 4.0.0

- Update to pac4j v4
- Update to Resteasy v3.1.3

### Version 3.0.2

* the `JaxRsUrlResolver` retains the original unresolved URL when no appropriate WebContext is provided

### Version 3.0.1

* Support the expires attribute in cookies
* Update to pac4j v3.8.2

### Version 3.0.0

* Upgrade to pac4j 3.0.0
* New multi-module organisation ([#37](https://github.com/pac4j/jax-rs-pac4j/pull/37))
  * Container-specific dependencies are now provided via `org.pac4j.jersey-pac4j` and `org.pac4j.resteasy-pac4j`.
  - Introduces `org.pac4j.jersey225-pac4j` for Jersey before 2.26 thanks to [@pierre-l](https://github.com/pierre-l) ([#40](https://github.com/pac4j/jax-rs-pac4j/pull/40)).
  * **Removed** `org.pac4j.jax-rs-pac4j`.
* **Removed** `readFromSession` of `@Pac4JProfile`: it is not needed anymore.
* Support for CDI in Resteasy and better compliance with various dependency framework thanks to [ganeshs](https://github.com/ganeshs) ([#42](https://github.com/pac4j/jax-rs-pac4j/pull/42) [#34](https://github.com/pac4j/jax-rs-pac4j/issues/34))
* Fix a bug where a security filter would remove the profiles of a request previously processed by another security filter ([commit](https://github.com/pac4j/jax-rs-pac4j/commit/045fae4b0bc28655f729f50f4d0753e28ecb2bc4))
* Simplified `Pac4JValueFactoryProvider.Binder` use for tests ([#43](https://github.com/pac4j/jax-rs-pac4j/issues/43))

### Version 2.3.0

* Support for CDI in Resteasy and better compliance with various dependency framework thanks to [ganeshs](https://github.com/ganeshs) ([#34](https://github.com/pac4j/jax-rs-pac4j/issues/34) [#42](https://github.com/pac4j/jax-rs-pac4j/pull/42) [backport commit](https://github.com/pac4j/jax-rs-pac4j/commit/9e95196549c2f58dcc2d85a3d2a230d006e8100a))
* Fix a bug where a security filter would remove the profiles of a request previously processed by another security filter ([commit](https://github.com/pac4j/jax-rs-pac4j/commit/57653c0fd1e33eefb98536be2e28a702d82c0e4a))
* Simplified `Pac4JValueFactoryProvider.Binder` use for tests ([#43](https://github.com/pac4j/jax-rs-pac4j/issues/43))

### Version 3.0.0-RC1

* Upgrade to pac4j 3.0.0-RC1
* New multi-module organisation ([#37](https://github.com/pac4j/jax-rs-pac4j/pull/37))
  * Container-specific dependencies are now provided via `org.pac4j.jersey-pac4j` and `org.pac4j.resteasy-pac4j`.
  - Introduces `org.pac4j.jersey225-pac4j` for Jersey before 2.26 thanks to [@pierre-l](https://github.com/pierre-l) ([#40](https://github.com/pac4j/jax-rs-pac4j/pull/40)).
  * **Removed** `org.pac4j.jax-rs-pac4j`.
* **Removed** `readFromSession` of `@Pac4JProfile`: it is not needed anymore.

### Version 2.2.0

* Upgrade to pac4j 2.3.1
* New multi-module organisation  ([#38](https://github.com/pac4j/jax-rs-pac4j/pull/38)):
  * Container-specific dependencies are now provided via `org.pac4j.jersey-pac4j` and `org.pac4j.resteasy-pac4j`.
  - Introduces `org.pac4j.jersey226-pac4j` for Jersey after and including 2.26 thanks to [@pierre-l](https://github.com/pierre-l) ([#41](https://github.com/pac4j/jax-rs-pac4j/pull/41)).
  * **Deprecated** `org.pac4j.jax-rs-pac4j`: it is still available but will be removed for 3.0.0.
* Document and improve `SecurityContext` support ([#32](https://github.com/pac4j/jax-rs-pac4j/issues/32), [#33](https://github.com/pac4j/jax-rs-pac4j/pull/33))
* **Deprecated** `readFromSession` of `@Pac4JProfile`: it is not needed anymore ([#33](https://github.com/pac4j/jax-rs-pac4j/pull/33))
* Add `saveInSession` to `@Pac4JCallback` ([#38](https://github.com/pac4j/jax-rs-pac4j/pull/38))

### Version 2.1.0

* Value injector for RESTEasy, thanks to [@yegorius](https://github.com/yegorius) ([#6](https://github.com/pac4j/jax-rs-pac4j/issues/6), [#31](https://github.com/pac4j/jax-rs-pac4j/pull/31))

### Version 2.0.2

* Upgrade to pac4j 2.1.0
* Set headers, cookies and co on the normal response when auth succeeded ([#29](https://github.com/pac4j/jax-rs-pac4j/pull/29), [dropwizard-pac4j#34](https://github.com/pac4j/dropwizard-pac4j/issues/34))
  * **IMPORTANT**: this means that `skipResponse` will also prevent setting those on the normal response
* Prevent duplicate headers (e.g., for redirect) in response ([commit](https://github.com/pac4j/jax-rs-pac4j/commit/397f8754fba27eb66714104213ca18d691b9592f))
* Accept all subtypes of form-urlencoded in request parameters ([#27](https://github.com/pac4j/jax-rs-pac4j/issues/27))

### Version 2.0.1

* Fix typo in `GrizzlyJaxRsContext` when setting the `SessionStore` via the constructor ([commit](https://github.com/pac4j/jax-rs-pac4j/commit/1fe0d11cacb74600b1a61e8676c936fbd98f687c))
* Fix NPE on Grizzly's `SessionStore` when attributes are removed ([#22](https://github.com/pac4j/jax-rs-pac4j/issues/22))

### Version 2.0.0

* Update to pac4j 2.0.0
* Stricter profile injection and support of `Optional` ([#19](https://github.com/pac4j/jax-rs-pac4j/issues/19))
* Refactor profile injection to support mocking ([commit](https://github.com/pac4j/jax-rs-pac4j/commit/de29cceddf83bdab39d050c7787ba87f39abd7ed))

### Version 1.2.2 (Unreleased)

* Do not break app with JAX-RS autoscanning ([#18](https://github.com/pac4j/jax-rs-pac4j/issues/18))
* Introduce `JaxRsConfig` for extra configurations for the `SecurityFilter` ([commit](https://github.com/pac4j/jax-rs-pac4j/commit/08e40de83b720a10ec7d3918113736af7910f4b5))
* Prevent duplicate headers (e.g., for redirect) in response ([commit](https://github.com/pac4j/jax-rs-pac4j/commit/0848a59cf9c8180dd986adb8fc1077ceed44eaa5))

### Version 2.0.0-RC2

* Update to pac4j 2.0.0-RC2
* Do not break app with JAX-RS autoscanning ([#18](https://github.com/pac4j/jax-rs-pac4j/issues/18))

### Version 2.0.0-RC1

* Update to pac4j 2.0.0-RC1
* `ApplicationLogoutFilter` becomes `LogoutFilter` and handles both application and identity provider logouts

### Version 1.2.1:

* The JAX-RS Filters now honour the `SecurityLogic`, `CallbackLogic` and `ApplicationLogoutLogic` settings on pac4j `Config` object ([#14](https://github.com/pac4j/jax-rs-pac4j/issues/14))

### Version 1.2.0:

* Upgrade to pac4j 1.9.6
* Give access to JAX-RS `Providers` from the `JaxRsContext` ([commit](https://github.com/pac4j/jax-rs-pac4j/commit/76867d797a9a47baf364c991ec5c01f4ccf4098a))
* The JAX-RS Filters now honour the `HttpActionAdapter` setting on pac4j `Config` object ([#15](https://github.com/pac4j/jax-rs-pac4j/issues/15))

### Version 1.1.0:

* Upgrade to pac4j 1.9.5
* Annotations are now also looked up in superclass and implemented interfaces ([#10](https://github.com/pac4j/jax-rs-pac4j/issues/10))
* `Pac4JSecurityFeature` now can take a default value for the client parameters of `Pac4JSecurity` annotations ([commit](https://github.com/pac4j/jax-rs-pac4j/commit/054caf00f673957152fe1f1a6a9c86a61208da81))

### Version 1.0.0:
* This is the first version of the library, based on pac4j 1.9.4.
* For JAX-RS:
 * Annotations support to protect resource methods
 * Global security filter to protected a whole application
 * No session (i.e., no indirect clients) support by default
* For Servlet-based and Grizzly containers:
 * Session support
* For Jersey:
 * Pac4j profile injection in methods parameters