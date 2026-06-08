#  Blog Application — MERN Stack

A full-stack Blog Application built as part of the Enterprise Application Development course at Sukkur IBA University. Users can register, log in, create blogs across multiple categories, and perform complete CRUD operations. The application uses JWT-based authentication and MongoDB Atlas for cloud data storage.

##  Tech Stack

| Layer | Technology |
|---|---|
| Frontend | React.js, Vite, Material UI |
| Backend | Node.js, Express.js |
| Database | MongoDB Atlas, Mongoose |
| Authentication | JWT, Bcrypt |

##  Features

- User Signup & Login with JWT Authentication
- Create, Read, Update, Delete blog posts
- Category-wise filtering (Music, Movies, Sports, Tech, Fashion, Books)
- Comment system on each blog post
- Secure protected routes with JWT middleware
- Cloud database integration with MongoDB Atlas

##  Getting Started

### Prerequisites
- Node.js installed
- MongoDB Atlas account
- Git installed

---

###  Frontend Setup

```bash
# Create project
yarn create vite blog-client

# Go to client folder
cd client

# Install dependencies
yarn add @emotion/react @emotion/styled @mui/icons-material @mui/material axios react-router-dom

# Start frontend
yarn dev
```

---

###  Backend Setup

```bash
# Go to server folder
cd server

# Install dependencies
npm install bcrypt body-parser cors dotenv express gridfs-stream jsonwebtoken mongodb mongoose nodemon

# Start backend
npm start
```

Make sure your `package.json` scripts look like this:
```json
"scripts": {
  "start": "nodemon index.js"
}
```

---

###  Environment Variables

Create a `.env` file in the `server` folder:

```env
DB_USERNAME=your_mongodb_username
DB_PASSWORD=your_mongodb_password
ACCESS_SECRET_KEY=your_access_key
REFRESH_SECRET_KEY=your_refresh_key
```

Generate secret keys using Node.js terminal:
```bash
require('crypto').randomBytes(64).toString('hex')
```

---

###  MongoDB Atlas Setup

1. Create free account at https://www.mongodb.com/atlas
2. Create a new cluster
3. Add database user with username and password
4. Allow network access from anywhere (0.0.0.0/0)
5. Copy connection string and update `db.js`

---

##  Project Structure

```
Final project/
├── client/          # React Frontend (Port 5173)
│   ├── src/
│   │   ├── components/
│   │   ├── service/
│   │   ├── constants/
│   │   └── utils/
└── server/          # Node.js Backend (Port 8000)
    ├── controller/
    ├── model/
    ├── routes/
    └── database/
```

---

##  Developed By

**Praih Alias Faiza** — BS Computer Science, Sukkur IBA University