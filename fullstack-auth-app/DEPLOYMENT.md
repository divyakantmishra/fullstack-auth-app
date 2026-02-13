# Deployment Guide

## Quick Start Development

### Prerequisites
```bash
node -v  # v16+ required
npm -v   # v8+ required
mongod --version  # v4.4+ required
```

### 1. Clone and Install
```bash
git clone <repository-url>
cd fullstack-auth-app

# Install backend dependencies
cd backend
npm install

# Install frontend dependencies
cd ../frontend
npm install
```

### 2. Configure Environment
```bash
# Backend environment
cd backend
cp .env.example .env

# Edit .env file:
PORT=5000
MONGODB_URI=mongodb://localhost:27017/auth-dashboard
JWT_SECRET=your_super_secret_jwt_key_change_this_in_production
JWT_EXPIRE=7d
NODE_ENV=development
```

### 3. Start MongoDB
```bash
# macOS (Homebrew)
brew services start mongodb-community

# Linux (systemd)
sudo systemctl start mongod

# Windows
net start MongoDB

# Docker
docker run -d -p 27017:27017 --name mongodb mongo:latest
```

### 4. Run Application
```bash
# Terminal 1 - Backend
cd backend
npm run dev

# Terminal 2 - Frontend
cd frontend
npm run dev
```

Access the application at: http://localhost:3000

## Production Deployment

### Option 1: Traditional VPS (DigitalOcean, Linode, AWS EC2)

#### 1. Server Setup
```bash
# Update system
sudo apt update && sudo apt upgrade -y

# Install Node.js 18
curl -fsSL https://deb.nodesource.com/setup_18.x | sudo -E bash -
sudo apt install -y nodejs

# Install MongoDB
wget -qO - https://www.mongodb.org/static/pgp/server-6.0.asc | sudo apt-key add -
echo "deb [ arch=amd64,arm64 ] https://repo.mongodb.org/apt/ubuntu focal/mongodb-org/6.0 multiverse" | sudo tee /etc/apt/sources.list.d/mongodb-org-6.0.list
sudo apt update
sudo apt install -y mongodb-org
sudo systemctl start mongod
sudo systemctl enable mongod

# Install Nginx
sudo apt install -y nginx

# Install PM2
sudo npm install -g pm2
```

#### 2. Deploy Backend
```bash
# Clone repository
git clone <repository-url>
cd fullstack-auth-app/backend

# Install dependencies
npm ci --only=production

# Setup environment
nano .env
# Add production values

# Start with PM2
pm2 start server.js --name task-manager-api
pm2 save
pm2 startup
```

#### 3. Build Frontend
```bash
cd ../frontend
npm ci
npm run build

# Copy build to web directory
sudo cp -r dist/* /var/www/html/
```

#### 4. Configure Nginx
```bash
sudo nano /etc/nginx/sites-available/task-manager
```

```nginx
server {
    listen 80;
    server_name your-domain.com;

    # Frontend
    location / {
        root /var/www/html;
        try_files $uri $uri/ /index.html;
    }

    # Backend API
    location /api {
        proxy_pass http://localhost:5000;
        proxy_http_version 1.1;
        proxy_set_header Upgrade $http_upgrade;
        proxy_set_header Connection 'upgrade';
        proxy_set_header Host $host;
        proxy_cache_bypass $http_upgrade;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
    }
}
```

```bash
sudo ln -s /etc/nginx/sites-available/task-manager /etc/nginx/sites-enabled/
sudo nginx -t
sudo systemctl restart nginx
```

#### 5. SSL Certificate (Let's Encrypt)
```bash
sudo apt install -y certbot python3-certbot-nginx
sudo certbot --nginx -d your-domain.com
```

### Option 2: Vercel (Frontend) + Render (Backend)

#### Frontend on Vercel
```bash
# Install Vercel CLI
npm i -g vercel

# Deploy
cd frontend
vercel

# Add environment variables in Vercel dashboard
VITE_API_URL=https://your-api.onrender.com
```

#### Backend on Render
1. Create account at render.com
2. Connect GitHub repository
3. Create new Web Service
4. Configure:
   - Build Command: `cd backend && npm install`
   - Start Command: `cd backend && npm start`
5. Add environment variables in Render dashboard
6. Deploy

### Option 3: Docker Deployment

#### 1. Build Images
```bash
# Backend
cd backend
docker build -t task-manager-api .

# Frontend
cd ../frontend
docker build -t task-manager-frontend .
```

