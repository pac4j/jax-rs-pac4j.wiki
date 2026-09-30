Register `Pac4JSecurityFeature` and a resource annotated with `@Pac4JLogout` to log out a user. For session-based authentication, use the [Servlet or Grizzly integration](Security-configuration).

## Local logout without a redirect

```java
import jakarta.ws.rs.DELETE;
import jakarta.ws.rs.Path;
import org.pac4j.jax.rs.annotations.Pac4JLogout;

@Path("/session")
public class SessionResource {
    @DELETE
    @Pac4JLogout(localLogout = true, destroySession = true, skipResponse = true)
    public void logout() {
        // The logout filter has cleared the session; return an empty response.
    }
}
```

For a browser redirect after logout, omit `skipResponse = true` and configure `defaultUrl`. A URL supplied through the `url` request parameter must match `logoutUrlPattern` before it can be used as the redirect destination.

## Annotation parameters

| Parameter | Purpose |
|---|---|
| `defaultUrl` | Fallback redirect URL after logout. A URL starting with `/` is relative to the JAX-RS application base path. |
| `logoutUrlPattern` | Allowed redirect URL pattern; relative URLs are allowed by default. |
| `localLogout` | Removes the application profiles when enabled. |
| `destroySession` | Invalidates the HTTP session when enabled. |
| `centralLogout` | Requests logout at the identity provider when supported by the client. |
| `skipResponse` | Leaves response handling to the resource instead of applying pac4j's redirect. |

Use `centralLogout` with normal response handling when the identity provider requires a browser redirect. For direct clients, clearing a session does not revoke credentials: the next request can authenticate again using those credentials.
