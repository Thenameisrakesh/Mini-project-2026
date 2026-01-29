# MIT Mysore Portal — Backend & Frontend Alignment

## 📋 Table of Contents
1. [Project Overview](#project-overview)
2. [Backend Responsibilities](#backend-responsibilities)
3. [Frontend Responsibilities](#frontend-responsibilities)
4. [API Contract](#api-contract)
5. [Data Models & Schemas](#data-models--schemas)
6. [Communication Flow](#communication-flow)
7. [Development Setup](#development-setup)
8. [Deployment Checklist](#deployment-checklist)

---

## Project Overview

**MIT Mysore News & Events Portal** is a full-stack web application enabling students to browse campus events, register for them, and manage profiles, while admins manage events and registrations.

- **Type:** Full-Stack Web Application
- **Architecture:** REST API + Vanilla JavaScript Frontend
- **Data Storage:** File-based JSON (production-ready for database migration)
- **Authentication:** Client-side localStorage (sessions in sessionStorage)

---

## 🔧 Backend Responsibilities

### Technology Stack
- **Runtime:** Node.js v14+
- **Framework:** Express.js v5.x
- **Data Storage:** File-based JSON (JSON files in `/data` folder)
- **Port:** 4000 (default, configurable via `PORT` env var)
- **CORS:** Enabled for all origins

### Core Modules & Files

| File | Purpose |
|------|---------|
| `server.js` | Main Express server, API routes, middleware |
| `data/events.json` | Canonical source of all events |
| `data/registrations.json` | All student registrations & status |

### Responsibilities

#### 1. **Event Management (CRUD)**
- ✅ Load/save events from JSON file
- ✅ Validate event payloads before persisting
- ✅ Serve event list with optional filters (`?category=`, `?q=`)
- ✅ Serve individual event details by ID
- ✅ Create new events with auto-incrementing IDs
- ✅ Delete events by ID

#### 2. **Registration Management**
- ✅ Load/save registrations from JSON file
- ✅ Accept registration submissions with validation
- ✅ Store submission metadata (createdAt, updatedAt)
- ✅ Allow admins to update registration status (pending → accepted/rejected)
- ✅ Filter registrations by event, status
- ✅ Timestamp all changes

#### 3. **Data Persistence**
- ✅ Read/write JSON files atomically
- ✅ Handle file read errors gracefully (return empty arrays)
- ✅ Log all operations to console for debugging
- ✅ Pretty-print JSON for human readability

#### 4. **API & Middleware**
- ✅ Enable CORS for frontend cross-origin requests
- ✅ Parse JSON request bodies
- ✅ Log all HTTP requests with timestamp, method, URL
- ✅ Return appropriate HTTP status codes (200, 400, 404, etc.)
- ✅ Return error messages as JSON objects

#### 5. **Input Validation**
- ✅ Verify required fields are present
- ✅ Sanitize string inputs (trim whitespace)
- ✅ Validate email format (basic)
- ✅ Parse arrays from comma-separated strings
- ✅ Reject malformed requests with 400 status

### API Endpoints

#### **Events Endpoints**

```
GET /api/events
  Query Params:
    - category: string (optional) — filter by category
    - q: string (optional) — search query across title, excerpt, content
  Response: [Event]
  Status: 200

GET /api/events/:id
  Params:
    - id: number — event ID
  Response: Event
  Status: 200 | 404

POST /api/events
  Body: {
    title: string (required),
    category: string (required),
    date: string (required, ISO 8601),
    excerpt: string (required),
    content: string (required),
    location: string (optional),
    startTime: string (optional, HH:MM format),
    endTime: string (optional, HH:MM format),
    speakers: string[] (optional),
    registrationLink: string (optional),
    contactEmail: string (optional),
    highlights: string[] (optional)
  }
  Response: Event (with generated id)
  Status: 201 | 400

DELETE /api/events/:id
  Params:
    - id: number — event ID
  Response: { message: "Event deleted" }
  Status: 200 | 404
```

#### **Registrations Endpoints**

```
GET /api/registrations
  Query Params:
    - eventId: number (optional) — filter by event
    - status: string (optional) — filter by status
  Response: [Registration]
  Status: 200

POST /api/registrations
  Body: {
    eventId: number (required),
    name: string (required),
    email: string (required),
    department: string (optional),
    year: string (optional),
    phone: string (optional),
    notes: string (optional)
  }
  Response: Registration
  Status: 201 | 400

PATCH /api/registrations/:id
  Params:
    - id: number — registration ID
  Body: {
    status: string (required) — "pending" | "accepted" | "rejected"
  }
  Response: Registration
  Status: 200 | 400 | 404
```

---

## 🎨 Frontend Responsibilities

### Technology Stack
- **Language:** HTML5, CSS3, Vanilla JavaScript (ES6+)
- **Storage:** localStorage (persistent accounts), sessionStorage (active session)
- **API Base URL:** `http://localhost:4000/api`
- **No Build Step:** Files served directly (no bundler)
- **Styling Approach:** Single CSS file with CSS custom properties

### Core Files & Pages

| File | Purpose |
|------|---------|
| `index.html` | Main news feed (student view) |
| `script.js` | Fetch/render events, filtering, search |
| `event.html` | Event detail page |
| `event.js` | Load & render event details |
| `register.html` | Event registration form |
| `register.js` | Handle registration submission |
| `signup.html` | New account creation |
| `signup.js` | Validate & save new account to localStorage |
| `login.html` | User sign-in |
| `login.js` | Authenticate against localStorage accounts |
| `guard.js` | Route protection & logout functionality |
| `admin.html` | Admin dashboard (events management) |
| `admin.js` | Event CRUD operations, metrics |
| `registrations-admin.html` | Registration review console |
| `registrations-admin.js` | Display & update registrations |
| `student-profile.html` | View student profile |
| `student-profile-settings.html` | Edit student profile |
| `admin-profile.html` | View admin profile |
| `admin-profile-settings.html` | Edit admin profile |
| `profile.js` | Handle all profile operations |
| `support.html` | Support/help page (static) |
| `styles.css` | All styling, dark/light theme |

### Responsibilities

#### 1. **Authentication & Session Management**
- ✅ Sign up: Validate form, save account to localStorage with ACCOUNTS_KEY
- ✅ Sign in: Validate credentials against localStorage, set sessionStorage tokens
- ✅ Guard routes: Redirect unauthenticated users to login
- ✅ Protect pages: Check data-role attribute on HTML root element
- ✅ Logout: Clear sessionStorage & redirect to login
- ✅ Remember user: Display name, email, role in header/profile

#### 2. **API Communication**
- ✅ Fetch events from `/api/events` on page load
- ✅ Apply client-side filters & search
- ✅ Submit registrations to `/api/registrations` POST
- ✅ Create events via admin console (POST `/api/events`)
- ✅ Delete events via admin console (DELETE `/api/events/:id`)
- ✅ Update registration status (PATCH `/api/registrations/:id`)
- ✅ Handle API errors gracefully (show user-friendly messages)
- ✅ Show loading states during requests

#### 3. **Event Browsing & Discovery**
- ✅ Display events in a responsive grid
- ✅ Filter by category (campus, academics, sports, events, tech, hackathon, placements, seminar, competition)
- ✅ Search by title, excerpt, content
- ✅ Sort by date (newest first)
- ✅ Show category badge, date, excerpt, image
- ✅ Link to event details page
- ✅ Link to registration form

#### 4. **Event Details & Registration**
- ✅ Display full event information (description, speakers, time, location)
- ✅ Show registration form with required fields (name, email)
- ✅ Optional fields (department, year, phone, notes)
- ✅ Validate form before submission
- ✅ Show success/error messages
- ✅ Disable submit button during request
- ✅ Clear form on successful submission

#### 5. **Admin Console**
- ✅ Display event creation form
- ✅ Validate event fields (title, category, date, excerpt, content)
- ✅ Parse multi-select inputs (speakers, highlights)
- ✅ Submit to backend and show success/error
- ✅ Display list of created events
- ✅ Delete events with confirmation dialog
- ✅ Show event metrics (total, upcoming, pending registrations)
- ✅ Filter registrations by status & event
- ✅ Accept/reject registrations with single click

#### 6. **Profile Management**
- ✅ Display current user profile info
- ✅ Edit profile fields (name, phone, department, year, bio, social links)
- ✅ Validate form inputs
- ✅ Save changes to localStorage
- ✅ Update session data on successful save
- ✅ Update profile avatar with initial letter
- ✅ Change password with validation
- ✅ Show success/error status messages

#### 7. **UI/UX**
- ✅ Responsive design (mobile, tablet, desktop)
- ✅ Dark theme by default, light theme toggle
- ✅ Smooth animations on interactions (card pop, fade-in)
- ✅ Loading states (spinners, disabled buttons)
- ✅ Error handling (display error messages)
- ✅ Accessibility (ARIA labels, semantic HTML)
- ✅ Keyboard navigation support
- ✅ Theme persistence in localStorage

---

## 📡 API Contract

### Request/Response Format

**All requests:**
- Content-Type: `application/json`
- CORS: Enabled

**All responses:**
- Content-Type: `application/json`
- Error format: `{ message: "Error description" }`

### Data Models

#### **Event Model**
```javascript
{
  id: number,
  title: string,
  category: string,
  date: string (ISO 8601),
  excerpt: string,
  content: string,
  location: string,
  startTime: string (HH:MM),
  endTime: string (HH:MM),
  speakers: string[],
  registrationLink: string,
  contactEmail: string,
  highlights: string[],
  color1: string (hex),
  color2: string (hex)
}
```

#### **Registration Model**
```javascript
{
  id: number (timestamp-based),
  eventId: number,
  name: string,
  email: string,
  department: string,
  year: string,
  phone: string,
  notes: string,
  status: string ("pending" | "accepted" | "rejected"),
  createdAt: string (ISO 8601),
  updatedAt: string (ISO 8601)
}
```

#### **User Account Model (localStorage)**
```javascript
{
  name: string,
  email: string,
  password: string (plaintext in demo),
  role: string ("user" | "admin"),
  phone: string,
  department: string,
  year: string,
  bio: string,
  photo: string (URL),
  socialLinks: string[]
}
```

---

## 🔄 Communication Flow

### 1. Student Browsing & Registration Flow

```
Frontend (index.html)
  ↓
[LOAD] GET /api/events (with filters)
  ↓
Backend (server.js)
  ↓ 
[RESPOND] Array of filtered events
  ↓
Frontend (script.js)
  ↓
[RENDER] Event cards in grid
  ↓
User clicks "Register"
  ↓
Frontend (register.html)
  ↓
[LOAD] GET /api/events/:id
  ↓
Backend returns event details
  ↓
Frontend (register.js) shows registration form
  ↓
User submits form
  ↓
[POST] /api/registrations
  ↓
Backend saves registration to JSON
  ↓
[RESPOND] Registration object with id
  ↓
Frontend shows success message
```

### 2. Admin Event Creation Flow

```
Frontend (admin.html)
  ↓
User fills event form & submits
  ↓
Frontend (admin.js) validates
  ↓
[POST] /api/events
  ↓
Backend (server.js)
  ↓
[VALIDATE] Required fields, parse arrays
  ↓
[GENERATE] Auto-incrementing ID
  ↓
[SAVE] Write to data/events.json
  ↓
[RESPOND] Created event
  ↓
Frontend (admin.js)
  ↓
[REFRESH] GET /api/events
  ↓
Frontend re-renders event list
```

### 3. Admin Registration Review Flow

```
Frontend (registrations-admin.html)
  ↓
[LOAD] GET /api/registrations
  ↓
Backend returns all registrations
  ↓
Frontend (registrations-admin.js) renders table
  ↓
Admin selects registration, clicks "Accept" or "Reject"
  ↓
[PATCH] /api/registrations/:id { status: "accepted" }
  ↓
Backend updates status & timestamp
  ↓
[RESPOND] Updated registration
  ↓
Frontend updates metrics & re-renders table
```

---

## 🚀 Development Setup

### Backend Setup

1. **Install dependencies:**
   ```bash
   npm install
   ```

2. **Start server:**
   ```bash
   npm start
   ```
   - Runs `node server.js`
   - Listens on `http://localhost:4000`
   - Console logs all requests

3. **Expected output:**
   ```
   Booting server from /path/to/server.js
   [timestamp] GET /api/events
   [timestamp] POST /api/registrations
   ```

### Frontend Setup

1. **No build step required** — serve files directly

2. **Local testing (file:// protocol):**
   - Open `index.html` in browser (may have CORS issues)
   - Frontend will try to fetch from `http://localhost:4000/api`
   - Backend must be running

3. **With static server:**
   ```bash
   npx http-server .
   # or python
   python -m http.server 8000
   ```
   - Visit `http://localhost:8000`

### Environment Variables

**Backend (server.js):**
- `PORT=4000` (default) — Change server port

**Frontend:**
- `API_BASE = 'http://localhost:4000/api'` (hardcoded in JS files)
- To change backend URL, edit each `.js` file's API_BASE constant

---

## ✅ Deployment Checklist

### Before Going Live

#### Backend
- [ ] Change hardcoded accounts validation to actual database (MongoDB, PostgreSQL)
- [ ] Implement proper authentication (JWT tokens instead of localStorage)
- [ ] Add input sanitization to prevent XSS/injection
- [ ] Implement password hashing (bcryptjs is already imported but not used)
- [ ] Add rate limiting for registration/login endpoints
- [ ] Set up proper error logging
- [ ] Use environment variables for sensitive config
- [ ] Set `CORS` to specific domain (not wildcard)
- [ ] Use HTTPS (SSL certificate required)
- [ ] Validate all API inputs strictly
- [ ] Add request size limits
- [ ] Implement registration email confirmation

#### Frontend
- [ ] Update `API_BASE` to production URL
- [ ] Remove plaintext password storage from localStorage
- [ ] Add HTTPS requirement
- [ ] Implement refresh token rotation
- [ ] Add form CSRF protection
- [ ] Sanitize user input before display
- [ ] Minify CSS & JavaScript
- [ ] Add service worker for offline support
- [ ] Test on multiple browsers & devices
- [ ] Set security headers (CSP, X-Frame-Options, etc.)

#### Infrastructure
- [ ] Set up domain name
- [ ] Configure SSL/TLS certificate
- [ ] Set up database (MongoDB recommended)
- [ ] Configure backups for JSON files → database
- [ ] Set up logging & monitoring
- [ ] Configure CDN for static assets
- [ ] Set up email service for notifications
- [ ] Plan horizontal scaling strategy

---

## 📝 File Modification Guide

### To Add a New Event Category

1. **Backend:** No changes needed (category is just a string)

2. **Frontend:**
   - Add button to `index.html` filter buttons
   - Add category option to `admin.html` form
   - Add category image to `CATEGORY_IMAGES` object in `script.js` & `event.js`

### To Change API Endpoint

1. **Backend:**
   - Modify route in `server.js`
   - Update error handling & validation

2. **Frontend:**
   - Update `API_BASE` constant
   - Update fetch URL in all `.js` files
   - Update error handling if response format changes

### To Add New User Fields

1. **Backend:**
   - Update registration validation in `server.js` POST `/api/registrations`
   - Update sample data in `data/registrations.json`

2. **Frontend:**
   - Add form field to `register.html`
   - Update form data collection in `register.js`
   - Update profile forms in `*-profile-settings.html`
   - Update profile display in `profile.js`

---

## 🔗 Quick Reference

| What | Where | How |
|------|-------|-----|
| Get events | Backend | `GET /api/events` returns JSON |
| Add event | Frontend | Fill form → `POST /api/events` |
| Register | Frontend | Submit form → `POST /api/registrations` |
| Approve registration | Frontend | Click button → `PATCH /api/registrations/:id` |
| User accounts | Frontend | `localStorage[ACCOUNTS_KEY]` |
| User session | Frontend | `sessionStorage` variables |
| Styling | Frontend | `styles.css` (dark/light theme) |
| Images | Both | `/assets/` folder |

---

## 📞 Support

For questions on:
- **Backend:** Check `server.js` comments and error messages in console
- **Frontend:** Check browser DevTools console and Network tab
- **API Contract:** Refer to this document's API sections
- **Data Format:** Check `data/events.json` and `data/registrations.json` examples

