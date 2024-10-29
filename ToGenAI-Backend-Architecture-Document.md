# Architecture Document for Generative AI

## Table of Contents

1. [Overview](#overview)
2. [Path Management](#path-management)
   - [Rules](#rules)
3. [Database Environment](#database-environment)
4. [Frameworks and Libraries](#frameworks-and-libraries)
   - [FastAPI](#fastapi)
   - [SQLAlchemy](#sqlalchemy)
5. [Application Structure](#application-structure)
   - [Routers](#routers)
   - [Database Models](#database-models)
6. [Code Style and Conventions](#code-style-and-conventions)
7. [Implementation Examples](#implementation-examples)
   - [Create a New Database Model](#create-a-new-database-model)
   - [Create a New Router](#create-a-new-router)

## Overview

The application is a web service built with Python, using **FastAPI** to create API endpoints and **SQLAlchemy** for database management. It is designed to be modular and easy to maintain, with clear conventions for code style and organization.

## Path Management

### Rules

1. Add the file path and filename as a comment at the top of every file.
2. Use `paths.py` to manage paths dynamically and avoid hardcoding.

**paths.py**:

```python
# paths.py
from pathlib import Path

ROOT = Path(__file__).parent

SERV_DIR = ROOT / "Services"
TEST_DIR = ROOT / "Tests"
DATA_DIR = ROOT / "Data"

def service_file(filename: str) -> Path:
    return SERV_DIR / filename

def test_file(filename: str) -> Path:
    return TEST_DIR / filename

def data_file(filename: str) -> Path:
    return DATA_DIR / filename
```

## Database Environment

Load DATABASE_URL from .env/secrets, exit if missing. For SQLite DBs, ensure correct directory path:

```python
DATABASE_URL = os.getenv('DATABASE_URL')  # Add to .env or secrets
if not DATABASE_URL: sys.exit("Error: Set DATABASE_URL in .env")
if DATABASE_URL.startswith('sqlite:///'): DATABASE_URL = f'sqlite:///{DATA_DIR/Path(DATABASE_URL[10:]).name}'
```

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
Three files manage our SQLAlchemy database structure:

```
base.py      # Defines declarative Base
models.py    # Inherits Base for model definitions
database.py  # Manages DB connection and sessions
```
Key dependencies: `base.py` -> `models.py`, `database.py`  
This prevents circular imports while keeping database logic organized.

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

This document describes the application architecture with a focus on frameworks, code structure, and conventions that are relevant for generating new code within the application framework. It is specifically aimed at assisting a generative AI in understanding the architecture to extend the codebase.