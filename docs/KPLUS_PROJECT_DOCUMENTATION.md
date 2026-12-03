# KPlus — Complete Project Documentation

**Document Version:** 1.0  
**Project Name:** KPlus (Doorstep Mobile Repair Web Application)  
**Repository Root:** `kplus-main/`  
**Documentation Scope:** Formal technical, architectural, and functional documentation derived strictly from direct inspection of the KPlus codebase (`pass/mob third/client/` and `pass/mob third/server/`).

---

## Table of Contents

1. [Project Introduction](#1-project-introduction)
2. [Project Objectives](#2-project-objectives)
3. [Existing System and Proposed System](#3-existing-system-and-proposed-system)
4. [Requirement Specification](#4-requirement-specification)
5. [Feasibility Study](#5-feasibility-study)
6. [Technology Stack and Tools](#6-technology-stack-and-tools)
7. [System Architecture](#7-system-architecture)
8. [Detailed Module Description](#8-detailed-module-description)
9. [Database Design](#9-database-design)
10. [API Documentation](#10-api-documentation)
11. [Application Workflow](#11-application-workflow)
12. [User Interface Documentation](#12-user-interface-documentation)
13. [Implementation Details](#13-implementation-details)
14. [Security Considerations](#14-security-considerations)
15. [Installation and Execution](#15-installation-and-execution)
16. [Testing and Validation](#16-testing-and-validation)
17. [Results and Discussion](#17-results-and-discussion)
18. [Limitations and Known Issues](#18-limitations-and-known-issues)
19. [Future Scope](#19-future-scope)
20. [Conclusion](#20-conclusion)
21. [References](#21-references)
22. [Appendices](#22-appendices)

---

## 1. Project Introduction

- **Project Name:** KPlus — Doorstep Mobile Repair Web Application
- **Project Overview:**  
  KPlus is a collaborative multi-page web application designed to let users authenticate, browse supported smartphone brands and device models, review repair service pricing in Indian Rupees (`₹`), select a service location, and confirm repair selections through an interactive browser cart, supported by a Node.js, Express, and MongoDB authentication backend.
- **Background:**  
  Developed as a collaborative academic/beginner team project, different contributors created brand-specific and device-specific frontend HTML pages using shared templates, later combining them with a Node.js/Express/MongoDB authentication service inside `pass/mob third/`.
- **Problem Statement:**  
  Customers needing smartphone repairs typically lack an organized online catalog showing device-specific component pricing (such as display, battery, charging port, camera, or back panel repairs) across multiple manufacturers and regional service locations without visiting a physical store first.
- **Motivation:**  
  To bridge the gap between repair service providers and smartphone owners by offering transparent model-level repair menus, straightforward cost estimation, and basic user account persistence using approachable web technologies.
- **Purpose of the Project:**  
  Build a functional prototype demonstrating full-stack user registration/login with hashed passwords in MongoDB alongside a multi-brand, multi-device service catalog and client-side booking confirmation interface.
- **Scope:**  
  - **In Scope (Implemented / Partially Implemented):** User signup and login via REST API + MongoDB (`users` collection), gated landing page, `.txt` user detail export, 11 smartphone brand catalogs, 69 device repair pages with dynamic cart calculation, regional city dropdown (`Islampur`, `Sangli`, `Kolhapur`, `Karad`), and `localStorage` order confirmation.
  - **Out of Scope (Not Implemented):** Server-side order/booking persistence, payment gateway integration, technician dispatch/tracking, admin dashboard, automated email notifications, and JWT session validation.
- **Target Users:**  
  - Smartphone owners in the listed regional service cities looking for doorstep repair estimates.
  - Small mobile repair businesses or student developers prototyping a service-booking portal.
- **Expected Outcomes:**  
  - Verified user registration and login backed by MongoDB with salted `bcryptjs` password hashes.
  - Guided navigation from landing page → brand selection → device model selection → repair cost calculation.
  - Clear identification of integration gaps so the project can be safely hosted on GitHub and refactored incrementally.

---

## 2. Project Objectives

### Primary Objectives
1. Provide a web portal where users can create an account, log in securely, and access mobile repair information.
2. Organize repair offerings across 11 smartphone brands and 69 specific device models with transparent pricing.
3. Enable users to select multiple repair services for a chosen model and compute the total estimated cost automatically.

### Secondary Objectives
1. Separate authentication persistence (Node.js + Express + MongoDB) from static presentation pages so each layer can evolve independently.
2. Provide an intuitive, responsive landing page and model grid usable across desktop and mobile viewports.
3. Document system architecture, known defects, and setup instructions clearly for evaluators and contributors.

### Functional Goals vs. Technical Goals

| Category | Goals |
| :--- | :--- |
| **Functional Goals** | User signup & login; mandatory auth gate on entry; brand selection; device model selection; dynamic add/remove repair cart; city selection; booking confirmation modal; user detail summary download (`.txt`). |
| **Technical Goals** | RESTful JSON API (`POST /api/register`, `POST /api/login`); Mongoose ODM modeling with unique email constraints; `bcryptjs` password hashing; CORS-enabled client-server communication; environment-based configuration via `dotenv`. |

---

## 3. Existing System and Proposed System

### Traditional / Existing Approach
In a conventional offline mobile repair workflow, customers typically contact local shops by phone or visit in person to ask whether their specific phone model is supported, compare prices for individual issues (screen, battery, charging port), and schedule pickup or drop-off manually.

### Limitations of the Traditional Approach
- No self-service browsing of supported brands and models before contacting a shop.
- Lack of itemized upfront repair pricing for comparing multiple issues at once.
- Manual tracking of customer inquiries without structured digital registration.

### Proposed KPlus Solution
KPlus proposes a web-based self-service portal where authenticated users browse a structured catalog of 11 smartphone brands and 69 device models, view itemized service prices, calculate a combined estimate in real time, choose a nearby service city, and receive an immediate booking confirmation modal.

### Comparison Between Existing and Proposed Systems

| Aspect | Traditional Offline Process | KPlus Web Application (Current State) |
| :--- | :--- | :--- |
| **Service Discovery** | Phone call or physical shop visit | Web catalog organized by brand and device model |
| **Price Visibility** | Verbal quote on inquiry | Itemized prices (`₹`) displayed per repair service with strikethrough reference prices |
| **Multi-Service Estimation** | Manual calculation | Dynamic JavaScript cart (`addToCart`, `removeFromCart`, `updateTotalAmount`) |
| **User Accounts** | Paper records or none | MongoDB-backed registration and login with `bcryptjs` password hashing |
| **Booking Persistence** | Physical receipt / register | Browser `localStorage.orders` only *(server-side persistence is a future enhancement)* |

---

## 4. Requirement Specification

### 4.1 Functional Requirements

| ID | Requirement | Status in Codebase | Evidence / Source Files |
| :--- | :--- | :--- | :--- |
| **FR-01** | Users can register with name, email, phone, and password (minimum 6 characters, matching confirm password). | **Implemented** | `client/index.html`, `client/script.js` (`handleSignup`), `server/server.js` (`POST /api/register`) |
| **FR-02** | Duplicate email registrations are rejected with an error message. | **Implemented** | `server/server.js` (`User.findOne({ email })` returning HTTP `400`) |
| **FR-03** | Registered users can log in with email and password verified against hashed credentials. | **Implemented** | `client/script.js` (`handleLogin`), `server/server.js` (`POST /api/login`, `bcrypt.compare`) |
| **FR-04** | Landing page content remains hidden behind an auth modal until login/signup succeeds or `localStorage.currentUser` exists. | **Implemented** | `client/script.js` (`init`, `isLoggedIn`, `showMainContent`) |
| **FR-05** | Authenticated users see their initials in the header avatar and can log out. | **Implemented** | `client/script.js` (`updateAuthUI`, `handleLogout`) |
| **FR-06** | Successful login or registration automatically downloads a `.txt` account summary file. | **Implemented** | `client/script.js` (`formatUserData`, `downloadUserData`) |
| **FR-07** | Users can navigate from the landing page to brand selection (`second_page.html`), then to a brand's model list, and then to a device's repair page. | **Partially Implemented** | Works for most routes; broken links exist for `Samsung` (`samsung.html` vs `samsang.html`), `Realme11pro.html`, `xiaomi14pro.html`, `xiaomi12Tpro.html`, `services.html`, and `repair_services7–11.html`. |
| **FR-08** | Users can select a city, add/remove repair services on a device page, and view the live total. | **Implemented** | `client/14pro.html`, `client/galaxys23.html`, and 67 sibling device pages |
| **FR-09** | Clicking **Book Repair** displays a confirmation modal and records the booking. | **Partially Implemented** *(Frontend-only + regression)* | Works on Apple/Samsung/draft pages via `localStorage.orders`; **throws a `TypeError`** at line `document.getElementById('couponCode').value = ''` on 41 device pages after modal display and `localStorage` save. |
| **FR-10** | Users can apply promo code `ONGO10` for a 10% discount. | **Partially Implemented** *(Legacy only)* | Present only in `client/infinixSmart8.html` and unused `client/l5555.html`; removed/commented out in other device pages. |
| **FR-11** | Landing page service cards (`"Book Now"`) and header `"Book Now"` button redirect to booking. | **Not Implemented** | Service card `.service-btn` elements have no click handlers; `#bookNowBtn` only triggers `alert('Redirecting to booking page...');`. |
| **FR-12** | Bookings are stored in MongoDB and associated with authenticated user IDs. | **Not Implemented** | No booking Mongoose schema or API endpoint exists in `server/server.js`. |

### 4.2 Non-Functional Requirements

| Attribute | Verified Actual State vs. Desired / Recommended Requirement |
| :--- | :--- |
| **Usability** | **Verified:** Clean visual cards, clear `₹` pricing, FAQ accordions, and confirmation modals. **Gap:** Broken links, `alert()` popups, duplicate HTML in `second_page.html`, and missing back-navigation breadcrumbs (`href="#"`). |
| **Performance** | **Verified:** Lightweight static HTML/CSS/JS with zero build overhead. **Gap:** `client/apple.html` embeds large Base64 JPEG data URIs (~40.5 KB file), and ~50 external domains are hotlinked. |
| **Security** | **Verified:** Passwords are salted and hashed with `bcryptjs` (cost `10`), password fields are stripped from API JSON responses, and `.env` is excluded via `.gitignore`. **Gap:** No JWT/session enforcement, no server-side input validation/rate limiting, and wildcard CORS (`app.use(cors())`). |
| **Reliability** | **Verified:** Auth endpoints wrap DB operations in `try/catch`. **Gap:** 41 device pages throw a JS `TypeError` on `#couponCode` during `bookRepair()`, and external hotlinked images can fail. |
| **Maintainability** | **Gap (Critical):** Duplicating 69 standalone HTML files rather than using a shared template/API caused template drift (`l5555.html`, `#couponCode` mismatch). |
| **Compatibility** | **Verified:** Uses standard HTML5, CSS3, and ES6+ supported by modern desktop/mobile browsers. **Gap:** Filenames with spaces (`Realme 11 pro.html`, `Moto G735G.html`) and mixed casing can cause issues on case-sensitive Linux servers. |
| **Scalability** | **Desired / Recommended:** Current static per-model HTML architecture does not scale cleanly to hundreds of devices without moving catalog data into MongoDB or JSON. |

### 4.3 Hardware and Software Requirements *(Inferred from Stack)*

- **Development & Runtime Software:**
  - Operating System: Windows 10/11, macOS, or Linux
  - Runtime: Node.js (v18+ recommended for Express 5 / Mongoose 8 compatibility; not pinned in `package.json`) and npm
  - Database: MongoDB Community Server (local port `27017`) or MongoDB Atlas cluster
  - Static HTTP Server: VS Code Live Server extension (or equivalent local static server)
  - Browser: Modern Chromium, Firefox, Safari, or Edge
- **Minimum Hardware *(Recommended baseline)*:**
  - Dual-core CPU, 4 GB RAM (8 GB recommended when running MongoDB, Node.js, IDE, and browser concurrently), ~500 MB free disk space.

### 4.4 Constraints and Assumptions
- **Constraints:** Backend API URL is hardcoded to `http://localhost:5000` in `client/script.js`; frontend and backend run on separate local ports requiring CORS.
- **Assumptions:** MongoDB is running and reachable via `MONGO_URI` before authentication requests are made; internet access is available to load Google Fonts, Font Awesome CDN, and hotlinked device images.

---

## 5. Feasibility Study

*(Assessments below reflect engineering judgment based on the inspected implementation rather than benchmarked production metrics.)*

- **Technical Feasibility:** **High (for current prototype).** Standard HTML/CSS/JS, Express 5, Mongoose 8, and MongoDB run reliably on commodity hardware with minimal setup. Scaling the catalog or adding server-side bookings is technically straightforward via additional Mongoose schemas and Express routes.
- **Operational Feasibility:** **Moderate.** Local execution requires starting both MongoDB/Node.js (`server/`) and a static server (`client/`). End-users can navigate the UI intuitively, though broken brand/model links and client-only booking persistence currently limit real-world operations.
- **Economic Feasibility:** **High.** All core technologies (Node.js, Express, MongoDB Community, Mongoose, `bcryptjs`, Font Awesome Free CDN, Google Fonts) are open-source or free-tier compatible, incurring zero licensing cost for development and academic evaluation.

---

## 6. Technology Stack and Tools

Versions verified from `pass/mob third/server/package.json` and `pass/mob third/server/package-lock.json`:

| Technology / Tool | What It Is | Where Used | Why Used in KPlus |
| :--- | :--- | :--- | :--- |
| **HTML5** | Markup language for web documents | `client/*.html` (83 HTML files in `client/` root) | Structures landing page, auth modal, brand grids, and device service pages |
| **CSS3** | Styling language with Flexbox, Grid, CSS variables, media queries | `client/style.css` and inline `<style>` blocks | Provides responsive layout, card hover effects, gradients, and modal styling |
| **JavaScript (ES6+)** | Browser scripting language | `client/script.js` and inline `<script>` tags | Handles DOM updates, `fetch` API auth calls, `localStorage`, slider, and cart math |
| **Node.js** | Server-side JavaScript runtime | `pass/mob third/server/` | Executes the Express HTTP server using JavaScript across full stack |
| **Express (`^5.1.0` / `5.1.0`)** | Minimalist Node.js web framework | `server/server.js` | Defines REST API routes (`/api/register`, `/api/login`) and JSON body parsing |
| **MongoDB + `mongodb` (`^6.15.0`)** | NoSQL document database | `kplusdb` database via `MONGO_URI` | Persists registered user documents flexibly |
| **Mongoose (`^8.13.2` / `8.13.2`)** | MongoDB Object Data Modeling (ODM) library | `server/server.js` | Enforces `userSchema` structure, unique email constraint, and async queries |
| **`bcryptjs` (`^3.0.2` / `3.0.2`)** | Pure-JS bcrypt password hashing library | `server/server.js` | Hashes passwords before saving and verifies hashes during login |
| **`cors` (`^2.8.5` / `2.8.5`)** | Express CORS middleware | `server/server.js` | Permits browser requests from static frontend ports (`5501`/`5502`) to port `5000` |
| **`dotenv` (`^16.5.0` / `16.5.0`)** | Environment variable loader | `server/server.js` (line 1) | Loads `PORT` and `MONGO_URI` from `server/.env` into `process.env` |
| **`jsonwebtoken` (`^9.0.2`), `nodemailer` (`^6.10.1`)** | JWT & email libraries | `server/package.json` only | Installed in manifest for planned auth/email features; **unused in `server.js`** |
| **Font Awesome & Google Fonts** | Icon library & web font CDN | `client/index.html`, brand pages | Supplies UI icons and `Poppins` typography without local font files |
| **npm & VS Code Live Server** | Package manager & local dev server | `server/package-lock.json`, `.vscode/settings.json` | Manages backend dependencies and serves static frontend files locally |

---

## 7. System Architecture

### Architectural Overview
KPlus uses a **two-tier web architecture with static multi-page client delivery**:
1. **Frontend Tier (`pass/mob third/client/`):** Static HTML pages, `style.css`, and `script.js` served over HTTP. Each brand and device page is an independent HTML document. State shared across pages uses browser `localStorage`.
2. **Backend Tier (`pass/mob third/server/server.js`):** A single-process Express 5 REST API listening on `PORT` (`5000` via `.env`, fallback `3000`). Only authentication routes exist.
3. **Database Tier (MongoDB):** Stores user documents in `kplusdb.users`. Repair catalogs live inside client JS arrays, and bookings live in browser `localStorage`.

### Diagram 1: Overall System Architecture

```mermaid
flowchart TD
    User["User Browser"]
    subgraph ClientTier["Frontend Static Pages (Live Server :5501/:5502)"]
        Landing["client/index.html + script.js + style.css"]
        BrandHub["client/second_page.html"]
        BrandPages["11 Brand HTML Pages"]
        DevicePages["69 Device Repair HTML Pages"]
        LocalStore["Browser localStorage (currentUser, orders)"]
    end

    subgraph BackendTier["Backend API (Node.js + Express :5000)"]
        ExpressApp["server.js (cors + express.json)"]
        AuthRoutes["POST /api/register & POST /api/login"]
        Bcrypt["bcryptjs (Hash & Compare)"]
    end

    subgraph DataTier["Database Layer"]
        Mongo["MongoDB (kplusdb -> users collection)"]
    end

    User --> Landing
    Landing -->|"fetch JSON over HTTP"| ExpressApp
    ExpressApp --> AuthRoutes
    AuthRoutes --> Bcrypt
    AuthRoutes -->|"Mongoose User Model"| Mongo
    Landing -->|"Store currentUser"| LocalStore
    Landing -->|"Get Started link"| BrandHub
    BrandHub -->|"window.location.href"| BrandPages
    BrandPages -->|"window.location.href"| DevicePages
    DevicePages -->|"Save pending order"| LocalStore
```

### Diagram 2: User Registration and Login Flow

```mermaid
sequenceDiagram
    actor User
    participant UI as "client/index.html + script.js"
    participant API as "Express server.js (/api/register, /api/login)"
    participant DB as "MongoDB (users)"

    User->>UI: "Submit Sign Up or Login form"
    UI->>UI: "Validate fields (non-empty, email regex, password >= 6)"
    UI->>API: "POST /api/register or /api/login (JSON)"
    API->>DB: "User.findOne({ email })"
    alt "Register: new email"
        API->>API: "bcrypt.hash(password, 10)"
        API->>DB: "new User(...).save()"
        API-->>UI: "200 { success: true, user }"
    else "Login: email found & bcrypt.compare true"
        API->>DB: "Update lastLogin & save()"
        API-->>UI: "200 { success: true, user }"
    else "Duplicate email or invalid credentials"
        API-->>UI: "400 { success: false, message }"
    end
    UI->>UI: "Save currentUser to localStorage & download .txt"
    UI-->>User: "Hide authModal & reveal mainContent"
```

### Diagram 3: Actual Booking Workflow

```mermaid
flowchart TD
    Start["User opens device page (e.g. 14pro.html)"] --> Render["DOMContentLoaded: renderServices() from inline JS array"]
    Render --> SelectLoc["User selects city (Islampur / Sangli / Kolhapur / Karad)"]
    SelectLoc --> AddRemove["User clicks Add / Remove -> updates selectedServices[] & totalAmount"]
    AddRemove --> ClickBook["User clicks Book Repair -> bookRepair()"]
    ClickBook --> EmptyCheck{"selectedServices.length === 0?"}
    EmptyCheck -->|"Yes"| AlertEmpty["alert('Please select a service before booking.')"]
    EmptyCheck -->|"No"| ShowModal["Populate & show #confirmationModal"]
    ShowModal --> SaveLS["Append order to localStorage.orders (status: 'pending')"]
    SaveLS --> ResetCart["Reset selectedServices[], totalAmount=0, hide #selectedServicesList"]
    ResetCart --> CouponCheck{"Page calls getElementById('couponCode')?"}
    CouponCheck -->|"Apple/Samsung pages (no call)"| Done["Clean completion; modal stays visible until OK clicked"]
    CouponCheck -->|"41 other device pages (input missing)"| TypeErr["Uncaught TypeError after modal & localStorage save"]
```

---

## 8. Detailed Module Description

| Module | Source Files | Purpose | Inputs | Processing | Outputs |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **Landing & Auth Gate** | `client/index.html`, `client/style.css`, `client/script.js` | Gates access behind Login/Signup modal and displays service overview, slider, and FAQs | Email, password, name, phone; slider/FAQ clicks | Validates inputs, calls auth API, manages `localStorage.currentUser`, runs 5s carousel timer | Unlocks `#mainContent`, updates `#userAvatarBtn` initials, downloads `KPlus_User_<name>.txt` |
| **Brand Selection Hub** | `client/second_page.html` | Presents 11–12 brand tiles and routes user to selected brand's HTML page | Brand card click (`selectBrand(brand)`) | Looks up filename in `brandPages` dictionary | `window.location.href = brandPages[brand]` |
| **Brand Model Catalogs** | `apple.html`, `Google.html`, `infinix.html`, `iq.html`, `motrola.html`, `Ooneplus.html`, `ooppocolo.html`, `realme.html`, `samsang.html`, `vivo2.html`, `xiaomiiiiiii.html` | Displays available phone models for a selected brand | Model array defined inline; user click on `Select Model` | Renders `.model-card` elements into `#modelGrid` | Navigates to `model.repairPage` (`<device>.html`) |
| **Device Repair & Cart** | 69 `<device>.html` files (e.g., `14pro.html`, `galaxys23.html`) | Lets users select repair services, see pricing, and confirm booking | City dropdown, service `Add`/`Remove` clicks, `Book Repair` click | Parses `₹` strings, maintains `selectedServices` & `totalAmount`, writes order JSON | Updates `#selectedServicesList`, `#totalAmount`, `#confirmationModal`, and `localStorage.orders` |
| **Backend Auth API** | `pass/mob third/server/server.js` | Handles user persistence and credential verification | JSON `{ name, email, phone, password }` or `{ email, password }` | Checks duplicate email, hashes/compares password via `bcryptjs`, updates `lastLogin` | JSON `{ success, user }` (without `password`) or error message |
| **Draft / Placeholder Modules** | `client/l5555.html`, root `index.html` | Unlinked draft iPhone 15 Pro Max repair page and placeholder root page | — | Not linked from main app flow (`client/index.html`) | Retained unreferenced pending manual review |

---

## 9. Database Design

### Database Technology
- **DBMS:** MongoDB
- **ODM:** Mongoose (`^8.13.2`)
- **Connection:** Configured in `pass/mob third/server/server.js` using `process.env.MONGO_URI || 'mongodb://127.0.0.1:27017/kplusdb'`.

### Collections & Models
Only **one** Mongoose model and MongoDB collection exists in the application:
- **Model Name:** `'User'`
- **Collection Name:** `users`

### `userSchema` Field Specification

| Field | Mongoose Type | Constraints / Options | Required? | Purpose |
| :--- | :--- | :--- | :--- | :--- |
| `_id` | `ObjectId` | Auto-generated primary key | Auto | Unique MongoDB document identifier |
| `name` | `String` | None | Optional in schema *(validated on client)* | User's full name |
| `email` | `String` | `unique: true` | Optional in schema *(unique index; validated on client)* | User login identifier |
| `phone` | `String` | None | Optional in schema *(validated on client)* | Contact phone number |
| `password` | `String` | Stored as bcrypt hash (10 salt rounds) | Optional in schema *(validated on client)* | Encrypted user password |
| `joined` | `Date` | Set to `new Date()` in `/api/register` | Set by handler | Registration timestamp |
| `lastLogin` | `Date` | Set on register; updated on `/api/login` | Set by handler | Most recent login timestamp |
| `__v` | `Number` | Mongoose version key | Auto | Internal Mongoose document version |

### Entity Representation (`erDiagram`)

Because only a single `users` collection exists in MongoDB (with no foreign-key references or `bookings` collection), there are no inter-collection database relationships:

```mermaid
erDiagram
    USERS {
        ObjectId _id PK
        String name
        String email UK
        String phone
        String password
        Date joined
        Date lastLogin
    }
```

### CRUD Operations Implemented
- **Create:** `new User({...}).save()` inside `POST /api/register`.
- **Read:** `User.findOne({ email })` inside `POST /api/register` and `POST /api/login`.
- **Update:** `user.lastLogin = new Date(); await user.save();` inside `POST /api/login`.
- **Delete:** Not implemented.

### MongoDB Persistence vs. Browser `localStorage` Data

| Data Type | Storage Location | Persistence Scope |
| :--- | :--- | :--- |
| Registered user accounts & login timestamps | **MongoDB (`kplusdb.users`)** | Persistent server-side across sessions/devices |
| Active logged-in user object (`currentUser`) | **Browser `localStorage`** | Client-side per origin/browser |
| Repair booking orders (`orders`) | **Browser `localStorage`** | Client-side per origin/browser *(not synced to MongoDB)* |
| Legacy model selection (`selectedModel`) | **Browser `localStorage`** | Client-side *(read on `DOMContentLoaded` if present)* |

---

## 10. API Documentation

Base URL (local configuration): `http://localhost:5000` (controlled by `PORT` in `.env`; defaults to `3000` if `PORT` is unset).  
Authentication headers/tokens required: **None** (both routes are public endpoints).

### 10.1 `POST /api/register`

- **Purpose:** Registers a new user, hashes their password, saves them to MongoDB, and returns the user profile without the password.
- **Request Headers:** `Content-Type: application/json`
- **Request Body:**
  ```json
  {
    "name": "Aarav Sharma",
    "email": "aarav@example.com",
    "phone": "9876543210",
    "password": "securePassword123"
  }
  ```
- **Server-Side Validation:** Checks `User.findOne({ email })` for duplicate email. *(Note: No explicit server-side check for missing fields or password length—if `password` is undefined, `bcrypt.hash` throws and triggers `500`.)*
- **Success Response (`200 OK`):**
  ```json
  {
    "success": true,
    "user": {
      "_id": "6640f1c2e4b0a123456789ab",
      "name": "Aarav Sharma",
      "email": "aarav@example.com",
      "phone": "9876543210",
      "joined": "2026-12-03T10:00:00.000Z",
      "lastLogin": "2026-12-03T10:00:00.000Z",
      "__v": 0
    }
  }
  ```
- **Error Responses:**
  - `400 Bad Request`: `{ "success": false, "message": "User already exists" }`
  - `500 Internal Server Error`: `{ "success": false, "message": "Server error" }`

### 10.2 `POST /api/login`

- **Purpose:** Authenticates an existing user by email and password, updates `lastLogin`, and returns user details without the password.
- **Request Headers:** `Content-Type: application/json`
- **Request Body:**
  ```json
  {
    "email": "aarav@example.com",
    "password": "securePassword123"
  }
  ```
- **Server-Side Validation:** Verifies user existence via `User.findOne({ email })` and checks password via `bcrypt.compare(password, user.password)`.
- **Success Response (`200 OK`):**
  ```json
  {
    "success": true,
    "user": {
      "_id": "6640f1c2e4b0a123456789ab",
      "name": "Aarav Sharma",
      "email": "aarav@example.com",
      "phone": "9876543210",
      "joined": "2026-12-03T10:00:00.000Z",
      "lastLogin": "2026-12-03T10:15:00.000Z",
      "__v": 0
    }
  }
  ```
- **Error Responses:**
  - `400 Bad Request`: `{ "success": false, "message": "Invalid credentials" }` (returned both when email is missing and when password mismatches)
  - `500 Internal Server Error`: `{ "success": false, "message": "Server error" }`

---

## 11. Application Workflow

### Step-by-Step User Journey
1. **Entry & Auth Check (`client/index.html`):** On `DOMContentLoaded`, `init()` opens `#authModal`. If `localStorage.getItem('currentUser')` exists, `showMainContent()` immediately hides the modal and displays `#mainContent`.
2. **Sign Up or Log In:** User submits credentials; `script.js` posts JSON to `http://localhost:5000/api/register` or `/api/login`. On success, `currentUser` is saved in `localStorage`, a `.txt` file (`KPlus_User_<name>.txt`) is downloaded, and the header displays the user's initials avatar.
3. **Landing Exploration:** Users can browse the 3-slide hero carousel, repair service cards (informational), why-choose-us cards, FAQ accordion, and WhatsApp/Call links.
4. **Start Repair Flow:** Clicking **Get Started** opens `second_page.html`.
5. **Select Brand:** Clicking a brand card triggers `selectBrand(brand)`, redirecting to the matching brand HTML file (e.g., `apple.html`).
6. **Select Model:** The brand page populates `#modelGrid` from its JS array; clicking **Select Model** redirects to the device repair page (e.g., `14pro.html`).
7. **Build Cart & Confirm Booking:** On the device page, the user picks a city (`Islampur`, `Sangli`, `Kolhapur`, `Karad`), clicks **Add** on desired repair items, optionally removes items, and clicks **Book Repair** to display `#confirmationModal` and append the order to `localStorage.orders`.

### End-to-End User Workflow Flowchart

```mermaid
flowchart TD
    Open["Open client/index.html"] --> CheckLogin{"currentUser in localStorage?"}
    CheckLogin -->|"No"| AuthModal["Show Login / Sign Up Modal"]
    AuthModal --> AuthAPI["POST /api/login or /api/register"]
    AuthAPI -->|"Success"| SaveUser["Save currentUser + Download .txt"]
    AuthAPI -->|"Error"| AuthModal
    CheckLogin -->|"Yes"| Landing["Display Main Landing Page"]
    SaveUser --> Landing
    Landing -->|"Click Get Started"| BrandSelect["second_page.html: Select Brand"]
    BrandSelect -->|"selectBrand()"| ModelSelect["Brand Page: Select Smartphone Model"]
    ModelSelect -->|"selectModel()"| RepairPage["Device Page: Choose City & Repair Services"]
    RepairPage -->|"Click Book Repair"| Modal["Show Confirmation Modal + Save to localStorage.orders"]
```

---

## 12. User Interface Documentation

- **Landing Page (`client/index.html` + `client/style.css`):**
  - Sticky top navigation bar with KPlus logo, section anchor links (`#services`, `#features`, `#faq`, `#contact`), location indicator, `#userAvatarBtn` initials circle, and `#bookNowBtn`.
  - Full-screen auth modal overlay (`z-index: 9999`) with tab switching (`Login` / `Sign Up`).
  - Hero carousel (`height: 600px` desktop), `"Get Started"` gradient CTA button, 6-card repair services grid, 6-card features grid, Call/WhatsApp CTA band, interactive FAQ accordion, and 4-column footer.
  - **Verified Responsive Breakpoints (`style.css`):** `@media (max-width: 992px)` adjusts header padding and hero heading size; `@media (max-width: 768px)` wraps header navigation below actions, reduces hero height to `500px`, and stacks CTA buttons vertically; `@media (max-width: 576px)` wraps `.header-actions`, reduces hero height to `400px`, and tightens modal padding.
- **Brand Selection Page (`client/second_page.html`):**
  - CSS Grid (`grid-template-columns: repeat(auto-fit, minmax(150px, 1fr))`) displaying brand cards with circular thumbnails and hover scaling/color shift (`#ff5722`).
- **Brand Model Pages (11 files, e.g., `apple.html`, `samsang.html`):**
  - Breadcrumb container, gradient-underlined title, responsive `.model-grid` (`repeat(auto-fill, minmax(280px, 1fr))`), promo banner, customer testimonials, and footer.
  - **Verified Responsive Breakpoints:** `@media (max-width: 992px)`, `@media (max-width: 768px)`, and `@media (max-width: 576px)` adjust grid column widths, font sizes, and padding.
- **Device Repair Pages (69 files, e.g., `14pro.html`, `galaxys23.html`):**
  - Sticky header with KPlus logo and `<select id="location">`, flex-wrapped `.services` cards (`width: 230px`), conditional `#selectedServicesList` cart summary, `.price-details` total card, **Book Repair** button, and animated `#confirmationModal`.
- **Screenshot Placeholders:**
  - `<!-- Screenshot Placeholder: Landing Page & Auth Modal (client/index.html) -->`
  - `<!-- Screenshot Placeholder: Brand Selection Grid (client/second_page.html) -->`
  - `<!-- Screenshot Placeholder: Brand Model Catalog (client/apple.html) -->`
  - `<!-- Screenshot Placeholder: Repair Services & Booking Modal (client/14pro.html) -->`

---

## 13. Implementation Details

- **Frontend Implementation (`client/script.js`):**
  - Uses DOM element references cached at script load and initializes via `document.addEventListener('DOMContentLoaded', init)`.
  - Email validation uses `/^[^\s@]+@[^\s@]+\.[^\s@]+$/`; signup enforces non-empty fields, minimum 6-character password, and password match.
  - Legacy `getUsers()`, `saveUser()`, and `validateUser()` functions remain defined in `script.js` (lines 83–101) but are unused by `handleLogin()` and `handleSignup()`.
- **Backend Implementation (`server/server.js`):**
  - Loads `dotenv` on line 1, initializes Express (`app.use(express.json())`, `app.use(cors())`), connects Mongoose to `MONGO_URI` (fallback `mongodb://127.0.0.1:27017/kplusdb`), defines `userSchema` and `User`, mounts `/api/register` and `/api/login`, and calls `app.listen(PORT)`.
- **Device Page Cart Implementation:**
  - Each device page defines a `services` array in inline `<script>` and tracks `selectedServices` and `totalAmount`. Prices are parsed by stripping non-numeric characters (`service.price.replace(/[^0-9]/g, '')`), summed, and formatted via `toLocaleString('en-IN')`.
  - On `DOMContentLoaded`, pages check `localStorage.getItem('selectedModel')` and overwrite `#modelTitle` if set, then invoke `renderServices()`.

---

## 14. Security Considerations

1. **Password Hashing:** Passwords in MongoDB are hashed using `bcryptjs` (`bcrypt.hash(password, 10)`) and verified via `bcrypt.compare`, and `delete userData.password` prevents returning the hash in API responses.
2. **Environment Variables:** `pass/mob third/server/.env` stores runtime configuration (`PORT`, `MONGO_URI`, `JWT_SECRET`) and is excluded from Git via root `.gitignore`. Sanitized keys are documented in `pass/mob third/server/.env.example`.
3. **Authentication Handling Gap:** Because `server.js` issues no JWT or HTTP-only session cookie, client authentication relies purely on `localStorage.currentUser`, which can be forged or bypassed in browser DevTools (e.g., setting any `currentUser` JSON in `localStorage` unlocks `#mainContent`).
4. **Input Validation & Schema Constraints:** `server.js` does not validate missing/empty `req.body` fields, email format, or password strength server-side, nor does it handle MongoDB `E11000` duplicate-key race conditions distinctly from generic `500` errors.
5. **CORS & Transport Security:** `app.use(cors())` allows requests from any origin (`*`), and local frontend-backend traffic uses unencrypted `http://localhost:5000`.
6. **DOM XSS Caution:** Device and brand pages inject template strings via `.innerHTML` using static hardcoded JS arrays (low risk today, but unsafe if later populated with unescaped user/API input).
7. **Legacy Plaintext Auth Code:** Unused `saveUser`/`validateUser` helpers in `script.js` and legacy auth blocks in `l5555.html` / commented device scripts compare plaintext passwords in `localStorage`.

---

## 15. Installation and Execution

### 1. Prerequisites
- Node.js & npm installed
- MongoDB installed locally (or a MongoDB Atlas URI)
- VS Code with Live Server extension (or another static HTTP server)

### 2. Clone Repository & Install Backend Dependencies
```bash
git clone <your-repository-url>
cd kplus-main
cd "pass/mob third/server"
npm install
```

### 3. Configure Environment Variables
Create `pass/mob third/server/.env` from `.env.example`:

*PowerShell (Windows):*
```powershell
Copy-Item .env.example .env
```

*macOS / Linux:*
```bash
cp .env.example .env
```

Set `PORT=5000`, `MONGO_URI=mongodb://127.0.0.1:27017/kplusdb` (or your MongoDB URI), and `JWT_SECRET=<your-secret>`.

### 4. Start MongoDB & Backend Server
Ensure `mongod` is running, then from `pass/mob third/server/`:
```bash
npm start
```
The server prints `Server running on port 5000` (assuming `PORT=5000`).

### 5. Start the Frontend
Serve `pass/mob third/client/` over HTTP and open `pass/mob third/client/index.html` (e.g., via VS Code Live Server on port `5501` or `5502` as configured in `.vscode/settings.json`).

### Troubleshooting Common Setup Issues
- **Login/Signup fails with network error:** Confirm `server.js` is running on port `5000` (`PORT=5000` in `.env`), not the default fallback port `3000`, because `client/script.js` hardcodes `http://localhost:5000`.
- **Backend crashes or hangs on DB calls:** Verify MongoDB is running on `127.0.0.1:27017` or check `MONGO_URI` in `.env`.
- **Root `index.html` shows `"Page is live 🚀"`:** You opened `kplus-main/index.html` instead of `kplus-main/pass/mob third/client/index.html`.
- **Samsung or certain model links return 404:** See [Section 18](#18-limitations-and-known-issues) for known filename mismatches in the current codebase.

---

## 16. Testing and Validation

### Current Testing Status
- **Automated Tests Executed:** **None.** `pass/mob third/server/package.json` contains only the default placeholder `"test": "echo \"Error: no test specified\" && exit 1"`, and no unit, integration, or end-to-end test framework is installed.
- **Static Inspection Performed:** Read-only code inspection and link/pattern analysis confirmed the route contracts, validation rules, broken links, and the `#couponCode` DOM bug.

### Recommended Test Scenarios (Not Executed)

| Category | Test Case ID | Scenario & Expected Result |
| :--- | :--- | :--- |
| **Authentication** | **TC-AUTH-01** | Register with valid name, email, phone, and 6+ char matching password -> `200`, `success: true`, password excluded from response, user saved in `kplusdb.users` with bcrypt hash. |
| **Authentication** | **TC-AUTH-02** | Register with an already-registered email -> `400` `{ success: false, message: "User already exists" }`. |
| **Authentication** | **TC-AUTH-03** | Log in with wrong password -> `400` `{ success: false, message: "Invalid credentials" }`. |
| **API Validation** | **TC-API-01** | Send `POST /api/register` with missing `password` directly via API client -> verify server handles invalid payload cleanly instead of crashing/returning `500`. |
| **Frontend Flow** | **TC-FE-01** | Navigate `client/index.html` -> `second_page.html` -> `apple.html` -> `14pro.html`, add two repair services, remove one, verify total updates accurately. |
| **Frontend Regression** | **TC-FE-02** | Click **Book Repair** on `edge30fusion.html` or `pixel7.html` -> exposes known `TypeError` on missing `#couponCode` element. |
| **Database** | **TC-DB-01** | Log in with an existing user and inspect `users` document -> `lastLogin` timestamp updates while `joined` remains unchanged. |

---

## 17. Results and Discussion

Direct inspection confirms that KPlus delivers a working **authentication prototype** (Express + MongoDB + `bcryptjs`) integrated with an **extensive static smartphone repair catalog** (11 brand pages, 69 device pages) and an **interactive client-side service estimator**. Because the project was developed collaboratively without a shared component framework or backend booking schema, its primary strengths lie in clear UI presentation and working user registration/login, while its main gaps lie in client-only booking storage, duplicated HTML templates, and broken cross-page links.

*(No runtime benchmarks, user metrics, or deployment analytics are reported because none exist in the project.)*

---

## 18. Limitations and Known Issues

| Issue | Impact | Possible Improvement |
| :--- | :--- | :--- |
| **Bookings stored only in `localStorage`** | Orders vanish when clearing browser data or switching devices; business cannot view orders. | Add a Mongoose `Booking` model and `POST /api/bookings` / `GET /api/bookings` endpoints. |
| **Missing `#couponCode` DOM element in 41 device pages** | `bookRepair()` throws an uncaught `TypeError` after saving to `localStorage` and opening the modal. | Guard with `const couponInput = document.getElementById('couponCode'); if (couponInput) couponInput.value = '';`. |
| **Broken internal links** | Clicking Samsung (`samsung.html` vs `samsang.html`), missing `styles.css`, `background.jpg`, `services.html`, `repair_services7–11.html`, `Realme11pro.html`, `xiaomi14pro.html`, `xiaomi12Tpro.html` fails to load expected resources. | Standardize filenames and update `brandPages` and `repairPage` mappings. |
| **Concatenated HTML in `second_page.html`** | File contains two `<!DOCTYPE html>` documents and leftover commented FAQ markup. | Clean into a single valid HTML5 document. |
| **No JWT / session verification** | `localStorage.currentUser` can be spoofed client-side; `jsonwebtoken` is unused. | Issue signed JWTs in `/api/login` and `/api/register` and verify them via middleware. |
| **69 duplicated device HTML files** | High maintenance burden and inconsistent bug fixes across models. | Replace with one dynamic `repair.html?model=...` page reading JSON/API data. |
| **Hardcoded `http://localhost:5000`** | Frontend auth breaks on any non-local deployment. | Centralize API base URL in a config module or serve frontend from Express. |
| **Unused / draft artifacts** | `client/l5555.html`, root `index.html`, and flattened transitive deps in `server/package.json` clutter the repo. | Review/remove draft & placeholder files and regenerate clean `package.json`. |
| **Deprecated Mongoose connect options & missing server validation** | `useNewUrlParser` and `useUnifiedTopology` are deprecated in Mongoose 8; missing request body checks can cause `500` errors. | Remove deprecated options and add request payload validation middleware. |

---

## 19. Future Scope

The following enhancements represent realistic next steps and are **not** part of the current implementation:

- **Persistent Booking Management:** Create a `bookings` MongoDB collection linked by `userId`, storing device model, selected services, city, total amount, and status (`pending`, `confirmed`, `completed`).
- **Booking Status Tracking & History:** Build a user `"My Bookings"` page fetching `GET /api/bookings` for the logged-in user.
- **Admin Dashboard:** Add role-based admin views to manage repair pricing, device models, and incoming bookings.
- **Technician Assignment & Scheduling:** Add time-slot selection and technician dispatch mapping by service city.
- **Notifications:** Wire up the already-installed `nodemailer` package (or SMS/WhatsApp APIs) to send booking confirmation emails.
- **Payment Integration:** Integrate a payment gateway (e.g., Razorpay/UPI) for online advance or post-repair payments.
- **Improved Authentication & Authorization:** Implement JWT signing using `JWT_SECRET`, HTTP-only cookies or `Authorization: Bearer` headers, and password reset flows.
- **Frontend Consolidation & Mobile Responsiveness:** Refactor the 69 static HTML pages into a single template or component framework and host optimized local device images.

---

## 20. Conclusion

KPlus demonstrates the core end-to-end mechanics of a web-based mobile repair portal: authenticated entry backed by Node.js, Express, MongoDB, and `bcryptjs`, combined with a multi-brand, multi-device service catalog and interactive cost calculator. Inspecting the codebase highlights both practical full-stack integration skills and the real-world pitfalls of merging duplicated static HTML templates across a team. With targeted cleanup of broken links, template consolidation, JWT enforcement, and server-side booking persistence, the prototype provides a solid foundation for a production-ready repair booking platform.

---

## 21. References

Actual technologies and external resources referenced in the project codebase:
- **Express.js Documentation:** https://expressjs.com/
- **Mongoose ODM Documentation:** https://mongoosejs.com/
- **MongoDB Documentation:** https://www.mongodb.com/docs/
- **bcryptjs (npm):** https://www.npmjs.com/package/bcryptjs
- **cors (npm):** https://www.npmjs.com/package/cors
- **dotenv (npm):** https://www.npmjs.com/package/dotenv
- **MDN Web Docs (HTML, CSS, JavaScript, `fetch`, `localStorage`, `Blob`):** https://developer.mozilla.org/
- **Font Awesome CDN (`cdnjs.cloudflare.com`):** https://fontawesome.com/
- **Google Fonts (`Poppins`):** https://fonts.google.com/

---

## 22. Appendices

### Appendix A: API Endpoint Summary

| Method | Endpoint | Auth Required | Status Codes |
| :--- | :--- | :--- | :--- |
| `POST` | `/api/register` | No | `200`, `400`, `500` |
| `POST` | `/api/login` | No | `200`, `400`, `500` |

### Appendix B: Environment Variables (`pass/mob third/server/.env.example`)

| Variable Name | Purpose |
| :--- | :--- |
| `PORT` | Port number on which the Express backend server listens (`5000` matches `client/script.js`; falls back to `3000` in `server.js`). |
| `MONGO_URI` | MongoDB connection string used by Mongoose (falls back to local `kplusdb` database if unset). |
| `JWT_SECRET` | Secret key placeholder intended for JWT signing (currently unused in `server.js`). |

### Appendix C: Important Commands

```bash
# Install backend dependencies
cd "pass/mob third/server" && npm install

# Create .env from template (PowerShell)
Copy-Item "pass/mob third/server/.env.example" "pass/mob third/server/.env"

# Run backend API server
cd "pass/mob third/server" && npm start
```

### Appendix D: Glossary of Technical Terms

- **ODM (Object Data Modeling):** Library (Mongoose) that maps JavaScript objects/schemas to MongoDB documents.
- **CORS (Cross-Origin Resource Sharing):** HTTP mechanism allowing a frontend on one origin/port (`5501`/`5502`) to call an API on another (`5000`).
- **bcrypt Hashing:** Adaptive one-way password hashing algorithm incorporating a cryptographic salt to protect stored passwords.
- **`localStorage`:** Browser key-value web storage API persisting string data per origin across page reloads.
- **Hotlinking:** Embedding images directly via external third-party URLs rather than hosting local image files.
