# 🛡️ PhishGuard

PhishGuard is an AI-powered Web Security & Phishing Protection Platform featuring a Node.js Backend API, React + Vite Web Dashboard, and a Chrome Extension with RAG (Retrieval-Augmented Generation) Chatbot support powered by Groq Llama 3.3.

---

## 🌟 Key Components

1. **Backend API (`/Backend`)**:
   - Express.js + MongoDB API on port `5000`
   - User authentication (JWT), community forum endpoints, educational resources, flagged website directory, and admin panel management.

2. **Web Frontend (`/Frontend/web`)**:
   - React + Vite + Tailwind CSS Single-Page Application on port `5173`
   - Real-time phishing detection tools, public malicious domain directory, user reporting portal, and admin management dashboard.

3. **Chrome Security Extension & RAG AI Chatbot (`/Frontend/extension/web-secure-bot`)**:
   - Manifest V3 Chrome Extension
   - Real-time page threat scanning & background security overlay
   - **Groq-Powered AI Security Bot** with local RAG context retrieval (Llama-3.3-70b-versatile)

---

## 🚀 Quick Setup Instructions

### Prerequisites
- Node.js (v18+)
- MongoDB running locally on port 27017 (`mongodb://localhost:27017/threat-website`)

### 1. Backend Setup
```bash
cd Backend
npm install
node seed.js    # Seed initial test data & accounts
npm run dev     # Starts server on http://localhost:5000
```

### 2. Web Frontend Setup
```bash
cd Frontend/web
npm install
npm run dev     # Starts web app on http://localhost:5173
```

### 3. Chrome Extension Setup
1. Open Chrome and navigate to `chrome://extensions/`
2. Enable **Developer mode** (top-right)
3. Click **Load unpacked** and select `Frontend/extension/web-secure-bot`

---

## 🔑 Demo Accounts

| Role | Email | Password |
| :--- | :--- | :--- |
| **Admin** | `admin@phishguard.com` | `admin123` |
| **User** | `user@phishguard.com` | `user123` |

---

## 📜 License
ISC License
