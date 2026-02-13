# Full-Stack Authentication & Task Management Dashboard

A modern, secure, and scalable web application featuring JWT-based authentication and comprehensive task management capabilities. Built with React, Node.js, Express, and MongoDB.

## 🚀 Features

### Authentication & Security
- ✅ JWT-based authentication with secure token handling
- ✅ Password hashing with bcrypt (10 salt rounds)
- ✅ Protected API routes with authentication middleware
- ✅ Client-side and server-side form validation
- ✅ Automatic token expiration and refresh handling
- ✅ Secure HTTP-only cookie support ready

### Dashboard Features
- ✅ Real-time task statistics (Pending, In Progress, Completed)
- ✅ Full CRUD operations on tasks
- ✅ Advanced search and filtering (by status, priority, search query)
- ✅ Task prioritization (Low, Medium, High)
- ✅ Task status management (Pending, In Progress, Completed)
- ✅ Due date tracking
- ✅ Responsive grid layout

### User Management
- ✅ User registration and login
- ✅ Profile management (name, bio, avatar)
- ✅ User-specific data isolation
- ✅ Account information display

## 🛠️ Tech Stack

### Frontend
- **React 18** - UI library
- **React Router v6** - Client-side routing
- **TailwindCSS** - Utility-first CSS framework
- **Axios** - HTTP client
- **React Icons** - Icon library
- **React Toastify** - Toast notifications
- **Vite** - Build tool and dev server

### Backend
- **Node.js** - Runtime environment
- **Express.js** - Web framework
- **MongoDB** - NoSQL database
- **Mongoose** - MongoDB ODM
- **JWT** - JSON Web Tokens for authentication
- **bcryptjs** - Password hashing
- **express-validator** - Request validation
- **CORS** - Cross-Origin Resource Sharing

## 📁 Project Structure

```
fullstack-auth-app/
├── backend/
│   ├── config/
│   │   └── db.js                 # Database connection
│   ├── controllers/
│   │   ├── authController.js     # Authentication logic
│   │   └── taskController.js     # Task CRUD logic
│   ├── middleware/
│   │   ├── auth.js               # JWT verification
│   │   └── errorHandler.js       # Global error handling
│   ├── models/
│   │   ├── User.js               # User schema
│   │   └── Task.js               # Task schema
│   ├── routes/
│   │   ├── authRoutes.js         # Auth endpoints
│   │   └── taskRoutes.js         # Task endpoints
│   ├── .env.example              # Environment variables template
│   ├── package.json
│   └── server.js                 # Entry point
│
└── frontend/
    ├── src/
    │   ├── components/
    │   │   ├── Navbar.jsx        # Navigation component
    │   │   └── PrivateRoute.jsx  # Route protection
    │   ├── context/
    │   │   └── AuthContext.jsx   # Global auth state
    │   ├── pages/
    │   │   ├── Login.jsx         # Login page
    │   │   ├── Signup.jsx        # Registration page
    │   │   ├── Dashboard.jsx     # Main dashboard
    │   │   └── Profile.jsx       # User profile
    │   ├── utils/
    │   │   └── api.js            # Axios configuration
    │   ├── App.jsx               # Main app component
    │   ├── main.jsx              # Entry point
    │   └── index.css             # Global styles
    ├── index.html
    ├── package.json
    ├── vite.config.js
    ├── tailwind.config.js
    └── postcss.config.js
```

## 🚦 Getting Started

### Prerequisites
- Node.js (v16 or higher)
- MongoDB (v4.4 or higher)
- npm or yarn

### Installation

1. **Clone the repository**
```bash
git clone <your-repo-url>
cd fullstack-auth-app
```

2. **Setup Backend**
```bash
cd backend
npm install

# Create .env file
cp .env.example .env

# Edit .env with your configuration
# PORT=5000
# MONGODB_URI=mongodb://localhost:27017/auth-dashboard
# JWT_SECRET=your_super_secret_jwt_key_change_this_in_production
# JWT_EXPIRE=7d
# NODE_ENV=development
```

3. **Setup Frontend**
```bash
cd ../frontend
npm install
```

4. **Start MongoDB**
```bash
# On macOS with Homebrew
brew services start mongodb-community

# On Linux
sudo systemctl start mongod

# Or using Docker
docker run -d -p 27017:27017 --name mongodb mongo:latest
```

5. **Run the Application**

**Terminal 1 - Backend:**
```bash
cd backend
npm run dev
```

**Terminal 2 - Frontend:**
```bash
cd frontend
npm run dev
```

The application will be available at:
- Frontend: http://localhost:3000
- Backend API: http://localhost:5000

## 📡 API Endpoints

### Authentication Routes

#### Register User
```http
POST /api/auth/signup
Content-Type: application/json

{
  "name": "John Doe",
  "email": "john@example.com",
  "password": "password123"
}
```

#### Login User
```http
POST /api/auth/login
Content-Type: application/json

{
  "email": "john@example.com",
  "password": "password123"
}
```

#### Get Current User
```http
GET /api/auth/me
Authorization: Bearer <token>
```

#### Update Profile
```http
PUT /api/auth/profile
Authorization: Bearer <token>
Content-Type: application/json

{
  "name": "John Updated",
  "bio": "Software developer",
  "avatar": "https://example.com/avatar.jpg"
}
```

### Task Routes (All Protected)

