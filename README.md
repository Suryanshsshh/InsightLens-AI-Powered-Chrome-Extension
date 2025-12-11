# ✅ **InsightLens – AI-Powered Chrome Extension**

A smart and lightweight Chrome extension that enhances your browsing experience using AI — instant summaries, explanations, and answers right when you need them.

---

# 📌 **Features**

✨ **AI Summaries** – Get instant summaries of any webpage.
🔍 **Explain Anything** – Highlight text → Right-click → “Explain with AI”.
💬 **Ask Anything** – Type your query in the popup and receive quick AI-powered responses.
📄 **Smart Context Detection** – Automatically understands webpage context.
⚡ **Fast & Secure** – Lightweight architecture, no unnecessary tracking.
🧩 **Modern UI** – Clean and responsive popup interface.

---

# 🛠️ **Tech Stack**

| Component  | Technology                    |
| ---------- | ----------------------------- |
| Frontend   | HTML, CSS, JavaScript         |
| Engine     | Manifest v3 (Service Worker)  |
| AI Backend | OpenAI API / Custom API Key   |
| UI         | Custom JS + Responsive Layout |

---

# 📁 **Project Structure**

```
InsightLens/
│── manifest.json
│── popup.html
│── popup.js
│── popup.css
│── background.js
│── content.js
│── assets/
│     └── icon128.png
│     └── icon48.png
│     └── icon16.png
└── README.md
```

---

# 🚀 **Installation (Developer Mode)**

### 1️⃣ Clone the repository

```
git clone https://github.com/Suryanshsshh/InsightLens-AI-Powered-Chrome-Extension.git
```

### 2️⃣ Open Chrome Extensions

Open in your browser:

```
chrome://extensions
```

### 3️⃣ Enable **Developer Mode**

### 4️⃣ Click **Load Unpacked** and select the project folder

Your extension is now installed!

---

# 🔧 **How to Use**

### ▶️ Popup Mode

Click the extension icon → ask anything using AI.

### ▶️ Context Menu

Highlight text → **Explain with InsightLens**.

### ▶️ Auto Summary

On article pages, an auto-summary button appears (if enabled).

---

# 🔐 **API Key Setup**

Add your OpenAI API key inside `background.js`:

```js
const OPENAI_KEY = "YOUR_API_KEY_HERE";
```

⚠️ **Never commit your real API key** to a public repository.

---

# 🤝 **Contributing**

Contributions are welcome!
Feel free to submit issues or pull requests for improvements or new features.

---

# 📄 **License**

MIT License © 2025

---

# ⭐ **Support the Project**

If you like this project, consider giving it a **⭐ star** on GitHub!




