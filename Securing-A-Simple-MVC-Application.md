All of the codes below have been tested in spring framework 1.5.3.

After adding spring security dependencies, you can configure a very basic authentication configuration in application.properties file like this :

```
security.user.name=user
security.user.password=pass
security.basic.authorize-mode=authenticated
security.basic.path=/**
```

With this configuration, you can acquire a basic HTTP authentication. 

If you are not using spring boot and you want to secure a simple MVC application you need to these dependencies first :

```
<dependency>
    <groupId>org.springframework.security</groupId>
    <artifactId>spring-security-config</artifactId>
    <version>${spring-security.version}</version>
</dependency>
<dependency>
    <groupId>org.springframework.security</groupId>
    <artifactId>spring-security-web</artifactId>
    <version>${spring-security.version}</version>
</dependency>
```

After adding these dependencies you can configure an in-memory authentication in the code base with this kind of code.

```
@EnableWebSecurity
public class LssSecurityConfig extends WebSecurityConfigurerAdapter {
    @Autowired
    public void configureGlobal(AuthenticationManagerBuilder auth) throws Exception {
        auth.
          inMemoryAuthentication().
          withUser("user").password("pass").roles("USER");
    }
}
```