#### Get All Tasks
```http
GET /api/tasks?status=pending&priority=high&search=project
Authorization: Bearer <token>
```

#### Get Single Task
```http
GET /api/tasks/:id
Authorization: Bearer <token>
```

#### Create Task
```http
POST /api/tasks
Authorization: Bearer <token>
Content-Type: application/json

{
  "title": "Complete project",
  "description": "Finish the frontend dashboard",
  "status": "pending",
  "priority": "high",
  "dueDate": "2024-12-31"
}
```

#### Update Task
```http
PUT /api/tasks/:id
Authorization: Bearer <token>
Content-Type: application/json

{
  "status": "completed"
}
```

#### Delete Task
```http
DELETE /api/tasks/:id
Authorization: Bearer <token>
```

#### Get Task Statistics
```http
GET /api/tasks/stats
Authorization: Bearer <token>
```

## 🔒 Security Features

### Backend Security
1. **Password Hashing**: All passwords are hashed using bcrypt with 10 salt rounds
2. **JWT Authentication**: Secure token-based authentication with configurable expiration
3. **Input Validation**: Server-side validation using express-validator
4. **Error Handling**: Centralized error handling middleware
5. **CORS Protection**: Configurable CORS settings
6. **MongoDB Injection Prevention**: Mongoose schema validation

### Frontend Security
1. **Token Storage**: JWT tokens stored in localStorage with automatic cleanup
2. **Protected Routes**: Route-level authentication checks
3. **API Interceptors**: Automatic token attachment and error handling
4. **Input Validation**: Client-side form validation
5. **XSS Prevention**: React's built-in XSS protection

## 📈 Scalability Considerations

### Current Architecture
- RESTful API design for easy horizontal scaling
- Database indexing on user and task queries
- Modular component structure
- Separation of concerns (controllers, models, routes)

### Production Recommendations

1. **Database**
   - Use MongoDB Atlas or managed MongoDB service
   - Implement database connection pooling
   - Add Redis for session management and caching
   - Set up database replication for high availability

2. **API Gateway**
   - Implement rate limiting (express-rate-limit)
   - Add request throttling
   - Use API versioning (/api/v1/)
   - Implement request/response compression

3. **Authentication**
   - Move JWT tokens to HTTP-only cookies
   - Implement refresh token rotation
   - Add multi-factor authentication (MFA)
   - Implement OAuth2.0 for social logins

4. **Deployment**
   - Use Docker containers for consistent deployment
   - Implement CI/CD pipeline (GitHub Actions, Jenkins)
   - Deploy frontend to CDN (Vercel, Netlify, Cloudflare)
   - Deploy backend to cloud services (AWS, Google Cloud, Azure)
   - Use load balancers for traffic distribution

5. **Monitoring & Logging**
   - Implement application monitoring (New Relic, Datadog)
   - Set up error tracking (Sentry)
   - Add structured logging (Winston, Morgan)
   - Implement health check endpoints

6. **Performance**
   - Implement lazy loading for frontend routes
   - Add pagination for task lists
   - Implement virtual scrolling for large datasets
   - Use service workers for offline support
   - Add image optimization and lazy loading

7. **Security Enhancements**
   - Implement helmet.js for security headers
   - Add CSRF protection
   - Set up Web Application Firewall (WAF)
   - Regular security audits and dependency updates
   - Implement secrets management (AWS Secrets Manager, HashiCorp Vault)

## 🧪 Testing

### Recommended Testing Stack
- **Unit Tests**: Jest, React Testing Library
- **Integration Tests**: Supertest for API testing
- **E2E Tests**: Cypress or Playwright

### Sample Test Commands
```bash
# Backend tests
cd backend
npm test

# Frontend tests
cd frontend
npm test

# E2E tests
npm run test:e2e
```

## 📦 Building for Production

### Backend
```bash
cd backend
npm start
```

### Frontend
```bash
cd frontend
npm run build
npm run preview
```

## 🤝 Contributing

1. Fork the repository
2. Create a feature branch (`git checkout -b feature/amazing-feature`)
3. Commit your changes (`git commit -m 'Add amazing feature'`)
4. Push to the branch (`git push origin feature/amazing-feature`)
5. Open a Pull Request

## 📝 Environment Variables

### Backend (.env)
```env
PORT=5000
MONGODB_URI=mongodb://localhost:27017/auth-dashboard
JWT_SECRET=your_super_secret_jwt_key_change_this_in_production
JWT_EXPIRE=7d
NODE_ENV=development
```

## 🐛 Known Issues & Future Enhancements

### Known Issues
- None at the moment

### Future Enhancements
- [ ] Email verification on signup
- [ ] Password reset functionality
- [ ] Task sharing and collaboration
- [ ] File attachments for tasks
- [ ] Real-time updates using WebSockets
- [ ] Dark mode support
- [ ] Mobile app version (React Native)
- [ ] Task categories and tags
- [ ] Calendar view for tasks
- [ ] Export tasks to CSV/PDF

## 📄 License

This project is licensed under the MIT License.

## 👥 Author

Created as part of the Frontend Developer Intern assignment.

## 🙏 Acknowledgments

- React team for the amazing library
- Express.js community
- TailwindCSS for the utility-first CSS framework
- MongoDB team for the excellent database

---

**Note**: This is a demonstration project for the Frontend Developer Intern position. For production use, please implement additional security measures and testing as outlined in the scalability section.
