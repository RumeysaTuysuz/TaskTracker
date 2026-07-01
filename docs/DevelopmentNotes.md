Task Tracker Console Application

Case Analysis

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


Requirement Analysis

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


