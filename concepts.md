# Core Concepts of the Ultimate Nest.js Boilerplate

This document outlines the fundamental concepts and architectural choices that form the foundation of this boilerplate. It aims to provide a high-level understanding of how the various parts of the system work together.

## 1. Core Architecture

- **Framework**: The boilerplate is built on **Nest.js**, a progressive Node.js framework for building efficient, reliable, and scalable server-side applications. It uses **Fastify** as the underlying HTTP server for its high performance and low overhead compared to the default Express server.
- **Language**: The entire backend is written in **TypeScript**, providing strong typing and modern JavaScript features.
- **Compiler**: **SWC (Speedy Web Compiler)** is used instead of the standard TypeScript compiler or Webpack, resulting in significantly faster build and compilation times.
- **Dependency Management**: **pnpm** is used as the package manager, which is fast and efficient in its handling of `node_modules`.

## 2. API Strategy

The boilerplate is designed to be versatile and supports multiple API paradigms out of the box:

- **REST API**: A standard RESTful API for traditional client-server communication. It includes API versioning and is documented using **Swagger (OpenAPI)**, which allows for automatic generation of client-side code.
- **GraphQL**: A GraphQL endpoint is available for clients that require more flexible data fetching capabilities.
- **WebSockets**: Real-time communication is handled by **Socket.io**. It is configured with a **Redis Adapter**, which enables broadcasting events across multiple server instances, ensuring scalability.

## 3. Authentication and Authorization

Authentication is a critical and complex part of any application. This boilerplate leverages **Better Auth** to provide a comprehensive and secure authentication system.

- **Multi-faceted Authentication**: It supports a wide range of authentication methods:
    - Email/Password
    - OAuth (e.g., Google, GitHub)
    - Magic Links (passwordless login)
    - Passkeys (WebAuthn)
    - Two-Factor Authentication (2FA)
- **Session Management**: Robust session management is included to handle user sessions securely.
- **Role-Based Access Control (RBAC)**: The system is built to support authorization based on user roles and permissions.

## 4. Database and Data Management

- **Database**: **PostgreSQL** is the chosen relational database, known for its robustness and feature set.
- **ORM**: **TypeORM** is used as the Object-Relational Mapper, allowing developers to work with the database using TypeScript classes and objects.
- **Migrations**: Database schema changes are managed through a migration system, ensuring that the database schema evolves in a controlled and versioned manner.
- **Seeding**: The boilerplate includes a mechanism for seeding the database with initial data, which is useful for development and testing.
- **ERD Generation**: A tool is provided to automatically generate an Entity-Relationship Diagram (ERD) from the TypeORM entities, helping to visualize the database schema.

## 5. Asynchronous Processing

- **Queues**: **BullMQ** is integrated for managing background jobs and message queues. This is essential for offloading long-running tasks (like sending emails or processing data) from the main request-response cycle, improving API response times.
- **Worker Server**: A separate worker process is dedicated to consuming jobs from the queue, ensuring that background tasks do not interfere with the main application's performance.
- **Bull Board UI**: A user interface is available to inspect and manage the jobs in the queues.

## 6. Email Handling

- **Templating**: **React Email** is used for creating modern, responsive, and component-based email templates. This allows developers to leverage the React ecosystem for building emails, which are then compiled into static HTML at build time. This means React is only a development dependency and does not add to the production build.
- **Local Testing**: **MailPit** is included in the Docker setup. It acts as a local SMTP server and provides a web interface to catch and view all emails sent during development, preventing accidental emails to real users.

## 7. Development and Operations (DevOps)

- **Containerization**: The entire application is containerized using **Docker**. There are separate, optimized `Dockerfile` and `docker-compose.yml` configurations for both development and production environments.
- **CI/CD**: **GitHub Actions** are pre-configured for continuous integration and deployment, automating the process of building, testing, and deploying the application.
- **Monitoring**: The boilerplate integrates with **Prometheus** for metrics collection and **Grafana** for visualization. Dashboards for monitoring server and database performance are included.
- **Logging**: **Pino** is used for structured, high-performance logging.
- **Error Reporting**: **Sentry** is integrated for real-time error tracking and reporting in production.
- **Code Quality**: **ESLint**, **Prettier**, **Commitlint**, and **Husky** (for pre-commit hooks) are set up to enforce code style, formatting, and commit message conventions.

## 8. Shared Services

- **Caching**: A caching layer using **Redis** is implemented to improve performance by caching frequently accessed data.
- **File Uploads**: The system is designed to handle file uploads, with support for both local storage and cloud storage via **AWS S3**.
- **Internationalization (i18n)**: The application is set up for internationalization, allowing it to be easily translated into multiple languages.
