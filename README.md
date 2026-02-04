# Jobify – Job Portal Dashboard

Jobify is a full-stack **Job Portal Dashboard** built using **React**, **Supabase**, and **Clerk**.  
The platform enables candidates to explore and apply for jobs, while recruiters can post jobs, manage hiring status, and review applications through a dedicated dashboard.

🔗 **Live Demo:** (add your deployed link here)

---

## 🚀 Features

### 👤 Authentication & Roles
- Authentication using **Clerk**
- Role-based onboarding (Candidate / Recruiter)
- Secure session handling

### 📋 Job Management
- Browse all available job listings
- Search jobs by title
- Filter jobs by location and company
- View detailed job descriptions and requirements

### 💾 Saved Jobs
- Save and unsave jobs
- View saved jobs in the user dashboard

### 🧑‍💼 Recruiter Dashboard
- Post new jobs
- View recruiter-created jobs
- Open / close hiring status
- View applications per job

### 📊 Applications
- Candidates can apply for jobs
- Recruiters can review applicant profiles and resumes

---

## 🛠 Tech Stack

### Frontend
- React (Vite)
- Tailwind CSS
- React Router
- Lucide Icons

### Backend / Services
- Supabase (Database, APIs, RLS)
- Clerk (Authentication & User Management)

---

## 🗄 Database Design (Supabase)

### Tables
- `jobs`
- `companies`
- `applications`
- `saved_jobs`

The database uses relational tables with **Row Level Security (RLS)** to ensure secure and role-based data access.

---

## 🔐 Authentication Flow

- Clerk handles authentication and session management
- Supabase APIs are accessed securely using anon keys
- User-specific operations use JWT-based authentication
- UI and data access are conditionally rendered based on user roles

---

## ⚙️ Environment Variables

Environment variables are **not committed** to the repository.

Create a `.env` file locally or configure variables in your hosting platform:

```env
VITE_SUPABASE_URL=
VITE_SUPABASE_ANON_KEY=
VITE_CLERK_PUBLISHABLE_KEY=
