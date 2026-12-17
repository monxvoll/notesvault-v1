![Status](https://img.shields.io/badge/status-archived%20(v1)-lightgrey)

> [!NOTE]
> **Archived (v1):** This repository represents the first backend prototype of NotesVault built with Java, Spring Boot, and Firestore. It is preserved in read-only mode as a reference of the initial iteration while **v2** is redesigned from the ground up with a focus on domain modeling, software architecture, and everyday note-taking workflows.

---

# NotesVault (v1)
NotesVault is a cloud-based backend application designed to manage notes securely. It allows users to register, authenticate, and perform CRUD operations on notes. The project was born from a personal interest in building a dedicated note management tool with a focus on security, organization, and scalability.

## Tech Stack <img src="https://www.vectorlogo.zone/logos/java/java-icon.svg" alt="Java Logo" width="38"/>
![Java](https://img.shields.io/badge/Java-ED8B00?logo=openjdk&logoColor=white) ![Spring Boot](https://img.shields.io/badge/Spring%20Boot-6DB33F?logo=springboot&logoColor=white) ![Firestore](https://img.shields.io/badge/Firestore-FFCA28?logo=firebase&logoColor=black) ![Postman](https://img.shields.io/badge/Postman-FF6C37?logo=postman&logoColor=white) ![Maven](https://img.shields.io/badge/Maven-C71A36?logo=apachemaven&logoColor=white) ![Docker](https://img.shields.io/badge/Docker-2496ED?logo=docker&logoColor=white)

## Implemented Features 🌱
- Create, read, update, and delete notes (CRUD).
- Account confirmation through token validation via email.
- Account deletion through token validation via email.
- Soft delete: notes and accounts are marked as inactive instead of permanent removal.
- Password recovery through token validation.
- Cloud storage with Firestore.
- MVC architecture implemented with Spring Boot.

## 📌 Final Progress Snapshot

- [x] Basic CRUD functionality for notes
- [x] Authentication system with registration, login, and email confirmation
- [x] Password recovery flow with token validation via email
- [x] Soft delete: notes and accounts are marked as inactive instead of permanent removal
- [x] Modify authentication module with Firestore built-in functions
- [x] Adapt CRUD methods to use the UID
- [x] JWT token-based authentication for all note-related operations (CRUD)
- [x] Use token in the CRUD endpoints
- [x] Project maintenance & documentation refactor
- [ ] Encrypt notes content before storage using E2EE *(deferred)*
- [ ] General testing with GitHub Actions *(deferred)*
- [ ] Enhanced security measures *(deferred)*
- [ ] Advanced search and tagging system for notes *(deferred to v2)*
- [ ] Auto-save and real-time synchronization across devices *(deferred to v2)*
- [ ] Image support within notes *(deferred to v2)*
- [ ] Frontend implementation *(deferred to v2)*

## API Endpoints 📡

### 🔑 Authentication
- **POST** `/auth/register` — Register a new user account
- **GET** `/auth/confirm` — Confirm account via email with verification token
- **POST** `/auth/resend-confirmation` — Resend account confirmation email with new token
- **POST** `/auth/login` — Authenticate user and receive access token

### 🔐 Recovery
- **POST** `/recovery/request` — Send recovery email with secure token
- **POST** `/recovery/verify-token` — Validate the recovery token
- **POST** `/recovery/reset-password` — Set a new password using a valid token
- **GET** `/recovery/reset` — Handle recovery link validation from email

### 📝 Notes (CRUD)
- **POST** `/note/create` — Create a new note
- **GET** `/note/read` — Retrieve all notes for the authenticated user
- **PATCH** `/note/update/{noteId}` — Update an existing note by ID
- **DELETE** `/note/delete` — Soft delete a note (mark as inactive)

## 🧪 Testing
All endpoints were manually tested using Postman and Swagger UI.

## 🏗️ Architecture & Security Flow

The project's diagrams are stored in the `/docs` folder:

- [System Architecture](docs/architecture.md)
- [Component Architecture](docs/components.md)
- [Data Model](docs/data-model.md)
- [Sequence Diagrams (Authentication Flow)](docs/sequence.md)

---
