# 📸 Instagram-Style Full-Stack App (FastAPI + React + JWT + SQLAlchemy)

This project is a full end-to-end Instagram-style application supporting user authentication, image posts, and comments. It includes a FastAPI backend, React frontend UI, and token-based authentication using JWT.

---

## 🧩 Architecture Overview

```
frontend/ (React)
   ↕  HTTP/JSON + Auth Headers
backend/ (FastAPI)
   ↕  ORM
SQLite DB
```

### Backend Responsibilities
- JWT Authentication
- User registration & login
- Posts (CRUD)
- Image uploads
- Comments
- Static file hosting

### Frontend Responsibilities
- Login & Signup modals
- JWT storage in localStorage
- Display posts & comments
- Upload images
- Delete posts
- Add comments

---

## 🚀 Features

### 🔐 Authentication
- Register users
- Login with username + password
- Receive access_token
- Password hashing via Argon2
- Protected routes via JWT

### 🖼 Posts & Images
- Create posts with captions + images
- Upload images to `/images`
- Delete posts (creator only)
- Fetch all posts with timestamps

### 💬 Comments
- Fetch comments per post
- Add comments using JWT
- UI refresh on new comments

### 🌐 CORS Integration
- Frontend runs on `http://localhost:3000`
- Backend allows cross-origin requests

---

## 🛠 Tech Stack

| Layer | Technology |
|---|---|
| Frontend | React |
| Backend | FastAPI |
| Auth | JWT + OAuth2PasswordBearer |
| Hashing | Argon2 (Passlib) |
| ORM | SQLAlchemy |
| DB | SQLite |
| Image Uploads | Static files via FastAPI |
| Validation | Pydantic |
| Language | Python, JavaScript |

---

## 📜 API Endpoints

### 👤 Auth
| Method | Endpoint | Description |
|---|---|---|
| POST | `/login` | Login and get JWT token |
| POST | `/user` | Register new user |

### 🖼 Posts
| Method | Endpoint | Description |
|---|---|---|
| POST | `/posts` | Create a post |
| GET | `/posts` | Get all posts |
| DELETE | `/posts/{id}` | Delete a post (creator only) |
| POST | `/posts/image` | Upload image |

### 💬 Comments
| Method | Endpoint | Description |
|---|---|---|
| GET | `/comments/{post_id}` | Get comments for a post |
| POST | `/comments` | Add comment |

---

## 🧩 Data Models

### User
Fields:
- id
- username
- email
- password (hashed)

### Post
Fields:
- id
- image_url
- caption
- timestamp
- user_id

### Comment
Fields:
- id
- text
- timestamp
- username
- post_id

---

## ▶️ Running the Project

### 1️⃣ Clone Repo
```bash
git clone https://github.com/your/repo.git
cd instagram-fullstack
```

---

# 🖥 Backend Setup (FastAPI)

### 2️⃣ Install dependencies
```bash
pip install -r requirements.txt
```

### 3️⃣ Start backend
```bash
uvicorn main:app --reload
```

Backend runs at:
```
http://localhost:8000
```

Swagger docs:
```
http://localhost:8000/docs
```

Images served at:
```
http://localhost:8000/images/<filename>
```

---

# 💻 Frontend Setup (React)

Go to frontend folder:
```bash
cd frontend
```

### 4️⃣ Install dependencies
```bash
npm install
```

### 5️⃣ Start the frontend
```bash
npm start
```

Frontend runs at:
```
http://localhost:3000
```

---

## 🔐 Frontend Authentication Flow

Frontend stores:
- `authToken`
- `authTokenType`
- `username`
- `userId`

in `localStorage`, allowing persistence across refreshes.

Auth header format:
```
Authorization: Bearer <token>
```

---

## 🧠 Learning Outcomes

This project demonstrates:

- Full JWT auth workflow
- OAuth2 password flow
- SQLAlchemy ORM relationships
- Secure hashing with Argon2
- Dependency injection via Depends()
- File uploads + static hosting
- React integration with protected APIs
- LocalStorage session handling
- Sorted UI updates & comment refreshes

---

## 📜 License

MIT — free to use and modify.

---

