## Levels of protection

### Application level security

### Resource level security

### Method level security

## Native Java Applications

### Classic spring security model
This approach is good when developer is familiar with spring security model, and they want to customize security based on specific url patterns, exposing some parts of application un-restricted, while other parts restricted.

While this approach is more flexible, it is also more challenging to provide a reliable and consistent client library. In fact, since developers that choose desire this approach would already be experienced and hence want to implement their own security configurations based on application needs. Hence, for this option, we'll focus on documenting the IDP APIs and OpenID Connect authentication flow in detail, and let the developers choose their own implementation on client side, against a set of well documented APIs and flows.

### Filter based webapp security model
This approach is good when we need a simple security model, which applies authentication and RBAC at the point of entry, as a webapp filter. We authenticate user at the beginning of a session, establish their roles and identities in the HTTP session, and then use that information for the rest of the session.

## Javascript Applications
