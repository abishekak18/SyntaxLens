# SyntaxLens

SyntaxLens is an AI-powered **code reviewing app** built with **React**, **Vite**, and **Monaco Editor**. It lets users write or paste code, choose a language, and get detailed code quality reviews using **Gemini API**.

---

## 🚀 Live Demo

https://syntaxlens.onrender.com/

---

## 🔧 Features

- 🧠 AI-powered code reviews  
- 🖋️ Supports multiple languages including JavaScript, Python, C++, and more  
- 💡 Intelligent suggestions & improvement hints  
- 🌓 Dark theme with Monaco code editor  
- 📄 Markdown-based formatted display

---

## 📁 Folder Structure

```

SyntaxLens/
├── public/
├── src/
│   ├── components/
│   ├── App.jsx
│   └── ...
├── .gitignore
├── .env
├── package.json
├── vite.config.js
├── README.md
└── ...

````

---

## 🛠️ Setup & Installation

1. **Clone the repo**

```bash
git clone https://github.com/abishekak18/SyntaxLens.git
````

2. **Go into the project directory**

```bash
cd SyntaxLens
```

3. **Install dependencies**

```bash
npm install
```

4. **Create .env file**

```bash
touch .env
```

5. **Add your Gemini API key**

Inside `.env`, paste:

```env
VITE_GEMINI_API_KEY=YOUR_API_KEY_HERE
```

---

## 📦 Development

To start in development mode:

```bash
npm run dev
```

---

## 📦 Build for Production

```bash
npm run build
```

---

## 🧠 Environment Variables

| Variable              | Description                           |
| --------------------- | ------------------------------------- |
| `VITE_GEMINI_API_KEY` | Your Gemini API key (client-side env) |

---

## 🧩 Deployment

This project can be deployed as a **static site** on platforms like **Render**, **Netlify**, or **Vercel**.

1. Push to GitHub
2. Connect repo to Render
3. Set environment variable `VITE_GEMINI_API_KEY`
4. Set build command: `npm run build`
5. Set publish directory: `dist`

---

## ❤️ Made With

* React + Vite
* Monaco Editor
* Tailwind CSS
* Gemini API (Google GenAI)
