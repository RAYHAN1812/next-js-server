# 🎉 Event Management — API Server

Express + MongoDB API that powers the **[Event Management](https://github.com/RAYHAN1812/event-management)** Next.js app: user accounts and event listings.

[![Frontend](https://img.shields.io/badge/Frontend-Live-22c55e?style=flat-square)](https://event-management3.vercel.app)
![Node.js](https://img.shields.io/badge/Node.js-339933?style=flat-square&logo=node.js&logoColor=white)
![Express](https://img.shields.io/badge/Express-000000?style=flat-square&logo=express&logoColor=white)
![MongoDB](https://img.shields.io/badge/MongoDB-47A248?style=flat-square&logo=mongodb&logoColor=white)

## ✨ Features

- Register and log in with hashed passwords (bcryptjs)
- Create, list, view and delete events
- Auth middleware protecting write routes
- CORS configured for the deployed frontend

## 🧭 API

| Method | Endpoint | Description |
| --- | --- | --- |
| POST | `/api/auth/register` | Create an account |
| POST | `/api/auth/login` | Log in |
| GET | `/api/events` | List events |
| GET | `/api/events/:id` | Event details |
| POST | `/api/events` | Create an event 🔒 |
| DELETE | `/api/events/:id` | Delete an event 🔒 |

## 🚀 Getting started

```bash
git clone https://github.com/RAYHAN1812/next-js-server.git
cd next-js-server
npm install
npm run dev
```

`.env` variables: `MONGODB_URI` (MongoDB connection string) and `PORT`.

## 🛠️ Tech stack

Node.js · Express · MongoDB driver · bcryptjs · CORS · dotenv

---

<p align="center">Built by <a href="https://github.com/RAYHAN1812">Md Rayhan</a> · <a href="https://www.linkedin.com/in/md-rayhan-96212b1b7/">LinkedIn</a></p>
