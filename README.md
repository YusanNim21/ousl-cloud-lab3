# Student Management Application (Localhost Setup)

A simplified Spring Boot RESTful application communicating with PostgreSQL, ready for local execution and testing.

---

## 1. Project Structure

- `model/Student.java`: Entity representing student records with fields (`id`, `registrationNumber`, `firstName`, `lastName`, `email`, `course`, `gpa`).
- `repository/StudentRepository.java`: Spring Data JPA repository for database access.
- `controller/StudentController.java`: REST controller providing full CRUD endpoints directly on `/students`.
- `application.yaml`: Configuration pointing to localhost PostgreSQL by default (`localhost:5432/studentdb`).
- `compose.yaml`: Docker Compose file to start a local PostgreSQL container with one command.

---

## 2. Step 1: Start PostgreSQL on Localhost

If you have Docker installed, run:
```bash
docker compose up -d
```
This spins up PostgreSQL on port `5432` with:
- **Database**: `studentdb`
- **Username**: `postgres`
- **Password**: `postgrespassword`

*(If you already have PostgreSQL installed directly on your PC, make sure a database named `studentdb` exists with user `postgres` and password `postgrespassword`, or adjust them in `src/main/resources/application.yaml`).*

---

## 3. Step 2: Run the Spring Boot Application

From the project directory:

### Option A: Using Maven Wrapper (Terminal)
```bash
.\mvnw.cmd spring-boot:run
```
*(On Mac/Linux: `./mvnw spring-boot:run`)*

### Option B: From your IDE (VS Code / IntelliJ)
Open `LabPracticalApplication.java` and click **Run**.

The application will start on port `8080`.

---

## 4. Step 3: Test on Localhost

### 4.1 Verify Actuator Health
```bash
curl http://localhost:8080/actuator/health
```
**Expected response:**
```json
{
  "status": "UP",
  "components": {
    "db": {
      "status": "UP"
    }
  }
}
```

### 4.2 Create a Student (POST)
```bash
curl -X POST http://localhost:8080/students \
  -H "Content-Type: application/json" \
  -d '{
    "registrationNumber": "SE/2026/001",
    "firstName": "Kasun",
    "lastName": "Perera",
    "email": "kasun@example.com",
    "course": "Software Engineering",
    "gpa": 3.85
  }'
```

### 4.3 Retrieve All Students (GET)
```bash
curl http://localhost:8080/students
```

### 4.4 Retrieve Student by ID (GET)
```bash
curl http://localhost:8080/students/1
```

### 4.5 Update Student (PUT)
```bash
curl -X PUT http://localhost:8080/students/1 \
  -H "Content-Type: application/json" \
  -d '{
    "registrationNumber": "SE/2026/001",
    "firstName": "Kasun",
    "lastName": "Perera",
    "email": "kasun.updated@example.com",
    "course": "Cloud Computing",
    "gpa": 3.90
  }'
```

### 4.6 Delete Student (DELETE)
```bash
curl -X DELETE http://localhost:8080/students/1
```
