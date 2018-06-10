Authentication with real users can be achieved by defining a custom type of **UserDetailsService** class and implementing the **loadUserByUsername** method. 
```java
@Service
public class LssUserDetailsService implements UserDetailsService {
    @Autowired
    private UserRepository userRepository;
    
    @Override
    public UserDetails loadUserByUsername(String email) throws UsernameNotFoundException {
        User user = userRepository.findByEmail(email);
        if (user == null) {
            throw new UsernameNotFoundException("No user found with username: " + email);
        }
        return new org.springframework.security.core.userdetails.User(
          user.getEmail(), 
          user.getPassword(), 
          true, true, true, true, 
          getAuthorities("ROLE_USER"));
    }
   
    private Collection<? extends GrantedAuthority> getAuthorities(String role) {
        return Arrays.asList(new SimpleGrantedAuthority(role));
    }
}
```
Spring security provides custom exceptions and models for handling custom store of your users.


After defining your UserDetailsService type, you can use this type in your **WebSecurityconfigurerAdapter** implementation, specifically in your **configureGlobal** method.

```java
@Autowired
UserDetailsService userDetailsService;

@Autowired
public void configureGlobal(AuthenticationManagerBuilder auth) throws Exception {
    auth.userDetailsService(userDetailsService);
}
```
