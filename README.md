# QuizMaster — JavaFX Quiz Application

A full-featured, professional quiz application built with **Java 17**, **JavaFX 21**, **FXML**, **MVC architecture**, and **MySQL**.

---

## Table of Contents

1. [Project Structure](#project-structure)
2. [Prerequisites](#prerequisites)
3. [Database Setup](#database-setup)
4. [Running in IntelliJ IDEA](#running-in-intellij-idea)
5. [Running via Maven CLI](#running-via-maven-cli)
6. [How to Change the Quiz Timer](#how-to-change-the-quiz-timer)
7. [How to Add or Edit Questions](#how-to-add-or-edit-questions)
8. [Architecture Overview](#architecture-overview)
9. [Troubleshoot6ing](#troubleshooting)

---

## Project Structure

```
QuizApp/
├── pom.xml                                     Maven build file
├── sql/
│   └── schema.sql                              Database schema + sample questions
├── README.md
└── src/
    └── main/
        ├── java/
        │   ├── module-info.java
        │   └── com/quizapp/
        │       ├── MainApp.java                Entry point
        │       ├── controller/
        │       │   ├── LoginController.java
        │       │   ├── RegisterController.java
        │       │   ├── QuizController.java     ← Timer logic lives here
        │       │   └── ResultController.java
        │       ├── model/
        │       │   ├── User.java
        │       │   ├── Question.java
        │       │   └── QuizResult.java
        │       ├── database/
        │       │   ├── DatabaseConnection.java ← DB credentials here
        │       │   ├── UserDAO.java
        │       │   ├── QuestionDAO.java
        │       │   └── QuizResultDAO.java
        │       └── util/
        │           ├── PasswordUtil.java
        │           ├── ValidationUtil.java
        │           └── SceneManager.java
        └── resources/
            └── com/quizapp/
                ├── fxml/
                │   ├── Login.fxml
                │   ├── Register.fxml
                │   ├── Quiz.fxml
                │   └── Result.fxml
                └── css/
                    └── styles.css
```

---

## Prerequisites

| Tool | Version | Download |
|------|---------|----------|
| JDK  | 17 or 21 | https://adoptium.net |
| JavaFX SDK | 21.0.1 | https://gluonhq.com/products/javafx/ |
| MySQL | 8.0+ | https://dev.mysql.com/downloads/mysql/ |
| Maven | 3.8+ | https://maven.apache.org/download.cgi |
| IntelliJ IDEA | 2023+ | https://www.jetbrains.com/idea/ |

---

## Database Setup

### 1. Create the database and tables

```bash
mysql -u root -p < sql/schema.sql
```

Or paste the contents of `sql/schema.sql` into MySQL Workbench and run it.

This creates:
- `quiz_app` database
- `users` table
- `questions` table (with 10 sample questions)
- `quiz_results` table

### 2. Configure credentials

Open `src/main/java/com/quizapp/database/DatabaseConnection.java` and update:

```java
private static final String DB_HOST     = "localhost";    // your MySQL host
private static final String DB_PORT     = "3306";         // your MySQL port
private static final String DB_USER     = "root";         // your MySQL username
private static final String DB_PASSWORD = "your_password";// your MySQL password
```

---

## Running in IntelliJ IDEA

1. **Open the project**: `File → Open` → select the `QuizApp` folder (IntelliJ detects the `pom.xml`).

2. **Import Maven dependencies**: IntelliJ should prompt automatically. If not, right-click `pom.xml` → *Maven → Reload Project*.

3. **Configure the Run Configuration**:
   - Go to `Run → Edit Configurations → + → Application`
   - **Main class**: `com.quizapp.MainApp`
   - **VM options** (required for JavaFX):
     ```
     --module-path /path/to/javafx-sdk-21/lib --add-modules javafx.controls,javafx.fxml
     ```
     Replace `/path/to/javafx-sdk-21` with your actual JavaFX SDK path.

4. **Run** the `MainApp` configuration.

### Alternative — Maven run (no SDK path needed):

```bash
mvn javafx:run
```

---

## Running via Maven CLI

```bash
cd QuizApp
mvn clean install
mvn javafx:run
```

---

## How to Change the Quiz Timer

Open `src/main/java/com/quizapp/controller/QuizController.java`

Find this constant near the top of the class:

```java
private static final int QUIZ_DURATION_SECONDS = 600;   // ← change this value
```

| Value | Duration |
|-------|----------|
| `300`  | 5 minutes |
| `600`  | **10 minutes** (default) |
| `900`  | 15 minutes |
| `1200` | 20 minutes |
| `1800` | 30 minutes |

Change the number and recompile. No other code needs to be modified.

---

## How to Add or Edit Questions

Questions are stored in the `questions` table in MySQL. **No code changes required** — just run SQL.

### Add a new question

```sql
USE quiz_app;

INSERT INTO questions (question_text, option1, option2, option3, correct_option, category)
VALUES (
    'What does JVM stand for?',
    'Java Virtual Machine',
    'Java Verified Module',
    'Joint Variable Manager',
    1,              -- correct_option: 1 = option1, 2 = option2, 3 = option3
    'Java'          -- category label (optional, for display)
);
```

### Edit an existing question

```sql
UPDATE questions
SET question_text = 'Updated question text here',
    option1 = 'New option A',
    correct_option = 2
WHERE id = 5;
```

### Delete a question

```sql
DELETE FROM questions WHERE id = 5;
```

### View all questions

```sql
SELECT id, category, LEFT(question_text, 60) AS question FROM questions;
```

---

## Architecture Overview

```
View (FXML)  ←→  Controller  ←→  DAO  ←→  MySQL
                      ↕
                    Model
```

| Layer | Files | Responsibility |
|-------|-------|----------------|
| **Model** | `User`, `Question`, `QuizResult` | Data structures |
| **View** | `*.fxml`, `styles.css` | UI layout & styling |
| **Controller** | `*Controller.java` | UI logic, input handling |
| **DAO** | `*DAO.java` | All SQL queries |
| **Util** | `PasswordUtil`, `ValidationUtil`, `SceneManager` | Shared helpers |

---

## Troubleshooting

| Problem | Solution |
|---------|----------|
| `ClassNotFoundException: com.mysql.cj.jdbc.Driver` | Add `mysql-connector-j` to Maven / classpath |
| `Communications link failure` | Check MySQL is running; verify host/port in `DatabaseConnection.java` |
| `Access denied for user` | Check DB_USER and DB_PASSWORD in `DatabaseConnection.java` |
| Blank window / no UI | Verify JavaFX `--module-path` VM option points to the right SDK |
| `No questions found` | Run `sql/schema.sql` to populate the `questions` table |
| Password not matching | Ensure you're using the same hash method (SHA-256 via `PasswordUtil`) |

---

## Security Notes

- Passwords are hashed with **SHA-256** before storage. For a production system, consider upgrading to **BCrypt** or **Argon2**.
- PreparedStatements are used throughout to prevent SQL injection.
- Input validation runs on both the client side (Java) and database constraints.
