## Overview
* Stack: React, Vite, React Router
* Styling: Global CSS
* Auth & State: Custom `AuthProvider` context with role-based `ProtectedRoute`
* HTTP: Centralized API wrapper in `apiClient.js` for callign the express backend
* Testing: Playwright end-to-end tests

## Project Structure
* `frontend/index.html` - Vite HTML entry file.
* `frontend/src/main.jsx` - React entry point, mounts `<App />` and warps it with providers (e.g., `AuthProvider`).
* `frontend/src/App.jsx` - Root component that wires up routing and shared layout.
* `frontend/src/routes/`
  * `AppRoutes.jsx` - Declares the main route tree (login, dashboards, reports, notifications, etc.).
  * `ProtectedRoute.jsx` - Wraps routes that require authentication and enforces role-based access
* `frontend/src/auth/AuthProvider.jsx` - Provides authentication context (current user, token, login/logout functionality) and exposes it via React context hooks.

## Setup
It is recommended to build the entire project if you want to do frontend or backend development/testing. To do so, go to the project root and run:
```
npm run dev
```

Otherwise, if you want to only build the frontend, continue with the steps below.

1. Navigate to the frontend directory:
```
cd frontend
```

2. Install dependencies:
```
npm install
```

3. Configure environment variables in a `.env` file in the root directory. Use `.env.example` as reference. `.env` is in `.gitignore` and should not be committed to version control.

## Development
1. Start the frontend dev server:
```
cd frontend
npm run dev
```
This runs the Vite dev server (typically on `http://localhost:5173` by default).

2. Make sure the backend server is also running, so API requests from the frontend can succeed.
The frontend will call the backend through `apiClient.js` using the configured base URL/proxy.

3. Open the app in your browser at the dev server URL. Log in using one of the seeded users to see the different dashboards (seeded users can be found in `database/seeds.sql` at the `INSERT INTO users` section).

## Testing
End-to-end tests use Playwright and live against a running instance of the frontend (and backend).
1. Ensure backend and frontend are running.

2. From the frontend/ directory, run:
```
npm run test
```

3. To create a production build of the frontend:
```
cd frontend
npm run build
```

To preview the built frontend locally:
```
cd frontend
npm run preview
```

## Related Documentation
* [Component Hierarchy](https://github.com/Keys-481/fa25-the-shire/wiki/Component-Hierarchy)