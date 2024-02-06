### Symfony PHP Framework
- PHP Framework (MVC). Based on Components, Symfony is a full-stack framework.

### Why Drupal chose Synfomy
- Symfony provides tool/components for many common and reoccurring tasks on every web project.

### Important Components
- What are Components?
Decoupled and Reusable PHP libraries, each component has it's own git repo.
A few used by Drupal are DependencyInjection, EventDispatcher, HttpFoundation, HttpKernel, Routing and Yaml
- Examining HttpFoundation, HttpKernel, and Routing:
HttpFoundation: OOP approach to communicating with HTTP, this component removes burden of talking HTTP.
![image](https://github.com/joespinelli7/d9-acquia-mod-dev/assets/42076766/9a053314-c2fc-45fc-9d6e-9ea99dc8cff8)
*Breakdown of image below*
1. Any updates today? My browser (client) sends a **request** for info to Drupal.org server. GET method is a HTTP request.
2. Server prepares the page's HTML (Drupal.org server **receives** request and **Kernel** then **Controller** handle it)
3. Here's the HTML of what I've got (**Controller** processes the request and returns a **response**). Server returns appropriate response object back to client based off request method client sent to server. The response/status codes communicate the overall outcome of the request back to the client (codes in 200 range indicate request was successful, 300's indicate further action needed to complete request, 400's indicate request contains bad syntax or request can't be fulfilled such as 404 page not found or 403 access denied, 500's indicate server error). 

### HTTP Response-Request communication flow
- Most simplified important fact to understand about web applications:
Goal of web application is to try and understand each client request and return appropriate response. **Understand request, return response**.
- Processing the Request:
Code that interprets the request info and returns a response.
HttpKernel and Routing components help with this process.

### ChatGPT Symfony and Drupal HTTP Request-Response Flow Explained
**The HTTP request-response flow is a fundamental web communication process that drives all communication across the web**, where a client (like a web browser) sends a request to a server, and the server responds. This is the backbone of web interactions, including those in Symfony and Drupal.

- Symfony's Role
Symfony, a set of reusable PHP components and a web application framework, handles HTTP requests and responses through its HttpFoundation component. This component abstracts request and response details, making it easier to manage HTTP communication. Here's a simplified flow in Symfony:

1. Request: A client sends an HTTP request to the server.
2. Kernel: Symfony's HttpKernel component receives the request and triggers a series of events (like Request, Exception, and Response events).
3. Controller: Based on the routing configuration, Symfony determines which controller should handle the request.
4. Response: The controller processes the request (fetching data, processing logic, etc.) and returns an HTTP response.

- Drupal's Adaptation
Drupal 8+ integrates Symfony components, including HttpFoundation, to manage its request-response flow, with some Drupal-specific layers on top:

1. Routing: Drupal routes the request to the appropriate controller based on its routing system, which is built on top of Symfony's.
2. Controller/Handler: The request is handled by a Drupal controller or another type of callback (like a form or a page callback), which performs the necessary operations.
3. Response: The controller returns a response. Drupal extends Symfony's response classes to provide additional features like render arrays for theming.

- Together
When a request is made to a Drupal site:

1. Routing: The request is first interpreted by Drupal's routing system.
2. Symfony Components: Under the hood, Symfony components take over to manage the request through its lifecycle, leveraging events, the HttpKernel, and other components.
3. Drupal-Specific Logic: Throughout this process, Drupal-specific logic and hooks might be invoked to alter or extend the request handling as needed.
4. Response Generation: Finally, the response is generated and sent back to the client, possibly going through Drupal's rendering system for theming and presentation.
This integration allows Drupal to benefit from Symfony's robust, flexible architecture for HTTP communication, while still providing the content management features and extensibility Drupal is known for.
