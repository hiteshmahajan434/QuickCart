<div align="center">

# 🛒 QuickCart

### A Full-Stack MERN Grocery E-Commerce Platform

QuickCart is a feature-rich grocery shopping platform that connects customers with a seamless shopping experience — from browsing fresh produce to secure checkout. Sellers get a full-featured dashboard to manage inventory and track orders.

</div>

---

## ✨ Features

### 👤 Customer
- **Auth** — Register & login with secure JWT tokens stored in HTTP-only cookies
- **Browse** — Explore products by category with offer highlights
- **Cart** — Add, remove, and update item quantities in real-time
- **Addresses** — Save and manage multiple delivery addresses
- **Checkout** — Pay via Cash on Delivery (COD) or Stripe Online Payment
- **Orders** — View order history with live payment status updates (via Stripe webhooks)

### 🏪 Seller / Admin
- **Secure Login** — Environment-variable–based credentials for admin access
- **Product Management** — Add, edit, and delete products with images (hosted on Cloudinary)
- **Order Overview** — View all customer orders along with payment status

---

## 🛠️ Tech Stack

| Layer | Technology |
|-------|-----------|
| **Frontend** | React 18 + Vite, Tailwind CSS v4 |
| **Backend** | Node.js, Express.js |
| **Database** | MongoDB Atlas with Mongoose ODM |
| **Authentication** | JWT + HTTP-only Cookies |
| **Image Storage** | Cloudinary |
| **Payments** | Stripe Checkout + Webhooks |
| **Frontend Hosting** | Vercel |
| **Backend Hosting** | Render |

---

## 📁 Project Structure

```
QuickCart/
├── client/                  # React + Vite frontend
│   ├── src/
│   │   ├── assets/          # Static images & screenshots
│   │   ├── components/      # Reusable UI components
│   │   ├── pages/           # Page-level components
│   │   └── context/         # React context (cart, auth, etc.)
│   └── package.json
│
└── server/                  # Node.js + Express backend
    ├── controllers/         # Route handler logic
    ├── models/              # Mongoose data models
    ├── routes/              # API route definitions
    ├── middleware/           # Auth & error handling
    └── package.json
```

---

## 🚀 Getting Started

### Prerequisites

- [Node.js](https://nodejs.org/) v18+
- [MongoDB Atlas](https://www.mongodb.com/cloud/atlas) account
- [Cloudinary](https://cloudinary.com/) account
- [Stripe](https://stripe.com/) account

### 1. Clone the Repository

```bash
git clone https://github.com/hiteshmahajan434/QuickCart.git
cd QuickCart
```

### 2. Set Up the Server

```bash
cd server
npm install
```

Create a `.env` file in the `server/` directory:

```env
PORT=4000
MONGODB_URI=your_mongodb_atlas_connection_string

JWT_SECRET=your_jwt_secret_key

CLOUDINARY_CLOUD_NAME=your_cloudinary_cloud_name
CLOUDINARY_API_KEY=your_cloudinary_api_key
CLOUDINARY_API_SECRET=your_cloudinary_api_secret

STRIPE_SECRET_KEY=your_stripe_secret_key
STRIPE_WEBHOOK_SECRET=your_stripe_webhook_secret

SELLER_EMAIL=admin@example.com
SELLER_PASSWORD=your_admin_password
```

Start the server:

```bash
npm run dev
```

### 3. Set Up the Client

```bash
cd ../client
npm install
```

Create a `.env` file in the `client/` directory:

```env
VITE_BASE_URL=http://localhost:4000
VITE_STRIPE_PUBLIC_KEY=your_stripe_publishable_key
```

Start the frontend:

```bash
npm run dev
```

The app will be available at `http://localhost:5173`.

---

## 💳 Stripe Webhook Setup (Local Development)

To test Stripe webhooks locally, use the [Stripe CLI](https://stripe.com/docs/stripe-cli):

```bash
stripe listen --forward-to localhost:4000/api/stripe/webhook
```

Copy the webhook signing secret shown in the terminal and add it as `STRIPE_WEBHOOK_SECRET` in your `.env`.

---

## 🌐 Deployment

| Service | Platform |
|---------|----------|
| Frontend | [Vercel](https://vercel.com/) |
| Backend | [Render](https://render.com/) |
| Database | [MongoDB Atlas](https://www.mongodb.com/cloud/atlas) |
| Images | [Cloudinary](https://cloudinary.com/) |

Set the appropriate environment variables in your hosting dashboards and update `VITE_BASE_URL` in the client to point to your deployed backend URL.

---