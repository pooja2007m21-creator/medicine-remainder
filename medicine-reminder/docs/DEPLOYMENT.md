# Deployment Guide (free platforms; check their current free-tier rules)

## 0. Before you start
- `git status` must NOT show any `.env` file.
- Atlas -> Network Access: allow `0.0.0.0/0` so the hosted backend can connect.

## 1. GitHub
```bash
cd medicine-reminder
git init
git add .
git commit -m "Medicine Reminder MERN project"
git branch -M main
git remote add origin https://github.com/<your-username>/medicine-reminder.git
git push -u origin main
```
Create the empty repository on github.com first. Check that `client/` and `server/` are there and `.env` is not.

## 2. Backend on Render (Web Service)
- New -> Web Service -> connect the GitHub repo.
- Root Directory: `server`
- Build Command: `npm install`
- Start Command: `npm start`
- Environment variables: `MONGO_URI`, `JWT_SECRET` (Render sets `PORT` itself).
- After deploy, open `https://<your-backend>.onrender.com/` and confirm the "API is running" message. Free services may sleep, so the first request can take about a minute.

## 3. Frontend on Vercel or Netlify
- Import the same repo, Root Directory: `client`
- Framework: Vite, Build Command: `npm run build`, Output Directory: `dist`
- Environment variable: `VITE_API_URL=https://<your-backend>.onrender.com/api`
- `client/vercel.json` and `client/public/_redirects` are included so page refresh on `/dashboard` works.
- Redeploy after changing environment variables (Vite reads them at build time).

## 4. Test the live app
Register, login, add a medicine, mark Taken, edit, delete, logout. Then register a second user and confirm they cannot see the first user's medicines.

## 5. If deployment is not possible: screen-recording plan (2-3 minutes)
1. Show `server` terminal (`MongoDB connected`) and `client` terminal.
2. Register a new user, show the success message.
3. Login, show the welcome message with the user's name.
4. Add 3 medicines: one a few minutes in the future, one now, one earlier today.
5. Show Upcoming, Due Now and Missed labels and the summary cards.
6. Mark one as Taken, edit one, delete one.
7. Logout, try opening `/dashboard` directly -> redirected to login.
8. Show the Atlas collections: hashed password and the `user` id on medicines.
9. Show a short Postman security test.
