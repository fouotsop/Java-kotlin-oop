# ☕ Java OOP Exercises

Before working on these exercises, you should have typed and
executed the code in the file ood-oop.md

### 1. Car and Lorry

- Create a `Car` object and print its details.
- Create a `Lorry` object with a load capacity.
- Update the load capacity using the setter.
- Try setting a negative load capacity and catch the exception.

```java
public class Main {
    public static void main(String[] args) {
        Car car = new Car("Toyota", "Corolla", 2020);
        System.out.println(car.getDetails());

        Lorry lorry = new Lorry("Mercedes", "Actros", 2022, 5000);
        System.out.println(lorry.getDetails() + " with capacity " + lorry.getLoadCapacity());

        try {
            lorry.setLoadCapacity(-100);
        } catch (IllegalArgumentException e) {
            System.out.println("Error: " + e.getMessage());
        }
    }
}
```

---

### 2. Person Information

- Create a `Person` with and without a `nui`.
- Print their details using `getDetails()`.

---

### 3. Sum Calculator

- Create a `Sum` object with two integers.
- Call `calculate()` and print the result.

---

### 4. Figures (Abstraction & Polymorphism)

- Create a `Rectangle` and a `Triangle`.
- Store them in a `List<Figure>`.
- Loop through the list and print each area.

```java
public class Main {
    public static void main(String[] args) {
        Figure rect = new Rectangle(4, 5);
        Figure tri = new Triangle(3, 6);

        List<Figure> figures = Arrays.asList(rect, tri);
        for (Figure f : figures) {
            System.out.println("Area: " + f.calculAire());
        }
    }
}
```

---

### 5. Extension Exercise

- Add a new class `Circle` extending `Figure`.
- Implement `calculAire()` using πr².
- Test it in the `main` method.

---

# 🌀 Kotlin OOP Exercises :

Type and execute the following code snippets

### 1. Car and Lorry

```kotlin
fun main() {
    val car = Car("Toyota", "Corolla", 2020)
    println(car.getDetails())

    val lorry = Lorry("Mercedes", "Actros", 2022, 5000.0)
    println("${lorry.getDetails()} with capacity ${lorry.loadCapacity}")

    try {
        lorry.loadCapacity = -100.0
    } catch (e: IllegalArgumentException) {
        println("Error: ${e.message}")
    }
}
```

---

### 2. Person Information

```kotlin
fun main() {
    val person1 = Person("Alice", 30, 12345)
    val person2 = Person("Bob", 25)

    println(person1.getDetails())
    println(person2.getDetails())
}
```

---

### 3. Sum Calculator

```kotlin
fun main() {
    val sum = Sum(10, 20)
    println("Sum: ${sum.calculate()}")
}
```

---

### 4. Figures (Abstraction & Polymorphism)

```kotlin
fun main() {
    val rect: Figure = Rectangle(4.0, 5.0)
    val tri: Figure = Triangle(3.0, 6.0)

    val figures = listOf(rect, tri)
    for (f in figures) {
        println("Area: ${f.calculAire()}")
    }
}
```

---

### 5. Extension Exercise

- Add a `Circle` class extending `Figure`.
- Implement `calculAire()` as `Math.PI * radius * radius`.
- Test it in `main`.

```kotlin
class Circle(val radius: Double) : Figure() {
    override fun calculAire() = Math.PI * radius * radius
}

fun main() {
    val circle: Figure = Circle(3.0)
    println("Circle area: ${circle.calculAire()}")
}
```

---
