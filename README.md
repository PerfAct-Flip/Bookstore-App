# 📚 Bookstore E-Commerce Application

A high-performance, full-stack e-commerce solution built with the **MERN stack**. This project features a unified backend architecture that serves both a high-conversion Web interface and a feature-rich Mobile application.

---

## 🏗 System Overview

The application is architected to handle cross-platform data synchronization, ensuring that user authentication and product data remain consistent across all devices.

* **🌐 Web Application:** Developed with **React**, focusing on a seamless shopping cart and checkout experience.
* **📱 Mobile Application:** Developed with **React Native (Expo)**, featuring a specialized "Favourites" system for on-the-go browsing.
* **🖥 Backend API:** A **RESTful Node.js/Express** server that acts as the central intelligence hub.
* **🗄 Database:** **MongoDB** using Mongoose ODM for flexible and scalable data modeling.

---

## 🚀 Key Features

### 🔐 Authentication & Security

* **JWT Implementation:** Secure, stateless authentication using JSON Web Tokens.
* **Identity Protection:** Industry-standard password hashing via `bcrypt`.
* **Route Guarding:** Middleware-protected endpoints to ensure data privacy.

### 📦 Product Engine

* Real-time fetching of book catalogs from MongoDB.
* Detailed view for individual items including descriptions and pricing.
* Unified API integration for both React and React Native.

### ❤️ Mobile Exclusive: Favourites

* Personalized wishlist functionality.
* Persistence of user-specific "liked" items.

### 🛒 Web Exclusive: Cart System

* Dynamic "Add to Cart" and "Remove" logic.
* Persistent cart state during the session.
* Mock checkout flow for demonstration purposes.

---

## 🛠 Tech Stack

| Layer | Technology |
| --- | --- |
| **Frontend (Web)** | React, React Router, Axios |
| **Mobile** | React Native, Expo, AsyncStorage |
| **Backend** | Node.js, Express.js |
| **Database** | MongoDB, Mongoose |
| **Auth/Security** | JWT, Bcrypt |

---

## 📁 Project Structure

```text
bookstore-project/
├── backend/          # Express API & Database Models
├── web/              # React.js Frontend
├── mobile/           # React Native (Expo) App
└── README.md         # Documentation

```

---

## ⚙️ Setup Instructions

### 1️⃣ Backend Setup

1. **Navigate:** `cd backend`
2. **Install:** `npm install`
3. **Environment:** Create a `.env` file in the `/backend` directory:
```env
PORT=5000
MONGO_URI=your_mongodb_connection_string
JWT_SECRET=your_secret_key

```


4. **Seed Data (Optional):** `npm run seed`
5. **Run:** `npm run dev` (Runs at `http://localhost:5000`)

### 2️⃣ Web Setup

1. **Navigate:** `cd web`
2. **Install:** `npm install`
3. **Run:** `npm start` (Runs at `http://localhost:3000`)

### 3️⃣ Mobile Setup

1. **Navigate:** `cd mobile`
2. **Install:** `npm install`
3. **Run:** `npx expo start`
4. **Connect:** Scan the QR code using the **Expo Go** app on iOS or Android.

---

## 📡 API Overview

### 🔑 Authentication

| Method | Endpoint | Description |
| --- | --- | --- |
| `POST` | `/api/auth/register` | User Registration |
| `POST` | `/api/auth/login` | User Login / Token Generation |

### 📖 Products & Logic

| Method | Endpoint | Platform | Description |
| --- | --- | --- | --- |
| `GET` | `/api/products` | Both | Fetch all books |
| `POST` | `/api/cart` | Web | Update shopping cart |
| `POST` | `/api/favourites` | Mobile | Update user wishlist |

---

## 🧪 Test Credentials

Use the following credentials to bypass registration during testing:

* **Email:** `test@example.com`
* **Password:** `123456`

