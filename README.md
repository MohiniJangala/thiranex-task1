# Personal Portfolio Website

A full-stack personal portfolio for showcasing profile details, projects, skills, and contact links. The frontend is built with React, HTML, CSS, and JavaScript. The backend is an Express.js API. Project details are stored in MongoDB when configured, with a local JSON datastore fallback so the project runs immediately during review.

## Features

- Responsive portfolio UI with profile, skills, projects, and contact sections
- Express.js REST API for profile, skills, and projects
- MongoDB database support through `MONGODB_URI`
- Local seeded datastore fallback for easy setup
- Deployable frontend/backend structure for Vercel, Netlify, Render, or Heroku-style hosting

## Tech Stack

- Frontend: React.js, Vite, CSS
- Backend: Node.js, Express.js
- Database: MongoDB, with local JSON fallback
- Icons: Lucide React

## Run Locally

```bash
npm install
npm run dev
```

Frontend: `http://127.0.0.1:5173`

Backend: `http://127.0.0.1:4000`

## MongoDB Setup

Create a `.env` file from `.env.example` and set:

```bash
PORT=4000
MONGODB_URI=mongodb://127.0.0.1:27017
MONGODB_DB=portfolio
```

If MongoDB is unavailable, the server automatically uses `server/data/portfolio.local.json`.

## API Endpoints

- `GET /api/health`
- `GET /api/profile`
- `GET /api/projects`
- `GET /api/skills`
- `POST /api/projects`

## Deployment

For a simple deployment, host the React frontend on Vercel or Netlify and the Express API on Render, Railway, or Heroku. Set `VITE_API_BASE` in the frontend environment to the deployed backend URL.

For a combined deployment on Render, use the included `render.yaml` blueprint. The service builds the React app and then Express serves both the API and `dist` frontend:

```bash
npm run build
npm start
```

The API can be deployed with the same environment variables from `.env.example`.
