# Week 6: N-Tier Architecture - Task Board Application

## 📋 Project Overview
This project demonstrates a complete **N-Tier Architecture** implementation for a Task Board application. The system is decoupled into three distinct tiers, ensuring separation of concerns, scalability, and security.

### 🏗️ Architecture Design

The application follows the **N-Tier (3-Tier) Architecture Pattern**:

1. **Web Tier (Presentation Layer):**
   - **Technology:** Nginx
   - **Role:** Serves static files (HTML, CSS, JS) and acts as a Reverse Proxy with HTTPS (SSL)
   - **Access:** `https://taskboard.local`
   - **Configuration:** [nginx/taskboard.conf](nginx/taskboard.conf)

2. **Application Tier (Business Logic Layer):**
   - **Technology:** Node.js + Express
   - **Role:** Handles business logic, API endpoints, validation, and data processing
   - **Port:** 3000 (Internal only, not exposed to users)
   - **Entry Point:** [server.js](server.js)

3. **Data Tier (Persistence Layer):**
   - **Technology:** PostgreSQL
   - **Role:** Stores task data, status, and metadata
   - **Database:** `taskboard_db`
   - **Initialization:** [database/init.sql](database/init.sql)

## 🚀 Features

- **Kanban Board:** Organize tasks into To Do, In Progress, and Done
- **CRUD Operations:** Create, Read, Update, and Delete tasks
- **Task Statistics:** View board statistics and task counts by status
- **Status Management:** Enforced workflow (To Do → In Progress → Done)
- **Secure Access:** Served over HTTPS with self-signed certificates
- **Error Handling:** Comprehensive error handling and validation
- **CORS Support:** Cross-Origin Resource Sharing enabled

## 📁 Project Structure

```
week6-ntier/
├── database/
│   └── init.sql                 # Database initialization script
├── nginx/
│   └── taskboard.conf           # Nginx configuration (reverse proxy)
├── public/
│   ├── index.html               # Frontend HTML
│   ├── css/
│   │   └── style.css            # Frontend styles
│   └── js/
│       └── app.js               # Frontend JavaScript
├── scripts/
│   ├── start-all.sh             # Start all services
│   └── test-api.sh              # API testing script
├── src/
│   ├── config/
│   │   └── database.js          # Database connection pool
│   ├── controllers/
│   │   └── taskController.js    # Request handlers
│   ├── middleware/
│   │   ├── errorHandler.js      # Error handling middleware
│   │   └── validator.js         # Input validation
│   ├── models/
│   │   └── Task.js              # Task data model
│   ├── repositories/
│   │   └── taskRepository.js    # Data access layer
│   ├── routes/
│   │   └── taskRoutes.js        # API route definitions
│   └── services/
│       └── taskService.js       # Business logic layer
├── docs/
│   └── ANALYSIS.md              # Architecture analysis
├── server.js                    # Application entry point
├── package.json                 # Node.js dependencies
└── README.md                    # This file
```

## ⚡ Quick Start (งานรันด่วน 5 นาที)

ต้องการรันแอปด่วน ๆ? ทำตามนี้:

```bash
# 1. ติดตั้ง dependencies
npm install

# 2. สร้างฐานข้อมูล (ต้องติดตั้ง PostgreSQL ก่อน)
createdb -U postgres taskboard_db
psql -U postgres -d taskboard_db -f database/init.sql

# 3. รันแอป
npm start

# 4. ทดสอบ
curl http://localhost:3000/api/health
```

✅ Done! เปิด browser ไป `http://localhost:3000`

---

## 🛠️ Installation & Setup

### 1. Prerequisites

- **Node.js & npm** (v14+)
- **PostgreSQL** (v12+)
- **Nginx** (v1.20+) - *ถ้าต้องการใช้ reverse proxy*
- **PM2** (optional, for process management)
- **Docker & Docker Compose** (optional, สำหรับ containerized setup)

### 2. Choose Your Setup Method

เลือกวิธีที่เหมาะกับความต้องการของคุณ:

