# React + Vite

This template provides a minimal setup to get React working in Vite with HMR and some ESLint rules.

Currently, two official plugins are available:

- [@vitejs/plugin-react](https://github.com/vitejs/vite-plugin-react/blob/main/packages/plugin-react) uses [Babel](https://babeljs.io/) (or [oxc](https://oxc.rs) when used in [rolldown-vite](https://vite.dev/guide/rolldown)) for Fast Refresh
- [@vitejs/plugin-react-swc](https://github.com/vitejs/vite-plugin-react/blob/main/packages/plugin-react-swc) uses [SWC](https://swc.rs/) for Fast Refresh

## React Compiler

The React Compiler is not enabled on this template because of its impact on dev & build performances. To add it, see [this documentation](https://react.dev/learn/react-compiler/installation).

## Expanding the ESLint configuration

If you are developing a production application, we recommend using TypeScript with type-aware lint rules enabled. Check out the [TS template](https://github.com/vitejs/vite/tree/main/packages/create-vite/template-react-ts) for information on how to integrate TypeScript and `typescript-eslint`.

---

# 🍔 FancyFood — MERN Food Ordering App

FancyFood is a full-stack food ordering web application built using the MERN stack.  
It allows users to browse food items, add them to cart, place orders, and track their orders — all with a modern UI and secure authentication.

---

## ✨ Features

- User Authentication (JWT)
- Add to Cart & Cart Persistence
- Secure Checkout Flow
- Order Placement & Order History
- Protected Routes
- Responsive & Modern UI
- Smooth Animations with Framer Motion

---

## 🛠 Tech Stack

### Frontend
- React (Vite)
- Tailwind CSS
- Framer Motion
- React Router
- Context API

### Backend
- Node.js
- Express.js
- MongoDB
- Mongoose
- JWT Authentication

---

## 🔐 Authentication

- JWT-based authentication
- Protected routes on frontend & backend
- Persistent login using localStorage

---

## 🖥️ Frontend Screenshots

<img width="1895" height="812" alt="FancyFood website screenshot" src="https://github.com/user-attachments/assets/21d79d10-9fbb-4847-ab8f-e0cec7cbdcad" />

<img width="1850" height="770" alt="FancyFood website screenshot" src="https://github.com/user-attachments/assets/be2591de-abb4-44f5-b4ca-16a636027070" />

## 🚀 Getting Started — Frontend

From the project root, install dependencies and start the frontend development server:

```bash
npm install
npm run dev
```

---

# ⚙️ Backend Setup

The backend is now included in this same repository under `src/backend/`. You do not need a separate backend repository.

## Backend technology stack

- Node.js
- Express.js
- MongoDB
- Mongoose
- JWT authentication
- bcrypt

## Requirements

- Node.js 20.19 or newer
- npm
- A running MongoDB instance or MongoDB connection string

## Install backend dependencies

From the project root:

```bash
cd src/backend
npm install
```

## Configure environment variables

Inside `src/backend/`, copy `.env.example` to a new file named `.env`.

Add your own values:

```env
MONGO_URI=your_mongodb_connection_string
JWT_SECRET=your_long_random_secret
PORT=5001
```

Keep your real `.env` file private. Never commit database credentials or JWT secrets to GitHub.

## Run the full application

Open two terminals in the project root.

**Terminal 1 — start the backend:**

```bash
npm run server
```

**Terminal 2 — start the frontend:**

```bash
npm run dev
```

The Vite development server proxies frontend `/api` requests to the backend at `http://localhost:5001`.

## Available commands

| Command | Description |
| --- | --- |
| `npm run dev` | Start the frontend development server |
| `npm run build` | Build the frontend for production |
| `npm run lint` | Run frontend lint checks |
| `npm run server` | Start the backend in development mode |
| `npm run server:start` | Start the backend in production mode |

