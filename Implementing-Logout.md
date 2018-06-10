After extending WebSecurityconfigurerAdapter and overriding the configure method you can implement a logout process with the following code.
```java
@Override
protected void configure(HttpSecurity http) throws Exception { 
    http
      .authorizeRequests().anyRequest().authenticated()
      .and().formLogin().loginPage("/login").permitAll().loginProcessingUrl("/doLogin")
      .and().logout().permitAll().logoutUrl("/doLogout")
      .and().csrf().disable()
}
```
If you want to restrict the HTTP method of the logout process, you can achieve this behavior with the following code piece.
```java
@Override
protected void configure(HttpSecurity http) throws Exception { 
    http
      .authorizeRequests().anyRequest().authenticated()
      .and().formLogin().loginPage("/login").permitAll().loginProcessingUrl("/doLogin")
      .and().logout().permitAll().logoutRequestMatcher(new AntPathRequestMatcher("/doLogout", "POST"))
      .and().csrf().disable()
}
```
We can also define:

* change if the authentication is cleared on logout: clearAuthentication
* mark specific cookies for deletion on logout: deleteCookies
* change if the httpsession is invalidated on logout: invalidateHttpSession
* change the logout success URL: logoutSuccessUrl
* a logout handler or a logout success handler

https://docs.spring.io/autorepo/docs/spring-security/current/reference/htmlsingle/#jc-logout