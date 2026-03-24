# Java + Kotlin OOP Getting Started

This repository is a beginner-friendly learning workspace for practicing **Java** and **Kotlin** fundamentals, then applying them to **Object-Oriented Programming (OOP)** concepts.

## What this project contains

- `basics/java.md`
  - Java and Kotlin language fundamentals:
  - Data types, null handling, operators, type checks, control flow
- `basics/exercise.md`
  - Practice exercises implemented in both Java and Kotlin:
  - Shopping cart, grades map, unique visitors, bank simulation, multiplication table
- `oop/ood-oop.md`
  - OOD/OOP concepts in Java and Kotlin:
  - Classes/objects, inheritance, encapsulation, abstraction, polymorphism
- `oop/exercises.md`
  - OOP practice tasks:
  - `Car`, `Lorry`, `Person`, `Figure`, extension with `Circle`

---

## Setup Java and Kotlin on Linux

There are two common approaches:

- **Recommended (SDKMAN)** for learning/dev machines
- **APT packages** for distro-managed installs

### Option A — SDKMAN (recommended)

1. Install SDKMAN:

```bash
curl -s "https://get.sdkman.io" | bash
source "$HOME/.sdkman/bin/sdkman-init.sh"
```

2. Install Java (LTS, Temurin):

```bash
sdk install java 21.0.6-tem
```

3. Install Kotlin:

```bash
sdk install kotlin
```

4. Verify:

```bash
java -version
javac -version
kotlinc -version
```

### Option B — APT (Ubuntu/Debian)

```bash
sudo apt update
sudo apt install -y openjdk-21-jdk kotlin
```

Verify:

```bash
java -version
javac -version
kotlinc -version
```

---

## Run sample files

### Java

```bash
javac ShoppingCart.java
java ShoppingCart
```

### Kotlin

```bash
kotlinc ShoppingCart.kt -include-runtime -d ShoppingCart.jar
java -jar ShoppingCart.jar
```

---

## Recommended tools

- **IDE:** IntelliJ IDEA Community (best Java/Kotlin support), VS code
- **VS Code extensions:**
  - Extension Pack for Java
  - Kotlin Language

---

## Learning path (suggested)

1. Read fundamentals in `basics/java.md`
2. Solve tasks in `basics/exercise.md`
3. Read OOP theory/examples in `oop/ood-oop.md`
4. Implement OOP tasks in `oop/exercises.md`
