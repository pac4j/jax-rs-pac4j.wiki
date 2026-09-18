Register the appropriate [environment and security features](Security-configuration) before protecting resources. An annotation alone does not activate the integration.

## Protect a resource

```java
import jakarta.ws.rs.GET;
import jakarta.ws.rs.Path;
import org.pac4j.core.profile.CommonProfile;
import org.pac4j.jax.rs.annotations.Pac4JProfile;
import org.pac4j.jax.rs.annotations.Pac4JSecurity;

@Path("/me")
public class MeResource {
    @GET
    @Pac4JSecurity(clients = "DirectBasicAuthClient", authorizers = "isAuthenticated")
    public String me(@Pac4JProfile CommonProfile profile) {
        return profile.getId();
    }
}
```

`DirectBasicAuthClient` must be present in your `Config`. With the application deployed at the root context, try:

```bash
curl --user alice http://localhost:8080/me
```

The security filter attempts authentication, checks authorizations and either lets the method execute or produces an HTTP response. Failed direct authentication produces a 401; failed authorization produces a 403. An indirect client can redirect to its identity provider.

## Class-level security

Apply `@Pac4JSecurity` to a resource class to protect its methods. A method-level annotation overrides the class-level one. Use `@Pac4JSecurity(ignore = true)` on a method that should remain public.

## Global security with Jersey

To protect all resources served by the Jersey runtime, register the global feature alongside the environment feature:

```java
resourceConfig.register(new org.pac4j.jax.rs.features.Pac4JSecurityFilterFeature(
    false, "isAuthenticated", "DirectBasicAuthClient", null));
```

The constructor parameters are `skipResponse`, `authorizers`, `clients` and `matchers`, in that order. The `Config` is supplied by the environment feature, not by this constructor.

Use method annotations when callback, login or public resources must be handled separately. Avoid applying an authentication requirement globally to the very endpoints needed to complete login.

## Annotation parameters

| Parameter | Purpose |
|---|---|
| `clients` | Names of the configured authentication clients to use. Specify them explicitly in examples and application configuration. |
| `authorizers` | Named authorization checks, such as `isAuthenticated` or a custom `admin` authorizer registered in `Config`. |
| `matchers` | Named conditions deciding whether security applies to the request. |
| `skipResponse` | When `true`, skips applying pac4j's HTTP action to the JAX-RS response; use only when the application deliberately handles the response itself. |
| `ignore` | When `true`, disables the security annotation for this method, including security inherited from the resource class. |

Names can be supplied as annotation arrays, for example `authorizers = {"isAuthenticated", "admin"}`. `multiProfile` is not a parameter of the v8 annotation.

See the pac4j documentation for [authorizers](https://www.pac4j.org/docs/authorizers.html) and [matchers](https://www.pac4j.org/docs/matchers.html), including their default behavior.
