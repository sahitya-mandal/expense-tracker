# Expense Tracker

A full‑stack expense tracking application to record, categorize, and analyze personal expenses. This README describes how to set up, run, and contribute to the project.

## Features
- User authentication (register / login)
- Add, edit, delete expenses
- Categories and tags for expenses
- View expenses by date, category, or search
- Summary dashboard with totals and simple charts
- RESTful API backend and single‑page frontend
- Environment configuration for development and production

## Tech stack (typical)
- Frontend: React (Create React App / Vite), React Router, fetch/axios
- Backend: Node.js, Express
- Database: MongoDB (or another document DB)
- Authentication: JWT (stateless)
- Dev tooling: nodemon, concurrently, dotenv

## Repository structure (example)
- /client — React app (UI)
- /server — Express API
- /scripts — helper scripts (seed, migrations)
- README.md, .env.example, package.json, .gitignore

## Prerequisites
- Node.js (16+ recommended)
- npm or yarn
- MongoDB instance (local or cloud)

## Environment variables (.env.example)
SERVER
- PORT=5000
- MONGO_URI=mongodb://localhost:27017/expense-tracker
- JWT_SECRET=your_jwt_secret
- NODE_ENV=development

CLIENT
- REACT_APP_API_URL=http://localhost:5000/api

Copy `.env.example` to `.env` in the server (and client if present) and update values.

## Installation

1. Clone the repo
  git clone <repository-url>
  cd expense-tracker

2. Install dependencies
  - Server:
    cd server
    npm install
  - Client:
    cd ../client
    npm install

3. Configure environment variables
  - Create `.env` from `.env.example` for server and client.

## Running locally (development)
Option A — run server and client separately:
- Start server:
  cd server
  npm run dev
- Start client:
  cd client
  npm start

Option B — single command (if configured with concurrently):
cd root
npm run dev

The client should be available at http://localhost:3000 and API at http://localhost:5000 (adjust ports if different).

## Build for production
- Build client:
  cd client
  npm run build
- Serve static build from server or use separate hosting as configured.

## API (example endpoints)
- POST /api/auth/register — register user
- POST /api/auth/login — login, returns JWT
- GET /api/expenses — list expenses (auth)
- POST /api/expenses — create expense (auth)
- GET /api/expenses/:id — get single expense (auth)
- PUT /api/expenses/:id — update expense (auth)
- DELETE /api/expenses/:id — delete expense (auth)
- GET /api/categories — list categories (optional)

All protected routes require Authorization: Bearer <token> header.

## Database seeding
- A seed script may exist to populate example users and expenses:
  cd server
  npm run seed

## Testing
- Unit and integration tests depend on project setup (Jest, Supertest, React Testing Library). Run:
  cd server
  npm test
  cd ../client
  npm test

## Deployment
- Create production build of client and serve via server or host separately.
- Set environment variables in your hosting environment (Heroku, Vercel, AWS).
- Use a managed MongoDB service (MongoDB Atlas) for production.

## Security notes
- Keep JWT secret and DB credentials out of source control.
- Use HTTPS in production.
- Implement rate limiting and input validation on public APIs.

## Contributing
- Fork the repository, create a feature branch, and open a pull request.
- Follow coding standards and add tests for new functionality.
- Update README and documentation when adding features.

## Troubleshooting
- Connection errors: verify MONGO_URI and that MongoDB is reachable.
- Auth errors: ensure JWT_SECRET matches between environments.
- Port conflicts: change PORT in .env.

## License
MIT — see LICENSE file.

## Contact
For issues or questions, open an issue in the repository.
