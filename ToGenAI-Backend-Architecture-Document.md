# Architecture Document for Generative AI

This document describes the application architecture with a focus on frameworks, code structure, and conventions that are relevant for generating new code within the application framework. It is specifically aimed at assisting a generative AI in understanding the architecture to extend the codebase.

## Contents

1. [Overview](#overview)
2. [Frameworks and Libraries](#frameworks-and-libraries)
   - [FastAPI](#fastapi)
   - [SQLAlchemy](#sqlalchemy)
3. [Application Structure](#application-structure)
   - [Routers](#routers)
   - [Database Models](#database-models)
4. [Code Style and Conventions](#code-style-and-conventions)
5. [Implementation Examples](#implementation-examples)
   - [Create a New Database Model](#create-a-new-database-model)
   - [Create a New Router](#create-a-new-router)
6. [Conclusion](#conclusion)

---

## Overview

The application is a web service built with Python, using **FastAPI** to create API endpoints and **SQLAlchemy** for database management. It is designed to be modular and easy to maintain, with clear conventions for code style and organization.

## Frameworks and Libraries

### FastAPI

- **Usage**: Builds web services and API endpoints.
- **Features**:
  - Asynchronous programming with `async`/`await`.
  - Data validation and serialization using Pydantic.
  - Dependency injection to manage shared resources.

### SQLAlchemy

- **Usage**: Object-Relational Mapping (ORM) for the database.
- **Features**:
  - Declarative models for database tables.
  - Management of database sessions.
  - Supports multiple database types.

## Application Structure

### Routers

- **Description**: Each domain area has its own router file that contains the API endpoints related to that domain.
- **Organization**:
  - Located in the `Services/` directory.
  - Named as `<domain>_router.py`, e.g., `chapter_router.py`.

**Example of a Simple Router**:

```python
from fastapi import APIRouter, Depends, HTTPException
from sqlalchemy.orm import Session
from typing import List
from .database import get_db, Chapter
from pydantic import BaseModel

router = APIRouter()

class ChapterResponse(BaseModel):
    id: str
    title: str
    description: str

    class Config:
        orm_mode = True

@router.get("/chapters", response_model=List[ChapterResponse])
async def get_chapters(db: Session = Depends(get_db)):
    chapters = db.query(Chapter).all()
    return chapters
```

### Database Models

- **Description**: Defined with SQLAlchemy and represent tables in the database.
- **Organization**:
  - Located in `Services/database.py`.
  - Each model is a class that inherits from `Base`.

**Example of a Simple Database Model**:

```python
from sqlalchemy import Column, String
from sqlalchemy.orm import relationship
from .database import Base

class Chapter(Base):
    __tablename__ = 'chapters'
    id = Column(String, primary_key=True)
    title = Column(String)
    description = Column(String)
    # Relationships and additional fields
```

## Code Style and Conventions

- **Type Annotations**: Consistently used for better readability and type checking.
- **Dependency Injection**: Used to manage database sessions and other resources effectively.
- **Exception Handling**: `HTTPException` is used to handle errors in API endpoints.


## Path Management

To manage file paths in a consistent manner and avoid issues with locating resources, we follow these rules:

### Path Handling Rules

- **Rule 1**: Always specify the file path and filename as a comment at the top of every file. This helps avoid misunderstandings between humans and generative AI about file locations.
- **Rule 2**: Use `paths.py` to handle complex paths and avoid hardcoding directory structures.

**paths.py**:

```python
from pathlib import Path

# Root directory for the project (this file is located in the root directory)
ROOT = Path(__file__).parent

# Subdirectories within the project
SERV_DIR = ROOT / "Services"
TEST_DIR = ROOT / "Tests"
DATA_DIR = ROOT / "Data"

# Functions to get dynamic paths for specific files in each directory
def service_file(filename: str) -> Path:
    return SERV_DIR / filename

def test_file(filename: str) -> Path:
    return TEST_DIR / filename

def data_file(filename: str) -> Path:
    return DATA_DIR / filename


## Implementation Examples

### Create a New Database Model

To add a new domain, such as **Customer**, follow these steps:

1. **Define the Model in `database.py`**:

```python
class Customer(Base):
    __tablename__ = 'customers'
    id = Column(String, primary_key=True)
    name = Column(String)
    email = Column(String)
    # Additional fields and relationships
```

2. **Update the Database**:
   - Run a migration tool or use `Base.metadata.create_all(engine)` if in a development environment.

### Create a New Router

1. **Create a New File `customer_router.py` in `Services/`**.

2. **Import Necessary Modules**:

```python
from fastapi import APIRouter, Depends, HTTPException
from sqlalchemy.orm import Session
from typing import List
from .database import get_db, Customer
from pydantic import BaseModel
```

3. **Define Pydantic Models for Input and Output**:

```python
class CustomerCreate(BaseModel):
    name: str
    email: str

class CustomerResponse(BaseModel):
    id: str
    name: str
    email: str

    class Config:
        orm_mode = True
```

4. **Create the Router Instance**:

```python
router = APIRouter()
```

5. **Define API Endpoints**:

```python
@router.post("/", response_model=CustomerResponse)
async def create_customer(customer: CustomerCreate, db: Session = Depends(get_db)):
    db_customer = Customer(id=str(uuid.uuid4()), name=customer.name, email=customer.email)
    db.add(db_customer)
    db.commit()
    db.refresh(db_customer)
    return db_customer

@router.get("/{customer_id}", response_model=CustomerResponse)
async def get_customer(customer_id: str, db: Session = Depends(get_db)):
    customer = db.query(Customer).filter(Customer.id == customer_id).first()
    if not customer:
        raise HTTPException(status_code=404, detail="Customer not found")
    return customer
```

6. **Include the Router in the Main Application (`main.py`)**:

```python
from Services.customer_router import router as customer_router

app.include_router(customer_router, prefix="/customer", tags=["customer"])
```

## Conclusion

By following the above structure and conventions, you can easily add new domain components to the application. This document provides the necessary information for a generative AI to understand how to:

- Define new database models using SQLAlchemy.
- Create new API routers with FastAPI.
- Use Pydantic for data validation and serialization.
- Handle dependencies and exceptions to maintain code quality.

This streamlined document is specifically focused on helping a generative AI understand how to generate and integrate new code seamlessly with the existing application.

