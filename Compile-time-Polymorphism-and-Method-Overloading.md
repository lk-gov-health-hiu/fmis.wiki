* Compile-time polymorphism, often referred to as static polymorphism, occurs when the compiler resolves which method or function to call during the compilation phase based on the method signature. Method overloading is one of the primary mechanisms to achieve compile-time polymorphism.

* Method overloading is the concept of defining multiple methods in the same class with the same name but with different parameters. The compiler determines which overloaded method to call based on the number, type, and order of the arguments provided.

Here's an example in Java:

```java
class MathOperations {
    // Method to add two integers
    static int add(int a, int b) {
        return a + b;
    }

    // Method to add three integers
    static int add(int a, int b, int c) {
        return a + b + c;
    }

    // Method to add two doubles
    static double add(double a, double b) {
        return a + b;
    }
}

public class Main {
    public static void main(String[] args) {
        int sum1 = MathOperations.add(2, 3);
        int sum2 = MathOperations.add(2, 3, 4);
        double sum3 = MathOperations.add(2.5, 3.5);

        System.out.println("Sum of integers: " + sum1);
        System.out.println("Sum of three integers: " + sum2);
        System.out.println("Sum of doubles: " + sum3);
    }
}
```

* In this example, `MathOperations` class has three overloaded `add()` methods. The appropriate `add()` method is determined by the compiler based on the number and types of arguments provided in each method call. This is compile-time polymorphism achieved through method overloading.

* Compile-time polymorphism offers performance benefits because method resolution is done at compile-time rather than runtime, as in the case of runtime polymorphism achieved through method overriding. However, it's important to note that the method selected is fixed at compile-time and cannot be changed at runtime, unlike runtime polymorphism.

[Back](https://github.com/lk-gov-health-hiu/fmis/wiki/Developer-Documents)