# FastAPI REST API Starter - Practice Project

> Practice / academic learning project. Built to learn backend API development; not production software.

## Problem
Learning how to design clean REST endpoints, request validation and responses.

## Features
- Health-check endpoint
- In-memory CRUD for items (create, list, get, delete)
- Pydantic request/response models
- Automatic OpenAPI docs at /docs

## Tech stack
Python, FastAPI, Pydantic, Uvicorn

## Architecture
Client -> FastAPI routes (main.py) -> Pydantic validation -> in-memory store. A database layer can replace the store later.

## Run locally
pip install fastapi uvicorn, then: uvicorn main:app --reload

## Future scope
- PostgreSQL with SQLAlchemy
- JWT authentication
- Pagination, tests with pytest, Docker
