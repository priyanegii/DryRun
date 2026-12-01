# DryRun

**See It. Trace It. Understand It.**

DryRun is an interactive programming learning platform made to help students learn coding in an easy and practical way. It covers programming basics, conditional statements, loops, functions, OOP, data structures, algorithms and many other concepts.

Students can understand topics through visualizations, write and run code in different programming languages, solve coding problems and check their progress.

> **Status:** In Development | College Project

---

## Table of Contents

1. Overview
2. Features
3. Learning Topics
4. Supported Programming Languages
5. Screenshots
6. How It Works
7. Project Architecture
8. Technology Stack
9. Project Structure
10. Database Design
11. API Overview
12. Getting Started
13. Roadmap
14. Contributing
15. License
16. Author

---

## 1. Overview

Learning programming is not just about reading code or remembering syntax. Students also need to understand how a program works and what happens when it runs.

DryRun aims to make this process easier by bringing learning, coding and practice together in one place.

With DryRun, students can:

- Learn different programming concepts through simple explanations.
- Watch how code and algorithms work through visualizations.
- Write and execute programs in different languages.
- Practise coding questions based on different topics.
- Find mistakes and understand errors in their code.
- Track their learning progress.

The main aim is to help students understand programming instead of just memorizing code.

## 2. Features

### Learning Section
- Simple explanations of programming concepts.
- Topic-wise lessons for beginners and advanced learners.
- Examples for better understanding.
- Visual explanations of important concepts.
- Practice questions linked to each topic.

### Interactive Visualizer
- Step-by-step code execution.
- Visual representation of variables and their values.
- Play, pause, next, previous and restart controls.
- Speed control for animations.
- Highlighting of the current code line.
- Simple explanations of each execution step.
- Visualizations for loops, conditions, functions, arrays, data structures and algorithms.

### Coding Playground
- Write and run code in different programming languages.
- Code editor with syntax highlighting.
- Input and output section.
- Display compilation errors and runtime errors.
- Test programs with custom inputs.
- Edit and run code whenever needed.

### Practice Section
- Topic-wise coding questions.
- Different difficulty levels.
- Sample input and output.
- Automatic checking of submitted answers.
- Hidden test cases for evaluation.
- Submission history.

### Debugging Practice
- Understand common programming errors.
- Find mistakes in sample programs.
- Practise correcting code.
- Learn how to improve program logic.

### User Progress
- Track completed topics.
- View solved coding questions.
- Check performance in different topics.
- View learning history.
- Daily learning activity and achievements.

### Admin Section
- Add and update learning topics.
- Manage coding questions.
- Add test cases and solutions.
- Manage users and learning content.

## 3. Learning Topics

DryRun aims to cover programming from the basics to advanced concepts.

| Category | Topics |
|---|---|
| Programming Basics | Variables, data types, operators and input/output |
| Control Statements | If-else, switch and nested conditions |
| Loops | For, while, do-while and nested loops |
| Functions | Function creation, parameters, return values and recursion |
| Arrays and Strings | One-dimensional arrays, multidimensional arrays and string operations |
| OOP | Classes, objects, inheritance, polymorphism and encapsulation |
| Pointers and Memory | Pointers, references and memory concepts |
| Data Structures | Linked lists, stacks, queues, trees, graphs and hashing |
| Algorithms | Searching, sorting, recursion, greedy methods and dynamic programming |
| Problem Solving | Logic building, debugging and coding challenges |

More topics can be added as the project grows.

## 4. Supported Programming Languages

The initial plan is to support these programming languages:

- C
- C++
- Java
- Python
- JavaScript
- C#

Each language will have its own compiler or runtime setup. Students will be able to select a language, write code and execute it through the coding playground.

More languages may be added in future versions.

## 5. Screenshots

Screenshots will be added here once the first working version of the platform is ready.

| Learning Section | Coding Playground |
|---|---|
| Add screenshot here | Add screenshot here |

| Visualizer | Progress Dashboard |
|---|---|
| Add screenshot here | Add screenshot here |

## 6. How It Works

DryRun connects learning with practical coding.

For example, when a student learns about a conditional statement:

1. The student opens the topic and reads its explanation.
2. The platform shows an example program.
3. The student starts the visualization.
4. The current code line and variable values are shown.
5. The student can move forward or backward to understand each step.
6. The student writes their own program in the coding playground.
7. The program is executed and the output is displayed.
8. The student can solve related questions to test their understanding.

The same idea will be used for other programming topics, data structures and algorithms.

## 7. Project Architecture

DryRun will have a frontend, backend, database and separate code execution system.

```text
                 DRYRUN
                    |
             Frontend
          HTML, CSS, JavaScript
                    |
                 Backend
              Java + Spring Boot
                    |
       -----------------------------
       |             |             |
    Learning     Visualization   User System
     Module        Module        & Progress
       |             |             |
       -----------------------------
                    |
             Coding System
                    |
          Code Execution Engine
                    |
       -----------------------------
       |      |      |      |       |
       C     C++   Java  Python   Other
       -----------------------------
                    |
              MySQL Database
```

