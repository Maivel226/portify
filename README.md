# Portify

Portify is a smart portfolio building and sharing platform for freelancers, students, and job seekers. It enables users to organize personal info, projects, education, experience, skills, and a downloadable CV into one clean, shareable public link without writing code.

<img width="1280" height="587" alt="image_2026-12-04_14-13-08" src="https://github.com/user-attachments/assets/e140188d-990a-4737-a553-fa04d3ae06da" />


                                 
                                 [Open the public preview](https://portify-woad.vercel.app/)

## What to explore

| Area | Included in the repository |
| :--- | :--- |
| **Portfolio creation & editor** | Guided multi-section editor with autosave for personal info, education, experience, skills, projects, and profile picture uploads |
| **Sharing & visibility** | Instant public/private visibility toggle, unique shareable portfolio URLs, view analytics, and direct CV (PDF/DOCX) downloads |
| **Platform & backend** | User authentication, RESTful API endpoints, file upload handling, and relational/document data modeling via Prisma and Express |

The public landing page and example portfolio previews are accessible without an account. Authenticated features require a running backend API and configured database connection.


## Run locally

Use Node.js 20+ and npm.

### 1. Frontend (`frontend/`)

```bash
cd frontend
npm ci
```

Before starting the frontend, add `.env.local` inside `frontend/` pointing to your backend server:

```env
VITE_API_URL=http://localhost:5000/api
```

```bash
npm run dev
npm run build
npm run lint
```

### 2. Backend (root directory)

The Express & Prisma backend resides in the repository root and runs separately from the Vite frontend.

```bash
npm ci
```

Before starting the backend, copy `.env.example` to `.env` and fill in your database and auth secrets:

```env
DATABASE_URL=your-database-connection-string
JWT_SECRET=your-jwt-secret
PORT=5000
```

```bash
npx prisma generate
npm run dev
```

## Code map

- `frontend/src/` contains the React UI components, portfolio editor, public portfolio view, and API client.
- `src/` contains the Express server, REST API routes, controllers, authentication middleware, and file upload services.
- `prisma/` contains the database schema and migration definitions.
