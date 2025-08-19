# 🌐 Fillflow Frontend

## Overview
This is the **frontend** part of the Fillflow project, built using **Next.js** and styled with **Tailwind CSS**.  
It provides the user interface where customers and internal team members can interact with the system.  
The frontend communicates with the backend through REST API calls.

---

## 🛠️ Tech Stack
- **Framework:** Next.js (React-based)
- **Styling:** Tailwind CSS, PostCSS
- **Language:** JavaScript (ES6+)
- **Package Manager:** npm

---

## ⚙️ Installation & Setup
```bash
# Navigate to frontend folder
cd fillflow-frontend-sleepyowl-main

# Install dependencies
npm install

# Start development server
npm run dev
```

The frontend will start on `http://localhost:3000`.

---

## 📂 Project Structure
```
fillflow-frontend-sleepyowl-main/
├── public/              # Static assets like images and logos
├── src/                 # Main application code
│   ├── pages/           # Page components (each file = route)
│   ├── components/      # Reusable UI components
│   ├── styles/          # Global styles (Tailwind)
│   └── middleware.js    # Middleware for request handling
├── package.json         # Project dependencies and scripts
├── next.config.mjs      # Next.js configuration
└── tailwind.config.js   # Tailwind configuration
```

---

## 🔗 How it Works with Backend
- The frontend sends API requests to the backend for **authentication, data fetching, and updates**.
- Example: When a user logs in, the frontend calls `/auth/login` on the backend and stores the JWT token.

---

## 🚀 Future Improvements
- Add proper error messages on UI.
- Improve loading states (spinners, skeleton screens).
- Add unit tests for components.
- Enhance mobile responsiveness.

