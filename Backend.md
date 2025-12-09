## Overview
* Stack: Node.js, Express.js, PostgreSQL
* Testing: Jest and Supertest
* Environment Variables: managed via .env (in project root, not committed to version control)

## Project Structure
* `backend/src/db.js` – Sets up the PostgreSQL connection pool using environment variables. Shared across the app.
* `backend/db_setup.js` – Script that resets the database, runs `database/schema.sql`, and populates `database/seeds.sql` for a consistent dev/test state.
* `backend/src/models/` – Contains database models (e.g., StudentModel.js, AccessModel.js) that encapsulate queries and data logic.
* `backend/src/routes/` – Defines API routes (e.g., students.js) and connects them to the appropriate model logic.
* `backend/tests/` – Jest test files for models and routes.
* `database/schema.sql` & `database/seeds.sql` – Define the database schema and initial mock data, respectively.
* `backend/server.js` - Backend entry point, sets up Express, connects routes, and starts the server.
* `backend/utils/ & backend/middleware/` - Backend authentication middleware that verifies user tokens and roles.

## Setup
It is recommended to build the entire project if you want to do frontend or backend development/testing. To do so, go to the project root and run:
```
npm run dev
```

Otherwise, if you want to only build the frontend, continue with the steps below.

1. Install dependencies:
```
npm install
```

2. Create a local database via a PostgreSQL client (i.e., `psql`)

3. Configure environment variables in a `.env` file in the root directory. Use `.env.example` as reference. `.env` is in `.gitignore` and should not be committed to version control.

## Development

1. Database setup for development:
```
npm run db:setup
```
This resets the database, building the tables from `schema.sql`, and populating with mock data from `seeds.sql`.

2. Start the server (development mode):
```
npm run dev
```

## Testing
Run tests using:
```
npm run tests
```
This runs Jest and ensures the database is seeded before testing.

## Related Documentation
* [API Routes](https://github.com/Keys-481/fa25-the-shire/wiki/API-Routes)
* [Database Schema](link-to-schema-wiki)