# web-AI-BUILDER

Full-stack AI website builder that generates, edits, versions, and publishes single-page Tailwind CSS websites from text prompts.

Live demo: https://web-ai-builder.vercel.app

## Features

- Prompt-to-website generation (two-step AI pipeline: prompt enhancement → standalone HTML + Tailwind CSS + JS)
- Iterative AI revisions through a project chat sidebar (`5` credits per creation or revision; `20` starting credits)
- Live iframe preview with responsive viewport toggle (`phone`, `tablet`, `desktop`)
- Click-to-edit visual element panel (text, class, padding, margin, font size, background color, text color)
- Version history and rollback
- Save edits and export generated code as `index.html`
- Publish / unpublish projects and browse published sites in Community
- Authentication & account management via Better Auth (email/password, sessions, password change, account deletion)
- Credit purchases via Stripe Checkout and webhook fulfillment

## Tech Stack

- **Frontend (`ai-web-biuilider/`)**: React 19, TypeScript, Vite 7, Tailwind CSS v4, React Router v7, Axios, Better Auth UI, Sonner, Lucide React
- **Backend (`web-back01/`)**: Express 5, TypeScript, Prisma 7 (`@prisma/adapter-pg`), PostgreSQL, Better Auth, OpenAI SDK (via OpenRouter), Stripe
- **Deployment / Runtime**: Vercel (`vercel.json` in both apps), Bun Dockerfile (`web-back01/Dockerfile`)

## Project Structure

```text
web-AI-BUILDER/
├── ai-web-biuilider/          # React + Vite frontend
│   └── src/
│       ├── components/        # Navbar, Footer, Sidebar, ProjectReview, EditorPanel, LoaderSteps
│       ├── configs/axios.ts   # Axios instance (withCredentials)
│       ├── lib/auth-client.ts # Better Auth React client
│       ├── pages/             # Home, Myprojects, Projects, Preview, View, Community, Pricing, Settings, Loading, auth/
│       └── types/             # TypeScript interfaces
└── web-back01/                # Express + Prisma backend
    ├── prisma/schema.prisma   # PostgreSQL schema
    ├── Dockerfile             # Bun multi-stage build
    └── src/
        ├── config/openai.ts   # OpenRouter-backed OpenAI client
        ├── controllers/       # projectController, userController, stripeWebHooks
        ├── db/db.ts           # Prisma client with pg adapter
        ├── lib/auth.ts        # Better Auth config
        ├── middleware/auth.ts # Session auth guard
        ├── routes/            # projectRoutes, userRoutes
        └── server.ts          # Express entry point
```

## Database Schema

PostgreSQL models defined in `web-back01/prisma/schema.prisma`:

- `User` (`user`) — credits (`20` default), `totalCreation`, auth fields
- `WebsiteProject` — name, `initial_prompt`, `current_code`, `current_version_index`, `isPublished`
- `Conversation` — `user` / `assistant` messages per project
- `Version` — saved HTML snapshots per project
- `Transaction` — credit purchase records (`isPaid`, `planId`, `amount`, `credits`)
- `Session`, `Account`, `Verification` — Better Auth tables

## API Endpoints

### Core & Auth

| Method | Endpoint | Auth | Description |
| --- | --- | --- | --- |
| `GET` | `/` | No | Health check |
| `ALL` | `/api/auth/*` | Better Auth | Authentication endpoints |
| `POST` | `/api/stripe` | Stripe signature | Stripe webhook (`payment_intent.succeeded`) |

### User (`/api/user`)

| Method | Endpoint | Auth | Description |
| --- | --- | --- | --- |
| `GET` | `/api/user/credits` | Yes | Get current user credits |
| `POST` | `/api/user/project` | Yes | Create project & generate site (`-5` credits) |
| `GET` | `/api/user/projects` | Yes | List user's projects |
| `GET` | `/api/user/project/:projectId` | Yes | Get project with conversation & versions |
| `GET` | `/api/user/publish-toggle/:projectId` | Yes | Toggle project publish status |
| `POST` | `/api/user/purchase-credits` | Yes | Create Stripe Checkout session |

### Projects (`/api/project`)

| Method | Endpoint | Auth | Description |
| --- | --- | --- | --- |
| `POST` | `/api/project/revision/:projectId` | Yes | Revise project with AI (`-5` credits) |
| `PUT` | `/api/project/save/:projectId` | Yes | Save edited HTML code |
| `GET` | `/api/project/rollback/:projectId/:versionId` | Yes | Roll back to a previous version |
| `DELETE` | `/api/project/:projectId` | Yes | Delete a project |
| `GET` | `/api/project/preview/:projectId` | Yes | Get project preview & versions |
| `GET` | `/api/project/publish` | No | List published community projects |
| `GET` | `/api/project/published/:projectId` | Yes | Get published project HTML |

## Credit Plans

| Plan | Price | Credits |
| --- | --- | --- |
| `basic` | `$5` | `100` |
| `pro` | `$19` | `400` |
| `enterprise` | `$49` | `1000` |

## Environment Variables

### Backend (`web-back01/.env`)

```env
DATABASE_URL=postgresql://user:password@host:port/database
BETTER_AUTH_SECRET=your_better_auth_secret
BETTER_AUTH_URL=http://localhost:3000
TRUSTED_ORIGIN=http://localhost:5173
OPENAI_SECRETKEY=your_openrouter_api_key
STRIPE_SECRET_KEY=your_stripe_secret_key
STRIPE_WEBHOOK_SECRET=your_stripe_webhook_secret
NODE_ENV=development
```

### Frontend (`ai-web-biuilider/.env`)

```env
VITE_BASE_URL=http://localhost:3000
```

## Local Setup

### 1. Clone the repository

```bash
git clone https://github.com/srisaimaddikuntla08/web-AI-BUILDER.git
cd web-AI-BUILDER
```

### 2. Backend

```bash
cd web-back01
npm install
npm run prisma:generate
npm run migrate:dev
npm run dev
```

The backend runs on `http://localhost:3000`.

### 3. Frontend

```bash
cd ai-web-biuilider
npm install
npm run dev
```

The frontend runs on `http://localhost:5173`.

## Scripts

### `ai-web-biuilider`

- `npm run dev` — start Vite dev server
- `npm run build` — type-check and build for production
- `npm run lint` — run ESLint
- `npm run preview` — preview production build

### `web-back01`

- `npm run dev` — run server with `tsx watch`
- `npm run prisma:generate` — generate Prisma client
- `npm run migrate:dev` — run Prisma dev migration
- `npm run build` — generate Prisma client and compile TypeScript
- `npm start` — compile and run `dist/src/server.js`
- `npm run build:bun` — generate Prisma client and bundle with Bun
