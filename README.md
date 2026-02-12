# SpringBoot HelloWorld API with Spring Security

A simple SpringBoot 3.2.0 application with Spring Security authentication.

## Features

- GET `/api/hello` endpoint that returns "Hello World"
- Spring Security authentication using HTTP Basic Auth
- Username: `test`
- Password: `123456`

## Requirements

- Java 17 or higher
- Maven 3.6+

## How to Run

1. Build the project:
```bash
mvn clean package
```

2. Run the application:
```bash
mvn spring-boot:run
```

Or run the JAR file:
```bash
java -jar target/springboot-helloworld-1.0.0.jar
```

The application will start on `http://localhost:8080`

## API Endpoints

### GET /api/hello
Returns "Hello World" string.

**Authentication Required**: Yes (HTTP Basic Auth)

**Example Request:**
```bash
curl -u test:123456 http://localhost:8080/api/hello
```

**Response:**
```
Hello World
```

## Project Structure

```
springboot/
├── src/
│   └── main/
│       ├── java/
│       │   └── com/
│       │       └── example/
│       │           ├── SpringbootHelloworldApplication.java
│       │           ├── config/
│       │           │   └── SecurityConfig.java
│       │           └── controller/
│       │               └── HelloWorldController.java
│       └── resources/
│           └── application.properties
├── pom.xml
└── README.md
```

## Technologies Used

- SpringBoot 3.2.0
- Spring Security
- Maven
- Java 17
