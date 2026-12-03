# 1. Rest API.


## a. What Is a REST API?

A REST API allows a client (browser, website, or application) to
communicate with a server using HTTP requests.

We will use a Student Management example.

## b. REST API Endpoints

  HTTP Method   URL             Purpose
  ------------- --------------- -----------------------
  GET           `/students`     Get all students
  GET           `/students/1`   Get student with ID 1
  POST          `/students`     Add a student
  PUT           `/students/1`   Update student 1
  DELETE        `/students/1`   Delete student 1

## c. How REST API Works

``` text
Client
(Browser / Postman / Java application)
          |
          | HTTP Request
          v
Java REST API Server
          |
          | Read or update data
          v
Data Storage
(ArrayList or Database)
          |
          | Result
          v
Java REST API Server
          |
          | HTTP Response
          v
Client
```

The client sends an HTTP request. The server processes the request and
sends an HTTP response.

# 2. Create Rest API project.

## Step 1: Plain Java --- No Dependencies

### Project structure

``` text
no_dependency_project/
├── src/
│   ├── Main.java
│   └── Student.java
└── out/
```

### `src/Student.java`

``` java
public class Student {

    private int id;
    private String name;
    private int age;

    public Student(int id, String name, int age) {
        this.id = id;
        this.name = name;
        this.age = age;
    }

    public void display() {
        System.out.println("ID: " + id);
        System.out.println("Name: " + name);
        System.out.println("Age: " + age);
    }
}
```

### `src/Main.java`

``` java
public class Main {

    public static void main(String[] args) {

        Student s1 = new Student(1, "Alice", 20);
        Student s2 = new Student(2, "Bob", 22);

        s1.display();
        System.out.println();

        s2.display();
    }
}
```

### Compile

``` bash
javac -d out src/*.java
```

### Run

``` bash
java -cp out Main
```

------------------------------------------------------------------------

## Step 2: Java with Manually Managed JAR Files

**Goal:** Read student data from a JSON file using Jackson. Students
download and manage the JAR files themselves.

### Project structure

``` text
manual_dependency_project/
├── src/
│   ├── Main.java
│   └── Student.java
├── lib/
│   ├── jackson-databind-2.23.0.jar
│   ├── jackson-core-2.23.0.jar
│   └── jackson-annotations-2.23.0.jar
├── out/
└── students.json
```

### Download the JAR files

