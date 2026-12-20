# FastAPI REST API Starter - Practice Project

> Academic / practice project for learning backend API development. Not production software.

## Overview
A minimal FastAPI service with CRUD endpoints for items, built to practise REST design, validation and automatic API documentation.

## Problem
Frontend and mobile apps need clean, validated APIs. This project explores how FastAPI and Pydantic enforce request/response shapes.

## Features
- Health-check endpoint (GET /health)
- Create, list, get and delete items
- Pydantic request/response models with validation errors
- Automatic OpenAPI documentation at /docs

## Tech stack
Python, FastAPI, Pydantic, Uvicorn

## Architecture
Client -> FastAPI routes in main.py -> Pydantic validation -> in-memory store. The store is deliberately simple so a PostgreSQL/SQLAlchemy layer can replace it later.

## Setup
1. Clone the repository and create a virtual environment.
2. Install dependencies: pip install fastapi uvicorn
3. Run: uvicorn main:app --reload
4. Open http://127.0.0.1:8000/docs to try the endpoints.

## Future scope
- PostgreSQL with SQLAlchemy and Alembic migrations
- JWT authentication and role-based access
- Pagination, pytest tests and Docker packaging
