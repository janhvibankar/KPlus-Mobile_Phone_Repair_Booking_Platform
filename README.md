# KPlus — Doorstep Mobile Repair Web Application

KPlus is a collaborative multi-page web application for discovering doorstep mobile phone repair services across major smartphone brands and models, paired with a Node.js, Express, and MongoDB authentication backend.

For full requirements, system architecture, database design, API specifications, testing scenarios, and technical analysis, see **[docs/KPLUS_PROJECT_DOCUMENTATION.md](./docs/KPLUS_PROJECT_DOCUMENTATION.md)**.

---

## Project Overview

KPlus provides a web interface where smartphone users can register or log in, choose a mobile brand and device model, view component-level repair prices in INR (`₹`), select a service location, and assemble a repair estimate in an interactive service cart.

> [!NOTE]
> This repository preserves the project's original collaborative structure inside `pass/mob third/` (alongside a root placeholder `index.html` and draft `l5555.html` retained for manual review) so existing functionality remains intact while documentation and repository hygiene are established.

---

## Problem Statement

Smartphone owners seeking local repair services often lack clear, upfront component pricing by brand and device model before visiting a repair center, and must visit shops in person to inquire about screen, battery, camera, or charging repairs.

## Project Objectives

- Provide a centralized, browser-accessible catalog of smartphone repair services organized by brand and device model.
- Authenticate users securely on a backend API with hashed credentials stored in MongoDB.
- Allow users to estimate repair costs interactively by adding/removing services and selecting a regional service city.
- Establish clean, reproducible setup documentation and repository hygiene for collaborative development and GitHub hosting.

## Proposed Solution

KPlus implements a decoupled static multi-page frontend (`pass/mob third/client/`) connected to an Express REST API (`pass/mob third/server/`):
- User registration and login are persisted in MongoDB (`users` collection) using `bcryptjs` password hashing.
- Brand catalogs (11 brands) and device repair pages (69 models) render pricing and service selection dynamically in the browser, recording confirmed repair selections locally in `localStorage`.

---

## Key Features & Current Status

