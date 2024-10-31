## Frontend Architecture Layers

| Layer          | Responsibility                       | Tools/Technologies           | Location           | Build Guidelines                                                                                                   |
|----------------|-------------------------------------|------------------------------|---------------------|---------------------------------------------------------------------------------------------------------------------|
| UI Components  | Presentation and user interaction   | React, Shadcn UI, Tailwind CSS | `src/components/` | **DO:** <br>- Use functional components<br>- Reuse Shadcn components<br>- Follow Tailwind's core utilities<br>**DON'T:**<br>- Make API calls directly<br>- Use inline styles<br>- Duplicate existing components |
| Context        | Global state management and data sharing | React Context API, TypeScript | `src/context/` | **DO:**<br>- Create one provider per domain<br>- Define clear actions<br>- Use TypeScript interfaces<br>**DON'T:**<br>- Mix business logic<br>- Skip error handling<br>- Nest contexts |
| Services       | API communication and data handling | Fetch API, TypeScript        | `src/services/`    | **DO:**<br>- Implement error handling<br>- Use types from `@/types`<br>- Centralize API URLs<br>**DON'T:**<br>- Manage UI state<br>- Duplicate API logic<br>- Skip error handling |
| Path Management | Filesystem organization            | Frontend: jsconfig.json      | Frontend: `jsconfig.json` | **DO:**<br>- Use absolute imports<br>- Centralize path config<br>- Follow project structure<br>**DON'T:**<br>- Hardcode paths<br>- Mix different path styles |

---

## Backend Architecture Layers

| Layer          | Responsibility                       | Tools/Technologies           | Location           | Build Guidelines                                                                                                   |
|----------------|-------------------------------------|------------------------------|---------------------|---------------------------------------------------------------------------------------------------------------------|
| API Routes     | REST endpoints and routing logic    | FastAPI                      | Backend endpoints  | **DO:**<br>- Use dependency injection<br>- Validate input data<br>- Document with OpenAPI<br>**DON'T:**<br>- Mix database logic<br>- Skip error responses<br>- Hardcode dependencies |
| Models         | ORM definitions and database schema | SQLAlchemy                   | `models/`          | **DO:**<br>- Define relationships<br>- Set up indexes<br>- Use SQLAlchemy types<br>**DON'T:**<br>- Mix in business logic<br>- Skip nullable/defaults<br>- Forget timestamps |
| Database Engine | Database connection and session management | SQLAlchemy Engine, SessionLocal | `database.py`      | **DO:**<br>- Use environment vars<br>- Implement connection pooling<br>- Handle sessions securely<br>**DON'T:**<br>- Hardcode credentials<br>- Skip error handling<br>- Leave connections open |
| Path Management | Filesystem organization            | Backend: pathlib             | Backend: `paths.py` | **DO:**<br>- Use absolute imports<br>- Centralize path config<br>- Follow project structure<br>**DON'T:**<br>- Hardcode paths<br>- Mix different path styles<br>- Skip type hints (Python) |
| Database       | Persistent data storage             | SQLite                       | `Data/instadrive.db` | **DO:**<br>- Follow backup routines<br>- Set up migrations<br>- Handle concurrent access<br>**DON'T:**<br>- Modify DB directly<br>- Skip transactions<br>- Forget security |

