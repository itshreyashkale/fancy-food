# 🍔 FancyFood — Full-Stack Food Ordering App

FancyFood is a full-stack food ordering application. The repository contains the React frontend and Express/MongoDB backend in one place.

## Project structure

```text
fancy-food/
├── public/
├── src/                    # React frontend
│   ├── api/
│   ├── components/
│   ├── context/
│   ├── pages/
│   └── backend/            # Express backend
│       ├── src/
│       │   ├── config/
│       │   ├── controllers/
│       │   ├── middleware/
│       │   ├── models/
│       │   ├── routes/
│       │   ├── app.js
│       │   └── server.js
│       ├── .env.example
│       └── package.json
├── package.json
└── vite.config.js
```

## Tech stack

**Frontend:** React, Vite, Tailwind CSS, Framer Motion, React Router, Context API.

**Backend:** Node.js, Express, MongoDB, Mongoose, JWT, bcrypt.

## Requirements

- Node.js 20.19+ (required by the current backend dependency versions)
- npm
- MongoDB instance

## Setup

### 1. Install frontend dependencies

From the repository root:

```bash
npm install
```

### 2. Configure the backend

```bash
cd src/backend
npm install
```

Copy `.env.example` to `.env` in `src/backend` and configure your values:

```env
MONGO_URI=mongodb://127.0.0.1:27017/fancyfood
JWT_SECRET=replace_with_a_long_random_secret
PORT=5001
```

Never commit the real `.env` file or expose your database credentials or JWT secret.

### 3. Run the application

Open two terminals from the repository root.

**Terminal 1 — backend:**

```bash
npm run server
```

**Terminal 2 — frontend:**

```bash
npm run dev
```

Vite serves the frontend and proxies `/api` requests to the Express server at `http://localhost:5001`.

## Available scripts

| Command | Description |
| --- | --- |
| `npm run dev` | Start the frontend development server |
| `npm run build` | Build the frontend for production |
| `npm run lint` | Run ESLint |
| `npm run server` | Start backend in development mode |
| `npm run server:start` | Start backend in production mode |

## API endpoints

- `GET /` — backend health check
- `POST /api/auth/register` — register a user
- `POST /api/auth/login` — login
- `GET /api/products` — retrieve products
- `POST /api/products` — create a product
- `POST /api/orders` — place an authenticated order
- `GET /api/orders` — retrieve the authenticated user's orders
