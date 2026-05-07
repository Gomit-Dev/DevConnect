# DevConnect

**DevConnect** is a fully-featured social network built specifically for developers. It provides a platform for developers to create profiles, share their portfolios, write posts, ask for help, and connect with other developers worldwide. 

This project is built using the **MERN** stack (MongoDB, Express, React, Node.js) with a modern frontend scaffolded by **Vite**.

![Project Status](https://img.shields.io/badge/Status-In%20Development-blue)
![Tech Stack](https://img.shields.io/badge/Stack-MERN-green)

---

## 🚀 Features (Planned & Implemented)

- **User Authentication:** Secure JWT-based registration and login system with encrypted passwords using `bcryptjs`.
- **Developer Profiles:** Create customized profiles showcasing skills, a bio, GitHub repositories, and social links.
- **Community Feed:** Share technical posts, code snippets, and updates with the community.
- **Interactive Comments:** Engage in threaded discussions on posts.
- **Developer Directory:** Search and discover other developers based on their tech stack.
- **Modern UI:** A stunning, vibrant dark-mode interface with glassmorphism elements built with custom CSS.

---

## 🛠️ Technology Stack

**Frontend:**
- [React.js](https://reactjs.org/) (via [Vite](https://vitejs.dev/))
- React Router DOM (Client-side routing)
- Axios (HTTP requests)
- Lucide React (Icons)
- Vanilla CSS / CSS Modules (Styling)

**Backend:**
- [Node.js](https://nodejs.org/) & [Express.js](https://expressjs.com/) (Server & API framework)
- [MongoDB](https://www.mongodb.com/) & [Mongoose](https://mongoosejs.com/) (Database & ODM)
- JWT (JSON Web Tokens for authentication)
- Bcrypt.js (Password hashing)
- Cors (Cross-Origin Resource Sharing)

---

## 📂 Project Structure

The repository is split into two main directories:

```text
DevConnect/
├── backend/            # Express.js API server
│   ├── config/         # Database connection and environment config
│   ├── controllers/    # Route handler logic
│   ├── models/         # Mongoose database schemas
│   ├── routes/         # Express API endpoints
│   ├── .env            # Backend environment variables
│   └── server.js       # Backend entry point
├── frontend/           # React frontend (Vite)
│   ├── src/
│   │   ├── components/ # Reusable UI components (e.g., Navbar)
│   │   ├── pages/      # Page-level components (e.g., Home)
│   │   ├── App.jsx     # Main React component & router setup
│   │   └── index.css   # Global styling and design system
│   └── package.json    # Frontend dependencies
└── ui/                 # High-quality UI mockups for reference
```

---

## ⚙️ Getting Started

Follow these instructions to get a local copy of the project up and running.

### Prerequisites

Ensure you have the following installed on your local machine:
- **Node.js** (v16.x or higher recommended)
- **npm** (Node Package Manager)
- A running **MongoDB** instance (Local or [MongoDB Atlas](https://www.mongodb.com/cloud/atlas))

### Installation

1. **Clone the repository:**
   ```bash
   git clone https://github.com/Gomit-Dev/DevConnect.git
   cd DevConnect
   ```

2. **Setup the Backend:**
   ```bash
   cd backend
   npm install
   ```

3. **Configure Environment Variables:**
   - In the `backend` directory, locate or create the `.env` file.
   - Add the following variables:
     ```env
     PORT=5000
     MONGO_URI=your_mongodb_connection_string
     JWT_SECRET=your_super_secret_jwt_key
     ```
   - *Replace `your_mongodb_connection_string` with your local DB URI (e.g., `mongodb://127.0.0.1:27017/devconnect`) or your Atlas URI.*

4. **Setup the Frontend:**
   ```bash
   cd ../frontend
   npm install
   ```

### Running the Application

You will need two terminal windows to run both the backend and frontend concurrently.

**Terminal 1 (Backend):**
```bash
cd backend
npm start
# Server will start on http://localhost:5000
```

**Terminal 2 (Frontend):**
```bash
cd frontend
npm run dev
# React app will be served on http://localhost:5173
```

---

## 🎨 UI Mockups

Detailed mockups for the application's interface can be found in the `/ui` directory at the root of the project. These include designs for:
- Landing Page
- Login & Registration
- Developer Dashboard
- Developer Directory
- User Profiles & Settings
- Single Post & Comment Views

---

## 📝 License

This project is licensed under the MIT License.
