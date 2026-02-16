# QuickTasks

A minimal MERN-style TODO app (React + Express + MongoDB) - front-end in client/, back-end in server/.

**Tech stack**
- **Frontend:** React, Vite, TailwindCSS, Axios
- **Backend:** Node.js, Express, Mongoose
- **DB:** MongoDB (connection via MONGO_URI)

**Features**
- Create, read, update and delete tasks
- Simple JSON REST API at /api/tasks

**Prerequisites**
- Node.js (16+ recommended)
- pnpm or npm
- A running MongoDB instance (URI available as MONGO_URI)

**Quick Setup**

1. Start the server

```bash
cd server
pnpm install
# or: npm install

# create a .env file with MONGO_URI (see below)
pnpm dev
# or: npm run dev
```

2. Start the client

```bash
cd client
pnpm install
pnpm dev
# or: npm run dev
```

The frontend runs via Vite (default port 5173). The server defaults to port 5000.

**Environment variables (server/.env)**
- MONGO_URI - MongoDB connection string (required)
- PORT - optional server port (defaults to 5000)

Example .env (server/.env):

```
MONGO_URI=mongodb+srv://<user>:<pass>@cluster0.mongodb.net/quicktasks?retryWrites=true&w=majority
PORT=5000
```

**Available Scripts**
- See [client/package.json](client/package.json) and [server/package.json](server/package.json)

Common commands:

```bash
# Run client dev server
cd client && pnpm dev

# Build client for production
cd client && pnpm build

# Run server in dev (nodemon)
cd server && pnpm dev
```

**API**

Base URL: http://localhost:5000/api/tasks (server default)

- GET /api/tasks — list all tasks
- POST /api/tasks — create a task (JSON body: { "text": "Buy milk", "completed": false })
- PUT /api/tasks/:id — update a task (partial or full JSON body)
- DELETE /api/tasks/:id — delete a task

Response format is JSON. The server routes are defined in server/Routes/taskRoutes.js, implemented in server/controllers/taskController.js.

**Project structure (high level)**
- client/ — React app (pages in src/pages, components in src/components, src/services/api.js handles HTTP)
- server/ — Express API, MongoDB models in server/Models

**Development Notes**
- The server uses cors() and accepts JSON bodies (express.json()).
- The Mongoose Task model has fields text (String) and completed (Boolean).

**Next steps / Suggestions**
- Add README badges, tests, and CI workflow
- Add Dockerfiles for easier local dev

**License**
- MIT (add a LICENSE file if desired)
