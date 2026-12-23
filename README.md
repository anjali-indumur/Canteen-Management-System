# 🍽️ Canteen Management System

### A Smart and Efficient Digital Solution for Canteen Operations

The **Canteen Management System** is a web-based application designed to streamline and simplify daily canteen operations through a centralized digital platform. It provides an organized environment for customers to browse food items, place orders, manage their accounts, and track order history, while administrators can efficiently manage food items, customers, and orders.

The system aims to improve operational efficiency, reduce manual effort, enhance order management, and provide a convenient user experience.

---

## 📌 Project Overview

The application follows a client-server architecture with an Angular frontend and a Node.js backend. MongoDB is used for database management, while REST APIs facilitate communication between the frontend and backend.

The system provides separate functionalities for users and administrators, ensuring organized and efficient canteen management.

## ✨ Key Features

### 👤 User Module
- User registration and secure login.
- Password reset and account management.
- Browse available food items.
- Add food items to the shopping cart.
- Place and manage food orders.
- View order history and order details.
- Update personal profile information.
- Submit feedback.

### 🛠️ Admin Module
- Secure administrator authentication.
- Add, edit, and manage food items.
- Update food availability and quantities.
- View registered customers.
- Manage and monitor customer orders.
- Access order history and individual order details.
- View customer feedback.
- QR code functionality.

### 🔐 Security and System Features
- Authentication and authorization.
- Password hashing.
- Token-based authentication.
- Protected user and administrator routes.
- Email-based password recovery.
- Real-time communication using WebSockets.

## 💻 Technology Stack

| Component | Technologies |
|---|---|
| Frontend | Angular, TypeScript, HTML, CSS |
| Backend | Node.js, Express.js |
| Database | MongoDB, Mongoose |
| Authentication | JSON Web Token (JWT), Bcrypt |
| Real-time Communication | Socket.IO |
| Email Services | Nodemailer |
| File Uploads | Multer |
| QR Code | QRCode |

## 📂 Project Structure

```text
Canteen-Management-System/
│
├── part1/
│   ├── backend/
│   │   ├── controller/
│   │   ├── database/
│   │   ├── mail/
│   │   ├── middleware/
│   │   ├── models/
│   │   ├── routes/
│   │   ├── package.json
│   │   └── server.js
│   │
│   └── frontend/
│       └── canteen/
│
├── part2/
│   └── frontend/
│       └── canteen/
│           └── src/app/
│
├── part3/
│   ├── frontend/
│   │   └── canteen/
│   │       └── src/
│   └── logo.png
│
└── README.md
```

*Note: The frontend source files are distributed across the three project folders in this repository. Preserve their relative paths and combine them into one `frontend/canteen` application directory before running the frontend.*

## ⚙️ Installation and Setup

### Prerequisites

Install the following software before running the application:

- Node.js and npm
- Angular CLI compatible with Angular 10
- MongoDB or a MongoDB Atlas account
- Visual Studio Code (recommended)

### 1. Clone the Repository

```bash
git clone https://github.com/anjali-indumur/Canteen-Management-System.git
```

```bash
cd Canteen-Management-System
```

### 2. Backend Setup

Navigate to the backend directory:

```bash
cd part1/backend
```

Install the required dependencies:

```bash
npm install
```

Create a `.env` file inside the backend directory and configure your own credentials:

```env
URL=your_mongodb_connection_string
EMAILPASSWORD=your_email_app_password
SECRETKEY=your_secret_key
```

Configure optional cloud storage credentials only if you use that functionality.

**Important:** Never upload actual passwords, database credentials, API keys, or private configuration files to GitHub.

Start the backend server:

```bash
npm run dev
```

The backend server runs on port `3000` by default.

### 3. Frontend Setup

After combining the frontend source files into the complete `frontend/canteen` directory, open a new terminal.

Navigate to the frontend application:

```bash
cd frontend/canteen
```

Install dependencies:

```bash
npm install
```

Start the Angular development server:

```bash
npm start
```

The application will be available at:

```text
http://localhost:4200
```

## 🗄️ Database

The application uses **MongoDB** for storing application data.

Mongoose is used to define database models and manage database connectivity.

A valid MongoDB connection string must be configured in the backend environment variables before starting the application.

## 🎯 Project Objectives

- Digitize traditional canteen management operations.
- Simplify food ordering and order tracking.
- Provide efficient food and inventory management.
- Improve communication between users and administrators.
- Reduce manual work and improve operational accuracy.
- Deliver a user-friendly and organized digital experience.

## 🚀 Future Enhancements

- Online payment gateway integration.
- Advanced sales and revenue analytics.
- Improved inventory and stock monitoring.
- Enhanced reporting and dashboard features.
- Cloud-based deployment and scalability.

## 👩‍💻 Author

**Anjali**

Canteen Management System – Major Project

## 📜 Repository

GitHub: https://github.com/anjali-indumur/Canteen-Management-System

---

*Developed to make canteen operations smarter, simpler, and more efficient.*
