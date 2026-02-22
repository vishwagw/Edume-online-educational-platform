# EduConnect Quick Start Guide

## 🚀 Start Here!

Welcome to EduConnect! Follow these simple steps to get up and running in minutes.

---

## Option 1: Quick Start with npm (Recommended)

### Step 1: Setup Backend

```bash
# Navigate to backend folder
cd backend

# Install dependencies
npm install

# Copy environment file
cp .env.example .env

# Edit .env and configure (optional - defaults work for local setup)

# Start the server
npm run dev
```

**Expected Output:**
```
MongoDB connected
Server running on port 5000
```

### Step 2: Setup Frontend (New Terminal)

```bash
# Navigate to frontend folder
cd frontend

# Install dependencies
npm install

# Copy environment file
cp .env.example .env

# Start the React app
npm start
```

**The app will automatically open at `http://localhost:3000`**

---

## Option 2: Docker Quick Start

If you have Docker installed:

```bash
# From project root
docker-compose up --build

# Wait for all services to start
# Access:
# - Frontend: http://localhost:3000
# - Backend: http://localhost:5000
# - MongoDB: localhost:27017
```

---

## Test the Platform

### 1. Create Student Account
- Go to http://localhost:3000
- Click "Sign Up"
- Select "Register as Student"
- Fill in details and submit

### 2. Create Tutor Account (Different Browser/Incognito)
- Click "Sign Up"
- Select "Register as Tutor"
- Fill in details and submit

### 3. Explore Features
- **Students**: Browse courses → Enroll → Progress tracking
- **Tutors**: Create courses → Publish → Manage enrollments

---

## Sample Data (Optional)

Create test data quickly:

### Using cURL
```bash
# Register Student
curl -X POST http://localhost:5000/api/auth/register \
  -H "Content-Type: application/json" \
  -d '{
    "email": "student@test.com",
    "password": "test123456",
    "firstName": "John",
    "lastName": "Student",
    "role": "student"
  }'

# Register Tutor
curl -X POST http://localhost:5000/api/auth/register \
  -H "Content-Type: application/json" \
  -d '{
    "email": "tutor@test.com",
    "password": "test123456",
    "firstName": "Jane",
    "lastName": "Tutor",
    "role": "tutor"
  }'
```

---

## Troubleshooting

### Port Already in Use
```bash
# Windows (PowerShell)
Get-Process -Id (Get-NetTCPConnection -LocalPort 3000).OwningProcess | Stop-Process

# macOS/Linux
lsof -ti:3000 | xargs kill -9
```

### MongoDB Not Running
```bash
# macOS
brew services start mongodb-community

# Windows - Start MongoDB service from Services app
# Linux
sudo systemctl start mongod
```

### API Connection Issues
- Check backend is running: http://localhost:5000/api/health
- Verify REACT_APP_API_URL in frontend/.env equals backend URL
- Clear browser cache and restart

---

## Next Steps

1. **Read Documentation**
   - [SETUP.md](docs/SETUP.md) - Detailed setup guide
   - [API.md](docs/API.md) - API endpoints
   - [SCHEMA.md](docs/SCHEMA.md) - Database structure

2. **Key Features to Try**
   - Switch between English/Sinhala
   - Create a course (as tutor)
   - Enroll in a course (as student)
   - Rate and review

3. **Customization**
   - Brand colors: Update Bootstrap theme
   - Navigation: Edit Navigation.jsx
   - Pages: Modify pages in src/pages/

4. **Add Features**
   - Payment integration (Stripe)
   - Email notifications
   - Advanced search
   - Messaging system

---

## File Structure Quick Reference

```
educa-platform/
├── backend/                 # Node.js/Express API
│   ├── models/             # MongoDB schemas
│   ├── routes/             # API endpoints
│   ├── server.js           # Main app
│   └── package.json
├── frontend/               # React app
│   ├── src/
│   │   ├── pages/         # Page components
│   │   ├── components/    # Reusable components
│   │   ├── i18n/          # Translations
│   │   └── utils/         # Helper functions
│   └── package.json
├── docs/                   # Documentation
│   ├── SETUP.md
│   ├── API.md
│   └── SCHEMA.md
├── docker-compose.yml      # Docker configuration
└── README.md              # Project overview
```

---

## Commands Cheat Sheet

```bash
# Backend
npm run dev              # Start with hot reload
npm start               # Start server
npm test                # Run tests

# Frontend
npm start               # Start dev server
npm build               # Build for production
npm test                # Run tests

# Docker
docker-compose up       # Start all services
docker-compose down     # Stop all services
docker-compose logs -f  # View logs
```

---

## Useful URLs

- **Frontend**: http://localhost:3000
- **Backend API**: http://localhost:5000
- **API Health**: http://localhost:5000/api/health
- **MongoDB**: localhost:27017
- **API Docs**: [API.md](docs/API.md)

---

## Getting Help

- 📖 See [docs/](docs/) folder for detailed guides
- 🐛 Check terminal for error messages
- 📧 Contact: support@educonnect.com

---

## What's Included

✅ Complete backend API  
✅ React frontend with routing  
✅ MongoDB database models  
✅ User authentication (JWT)  
✅ Bilingual support (EN/SI)  
✅ Course and class management  
✅ Enrollment system  
✅ Rating/review system  
✅ Docker support  
✅ Comprehensive documentation  

---

**You're all set! 🎉 Start exploring EduConnect now!**

Questions? Check the docs folder or contact support.
