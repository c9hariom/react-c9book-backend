# react-c9book-backend

REST API (Node.js, Express, MongoDB/Mongoose) for **c9book**, a personal notes app. Frontend: [react-c9book](https://github.com/c9hariom/react-c9book).

## Features
- User signup/login with hashed passwords and JWT auth
- Per-user notes CRUD

## Setup
```bash
npm install
cp .env.example .env   # set MONGO_URI and a strong JWT_SECRET
npm run server         # nodemon, http://localhost:5000
```

## API
| Method | Route | Auth | Purpose |
|---|---|---|---|
| POST | `/api/auth/createuser` | – | Register |
| POST | `/api/auth/login` | – | Login, returns token |
| GET | `/api/auth/getuser` | token | Current user |
| GET | `/api/notes/fetchallnotes` | token | List notes |
| POST | `/api/notes/addnote` | token | Add note |
| PUT | `/api/notes/updatenote/:id` | token | Update note |
| DELETE | `/api/notes/deletenote/:id` | token | Delete note |

Token is sent in the `auth-token` header.
