# Dispatcher Servlet

## What's it the Dispatcher Servlet?

The Dispatcher Servlet is a servlet that have the responsability of to receive all request and redirect the request to invoke the correct method from the controller layer.

## Where is configured?

Spring MVC provide us a Servlet class called `org.springframework.web.servlet.DispatcherServlet` which is declared in web.xml as a normal Servlet.

Later, we have to configure the DispatchetServlet. This servlet is configured in a separated XML file. As you could guess, to allow the DispatchetServlet redirect all request properly, we should to say its where are the controllers. So it's necesary to create a file with this pattern <nameServlet>-servlet.xml

TODO: Continue...