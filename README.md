# User Management System

A full-stack **CRUD** user management application: a **Spring Boot 3.5 + MySQL REST API** and a **React 19 + Vite** admin interface for listing, viewing, creating, editing and deleting users.

| | |
| --- | --- |
| **Live demo** | https://user-management-phi-roan.vercel.app |
| **Backend** | Java 21, Spring Boot 3.5.3, Spring Web, Spring Data JPA (Hibernate), MySQL 8, Lombok, Maven |
| **Frontend** | React 19, Vite 6, React Router 7, Axios, Bootstrap 5, Tailwind CSS 4, react-toastify |

---

## Features

- **User list** - loads all users from `GET /users` with a loading spinner, an empty state and a responsive bordered table.
- **Add user** - form for name, username and email (`POST /user`) with required-field validation and a success toast.
- **View user** - dedicated detail page (`GET /user/:id`) with a clear "not found" path.
- **Edit user** - pre-filled form (`GET /user/:id` then `PUT /user/:id`) for name, username and email.
- **Delete user** - confirmation prompt before `DELETE /user/:id`, followed by a list refresh and toast feedback.
- **Error handling** - a missing user returns **HTTP 404** with a JSON error body via `@ControllerAdvice` (`UserNotFoundAdvice`), e.g. `{"errrMessage": "could not found the with id 99"}`.
- **Toast notifications** for add / edit / delete / load failures, plus per-screen loading indicators.

---

## Tech stack

| Layer | Tools |
| --- | --- |
| Backend | Java 21, Spring Boot 3.5.3 (`spring-boot-starter-web`, `spring-boot-starter-data-jpa`), Hibernate, MySQL Connector/J, Lombok, Maven Wrapper, Docker |
| Frontend | React 19, Vite 6, React Router 7, Axios, Bootstrap 5, Tailwind CSS 4, react-toastify, ESLint |
| Database | MySQL 8 (`user_management_system` schema, created/updated by Hibernate `ddl-auto: update`) |

---

## Repository layout

```
User-Management/
- backend/                                  Spring Boot REST API
  - src/main/java/com/codewithrahul/backend/
    - BackendApplication.java              entry point
    - controller/UserController.java       REST endpoints + CORS config
    - entity/User.java                     JPA entity (id, username, name, email)
    - repository/UserRepo.java             Spring Data JPA repository
    - exception/                           UserNotfoundException + UserNotFoundAdvice (404 JSON)
  - src/main/resources/application.yml     datasource, JPA and server config
  - src/test/java/.../BackendApplicationTests.java
  - Dockerfile                             eclipse-temurin:21-jdk build + run
  - pom.xml, mvnw, mvnw.cmd
- Frontend/                                 React + Vite app
  - src/
    - pages/Home.jsx                       user table (list + delete)
    - component/Navbar.jsx                 brand + "Add User" link
    - component/AddUser.jsx                create form
    - component/EditUser.jsx               edit form
    - component/ViewUser.jsx               user details
  - index.html, vite.config.js, package.json
```

---

## REST API

Base URL when running locally: `http://localhost:8080`

| Method | Endpoint | Body | Response |
| --- | --- | --- | --- |
| `POST` | `/user` | `{ "username", "name", "email" }` | Created `User` (with generated `id`) |
| `GET` | `/users` | - | Array of all users |
| `GET` | `/user/{id}` | - | Single user, or `404` `{ "errrMessage": "could not found the with id <id>" }` |
| `PUT` | `/user/{id}` | `{ "username", "name", "email" }` | Updated `User`, or `404` |
| `DELETE` | `/user/{id}` | - | `"User wit id <id> has been deleted success."`, or `404` |

`UserController` enables CORS for the deployed frontend origin (`https://user-management-phi-roan.vercel.app`). If you host the frontend elsewhere (or run it locally on a different origin), update `@CrossOrigin` in `UserController.java` accordingly - or proxy the API through Vite.

---

## Getting started

### Prerequisites

