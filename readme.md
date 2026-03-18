# Java OOP Learning Guide

This note explains what we need to learn in Java Object-Oriented Programming (OOP), why each topic matters, and the order we should study it.

## 1. What Is OOP in Java?

OOP is a way of writing programs by modeling real-world things as **objects**.

An object usually has:

- **State**: data or properties
- **Behavior**: actions or methods

Example:

- A `Student` object can have `name`, `age`, and `grade`
- A `Student` object can also `study()`, `submitAssignment()`, or `showInfo()`

In Java, OOP helps us:

- organize code better
- reuse code
- make programs easier to maintain
- model real systems more clearly

## 2. Basic Building Blocks in Java OOP

Before learning the advanced OOP concepts, we need to understand the foundation.

### 2.1 Classes and Objects

A **class** is a blueprint.
An **object** is the real thing created from that blueprint.

Example:

```java
class Car {
    String brand;
    int year;

    void drive() {
        System.out.println("The car is moving");
    }
}

public class Main {
    public static void main(String[] args) {
        Car car1 = new Car();
        car1.brand = "Toyota";
        car1.year = 2024;
        car1.drive();
    }
}
```

What to learn:

- how to define a class
- how to create objects with `new`
- how to access fields and methods
- the difference between class and object

### 2.2 Attributes and Methods

Inside a class:

- **attributes** store data
- **methods** define behavior

Example:

```java
class Student {
    String name;
    int age;

    void introduce() {
        System.out.println("My name is " + name);
    }
}
```

What to learn:

- instance variables
- method syntax
- return type
- parameters and arguments

### 2.3 Constructors

A constructor is used to initialize an object when it is created.

Example:

```java
class Student {
    String name;
    int age;

    Student(String name, int age) {
        this.name = name;
        this.age = age;
    }
}
```

What to learn:

- default constructor
- parameterized constructor
- constructor overloading
- why constructors are useful

### 2.4 `this` Keyword

The `this` keyword refers to the current object.

We use it to:

- access the current object's fields
- solve naming conflicts
- call another constructor in the same class

Example:

```java
class Book {
    String title;

    Book(String title) {
        this.title = title;
    }
}
```

## 3. The 4 Main Pillars of OOP

These are the most important concepts in Java OOP.

### 3.1 Encapsulation

Encapsulation means:

- putting data and methods together in one class
- hiding internal data from direct outside access

We usually do this with:

- `private` fields
- public getter and setter methods

Example:

```java
class BankAccount {
    private double balance;

    public void setBalance(double balance) {
        if (balance >= 0) {
            this.balance = balance;
        }
    }

    public double getBalance() {
        return balance;
    }
}
```

Why it matters:

- protects data
- prevents invalid updates
- keeps control over how values change

What to learn:

- `private`, `public`, `protected`, and default access
- getters and setters
- data hiding
- validation inside methods

### 3.2 Inheritance

Inheritance allows one class to reuse the fields and methods of another class.

We use the `extends` keyword.

Example:

```java
class Animal {
    void sound() {
        System.out.println("Animal makes a sound");
    }
}

class Dog extends Animal {
    void bark() {
        System.out.println("Dog barks");
    }
}
```

Why it matters:

- reduces repeated code
- builds parent-child relationships between classes
- helps organize shared behavior

What to learn:

- parent class and child class
- `extends`
- inherited fields and methods
- when inheritance is a good choice
- Java supports single inheritance for classes

### 3.3 Polymorphism

Polymorphism means "many forms".
The same method name can work in different ways.

There are two important types:

#### Method Overloading

Same method name, different parameters.

```java
class MathUtils {
    int add(int a, int b) {
        return a + b;
    }

    int add(int a, int b, int c) {
        return a + b + c;
    }
}
```

#### Method Overriding

A child class gives a new version of a parent method.

```java
class Animal {
    void sound() {
        System.out.println("Animal sound");
    }
}

class Cat extends Animal {
    @Override
    void sound() {
        System.out.println("Meow");
    }
}
```

Why it matters:

- makes code more flexible
- allows one interface with different implementations
- supports runtime behavior

What to learn:

- overloading vs overriding
- compile-time polymorphism
- runtime polymorphism
- upcasting
- dynamic method dispatch
- `@Override`

### 3.4 Abstraction

Abstraction means showing only important details and hiding the full implementation.

In Java, abstraction is usually done with:

- abstract classes
- interfaces

Example with abstract class:

```java
abstract class Shape {
    abstract void draw();
}

class Circle extends Shape {
    @Override
    void draw() {
        System.out.println("Drawing a circle");
    }
}
```

Why it matters:

- focuses on what an object does, not how it does it
- helps build flexible systems
- makes design cleaner

What to learn:

- abstract methods
- abstract classes
- how subclasses complete missing behavior

## 4. Access Modifiers

Access modifiers control where fields, methods, and classes can be used.

### 4.1 `public`

Accessible from anywhere.

### 4.2 `private`

Accessible only inside the same class.

### 4.3 `protected`

Accessible in the same package and by subclasses.

### 4.4 Default Access

If no modifier is written, access is limited to the same package.

Why this topic matters:

- it is essential for encapsulation
- it controls visibility and safety
- it helps design clean APIs

## 5. Important Keywords in Java OOP

### 5.1 `static`

Belongs to the class, not to each object.

