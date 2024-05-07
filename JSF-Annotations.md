 ## @Session Scope: 
The @SessionScoped annotation is used in JavaServer Faces (JSF) applications to specify the scope of a managed bean. When a managed bean is annotated with @SessionScoped, it means that there will be one instance of that bean per user session.

## @Named:
The @Named annotation is used in JavaServer Faces (JSF) applications to mark a managed bean as a named object that can be referenced in JSF pages.

ex:
import javax.inject.Named;
import javax.enterprise.context.RequestScoped;

@Named("userData") // Custom name for the managed bean
@RequestScoped
public class UserData {

    private String username;
    private int age;

    // Getters and setters for username and age properties
}
In this example, the UserData bean is annotated with @Named("userData"), specifying a custom name for the bean. This means that it can be referenced in JSF pages using the EL expression ${userData}. Additionally, the @RequestScoped annotation specifies the scope of the managed bean.
