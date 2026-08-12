# Employee Management System

![Architecture diagram](architecture-diagram.svg)

A backend REST API for managing employee records, built with **Java, Spring Boot, MySQL, and Maven**.

## Features
- Full CRUD REST API for employees (`Create`, `Read`, `Update`, `Delete`)
- Filter employees by department
- Input validation (name, department, email format, positive salary)
- Centralized error handling with meaningful HTTP status codes
- Integration tests using an in-memory H2 database

## Tech Stack
- Java 17
- Spring Boot 3.3 (Web, Data JPA, Validation)
- MySQL (production) / H2 (local dev & tests)
- Maven

## Project Structure
```
src/main/java/com/uday/ems/
├── controller/        REST endpoints + global exception handling
├── model/              JPA entity (Employee)
├── repository/         Spring Data JPA repository
└── service/            Business logic

src/test/java/com/uday/ems/
└── EmployeeControllerIntegrationTest.java
```

## Getting Started

### Prerequisites
- JDK 17+
- Maven 3.8+
- MySQL 8+ (or skip this and use the `dev` profile below, which needs nothing installed)

### Run with MySQL
1. Create a database (or let the app create it): the app connects to `ems_db` on `localhost:3306`.
2. Edit `src/main/resources/application.properties` and set your MySQL username/password.
3. Run:
   ```bash
   mvn spring-boot:run
   ```

### Run with in-memory H2 (no MySQL needed)
```bash
mvn spring-boot:run -Dspring-boot.run.profiles=dev
```
H2 console available at `http://localhost:8080/h2-console` (JDBC URL: `jdbc:h2:mem:ems_db`).

### Run tests
```bash
mvn clean test
```

## API Reference

| Method | Endpoint                          | Description                     |
|--------|------------------------------------|----------------------------------|
| GET    | `/api/employees`                  | List all employees              |
| GET    | `/api/employees?department=Sales` | List employees by department    |
| GET    | `/api/employees/{id}`             | Get a single employee           |
| POST   | `/api/employees`                  | Create an employee               |
| PUT    | `/api/employees/{id}`             | Update an employee               |
| DELETE | `/api/employees/{id}`             | Delete an employee               |

### Sample request — create an employee
```bash
curl -X POST http://localhost:8080/api/employees \
  -H "Content-Type: application/json" \
  -d '{
    "name": "Uday Kumar",
    "department": "Engineering",
    "email": "uday@example.com",
    "salary": 55000
  }'
```

### Sample response
```json
{
  "id": 1,
  "name": "Uday Kumar",
  "department": "Engineering",
  "email": "uday@example.com",
  "salary": 55000.0
}
```

### Sample validation error response
```json
{
  "email": "Email must be valid",
  "salary": "Salary must be positive"
}
```

## Notes
- `ddl-auto=update` auto-creates/updates the `employees` table on startup — fine for a portfolio project, not recommended as-is for production (use migrations like Flyway/Liquibase instead).
- Do not commit real database credentials — replace the placeholder in `application.properties` locally and consider using environment variables for production.
