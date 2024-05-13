Method overriding is a concept in object-oriented programming (OOP) that allows a subclass to provide a specific implementation of a method that is already defined in its superclass. When a subclass overrides a method of its superclass, it provides a new implementation for that method, replacing the implementation inherited from the superclass. This allows the subclass to tailor the behavior of the method to its own specific needs.

Here are the key points about method overriding:

1. **Inheritance**: Method overriding is closely related to inheritance. It occurs when a subclass extends a superclass.

2. **Signature**: The overridden method in the subclass must have the same method signature (method name, parameters, and return type) as the method in the superclass.

3. **Access Modifier**: The access modifier of the overriding method in the subclass should not be more restrictive than the access modifier of the overridden method in the superclass. For example, if the overridden method is public, the overriding method can be public or protected, but not private.

4. **@Override Annotation**: In languages like Java, it's a good practice (though not mandatory) to use the `@Override` annotation when overriding methods. This helps to ensure that you're actually overriding a method from the superclass, preventing errors due to misspellings or changes in the superclass method signature.

5. **Runtime Polymorphism**: Method overriding is a key mechanism for achieving runtime polymorphism, where the appropriate method implementation is determined at runtime based on the actual type of the object.

Here's a simple example in Java:

```java
class Animal {
    void makeSound() {
        System.out.println("Animal makes a sound");
    }
}

class Dog extends Animal {
    @Override
    void makeSound() {
        System.out.println("Dog barks");
    }
}

class Cat extends Animal {
    @Override
    void makeSound() {
        System.out.println("Cat meows");
    }
}

public class Main {
    public static void main(String[] args) {
        Animal animal1 = new Dog();
        Animal animal2 = new Cat();

        animal1.makeSound(); // Output: Dog barks
        animal2.makeSound(); // Output: Cat meows
    }
}
```

In this example, both `Dog` and `Cat` classes override the `makeSound()` method inherited from the `Animal` class with their own specific implementations. When `makeSound()` is called on `animal1` and `animal2`, the overridden method corresponding to the actual object type (`Dog` or `Cat`) is invoked, demonstrating runtime polymorphism.

[Back](https://github.com/lk-gov-health-hiu/fmis/wiki/Developer-Documents)