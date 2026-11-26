
# Expense Tracker 💸

A full-stack MERN Expense Tracker application that helps users manage their personal finances, track expenses, organize spending by category, and visualize financial insights through an interactive dashboard.

## 🚀 Project Overview

The Expense Tracker is a web application designed to make expense management simple and efficient. Users can register, log in, manage their expenses, filter transactions, and view spending insights. The application also includes administrative features for managing users, viewing expenses, and monitoring audit logs.

## ✨ Features

- 🔐 User Registration and Login with JWT Authentication
- 💰 Add, Edit, and Delete Expenses
- 📂 Category-wise Expense Tracking
- 📅 Filter Expenses by Date and Category
- 📊 Dashboard with Total and Recent Expenses
- 📈 Interactive Charts and Spending Insights
- 🛠️ Admin Panel for Managing and Viewing Expenses
- 📋 Audit Logs for Activity Monitoring
- 📥 CSV Export for Admins
- 🔔 Toast Notifications
- 📱 Responsive User Interface

## 🧰 Tech Stack

### Frontend
- React.js
- Redux Toolkit
- Axios
- Tailwind CSS / Material UI

### Backend
- Node.js
- Express.js
- MongoDB
- Mongoose
- JSON Web Token (JWT)

### Charts & Visualization
- Recharts

### Deployment
- Vercel (Frontend)
- Render (Backend)

## 🌐 Project Links

- **GitHub Repository:** [Expense Tracker](https://github.com/dharmikpatel768/expense-tracker)

### Original Demo
The following demo links are from the original project deployment:

- **Frontend:** https://expense-tracker-topaz-six.vercel.app
- **Backend:** https://expense-tracker-ooym.onrender.com

## 📂 Project Structure

```text
expense-tracker/
│
├── backend/
│   ├── config/
│   ├── controllers/
│   ├── middlewares/
│   ├── models/
│   ├── routes/
│   ├── utils/
│   └── server.js
│
├── frontend/
│   ├── src/
│   │   ├── api/
│   │   ├── components/
│   │   ├── context/
│   │   ├── pages/
│   │   ├── App.jsx
│   │   └── main.jsx
│   ├── public/
│   └── package.json
│
└── README.md
```

## ⚙️ Installation and Setup

### Prerequisites

Make sure you have the following installed:

- Node.js
- npm
- MongoDB database
- Git

### 1. Clone the Repository

```bash
git clone https://github.com/dharmikpatel768/expense-tracker.git
cd expense-tracker
```

### 2. Backend Setup

Navigate to the backend folder:

```bash
cd backend
npm install
```

Create a `.env` file inside the `backend` directory:

```env
PORT=5000
MONGO_URI=your_mongodb_connection_string
JWT_SECRET=your_secret_key
```

Start the backend server:

```bash
npm run dev
```

### 3. Frontend Setup

Open a new terminal and navigate to the frontend folder:

```bash
cd frontend
npm install
```

Create a `.env` file inside the `frontend` directory:

```env
VITE_API_BASE_URL=http://localhost:5000/api
```

Start the frontend:

```bash
npm run dev
```

The frontend will provide a local URL in the terminal, usually:

```text
http://localhost:5173
```

Open that URL in your browser to use the application.

## 🔒 Environment Variables

| Variable | Description |
|---|---|
| `PORT` | Backend server port |
| `MONGO_URI` | MongoDB connection string |
| `JWT_SECRET` | Secret key used for authentication |
| `VITE_API_BASE_URL` | Backend API URL for the frontend |

> Never upload your `.env` files or expose passwords, database credentials, or secret keys in your GitHub repository.

## 👨‍💻 Author

**Dharmik Patel**

- GitHub: [dharmikpatel768](https://github.com/dharmikpatel768)

## 📄 License

This project is intended for educational and learning purposes.
