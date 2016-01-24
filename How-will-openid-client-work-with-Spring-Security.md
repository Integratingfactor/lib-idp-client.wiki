## Open Questions:
Lets say that an openid client gets a valid user authentication ID token from IDP service.
* Then What?
* How will this tie into overall security framework?
* How will we ensure that only openid authenticated users get access to protected resources?
* How will we ensure that openid authentication works with rest of the security framework (Spring Security)?

Actually a more fundamental question is, **_how will an openid application's authentication framework call into openid authentication client and get a valid user authentication ID?_** Once this is in place, then everything else becomes a normal security process, all about working with the security context of the HTTP session, just like as if principal had been authenticated with local username and password.

## Adding a custom authentication filter to protect resources
It seems like, as per [Section 11.3 Filter Ordering](http://docs.spring.io/spring-security/site/docs/4.0.3.RELEASE/reference/htmlsingle/#filter-ordering) of the Spring security's web security architecture reference, we may have to add our own implementation of an "Authentication processing mechanism" - something akin to [`UsernamePasswordAuthenticationFilter`](http://docs.spring.io/spring-security/site/docs/4.0.1.RELEASE/apidocs/org/springframework/security/web/authentication/UsernamePasswordAuthenticationFilter.html). This new filter needs to extend [`AbstractAuthenticationProcessingFilter`](http://docs.spring.io/spring-security/site/docs/4.0.1.RELEASE/apidocs/org/springframework/security/web/authentication/AbstractAuthenticationProcessingFilter.html) so that this will be compatible with rest of the Spring security framework.

**Q: _How to register our own implementation of authentication filter with Spring Security?_**  
**A:** There are two option, depending on usage:
 * For web applications interacting with users on HTTP sessions, Spring security's `WebSecurityConfigurerAdapter.configure(HttpSecurity http)` can be used to insert our own filter using [`HttpSecurity.addFilter(Filter filter)`](https://docs.spring.io/spring-security/site/docs/3.2.2.RELEASE/apidocs/org/springframework/security/config/annotation/web/builders/HttpSecurity.html#addFilter(javax.servlet.Filter)) method.
 * For REST Api and backend services, [ExceptionTranslationFilter](http://docs.spring.io/autorepo/docs/spring-security/3.2.3.RELEASE/apidocs/org/springframework/security/web/access/ExceptionTranslationFilter.html) will need to be directly configured as a filter on protected resource path in the `web.xml` of app configuration. This will be registered using `http.exceptionHandling().authenticationEntryPoint(myEntryPoint)` method of the websecurity configurer as [described here](http://docs.spring.io/spring-security/site/docs/3.2.x/reference/htmlsingle/#ns-entry-point-ref).

## Using explicit login selection to switch views
Above approach will work when we keep protected resources/pages under specific url-patterns, and access to them is restricted with authentication. Other option is to dynamically switch view based on whether a principal is authenticated or not. Hence, we can present user with option to either browse through unauthenticated as long as they wish (and present only un-restricted views). Once user explicitly selects to login, we initiate openid authentication, get user authenticated, update session with authentication info, and then allow user access to restricted views (as per RBAC). The only flip side of this approach is that application needs to implement the RBAC checks and implement corresponding views for both scenarios (one for unauthenticated, another for authenticated and potentially different for different roles).

In most cases, it will actually require a combination of above two options, e.g., certain resource paths always require authentication, while others simply offer different views based on user authentication and role (grant type) e.g., Home/Landing page.