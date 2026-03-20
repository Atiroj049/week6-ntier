# Multi-VM Setup Guide: N-Tier Architecture

## 1. System Architecture Overview
โปรเจกต์นี้ได้ทำการแยก Monolithic Architecture เดิมออกเป็น **3-Tier Architecture** โดยรันบน Virtual Machine 3 เครื่องแยกกัน เพื่อจำลองสภาพแวดล้อม Production จริง

### Network Diagram
```text
[Client/Browser]
       │
       ▼ (HTTPS:443)
┌─────────────┐      ┌─────────────┐      ┌───────────────┐
│    VM 1     │      │    VM 2     │      │     VM 3      │
│  (Web Tier) │─────►│  (App Tier) │─────►│  (Data Tier)  │
│    Nginx    │      │   Node.js   │      │   PostgreSQL  │
│  10.0.0.10  │      │  10.0.0.20  │      │   10.0.0.30   │
└─────────────┘      └─────────────┘      └───────────────┘
```
2. Server Configuration
🟢 VM 3: Data Tier (PostgreSQL)
IP: 10.0.0.30

Role: Database Server

Configuration:

Edit /etc/postgresql/14/main/postgresql.conf:

listen_addresses = '*' (Allow remote connections)

Edit /etc/postgresql/14/main/pg_hba.conf:

Add host all all 10.0.0.20/32 md5 (Allow access from App Tier)

Restart Service: sudo systemctl restart postgresql

🟡 VM 2: Application Tier (Node.js)
IP: 10.0.0.20

Role: Backend API

Configuration:

Environment Variables (.env):

DB_HOST=10.0.0.30

PORT=3000

Start Application:

pm2 start server.js --name task-board

🔵 VM 1: Web Tier (Nginx)
IP: 10.0.0.10

Role: Reverse Proxy & SSL Termination

Configuration:

Nginx Config (/etc/nginx/sites-available/taskboard):

proxy_pass http://10.0.0.20:3000; (Forward /api requests to VM 2)

SSL Setup: Self-signed certificate on port 443.

3. How to Verify
Check Database:

From VM 2, test connection: nc -zv 10.0.0.30 5432

Result should be succeeded!

Check API:

From VM 1, test curl: curl http://10.0.0.20:3000/nginx-health

End-to-End Test:

Open Browser: https://taskboard.local (mapped to 10.0.0.10)

Try creating a new task. The data should persist in VM 3.

