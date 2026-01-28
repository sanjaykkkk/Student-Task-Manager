# Student Task Manager

A minimal full-stack app that lets students capture homework or study todos. The backend stores tasks in a local JSON file, while the React frontend provides an approachable interface to add items and mark them as done.

## Features
- Add plain-text tasks with a single click
- Persist data through a lightweight Express API that reads/writes `Backend/tasks.json`
- Toggle completion state locally for quick visual feedback
- Responsive card-style UI using Tailwind utility classes

## Tech Stack
- **Frontend**: React 19 + Vite, Tailwind CSS (utility-first styling)
- **Backend**: Node.js, Express 5, CORS middleware
- **Data store**: Local JSON file (`Backend/tasks.json`) for quick prototyping

## Project Structure
```
StudentTaskManager/
├─ Backend/
│  ├─ server.js          # Express API (GET /tasks, POST /add-task)
│  ├─ tasks.json         # Simple JSON data store
│  └─ package.json       # Backend dependencies (express, cors)
├─ Frontend/
│  ├─ src/               # React app (TaskInput, TaskList, TaskItem)
│  ├─ package.json       # Vite + React + Tailwind deps
│  └─ README.md          # Vite template README (legacy)
└─ README.md             # You are here
```

## Prerequisites
- Node.js 18+ (to ensure compatibility with both Express 5 and Vite 7)
- npm 9+ (ships with Node 18)

## Setup & Run
1. **Install dependencies**
   ```bash
   # Backend deps
   cd Backend
   npm install

   # Frontend deps
   cd ../Frontend
   npm install
   ```
2. **Start the backend API**
   ```bash
   cd Backend
   node server.js
   ```
   The server listens on `http://localhost:5000` and serves `/tasks` + `/add-task`.
3. **Start the frontend dev server**
   ```bash
   cd Frontend
   npm run dev
   ```
   Vite prints a local URL (default `http://localhost:5173`). Open it in a browser while the backend is running to avoid CORS/network errors.

## Available Scripts
### Backend
- `node server.js` – runs the Express server

### Frontend
- `npm run dev` – Vite dev server with React Fast Refresh
- `npm run build` – production build
- `npm run preview` – preview built assets locally
- `npm run lint` – lint with ESLint 9

## API Reference
| Method | Endpoint      | Body Example                             | Description                |
|--------|---------------|------------------------------------------|----------------------------|
| GET    | `/tasks`      | _None_                                   | Retrieves all stored tasks |
| POST   | `/add-task`   | `{ "id": 123, "text": "Read chapter 5" }` | Appends a new task entry   |

> ⚠️ The backend currently keeps tasks in memory via `tasks.json`. Restarting the server preserves data, but manual edits require valid JSON syntax.

## Future Enhancements
- Persist completion state in the backend (currently toggling is frontend-only)
- Add DELETE and PUT endpoints for full CRUD
- Integrate a real database (SQLite, MongoDB, etc.) for multi-user scenarios
- Include user authentication for personal task lists

## Troubleshooting
- **CORS or network errors**: Ensure the backend is running before the React app attempts to fetch.
- **Port conflicts**: Adjust `PORT` in `Backend/server.js` or run with `PORT=xxxx node server.js` (requires minor code changes).
- **Stale data**: Delete or edit `Backend/tasks.json` to reset sample tasks.
