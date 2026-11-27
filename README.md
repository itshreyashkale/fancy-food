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

<img width="1850" height="770" alt="FancyFood website screenshot" src="https://github.com/user-attachments/assets/ef3a8d9f-9264-4ea2-9284-204347fb2682" />

## 🚀 Getting Started — Frontend

From the project root, install the frontend dependencies and start the development server:

```bash
npm install
npm run dev
```

---

# ⚙️ Backend Setup

The backend is included in this same repository under `src/backend/`. You do not need to clone a separate backend repository.

## Backend technologies

- Node.js
- Express.js
- MongoDB
- Mongoose
- JWT
- bcrypt

## Backend installation

Open a terminal in the project root and install the backend dependencies:

```bash
cd src/backend
npm install
```

## Environment configuration

Inside `src/backend/`, copy `.env.example` and rename the copy to `.env`.

Add your own MongoDB connection string and a strong JWT secret:

```env
MONGO_URI=your_mongodb_connection_string
JWT_SECRET=your_long_random_secret
PORT=5001
```

Keep your actual `.env` file private. Never commit database credentials or JWT secrets to GitHub.

## Run the full application

Start the backend from the project root in the first terminal:

```bash
npm run server
```

Start the frontend from the project root in a second terminal:

```bash
npm run dev
```

The frontend uses the Vite development proxy to send `/api` requests to the backend running at `http://localhost:5001`.

## Available commands

| Command | Purpose |
| --- | --- |
| `npm run dev` | Start the frontend development server |
| `npm run build` | Build the frontend for production |
| `npm run lint` | Run frontend lint checks |
| `npm run server` | Start the backend in development mode |
| `npm run server:start` | Start the backend in production mode |

