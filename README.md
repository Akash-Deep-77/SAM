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