- Java **21** and Maven (or use the bundled `mvnw` / `mvnw.cmd`)
- MySQL 8 server
- Node.js **20+** and npm (for the frontend)

### 1. Database

Create an empty schema:

```sql
CREATE DATABASE user_management_system;
```

Hibernate creates the `user` table automatically on first start (`spring.jpa.hibernate.ddl-auto: update`).

### 2. Backend

`backend/src/main/resources/application.yml` reads its datasource from environment variables:

| Variable | Default in `application.yml` |
| --- | --- |
| `DATABASE_HOST` | `localhost` |
| `DATABASE_PORT` | `3306` |
| `DATABASE_NAME` | `user_management_system` |
| `DATABASE_USERNAME` | `root` |
| `DATABASE_PASSWORD` | set this explicitly - do not rely on any built-in default |

Run it (PowerShell / cmd):

```powershell
cd backend
$env:DATABASE_HOST="localhost"
$env:DATABASE_PORT="3306"
$env:DATABASE_NAME="user_management_system"
$env:DATABASE_USERNAME="root"
$env:DATABASE_PASSWORD="your-mysql-password"
.\mvnw.cmd spring-boot:run
```

macOS / Linux:

```bash
cd backend
DATABASE_PASSWORD=your-mysql-password ./mvnw spring-boot:run
```

The API starts on **http://localhost:8080**. Test it with `GET http://localhost:8080/users`.

Other commands:

```bash
./mvnw test                 # run tests
./mvnw clean package        # build target/backend-0.0.1-SNAPSHOT.jar
java -jar target/backend-0.0.1-SNAPSHOT.jar
```

### 3. Frontend

```bash
cd Frontend
npm install
npm run dev                 # http://localhost:5173
```

The API base URL is currently written inline in four files, pointing at the deployed Render API
(`https://user-management-232q.onrender.com`):

- `Frontend/src/pages/Home.jsx`
- `Frontend/src/component/AddUser.jsx`
- `Frontend/src/component/EditUser.jsx`
- `Frontend/src/component/ViewUser.jsx`

To develop against your local Spring Boot server, replace that base URL with `http://localhost:8080`
in those files (and make sure the backend's `@CrossOrigin` allows `http://localhost:5173`).

Frontend scripts:

| Script | Description |
| --- | --- |
| `npm run dev` | Vite dev server on port 5173 |
| `npm run build` | Production build to `dist/` |
| `npm run preview` | Preview the production build |
| `npm run lint` | ESLint |

### 4. Docker (backend)

```bash
cd backend
docker build -t user-management-api .
docker run -p 8080:8080 \
  -e DATABASE_HOST=host.docker.internal \
  -e DATABASE_PORT=3306 \
  -e DATABASE_NAME=user_management_system \
  -e DATABASE_USERNAME=root \
  -e DATABASE_PASSWORD=your-mysql-password \
  user-management-api
```

The image builds with the Maven wrapper and runs `target/backend-0.0.1-SNAPSHOT.jar` on Java 21.

---

## Deployment notes

- **Frontend -> Vercel** (static Vite build; output directory `dist`, or `Frontend` as root directory in a monorepo setup).
- **Backend -> Render / Railway / Docker host** using Maven (`./mvnw clean package -DskipTests`) or the included `Dockerfile`.
- Provide `DATABASE_HOST`, `DATABASE_PORT`, `DATABASE_NAME`, `DATABASE_USERNAME`, `DATABASE_PASSWORD` as environment variables on the host - MySQL hosted on providers that require SSL works with the existing `useSSL=true&requireSSL=true` JDBC URL.
- Add the deployed frontend origin to `@CrossOrigin` in `UserController.java` if it differs from the current one.

---

## Author

**Rahul R** - MERN Stack Developer

- GitHub: [github.com/rahulrp17](https://github.com/rahulrp17)
- Email: [rahulrp4021@gmail.com](mailto:rahulrp4021@gmail.com)
- Portfolio: [rahul-uiux-dev.vercel.app](https://rahul-uiux-dev.vercel.app)
