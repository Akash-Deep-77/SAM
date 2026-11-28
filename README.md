# SAM

SAM is an attendance-management system for institutes, faculty, and students. It includes a React web dashboard, an Expo React Native mobile app, and an Express/MongoDB API for authentication, institute administration, classes, sessions, timetables, and attendance.

## Stack

- **Languages:** JavaScript, JSX, CSS, HTML
- **Web:** React 18, Vite 5, React Router 6
- **Mobile:** Expo 54, React Native 0.81, React Navigation 7
- **Backend:** Node.js ES modules, Express 5
- **Database:** MongoDB with Mongoose 9
- **Notable libraries:** Axios, JWT, bcrypt, Socket.IO, AsyncStorage, MongoDB aggregation pagination

## How It's Organized

```text
backend/
  src/
    app.js              Express middleware and API route registration
    index.js            Environment loading, MongoDB connection, server startup
    controllers/        Institute, faculty, student, class, session, attendance logic
    routes/             REST route definitions
    models/             Mongoose models for users and attendance entities
    middlewares/        JWT authentication middleware
    db/                 MongoDB connection setup
    utils/              Shared backend utilities

website/
  src/
    api/                Axios client and API endpoint helpers
    context/            Authentication state
    pages/              Login, registration, password reset, dashboard pages
    main.jsx            React application entry point
    App.jsx             Protected and guest route definitions

mobileApp/
  src/
    screens/            Welcome, faculty, and student screens
    services/api.js     Shared Axios and AsyncStorage API client
  App.js                Navigation stacks and bottom tabs
```

## How It Fits Together

The React website and Expo app send Axios requests to the Express API. `backend/src/app.js` mounts institute, faculty, student, session, and attendance routers under `/api/v1/*`. The backend authenticates users with JWT middleware, then invokes Mongoose controllers and models to manage MongoDB records.

## How to Run It

### Prerequisites

- Node.js and npm
- MongoDB
- Expo CLI-compatible environment for the mobile app
- Android Studio, Xcode, Expo Go, or a supported browser

### Backend

Create `backend/.env`:

```env
MONGO_DB_URI=mongodb://127.0.0.1:27017
PORT=8000
JWT_SECRET=replace-with-a-secret
JWT_REFRESH_SECRET=replace-with-a-refresh-secret
```

The database name is currently fixed as `samdb` in `backend/src/constants.js`.

```bash
cd backend
npm install
npm run dev
```

The API starts on `http://localhost:8000` by default.

### Website

The website currently targets the backend at `http://localhost:8000`.

```bash
cd website
npm install
npm run dev
```

Open the Vite URL printed by the terminal, typically `http://localhost:5173`.

### Mobile App

The mobile client currently targets `[http://10.0.2.2:8000/api/v1](http://10.0.2.2:8000/api/v1)`, intended for the Android emulator. Update `mobileApp/src/services/api.js` to your backend address when testing on a physical device or iOS simulator.

```bash
cd mobileApp
npm install
npm start
```
