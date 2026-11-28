# HelpDesk Pro – IT Helpdesk Ticketing System

A full-stack IT Helpdesk Ticketing System designed to manage IT support requests, assign technicians, track ticket progress, and maintain communication between support teams and end users.

Built using React, Node.js, Express.js, and PostgreSQL.

## Project Overview

HelpDesk Pro provides a centralized platform for managing IT support operations through a role-based ticketing workflow.

The application supports three user roles:

- **Administrator:** Manages users, roles, and helpdesk operations.
- **Technician:** Handles assigned tickets, updates statuses, and communicates with users.
- **End User:** Creates support tickets, tracks progress, and submits responses.

## Features

- User registration and JWT-based authentication.
- Password hashing using bcryptjs.
- Role-based access control.
- Ticket creation and management.
- Ticket assignment to technicians.
- Ticket priority and category management.
- Ticket status tracking.
- Public comments and internal staff notes.
- Status-change audit history.
- Role-specific dashboards.
- Administrative user management.
- Email notification service with development mock mode.

## Technology Stack

**Frontend**
- React 18
- React Router
- Axios
- CSS

**Backend**
- Node.js
- Express.js
- JWT Authentication
- bcryptjs
- express-validator

**Database**
- PostgreSQL
- pg (Node.js PostgreSQL client)

**Development Tools**
- Git and GitHub
- npm
- Nodemon

## Project Structure

```text
helpdesk-ticketing-system/
│
├── client/
│   └── src/
│       ├── components/
│       ├── context/
│       ├── pages/
│       ├── services/
│       └── utils/
│
├── server/
│   ├── config/
│   ├── controllers/
│   ├── middleware/
│   ├── routes/
│   └── services/
│
├── docs/
│   ├── schema.sql
│   └── api.md
│
├── .env.example
├── .gitignore
├── package.json
└── README.md
```

## Installation and Setup

### Prerequisites

Install the following:

- Node.js 18 or later
- PostgreSQL 14 or later
- npm
- Git

### 1. Clone the Repository

```bash
git clone https://github.com/c-herbart/helpdesk-ticketing-system.git

cd helpdesk-ticketing-system
```

### 2. Install Dependencies

```bash
npm run install:all
```

### 3. Configure Environment Variables

Create a `.env` file in the project root using `.env.example` as your template.

Configure your PostgreSQL credentials and JWT secret.

For local development, keep:

```env
EMAIL_MOCK=true
```

This enables simulated email notifications in the backend terminal without requiring SMTP configuration.

Never commit your actual `.env` file or expose database credentials and JWT secrets.

### 4. Create the Database

Open PostgreSQL and create the database:

```sql
CREATE DATABASE helpdesk_db;
```

Exit PostgreSQL and run the database schema from the project root:

```bash
psql -U postgres -d helpdesk_db -f docs/schema.sql
```

The schema creates the required tables, relationships, indexes, triggers, categories, and placeholder seed accounts.

**Important:** The example seed-account password hashes are placeholders. Register accounts through the application or configure valid bcrypt password hashes before attempting to use seeded accounts.

### 5. Start the Application

From the project root:

```bash
npm run dev
```

This starts the backend and frontend development servers.

### 6. Access the Application

| Service | Address |
|---|---|
| Frontend | http://localhost:3000 |
| Backend API | http://localhost:5000/api |

## Ticket Workflow

Tickets follow these statuses:

1. Open
2. In Progress
3. Resolved
4. Closed

Technicians can work on assigned tickets, communicate through public comments, add internal notes, and update ticket statuses according to their permissions.

## Security and Access Control

The application implements:

- JWT-based authentication.
- Password hashing.
- Role-based authorization.
- Protected frontend routes.
- Backend authorization middleware.
- Ticket ownership and visibility restrictions.
- Separation of internal notes and public comments.
- Database foreign-key relationships.

## Testing and Verification

The following application workflows have been manually tested:

- Administrator login and user management.
- Technician login and ticket handling.
- End-user registration and login.
- Ticket creation and ownership.
- Ticket visibility restrictions.
- Public comments and internal notes.
- Ticket assignment.
- Ticket status updates.
- Database persistence and relationships.

Testing was performed using PostgreSQL and the local development environment.

## Future Improvements

- Automated application testing.
- File attachments for support tickets.
- Real-time notifications.
- SLA tracking and reporting.
- Advanced dashboard analytics.
- Two-factor authentication.
- Production email integration.

## License

This project is licensed under the MIT License.