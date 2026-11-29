# TaskFlow — Full-Stack Kanban Task Management Platform

**Live Web App:** https://taskboard-oeon.vercel.app  
**Live REST API:** https://taskboard-dilsath.vercel.app/api  
**Developed by:** [Sahabdeen Mohammed Dilsath (SMD.)](https://dilsath-portfolio.vercel.app)

Full-stack Kanban task management web application featuring drag-and-drop workflow columns, JWT authentication, PostgreSQL persistence, and role-based access control (RBAC) for users and administrators.

---

## Overview

TaskFlow provides teams and individuals with a structured Kanban workspace (To Do, Doing, Done) backed by an Express REST API and PostgreSQL database. Standard users manage and drag tasks across workflow stages, while administrators gain full visibility over users, task distribution, inline status updates, and role assignments.

---

## Key Features

### User Workspace
- Secure account registration and login with bcrypt password hashing and JWT sessions
- Personal drag-and-drop Kanban board (To Do, Doing, Done)
- Create, edit, self-assign, and delete tasks with instant UI feedback

### Admin Dashboard (RBAC)
- Protected system overview displaying registered users and task metrics
- View and filter all tasks across the organization
- Reassign tasks between team members and update statuses inline
- Promote or demote user roles securely

---

## Technical Stack

| Layer | Technology |
| :--- | :--- |
| **Frontend** | React 18, Vite, React Router v6, Axios, Custom Dark CSS |
| **Backend** | Node.js, Express REST API |
| **Database** | PostgreSQL (Supabase) |
| **Authentication & Security** | JWT (7-day expiry), bcrypt (12 salt rounds), Role Guard Middleware |
| **Deployment** | Vercel (Frontend & Backend API) |

---

## API Endpoints

| Method | Endpoint | Description | Access |
| :--- | :--- | :--- | :--- |
| `POST` | `/api/auth/register` | Register a new user account | Public |
| `POST` | `/api/auth/login` | Authenticate and issue JWT | Public |
| `GET` | `/api/auth/me` | Fetch authenticated user profile | Authenticated |
| `GET` | `/api/tasks` | Retrieve own tasks (or all tasks for admins) | Authenticated |
| `POST` | `/api/tasks` | Create a new task | Authenticated |
| `PUT` | `/api/tasks/:id` | Update task details or status | Authenticated |
| `PUT` | `/api/tasks/:id/assign` | Assign or reassign a task | Authenticated |
| `DELETE` | `/api/tasks/:id` | Delete a task | Authenticated |
| `GET` | `/api/users` | List all users and statistics | Admin |
| `PUT` | `/api/users/:id/role` | Update a user's role | Admin |

---

## Local Development

1. Run `backend/schema.sql` in your PostgreSQL / Supabase database.
2. Configure `backend/.env` (`DATABASE_URL`, `JWT_SECRET`, `PORT`, `FRONTEND_URL`) and run `npm install && node seed.js && npm run dev`.
3. Configure `frontend/.env` (`VITE_API_URL=http://localhost:5000/api`) and run `npm install && npm run dev`.

---

## Developer Contact

- **Developer:** Sahabdeen Mohammed Dilsath (SMD.)
- **Portfolio:** https://dilsath-portfolio.vercel.app
- **GitHub:** https://github.com/Dilsath0512
- **Email:** Mohmdlsth1129@gmail.com
- **WhatsApp:** +94 76 870 0005