| Feature | Implementation Status | Details |
| :--- | :--- | :--- |
| **User Registration & Login** | Implemented | `POST /api/register` and `POST /api/login` in `server.js` with `bcryptjs` password hashing and MongoDB persistence. |
| **Auth Gate & Account Export** | Implemented | `client/index.html` + `script.js` block content until login/signup succeeds, store `currentUser` in `localStorage`, and download `KPlus_User_<name>.txt`. |
| **Brand & Model Catalog** | Partially Implemented | 11 brand pages and 69 device repair pages exist; some cross-page links have filename mismatches (see [Limitations](#limitations--known-issues)). |
| **Repair Cart & Cost Estimator** | Frontend-Only | Add/remove repair services and view dynamic `₹` totals on device pages; orders are saved only to browser `localStorage` (`orders`). |
| **Hero Slider & FAQ Accordions** | Frontend-Only | Interactive image carousel and expandable FAQ items on `client/index.html` and `client/second_page.html`. |
| **Landing Page Service CTAs & JWTs** | Not Implemented | Service card `"Book Now"` buttons have no listeners; `#bookNowBtn` triggers an `alert()`; `jsonwebtoken` and `nodemailer` in `package.json` are unused. |

---

## Technology Stack

| Layer | Technologies & Versions |
| :--- | :--- |
| **Frontend** | HTML5, CSS3 (Flexbox, CSS Grid, media queries), Vanilla JavaScript (ES6+), `fetch` API, `localStorage`, `Blob` API |
| **Frontend CDNs** | Font Awesome (`6.0.0`, `6.0.0-beta3` via `cdnjs.cloudflare.com`), Google Fonts (`Poppins`) |
| **Backend** | Node.js (CommonJS), Express (`^5.1.0` / `5.1.0`), `cors` (`^2.8.5` / `2.8.5`), `dotenv` (`^16.5.0` / `16.5.0`) |
| **Database & ODM** | MongoDB, Mongoose (`^8.13.2` / `8.13.2`), `mongodb` driver (`^6.15.0`) |
| **Authentication** | `bcryptjs` (`^3.0.2` / `3.0.2`) *(Note: `jsonwebtoken` `^9.0.2` and `nodemailer` `^6.10.1` are present in `package.json` but unused)* |
| **Tooling** | npm (`package-lock.json` lockfileVersion 3), VS Code Live Server |

---

## System Architecture Overview

```mermaid
flowchart LR
    Browser["User Browser (HTML/CSS/Vanilla JS)"] -->|"POST /api/register, /api/login (CORS + JSON)"| Express["Express Server (server.js :5000)"]
    Express -->|"Mongoose User Model"| MongoDB["MongoDB (kplusdb.users)"]
    Browser -->|"Static Page Navigation"| Catalog["11 Brand Pages -> 69 Device Pages"]
    Catalog -->|"Save currentUser & orders"| LocalStorage["Browser localStorage"]
```

- **Frontend-Backend Communication:** Only `pass/mob third/client/script.js` calls the Express server (`http://localhost:5000/api/register` and `http://localhost:5000/api/login`).
- **Static Navigation & Local Cart:** Moving from `client/index.html` → `second_page.html` → brand pages → device pages uses standard `window.location.href` redirects, with repair bookings stored locally in `localStorage`.

---

## Application Workflow

1. Open `pass/mob third/client/index.html` via an HTTP server.
2. Register a new account or log in via the authentication modal.
3. Upon successful authentication, the main landing page unlocks and downloads a `.txt` account summary.
4. Click **Get Started** to open `second_page.html` and pick a smartphone brand.
5. Select a device model on the brand page to open its repair service page.
6. Choose a service location (`Islampur`, `Sangli`, `Kolhapur`, `Karad`), add repair services to the cart, and click **Book Repair** to display the confirmation modal and save the booking to `localStorage`.

---

## Repository Directory Structure

```text
kplus-main/
├── .gitignore                          # Excludes node_modules, .env, IDE settings, OS files, logs
├── README.md                           # Repository overview and setup guide
├── index.html                          # Root placeholder page (disconnected from main app)
├── docs/
│   └── KPLUS_PROJECT_DOCUMENTATION.md  # Complete formal project documentation
└── pass/
    └── mob third/                      # Main collaborative application directory
        ├── client/                     # Static multi-page frontend
        │   ├── index.html              # Main frontend entry (Auth modal + landing page)
        │   ├── script.js               # Auth API requests, slider, FAQ, .txt download
        │   ├── style.css               # Landing page stylesheet
        │   ├── second_page.html        # Brand selection page
        │   ├── <brand>.html            # 11 brand model selection pages
        │   ├── <device>.html           # 69 device repair service & cart pages
        │   └── l5555.html              # Unlinked draft repair page (preserved for review)
        └── server/                     # Node.js / Express backend
            ├── .env.example            # Sanitized environment template
            ├── package.json            # Backend manifest & dependencies
            ├── package-lock.json       # npm lockfile (v3)
            └── server.js               # Express app, Mongoose User model, auth routes
```

---

## Database Overview

- **Engine & ODM:** MongoDB connected through Mongoose (`pass/mob third/server/server.js`).
- **Database Fallback Name:** `kplusdb` (`mongodb://127.0.0.1:27017/kplusdb` when `MONGO_URI` is unset).
- **Collection:** `users` (Mongoose model `User` with `name`, unique `email`, `phone`, `password` bcrypt hash, `joined`, and `lastLogin`).
- **Important Note:** Repair services and booking orders are **not** stored in MongoDB; they exist solely as client-side JavaScript arrays and `localStorage.orders`.

---

## API Overview

Base URL (local default): `http://localhost:5000` (when `PORT=5000` is configured in `.env`)

| Method | Endpoint | Purpose | Request Fields | Success Response |
| :--- | :--- | :--- | :--- | :--- |
| `POST` | `/api/register` | Create a new user account with hashed password | `name`, `email`, `phone`, `password` | `200` `{ success: true, user }` |
| `POST` | `/api/login` | Authenticate existing user and update `lastLogin` | `email`, `password` | `200` `{ success: true, user }` |

See [docs/KPLUS_PROJECT_DOCUMENTATION.md](./docs/KPLUS_PROJECT_DOCUMENTATION.md#10-api-documentation) for full request/response schemas and error payloads.

---

## Installation & Running Locally

### Prerequisites

- **Node.js** and **npm** (required by Express `^5.1.0` and Mongoose `^8.13.2`)
- **MongoDB** (local `mongod` instance or remote MongoDB / Atlas connection URI)
- A static HTTP server for the frontend (e.g., VS Code **Live Server** extension)

### Step-by-Step Installation

1. **Clone the repository:**
   ```bash
   git clone <your-repository-url>
   cd kplus-main
   ```

2. **Install backend dependencies:**
   ```bash
   cd "pass/mob third/server"
   npm install
   ```

3. **Configure environment variables using `.env.example`:**

   *PowerShell (Windows):*
   ```powershell
   Copy-Item .env.example .env
   ```

   *macOS / Linux:*
   ```bash
   cp .env.example .env
   ```

   Open `pass/mob third/server/.env` and configure:
   - `PORT=5000` *(recommended to match `http://localhost:5000` in `client/script.js`)*
   - `MONGO_URI=mongodb://127.0.0.1:27017/kplusdb` *(or your MongoDB connection string)*
   - `JWT_SECRET=replace_with_your_jwt_secret` *(reserved; unused by `server.js`)*

4. **Ensure MongoDB is running** on port `27017` (or that your `MONGO_URI` target is reachable).

### Running the Application

- **Start the backend API** (from `pass/mob third/server/`):
  ```bash
  npm start
  ```
  Expected console output: `Server running on port 5000`

- **Start the frontend** (from `pass/mob third/client/`):
  Open `pass/mob third/client/index.html` using VS Code **Live Server** (ports `5501`/`5502` are configured in `.vscode/settings.json` / `pass/.vscode/settings.json`) or any local static HTTP server.

> [!IMPORTANT]
> Open `pass/mob third/client/index.html`, not the placeholder `index.html` at the repository root. Keep the backend server running on port `5000` while testing login and registration.

---

## Available Scripts & Commands

Defined in `pass/mob third/server/package.json`:

| Command | Script Definition | Description |
| :--- | :--- | :--- |
| `npm start` | `node server.js` | Starts the Express backend server. |
| `npm test` | `echo "Error: no test specified" && exit 1` | Placeholder script; no automated test suite is configured. |

---

## Screenshots

*No screenshot image files are currently stored in this repository. Add captured screenshots under `docs/images/` and update the links below:*

- **Authentication Modal & Landing Page:** `<!-- Placeholder: docs/images/landing-auth.png -->`
- **Brand Selection Page:** `<!-- Placeholder: docs/images/brand-selection.png -->`
- **Device Model Catalog:** `<!-- Placeholder: docs/images/device-models.png -->`
- **Repair Service Cart & Confirmation Modal:** `<!-- Placeholder: docs/images/repair-booking.png -->`

---

## Limitations & Known Issues

- **Client-Only Bookings:** Repair bookings are saved only in browser `localStorage` and are never persisted to MongoDB.
- **No Server-Side Session/JWT Enforcement:** Login returns user JSON without issuing JWTs or session cookies (`jsonwebtoken` is unused).
- **Hardcoded Localhost API URL:** `client/script.js` hardcodes `http://localhost:5000/api/...`.
- **Broken Links & Template Divergence:**
  - `client/second_page.html` contains two concatenated `<!DOCTYPE html>` documents and references missing `styles.css`, `background.jpg`, and `samsung.html` (actual file is `samsang.html`).
  - Several brand pages contain broken targets (`services.html`, `repair_services7.html`–`11.html`, `Realme11pro.html`, `xiaomi14pro.html`, `xiaomi12Tpro.html`).
  - 41 device repair pages call `document.getElementById('couponCode').value = ''` in `bookRepair()` even though `#couponCode` was removed from the HTML, causing a runtime `TypeError` at the end of booking.
- **Legacy Artifacts & Dependency Clutter:** `l5555.html` (unlinked draft), root `index.html`, hotlinked external images, and flattened transitive dependencies in `server/package.json`.

### Planned / Future Enhancements

- Persist bookings and device service catalogs in MongoDB with REST endpoints.
- Implement JWT issuance/verification middleware and server-side input validation.
- Consolidate the 69 static device pages into a single data-driven frontend template and fix broken links.

---

## Contributors

This project was developed collaboratively by a student team. Because the codebase was added in a single combined initial commit, individual authorship of specific pages or backend modules cannot be determined from the Git history alone.

---

## License

No `LICENSE` file is currently present in the repository root. The backend manifest (`pass/mob third/server/package.json`) declares `"license": "ISC"`.

---

## Detailed Documentation

For complete requirements analysis, feasibility study, system architecture diagrams, module descriptions, database design, API specifications, security review, testing scenarios, and appendices, read **[docs/KPLUS_PROJECT_DOCUMENTATION.md](./docs/KPLUS_PROJECT_DOCUMENTATION.md)**.
