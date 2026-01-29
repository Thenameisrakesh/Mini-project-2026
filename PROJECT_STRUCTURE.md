# MIT Mysore Portal — Project Structure

## 📁 Directory Organization

```
M1PUNEET/
├── backend/                          # Backend API server
│   ├── server.js                    # Express.js server & API routes
│   ├── package.json                 # Node.js dependencies
│   ├── package-lock.json            # Dependency lock file
│   └── data/
│       ├── events.json              # All events data
│       └── registrations.json       # All registrations data
│
├── frontend/                         # Frontend web application
│   ├── index.html                   # Main news feed (student view)
│   ├── styles.css                   # Global styling (dark/light theme)
│   ├── guard.js                     # Route protection & logout
│   │
│   ├── Authentication Pages
│   ├── ├── login.html
│   ├── ├── login.js
│   ├── ├── signup.html
│   ├── ├── signup.js
│   ├── └── support.html
│   │
│   ├── Event Pages
│   ├── ├── event.html               # Event detail page
│   ├── └── event.js
│   │
│   ├── Registration Pages
│   ├── ├── register.html            # Event registration form
│   ├── └── register.js
│   │
│   ├── Student Pages
│   ├── ├── student-profile.html     # Student profile view
│   ├── ├── student-profile-settings.html
│   ├── └── profile.js               # Profile management (shared)
│   │
│   ├── Admin Pages
│   ├── ├── admin.html               # Admin console (events)
│   ├── ├── admin.js
│   ├── ├── admin-profile.html       # Admin profile view
│   ├── ├── admin-profile-settings.html
│   ├── ├── registrations-admin.html # Registrations review console
│   ├── ├── registrations-admin.js
│   │
│   ├── Main Pages
│   ├── ├── script.js                # Main news feed logic
│   │
│   └── assets/
│       ├── mit-logo.png             # College logo
│       └── campus-bg.jpg            # Background image
│
├── BACKEND_FRONTEND_ALIGNMENT.md    # API contract & responsibilities
├── PROJECT_STRUCTURE.md             # This file
├── README.md                        # Main project documentation
├── node_modules/                    # Node.js packages (in root for now)
├── Front Sheet.docx                 # Documentation file
└── Untitled (5).pdf                 # Additional document

```

## 🔧 Backend Structure

### `/backend` Directory
Contains all server-side code and data.

| File | Purpose |
|------|---------|
| `server.js` | Express.js server with all API routes |
| `package.json` | Node.js dependencies & scripts |
| `package-lock.json` | Locked dependency versions |
| `data/events.json` | Persistent event storage |
| `data/registrations.json` | Persistent registration storage |

### Running the Backend

```bash
cd backend
npm install        # First time only
npm start          # Runs: node server.js
```

Listens on `http://localhost:4000`

---

## 🎨 Frontend Structure

### `/frontend` Directory
Contains all client-side code, styling, and assets.

### Core Files

| File | Purpose |
|------|---------|
| `index.html` | Main page (student news feed) |
| `styles.css` | All styling + dark/light theme |
| `guard.js` | Route protection, logout handler |
| `script.js` | News feed logic (fetch, filter, render) |

### Authentication Layer

| File | Purpose |
|------|---------|
| `signup.html` | Account creation page |
| `signup.js` | Validate & save accounts to localStorage |
| `login.html` | Sign-in page |
| `login.js` | Authenticate against localStorage |

### Event Management (Student)

| File | Purpose |
|------|---------|
| `event.html` | Full event details page |
| `event.js` | Load & render event data |
| `register.html` | Event registration form |
| `register.js` | Submit registrations to API |

### Event Management (Admin)

| File | Purpose |
|------|---------|
| `admin.html` | Admin dashboard & event creation |
| `admin.js` | Event CRUD operations |
| `registrations-admin.html` | Registration review console |
| `registrations-admin.js` | View & update registrations |

### User Profiles

| File | Purpose |
|------|---------|
| `student-profile.html` | Student profile view |
| `student-profile-settings.html` | Edit student details |
| `admin-profile.html` | Admin profile view |
| `admin-profile-settings.html` | Edit admin details |
| `profile.js` | Shared profile logic (edit, password) |

### Static Pages

| File | Purpose |
|------|---------|
| `support.html` | Help & support page |

### Assets

| File | Purpose |
|------|---------|
| `assets/mit-logo.png` | College logo (56px) |
| `assets/campus-bg.jpg` | Login page background |

---

## 📡 API Communication

**Frontend API Base URL:** `http://localhost:4000/api`

Backend must be running for frontend to function properly.

### Key Endpoints

```
GET  /api/events              → Fetch all events
GET  /api/events/:id          → Fetch single event
POST /api/events              → Create event (admin)
DELETE /api/events/:id        → Delete event (admin)

GET  /api/registrations       → Fetch all registrations
POST /api/registrations       → Submit registration
PATCH /api/registrations/:id  → Update registration status
```

---

## 💾 Data Storage