Visit [Maven Central](https://central.sonatype.com/) and download these
three artifacts. Use the same version for all three:

-   `jackson-databind`
-   `jackson-core`
-   `jackson-annotations`

Put the downloaded JAR files in the `lib` folder.

### `students.json`

``` json
[
    {"id": 1, "name": "Alice", "age": 20},
    {"id": 2, "name": "Bob", "age": 22}
]
```

### `src/Student.java`

``` java
public class Student {

    public int id;
    public String name;
    public int age;

    public Student() {
    }

    public Student(int id, String name, int age) {
        this.id = id;
        this.name = name;
        this.age = age;
    }
}
```

### `src/Main.java`

``` java
import com.fasterxml.jackson.core.type.TypeReference;
import com.fasterxml.jackson.databind.ObjectMapper;

import java.io.File;
import java.util.List;

public class Main {

    public static void main(String[] args) {

        try {
            ObjectMapper mapper = new ObjectMapper();

            List<Student> students = mapper.readValue(
                new File("students.json"),
                new TypeReference<List<Student>>() {}
            );

            for (Student s : students) {
                System.out.println("ID: " + s.id);
                System.out.println("Name: " + s.name);
                System.out.println("Age: " + s.age);
                System.out.println();
            }

        } catch (Exception e) {
            System.out.println(e.getMessage());
        }
    }
}
```

### Compile

``` bash
javac -cp "lib/*" -d out src/*.java
```

### Run

``` bash
java -cp "out:lib/*" Main
```

**point**: The JAR files must be included in the classpath
during both compilation and execution.

------------------------------------------------------------------------

## Step 3: Java with Maven Dependencies

**Goal:** Run the same Jackson program, but let Maven download and
manage the dependencies.

### Project structure

``` text
maven_dependency_project/
├── pom.xml
└── src/
    └── main/
        ├── java/
        │   ├── Main.java
        │   └── Student.java
        └── resources/
            └── students.json
```

### `src/main/java/Student.java`

Use the same `Student.java` from Step 2.

### `src/main/java/Main.java`

Use the same `Main.java` from Step 2, but change:

``` java
new File("students.json")
```

to:

``` java
new File("src/main/resources/students.json")
```

### `src/main/resources/students.json`

Use the same JSON data from Step 2.

### `pom.xml`

``` xml
<project xmlns="http://maven.apache.org/POM/4.0.0"
         xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
         xsi:schemaLocation="http://maven.apache.org/POM/4.0.0
         https://maven.apache.org/xsd/maven-4.0.0.xsd">

    <modelVersion>4.0.0</modelVersion>

    <groupId>edu.school</groupId>
    <artifactId>student-project</artifactId>
    <version>1.0</version>

    <properties>
        <maven.compiler.source>17</maven.compiler.source>
        <maven.compiler.target>17</maven.compiler.target>
        <project.build.sourceEncoding>UTF-8</project.build.sourceEncoding>
    </properties>

    <dependencies>
        <dependency>
            <groupId>com.fasterxml.jackson.core</groupId>
            <artifactId>jackson-databind</artifactId>
            <version>2.23.0</version>
        </dependency>
    </dependencies>

    <build>
        <plugins>
            <plugin>
                <groupId>org.codehaus.mojo</groupId>
                <artifactId>exec-maven-plugin</artifactId>
                <version>3.5.0</version>
            </plugin>
        </plugins>
    </build>
</project>
```

### Build

``` bash
mvn clean compile
```

### Run

``` bash
mvn exec:java -Dexec.mainClass="Main"
```

**point:** Maven downloads Jackson and its required
dependencies. No longer need to download and manage individual
JAR files.

------------------------------------------------------------------------

## Step 4: Java HTTP Server --- No External Dependencies

**Goal:** Create a server that returns student information as plain
text.

### Project structure

``` text
server_no_dependency/
├── src/
│   ├── Main.java
│   └── Student.java
└── out/
```

### `src/Student.java`

``` java
public class Student {

    private int id;
    private String name;
    private int age;

    public Student(int id, String name, int age) {
        this.id = id;
        this.name = name;
        this.age = age;
    }

    @Override
    public String toString() {
        return "ID: " + id +
               ", Name: " + name +
               ", Age: " + age;
    }
}
```

### `src/Main.java`

``` java
import com.sun.net.httpserver.HttpServer;

import java.io.OutputStream;
import java.net.InetSocketAddress;
import java.util.ArrayList;
import java.util.List;

public class Main {

    public static void main(String[] args) throws Exception {

        List<Student> students = new ArrayList<>();

        students.add(new Student(1, "Alice", 20));
        students.add(new Student(2, "Bob", 22));

        HttpServer server = HttpServer.create(
            new InetSocketAddress(8080), 0
        );

        server.createContext("/students", exchange -> {

            StringBuilder response = new StringBuilder();

            for (Student s : students) {
                response.append(s).append("\n");
            }

            byte[] data = response.toString().getBytes("UTF-8");

            exchange.getResponseHeaders().set(
                "Content-Type", "text/plain; charset=UTF-8"
            );

            exchange.sendResponseHeaders(200, data.length);

            try (OutputStream output = exchange.getResponseBody()) {
                output.write(data);
            }
        });

        server.start();

        System.out.println("Server started!");
        System.out.println("http://localhost:8080/students");
    }
}
```

### Compile

``` bash
javac --add-modules jdk.httpserver -d out src/*.java
```

### Run

``` bash
java --add-modules jdk.httpserver -cp out Main
```

Open this URL in a browser:

``` text
http://localhost:8080/students
```

Expected response:

``` text
ID: 1, Name: Alice, Age: 20
ID: 2, Name: Bob, Age: 22
```

**point:** Java has a basic HTTP server API in the JDK. No
external library or Spring Boot is needed.

------------------------------------------------------------------------

## Step 5: Java HTTP Server with Jackson

**Goal:** Return student information as JSON instead of plain text.

### Project structure

``` text
server_with_dependency/
├── src/
│   ├── Main.java
│   └── Student.java
├── lib/
│   ├── jackson-databind-2.23.0.jar
│   ├── jackson-core-2.23.0.jar
│   └── jackson-annotations-2.23.0.jar
└── out/
```

Use the same three Jackson JAR files from Step 2.

### `src/Student.java`

``` java
public class Student {

    public int id;
    public String name;
    public int age;

    public Student() {
    }

    public Student(int id, String name, int age) {
        this.id = id;
        this.name = name;
        this.age = age;
    }
}
```

### `src/Main.java`

``` java
import com.fasterxml.jackson.databind.ObjectMapper;
import com.sun.net.httpserver.HttpServer;

import java.io.OutputStream;
import java.net.InetSocketAddress;
import java.util.ArrayList;
import java.util.List;

public class Main {

    public static void main(String[] args) throws Exception {

        ObjectMapper mapper = new ObjectMapper();

        List<Student> students = new ArrayList<>();

        students.add(new Student(1, "Alice", 20));
        students.add(new Student(2, "Bob", 22));

        HttpServer server = HttpServer.create(
            new InetSocketAddress(8080), 0
        );

        server.createContext("/students", exchange -> {

            byte[] data = mapper.writeValueAsBytes(students);

            exchange.getResponseHeaders().set(
                "Content-Type", "application/json; charset=UTF-8"
            );

            exchange.sendResponseHeaders(200, data.length);

            try (OutputStream output = exchange.getResponseBody()) {
                output.write(data);
            }
        });

        server.start();

        System.out.println("Server started!");
        System.out.println("http://localhost:8080/students");
    }
}
```

### Compile

``` bash
javac --add-modules jdk.httpserver -cp "lib/*" -d out src/*.java
```

### Run

``` bash
java --add-modules jdk.httpserver -cp "out:lib/*" Main
```

Open:

``` text
http://localhost:8080/students
```

Expected response:

``` json
[
    {"id":1,"name":"Alice","age":20},
    {"id":2,"name":"Bob","age":22}
]
```

**point:** Jackson converts Java objects into JSON. The HTTP
server sends that JSON to the client.

------------------------------------------------------------------------

## Step 6: Spring Boot with Maven

**Goal:** Create the same student API using Spring Boot.

### Create the project

Visit [Spring Initializr](https://start.spring.io/).

Select:

-   Project: Maven
-   Language: Java
-   Packaging: Jar
-   Java: 17 (or a supported version)
-   Dependency: Spring Web

Generate and download the project.

### Project structure

``` text
springboot_student_project/
├── pom.xml
└── src/
    └── main/
        ├── java/
        │   └── edu/
        │       └── school/
        │           ├── Main.java
        │           ├── Student.java
        │           └── StudentController.java
        └── resources/
            └── application.properties
```

### `Student.java`

``` java
package edu.school;

public class Student {

    private int id;
    private String name;
    private int age;

    public Student(int id, String name, int age) {
        this.id = id;
        this.name = name;
        this.age = age;
    }

    public int getId() {
        return id;
    }

    public String getName() {
        return name;
    }

    public int getAge() {
        return age;
    }
}
```

### `StudentController.java`

``` java
package edu.school;

import org.springframework.web.bind.annotation.GetMapping;
import org.springframework.web.bind.annotation.RestController;

import java.util.ArrayList;
import java.util.List;

@RestController
public class StudentController {

    @GetMapping("/students")
    public List<Student> getStudents() {

        List<Student> students = new ArrayList<>();

        students.add(new Student(1, "Alice", 20));
        students.add(new Student(2, "Bob", 22));

        return students;
    }
}
```

### `Main.java`

``` java
package edu.school;

import org.springframework.boot.SpringApplication;
import org.springframework.boot.autoconfigure.SpringBootApplication;

@SpringBootApplication
public class Main {

    public static void main(String[] args) {
        SpringApplication.run(Main.class, args);
    }
}
```

### Run

``` bash
mvn spring-boot:run
```

Open:

``` text
http://localhost:8080/students
```

Expected response:

``` json
[
    {"id":1,"name":"Alice","age":20},
    {"id":2,"name":"Bob","age":22}
]
```

**point:**

-   `@SpringBootApplication` starts the application.
-   `@RestController` creates a REST controller.
-   `@GetMapping` handles GET requests.
-   Spring Boot converts returned Java objects into JSON.

------------------------------------------------------------------------

