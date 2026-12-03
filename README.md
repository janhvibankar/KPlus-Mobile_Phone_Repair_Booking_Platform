# KPlus — Doorstep Mobile Repair Web Application

KPlus is a collaborative multi-page web application for browsing doorstep mobile phone repair services by brand and device model, paired with a lightweight Node.js/Express user authentication API backed by MongoDB.

> [!NOTE]
> This repository preserves the project's existing collaborative folder structure (including the nested `pass/mob third/` directory and integration snapshots) as-is prior to future cleanup.

---

## Main Features

- **User Registration & Login (`client/index.html` + `server/server.js`)**:
  - Modal-based Signup and Login forms communicating with Express endpoints (`/api/register` and `/api/login`).
  - Passwords hashed server-side using `bcryptjs` and user records stored in MongoDB.
  - Downloads a `KPlus_User_<name>.txt` summary file in the browser upon successful authentication.
- **Brand & Model Catalog (`client/second_page.html` + brand/device HTML pages)**:
  - Interactive brand selection grid routing to brand-specific model pages (Apple, Google, Infinix, iQOO, Motorola, OnePlus, Oppo, Realme, Samsung, Vivo, Xiaomi).
  - Individual device repair pages displaying categorized repair options and INR (`₹`) pricing.
- **Client-Side Repair Cart & Booking Modal**:
  - Add/remove repair services on device pages with dynamic total calculation.
  - Location selector (`Islampur`, `Sangli`, `Kolhapur`, `Karad`) and booking confirmation modal that records orders in browser `localStorage`.

---

## Technologies Used

- **Frontend**: HTML5, CSS3, Vanilla JavaScript (ES6+), Font Awesome 6 (CDN), Google Fonts (`Poppins`)
- **Backend**: Node.js (CommonJS), Express (`^5.1.0`), `cors` (`^2.8.5`), `dotenv` (`^16.5.0`)
- **Database & ODM**: MongoDB, Mongoose (`^8.13.2`)
- **Security**: `bcryptjs` (`^3.0.2`) for password hashing
- **Tooling**: npm (`package-lock.json`), VS Code Live Server

*(Note: `jsonwebtoken` and `nodemailer` are listed in `pass/mob third/server/package.json` but are not currently imported or used in `server.js`.)*

---

## Project Folder Structure

```text
kplus-main/
├── .gitignore                          # Git exclusion rules
├── README.md                           # Project documentation
├── PROJECT_GITHUB_AUDIT_REPORT.md      # Pre-upload structural and security audit
├── index.html                          # Root placeholder page (disconnected from main app)
└── pass/
    └── mob third/                      # Main application directory
        ├── client/                     # Static multi-page frontend
        │   ├── index.html              # Main application entry (Auth modal + landing page)
        │   ├── script.js               # Auth API requests, slider, FAQ, and UI handlers
        │   ├── style.css               # Stylesheet for client/index.html
        │   ├── second_page.html        # Brand selection hub
        │   ├── <brand>.html            # 11 brand model catalog pages
        │   ├── <device>.html           # 69 device-specific repair selection pages
        │   ├── l5555.html              # Unlinked draft iPhone 15 Pro Max repair page
        │   └── finalintegration/       # 82-file integration snapshot folder
        └── server/                     # Node.js / Express backend
            ├── .env.example            # Sanitized environment variable template
            ├── package.json            # Backend dependencies and scripts
            ├── package-lock.json       # Locked dependency tree
            └── server.js               # Express server, Mongoose User model, auth routes
```

---

## Setup & Execution Instructions

### Prerequisites

- [Node.js](https://nodejs.org/) (v18+ recommended, compatible with Express 5 and Mongoose 8)
- [npm](https://www.npmjs.com/)
- [MongoDB](https://www.mongodb.com/) running locally or a MongoDB connection URI

### 1. Environment Variable Setup

Create a `.env` file inside `pass/mob third/server/` from the provided `.env.example` template:

**PowerShell (Windows):**
```powershell
Copy-Item "pass/mob third/server/.env.example" "pass/mob third/server/.env"
```

**macOS / Linux:**
```bash
cp "pass/mob third/server/.env.example" "pass/mob third/server/.env"
```

Edit `pass/mob third/server/.env` and set your values:
- `PORT`: Port for the Express server (use `5000` to match the URL hardcoded in `client/script.js`).
- `MONGO_URI`: MongoDB connection string (e.g., `mongodb://127.0.0.1:27017/kplusdb`).
- `JWT_SECRET`: Secret placeholder (currently unused in `server.js`).

### 2. MongoDB Configuration

- **Local MongoDB**: Start the MongoDB service (`mongod`) on the default port `27017`. `server.js` uses `MONGO_URI` from `.env` and falls back to `mongodb://127.0.0.1:27017/kplusdb` if `MONGO_URI` is not set.
- **MongoDB Atlas / Remote**: Provide your full Atlas connection string as `MONGO_URI` in `pass/mob third/server/.env`.

### 3. Backend Installation & Execution

```bash
cd "pass/mob third/server"
npm install
npm start
```

The API server listens on `http://localhost:5000` (when `PORT=5000` is configured) and exposes:
- `POST /api/register`
- `POST /api/login`

### 4. Frontend Setup & Execution

The frontend requires no build step. Serve `pass/mob third/client/` over HTTP using a local static server (such as the VS Code **Live Server** extension or `npx serve`):

```bash
cd "pass/mob third/client"
# Example using VS Code Live Server: open client/index.html -> "Open with Live Server"
```

> [!IMPORTANT]
> Open `pass/mob third/client/index.html` rather than the root `index.html` placeholder. Make sure the backend server is running on port `5000` so login and registration requests in `client/script.js` succeed.

---

## Current Limitations & Known Issues

- **Client-Only Bookings**: Selecting repair services and clicking **Book Repair** stores booking records only in browser `localStorage` (`orders`). Bookings are not persisted to MongoDB or sent to the backend.
- **No Session / Token Validation**: Although `jsonwebtoken` is in `package.json` and `JWT_SECRET` is in `.env.example`, `server.js` does not issue or verify JWTs; frontend authentication state relies solely on `localStorage.currentUser`.
- **Hardcoded Backend URL**: `pass/mob third/client/script.js` hardcodes `http://localhost:5000/api/login` and `http://localhost:5000/api/register`.
- **Broken Links & Integration Artifacts**:
  - `client/second_page.html` contains two concatenated HTML documents and references missing assets (`styles.css`, `background.jpg`, `samsung.html` instead of `samsang.html`).
  - Several brand pages contain broken links to missing files (`services.html`, `repair_services7.html`–`repair_services11.html`, `Realme11pro.html`, `xiaomi14pro.html`, `xiaomi12Tpro.html`).
  - `pass/mob third/client/finalintegration/` and `pass/mob third/client/l5555.html` are leftover integration/draft files, and root `index.html` is an unrelated placeholder.
- **External Hotlinked Assets & Hardcoded Contact Details**: Device/brand thumbnails are hotlinked from external third-party URLs, and some HTML footers include hardcoded contact information.
- **Server Package Manifest**: `pass/mob third/server/package.json` lists transitive dependencies directly under `"dependencies"`, and `server.js` passes deprecated Mongoose connection options (`useNewUrlParser`, `useUnifiedTopology`).
