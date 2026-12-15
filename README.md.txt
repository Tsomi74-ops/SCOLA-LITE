README.md
scola-lite/
│
├── backend/        → API Node.js + Express + PostgreSQL
│   ├── src/
│   │   ├── routes/
│   │   ├── controllers/
│   │   ├── models/
│   │   └── config/
│   └── server.js
│
└── frontend/       → Interface React + Vite
    ├── src/
    └── vite.config.js
git clone https://github.com/votre-nom/scola-lite.git
cd scola-lite
cd backend
npm install
.env
DATABASE_URL=postgres://user:password@host:5432/dbname
JWT_SECRET=change_this_secret
PORT=5000
npm run dev
cd frontend
npm install
.env
VITE_API_URL=https://votre-backend.onrender.com
npm run dev
npm start
npm run build
dist



