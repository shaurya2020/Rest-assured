# REST Assured API Automation Framework

A Java-based API automation testing project using **REST Assured** to test and validate REST APIs. This project is designed to practice API testing concepts and automate HTTP requests and responses.

## 🚀 Project Overview

This project demonstrates API testing using REST Assured with Java. It focuses on validating API endpoints, response status codes, response bodies, headers, and other important API properties.

## 🛠️ Technologies Used

- Java
- REST Assured
- Maven
- TestNG / JUnit (as configured in the project)
- JSON
- Eclipse IDE

## ✨ Key Features

- API automation testing
- HTTP methods: GET, POST, PUT, PATCH, DELETE
- Status code validation
- Response body validation
- JSON response validation
- Request and response handling
- Maven-based test execution

## 📁 Project Structure

```text
Rest-assured/
├── src/
│   └── test/
│       ├── java/
│       │   └── (API test classes)
│       └── resources/
├── pom.xml
└── README.md
```

*Note: Update this structure according to your actual repository folders and files.*

## ⚙️ Prerequisites

Before running this project, make sure you have:

- Java JDK installed
- Eclipse IDE or another Java IDE
- Maven installed
- Basic knowledge of REST APIs

## 📥 Getting Started

### 1. Clone the repository

```bash
git clone https://github.com/shaurya2020/Rest-assured.git
```

### 2. Open the project

- Open Eclipse IDE.
- Select **File → Import → Existing Maven Projects**.
- Select the cloned project folder.
- Click **Finish**.

### 3. Update Maven dependencies

Right-click the project → **Maven → Update Project**.

### 4. Run the tests

Run your TestNG/JUnit test classes from Eclipse, or execute:

```bash
mvn clean test
```

## 🧪 Example REST Assured Test

```java
import static io.restassured.RestAssured.*;
import static org.hamcrest.Matchers.*;

import org.testng.annotations.Test;

public class ApiTest {

    @Test
    public void verifyApiResponse() {

        given()
            .baseUri("https://reqres.in")

        .when()
            .get("/api/users/2")

        .then()
            .statusCode(200)
            .body("data.id", equalTo(2));
    }
}
```

*This is an illustrative example. It may require adjustments for your REST Assured version and the API's current authentication requirements.*

## 🎯 Learning Objectives

- Understand REST API testing.
- Learn REST Assured syntax.
- Automate API test cases using Java.
- Validate HTTP status codes and JSON responses.
- Understand request and response specifications.

## 👨‍💻 Author

**Ayush Maurya**

GitHub: [shaurya2020](https://github.com/shaurya2020)

Repository: [Rest-assured](https://github.com/shaurya2020/Rest-assured)

---

⭐ If you find this project useful, feel free to explore and improve it!