### Events (`backend/data/events.json`)
```javascript
[
  {
    id: 1,
    title: "Event Title",
    category: "campus",
    date: "2025-11-10",
    excerpt: "Short description",
    content: "Full description",
    location: "Building, Room",
    startTime: "10:00",
    endTime: "13:00",
    speakers: ["Dr. Name"],
    highlights: ["Point 1"],
    contactEmail: "email@mitmysore.edu",
    registrationLink: "https://...",
    color1: "#ff7ab6",
    color2: "#7afcff"
  }
]
```

### Registrations (`backend/data/registrations.json`)
```javascript
[
  {
    id: 1764048127820,
    eventId: 15,
    name: "Student Name",
    email: "student@gmail.com",
    department: "CSE",
    year: "3",
    phone: "9876543210",
    notes: "Optional notes",
    status: "pending",
    createdAt: "2025-11-25T05:22:07.820Z",
    updatedAt: "2025-12-01T18:12:22.217Z"
  }
]
```

### User Accounts (localStorage)
```javascript
// Key: "portalAccounts"
[
  {
    name: "John Doe",
    email: "john@mitmysore.edu",
    password: "plaintext_password",
    role: "user",
    phone: "9876543210",
    department: "CSE",
    year: "3",
    bio: "Student bio",
    photo: "https://...",
    socialLinks: ["https://linkedin.com/in/john"]
  }
]
```

---

## 🚀 Development Workflow

### 1. Start the Backend
```bash
cd backend
npm install
npm start
# Backend runs on http://localhost:4000
```

### 2. Serve the Frontend
**Option A: Using Node HTTP Server**
```bash
# From root directory
npx http-server frontend -p 8000
# Visit http://localhost:8000
```

**Option B: Using Python**
```bash
cd frontend
python -m http.server 8000
# Visit http://localhost:8000
```

**Option C: Direct File Opening**
```bash
# Open frontend/index.html in browser
# Backend must be running at http://localhost:4000
```

### 3. Both Running
- Backend: `http://localhost:4000`
- Frontend: `http://localhost:8000` (or `file:///path/to/frontend/index.html`)
- Frontend communicates to backend via API calls

---

## 📝 File Dependencies

### Backend Dependencies
- **express** — Web framework
- **cors** — Cross-origin requests
- **bcryptjs** — Password hashing
- **jsonwebtoken** — JWT auth
- **mongoose** — Database (for future use)

### Frontend Dependencies
- None! Vanilla JavaScript, no build step required

---

## 🔄 Import/Export Pattern

**Backend:** Uses CommonJS (`require`, `module.exports`)
```javascript
const express = require('express');
```

**Frontend:** Uses ES6 modules (inline scripts)
```javascript
const API_BASE = 'http://localhost:4000/api';
```

---

## 🔐 Environment Configuration

### Backend Environment Variables
- `PORT` — Server port (default: 4000)
- `NODE_ENV` — Environment (development/production)

Example `.env`:
```
PORT=4000
NODE_ENV=development
```

### Frontend Configuration
Hardcoded constants in `.js` files:
- `API_BASE = 'http://localhost:4000/api'` (in script.js, admin.js, etc.)
- `ACCOUNTS_KEY = 'portalAccounts'` (localStorage key)

To change backend URL: Edit `API_BASE` in each `.js` file

---

## 📦 Production Build

### Backend
```bash
cd backend
npm install
PORT=3000 npm start
```

### Frontend
```bash
# Option 1: Serve with web server
npx http-server frontend

# Option 2: Copy to CDN/static hosting
cp -r frontend/* /var/www/html

# Option 3: Deploy with Docker
# (See Dockerfile if available)
```

### Environment Setup
Update `API_BASE` in frontend files to point to production backend:
```javascript
const API_BASE = 'https://api.mitmysore.edu/api';
```

---

## 🗂️ File Organization Summary

| Category | Location | Type |
|----------|----------|------|
| Server | `backend/server.js` | Node.js |
| API Data | `backend/data/` | JSON |
| HTML Pages | `frontend/*.html` | HTML5 |
| Styling | `frontend/styles.css` | CSS3 |
| Logic | `frontend/*.js` | Vanilla JS |
| Assets | `frontend/assets/` | Images |
| Docs | `*.md` at root | Markdown |

---

## 🔗 Quick Reference Commands

```bash
# Start backend
cd backend && npm install && npm start

# Serve frontend (from root)
npx http-server frontend -p 8000

# Or from frontend folder
cd frontend && python -m http.server 8000

# Check backend health
curl http://localhost:4000/api/events

# View backend logs
# (Check terminal running server.js)

# Debug frontend
# Open browser DevTools (F12)
# Check Console, Network, Application tabs
```

---

## 📞 Troubleshooting

| Issue | Solution |
|-------|----------|
| Backend won't start | `cd backend && npm install` first |
| Frontend shows "Unable to load events" | Ensure backend is running on port 4000 |
| CORS errors | Backend must have `cors()` middleware enabled |
| `node_modules` missing | Run `npm install` in backend folder |
| Port 4000 already in use | `PORT=5000 npm start` in backend |
| Assets not loading | Ensure `frontend/assets/` folder exists |