Use it for:

- shared variables
- utility methods
- `main` method

Example:

```java
class Counter {
    static int count = 0;

    Counter() {
        count++;
    }
}
```

### 5.2 `final`

Used to prevent changes.

- final variable: value cannot change
- final method: cannot be overridden
- final class: cannot be inherited

### 5.3 `super`

Refers to the parent class.

Use it to:

- call parent constructor
- access parent methods
- access parent fields

Example:

```java
class Animal {
    Animal() {
        System.out.println("Animal created");
    }
}

class Dog extends Animal {
    Dog() {
        super();
        System.out.println("Dog created");
    }
}
```

## 6. Abstract Classes and Interfaces

This is one of the most important comparisons in Java OOP.

### 6.1 Abstract Class

An abstract class:

- cannot be instantiated directly
- can contain abstract and normal methods
- can have fields and constructors

Use it when classes share a strong common base.

### 6.2 Interface

An interface defines a contract.
It tells a class what methods it must provide.

Example:

```java
interface Flyable {
    void fly();
}

class Bird implements Flyable {
    public void fly() {
        System.out.println("Bird is flying");
    }
}
```

Use it when different classes should follow the same behavior rule.

### 6.3 Difference Between Abstract Class and Interface

Abstract class:

- used for shared base behavior
- can store state
- supports constructors

Interface:

- used for capability or contract
- supports multiple implementation
- is more flexible in design

What to learn:

- `abstract`
- `implements`
- default methods in interfaces
- static methods in interfaces
- when to choose abstract class vs interface

## 7. Object Relationships

Java OOP is not only about inheritance. We also need to understand how objects work together.

### 7.1 Association

One object uses another object.

Example:

- A `Teacher` teaches a `Student`

### 7.2 Aggregation

A class contains another object, but both can exist separately.

Example:

- A `Department` has `Teacher` objects

### 7.3 Composition

A strong relationship where one object depends on another to exist.

Example:

- A `House` has `Room` objects

Why this matters:

- helps design better class relationships
- often better than using inheritance everywhere

## 8. Packages in Java

Packages help organize classes into folders and namespaces.

What to learn:

- how to declare a package
- how to import classes
- why packages help avoid name conflicts
- how to structure Java projects

Example:

```java
package school.students;
```

## 9. Exception Handling in OOP

OOP programs must also handle errors properly.

What to learn:

- `try`
- `catch`
- `finally`
- `throw`
- `throws`
- custom exception classes

Why it matters:

- protects the program from crashing
- keeps logic safer
- supports better application design

Example:

```java
class InvalidAgeException extends Exception {
    InvalidAgeException(String message) {
        super(message);
    }
}
```

## 10. Collections and Generics

These are not the 4 pillars of OOP, but they are very important in real Java programming.

### 10.1 Collections

Learn the common collection classes:

- `ArrayList`
- `LinkedList`
- `HashSet`
- `HashMap`

Why they matter:

- they store groups of objects
- they are used in almost every real project

### 10.2 Generics

Generics let us write reusable and type-safe code.

Example:

```java
ArrayList<String> names = new ArrayList<>();
```

What to learn:

- generic classes
- generic methods
- type safety
- why generics are better than using `Object`

## 11. Core OOP Design Principles

Besides syntax, we also need to learn how to design classes well.

### 11.1 DRY

**Don't Repeat Yourself**

Avoid copying the same logic in many places.

### 11.2 Single Responsibility Principle

One class should have one clear job.

### 11.3 Open/Closed Principle

Classes should be open for extension but closed for modification.

### 11.4 Favor Composition Over Inheritance

Sometimes it is better to build a class with other objects instead of forcing an inheritance relationship.

These principles help create code that is:

- easier to test
- easier to maintain
- easier to extend later

## 12. Suggested Learning Order

Follow this order if you are learning Java OOP step by step:

1. Java syntax basics
2. Classes and objects
3. Fields and methods
4. Constructors
5. `this` keyword
6. Access modifiers
7. Encapsulation
8. Inheritance
9. `super` and `final`
10. Polymorphism
11. Abstract classes
12. Interfaces
13. Packages
14. Exception handling
15. Collections
16. Generics
17. OOP design principles

## 13. What You Should Be Able to Do After Learning Java OOP

By the end, you should be able to:

- create classes and objects
- design reusable classes
- protect data with encapsulation
- reuse code with inheritance
- write flexible code with polymorphism
- build contracts using interfaces
- use abstract classes correctly
- organize code with packages
- handle errors with exceptions
- store objects in collections
- write cleaner and more maintainable Java programs

## 14. Practice Projects for Java OOP

To really understand OOP, theory is not enough. Build small projects such as:

- Student management system
- Library management system
- Bank account system
- Employee payroll system
- School management system
- Simple e-commerce cart

While building these projects, practice:

- creating multiple classes
- using constructors
- applying encapsulation
- using inheritance where appropriate
- implementing interfaces
- storing objects in lists and maps

## 15. Final Summary

To learn Java OOP well, we need to focus on:

- classes and objects
- constructors and methods
- encapsulation
- inheritance
- polymorphism
- abstraction
- abstract classes and interfaces
- access modifiers
- packages
- exception handling
- collections and generics
- good class design principles

The most important goal is not only to understand the definitions, but also to know **when** and **why** to use each concept in real programs.
