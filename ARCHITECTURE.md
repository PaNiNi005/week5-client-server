# Architecture Diagram

## High-Level Architecture

### Client
- Browser
- HTML / CSS / JavaScript

⬇️ HTTP Requests

### Presentation Layer (Controllers)
- Input Validation
- Response Formatting
- HTTP Error Handling

⬇️

### Business Logic Layer (Services)
- Business Rules
- Validation Logic
- Orchestration

⬇️

### Data Access Layer (Repositories)
- CRUD Operations
- Query Execution
- Data Mapping

⬇️

### Database
- SQLite

---

## Data Flow Example: Create Task

1. Client sends `POST /api/tasks`
2. `TaskController.createTask()`
   - Validates HTTP request
   - Extracts request data
3. `TaskService.createTask(data)`
   - Validates business rules
   - Applies business logic
4. `TaskRepository.create(task)`
   - Executes SQL INSERT
   - Returns created task
5. Response flows back  
   Repository → Service → Controller → Client
