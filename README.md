# Job Tracker Dashboard

A full-stack job application tracking dashboard built with **React**, **Next.js (App Router)**, **Tailwind CSS**, and **Prisma**.

**Live Demo:** [job-tracker-dashboard-one.vercel.app](https://job-tracker-dashboard-one.vercel.app)

## 🔍 Features
- Create, view, and delete job entries via REST API routes backed by Prisma
- Filter applications by status (Applied, Interviewing, etc.) and sort by date or status
- Client-side state and `localStorage` support
- Responsive table layout with formatted application dates and dark mode toggle

## 🛠️ Tech Stack
- **Frontend:** React, Next.js (App Router), Tailwind CSS
- **Backend:** Next.js API Routes (Node runtime), Prisma ORM
- **State & Persistence:** React Hooks (`useState`, `useEffect`), `localStorage`, Prisma

## 🚀 Getting Started

```bash
# Clone the repository
git clone https://github.com/codingguy927/Job-tracker-dashboard.git
cd Job-tracker-dashboard

# Install dependencies (also runs prisma generate)
npm install

# Configure your database connection in .env
# DATABASE_URL="file:./dev.db" (or your PostgreSQL/SQLite connection string)
npx prisma db push

# Start the development server
npm run dev
