# Quick Start Guide

## 🚀 Get Started in 5 Minutes

### Step 1: Install Dependencies

```bash
# Backend
cd backend
npm install

# Frontend  
cd ../frontend
npm install
```

### Step 2: Setup Environment

```bash
# In backend folder, copy example env file
cd backend
cp .env.example .env
```

**Edit `.env` file:**
- Keep default settings for local development
- Or connect to MongoDB Atlas for cloud database

### Step 3: Start MongoDB

**Option A - Local MongoDB:**
```bash
# macOS
brew services start mongodb-community

# Linux
sudo systemctl start mongod

# Windows
net start MongoDB
```

**Option B - Docker:**
```bash
docker run -d -p 27017:27017 --name mongodb mongo:latest
```

**Option C - MongoDB Atlas (Cloud):**
1. Create free account at mongodb.com/cloud/atlas
2. Create cluster
3. Get connection string
4. Update `MONGODB_URI` in `.env`

### Step 4: Run the Application

**Terminal 1 - Backend:**
```bash
cd backend
npm run dev
```
You should see: `Server running on port 5000` and `MongoDB Connected`

**Terminal 2 - Frontend:**
```bash
cd frontend
npm run dev
```
You should see: `Local: http://localhost:3000`

### Step 5: Open in Browser

Go to: **http://localhost:3000**

## 🎯 Test the Application

### 1. Create Account
- Click "Sign up"
- Enter: Name, Email, Password
- Click "Sign Up"

### 2. Create Tasks
- Click "New Task"
- Fill in task details
- Click "Create Task"

### 3. Manage Tasks
- Edit tasks (pencil icon)
- Delete tasks (trash icon)
- Filter by status/priority
- Search tasks

### 4. Update Profile
- Click on your name (top right)
- Click "Profile"
- Edit your information
- Click "Save Changes"

## 📡 Test API with Postman

1. Import `POSTMAN_COLLECTION.json`
2. Create environment with:
   - `baseUrl`: `http://localhost:5000/api`
   - `token`: (will be auto-set after login)
3. Run requests in order:
   - Register User
   - Login User
   - Get Current User
   - Create Task
   - Get All Tasks

## 🐛 Troubleshooting

### Backend won't start
```bash
# Check if MongoDB is running
mongosh --eval "db.adminCommand('ping')"

# Check if port 5000 is available
lsof -i :5000  # macOS/Linux
netstat -ano | findstr :5000  # Windows
```

### Frontend won't start
```bash
# Clear node_modules and reinstall
rm -rf node_modules package-lock.json
npm install
```

### Can't create account
- Check backend logs for errors
- Ensure MongoDB is running
- Verify `.env` file is configured

### Tasks not loading
- Check browser console for errors
- Verify you're logged in (token exists)
- Check backend API is responding: http://localhost:5000/api/health

## 📚 Next Steps

1. Read [README.md](README.md) for full documentation
2. Check [DEPLOYMENT.md](DEPLOYMENT.md) for production deployment
3. Review [SCALABILITY.md](SCALABILITY.md) for scaling strategies
4. Import [POSTMAN_COLLECTION.json](POSTMAN_COLLECTION.json) for API testing

## 🎨 Features Implemented

✅ JWT Authentication (signup/login/logout)
✅ Protected Routes
✅ Password Hashing (bcrypt)
✅ Task CRUD Operations
✅ Search & Filters
✅ Task Statistics Dashboard
✅ Profile Management
✅ Responsive Design
✅ Form Validation (client + server)
✅ Error Handling
✅ API Documentation (Postman)

## 📁 Project Structure

```
fullstack-auth-app/
├── backend/              # Node.js + Express API
│   ├── models/          # MongoDB schemas
│   ├── controllers/     # Business logic
│   ├── routes/          # API endpoints
│   ├── middleware/      # Auth & error handling
│   └── server.js        # Entry point
│
├── frontend/            # React + TailwindCSS
│   ├── src/
│   │   ├── components/  # Reusable components
│   │   ├── pages/       # Page components
│   │   ├── context/     # Global state
│   │   └── utils/       # Helper functions
│   └── index.html
│
├── README.md            # Full documentation
├── DEPLOYMENT.md        # Deployment guide
├── SCALABILITY.md       # Scaling strategies
└── POSTMAN_COLLECTION.json  # API tests
```

## 🔑 Default Test Credentials

After signup, you can use your own credentials. There are no pre-seeded users.

## 💡 Tips

1. **Keep backend running** - Frontend needs API to work
2. **Check browser console** - Shows frontend errors
3. **Check terminal logs** - Shows backend errors
4. **Use Postman** - Test API independently
5. **Read error messages** - They usually explain the issue

## 🎓 Learning Resources

- **React**: https://react.dev
- **Express**: https://expressjs.com
- **MongoDB**: https://www.mongodb.com/docs
- **TailwindCSS**: https://tailwindcss.com/docs
- **JWT**: https://jwt.io/introduction

## ✉️ Need Help?

- Check the troubleshooting section above
- Read full [README.md](README.md)
- Review code comments
- Check error messages carefully

---

**Happy Coding! 🚀**
