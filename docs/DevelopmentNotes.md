## Task Tracker Console Application

### Case Analysis

Purpose: develop a simple task tracking application that runs on the console. The application should allow users to manage categories and tasks while storing data permanently in a SQLite database.


Functional Requirements

Category -> Add Category,List Categories
Task -> Add Task,List Task,Mark Task as Completed,Delete Task


Technical Requirements
- Layered Architecture
- Entity Framework Core
- SQLite
- Dependency Injection
- Git commit History
- README Documentation


### Requirement Analysis

fr-1 -> User can add a category.
fr-2 -> User can list categories.
fr-3 -> User can create a task.
fr-4 -> Every task must belong to one category.
fr-5 -> User can list all task.
fr-6 -> User can mark a task as completed.
fr-7 -> User can delete a task.
fr-8 -> All data must be stored in SQLite.


Initial Design Thoughts
Before writing anu code, I identified the main entities that will be required.

Possible Entities: Category, TaskItem

Relationship: One Categpry -> Many TaskItem
This relationship will be implemented using a foreing key.


### Architecture Planning
The application will be developed us,ng a simple layered architecture.
The purpose is to separate responsibilities and make the code easier to maintain and test.

Planned Layers

Presentation Layer
- Console menus
- User interaction

Business Layer
- Business rules
- Application services

Data Access Layer
- Entity Framework Core
- SQLite
- Database operations

Domain Layer
- Entities
- Relationships

## Solution Structure

The solution is organized into four separate projects to achieve a layered architecture.

Projects

### TaskTracker.Console
Responsible for user interaction and console menus.

### TaskTracker.Business
Contains business logic and application services.

### TaskTracker.Data
Handles database operations using Entity Framework Core and SQLite.

### TaskTracker.Domain
Contains the domain entities and relationships.


Domain Design Decisions

Before implementing the entities, the domain model was kept intentionally simple.

The goal is to satisfy the case requirements without adding unnecessary complexity.

## Planned Entities

### Category

Properties:
- Id
- Name

### TaskItem

Properties:
- Id
- Title
- IsCompleted
- CategoryId
- Category

## Relationship

One Category can contain many TaskItems.

Each TaskItem belongs to exactly one Category.

# 7. Project References

Before implementing the code, the dependencies between projects were planned.

The goal is to keep the architecture loosely coupled.

## Planned References

TaskTracker.Console
→ TaskTracker.Business

TaskTracker.Business
→ TaskTracker.Domain

TaskTracker.Data
→ TaskTracker.Domain

TaskTracker.Domain

No project references.

## Reason

The Domain layer should not depend on any other layer.

Other layers depend on the Domain because it contains the core business entities.

# 8. Entity Implementation

Entities were implemented in the Domain layer.

## Category

- Id (Primary Key)
- Name

Represents a task grouping structure.

## TaskItem

- Id
- Title
- IsCompleted
- CategoryId (Foreign Key)
- Category (Navigation Property)

## EF Core Conventions Used

- "Id" is automatically treated as Primary Key
- Foreign Key relationship is inferred via "CategoryId"
- Navigation property enables relational access between entities


# 9. Data Access Planning

The next step is to configure the data access layer.

Entity Framework Core will be used as the ORM.

SQLite will be used as the database provider.

## DbContext

A custom DbContext class will be created.

Its responsibility is to:

- Manage entity sets
- Handle database connections
- Track entity changes
- Execute database operations


## SQLite Provider

Entity Framework Core supports multiple database systems through providers.

For this project, SQLite is selected because:

- Lightweight
- No installation required
- Database is stored in a single file
- Suitable for small console applications

Package:

Microsoft.EntityFrameworkCore.Sqlite


# 11. DbContext

Entity Framework Core requires a class that represents the application's database session.

A custom AppDbContext will be created by inheriting from DbContext.

## Responsibilities

- Expose database tables through DbSet properties.
- Manage entity tracking.
- Execute database operations.
- Handle database connection.


# 13. AppDbContext Implementation

The custom AppDbContext class has been created.

## Constructor

AppDbContext receives DbContextOptions<AppDbContext> through Dependency Injection.

The options object is passed to the base DbContext class.

## DbSets

DbSet<Category> Categories

Represents the Categories table.

DbSet<TaskItem> TaskItems

Represents the TaskItems table.
