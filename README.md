# PLACIFY

PLACIFY is a full-stack job portal that connects students, recruiters, and administrators in one platform. The backend handles authentication, job and company management, applications, bookmarks, reviews, notifications, uploads, and AI-assisted job generation. The frontend is a responsive React application for browsing jobs, applying, managing postings, and tracking platform activity.

The live production app is deployed at [https://placify-app.vercel.app/](https://placify-app.vercel.app/).

## Live Demo

- Production app: [https://placify-app.vercel.app/](https://placify-app.vercel.app/)
- Backend API: [https://placify-backend-3wpm.onrender.com](https://placify-backend-3wpm.onrender.com)

## Core Features

### Student Experience
- Browse and search jobs
- Apply to jobs with resume upload
- Save jobs as bookmarks
- Track application status
- Manage profile details and resume
- Read and write company reviews

### Recruiter Experience
- Create and manage company profiles
- Post, update, and remove job listings
- Review and manage applications
- Configure recruiter-specific settings
- Receive notifications for expiring jobs
- View dashboard analytics and activity summaries

### Admin Experience
- Review users, jobs, and companies
- Moderate platform activity
- Oversee system usage and reporting
- Manage platform-wide access and content

### Platform Features
- Role-based authentication and authorization
- JWT sessions with cookie and bearer token support
- Resume and profile photo uploads through Cloudinary
- AI-powered job description generation through OpenRouter
- Scheduled cleanup and recruiter notification cron jobs
- Notifications for platform and application events
- Company review and rating system
- Security middleware for CORS, Helmet, rate limiting, sanitization, and XSS protection
- Responsive frontend built for desktop and mobile

## Tech Stack

### Backend
- Node.js
- Express.js
- MongoDB with Mongoose
- JWT authentication
- Cloudinary file uploads
- Axios for AI and HTTP integrations
- Winston logging
- Node-cron for scheduled jobs
- Helmet, CORS, rate limiting, sanitize middleware, and XSS protection

### Frontend
- React
- Vite
- React Router DOM
- Axios
- Tailwind CSS
- Lucide React icons

### Deployment
- Frontend: Vercel
- Backend: Render

## Repository Layout

```text
backend/
  server.js
  config/
  controllers/
  cronJobs/
  middleware/
  models/
  routes/
  scripts/
  utils/

frontend/
  src/
    components/
    layouts/
    pages/
    routes/
    services/
    utils/
  vite.config.js
  vercel.json
```

## Backend Setup

The backend lives in [backend](backend).

### Prerequisites
- Node.js 16 or newer
- MongoDB database
- Cloudinary account
- OpenRouter API key

### Install

```bash
cd backend
npm install
```

### Run

```bash
npm run dev
```

For production:

```bash
npm start
```

### Backend Scripts
- `npm run dev` starts the server with nodemon
- `npm start` starts the production server

### Backend Environment Variables
Create a `.env` file in [backend](backend):

```env
PORT=5000
MONGO_URI=mongodb+srv://...
JWT_SECRET=your-jwt-secret
CLOUDINARY_CLOUD_NAME=your-cloud-name
CLOUDINARY_API_KEY=your-cloudinary-api-key
CLOUDINARY_API_SECRET=your-cloudinary-api-secret
OPENROUTER_API_KEY=your-openrouter-key
SITE_URL=https://placify-app.vercel.app/
ENABLE_CRON=false

# Optional admin bootstrap values for scripts
ADMIN_EMAIL=admin@example.com
ADMIN_PASSWORD=your-admin-password
ADMIN_NAME=Admin User

# Optional local override file
# backend/.env.local
```

### Backend API Areas
- `/api/auth` - register, login, logout, current user
- `/api/jobs` - job listing management and applications
- `/api/companies` - company profiles
- `/api/applications` - application workflow
- `/api/users` - profile and resume actions
- `/api/notifications` - notification feed and updates
- `/api/bookmarks` - saved jobs
- `/api/ai` - AI job description generation
- `/api/admin` - administration tools
- `/api/profile` - profile management
- `/api/settings` - user and recruiter settings
- `/api/dashboard` - role-based dashboard summaries

### Health Check
- `GET /health` returns server status, uptime, and timestamp

## Frontend Setup

The frontend lives in [frontend](frontend).

### Prerequisites
- Node.js 16 or newer
- npm

### Install

```bash
cd frontend
npm install
```

### Run

```bash
npm run dev
```

### Build and Check

```bash
npm run build
npm run lint
npm run preview
```

### Frontend Notes
- The app uses a relative `/api` base URL so requests go through the Vite proxy during development.
- The current Vite proxy points to the deployed backend in production.
- Authentication state is handled with localStorage tokens and request interceptors.

## Development Flow

1. Start the backend from [backend](backend).
2. Start the frontend from [frontend](frontend).
3. Open the frontend in the browser and sign in with the appropriate role.
4. If you want the frontend to talk to a local backend, update the proxy target in [frontend/vite.config.js](frontend/vite.config.js).

## Deployment Notes

- The production frontend is deployed on Vercel at [https://placify-app.vercel.app/](https://placify-app.vercel.app/).
- The frontend Vite proxy and Vercel rewrites both point API traffic to the Render backend.

## License

See [LICENSE](LICENSE) for the full terms.

Copyright (c) 2025 Seron Senapati
