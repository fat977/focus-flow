# Focus Flow

Focus Flow is a responsive project and task-management web application. It lets users create boards, organize work into lists, track tasks by priority and deadline, reorder work with drag-and-drop, and review productivity data in a dashboard and calendar.

The application uses Supabase for authentication, persistent data, and avatar storage. React, Redux Toolkit, TanStack Query, and React Router provide the client-side state, data, and navigation layers.

## Table of Contents

- [Features](#features)
- [Tech Stack](#tech-stack)
- [Project Structure](#project-structure)
- [Prerequisites](#prerequisites)
- [Installation and Setup](#installation-and-setup)
- [Environment Variables](#environment-variables)
- [Supabase Data Model](#supabase-data-model)
- [Running the Project](#running-the-project)
- [Architecture and Workflow](#architecture-and-workflow)
- [Routes](#routes)
- [Authentication and Authorization](#authentication-and-authorization)
- [API and External Integrations](#api-and-external-integrations)
- [Deployment](#deployment)
- [Available Scripts](#available-scripts)
- [Current Limitations](#current-limitations)
- [Future Improvements](#future-improvements)

## Features

### Authentication

- Email/password registration and login
- Google and GitHub OAuth sign-in
- Persistent Supabase authentication state
- Protected application routes and guest-only authentication routes
- Logout
- Automatic profile creation for signed-in users
- Profile name and avatar updates

### Dashboard

- Project, task, completed-task, and overdue-task counts
- Project status analytics
- Task completion charts
- Today's focus and due-today task data
- Recently updated tasks
- Personalized dashboard header

### Boards and Lists

- Create, edit, and delete boards/projects
- Each new board starts with **To Do**, **In Progress**, and **Done** lists
- Create, rename, reorder, and delete lists
- Drag and reorder lists horizontally
- Responsive kanban board layout

### Tasks

- Create, edit, and delete tasks
- Set task title, description, priority, and due date
- Drag tasks between lists and reorder them within lists
- Priority levels: low, medium, and high
- Filter by priority, board, date, and text search
- Sort and paginate task results using URL query parameters
- View task details in the calendar interface

### Calendar

- Monthly calendar view
- Tasks associated with due dates
- Selected-day task sidebar
- Task detail modal

### Search and Navigation

- Global search for boards and tasks
- Sidebar project navigation
- Responsive header and sidebar layout
- Route-based document titles

### Account and Appearance

- Update the full name
- Upload a profile avatar to Supabase Storage
- Delete the profile and sign out
- Persisted light/dark theme
- System color-scheme detection on the first load

> The Settings page contains language, week, task, calendar, and accessibility controls, but several controls are currently presentation-only and are not persisted to the backend.

## Tech Stack

### Frontend

- React 19
- React DOM 19
- Vite 7
- JavaScript and JSX
- React Router DOM 7
- Tailwind CSS 4 with `@tailwindcss/vite`
- Custom CSS variables and theme styles

### State and Data

- Redux Toolkit
- React Redux
- TanStack React Query
- Supabase JavaScript client

### Forms and Validation

- React Hook Form
- Zod
- `@hookform/resolvers`

### UI and Interactions

- Lucide React
- DnD Kit
- Recharts
- React Calendar
- React Hot Toast
- date-fns

### Tooling

- ESLint 9
- Vite React plugin
- npm and `package-lock.json`
- Vercel SPA rewrite configuration

### Backend Services

- Supabase Authentication
- Supabase PostgreSQL
- Supabase Storage
- Firebase dependencies and a Firebase configuration module exist, but the active application flow uses Supabase rather than Firebase.

## Project Structure

```text
focus-flow/
├── public/                 # Static images and public assets
├── src/
│   ├── app/
│   │   └── store.js        # Redux store
│   ├── components/
│   │   ├── layout/         # Main layout, header, and sidebar
│   │   ├── ui/             # Shared UI components
│   │   └── errors/         # Application error page
│   ├── context/
│   │   ├── modal/          # Shared modal state
│   │   └── theme/          # Theme provider and persistence
│   ├── features/
│   │   ├── auth/           # Auth forms, API functions, and hooks
│   │   ├── account/        # Profile and account settings
│   │   ├── boards/         # Board CRUD and drag-and-drop
│   │   ├── lists/          # Board list CRUD and ordering
│   │   ├── tasks/          # Task CRUD, filtering, sorting, and DnD
│   │   ├── dashboard/      # Dashboard summaries and charts
│   │   ├── calender/       # Calendar UI
│   │   └── settings/       # Settings UI
│   ├── hooks/              # Shared hooks
│   ├── lib/
│   │   └── queryClient.js  # TanStack Query cache and toast handling
│   ├── router/             # Browser router and route guards
│   ├── services/
│   │   ├── supabaseClient.js
│   │   ├── authListener.js
│   │   └── firebase.js
│   ├── styles/             # Shared color and font variables
│   ├── utils/              # Filtering, sorting, dates, status helpers
│   ├── App.jsx
│   ├── index.css
│   └── main.jsx            # Providers and application bootstrap
├── index.html
├── package.json
├── vite.config.js
├── vercel.json
└── eslint.config.js
```

## Prerequisites

- Node.js 20.19+ or a compatible release supported by Vite 7
- npm
- A Supabase project
- A configured Supabase database and avatar Storage bucket
- OAuth provider configuration for Google/GitHub sign-in

## Installation and Setup

1. Clone the repository:

   ```bash
   git clone <repository-url>
   cd focus-flow
   ```

2. Install dependencies:

   ```bash
   npm install
   ```

3. Configure Supabase.

   The active client is initialized in `src/services/supabaseClient.js`. The project currently embeds its Supabase URL and publishable key in source. For a production repository, move these values to Vite environment variables:

   ```js
   const supabaseUrl = import.meta.env.VITE_SUPABASE_URL;
   const supabaseKey = import.meta.env.VITE_SUPABASE_PUBLISHABLE_KEY;
   ```

4. Create the database tables and Storage bucket described below.

5. Enable email/password authentication in Supabase. Enable Google and GitHub providers if those sign-in options should be available.

6. Start the development server:

   ```bash
   npm run dev
   ```

## Environment Variables

The active Supabase client does not currently read environment variables. It uses values configured directly in `src/services/supabaseClient.js`.

The repository also references Firebase variables in `src/services/firebase.js`:

```env
VITE_FIREBASE_API_KEY=your_firebase_api_key
VITE_FIREBASE_AUTH_DOMAIN=your_project.firebaseapp.com
VITE_FIREBASE_PROJECT_ID=your_firebase_project_id
```

If the Supabase client is converted to environment-based configuration, use:

```env
VITE_SUPABASE_URL=https://<project-ref>.supabase.co
VITE_SUPABASE_PUBLISHABLE_KEY=your_supabase_publishable_key
```

Do not commit real secrets or a Supabase `service_role` key. Vite variables prefixed with `VITE_` are exposed to browser code.

## Supabase Data Model

The application queries these tables directly through the Supabase JavaScript client:

### `profiles`

| Column | Usage |
| --- | --- |
| `id` | Supabase auth user ID |
| `fullName` | Display name |
| `avatar` | Public avatar URL |

### `boards`

| Column | Usage |
| --- | --- |
| `id` | Board identifier |
| `title` | Board name |
| `dueDate` | Board due date |
| `userId` | Owner user ID |
| `created_at` | Creation timestamp |

### `lists`

| Column | Usage |
| --- | --- |
| `id` | List identifier |
| `title` | List name |
| `boardId` | Parent board |
| `order` | List display order |
| `type` | `todo`, `in-progress`, or `done` |

### `tasks`

| Column | Usage |
| --- | --- |
| `id` | Task identifier |
| `title` | Task title |
| `description` | Optional description |
| `priority` | `low`, `medium`, or `high` |
| `dueDate` | Task due date |
| `boardId` | Parent board |
| `listId` | Parent list |
| `userId` | Task owner |
| `orderIndex` | Position within a list |
| `createdAt` | Creation timestamp |
| `updatedAt` | Last update timestamp |

The relationships are board `1:N` lists and list `1:N` tasks. Supabase Row Level Security policies should enforce ownership for profiles, boards, lists, and tasks. Frontend route checks and user IDs do not replace database-level authorization.

The `avatars` Storage bucket should support the avatar upload and public-read behavior used by the profile page.

## Running the Project

### Development

```bash
npm run dev
```

Vite prints the local URL, commonly `http://localhost:5173`.

### Production Build

```bash
npm run build
```

The generated static site is written to `dist/`.

### Preview

```bash
npm run preview
```

### Lint

```bash
npm run lint
```

## Architecture and Workflow

`src/main.jsx` initializes the auth listener, Redux store, TanStack Query client, theme state, modal state, React Router, and global toast notifications.

### Authentication Flow

Supabase emits auth-state changes through `onAuthStateChange`. The listener maps the active session to the Redux auth slice and creates or updates the matching profile. Protected routes wait for the initial auth check and redirect unauthenticated users to `/login`.

### Data Flow

Feature hooks use TanStack Query for reads and mutations. Supabase API modules perform database and Storage operations. Successful mutations invalidate the affected board or task query keys so the UI refreshes. Redux is mainly responsible for authentication and sidebar state; most server data is cached by TanStack Query.

### Board Drag and Drop

The board page uses DnD Kit:

- Task moves update `listId` and `orderIndex`
- List moves update list `order`
- An optimistic board cache preview is applied during mutations
- TanStack Query restores or invalidates board data after completion

## Routes

| Route | Access | Purpose |
| --- | --- | --- |
| `/login` | Public only | Sign in |
| `/register` | Public only | Create an account |
| `/dashboard` | Protected | Summary and analytics |
| `/my-tasks` | Protected | Filtered task list |
| `/calender` | Protected | Calendar and due-date tasks |
| `/boards` | Protected | Board overview |
| `/board/:id` | Protected | Board kanban details |
| `/settings` | Protected | General preference UI |
| `/profile-settings` | Protected | Name and avatar settings |
| `/account-settings` | Protected | Account information and deletion |

The root route redirects `/` to `/dashboard`.

## Authentication and Authorization

Authentication is handled by Supabase Auth:

- Email/password auth
- Google OAuth
- GitHub OAuth
- Session persistence and auth-state subscriptions
- Logout
- Profile deletion and sign-out

Client-side authorization uses `ProtectedRoute` and `PublicRoute`. UI queries include the active user ID.

For production safety, Supabase Row Level Security policies must restrict reads and writes to the correct authenticated user. The account deletion implementation deletes the `profiles` row and signs out, but it does not implement verified server-side deletion of all auth and associated database data.

## API and External Integrations

This is a frontend application with direct Supabase SDK integration. There is no custom HTTP API server in the repository.

The integration uses:

- `auth.signUp`
- `auth.signInWithPassword`
- `auth.signInWithOAuth`
- `auth.signOut`
- `auth.onAuthStateChange`
- Supabase table queries for `profiles`, `boards`, `lists`, and `tasks`
- Supabase Storage uploads for avatars

OAuth redirect configuration uses `window.location.origin`. Add the deployed origin to the Supabase Auth provider settings.

Firebase packages and a Firebase initialization file exist, but no active application feature imports or uses that module.

## Deployment

### Vercel

The included `vercel.json` rewrites every request to `/`, allowing React Router browser routes to load after direct navigation or refresh.

Deploy with:

- Build command: `npm run build`
- Output directory: `dist`
- Framework preset: Vite

Before deployment:

1. Configure the active Supabase URL and key.
2. Add the deployed origin to Supabase Auth redirect settings.
3. Configure Google and GitHub OAuth callback URLs.
4. Create and secure the database tables and RLS policies.
5. Create the `avatars` Storage bucket and appropriate access policy.

For another static host, configure a SPA fallback that rewrites non-file routes to `index.html`.

## Available Scripts

| Command | Description |
| --- | --- |
| `npm run dev` | Start the Vite development server |
| `npm run build` | Create a production build |
| `npm run preview` | Preview the production build |
| `npm run lint` | Run ESLint |

## Current Limitations

- The Settings preference screen is largely static and does not persist selections.
- Password updates and two-factor authentication controls are UI placeholders.
- Account deletion does not confirm deletion of every associated auth/database record.
- The Supabase URL and publishable key are embedded in source instead of read from environment variables.
- Supabase RLS policies and OAuth provider configuration are deployment prerequisites and are not created by this repository.
- The Firebase module is present but unused.

## Future Improvements

- Move Supabase configuration fully to Vite environment variables
- Add and document database migrations and RLS policies
- Implement server-side account deletion
- Persist Settings preferences
- Implement password updates and multi-factor authentication
- Add authentication, routing, board-mutation, and drag-and-drop tests
- Improve loading, empty, and error states
- Add CI lint/build checks
- Add end-to-end deployment validation
