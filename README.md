# PlagGuard — Plagiarism Detection Platform

PlagGuard is a full-stack web application that detects content similarity against live news articles using AI. Users search for reference articles, submit their text for analysis, and optionally paraphrase flagged content after signing in.

## Tech Stack

| Layer    | Technology                                      |
|----------|-------------------------------------------------|
| Frontend | React 18, React Router 6, Tailwind CSS, Axios   |
| Backend  | Node.js, Express 4, MongoDB, Mongoose           |
| AI       | OpenAI GPT-4o-mini                              |
| News     | [NewsAPI](https://newsapi.org/)                 |

## Requirements

| Tool   | Version              |
|--------|----------------------|
| Node.js| **18.x – 22.x** (LTS recommended) |
| npm    | **9.x or higher**    |
| MongoDB| 6.x or higher (local or Atlas) |

Use the included `.nvmrc` to match the Node version:

```bash
nvm use
```

## Project Structure

```
Plagiarism-Detection-Project/
├── plagiarism-backend/          # Express REST API
│   ├── config/                  # Database, OpenAI, env validation
│   ├── controllers/             # Route handlers
│   ├── middlewares/             # JWT authentication
│   ├── models/                  # Mongoose schemas
│   ├── routes/                  # API route definitions
│   └── server.js                # Entry point
│
├── plagiarism-frontend/         # React SPA
│   ├── public/                  # Static assets
│   └── src/
│       ├── api/                 # Axios client
│       ├── config/              # Constants and endpoints
│       ├── context/             # Auth context provider
│       └── components/
│           ├── auth/            # Sign in / sign up
│           ├── layout/          # Header, footer
│           ├── pages/           # Static content pages
│           └── plagiarism/      # Core feature components
│
├── .nvmrc                       # Node version pin
└── README.md
```

## Getting Started

### 1. Clone and install dependencies

```bash
# Backend
cd plagiarism-backend
npm install

# Frontend
cd ../plagiarism-frontend
npm install
```

### 2. Configure environment variables

**Backend** — copy the example file and fill in your values:

```bash
cd plagiarism-backend
cp .env.example .env
```

| Variable        | Description                              |
|-----------------|------------------------------------------|
| `PORT`          | API server port (default: `5000`)        |
| `CLIENT_URL`    | Frontend origin for CORS (default: `http://localhost:3000`) |
| `MONGODB_URI`   | MongoDB connection string                |
| `JWT_SECRET`    | Secret for signing JWT tokens            |
| `OPENAI_API_KEY`| OpenAI API key                           |
| `NEWSAPI_KEY`   | NewsAPI key from [newsapi.org](https://newsapi.org/register) |

**Frontend** — copy the example file:

```bash
cd plagiarism-frontend
cp .env.example .env
```

| Variable             | Description                                              |
|----------------------|----------------------------------------------------------|
| `REACT_APP_API_URL`  | Leave empty in development (uses CRA proxy). Set to your deployed API URL in production. |

### 3. Start MongoDB

Ensure MongoDB is running locally, or use a MongoDB Atlas connection string in `MONGODB_URI`.

### 4. Run the application

Open two terminals:

```bash
# Terminal 1 — Backend (port 5000)
cd plagiarism-backend
npm run dev

# Terminal 2 — Frontend (port 3000)
cd plagiarism-frontend
npm start
```

Open [http://localhost:3000](http://localhost:3000) in your browser.

## API Endpoints

| Method | Endpoint                              | Auth     | Description                    |
|--------|---------------------------------------|----------|--------------------------------|
| GET    | `/api/health`                         | No       | Health check                   |
| POST   | `/api/auth/signup`                    | No       | Register a new user            |
| POST   | `/api/auth/signin`                    | No       | Sign in and receive JWT        |
| POST   | `/api/articles/fetch-articles`        | No       | Fetch news articles by topic   |
| POST   | `/api/plagiarism/check-plagiarism-all`| No       | Check text against articles    |
| POST   | `/api/paraphrase/paraphrase-text`     | **Yes**  | Paraphrase flagged content     |

## Production Build

```bash
# Build frontend
cd plagiarism-frontend
npm run build

# Serve backend (set NODE_ENV=production and all env vars)
cd ../plagiarism-backend
npm start
```

Deploy the `plagiarism-frontend/build` folder to any static host (Netlify, Vercel, S3, etc.) and set `REACT_APP_API_URL` to your deployed backend URL before building.

## Scripts

### Backend (`plagiarism-backend`)

| Script  | Command           | Description              |
|---------|-------------------|--------------------------|
| `start` | `node server.js`  | Run production server    |
| `dev`   | `nodemon server.js`| Run with hot reload     |

### Frontend (`plagiarism-frontend`)

| Script  | Command                    | Description           |
|---------|----------------------------|-----------------------|
| `start` | `react-scripts start`      | Development server    |
| `build` | `react-scripts build`      | Production build      |
| `test`  | `react-scripts test`       | Run test suite        |

## License

ISC

## Troubleshooting

### `npm install` fails on Windows / OneDrive

If you see `EPERM` or `UNKNOWN` rename errors during `npm install`, OneDrive file syncing may be locking `node_modules`. Either:

- Pause OneDrive sync temporarily, or
- Move the project to a local folder outside OneDrive (e.g. `C:\Projects\`)

Then delete `node_modules` and run `npm install` again.

### Backend exits immediately on start

The server validates all required environment variables at startup. Ensure your `plagiarism-backend/.env` includes every key listed in `.env.example`, especially `NEWSAPI_KEY`.

### CORS errors in the browser

Set `CLIENT_URL` in the backend `.env` to match your frontend URL (default: `http://localhost:3000`). For multiple origins, use a comma-separated list.

### Old package-lock registry errors

If `npm install` fails with authentication errors referencing a private registry, delete `package-lock.json` and run `npm install` again. The project includes `.npmrc` files pointing to the public npm registry.
