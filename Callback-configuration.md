Indirect clients, such as OpenID Connect, SAML or CAS clients, need a callback endpoint to finish login. Direct clients, such as HTTP Basic clients, do not.

The callback filter extracts credentials, retrieves the user profile, saves it in the session and normally redirects to the originally requested URL or the configured default URL. Use a [Servlet or Grizzly session store](Security-configuration); a no-op store is unsuitable for these session-based flows.

## Resource registration

Register `Pac4JSecurityFeature` and your callback resource, then expose the HTTP methods required by your identity provider. For a GET callback:

```java
import jakarta.ws.rs.GET;
import jakarta.ws.rs.Path;
import org.pac4j.jax.rs.annotations.Pac4JCallback;

@Path("/callback")
public class CallbackResource {
    @GET
    @Pac4JCallback(defaultUrl = "/")
    public void callback() {
        // The callback filter handles the login response.
    }
}
```

For a POST callback, such as a SAML HTTP-POST response, provide a method annotated with `@POST` and `@Pac4JCallback` at the same path. The configured callback URL must resolve to this endpoint and match the URL registered with the identity provider.

Do not protect the callback with an authentication requirement that would start another login flow.

## Annotation parameters

| Parameter | Purpose |
|---|---|
| `defaultUrl` | Redirect destination when no originally requested URL is available (`/` by default). A URL starting with `/` is relative to the JAX-RS application base path. |
| `renewSession` | Renews the session after login to prevent session fixation (`true` by default). |
| `defaultClient` | Client used to finish login when the callback request does not identify one. |
| `skipResponse` | Lets the resource build its own response instead of applying pac4j's normal redirect. |

`multiProfile` is not a parameter of `@Pac4JCallback` in v8.

When handling the response yourself, an injected `Optional<CommonProfile>` must be unwrapped before accessing profile properties. See [profile injection](Get-the-authenticated-user-profiles).
