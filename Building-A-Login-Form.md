Building a custom login page is easy. After extending the WebSecurityConfigurerAdapter and overriding the configure method, you can configure your custom login page with the following code.
```java
@Override
protected void configure(HttpSecurity http) throws Exception { 
    http
      .authorizeRequests().anyRequest().authenticated()
      .antMatchers("/delete/**").hasAuthority("ADMIN")
      .and().formLogin().loginPage("/login").permitAll()
      .and().loginProcessingUrl("/doLogin")
      .and().httpBasic();
}
```
Posting a form to the **doLogin ** path makes the authentication happens.