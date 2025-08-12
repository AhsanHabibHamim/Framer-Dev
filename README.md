# Framer Server + Role-Based Dashboard

A full-stack project with **Express.js**, **MongoDB (Mongoose)**, and a **React (Framer)** frontend.  
Features CRUD operations, role-based dashboards, and a stylish responsive UI with custom CSS.

---

## 🚀 Features
- **Backend (Node.js + Express + MongoDB)**
  - REST API for user management
  - Create, Read, Update, Delete (CRUD) operations
  - Mongoose schema with validation
  - Role support (`admin` / `user`)
  - CORS + dotenv configuration

- **Frontend (React / Framer)**
  - Fetch and display users in a table
  - Stylish gradient UI with responsive design
  - Role-based UI rendering
  - Create & edit users via a form
  - Delete users
  - Photo preview support (optional)
  - Dynamic dashboard view based on role

---

## 📂 Project Structure
project/
│
├── backend/
│ ├── index.js # Main Express server
│ ├── models/User.js # Mongoose schema
│ ├── .env # Environment variables
│ └── package.json
│
├── frontend/
│ ├── UsersList.jsx # Main React component
│ ├── Dashboard.jsx # Role-based dashboard
│ └── styles.css # Custom styles
│
└── README.md
---

## 🛠 Installation

### 1️⃣ Clone the repository
```bash
git clone https://github.com/yourusername/framer-server-dashboard.git
cd framer-server-dashboard
2️⃣ Backend Setup
bash
Copy
Edit
cd backend
npm install
Create a .env file in backend/:

env
Copy
Edit
MONGO_URI=mongodb+srv://<username>:<password>@cluster0.mongodb.net/?retryWrites=true&w=majority
PORT=3000
Run the backend:

bash
Copy
Edit
# Option 1: Node
node index.js

# Option 2: Nodemon (auto-restart on changes)
npx nodemon index.js
3️⃣ Frontend Setup
bash
Copy
Edit
cd ../frontend
npm install
Run the frontend:

bash
Copy
Edit
npm start
🔗 API Endpoints
Method	Endpoint	Description
GET	/api/users	Fetch all users
POST	/api/users	Create a new user
PUT	/api/users/:id	Update existing user
DELETE	/api/users/:id	Delete a user

📸 Screenshots
User Table

Create / Edit Form

Role-Based Dashboard

🧑‍💻 Tech Stack
Backend: Node.js, Express.js, Mongoose, dotenv, cors

Database: MongoDB Atlas

Frontend: React, Framer, TypeScript (optional), CSS

Dev Tools: Nodemon

📄 License
This project is licensed under the MIT License.

✨ Author
Developed by Your Name

yaml
Copy
Edit

---
