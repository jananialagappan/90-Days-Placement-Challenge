# Java Fundamentals

## 1. What is Java?
Java is a high-level, class-based, object-oriented programming language. Java source code is compiled into bytecode, which can run on a Java Virtual Machine (JVM).

## 2. JDK, JRE and JVM
- **JVM (Java Virtual Machine):** Executes Java bytecode.
- **JRE (Java Runtime Environment):** Provides the JVM and libraries needed to run Java applications.
- **JDK (Java Development Kit):** Includes development tools such as the compiler, along with the runtime components needed to develop Java applications.

Remember: JDK is for developing; JRE provides the runtime environment; JVM executes bytecode.

## 3. Java execution flow
1. Write source code in a `.java` file.
2. The Java compiler (`javac`) compiles it.
3. Bytecode is produced in a `.class` file.
4. The JVM executes the bytecode.

## 4. Variables
A variable is a named memory location used to store a value.

Example:
```java
int age = 21;
String name = "Janani";
double cgpa = 8.44;
```

## 5. Data types

### Primitive data types
- Integer types: `byte`, `short`, `int`, `long`
- Floating-point types: `float`, `double`
- Character type: `char`
- Boolean type: `boolean`

### Non-primitive/reference types
Examples include `String`, arrays and classes.

## 6. Operators
- Arithmetic: `+`, `-`, `*`, `/`, `%`
- Relational: `==`, `!=`, `>`, `<`, `>=`, `<=`
- Logical: `&&`, `||`, `!`
- Assignment: `=`, `+=`, `-=`, etc.
- Unary: `++`, `--`

## 7. Simple Java example
```java
public class Main {
    public static void main(String[] args) {
        int a = 10;
        int b = 20;
        int sum = a + b;

        System.out.println("Sum = " + sum);
    }
}
```

Output:
```text
Sum = 30
```

## 8. Practice
1. Declare an integer variable named `age`.
2. Store your name in a `String`.
3. Find the sum of two integer variables.
4. What is the role of the JVM?
5. Which Java component contains the compiler?

### Answers
1. `int age = 20;` (any valid integer value is acceptable)
2. `String name = "YourName";`
3. Use `int sum = a + b;`
4. It executes Java bytecode.
5. JDK.
