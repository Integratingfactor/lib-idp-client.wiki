## Levels of protection

### Application level security
This is the simplest model, here identity and roles of the user are established at the beginning of a session, and then the whole application offering is based on that information for the entire duration of the session. This is most suited for applications that run as client side scripts, e.g., Javascript/UI clients (browser based endpoint apps in Integratingfactor.com framework). We authenticate/authorize user at the beginning, and then send the whole endpoint app script to their browser based on their identity and role.

### Resource level security
This model protects access to resources on per request basis. This is most suitable for implementing RBAC on the REST API offerings of the backend services.

### Method level security
This model is suited for backend web applications, which interact with a user over an HTTP session. We'll establish identity and roles of the user for the session, and then RBAC checks will be applied individually for each operation as the user interacts with the application. This model provides more fine grain control for web applications, however requires deeper developer expertise and involvement in the application development. This also implies, if developers are not experienced then application security can be compromised.

## Security Models for Java Applications

### Classic spring security model
This approach is good when developer is familiar with spring security model, and they want to customize security based on specific url patterns, exposing some parts of application un-restricted, while other parts restricted.

> One of the caveats of spring security framework is that CSRF protection filter checks for `_csrf` token in any `POST` method, which is expected for state change (e.g., user login). However, with openid connect authentication, actual login happens at the IDP service, and then it redirects with credentials which translates into a `GET` request. Therefore, we need to design a message flow and corresponding url mappings with these considerations.

While this approach is more flexible, it is also more challenging to provide a reliable and consistent client library. In fact, since developers that choose this approach would already be experienced and hence want to implement their own security configurations based on application needs. Hence, for this option, we'll focus on documenting the IDP APIs and OpenID Connect authentication flow in detail, and let the developers choose their own implementation on client side against a set of well documented APIs and flows.

### Filter based webapp security model
This approach is good when we need a simple security model, which applies authentication and RBAC at the point of entry, as a webapp filter. We authenticate user at the beginning of a session, establish their roles and identities in the HTTP session, and then use that information for the rest of the session.

We'll use this model to offer our client libraries, and will offer following:
* an oauth filter for RBAC on rest APIs
  * this filter does not offer user authentication, and hence does not require HTTP session
  * decision is per request basis
  * filter will provide roles parameter to specify RBAC configuration on per resource level
  * filter will implement RBAC based on token validation response, which will provide list of tenants and user's roles for that tenant
* an openid connect filter for authentication and authorization for web session
  * this filter will intercept and perform openid connect authentication with IDP service
  * user's identity and role will be established for the duration of the session
  * application has choice of using this identity to implement either a simple application level security, or custom method level security using RBAC annotations
* RBAC annotations for method level security
  * this custom annotation will allow implementing method level security for finer grained RBAC
  * will be based on Spring AOP

## Security Models for Javascript Applications
