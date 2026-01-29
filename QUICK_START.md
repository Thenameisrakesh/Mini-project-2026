# Quick Start Guide — New Project Structure

## 📂 New Folder Organization

Your project has been reorganized into separate **backend** and **frontend** folders:

```
M1PUNEET/
├── backend/          ← All server code & data
├── frontend/         ← All website code & styling
├── node_modules/     ← Installed packages
├── README.md
├── BACKEND_FRONTEND_ALIGNMENT.md
└── PROJECT_STRUCTURE.md
```

---

## 🚀 How to Run

### Step 1: Start the Backend Server

```bash
cd backend
npm install         # Only needed first time
npm start           # Starts on http://localhost:4000
```

You should see:
```
Booting server from C:\...\backend\server.js
```

**Keep this terminal running!**

### Step 2: Open the Frontend (in another terminal)

**Option A: Using HTTP Server**
```bash
# From root directory
npx http-server frontend -p 8000
# Open http://localhost:8000 in browser
```

**Option B: Using Python**
```bash
cd frontend
python -m http.server 8000
# Open http://localhost:8000 in browser
```

**Option C: Direct File**
```bash
# Open frontend/index.html directly in browser
# (Backend must be running at http://localhost:4000)
```

---

## ✅ Testing Your Setup

1. **Backend running?**
   - Open http://localhost:4000/api/events in browser
   - Should show JSON array of events

2. **Frontend running?**
--run python -m http.server 8000
   - Open http://localhost:8000 or http://localhost:4000/api/events
   - Should show news portal with event cards

3. **Can you create account?**
   - Click "Sign-up"
   - Create an account
   - Login with those credentials
   - You should see the news feed

---

## 📁 What's in Each Folder

### `backend/`
- **server.js** → Express API server
- **package.json** → Node dependencies
- **data/events.json** → All events
- **data/registrations.json** → All registrations

### `frontend/`
- **index.html** → Main news page
- **login.html** → Sign-in page
- **signup.html** → New account page
- **event.html** → Event details
- **register.html** → Register for event
- **admin.html** → Admin console
- **styles.css** → All styling
- **\*.js** → Page logic files
- **assets/** → Logos and images

---

## 🔧 Common Tasks

### Adding a New Event Category

1. **Backend:** No changes needed (categories are just strings)
2. **Frontend:**
   - Add filter button in `frontend/index.html`
   - Add admin form option in `frontend/admin.html`
   - Add image URL to `CATEGORY_IMAGES` in `frontend/script.js` and `frontend/event.js`

### Changing Backend Port

```bash
cd backend
PORT=5000 npm start
```

Then update `API_BASE` in frontend files:
```javascript
const API_BASE = 'http://localhost:5000/api';
```

### Viewing API Responses

Open in browser:
- `http://localhost:4000/api/events`
- `http://localhost:4000/api/events/1`
- `http://localhost:4000/api/registrations`

---

## 📚 Reference Documents

- **BACKEND_FRONTEND_ALIGNMENT.md** → API contract & responsibilities
- **PROJECT_STRUCTURE.md** → Detailed folder organization
- **README.md** → Original project documentation

---

## ⚠️ Important Notes

1. **Backend must run first** — API calls will fail if backend is not running
2. **Keep backend terminal open** — Don't close it while using the frontend
3. **Port 4000 is hardcoded** — Used in all frontend JS files
4. **No build step** — Frontend files are served as-is
5. **localStorage stores accounts** — Passwords saved in plain text (for demo only)

---

## 🆘 Troubleshooting

| Problem | Solution |
|---------|----------|
| "Can't connect to localhost:4000" | Start backend: `cd backend && npm start` |
| "Missing script: 'dev'" | You don't have a `dev` script; use `npm start` instead |
| Port 4000 already in use | Kill process: `netstat -ano \| findstr :4000` then `taskkill` |
| Assets not found | Check `frontend/assets/` folder exists |
| Can't see events | Check backend terminal for errors; verify `/api/events` responds |
| CORS errors | Backend CORS middleware may be disabled |

---

## 🎯 Next Steps

1. ✅ Run backend: `cd backend && npm start`
2. ✅ Run frontend: `npx http-server frontend -p 8000`
3. ✅ Open http://localhost:8000
4. ✅ Sign up and test the portal
5. 📖 Read BACKEND_FRONTEND_ALIGNMENT.md for API details

Happy coding! 🚀

