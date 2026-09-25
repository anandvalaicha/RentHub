# RentHub
<<<<<<< HEAD

RentHub is a full-stack web application starter built with a React frontend and an Express backend. The project is organized into two main parts:

- `frontend/` — Vite + React app for the user interface
- `backend/` — Express API server for business logic and data endpoints

## Tech Stack

### Frontend

- React 19
- Vite
- Tailwind CSS

### Backend

- Node.js
- Express 5
- CORS
- dotenv

## Project Structure

```bash
RentHub/
├── backend/
│   ├── src/
│   │   ├── app.js
│   │   └── server.js
│   ├── package.json
│   └── package-lock.json
├── frontend/
│   ├── src/
│   ├── public/
│   ├── index.html
│   ├── package.json
│   └── vite.config.js
├── README.md
└── .gitignore
```

## Prerequisites

Before running the project, make sure you have installed:

- Node.js (v18 or newer recommended)
- npm

## Installation

### 1. Install backend dependencies

```bash
cd backend
npm install
```

### 2. Install frontend dependencies

```bash
cd ../frontend
npm install
```

## Running the Project

### Start the backend

```bash
cd backend
npm run dev
```

The backend server runs on:

- http://localhost:3000

Health check endpoint:

- http://localhost:3000/api/health

### Start the frontend

```bash
cd frontend
npm run dev
```

The frontend development server runs on:

- http://localhost:5173

## Available Scripts

### Backend

```bash
npm run dev
```

Runs the API with Nodemon for auto-reloading.

```bash
npm start
```

Starts the server in production mode.

### Frontend

```bash
npm run dev
```

Starts the Vite development server.

```bash
npm run build
```

Builds the app for production.

```bash
npm run preview
```

Previews the production build locally.

## Notes

This repository currently includes a starter setup for a rental platform project. The backend exposes a simple health endpoint, and the frontend is a Vite React app with default starter content. You can extend both sides to add real features such as property listings, booking flows, authentication, and database integration.

## Future Enhancements

Potential ideas for expanding the project include:

- Property listing pages
- Search and filter functionality
- Booking and reservation logic
- User authentication
- Admin dashboard
- Database integration with MongoDB or PostgreSQL
- Payment integration

## License

This project is currently unlicensed unless you add a custom license file.
=======
Full-stack real estate rental management platform built with Node.js, TypeScript, React and PostgreSQL.
>>>>>>> 28f1047963010ab6a1c371dd116655032b377af2
