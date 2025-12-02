# MEAN Item Viewer Backend

This is the **Node.js/Express backend** for a simple MEAN stack _Item Viewer_ application. It exposes a REST API to manage items stored in MongoDB.

---

## Tech Stack

- **Node.js** + **Express** – HTTP server and routing.
- **MongoDB** + **Mongoose** – Data persistence and schema modeling.
- **dotenv** – Environment variable management.
- **cors** – Cross-Origin Resource Sharing middleware.

---

## Features

- Connects to MongoDB using Mongoose (see `config/connect.js`).
- Exposes an `/api/items` resource with:
  - `GET /api/items` – Retrieve all items.
  - `POST /api/items` – Create a new item (or bulk create when an array is sent).
- Each item has:
  - `title` (string, required)
  - `desc` (string, required)
  - `createdAt` / `updatedAt` (automatic timestamps from Mongoose).

---

## Installation & Running Locally

1. Navigate to the backend folder:

   ```bash
   cd backend
   ```

2. Install dependencies:

   ```bash
   npm install
   ```

3. Configure environment variables in a `.env` file (already referenced by the app), for example:

   ```env
   PORT=5000
   MONGO_URI=mongodb://localhost:27017/item-viewer
   ```

4. Start the server:

   ```bash
   npm start
   # or for development with auto-reload (if nodemon is installed):
   npm run dev
   ```

5. The server will run on (by default):

   ```text
   http://localhost:5000
   ```

   Available endpoints:

   - `GET /api/items`
   - `POST /api/items`

---

## Author

**Eng. Abdelaziz Mohamed**

- [LinkedIn](https://www.linkedin.com/in/abdelaziz)
- [GitHub](https://github.com/Abdelaziz-Mohammed)
