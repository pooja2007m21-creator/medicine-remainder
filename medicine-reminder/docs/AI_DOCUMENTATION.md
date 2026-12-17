# AI-Assisted Development Documentation

I used AI (Claude) responsibly for the tasks below. I did **not** assume generated code works: each item records what I checked and tested.

> **Instructions for you (Pooja):** The "Prompt" and "AI output" sections are ready from this project. Fill the **What I checked / changed / How I tested** lines with what you *actually* did and saw. Write them in your own words after testing. Do not copy these hints blindly.

---
## Task 1: Generating React components and UI
**Prompt used:** "Act as a MERN developer and UI/UX designer. Build the Login, Register, Dashboard, Add Medicine and Edit Medicine pages in React with React Router, useState and useEffect, in a white and light-blue healthcare theme, with validation, loading states and error messages."
**AI-generated output:** `client/src/pages/*`, `client/src/components/*`, `client/src/index.css`.
**What I checked:** _(e.g. every button works, validation messages show, the layout on phone width, no hardcoded user or medicine data)_
**What I corrected or changed:** _(write your real changes, e.g. colours, text, spacing)_
**How I tested:** _(e.g. submitted empty forms, mismatched passwords, resized the browser to mobile width)_
**One-line verification note:** _AI-generated UI checked manually in the browser on desktop and mobile; validation messages tested._

---
## Task 2: Generating Express REST APIs, models and JWT auth
**Prompt used:** "Create an Express + Mongoose backend with User and Medicine models, register/login with bcryptjs and JWT, a verification middleware, and CRUD plus PATCH /taken routes where every medicine query filters by both medicine id and the authenticated user's id."
**AI-generated output:** `server/models/*`, `server/controllers/*`, `server/routes/*`, `server/middleware/*`.
**What I checked:** _(e.g. password is hashed in Atlas, user id comes from the JWT, status codes)_
**What I corrected or changed:** _(your real changes)_
**How I tested:** _(Postman tests A1-C6 from docs/POSTMAN_TESTING_GUIDE.md; note results)_
**One-line verification note:** _AI-generated API tested endpoint by endpoint in Postman, including cross-user access returning 404._

---
## Task 3: Reminder logic and debugging
**Prompt used:** "Write simple JavaScript to label a medicine as Due Now, Upcoming, Missed or Taken by comparing the full scheduled date and time with the current local time. Taken must take priority."
**AI-generated output:** `client/src/utils/reminder.js` and the dashboard's use of it.
**What I checked:** _(date AND time are both compared, not only hours/minutes; the 60-minute Due Now window)_
**What I corrected or changed:** _(your real changes)_
**How I tested:** _(added medicines a few minutes ahead, now, and earlier today; watched labels change; marked one as Taken)_
**One-line verification note:** _Reminder labels verified by creating medicines at past, current and future times and watching the dashboard update._

---
## Task 4 (optional): README documentation
**Prompt used:** "Generate a README with title, features, setup, env variable names, API docs, security and reminder explanation."
**What I checked / changed / tested:** _(no secrets in README; setup steps followed on a clean folder)_
**One-line verification note:** _README steps followed from scratch; no secrets included._
