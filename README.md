# Spice Garden Restaurant CRM

A full-stack, comprehensive Customer Relationship Management (CRM) system tailored for restaurants. Built to help manage menus, bookings, customer information, and business analytics seamlessly.

## 🌟 Key Features

- **Dashboard Analytics**: Visualize sales, customer engagement, and business metrics using interactive charts.
- **Menu Management**: Perform operations on restaurant items and categories.
- **Order & Booking System**: Track customer orders and table reservations efficiently.
- **Secure Authentication**: Robust user authentication and authorization using JWT and bcrypt.
- **Modern Responsive UI**: Clean, intuitive interface built with React, Vite, and Tailwind CSS.

## 🚀 Tech Stack

### Frontend
- **Framework**: React.js with Vite
- **Styling**: Tailwind CSS, PostCSS
- **Icons**: Lucide React
- **Data Visualization**: Chart.js & React-Chartjs-2
- **Routing**: React Router DOM
- **HTTP Client**: Axios

### Backend
- **Runtime**: Node.js
- **Framework**: Express.js
- **Database**: MongoDB with Mongoose
- **Authentication**: JSON Web Tokens (JWT) & bcryptjs
- **Middleware**: CORS, Morgan (Logging)

## 📋 Prerequisites

Before running the application, ensure you have the following installed:
- [Node.js](https://nodejs.org/) (v16.x or higher recommended)
- [npm](https://www.npmjs.com/) or [yarn](https://yarnpkg.com/)
- [MongoDB](https://www.mongodb.com/try/download/community) (Local instance or MongoDB Atlas cluster)

## 🛠️ Installation & Setup

1. **Clone the repository**
   ```bash
   git clone https://github.com/RohanAdkine/Restaurant_CRM.git
   cd Restaurant_CRM
   ```

2. **Frontend Setup**
   Install frontend dependencies and start the Vite development server:
   ```bash
   # Install dependencies
   npm install

   # Start the frontend server
   npm run dev
   ```

3. **Backend Setup**
   Open a new terminal window, navigate to the backend directory, install dependencies, and start the server:
   ```bash
   cd restaurant-crm-backend

   # Install dependencies
   npm install

   # Start the backend server in development mode
   npm run dev
   ```

## ⚙️ Environment Variables

For the backend to function correctly, you must set up environment variables. Create a `.env` file in the `restaurant-crm-backend` directory and configure the following variables:

```env
PORT=5000
MONGODB_URI=your_mongodb_connection_string
JWT_SECRET=your_jwt_secret_key
NODE_ENV=development
```

## 📂 Project Structure

```text
Restaurant_CRM/
│
├── public/                 # Static frontend assets
├── src/                    # Frontend React source code
│
├── restaurant-crm-backend/ # Express.js Backend
│   ├── config/             # Database and app config
│   ├── controllers/        # Route controllers / business logic
│   ├── middleware/         # Custom Express middlewares
│   ├── models/             # Mongoose database schemas
│   ├── routes/             # API route definitions
│   └── server.js           # Backend entry point
│
├── package.json            # Frontend dependencies and scripts
└── README.md               # Project documentation
```

## 📄 License

This project is licensed under the MIT License.
