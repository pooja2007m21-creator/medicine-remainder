# Viva Questions and Answers

## 1. MERN and architecture
1. **What is MERN?** MongoDB (database), Express.js (backend framework), React.js (frontend library), Node.js (JavaScript runtime for the server).
2. **Why separate client and server?** They have different jobs and run on different ports; React draws the UI, Express serves JSON data and enforces security.
3. **Explain the flow when a user logs in.** React sends email/password with Fetch to `POST /api/auth/login`; Express finds the user, compares the password with bcrypt, returns a JWT; React stores it and sends it in the `Authorization` header on later requests.

## 2. React
4. **What is a component?** A reusable function that returns JSX (UI). Example: `MedicineCard`.
5. **What are props?** Inputs passed from a parent to a child component, for example `label` and `onTaken` passed to `MedicineCard`.
6. **What is `useState`?** A hook that stores data that changes (form values, medicine list); changing it re-renders the component.
7. **What is `useEffect`?** A hook for side effects such as fetching data when the page loads (`[]` dependency) or running a timer.
8. **How does the minute refresh work?** `setInterval` calls `setNow(new Date())` every 60 seconds inside `useEffect`; the labels are recalculated on each render. The cleanup function `clearInterval` stops it when leaving the page.
9. **What is React Router?** A library for page navigation without reloading: `Routes`, `Route`, `Link`, `useNavigate`, `useParams`.
10. **How are pages protected on the frontend?** `ProtectedRoute` checks whether a token exists; if not it redirects to `/login`.
11. **Why Context?** `AuthContext` shares the user and token with all components without passing props through every level.

## 3. Node, Express, REST
12. **What is Express middleware?** A function that runs before the route handler, for example `express.json()`, `cors()` and `protect`.
13. **What is a REST API?** An API that uses HTTP methods on resource URLs: GET read, POST create, PUT update, DELETE remove, PATCH partial update.
14. **Why PATCH for Taken?** Only one field (`status`) changes, so PATCH is the right method.
15. **What status codes did you use?** 200, 201, 400, 401, 404, 409, 500.
16. **What does `async/await` do?** It lets us write asynchronous code (database and network calls) in a readable top-to-bottom style, with `try/catch` for errors.

## 4. MongoDB and Mongoose
17. **What is MongoDB Atlas?** A cloud-hosted MongoDB database.
18. **What is a Mongoose schema?** It defines fields, types and validation for documents in a collection.
19. **How do you link a medicine to a user?** The `user` field stores the user's ObjectId (`ref: "User"`).
20. **Why is `email` unique?** To prevent duplicate registrations; it creates a unique index.
21. **Why `select: false` on password?** So the hash is not returned by queries by default.

## 5. Security
22. **What is bcrypt and why use it?** A hashing library; it turns passwords into salted one-way hashes so real passwords are never stored.
23. **What is a JWT?** A signed token with the user id; the server verifies the signature with `JWT_SECRET`.
24. **How does a user only see their own medicines?** The middleware gets the id from the verified token, and every query uses `{ _id: id, user: req.userId }` or `{ user: req.userId }`.
25. **Why do you never trust a user id from the frontend?** Anyone can change request data. The id inside a verified JWT cannot be forged without the secret.
26. **Why return 404, not 403, for another user's medicine?** It does not reveal that the medicine exists.
27. **Why is `.env` not on GitHub?** It contains secrets (database URI, JWT secret).

## 6. Reminder logic
28. **Why not store Due Now / Missed in the database?** They change with time, so they are calculated from the schedule and the current time. Only Pending/Taken is stored.
29. **Why compare the full date and time?** A medicine from yesterday at 11 PM must not look "Upcoming" just because 11 PM is later than the current hour.
30. **How long is a medicine "Due Now"?** 60 minutes after its time (`DUE_WINDOW_MINUTES`); after that it is Missed. Taken always wins.

## 7. UI enhancements and code structure
31. **What is a custom hook?** A function starting with `use` that reuses stateful logic. `useMedicines` loads medicines and handles Taken/Delete for two pages; `useNow` refreshes the time every minute.
32. **How are toast messages shown on any page?** `ToastContext` keeps a list of messages in state; any component calls `toast.success(...)` or `toast.error(...)`.
33. **How is an expired login handled?** `AuthContext.request` adds the JWT to protected calls; if the server answers 401 it logs out in one central place. The token's `exp` is also checked when the app starts.
34. **Why a confirmation dialog for delete?** Deleting cannot be undone, so the user must confirm first.
35. **How do search, filter and sort work?** The reminder label is calculated for every medicine, then the list is filtered by label and search text and sorted. All of it happens in the browser in `utils/reminder.js`.
36. **What does `Layout` do?** `AppLayout` wraps every logged-in page with the sidebar and top bar, so they are written once.
37. **How is the design responsive?** CSS Grid/Flexbox with media queries: the sidebar becomes a slide-in menu below 1024px and the layout stacks on phones.

## 8. Demo checklist
Be ready to: register a second user, show isolation, add three medicines at different times, show the three labels, mark as Taken, show the hashed password in Atlas, and show a 401 in Postman without a token.