| Setup Method | ความยากง่าย | ใช้เวลา | เหมาะสำหรับ | Docker | Nginx |
|---|---|---|---|---|---|
| **Single Machine** | ⭐ ง่ายสุด | 5 นาที | Testing & Development | ❌ | ❌ |
| **Docker Compose** | ⭐⭐ ปานกลาง | 10 นาที | Local Development | ✅ | ✅ |
| **Multi-VM Setup** | ⭐⭐⭐ ซับซ้อน | 30+ นาที | Production-like | ❌ | ✅ |

**👉 แนะนำ:** เริ่มจาก **Single Machine** ก่อน! ถ้าต้องการ architecture ที่เหมือน production ลองใช้ **Docker Compose**

---

### 3A. Setup: Single Machine (Recommended for Quick Testing)

ทำให้ได้ใน 1 เครื่อง โดยไม่ต้องใช้ Docker หรือ VM:

```bash
# Step 1: ติดตั้ง dependencies
npm install

# Step 2: สร้างฐานข้อมูล
createdb -U postgres taskboard_db
psql -U postgres -d taskboard_db -f database/init.sql

# Step 3: รัน dev server
npm run dev

# Step 4: ทดสอบใน terminal ใหม่
curl http://localhost:3000/api/health
```

**ผลลัพธ์**: เซิร์ฟเวอร์ทำงานที่ `http://localhost:3000` ✅

---

### 3B. Setup: Docker Compose (Recommended for Learning Architecture)

ใช้ Docker ทำให้ได้ 3 containers (ใกล้เคียง Multi-VM style) บน 1 เครื่อง:

**ก่อนอื่น ติดตั้ง Docker:**
```bash
# Ubuntu/WSL
curl -fsSL https://get.docker.com -o get-docker.sh
sh get-docker.sh

# macOS
brew install docker
```

**สร้าง docker-compose.yml:**
```yaml
version: '3.8'

services:
  postgres:
    image: postgres:15
    container_name: taskboard-db
    environment:
      POSTGRES_DB: taskboard_db
      POSTGRES_USER: postgres
      POSTGRES_PASSWORD: postgres
    ports:
      - "5432:5432"
    volumes:
      - ./database/init.sql:/docker-entrypoint-initdb.d/init.sql
      - postgres_data:/var/lib/postgresql/data
    networks:
      - taskboard-net

  app:
    build: .
    container_name: taskboard-app
    environment:
      NODE_ENV: development
      DATABASE_HOST: postgres
      DATABASE_PORT: 5432
      DATABASE_NAME: taskboard_db
      DATABASE_USER: postgres
      DATABASE_PASSWORD: postgres
      PORT: 3000
    ports:
      - "3000:3000"
    depends_on:
      - postgres
    networks:
      - taskboard-net

  nginx:
    image: nginx:latest
    container_name: taskboard-nginx
    ports:
      - "80:80"
      - "443:443"
    volumes:
      - ./nginx/taskboard.conf:/etc/nginx/conf.d/default.conf
      - ./public:/var/www/html
    depends_on:
      - app
    networks:
      - taskboard-net

volumes:
  postgres_data:

networks:
  taskboard-net:
    driver: bridge
```

**สร้าง Dockerfile:**
```dockerfile
FROM node:18-alpine

WORKDIR /app

COPY package*.json ./
RUN npm install

COPY . .

EXPOSE 3000

CMD ["npm", "start"]
```

**รัน:**
```bash
# Start all services
docker-compose up -d

# View logs
docker-compose logs -f

# Stop all services
docker-compose down
```

✅ **Now:**
- API: `http://localhost:3000`
- Nginx: `http://localhost:80`
- PostgreSQL: `localhost:5432`

---

### 3C. Setup: Multi-VM (Production-like Setup)

หากต้องการสถาปัตยกรรมแบบ Production จริง ๆ ดู [MULTI_VM_SETUP.md](MULTI_VM_SETUP.md) ครับ 🚀

---

### 4A. Database Setup (Single Machine)

Initialize the PostgreSQL database:

```bash
# Connect to PostgreSQL and create the database
createdb -U postgres taskboard_db

# Initialize tables and schema
psql -U postgres -d taskboard_db -f database/init.sql

# Verify the database connection
psql -U postgres -d taskboard_db -c "\dt"
```

### 4B. Application Setup (Single Machine)

```bash
# Install Node.js dependencies
npm install

# Create environment configuration (if needed)
cp .env.example .env 2>/dev/null || true

# Edit .env with your database credentials if provided
# DATABASE_URL=postgresql://username:password@localhost:5432/taskboard_db
```

