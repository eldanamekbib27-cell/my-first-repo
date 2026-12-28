# Lab 2: SDLC, UML, and Engineering Tools

## SDLC Project Brief

**Project:** Library Management System

**Purpose:** Manage books, members, borrowing, returns, and catalog searches.

**Users:** Librarian and member.

**Functional requirements**

1. A member may search the catalog.
2. A librarian may add a book.
3. A member may borrow an available book.
4. A member may return a borrowed book.

**Non-functional requirements**

1. Searches should return results within three seconds.
2. The system should protect member and authentication data.

**SDLC phases**

Planning, requirements analysis, design, implementation, testing, and maintenance.

## Use Case Diagram

```mermaid
flowchart LR
    Member((Member))
    Librarian((Librarian))
    Search([Search Catalog])
    Borrow([Borrow Book])
    Return([Return Book])
    Add([Add Book])
    Remove([Remove Book])
    Manage([Manage Member Account])
    Member --> Search
    Member --> Borrow
    Member --> Return
    Librarian --> Add
    Librarian --> Remove
    Librarian --> Manage
    Borrow -. include .-> Search
```

## Class Diagram

```mermaid
classDiagram
    class User {
        -integer id
        -string name
        -string email
        +addTask(task) void
        +removeTask(taskId) void
    }
    class Task {
        -integer id
        -string title
        -boolean isCompleted
        +markComplete() void
    }
    User "1" --> "0..*" Task : owns
```

## Login Activity Diagram

```mermaid
flowchart TD
    Start([Start]) --> Enter[Enter credentials]
    Enter --> Validate{Credentials valid?}
    Validate -->|Yes| Dashboard[Open dashboard]
    Validate -->|No| Error[Display error]
    Error --> Enter
    Dashboard --> End([End])
```

## ESLint Exercise

Original code:

```javascript
function sayhello(name){
console.log("hello"+ name)
}
```

Refactored code:

```javascript
function sayHello(name) {
  console.log("Hello, " + name);
}
```
