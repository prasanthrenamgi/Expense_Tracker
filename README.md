# Expense Tracker 💰

A full-stack Expense Tracker application designed to help users manage their personal finances, track expenses, and monitor spending through an organized interface.

## 🚀 Features

- **User Authentication:** Secure authentication using JWT and password hashing.
- **Expense Management:** Manage and organize personal expense records.
- **Dashboard:** View financial information through an interactive dashboard.
- **Data Visualization:** Visualize financial data using charts.
- **Responsive Interface:** Modern user interface built with React and Material UI.
- **Backend API:** RESTful API developed using Node.js and Express.
- **Database Integration:** MongoDB integration using Mongoose.
- **Notifications:** Toast notifications for user interactions.

## 🛠️ Tech Stack

**Frontend**
- React.js
- Vite
- Material UI
- Tailwind CSS
- Axios
- React Router
- React Toastify

**Backend**
- Node.js
- Express.js
- MongoDB
- Mongoose
- JWT Authentication
- bcryptjs
- Nodemailer

## 📁 Project Structure

```text
Expense_Tracker/
│
├── Backend/
│   ├── package.json
│   └── ...
│
├── Frontend/
│   ├── package.json
│   └── ...
│
├── package.json
├── package-lock.json
└── README.md
```

## ⚙️ Installation and Setup

### 1. Clone the repository

```bash
git clone https://github.com/prasanthrenamgi/Expense_Tracker.git
cd Expense_Tracker
```

### 2. Install backend dependencies

```bash
cd Backend
npm install
```

### 3. Configure environment variables

Create a `.env` file in the Backend directory and configure the required values according to the backend configuration.

Typical settings include:
- MongoDB connection URI
- JWT secret
- Server port
- Email configuration (if required)

### 4. Start the backend

```bash
node index.js
```

### 5. Install frontend dependencies

Open another terminal:

```bash
cd Frontend
npm install
```

### 6. Start the frontend

```bash
npm run dev
```

Open the local URL displayed by Vite in your browser.

## 🔐 Security

- Password hashing using bcryptjs.
- JWT-based authentication.
- Environment variables for sensitive configuration.

## 🎯 Project Objective

The objective of this project is to provide a simple and efficient platform for managing personal expenses, improving financial awareness, and understanding spending patterns through data visualization.

## 📌 Future Improvements

- Monthly and yearly expense reports.
- Budget planning and tracking.
- Advanced spending analytics.
- Export financial reports.
- Improved dashboard insights.

## 👨‍💻 Author

**Prasanth Renamgi**

GitHub: [@prasanthrenamgi](https://github.com/prasanthrenamgi)

---

*Note: Preserve the original developer's attribution and applicable licence information when redistributing or modifying this project.*
