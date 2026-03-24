# ☕ Java OOD/OOP Tutorial

Object-Oriented Programming (OOP) is a programming paradigm based on organizing software design around data, or "objects," rather than functions and logic. It stems from Object-Oriented Design (OOD), which is a software development methodology that models complex systems as interacting objects, encapsulating data and behavior to improve code maintainability, reusability, and scalability

## 1. Classes and Objects

A **class** defines a blueprint; an **object** is an instance of that class.

```java
class Car {
String make;
String model;
int year;

Car(String make, String model, int year) {
this.make = make;
this.model = model;
this.year = year;
}

String getDetails() {
return year + " " + make + " " + model;
}
}

public class Main {
public static void main(String[] args) {
Car car = new Car("Toyota", "Corolla", 2020);
System.out.println(car.getDetails());
}
}
```

---

## 2. Inheritance

A **subclass** inherits fields and methods from a **superclass**.

```java
class Lorry extends Car {
    private double loadCapacity;

    Lorry(String make, String model, int year, double loadCapacity) {
        super(make, model, year);
        this.loadCapacity = loadCapacity;
    }

    public double getLoadCapacity() {
        return loadCapacity;
    }

    public void setLoadCapacity(double value) {
        if (value >= 0) {
            loadCapacity = value;
        } else {
            throw new IllegalArgumentException("Load capacity cannot be negative");
        }
    }
}
```

---

## 3. Encapsulation

Use **private fields** with **getters/setters** to protect data.

```java
class Person {
    private String name;
    private int age;
    private Integer nui; // nullable

    Person(String name, int age, Integer nui) {
        this.name = name;
        this.age = age;
        this.nui = nui;
    }

    public String getDetails() {
        return "Name: " + name + ", Age: " + age + ", Nui: " + (nui != null ? nui : "N/A");
    }
}
```

---

## 4. Abstraction

Abstract classes define methods without implementation.

```java
abstract class Figure {
    abstract double calculAire();
}

class Rectangle extends Figure {
    double width, height;

    Rectangle(double width, double height) {
        this.width = width;
        this.height = height;
    }

    @Override
    double calculAire() {
        return width * height;
    }
}

class Triangle extends Figure {
    double base, height;

    Triangle(double base, double height) {
        this.base = base;
        this.height = height;
    }

    @Override
    double calculAire() {
        return 0.5 * base * height;
    }
}
```

---

## 5. Polymorphism

You can treat different subclasses as the same type (`Figure`).

```java
public class Main {
    public static void main(String[] args) {
        Figure rect = new Rectangle(4, 5);
        Figure tri = new Triangle(3, 6);

        System.out.println("Rectangle area: " + rect.calculAire());
        System.out.println("Triangle area: " + tri.calculAire());
    }
}
```

---

# 🌀 Kotlin OOP Tutorial

## 1. Classes and Objects

```kotlin
class Car(val make: String, val model: String, val year: Int) {
    fun getDetails(): String {
        return "$year $make $model"
    }
}

fun main() {
    val car = Car("Toyota", "Corolla", 2020)
    println(car.getDetails())
}
```

---

## 2. Inheritance

```kotlin
open class Car(val make: String, val model: String, val year: Int) {
    open fun getDetails() = "$year $make $model"
}

class Lorry(make: String, model: String, year: Int, loadCapacity: Double) : Car(make, model, year) {
    var loadCapacity: Double = loadCapacity
        set(value) {
            if (value >= 0) field = value
            else throw IllegalArgumentException("Load capacity cannot be negative")
        }
}
```

---

## 3. Encapsulation

```kotlin
class Person(val name: String, val age: Int, val nui: Int? = null) {
    fun getDetails(): String {
        return "Name: $name, Age: $age, Nui: ${nui ?: "N/A"}"
    }
}
```

---

## 4. Abstraction

```kotlin
abstract class Figure {
    abstract fun calculAire(): Double
}

class Rectangle(val width: Double, val height: Double) : Figure() {
    override fun calculAire() = width * height
}

class Triangle(var base: Double, var height: Double) : Figure() {
    override fun calculAire() = 0.5 * base * height
}
```

---

## 5. Polymorphism

```kotlin
fun main() {
    val rect: Figure = Rectangle(4.0, 5.0)
    val tri: Figure = Triangle(3.0, 6.0)

    println("Rectangle area: ${rect.calculAire()}")
    println("Triangle area: ${tri.calculAire()}")
}
```

---

# 🔑 Additional OOP Concepts to Highlight

- **Interfaces**: Define contracts that classes must implement.
- **Method Overriding**: Subclasses redefine behavior of superclass methods.
- **Method Overloading**: Same method name, different parameters.
- **Constructors**: Special methods to initialize objects.
- **Access Modifiers**: `public`, `private`, `protected` control visibility.
- **Composition**: Classes can contain other classes as fields (e.g., a `Car` has an `Engine`).

---
