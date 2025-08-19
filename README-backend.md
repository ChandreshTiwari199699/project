# ⚙️ Fillflow Backend

## Overview
This is the **backend** part of the Fillflow project, built using **Node.js** and **Express.js**.  
It handles business logic, authentication, order management, invoicing, and integrations with external data (Excel/CSV).  
It also serves APIs that the frontend consumes.

---

## 🛠️ Tech Stack
- **Runtime:** Node.js
- **Framework:** Express.js
- **Templating Engine:** EJS (used for invoice generation)
- **Database:** (check `.env` for DB config, e.g., MongoDB or SQL)
- **Languages:** JavaScript (ES6+)
- **File Handling:** CSV & Excel parsing

---

## ⚙️ Installation & Setup
```bash
# Navigate to backend folder
cd fillflow-backend-sleepyowl-main

# Install dependencies
npm install

# Setup environment variables in .env
PORT=5000
DB_URI=your-database-uri
JWT_SECRET=your-secret-key

# Run server
npm run dev
```

Backend will start on `http://localhost:5000`.

---

## 📂 Project Structure
```
fillflow-backend-sleepyowl-main/
├── config/                # Configurations (e.g., file uploads)
├── controllers/           # Request handling logic for different modules
│   ├── auth.controller.js       # Login, signup, JWT auth
│   ├── order.controller.js      # Customer orders
│   ├── product.controller.js    # Product-related operations
│   ├── inventoryPO.controller.js# Inventory purchase orders
│   └── ... (many more controllers)
├── index.js               # Entry point of backend server
├── invoiceTemplate.ejs    # Template for generating PDF invoices
├── *.csv / *.xls          # Data files for import/export
├── package.json           # Dependencies & scripts
└── .env                   # Environment variables (not shared publicly)
```

---

## 🔧 Key Features
- **Authentication** (JWT-based login & signup)
- **Order Management** (customer orders, procurement, B2B)
- **Product Management** (CRUD for products, categories, pricing strategies)
- **Inventory Handling** (purchase orders, stock tracking)
- **Invoice Generation** (PDF using EJS templates)
- **Data Import** from CSV/Excel for bulk operations

---

## 📡 Example API Endpoints
| Endpoint           | Method | Description                |
|--------------------|--------|----------------------------|
| `/auth/register`   | POST   | Register new user          |
| `/auth/login`      | POST   | Login & get JWT token      |
| `/products`        | GET    | Fetch all products         |
| `/orders`          | POST   | Create a new order         |
| `/invoices/:id`    | GET    | Generate invoice for order |

---

## 🔗 How it Works with Frontend
- Frontend (Next.js) sends requests to backend APIs.
- Example: `LoginPage` in frontend → sends data to `/auth/login` in backend.
- Backend validates, stores in DB, and returns response.

---

## 🚀 Future Improvements
- Add validation for file uploads (CSV/Excel).
- Improve error handling & logging.
- Add unit & integration tests.
- Implement role-based access control (admin, user, etc.).

