# Fillflow Frontend - SleepyOwl

A modern frontend application built with **Next.js** and **React**, styled using **Tailwind CSS**, and enhanced with **Material UI** and **Redux Toolkit**. This project powers the SleepyOwl Fillflow platform, providing a clean, responsive, and feature-rich user experience.

---

## 🚀 Tech Stack

- **Framework**: [Next.js 14](https://nextjs.org/) (React 18)
- **Styling**: [Tailwind CSS](https://tailwindcss.com/), [MUI (Material UI)](https://mui.com/), [Emotion](https://emotion.sh/)
- **State Management**: [Redux Toolkit](https://redux-toolkit.js.org/), [Redux Persist](https://github.com/rt2zz/redux-persist)
- **Forms & Validation**: [Formik](https://formik.org/), [Yup](https://github.com/jquense/yup)
- **Date & Time**: [Day.js](https://day.js.org/), [Moment.js](https://momentjs.com/)
- **Utilities**:
  - [Axios](https://axios-http.com/) – HTTP requests
  - [jsonwebtoken](https://www.npmjs.com/package/jsonwebtoken) – Token handling
  - [cookies-next](https://www.npmjs.com/package/cookies-next) – Cookie management
  - [html2canvas](https://html2canvas.hertzen.com/) & [jsPDF](https://github.com/parallax/jsPDF) – PDF export
  - [react-qr-code](https://www.npmjs.com/package/react-qr-code), [qrcode.react](https://www.npmjs.com/package/qrcode.react) – QR code generation
  - [react-toastify](https://fkhadra.github.io/react-toastify/) – Notifications
  - [react-to-print](https://www.npmjs.com/package/react-to-print) – Print support
  - [react-spinners](https://www.npmjs.com/package/react-spinners) – Loaders
  - [lucide-react](https://lucide.dev/) & [react-icons](https://react-icons.github.io/react-icons/) – Icons

---

## 📂 Project Structure

```
fillflow-frontend-sleepyowl-main/
│── .gitignore
│── README.md
│── bin.js                # Custom script entry
│── jsconfig.json          # Path aliases configuration
│── next.config.mjs        # Next.js configuration
│── package.json           # Dependencies & scripts
│── postcss.config.mjs     # PostCSS config
│── tailwind.config.js     # Tailwind setup
│
├── public/                # Static assets (images, icons, etc.)
├── src/                   # Main source code (pages, components, utils)
```

---

## 🛠️ Getting Started

### 1. Clone the repository
```bash
git clone https://github.com/yourusername/fillflow-frontend-sleepyowl.git
cd fillflow-frontend-sleepyowl
```

### 2. Install dependencies
```bash
npm install
```

### 3. Run the development server
```bash
npm run dev
```
The app will be available at [http://localhost:3000](http://localhost:3000).

### 4. Build for production
```bash
npm run build
npm start
```

### 5. Lint the code
```bash
npm run lint
```

---

## 📜 Available Scripts

- `npm run dev` – Start development server
- `npm run build` – Build the production app
- `npm start` – Run production build
- `npm run lint` – Lint code using ESLint

---

## 🌟 Features

- ⚡ **Fast & Optimized** – Next.js 14 with hybrid rendering
- 🎨 **Modern UI** – TailwindCSS + Material UI
- 🔐 **Authentication** – JWT + Cookies management
- 🗂 **State Persistence** – Redux Toolkit with redux-persist
- 📅 **Date/Time Handling** – Day.js & Moment.js support
- 📄 **PDF Export & Printing** – Generate/download reports
- 📱 **Responsive Design** – Works seamlessly across devices
- 🔔 **Toast Notifications** – User-friendly feedback system
- 🔲 **QR Code Generator** – Built-in QR code rendering

---

## 🤝 Contributing

Contributions, issues, and feature requests are welcome! Feel free to open a PR or an issue.

---

## 📄 License

This project is licensed under the **MIT License**.

