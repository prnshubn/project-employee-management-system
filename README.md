# Employee management system

Full-stack CRUD app for employee records: an Angular UI over a Spring Boot REST API backed by MySQL. Built for practice.

## Layout

| Folder | Stack |
| ------ | ----- |
| `frontend` | Angular 13. Pages: employee list, create, details and update. |
| `backend` | Java 8, Spring Boot 2.7, Spring Web, Spring Data JPA, MySQL, Maven. |

## API

Base path `/api/v1`, port `8080`.

| Method | Path | Description |
| ------ | ---- | ----------- |
| GET | `/employees` | List all employees |
| GET | `/employees/{id}` | Get one employee |
| POST | `/employees` | Create an employee |
| PUT | `/employees/{id}` | Update an employee |
| DELETE | `/employees/{id}` | Delete an employee |

## Run

Needs Java, Maven, Node and a local MySQL server with an `employee_management_system` database. The backend connects as `root`; set the password in the environment, never in the code.

```sh
export DB_PASSWORD=<password>
cd backend && mvn spring-boot:run
```

```sh
cd frontend && npm install && npm start   # http://localhost:4200
```
