You need to add a dependency on:
 
- jax-rs-pac4j
  1. for Jersey version X: the `jerseyX-pac4j` library (<em>groupId</em>: **org.pac4j**, *version*: **7.0.1**)
  2. for Resteasy version X: the `resteasyX-pac4j` library (<em>groupId</em>: **org.pac4j**, *version*: **7.0.1**)
- the appropriate `pac4j` [submodules](http://www.pac4j.org/docs/clients.html) (<em>groupId</em>: **org.pac4j**, *version*: **6.5.8**): `pac4j-oidc` for OpenID protocol support, `pac4j-saml` for SAML 2 protocol support, `pac4j-oauth` for OAuth support (Facebook, Twitter...), `pac4j-cas` for CAS support, `pac4j-ldap` for LDAP authentication, etc.

All released artifacts are available in the [Maven central repository](http://search.maven.org/#search%7Cga%7C1%7Cpac4j).
