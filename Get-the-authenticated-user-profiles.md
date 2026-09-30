## Enable parameter injection

With Jersey 3 or 4, register `Pac4JValueFactoryProvider.Binder`. With RESTEasy 6 or 7, register `Pac4JProfileInjectorFactory`. See [Security configuration](Security-configuration).

## Required profile

Protect the method and inject the authenticated profile:

```java
@GET
@Pac4JSecurity(clients = "DirectBasicAuthClient", authorizers = "isAuthenticated")
public String me(@Pac4JProfile CommonProfile profile) {
    return profile.getId();
}
```

The annotations are in `org.pac4j.jax.rs.annotations`; `CommonProfile` is in `org.pac4j.core.profile`. The parameter can also be declared as `UserProfile` (supported with Jersey since v8.1.0). Use a client-specific profile type only when the configured client produces that type.

## Optional profile

For a resource that may be called without an authenticated user:

```java
@GET
public String currentUser(@Pac4JProfile Optional<CommonProfile> profile) {
    return profile.map(CommonProfile::getId).orElse("anonymous");
}
```

`Optional<UserProfile>` is accepted as well. An optional injection does not itself trigger authentication. The profile must already be available to the request or session.

## Profile manager

In pac4j 6, `ProfileManager` is not generic. Use `getProfile()` and `getProfiles()`:

```java
@GET
@Pac4JSecurity(clients = "DirectBasicAuthClient", authorizers = "isAuthenticated")
public String managedUser(@Pac4JProfileManager ProfileManager manager) {
    return manager.getProfile().map(UserProfile::getId).orElse("anonymous");
}
```

`ProfileManager` and `UserProfile` are in `org.pac4j.core.profile`. `manager.isAuthenticated()` checks whether a profile is available; `manager.getProfiles()` returns all available profiles.

## Standard Jakarta REST security context

When the security filter grants access, it installs a security context containing the principal and roles. This avoids integration-specific parameter injection:

```java
@GET
@Pac4JSecurity(clients = "DirectBasicAuthClient", authorizers = "isAuthenticated")
public String principal(@Context SecurityContext context) {
    return context.getUserPrincipal().getName();
}
```

`Context` and `SecurityContext` are in `jakarta.ws.rs.core`. Use `context.isUserInRole(...)` to query the profile's roles.

For access to the pac4j context and session store, see the [Jersey example](https://github.com/pac4j/jax-rs-pac4j/blob/master/jersey4/src/test/java/org/pac4j/jax/rs/resources/JerseyResource.java) and [RESTEasy example](https://github.com/pac4j/jax-rs-pac4j/blob/master/resteasy7/src/test/java/org/pac4j/jax/rs/resources/RestEasyResource.java). Avoid assuming that a container-injected `SecurityContext` proxy can be cast directly to the pac4j implementation.
