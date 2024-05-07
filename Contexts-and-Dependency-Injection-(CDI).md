Contexts and Dependency Injection (CDI) is a Java EE (Enterprise Edition) standard for managing the lifecycle and dependencies of Java objects in a Java EE environment. It provides a powerful mechanism for loosely coupling components and promoting modularity and reusability in enterprise applications.

Contexts and Dependency Injection for the Java™ EE platform (CDI) is a JSR 299 implementation that is based on Apache OpenWebBeans.

CDI is activated in an application by the presence of a beans.xml file inside that module, as defined by the JSR 299 specification. You can find the beans.xml file in the WEB-INF directory of a web archive (WAR) or META-INF directory of other types of archives. When activated, the container provides services such as:
Context management
Type-safe dependency injection: A CDI-managed bean is instantiated and injected as needed.
Decorators, which implement one or more bean interfaces and can contain business logic. Decorators are disabled by default. You can have multiple decorators per bean and order is defined by the beans.xml file.
Interceptor bindings. Interceptors, which are enabled manually in the beans.xml file, are bound using an interceptor binding type.
Event model
Integration into JavaServer Faces (JSF) and JavaServer Pages (JSP) files using the Expression Language (EL).

