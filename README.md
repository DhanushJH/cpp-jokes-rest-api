# 😂 Random Joke Machine — C++ Full-Stack Project

A full-stack learning project built entirely from scratch using **C++ as the backend** and **HTML + JavaScript as the frontend**.

This project exposes a **REST API for jokes** over HTTP using `cpp-httplib` and serves a **frontend UI on Netlify**, making it a complete cloud-ready deployment.

---

## 🌍 Live Demo

| Component | URL |
|----------|----|
| Backend (Render) | 🔗 https://render-deployment-aydy.onrender.com |
| Frontend (Netlify) | 🔗 https://randomjokemachine.netlify.app |

---

## ⚙️ Tech Stack

| Layer | Technology |
|-------|-------------|
| Backend | C++ with `httplib.h` |
| Database | Local JSON file (`Jokes_log.json`) |
| JSON Parser | `nlohmann/json.hpp` |
| Frontend | HTML + CSS + Vanilla JavaScript |
| Hosting | Netlify (Frontend) + Render (Backend) |
| Communication | REST API using HTTP + JSON |

---

## 🔥 API Endpoints

| Endpoint | Method | Description |
|---------|--------|-------------|
| `/all` | GET | Returns all jokes |
| `/count` | GET | Returns total count of jokes |
| `/random` | GET | Returns a random joke |

### Example Response
```json
{
  "id": "1003",
  "timestamp": "2025-11-21 22:17:04",
  "joke": "Why do programmers prefer dark mode? Because light attracts bugs!"
}
```
---

## 🖥️ How It Works

Backend Flow
Jokes_log.json → C++ API → Render Cloud → Returns JSON → Frontend fetch() → Display on screen

---

## Frontend Logic

fetch("https://render-deployment-aydy.onrender.com/random")
  .then(res => res.json())
  .then(data => showJoke(data.joke));

---

## 🚀 Features

✔ View random jokes
✔ Count jokes in database
✔ View all jokes
✔ CORS enabled → works with external frontend
✔ Fully deployed backend + frontend in the cloud

---

## 👤 Author

Dhanush H
Backend Developer (C++ • API Design • Cloud Deployments)

💬 “I didn’t build this in one day — I showed up every day.”

---

### ⭐ Support the Project

If this project helped you learn something,
please consider giving the repository a Star ⭐ on GitHub — it really motivates continued progress!

---

## 🛠 Future Enhancements (coming soon)

🔜 Add jokes via POST request
🔜 User authentication
🔜 SQL database support
🔜 Mobile UI version

---

### 🙏 Thank you for checking out my project!

---