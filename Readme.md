# 🛍️ Retail Regen

**Retail Regen** is a full-stack retail management and analytics platform designed to streamline inventory control, sales insights, and user management.  
It provides an end-to-end retail automation system powered by the **MERN (MongoDB, Express.js, React, Node.js)** stack.

---

## 📚 Table of Contents
- [Features](#-features)
- [Tech Stack](#-tech-stack)
- [Project Structure](#-project-structure)
- [Prerequisites](#-prerequisites)
- [Installation](#-installation)
- [Running the Project](#-running-the-project)
- [Environment Variables](#-environment-variables)
- [Usage](#-usage)
- [API Overview](#-api-overview)
- [Scripts](#-scripts)
- [Contributing](#-contributing)
- [License](#-license)
- [Author](#-author)

---

## ✨ Features
✅ **Inventory Management** – Add, update, and monitor product stock.  
✅ **Sales Analytics** – View insights and revenue reports in a dashboard.  
✅ **User Roles** – Separate dashboards for Admin and Employees.  
✅ **Secure Authentication** – JWT-based login system.  
✅ **Responsive UI** – Built with React and Tailwind CSS for seamless performance.  
✅ **API Driven Architecture** – RESTful API endpoints for backend communication.  

---

## 🧩 Tech Stack
| Layer | Technology |
|:------|:------------|
| **Frontend** | React.js, Tailwind CSS |
| **Backend** | Node.js, Express.js |
| **Database** | MongoDB |
| **Authentication** | JSON Web Token (JWT) |
| **Version Control** | Git & GitHub |

---

## 📁 Project Structure
retail-regen/
│
├── backend/
│ ├── controllers/
│ ├── models/
│ ├── routes/
│ ├── server.js
│ └── package.json
│
├── frontend/
│ ├── src/
│ ├── public/
│ └── package.json
│
└── README.md


---

## ⚙️ Prerequisites
Before you begin, make sure you have installed:
- **Node.js** (>= 16.x)
- **npm** or **yarn**
- **MongoDB** (local or Atlas Cloud)
- **Git**

---

## 🛠️ Installation

### 1️⃣ Clone the Repository
```bash
git clone https://github.com/gaurav-33/retail-regen.git
cd retail-regen
2️⃣ Install Backend Dependencies
cd backend
npm install
3️⃣ Install Frontend Dependencies
cd frontend
npm install