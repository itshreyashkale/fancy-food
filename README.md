# 🍔 FancyFood

**Your food cravings, made easy.**

FancyFood is a food-ordering application that lets you explore a menu, choose the items you love, and place orders in one convenient place.

## What you can do with FancyFood

- **Explore the menu** – Browse the available food items and discover what you would like to order.
- **Create an account** – Register for an account to access the ordering experience.
- **Sign in securely** – Log in to your account to continue.
- **Build your cart** – Add items to your cart and review your selection before checkout.
- **Place an order** – Continue through checkout to submit your order.
- **View your orders** – Visit your orders page to see your order history.

## How to use it

1. Open FancyFood.
2. Browse the menu and choose the food you want.
3. Add your selected items to the cart.
4. Review your cart and proceed to checkout.
5. Sign in or create an account when prompted.
6. Complete the checkout flow to place your order.
7. Return to your account's orders page to review your orders.

## Getting started

FancyFood is currently provided as a project that you can run locally.

### What you need

- Node.js 20.19 or newer
- npm
- MongoDB running locally or a MongoDB connection string

### 1. Get the project

Clone or download this repository, then open a terminal in the project folder.

### 2. Install the dependencies

Install the frontend dependencies from the project root:

```bash
npm install
```

Install the backend dependencies:

```bash
cd src/backend
npm install
```

### 3. Configure the backend

Inside `src/backend`, copy `.env.example` to a new file named `.env` and add your own configuration:

```env
MONGO_URI=your_mongodb_connection_string
JWT_SECRET=your_long_random_secret
PORT=5001
```

Keep your real `.env` file private. Do not upload it to GitHub or share your database credentials or JWT secret.

### 4. Start FancyFood

Run the backend from the project root in one terminal:

```bash
npm run server
```

In a second terminal, also from the project root, start the frontend:

```bash
npm run dev
```

Open the local address shown in the frontend terminal in your browser.

## A note about the project

FancyFood includes a React-based user interface and an Express/MongoDB backend. The application is intended to be run locally at present; a public live ordering URL is not provided here.

---

Made with ❤️ for food lovers.
