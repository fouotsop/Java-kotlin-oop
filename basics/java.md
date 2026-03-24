# ☕ Java Fundamentals Tutorial

## 1 Data Types in Java

Java has two categories: **primitive types** and **reference types**.

```java
// Primitive types
int age = 25;
double pi = 3.14;
boolean isActive = true;

// Reference types (can be null)
String name = "John Doe";
Integer tel = null; // Wrapper class allows null
Double circumference = null;
Boolean isEmpty = null;
```

Collections are part of the Java Collections Framework:

- `List` (ordered collection)
- `Set` (unique elements)
- `Map` (key-value pairs)

---

## 2 Null Handling

Java does not have built-in null-aware operators. Use conditional checks or `Optional`.

```java
String name = null;
String displayName = (name != null) ? name : "Guest";
System.out.println(displayName); // Guest

Integer count = null;
if (count == null) {
    count = 10;
}
System.out.println(count); // 10
```

---

## 3 Arithmetic Operators

```java
int a = 10, b = 3;

System.out.println(a + b); // 13
System.out.println(a - b); // 7
System.out.println(a * b); // 30
System.out.println((double)a / b); // 3.333...
System.out.println(a / b); // 3
System.out.println(a % b); // 1
```

---

## 4 Assignment Operators

```java
int x = 5;
x += 2; // 7
x -= 1; // 6
x *= 3; // 18
x /= 2; // 9
x %= 4; // 1
```

---

## 5 Comparison Operators

```java
System.out.println(10 == 10); // true
System.out.println(10 != 5); // true
System.out.println(5 < 10);  // true
System.out.println(10 <= 10); // true
System.out.println(5 > 3);   // true
System.out.println(3 >= 3);  // true
```

---

## 6 Type Checking

```java
Object value = "Hello";
System.out.println(value instanceof String); // true
System.out.println(!(value instanceof Integer)); // true
```

---

## 7 Conditional (Ternary) Operator

```java
int age = 18;
String result = (age >= 18) ? "Adult" : "Minor";
System.out.println(result); // Adult
```

---

## 8 Control Flow and Loops

```java
for (int i = 0; i < 3; i++) {
    System.out.println(i);
}

int count = 0;
while (count < 2) {
    System.out.println(count);
    count++;
}

int x = 10;
if (x >= 10) {
    System.out.println("High");
} else {
    System.out.println("Low");
}
```

---

# 🌀 Kotlin Fundamentals Tutorial

## 1 Data Types in Kotlin

Kotlin distinguishes between **nullable** and **non-nullable** types.

```kotlin
// Non-nullable
var age: Int = 25
var pi: Double = 3.14
var isActive: Boolean = true

// Nullable
var tel: Int? = null
var name: String? = null
var circumference: Double? = null
var isEmpty: Boolean? = null
```

Collections:

- `List` (ordered)
- `Set` (unique)
- `Map` (key-value)

---

## 2 Null-Aware Operators

Kotlin has built-in null safety.

```kotlin
// Elvis operator (?:)
var name: String? = null
val displayName = name ?: "Guest"
println(displayName) // Guest

// Null-aware assignment
var count: Int? = null
count = count ?: 10
println(count) // 10
```

---

## 3 Arithmetic Operators

```kotlin
val a = 10
val b = 3

println(a + b) // 13
println(a - b) // 7
println(a * b) // 30
println(a / b.toDouble()) // 3.333...
println(a / b) // 3
println(a % b) // 1
```

---

## 4 Assignment Operators

```kotlin
var x = 5
x += 2 // 7
x -= 1 // 6
x *= 3 // 18
x /= 2 // 9
x %= 4 // 1
```

---

## 5 Comparison Operators

```kotlin
println(10 == 10) // true
println(10 != 5) // true
println(5 < 10)  // true
println(10 <= 10) // true
println(5 > 3)   // true
println(3 >= 3)  // true
```

---

## 6 Type Checking

```kotlin
val value: Any = "Hello"
println(value is String) // true
println(value !is Int)   // true
```

---

## 7 Conditional Expressions

Kotlin uses `if` as an expression instead of ternary.

```kotlin
val age = 18
val result = if (age >= 18) "Adult" else "Minor"
println(result) // Adult
```

---

## 8 Null Assertion Operator !!

```kotlin
val name: String? = "Bob"
println(name!!) // Bob

val nullName: String? = null
// println(nullName!!) // Throws NullPointerException
```

---
