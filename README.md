## docker-testapp

A minimal Node.js + Express web app with a simple signup form backed by a MongoDB database, containerized with Docker for easy packaging and deployment. 🐳

---

### Overview

- **Backend**: `Node.js` + `Express`
- **Database**: `MongoDB` (`apnacollege-db` / `users` collection)
- **Frontend**: Static `HTML + CSS` served from `public/`
- **Port**: App listens on **`5050`**
- **Purpose**: Small learning project to understand:
  - Building a Node.js API
  - Connecting to MongoDB from Node
  - Packaging the app with a simple `Dockerfile`

---

### Project Structure

.
├─ Dockerfile          # Docker image definition for the Node app
├─ package.json        # Dependencies (Express, MongoDB driver)
├─ server.js           # Express server + MongoDB integration
└─ public/
   ├─ index.html       # Simple signup page (form posts to /addUser)
   └─ style.css        # Basic styling for the form/page
