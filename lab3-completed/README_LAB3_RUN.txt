LAB 3 - Photo Sharing Full Stack

1) Backend
- Open folder: lab3-backend
- Create .env file at the same level as index.js:
  DB_URL=mongodb+srv://USER:PASSWORD@cluster0.w2byjta.mongodb.net/photo_app?retryWrites=true&w=majority
  SESSION_SECRET=photo-sharing-secret
- Run:
  npm install
  npm run load-db
  npm start
- Backend URL: http://localhost:8081

2) Frontend
- Open folder: lab3-frontend/photo-sharing-v1
- Run:
  npm install
  npm start
- Frontend URL: http://localhost:3000

Seeded users after npm run load-db:
- login_name: ian, ellen, peregrin, rey, april, john
- password for all seeded users: pass

Main APIs implemented:
- POST /admin/login
- POST /admin/logout
- POST /user
- GET /user/list
- GET /user/:id
- GET /photosOfUser/:id
- POST /commentsOfPhoto/:photo_id
- POST /photos/new
