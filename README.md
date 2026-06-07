# 📦 StockFlow — Inventory & Order Management System

A full-stack Inventory and Order Management System built with FastAPI, React, and PostgreSQL.

## 🔗 Live Links
- **Frontend:** https://inventory-management-khaki-rho.vercel.app
- **Backend API:** https://inventory-backend-jfhc.onrender.com
- **API Docs:** https://inventory-backend-jfhc.onrender.com/docs
- **Docker Hub:** https://hub.docker.com/r/priyankavadithya/inventory-backend

## 🏗️ Tech Stack
- **Backend:** FastAPI, Python, SQLAlchemy
- **Frontend:** React, Vite
- **Database:** PostgreSQL
- **Container:** Docker, Docker Compose
- **Deployment:** Render (backend), Vercel (frontend)

## ✅ Features
- Products CRUD with unique SKU enforcement
- Customers CRUD with unique email enforcement
- Orders with automatic stock deduction
- Insufficient stock validation
- Low stock alerts
- Dashboard with live stats

## 🚀 Quick Start
```bash
git clone https://github.com/vadithyapriyanka/inventory-management.git
cd inventory-management
docker-compose up --build
```

## 📋 API Endpoints
- `GET/POST /api/products/`
- `GET/POST /api/customers/`
- `GET/POST /api/orders/`
