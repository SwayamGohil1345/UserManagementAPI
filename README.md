# User Management API

## Overview

This project is an ASP.NET Core Web API built to manage users with full CRUD operations.

---

## Features

* GET, POST, PUT, DELETE endpoints
* Input validation
* Custom logging middleware
* Swagger for API testing

---

## API Endpoints

* GET /api/users
* GET /api/users/{id}
* POST /api/users
* PUT /api/users/{id}
* DELETE /api/users/{id}

---

## Middleware

Custom middleware logs request time and response details.

---

## Validation

* Name required
* Email must be valid
* Role required

---

## Copilot Usage

* Generated API structure
* Helped write CRUD endpoints
* Assisted in debugging
* Suggested validation and middleware

---

## How to Run

dotnet run

Open Swagger:
https://localhost:5001/swagger
