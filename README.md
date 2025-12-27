# Todo CLI Application

A command-line interface application for managing todo tasks.

## Features

- Add new tasks with titles and optional descriptions
- List all tasks with their status
- Update existing tasks (title and/or description)
- Delete tasks
- Mark tasks as complete/incomplete
- Interactive command-line interface

## How to Run

1. Navigate to the project directory:
   ```bash
   cd C:\Todo_In_Memory_python\todo-app
   ```

2. Run the application:
   ```bash
   python run_todo.py
   ```

## Usage

Once the application is running, you'll see a prompt:

```
todo>
```

Type `help` to see available commands:

- `add "title" ["description"]` - Add a new task
- `list` - List all tasks
- `update id ["title"] ["desc"]` - Update a task
- `delete id` - Delete a task
- `complete id` - Mark task as complete
- `incomplete id` - Mark task as incomplete
- `help` - Show this help message
- `exit` - Exit the application

## Example Session

```
todo> add "Buy groceries" "Get milk, bread, and eggs"
Task added with ID: 1

todo> add "Finish report"
Task added with ID: 2

todo> list
ID   Title           Description              Status
--------------------------------------------------
1    Buy groceries   Get milk, bread, and ... PENDING
2    Finish report                        PENDING

todo> complete 1
Task 1 marked as complete

todo> list
ID   Title           Description              Status
---------------------------------------------------
1    Buy groceries   Get milk, bread, and ... COMPLETED
2    Finish report                        PENDING

todo> exit
Goodbye!
```

## Architecture

The application follows a clean architecture pattern with three layers:

- **Models**: Define data structures (Task)
- **Repository**: Handle data persistence (InMemoryRepository)
- **Service**: Business logic (TodoService)
- **CLI**: User interface (TodoCLI)