### 5. Start the Application

**Option A: Direct Node.js**
```bash
# Start in development mode
npm run dev

# Or start in production
npm start
```

**Option B: Using PM2 (Process Manager)**
```bash
# Install PM2 globally (if not already installed)
npm install -g pm2

# Start the application
pm2 start server.js --name taskboard-api

# View logs
pm2 logs taskboard-api

# Stop the application
pm2 stop taskboard-api
```

**Option C: Using the startup script**
```bash
# Make the script executable
chmod +x scripts/start-all.sh

# Run all services
./scripts/start-all.sh
```

### 6. Nginx Configuration

Start or restart Nginx:

```bash
# Test Nginx configuration
sudo nginx -t

# Restart Nginx
sudo systemctl restart nginx

# Or on macOS
brew services restart nginx
```

## � Setup for WSL/Ubuntu Users

หากคุณ run บน WSL (Windows Subsystem for Linux) หรือ Ubuntu ตรงนี้:

### Install PostgreSQL on Ubuntu/WSL

```bash
# Update package manager
sudo apt update

# Install PostgreSQL
sudo apt install postgresql postgresql-contrib -y

# Start PostgreSQL service
sudo service postgresql start

# (Optional) Start automatically on boot
sudo systemctl enable postgresql
```

### Start PostgreSQL Service

```bash
# Start PostgreSQL
sudo service postgresql start

# Check status
sudo service postgresql status

# Alternative (if systemctl works)
sudo systemctl start postgresql
```

### Create Database

```bash
# Connect to PostgreSQL
sudo -u postgres psql

# Inside psql, run:
CREATE DATABASE taskboard_db;
\q

# Initialize schema
psql -U postgres -d taskboard_db -f database/init.sql
```

---

## �🔌 API Endpoints

### Health Check
- **GET** `/api/health` - Check API and database health status

### Tasks CRUD Operations
- **GET** `/api/tasks` - Retrieve all tasks
- **GET** `/api/tasks/:id` - Retrieve a specific task by ID
- **POST** `/api/tasks` - Create a new task
- **PUT** `/api/tasks/:id` - Update a task
- **PATCH** `/api/tasks/:id/status` - Update task status
- **PATCH** `/api/tasks/:id/next` - Move task to next status
- **DELETE** `/api/tasks/:id` - Delete a task

### Statistics
- **GET** `/api/tasks/stats` - Get board statistics (task count by status)

### Request/Response Examples

**Create Task (POST /api/tasks)**
```json
{
  "title": "Complete project documentation",
  "description": "Write comprehensive README and API docs",
  "priority": "high",
  "status": "todo"
}
```

**Update Task Status (PATCH /api/tasks/:id/status)**
```json
{
  "status": "in_progress"
}
```

**Task Response**
```json
{
  "id": 1,
  "title": "Complete project documentation",
  "description": "Write comprehensive README and API docs",
  "priority": "high",
  "status": "todo",
  "created_at": "2024-01-15T10:30:00Z",
  "updated_at": "2024-01-15T10:30:00Z"
}
```

## ✅ Verification & Testing

### Manual Verification
Open your browser and navigate to:
```
https://taskboard.local
```

### API Health Check
```bash
curl -k https://taskboard.local/api/health
```

### Automated Testing
Run the provided test script:
```bash
# Make the script executable
chmod +x scripts/test-api.sh

# Run tests
./scripts/test-api.sh
```

### Using curl for API Testing
```bash
# Get all tasks
curl -k https://taskboard.local/api/tasks

# Create a task
curl -k -X POST https://taskboard.local/api/tasks \
  -H "Content-Type: application/json" \
  -d '{"title":"New Task","priority":"medium","status":"todo"}'

# Get task statistics
curl -k https://taskboard.local/api/tasks/stats
```

## 🔐 Security Considerations

- **HTTPS/SSL:** The application uses self-signed certificates for HTTPS
- **CORS:** Configured to accept requests from specified origins
- **Input Validation:** All inputs are validated before processing
- **SQL Injection Prevention:** Uses parameterized queries and prepared statements
- **Error Handling:** Sensitive error information is not exposed to clients

## 🐛 Troubleshooting

