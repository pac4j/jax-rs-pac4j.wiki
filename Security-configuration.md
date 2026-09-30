The examples on this page target **jax-rs-pac4j 8.1.0 / pac4j 6.x** and use `jakarta.ws.rs` imports.

## Create the pac4j configuration

A `Config` contains the authentication clients and authorization rules. For HTTP Basic authentication, supply your application's username/password authenticator:

```java
import org.pac4j.core.config.Config;
import org.pac4j.core.credentials.authenticator.Authenticator;
import org.pac4j.http.client.direct.DirectBasicAuthClient;

public class SecurityConfig {
    public static Config create(Authenticator authenticator) {
        return new Config(new DirectBasicAuthClient(authenticator));
    }
}
```

The authenticator validates credentials against your user store and returns the authenticated profile. Add `org.pac4j:pac4j-http` at your chosen pac4j 6.x version for this client; see [Dependencies](Dependencies) for other protocols.

Add named authorizers to the same configuration when needed:

```java
config.addAuthorizer("admin",
    new org.pac4j.core.authorization.authorizer.RequireAnyRoleAuthorizer("ROLE_ADMIN"));
```

Resources can then use `@Pac4JSecurity(clients = "DirectBasicAuthClient", authorizers = "admin")`.

For indirect clients, also set a callback URL and expose a [callback endpoint](Callback-configuration). `org.pac4j.jax.rs.pac4j.JaxRsUrlResolver` resolves relative URLs against the JAX-RS application context:

```java
config.getClients().setCallbackUrl("/callback");
config.getClients().setUrlResolver(new org.pac4j.jax.rs.pac4j.JaxRsUrlResolver());
```

For an API that should return HTTP 401 instead of starting a browser redirect, you can configure `org.pac4j.jax.rs.pac4j.JaxRsAjaxRequestResolver` through `config.getClients().setAjaxRequestResolver(...)`. Do not enable it for a browser flow that needs redirects to the identity provider.

## Jersey 3.1 and 4.0 on Servlet

Given your application's `Config config` and resource classes:

```java
import org.glassfish.jersey.server.ResourceConfig;
import org.pac4j.jax.rs.features.Pac4JSecurityFeature;
import org.pac4j.jax.rs.jersey.features.Pac4JValueFactoryProvider;
import org.pac4j.jax.rs.servlet.features.Pac4JServletFeature;

var application = new ResourceConfig(MeResource.class)
    .register(new Pac4JServletFeature(config))
    .register(new Pac4JSecurityFeature())
    .register(new Pac4JValueFactoryProvider.Binder());
```

Deploy this configuration through Jersey's Servlet integration. `Pac4JServletFeature` supplies a `ServletSessionStore` backed by `HttpSession`. No explicit session store factory is needed unless you want to override it.

## Jersey on Grizzly without Servlet

Use the same registration, replacing the Servlet feature with:

```java
.register(new org.pac4j.jax.rs.grizzly.features.Pac4JGrizzlyFeature(config))
```

This supplies a `GrizzlySessionStore` backed by Grizzly sessions. A session is only created when pac4j stores data in it. The package and registration are the same in `jersey3-pac4j` and `jersey4-pac4j`.

## An API without sessions

For direct clients with no session persistence, use the generic feature and explicitly provide the no-op session store factory:

```java
import org.pac4j.jax.rs.features.Pac4JJaxRsFeature;
import org.pac4j.jax.rs.pac4j.NoOpSessionStoreFactory;

config.setSessionStoreFactory(NoOpSessionStoreFactory.INSTANCE);
var application = new ResourceConfig(MeResource.class)
    .register(new Pac4JJaxRsFeature(config))
    .register(new Pac4JSecurityFeature())
    .register(new Pac4JValueFactoryProvider.Binder());
```

This is a deliberate sessionless configuration, not a Jersey limitation. For browser login and callbacks, use the Servlet or Grizzly session integration instead.

To provide a custom store, call `config.setSessionStoreFactory(...)`. The Servlet and Grizzly features only set their default when no factory is configured: remove an explicit `NoOpSessionStoreFactory` before switching to container sessions.

## RESTEasy 6.2 and 7.0 with Servlet and CDI

Register the annotation feature **as a class**, so CDI constructs it and injects its JAX-RS context. Keep the feature carrying your configuration as an instance:

```java
import java.util.Set;
import jakarta.ws.rs.core.Application;
import org.pac4j.core.config.Config;
import org.pac4j.jax.rs.features.Pac4JSecurityFeature;
import org.pac4j.jax.rs.resteasy.features.Pac4JProfileInjectorFactory;
import org.pac4j.jax.rs.servlet.features.Pac4JServletFeature;

public class MyApplication extends Application {
    private final Config config;

    public MyApplication(Config config) {
        this.config = config;
    }

    @Override
    public Set<Class<?>> getClasses() {
        return Set.of(MeResource.class,
            Pac4JSecurityFeature.class,
            Pac4JProfileInjectorFactory.class);
    }

    @Override
    public Set<Object> getSingletons() {
        return Set.of(new Pac4JServletFeature(config));
    }
}
```

This example assumes your bootstrap creates the `Application` instance with the configuration. If the server creates your application, obtain the configuration through your server's injection or bootstrap mechanism instead.

Enable RESTEasy's CDI integration (`resteasy-cdi`) and a compatible CDI implementation. For an embedded deployment, configure `CdiInjectorFactory` and the CDI lifecycle; an application server normally handles this. See the complete [RESTEasy 6 test setup](https://github.com/pac4j/jax-rs-pac4j/blob/master/resteasy6/src/test/java/org/pac4j/jax/rs/rules/RestEasyUndertowServletRule.java) or [RESTEasy 7 test setup](https://github.com/pac4j/jax-rs-pac4j/blob/master/resteasy7/src/test/java/org/pac4j/jax/rs/rules/RestEasyUndertowServletRule.java).

## Explicit registration

Adding an integration JAR does not automatically secure resources. Register the environment feature, security feature and injection support explicitly as shown above, then [apply security](Apply-security) to your resources.
