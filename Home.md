# EasyJetty Wiki

Welcome to the EasyJetty Wiki! This is the main documentation page of this project.

## Getting started

TODO

## Mapping requests to handlers or Servlets

### Using handlers

#### Handling only one particular HTTP method (like GET or PUT):

```java
new EasyJetty().on(GET, "/path", new Response() {
    @Override
    public void respond(Exchange exchange) throws IOException {
        exchange.out.println("Hello");
    }
}).start();
```

In the above examples, only GET requests are handled. Any other method will be ignored by this handler.

#### Handling more than one HTTP method with the same handler:

```java
import static com.athaydes.easyjetty.http.MethodArbiter.Method.*;

new EasyJetty().on(anyOf(GET, PUT, POST), "/path", new Response() {
    @Override
    public void respond(Exchange exchange) throws IOException {
        exchange.out.println("Hello");
    }
}).start();
```
#### Handling any HTTP method with the same handler

```java
import static com.athaydes.easyjetty.http.MethodArbiter.Method.*;

new EasyJetty().on(anyMethod(), "/path", new Response() {
    @Override
    public void respond(Exchange exchange) throws IOException {
        exchange.out.println("Hello");
    }
}).start();
```

### Using Servlets

```java
public static void main(String[] args) {
    new EasyJetty().servlet("/hello", HelloServlet.class).start();
}

public static class HelloServlet extends HttpServlet {
    @Override
    protected void doGet(HttpServletRequest req, HttpServletResponse resp) 
            throws ServletException, IOException {
        resp.getOutputStream().println("Hello");
    }
}
```

## Serving static files

You can start a server to serve only static content from a particular directory:

```java
new EasyJetty().resourcesLocation("public/").start();
```

If you don't want to allow directory listing, call `disableDirectoryListing()`:

```java
new EasyJetty().resourcesLocation("public/")
    .disableDirectoryListing().start();
```

