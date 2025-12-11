# ✅ **InsightLens – AI-Powered Chrome Extension**

A smart, lightweight Chrome extension that enhances your browsing using AI — summaries, explanations, answers & more… instantly.

---

# 📌 **Features**

✨ **AI Summaries** – Kisi bhi webpage ka instant summary.
🔍 **Explain Anything** – Text highlight karo → Right-click → “Explain with AI”.
💬 **Ask Anything** – Popup me query likho, AI se quick answers pao.
📄 **Smart Context Detection** – Automatically page context identify karta hai.
⚡ **Fast & Secure** – Lightweight design, no unnecessary tracking.
🧩 **Beautiful UI** – Modern, clean popup with smooth UI/UX.

---

# 🛠️ **Tech Stack**

| Component     | Used                                   |
| ------------- | -------------------------------------- |
| Frontend      | HTML, CSS, JavaScript                  |
| Scripts       | Manifest v3, Background Service Worker |
| AI API        | OpenAI API / Custom API (your key)     |
| UI Components | Custom JS + Responsive Layout          |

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

# 🚀 **How to Install (Development Mode)**

### 1️⃣ Clone or Download the repo

```
git clone https://github.com/Suryanshsshh/InsightLens-AI-Powered-Chrome-Extension.git
```

### 2️⃣ Open Chrome → Extensions

```
chrome://extensions
```

### 3️⃣ Enable **Developer Mode**

### 4️⃣ Click **Load Unpacked** → select project folder

✨ Extension install ho jayegi!

---

# 🔧 **How to Use**

### ▶️ Popup Mode

Extension icon par click → AI se kuch bhi pooch lo.

### ▶️ Right-Click Menu

Text highlight → **Explain with InsightLens**.

### ▶️ Auto-Summary

Article pages par auto-summary option aayega (if enabled).

---

# 🔐 **API Key Setup**

`background.js` me apni OpenAI API key daal do:

```js
const OPENAI_KEY = "YOUR_API_KEY_HERE";
```

⚠️ Never commit your real API key publicly.

---

# 🤝 **Contributing**

Pull requests are welcome!
Feel free to open issues for improvements or new features.

---

# 📄 **License**

MIT License © 2025

---

# ⭐ **Like the project?**

Star ⭐ the repo — it motivates a lot!