### Error: "PostgreSQL is not installed"
**Solution:**

**Ubuntu/WSL:**
```bash
sudo apt update
sudo apt install postgresql postgresql-contrib -y
sudo service postgresql start
```

**macOS:**
```bash
brew install postgresql
brew services start postgresql
```

### Issue: "Connection refused" on port 3000
**Solution:**
```bash
# Check if Node.js is running
lsof -i :3000

# Kill the process if needed
kill -9 <PID>

# Restart the application
npm start
```

### Issue: PostgreSQL Connection Error
**Solution:**
```bash
# Check PostgreSQL status
sudo systemctl status postgresql

# Start PostgreSQL if not running
sudo systemctl start postgresql

# Verify the database exists
psql -U postgres -l | grep taskboard_db
```

### Issue: "Certificate verification failed" (HTTPS)
**Solution (development only):**
```bash
# Use -k flag with curl to skip certificate verification
curl -k https://taskboard.local/api/health

# Or in browser, accept the self-signed certificate warning
```

### Issue: Nginx 404 error
**Solution:**
```bash
# Check Nginx configuration
sudo cat /etc/nginx/sites-enabled/taskboard.conf

# Verify Nginx is running
sudo systemctl status nginx

# Reload Nginx configuration
sudo systemctl reload nginx
```

### Issue: Database tables not found
**Solution:**
```bash
# Re-initialize the database
psql -U postgres -d taskboard_db -f database/init.sql

# Verify tables were created
psql -U postgres -d taskboard_db -c "SELECT tablename FROM pg_tables WHERE schemaname = 'public';"
```

## 📝 Environment Variables

Configure these in a `.env` file in the project root:

```bash
# Server configuration
PORT=3000
NODE_ENV=development

# Database configuration
DATABASE_HOST=localhost
DATABASE_PORT=5432
DATABASE_NAME=taskboard_db
DATABASE_USER=postgres
DATABASE_PASSWORD=your_password

# CORS configuration
CORS_ORIGIN=*

# Logging
LOG_LEVEL=debug
```

## 📚 Additional Resources

- [Project Analysis](docs/ANALYSIS.md) - Detailed architecture and design analysis
- [Multi-VM Setup Guide](MULTI_VM_SETUP.md) - Instructions for distributed deployment
- [Express.js Documentation](https://expressjs.com/)
- [PostgreSQL Documentation](https://www.postgresql.org/docs/)
- [Nginx Documentation](https://nginx.org/en/docs/)

## 🤝 Support & Contribution

For issues or questions:
1. Check the [Troubleshooting](#-troubleshooting) section
2. Review the [Project Analysis](docs/ANALYSIS.md)
3. Check application logs: `npm run dev`

## 📄 License

MIT License - Feel free to use this project for educational and commercial purposes.

---

## 🎯 Which Setup Should I Choose?

**ต้องการรู้ว่าควรเลือก setup ไหน?** ดูตรงนี้:

### 1️⃣ Single Machine ใช้เมื่อ:
- ✅ ต้องการ test แอปด่วน ๆ
- ✅ เพิ่งเรียน Node.js/PostgreSQL
- ✅ ทำงาน solo project
- ✅ ไม่ต้องเรียนรู้ architecture

**วิธี:** ทำตาม [Quick Start](#-quick-start-งานรันด่วน-5-นาที) ⚡

---

### 2️⃣ Docker Compose ใช้เมื่อ:
- ✅ ต้องการเรียนรู้ N-Tier Architecture
- ✅ Containers พอใจให้ (แยก services)
- ✅ มี Docker ติดตั้ง
- ✅ อยากเห็น 3 layers ทำงานกัน

**วิธี:** ทำตาม [Setup: Docker Compose](#3b-setup-docker-compose-recommended-for-learning-architecture) 🐳

---

### 3️⃣ Multi-VM Setup ใช้เมื่อ:
- ✅ ต้องการ Production-like setup จริง ๆ
- ✅ มี Virtual Machines พร้อม
- ✅ เรียน DevOps/Infrastructure
- ✅ Deploy แบบ distributed network

**วิธี:** ดู [MULTI_VM_SETUP.md](MULTI_VM_SETUP.md) 🚀

---

**Last Updated:** March 2024  
**Course:** ENGSE207 - N-Tier Architecture
