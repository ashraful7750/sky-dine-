# 🌟 Sky Dine Sylhet - Restaurant Website

Complete restaurant website for Sky Dine Sylhet with Frontend, Backend API, and Admin Dashboard.

---

## 📁 Project Structure

```
skydine/
├── skydine-frontend/      ← Customer-facing website
│   └── index.html         ← Open in browser (no setup needed)
│
├── skydine-backend/       ← Node.js REST API
│   ├── server.js          ← Main server file
│   ├── package.json       ← Dependencies
│   └── .env.example       ← Environment variables template
│
└── skydine-admin/         ← Admin dashboard
    └── index.html         ← Open in browser (no setup needed)
```

---

## 🚀 Quick Start

### 1. Frontend (Customer Website)
Just open `skydine-frontend/index.html` in any browser.  
Works completely standalone — no server needed.

**Features:**
- Beautiful hero section with animation
- Full menu with category filters
- Add to cart functionality
- Table reservation form
- Customer reviews section
- Gallery section
- Responsive on all devices
- WhatsApp order integration

---

### 2. Backend API (Node.js)

```bash
cd skydine-backend

# Install dependencies
npm install

# Copy environment file
cp .env.example .env

# Edit .env and set your MongoDB URI, JWT secret, etc.
nano .env

# Start development server
npm run dev

# Start production server
npm start
```

**Requirements:**
- Node.js v16+
- MongoDB (local or Atlas)

**API Base URL:** `http://localhost:5000`

**API Endpoints:**
```
GET    /api/health              → Health check
POST   /api/auth/login          → Admin login
GET    /api/menu                → Get all menu items (public)
POST   /api/menu                → Add menu item (admin)
PUT    /api/menu/:id            → Update menu item (admin)
DELETE /api/menu/:id            → Delete menu item (admin)
POST   /api/reservations        → Create reservation (public)
GET    /api/reservations        → Get all reservations (admin)
POST   /api/orders              → Place order (public)
GET    /api/orders              → Get all orders (admin)
GET    /api/orders/track/:num   → Track order (public)
POST   /api/reviews             → Submit review (public)
GET    /api/admin/stats         → Dashboard stats (admin)
```

**Default Admin Login:**
- Email: `admin@skydinesylhet.com`
- Password: `Admin@123`

---

### 3. Admin Dashboard

Just open `skydine-admin/index.html` in any browser.

**Default login credentials:**
- Email: `admin@skydinesylhet.com`  
- Password: `Admin@123`

**⚠️ Important:** Click Settings in the admin and update the API URL to your backend server URL.

**Dashboard Features:**
- 📊 Live statistics (revenue, orders, reservations)
- 🛒 Order management with status updates
- 📅 Reservation management (confirm/cancel)
- 🍽️ Full menu management (add/edit/delete items)
- ⭐ Review moderation (approve/reject)
- 👥 Staff user management
- Works in **Demo Mode** even without backend

---

## 🔧 Configuration

### Connect Frontend to Backend
In `skydine-frontend/index.html`, find the reservation form and update the API URL.

### Connect Admin to Backend
In the Admin Dashboard, go to **Settings** and update:
- API Base URL → `http://your-server:5000`

### Facebook Page
Update all Facebook links from `https://www.facebook.com/skydinesylhet` (already set correctly).

---

## 📱 Features Overview

| Feature | Frontend | Backend | Admin |
|---------|----------|---------|-------|
| Menu Display | ✅ | ✅ | ✅ |
| Online Ordering | ✅ | ✅ | ✅ |
| Table Reservation | ✅ | ✅ | ✅ |
| Customer Reviews | ✅ | ✅ | ✅ |
| Admin Dashboard | — | — | ✅ |
| Revenue Reports | — | ✅ | ✅ |
| Staff Management | — | ✅ | ✅ |

---

## 🌐 Deployment

### Frontend & Admin
Upload to any static hosting:
- Netlify (free)
- Vercel (free)  
- cPanel File Manager
- GitHub Pages (free)

### Backend
Deploy to:
- Railway.app (easy, free tier)
- Render.com (free tier)
- VPS (DigitalOcean, etc.)
- Hostinger VPS

---

## 📞 Support

Sky Dine Sylhet  
Facebook: https://www.facebook.com/skydinesylhet