The frontend will handle the pages and user interaction. The backend will manage learning content, users, progress and code submissions. The code execution system will handle programs written in different languages.

## 8. Technology Stack

| Part | Technology |
|---|---|
| Frontend | HTML, CSS, JavaScript |
| Backend | Java, Spring Boot |
| Database | MySQL |
| Database Connectivity | Spring Data JPA / Hibernate |
| Code Editor | Monaco Editor or CodeMirror |
| Code Execution | Language-specific compilers and runtimes |
| Execution Isolation | Docker-based sandbox |
| API Communication | REST APIs |
| Build Tool | Maven |
| Testing | JUnit |

*The final technologies may change as development continues.*

## 9. Project Structure

The following is the planned folder structure. It may change as more features are added.

```text
DryRun/
|
|-- backend/
|   |-- src/main/java/com/dryrun/
|   |   |-- controller/
|   |   |-- service/
|   |   |-- model/
|   |   |-- repository/
|   |   |-- learning/
|   |   |-- visualization/
|   |   |-- judge/
|   |   |-- progress/
|   |   |-- security/
|   |
|   |-- src/main/resources/
|   |-- src/test/
|   |-- pom.xml
|
|-- frontend/
|   |-- css/
|   |-- js/
|   |-- images/
|   |-- pages/
|
|-- judge-worker/
|   |-- language-runners/
|
|-- database/
|   |-- schema.sql
|
|-- documentation/
|   |-- diagrams/
|   |-- screenshots/
|
|-- README.md
|-- .gitignore
```

## 10. Database Design

Some of the main database tables planned for DryRun are:

| Table | Purpose |
|---|---|
| users | Stores user details |
| topics | Stores programming topics |
| lessons | Stores lesson content |
| examples | Stores example programs |
| problems | Stores coding questions |
| test_cases | Stores test cases for questions |
| submissions | Stores submitted code and results |
| progress | Stores user learning progress |
| achievements | Stores user achievements |

The database may be updated as new features are added.

## 11. API Overview

These are some planned API endpoints. They may change during development.

| Method | Endpoint | Purpose |
|---|---|---|
| POST | /api/auth/register | Create an account |
| POST | /api/auth/login | User login |
| GET | /api/topics | Get all learning topics |
| GET | /api/topics/{id} | Get topic details |
| GET | /api/lessons/{id} | Get lesson content |
| GET | /api/languages | Get supported languages |
| POST | /api/execute | Run a program |
| GET | /api/problems | Get coding questions |
| POST | /api/submissions | Submit code for evaluation |
| GET | /api/progress | Get user progress |

## 12. Getting Started

### Requirements

Before running the project, the following tools will be needed:

- Java Development Kit (JDK)
- Maven
- MySQL
- Git
- A modern web browser
- Required compilers and runtimes for supported languages

### Installation

```bash
# Clone the repository
git clone https://github.com/priyanegii/dryrun.git

# Open the project folder
cd dryrun
```

The remaining setup steps, including database configuration and running the frontend and backend, will be added once the initial version is ready.

## 13. Roadmap

### Phase 1: Project Setup
- [ ] Create the basic project structure.
- [ ] Set up frontend and backend.
- [ ] Connect the database.
- [ ] Create user registration and login.

### Phase 2: Learning Section
- [ ] Add programming fundamentals.
- [ ] Add conditional statements and loops.
- [ ] Add functions and recursion.
- [ ] Add arrays, strings and OOP concepts.
- [ ] Add topic-wise explanations and examples.

### Phase 3: Visualization
- [ ] Create the step-by-step visualization system.
- [ ] Add variable tracking.
- [ ] Add loop and conditional visualizations.
- [ ] Add function and recursion visualizations.
- [ ] Add data structure and algorithm visualizations.

### Phase 4: Coding Playground
- [ ] Create the code editor.
- [ ] Add C and C++ support.
- [ ] Add Java and Python support.
- [ ] Add JavaScript and C# support.
- [ ] Add input and output handling.

### Phase 5: Practice and Evaluation
- [ ] Add coding questions.
- [ ] Add different difficulty levels.
- [ ] Add automatic code evaluation.
- [ ] Add test cases and submission history.
- [ ] Add debugging practice.

### Phase 6: Final Features
- [ ] Add progress tracking.
- [ ] Add user dashboard.
- [ ] Add admin panel.
- [ ] Test all major features.
- [ ] Improve the design and user experience.

## 14. Contributing

This is a college project, and suggestions and improvements are welcome.

If you want to contribute:

1. Fork the repository.
2. Create a new branch for your changes.
3. Make your changes.
4. Commit and push your work.
5. Open a Pull Request.

## 15. License

A license will be added after deciding how the project source code will be shared.

## 16. Author

**Priya Negi**

B.Tech Computer Science and Engineering  
Graphic Era (Deemed to be University), Dehradun

GitHub: [@priyanegii](https://github.com/priyanegii)

---

**DryRun – See It. Trace It. Understand It.**
