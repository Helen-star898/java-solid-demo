# SOLID Principles Demo (Java)

A small Java console program that shows how the five SOLID design principles are applied to a simple to-do list.

**Student:** Helen (202384014063)

## Quick Start

Requires Java 17 or newer.

```bash
javac -d out src/solid/*.java
java -cp out solid.Main
```

On Windows you can also double-click `run.bat`.

## Project Structure

```
src/solid/
├── Task.java                     # Data of one task
├── TaskStorage.java              # Interface for saving / loading
├── MemoryTaskStorage.java        # Concrete storage (in memory)
├── TaskList.java                 # Business logic: add / complete / remove
├── TaskRepository.java           # Abstract base for rendering
├── PlainTaskRepository.java      # Numbered plain list
├── CountdownTaskRepository.java  # List with a remaining-count header
└── Main.java                     # Demo entry point
```

## The Five SOLID Principles

### S - Single Responsibility Principle

One class, one reason to change. `Task` holds data, `TaskList` manages the collection, `TaskRepository` decides display, `TaskStorage` saves and loads.

### O - Open/Closed Principle

`TaskRepository` is abstract; `CountdownTaskRepository` was added without editing any existing class.

### L - Liskov Substitution Principle

`Main.print(TaskRepository repository)` accepts any repository and never checks the subclass.

### I - Interface Segregation Principle

`TaskStorage` exposes only `save` and `load`.

### D - Dependency Inversion Principle

`TaskList` takes the `TaskStorage` interface; `Main` injects `MemoryTaskStorage`.
