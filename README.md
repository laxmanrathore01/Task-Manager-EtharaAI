# TeamFlow — Team Task Management Web Application

A modern full-stack collaborative task management platform built for teams to efficiently manage projects, assign tasks, track progress, and monitor productivity in real time.

The application is inspired by tools like Trello and Asana and includes secure authentication, role-based access control, Kanban workflows, analytics dashboards, and production-ready deployment on Railway.

---

## 🌐 Live Application

🔗 Live URL: https://teamflow-ethara.up.railway.app

---

# 🚀 Project Overview

TeamFlow helps teams collaborate effectively by allowing users to:

- Create and manage projects
- Invite team members
- Assign and track tasks
- Organize workflows using Kanban boards
- Monitor task progress and overdue items
- View analytics and productivity dashboards
- Manage permissions using role-based access control

The platform is designed with scalability, clean architecture, and production deployment practices in mind.

---

# ✨ Features

## 🔐 Authentication & Security
- User Signup & Login
- JWT-based Authentication
- Password Hashing using bcrypt
- Protected Routes
- Role-Based Access Control (RBAC)
- Secure API Validation
- Helmet Security Middleware
- Rate Limiting & Request Sanitization

---

## 📁 Project Management
- Create Projects
- Update/Delete Projects
- Add or Remove Members
- Admin & Member Roles
- Team Collaboration Support

---

## ✅ Task Management
- Create & Assign Tasks
- Task Priorities (Low, Medium, High)
- Task Status Tracking
- Kanban Drag-and-Drop Workflow
- Due Dates & Overdue Alerts
- Task Filtering & Search

---

## 📊 Dashboard & Analytics
- Total Tasks Overview
- Tasks by Status
- Tasks Per User
- Overdue Task Monitoring
- Interactive Charts & Insights

---

## 🧪 Testing & Production Readiness
- Backend Unit & Integration Testing
- Frontend Component Testing
- Production-Ready Architecture
- Railway Deployment Configuration
- Clean API Structure
- Scalable Codebase

---

# 🛠 Tech Stack

## Frontend
- :contentReference[oaicite:0]{index=0} 14 App Router
- TypeScript
- Tailwind CSS
- dnd-kit
- Recharts
- Axios

## Backend
- :contentReference[oaicite:1]{index=1}
- Express.js
- TypeScript
- JWT Authentication
- Zod Validation

## Database & ORM
- :contentReference[oaicite:2]{index=2}
- :contentReference[oaicite:3]{index=3}

## Deployment
- :contentReference[oaicite:4]{index=4}

---

# 📂 Repository Structure

```bash
.
├── backend
│   ├── prisma
│   │   ├── schema.prisma
│   │   ├── seed.ts
│   │   └── ERD.md
│   ├── src
│   │   ├── config
│   │   ├── controllers
│   │   ├── middleware
│   │   ├── rbac
│   │   ├── routes
│   │   ├── services
│   │   ├── types
│   │   ├── utils
│   │   ├── validators
│   │   ├── app.ts
│   │   └── server.ts
│   ├── tests
│   ├── package.json
│   └── tsconfig.json
│
├── frontend
│   ├── src
│   │   ├── app
│   │   ├── components
│   │   ├── context
│   │   ├── hooks
│   │   ├── lib
│   │   ├── services
│   │   ├── test
│   │   ├── types
│   │   └── middleware.ts
│   ├── package.json
│   └── tsconfig.json
│
└── docs
    ├── API.md
    └── DEPLOYMENT.md
```

---

# 🔑 Demo Credentials

Use the following credentials to explore the application:

## 👨‍💼 Admin Account
```txt
Email: admin@teamflow.dev
Password: Password123!
```

## 👥 Member Accounts
```txt
Email: member.one@teamflow.dev
Password: Password123!
```

```txt
Email: member.two@teamflow.dev
Password: Password123!
```

---

# ⚙️ Local Setup

## Prerequisites

- Node.js 20+
- npm
- PostgreSQL 14+

---

## Backend Setup

```bash
cd backend
npm install
cp .env.example .env

npx prisma generate
npx prisma migrate dev --name init
npm run db:seed

npm run dev
```

Backend runs on:

```txt
http://localhost:5000
```

Health Check:

```txt
http://localhost:5000/api/health
```

---

## Frontend Setup

```bash
cd frontend
npm install
cp .env.example .env.local

npm run dev
```

Frontend runs on:

```txt
http://localhost:3000
```

---

# 🔐 Environment Variables

## Backend

```env
NODE_ENV=production
PORT=5000

DATABASE_URL=postgresql://...

JWT_SECRET=your-secret-key
JWT_EXPIRES_IN=7d

JWT_REFRESH_SECRET=your-refresh-secret
JWT_REFRESH_EXPIRES_IN=30d

CLIENT_URL=https://your-frontend-url
CORS_ORIGINS=https://your-frontend-url
```

---

## Frontend

```env
NEXT_PUBLIC_API_URL=https://your-backend-url/api
NEXT_PUBLIC_APP_URL=https://your-frontend-url
```

---

# 🧪 Available Scripts

## Backend

```bash
npm run dev
npm run build
npm run start:prod
npm run prisma:migrate
npm run prisma:deploy
npm run db:seed
npm run test
npm run typecheck
```

---

## Frontend

```bash
npm run dev
npm run build
npm run start
npm run start:railway
npm run test
npm run typecheck
npm run lint
```

---

# 🚂 Railway Deployment

The application is deployed using :contentReference[oaicite:5]{index=5} with:

- Separate Frontend Service
- Separate Backend Service
- PostgreSQL Database Service

Deployment configuration files included:

```txt
backend/railway.json
frontend/railway.json
backend/Procfile
frontend/Procfile
```

Detailed deployment guide available in:

```txt
docs/DEPLOYMENT.md
```

---

# 📘 API Documentation

Complete API documentation is available in:

```txt
docs/API.md
```

---

# ✅ Production Checks

Before deployment:

```bash
cd backend
npm install
npm run test
npm run typecheck
npm run build

cd ../frontend
npm install
npm run test
npm run typecheck
npm run build
```

---

# 🛠 Troubleshooting

### Prisma Connection Issues
Ensure Railway has injected:

```env
DATABASE_URL
```

---

### CORS Errors
Verify:

```env
CORS_ORIGINS
```

matches the frontend URL exactly.

---

### Frontend Cannot Reach API
Ensure:

```env
NEXT_PUBLIC_API_URL
```

includes `/api`.

---

### Railway Port Binding Issues
Ensure frontend uses:

```bash
npm run start:railway
```

---

# 📌 Future Improvements

- Real-time collaboration with Socket.io
- File attachments
- Notifications system
- Activity logs
- Email reminders
- Dark mode
- User profile management

---

# 👨‍💻 Author

Developed as a full-stack production-ready assignment project demonstrating:

- Full-stack development
- Authentication & Security
- REST API Design
- Database Modeling
- RBAC Authorization
- Deployment & DevOps
- Scalable Application Architecture
