You can debug spring security issues at DispatcherServlet.class in the doDispatch method. You can get the security context with the following line.

```java
SecurityContextHolder.getContext().getAuthentication()
```
