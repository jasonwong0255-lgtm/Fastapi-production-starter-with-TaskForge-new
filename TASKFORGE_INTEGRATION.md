# TaskForge integration

TaskForge is integrated as an isolated FastAPI sub-application at `/taskforge`, preserving the production starter's async PostgreSQL, Redis, JWT, and user API architecture. TaskForge's existing data model remains in its own SQLite database so it does not conflict with the starter's SQLAlchemy models.

## Run
Start the backend using the production starter's normal instructions. The application lifespan initializes TaskForge's SQLite demo data at `data/taskforge.db` relative to the working directory. The TaskForge API is available at `/taskforge` and its OpenAPI docs at `/taskforge/docs`.

The React/Vite frontend is in `frontend/`. Run `npm install`, set `VITE_API_BASE_URL=http://127.0.0.1:8000/taskforge` in `frontend/.env`, and run `npm run dev`. Adjust the port as needed.

Demo login: `demo@taskforge.dev` / `demo1234`. Set `TASKFORGE_DEMO_EMAIL`, `TASKFORGE_DEMO_PASSWORD`, and `TASKFORGE_DEMO_TOKEN` before any shared deployment. Seeded records are simulated demo data.
