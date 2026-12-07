# 🛍️ Smart Mall Management System

<p align="center">

**An Intelligent, AI-Powered Mall Management Platform**

A modern web-based platform designed to simplify shopping mall operations, streamline shop management, and enhance customer experiences through intelligent features and real-time interactions.

</p>

---

## ✨ Project Overview

The **Smart Mall Management System** is a full-stack web application that brings mall administrators, shop owners, and customers together on a single platform.

The application provides centralized mall management, product and inventory management, shopping operations, order processing, and AI-powered capabilities through an intuitive and responsive interface.

It aims to make mall operations more efficient while providing customers with a convenient and seamless shopping experience.

## 🚀 Key Features

- **Role-Based Access:** Separate interfaces and permissions for different user roles.
- **Mall Management:** Centralized management of mall operations and shops.
- **Product Management:** Manage product information and availability.
- **Inventory Management:** Organize and monitor shop inventory.
- **Shopping Experience:** Browse products and interact with the shopping platform.
- **Order Management:** Manage customer orders and their status.
- **AI-Powered Capabilities:** Integrate intelligent features to improve user experience and decision-making.
- **Responsive Interface:** Modern web interface designed for different screen sizes.
- **Backend API:** Dedicated backend services for application functionality.

## 🧱 Technology Stack

| Layer | Technologies |
|---|---|
| Frontend | React.js, Vite |
| Styling | Tailwind CSS |
| Backend | Node.js, Express.js |
| Database | MongoDB |
| Programming Language | JavaScript |
| API Communication | REST APIs |
| Version Control | Git and GitHub |

## 🏗️ System Architecture

The application follows a frontend-backend architecture.

```text
             SMART MALL MANAGEMENT SYSTEM
                         |
              +----------+----------+
              |                     |
         FRONTEND                BACKEND
         React.js                Node.js
         Vite                    Express.js
              |                     |
              +----------+----------+
                         |
                    REST APIs
                         |
                     DATABASE
                      MongoDB
```

The frontend handles user interactions and displays application data, while the backend processes requests and communicates with the database.

## 📁 Project Structure

```text
smart-mall/
│
├── backend/
│   ├── src/
│   ├── server.js
│   ├── package.json
│   ├── package-lock.json
│   └── .env.example
│
├── frontend/
│   ├── public/
│   ├── src/
│   ├── index.html
│   ├── vite.config.js
│   ├── package.json
│   ├── package-lock.json
│   └── .env.example
│
├── .gitignore
├── package.json
├── render.yaml
├── vercel.json
└── README.md
```

## ⚙️ Getting Started

Follow these instructions to run the project locally.

### Prerequisites

Make sure you have installed:

- Node.js (version 18 or above)
- npm
- MongoDB, if required by your backend configuration
- Git

### 1. Clone the Repository

```bash
git clone https://github.com/2300033214/Miniproject-01_Smart-Mall-Management-System_01-12-2026.git
```

### 2. Navigate to the Project

```bash
cd Miniproject-01_Smart-Mall-Management-System_01-12-2026
```

### 3. Set Up the Backend

```bash
cd backend
npm install
```

Create your environment file using the provided example:

```bash
copy .env.example .env
```

Configure the required environment variables in `backend/.env`.

Start the backend using the script defined in `backend/package.json`:

```bash
npm run dev
```

### 4. Set Up the Frontend

Open another terminal:

```bash
cd frontend
npm install
```

Create the frontend environment file if required:

```bash
copy .env.example .env
```

Start the frontend:

```bash
npm run dev
```

### 5. Open the Application

Open the local development URL displayed by Vite in your browser. It is commonly:

```text
http://localhost:5173
```

## 🔐 Environment Configuration

The application uses environment variables to manage configuration and sensitive credentials.

Example files are provided:

- `backend/.env.example`
- `frontend/.env.example`

Create your own `.env` files and configure the required values before running the application.

**Security Note:** Never upload actual API keys, database credentials, passwords, or secret environment files to GitHub.

## 🔄 Application Workflow

1. Users access the application through the web interface.
2. The frontend communicates with backend services.
3. The backend processes requests and application logic.
4. Database operations manage application information.
5. Processed information is returned to the frontend.
6. Users interact with the available application features.

## 🌟 Project Objectives

- Simplify shopping mall administration.
- Improve shop and inventory management.
- Provide a convenient customer shopping experience.
- Reduce manual operational tasks.
- Integrate intelligent capabilities into mall management.
- Build a scalable and maintainable full-stack application.

## 🔮 Future Enhancements

- Advanced AI-based product recommendations.
- Enhanced analytics and reporting.
- Improved real-time notifications.
- Advanced customer personalization.
- Additional automation for mall operations.

## 👩‍💻 Developed By

**Rachana Chowdary**

Computer Science and Engineering

**Project:** Smart Mall Management System

---

<p align="center">

**Smart Mall Management System**

*Making Mall Management Smarter and Shopping Better.*

</p>