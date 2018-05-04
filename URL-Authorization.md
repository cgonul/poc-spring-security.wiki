Authentication and authorization are two different things. After extending WebSecurityConfigurerAdapter you can configure authorization by overriding void **configure(HttpSecurity http)** method.

For example, delete operation requires a different authorization. You can configure this behavior with the following code.

````java
@Override
protected void configure(HttpSecurity http) throws Exception { 
    http
      .authorizeRequests().anyRequest().authenticated()
      ..antMatchers("/delete/**").hasAuthority("ADMIN")
      .and().formLogin()
      .and().httpBasic();
}
````
The above code snippet says that any request should be authenticated first which means you need to have a valid user name and password first. After that if you want to do a delete operation, you need to be authenticated with an ADMIN role.

There are a couple of methods in which you can configure different behaviors.
* hasAuthority Returns true if the current principal has the specified authority.
* hasAnyRole Returns true if the current principal has any of the supplied roles (given as a comma-separated list of strings). By default if the supplied role does not start with 'ROLE_' it will be added. This can be customized by modifying the defaultRolePrefix on DefaultWebSecurityExpressionHandler
* hasAnyAuthority Returns true if the current principal has any of the supplied roles (given as a comma-separated list of strings)
* hasIpAddress
* access
* isAnonymous Returns true if the current principal is an anonymous user
* denyAll, permitAll
* isFullyAuthenticated Returns true if the user is not an anonymous or a remember-me user.
* isRememberMe Returns true if the current principal is a remember-me user.

[Spring Security Authorization Documents](https://docs.spring.io/spring-security/site/docs/4.0.4.RELEASE/reference/htmlsingle/#authorization)


