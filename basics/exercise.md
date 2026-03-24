# Exercises : Provide code for the various systems in both Java and Kotlin

### 1. Shopping Cart System

- Create a `List<String>` representing items in a shopping cart.
- Add items like `"Apple"`, `"Banana"`, `"Milk"`.
- Use a loop to print each item with its index.
- If the cart contains `"Milk"`, print `"Don't forget to refrigerate!"`.

---

### 2. Student Grades Map

- Use a `Map<String, Integer>` to store student names and their grades.
- Add entries: `"Alice" → 85`, `"Bob" → 72`, `"Charlie" → 90`.
- Loop through the map and print `"Pass"` if grade ≥ 75, otherwise `"Fail"`.

---

### 3. Unique Visitors Tracking

- Create a `Set<String>` to store website visitor usernames.
- Add `"user1"`, `"user2"`, `"user1"`.
- Print the set to show duplicates are removed.
- Use a condition: if `"admin"` is not in the set, add it.

---

### 4. Bank Account Simulation

- Start with a balance of 1000.
- Use a loop to simulate 5 transactions (deposit or withdraw).
- Print the balance after each transaction.
- If balance < 0, print `"Overdraft!"`.

---

### 5. Multiplication Table

- Ask the user for a number (e.g., 5).
- Use a `for` loop to print its multiplication table up to 10.

---

### Example

Here’s how you can implement the **Shopping Cart System** in both **Java** and **Kotlin**, each inside a proper main entry point (`main` class in Java, `main` function in Kotlin). You can copy these into `.java` and `.kt` files to run them directly.

---

## ☕ Java Version (`ShoppingCart.java`)

```java
import java.util.*;

public class ShoppingCart {
    public static void main(String[] args) {
        // Create a shopping cart list
        List<String> cart = new ArrayList<>();
        cart.add("Apple");
        cart.add("Banana");
        cart.add("Milk");

        // Print items with their index
        for (int i = 0; i < cart.size(); i++) {
            System.out.println("Item " + i + ": " + cart.get(i));
        }

        // Check if cart contains Milk
        if (cart.contains("Milk")) {
            System.out.println("Don't forget to refrigerate!");
        }
    }
}
```

### How to run:

1. Save as `ShoppingCart.java`.
2. Compile: `javac ShoppingCart.java`.
3. Run: `java ShoppingCart`.

---

## 🌀 Kotlin Version (`ShoppingCart.kt`)

```kotlin
fun main() {
    // Create a shopping cart list
    val cart = mutableListOf("Apple", "Banana", "Milk")

    // Print items with their index
    for ((index, item) in cart.withIndex()) {
        println("Item $index: $item")
    }

    // Check if cart contains Milk
    if ("Milk" in cart) {
        println("Don't forget to refrigerate!")
    }
}
```

### How to run:

1. Save as `ShoppingCart.kt`.
2. Compile: `kotlinc ShoppingCart.kt -include-runtime -d ShoppingCart.jar`.
3. Run: `java -jar ShoppingCart.jar`.

### Alternatively, you can run .java and .kt files automaticaly by clicking on the run button on you IDE

---
