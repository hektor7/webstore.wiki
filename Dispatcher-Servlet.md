# Dispatcher Servlet

## What's it the Dispatcher Servlet?

The Dispatcher Servlet is a servlet that have the responsability of to receive all request and redirect the request to invoke the correct method from the controller layer. The Dispatcher Servlet uses the `@RequestMapping` annotation (located in the Controllers) to do it.

## Where is configured?

Spring MVC provide us a Servlet class called `org.springframework.web.servlet.DispatcherServlet` which is declared in web.xml as a normal Servlet and define the url pattern.

```xml
<servlet>
  <servlet-name>DispatcherServlet</servlet-name>
  <servlet-class>org.springframework.web.servlet.DispatcherServlet</servlet-class>
</servlet>
<servlet-mapping>
  <servlet-name>DispatcherServlet</servlet-name>
  <url-pattern>/</url-pattern>
</servlet-mapping>
```

Later, we have to configure the DispatchetServlet. This servlet is configured in a separated XML file. As you could guess, to allow the DispatchetServlet redirect all request properly, we should to say its where are the controllers. So it's necesary to create a file with this pattern "nameServlet"-servlet.xml. To avoid this name's restriction we could an init param in our <servlet> and </ servlet> tags in web.xml

```xml
<servlet>
  <servlet-name>DispatcherServlet</servlet-name>
  <servlet-class>org.springframework.web.servlet.DispatcherServlet</servlet-class>
  <init-param>
    <param-name>contextConfigLocation</param-name>
    <param-value>
      /WEB-INF/spring/webcontext/DispatcherServlet-context.xml
    </param-value>
  </init-param>
</servlet>
```