#### 2. Run with Docker Compose
```bash
cd ..
docker-compose up -d
```

#### 3. Access Application
- Frontend: http://localhost
- Backend: http://localhost:5000

### Option 4: Kubernetes (Production Scale)

#### 1. Create Deployment
```bash
kubectl apply -f k8s-deployment.yaml
```

#### 2. Verify Deployment
```bash
kubectl get pods
kubectl get services
```

#### 3. Access Application
```bash
kubectl get service task-manager-service
# Use EXTERNAL-IP to access
```

## Environment Variables

### Backend Production
```env
PORT=5000
MONGODB_URI=mongodb+srv://username:password@cluster.mongodb.net/taskmanager
JWT_SECRET=very_strong_secret_key_minimum_32_characters
JWT_EXPIRE=7d
NODE_ENV=production
ALLOWED_ORIGINS=https://yourdomain.com,https://www.yourdomain.com
```

### Frontend Production
```env
VITE_API_URL=https://api.yourdomain.com
```

## Post-Deployment Checklist

### Security
- [ ] Changed all default passwords
- [ ] Updated JWT_SECRET to strong random value
- [ ] Enabled HTTPS/SSL
- [ ] Configured CORS properly
- [ ] Set up firewall rules
- [ ] Disabled MongoDB remote access (if not using Atlas)
- [ ] Implemented rate limiting
- [ ] Set secure HTTP headers

### Performance
- [ ] Enabled Gzip compression
- [ ] Set up CDN for static assets
- [ ] Configured database indexes
- [ ] Implemented caching strategy
- [ ] Optimized images

### Monitoring
- [ ] Set up error tracking (Sentry)
- [ ] Configure application monitoring
- [ ] Set up uptime monitoring
- [ ] Enable logging
- [ ] Configure alerts

### Backup
- [ ] Database backup strategy
- [ ] Automated daily backups
- [ ] Tested restore procedure
- [ ] Off-site backup storage

## Maintenance

### Update Application
```bash
# Pull latest changes
git pull origin main

# Backend
cd backend
npm install
pm2 restart task-manager-api

# Frontend
cd ../frontend
npm install
npm run build
sudo cp -r dist/* /var/www/html/
```

### Monitor Logs
```bash
# PM2 logs
pm2 logs task-manager-api

# Nginx logs
sudo tail -f /var/log/nginx/access.log
sudo tail -f /var/log/nginx/error.log

# MongoDB logs
sudo tail -f /var/log/mongodb/mongod.log
```

### Database Backup
```bash
# Manual backup
mongodump --uri="mongodb://localhost:27017/auth-dashboard" --out=/backup/$(date +%Y%m%d)

# Automated daily backup (cron)
0 2 * * * mongodump --uri="mongodb://localhost:27017/auth-dashboard" --out=/backup/$(date +\%Y\%m\%d)
```

### Database Restore
```bash
mongorestore --uri="mongodb://localhost:27017/auth-dashboard" /backup/20240101/
```

## Troubleshooting

### Backend won't start
```bash
# Check MongoDB connection
mongo --eval "db.adminCommand('ping')"

# Check port availability
sudo lsof -i :5000

# Check logs
pm2 logs task-manager-api
```

### Frontend build fails
```bash
# Clear cache
rm -rf node_modules package-lock.json
npm install

# Check Node version
node -v  # Should be 16+
```

### Database connection issues
```bash
# Check MongoDB status
sudo systemctl status mongod

# Check connection string
mongo "mongodb://localhost:27017/auth-dashboard"

# Check firewall
sudo ufw status
```

### 502 Bad Gateway
```bash
# Check if backend is running
pm2 list

# Check Nginx configuration
sudo nginx -t

# Restart services
pm2 restart task-manager-api
sudo systemctl restart nginx
```

## Scaling Strategies

### Horizontal Scaling
1. Set up load balancer
2. Deploy multiple backend instances
3. Use MongoDB Atlas with replica sets
4. Implement Redis for session management

### Vertical Scaling
1. Upgrade server resources
2. Optimize database queries
3. Implement caching
4. Use CDN for static assets

## Support

For issues and questions:
- GitHub Issues: [repository-url]/issues
- Documentation: README.md
- Email: [your-email]

## Version History

- v1.0.0 - Initial release
  - Authentication system
  - Task management CRUD
  - Dashboard interface
  - Profile management
