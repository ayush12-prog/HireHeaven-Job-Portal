# 🚀 HireHeaven - Job Portal Application

A modern, full-stack Job Portal application built with Microservices Architecture. The platform enables job seekers to find opportunities and employers to post and manage job listings.

![Job Portal](https://img.shields.io/badge/Job-Portal-Microservices-blue)
![License](https://img.shields.io/badge/License-MIT-green)
![Docker](https://img.shields.io/badge/Docker-Ready-blue)

---

## 🏗️ Architecture Overview

```
mermaid
graph TB
    subgraph "Client Layer"
        F[Frontend<br/>Next.js]
    end

    subgraph "API Gateway / Load Balancer"
        NG[Nginx<br/>Reverse Proxy]
    end

    subgraph "Microservices Layer"
        AS[Auth Service<br/>:5000]
        JS[Job Service<br/>:5001]
        US[User Service<br/>:5002]
        PS[Payment Service<br/>:5003]
        UT[Utils Service<br/>:5004]
    end

    subgraph "Data Layer"
        DB[(PostgreSQL<br/>:5432)]
        RC[(Redis Cache<br/>:6379)]
        KB[Kafka<br/>:9092]
    end

    F --> NG
    NG --> AS
    NG --> JS
    NG --> US
    NG --> PS
    NG --> UT

    AS --> DB
    JS --> DB
    US --> DB
    UT --> DB

    AS --> RC
    AS --> KB
    JS --> KB
    US --> KB
    UT --> KB
```

---

## 🧩 System Architecture

```
┌─────────────────────────────────────────────────────────────────────────┐
│                           HIREHEAVEN JOB PORTAL                         │
├─────────────────────────────────────────────────────────────────────────┤
│                                                                          │
│  ┌──────────────────┐     ┌──────────────────┐     ┌────────────────┐  │
│  │                  │     │                  │     │                │  │
│  │   👤 Job Seeker  │     │  🏢  Company    │     │   👑 Admin     │  │
│  │                  │     │                  │     │                │  │
│  └────────┬─────────┘     └────────┬─────────┘     └───────┬────────┘  │
│           │                        │                      │            │
│           └────────────────────────┼──────────────────────┘            │
│                                    │                                     │
│                                    ▼                                     │
│                    ┌───────────────────────────────┐                     │
│                    │         FRONTEND              │                     │
│                    │     (Next.js 16 + React)     │                     │
│                    │         Port: 3000           │                     │
│                    └─────────────┬─────────────────┘                     │
│                                  │                                       │
│                                  ▼                                       │
│                    ┌───────────────────────────────┐                     │
│                    │      AUTHENTICATION          │                     │
│                    │     (JWT + Redis Session)    │                     │
│                    └─────────────┬─────────────────┘                     │
│                                  │                                       │
│           ┌──────────────────────┼──────────────────────┐               │
│           │                      │                      │               │
│           ▼                      ▼                      ▼               │
│  ┌─────────────┐       ┌─────────────┐       ┌─────────────┐          │
│  │ Auth Service │       │ Job Service  │       │ User Service│          │
│  │   Port 5000  │       │  Port 5001   │       │  Port 5002  │          │
│  └──────┬──────┘       └──────┬──────┘       └──────┬──────┘          │
│         │                     │                     │                  │
│         └─────────────────────┼─────────────────────┘                  │
│                               │                                         │
│                    ┌──────────┴──────────┐                              │
│                    │   PAYMENT SERVICE   │                              │
│                    │     Port 5003       │                              │
│                    └──────────┬──────────┘                              │
│                               │                                         │
│         ┌─────────────────────┼─────────────────────┐                  │
│         │                     │                     │                  │
│         ▼                     ▼                     ▼                  │
│  ┌─────────────┐     ┌─────────────┐     ┌─────────────┐              │
│  │ PostgreSQL   │     │    Redis    │     │    Kafka    │              │
│  │   Database   │     │    Cache    │     │   Message   │              │
│  │   Port 5432  │     │   Port 6379 │     │    Broker   │              │
│  └─────────────┘     └─────────────┘     └─────────────┘              │
│                                                                          │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## ✨ Features

### For Job Seekers 👤
- 🔐 Secure Authentication (Register, Login, Forgot Password, Reset Password)
- 📄 Profile Management with Resume Upload
- 🔍 Browse and Search Jobs
- 💼 Apply to Jobs
- 📊 Track Applied Jobs
- 🛒 Subscribe to Premium Plans
- 🖥️ Resume Analyzer

### For Companies 🏢
- 🏢 Company Profile Management
- 📋 Post New Jobs
- ✏️ Edit and Manage Job Listings
- View Applicant Profiles
- 🔍 Search Candidates

### For Admins 👑
- 👥 User Management
- 📊 Platform Analytics
- ⚙️ System Configuration

### Core Features 🚀
- ⚡ Microservices Architecture
- 📱 Responsive Design (Mobile-first)
- 🌙 Dark/Light Theme
- 🖼️ Image & Resume Upload (Cloudinary)
- 💳 Payment Integration (Razorpay)
- 🔔 Real-time Notifications (Kafka)
- 📬 Email Notifications
- 🗄️ Redis Caching
- 📨 Async Processing with Kafka

---

## 🛠️ Tech Stack

### Frontend
| Technology | Version | Purpose |
|------------|---------|---------|
| Next.js | 16 | React Framework |
| React | 19 | UI Library |
| Tailwind CSS | 4 | Styling |
| TypeScript | 5 | Type Safety |
| Radix UI | Latest | UI Components |
| Lucide React | Latest | Icons |
| Axios | Latest | HTTP Client |
| React Hot Toast | Latest | Notifications |

### Backend (Microservices)
| Service | Technology | Purpose |
|---------|------------|---------|
| Auth Service | Express.js + TypeScript | Authentication & Authorization |
| Job Service | Express.js + TypeScript | Job Management |
| User Service | Express.js + TypeScript | User Profile Management |
| Payment Service | Express.js + TypeScript | Payment Processing |
| Utils Service | Express.js + TypeScript | File Upload & Utilities |

### Database & Infrastructure
| Technology | Purpose |
|------------|---------|
| PostgreSQL | Primary Database |
| Redis | Session Cache & Caching |
| Kafka | Message Queue & Event Streaming |
| Docker | Containerization |
| Cloudinary | File Storage |

---

## 📋 Prerequisites

Before running the application, ensure you have:

- ✅ **Node.js** (v18+)
- ✅ **Docker** & **Docker Compose**
- ✅ **PostgreSQL** (optional, can use Docker)
- ✅ **Redis** (optional, can use Docker)
- ✅ **Git**
- ✅ **Cloudinary Account** (for file uploads)
- ✅ **Razorpay Account** (for payments)

---

## 🚀 Quick Start

### 1. Clone the Repository

```
bash
git clone https://github.com/ayush12-prog/HireHeaven-Job-Portal.git
cd HireHeaven-Job-Portal
```

### 2. Configure Environment Variables

Create a `.env` file in each service directory or use the provided docker-compose setup:

```
env
# Database
DB_USER=postgres
DB_PASSWORD=postgres
DB_NAME=job_portal

# JWT
JWT_SECRET=your_super_secret_jwt_key

# Redis
REDIS_URL=redis://redis:6379

# Kafka
KAFKA_BROKERS=kafka:29092

# Cloudinary
CLOUDINARY_CLOUD_NAME=your_cloud_name
CLOUDINARY_API_KEY=your_api_key
CLOUDINARY_API_SECRET=your_api_secret

# Razorpay
RAZORPAY_KEY=your_razorpay_key
RAZORPAY_SECRET=your_razorpay_secret
```

### 3. Run with Docker Compose

```
bash
# Start all services
docker-compose up -d

# View logs
docker-compose logs -f

# Stop all services
docker-compose down
```

### 4. Access the Application

| Service | URL |
|---------|-----|
| Frontend | http://localhost:3000 |
| Auth Service | http://localhost:5000 |
| Job Service | http://localhost:5001 |
| User Service | http://localhost:5002 |
| Payment Service | http://localhost:5003 |
| Utils Service | http://localhost:5004 |
| PostgreSQL | localhost:5432 |
| Redis | localhost:6379 |
| Kafka | localhost:9092 |

---

## 📁 Project Structure

```
HireHeaven-Job-Portal/
├── docker-compose.yml          # Docker orchestration
├── .gitignore                  # Git ignore rules
│
├── frontend/                   # Next.js Frontend Application
│   ├── src/
│   │   ├── app/               # Next.js App Router
│   │   │   ├── (auth)/        # Authentication pages
│   │   │   │   ├── login/
│   │   │   │   ├── register/
│   │   │   │   ├── forgot/
│   │   │   │   └── reset/
│   │   │   ├── account/      # User account pages
│   │   │   ├── jobs/         # Job listing pages
│   │   │   ├── company/      # Company pages
│   │   │   ├── payment/      # Payment pages
│   │   │   ├── subscribe/    # Subscription pages
│   │   │   └── about/        # About page
│   │   ├── components/       # Reusable components
│   │   │   └── ui/           # UI components (Radix)
│   │   ├── context/          # React contexts
│   │   └── lib/              # Utilities
│   ├── public/               # Static assets
│   └── package.json
│
├── auth-service/              # Authentication Microservice
│   ├── src/
│   │   ├── controllers/      # Request handlers
│   │   ├── middleware/       # Express middleware
│   │   ├── routes/           # API routes
│   │   └── utils/            # Utilities
│   └── package.json
│
├── job-service/               # Job Management Microservice
│   ├── src/
│   │   ├── controllers/
│   │   ├── middlewares/
│   │   ├── routes/
│   │   └── utils/
│   └── package.json
│
├── user-service/              # User Management Microservice
│   ├── src/
│   │   ├── controllers/
│   │   ├── middlewares/
│   │   ├── routes/
│   │   └── utils/
│   └── package.json
│
├── payment-service/           # Payment Processing Microservice
│   ├── src/
│   │   ├── controllers/
│   │   ├── middlewares/
│   │   ├── routes/
│   │   └── utils/
│   └── package.json
│
└── utils-service/             # Utilities Microservice (File Upload)
    ├── src/
    │   ├── consumer.ts       # Kafka consumer
    │   ├── index.ts
    │   └── routes.ts
    └── package.json
```

---

## 🔌 API Endpoints

### Auth Service (Port 5000)

| Method | Endpoint | Description |
|--------|----------|-------------|
| POST | `/api/auth/register` | Register new user |
| POST | `/api/auth/login` | User login |
| POST | `/api/auth/forgot` | Forgot password |
| POST | `/api/auth/reset/:token` | Reset password |
| GET | `/api/auth/me` | Get current user |
| POST | `/api/auth/logout` | User logout |

### Job Service (Port 5001)

| Method | Endpoint | Description |
|--------|----------|-------------|
| GET | `/api/jobs` | Get all jobs |
| GET | `/api/jobs/:id` | Get job by ID |
| POST | `/api/jobs` | Create new job |
| PUT | `/api/jobs/:id` | Update job |
| DELETE | `/api/jobs/:id` | Delete job |
| POST | `/api/jobs/:id/apply` | Apply to job |

### User Service (Port 5002)

| Method | Endpoint | Description |
|--------|----------|-------------|
| GET | `/api/users/profile` | Get user profile |
| PUT | `/api/users/profile` | Update profile |
| POST | `/api/users/resume` | Upload resume |
| GET | `/api/users/applications` | Get applications |

### Payment Service (Port 5003)

| Method | Endpoint | Description |
|--------|----------|-------------|
| POST | `/api/payment/create-order` | Create payment order |
| POST | `/api/payment/verify` | Verify payment |
| GET | `/api/payment/plans` | Get subscription plans |

### Utils Service (Port 5004)

| Method | Endpoint | Description |
|--------|----------|-------------|
| POST | `/api/upload` | Upload file |
| DELETE | `/api/upload/:id` | Delete file |

---

## 🐳 Docker Services

```
yaml
Services:
  postgres      # PostgreSQL Database (Port 5432)
  redis        # Redis Cache (Port 6379)
  kafka        # Kafka Message Broker (Port 9092)
  zookeeper    # Zookeeper for Kafka (Port 2181)
  auth-service # Authentication Service (Port 5000)
  job-service  # Job Management Service (Port 5001)
  user-service # User Management Service (Port 5002)
  payment-service  # Payment Service (Port 5003)
  utils-service    # Utils Service (Port 5004)
  frontend     # Next.js Frontend (Port 3000)
```

---

## 🔧 Development

### Running Services Individually

```
bash
# Frontend
cd frontend
npm install
npm run dev

# Auth Service
cd auth-service
npm install
npm run dev

# Job Service
cd job-service
npm install
npm run dev

# User Service
cd user-service
npm install
npm run dev

# Payment Service
cd payment-service
npm install
npm run dev

# Utils Service
cd utils-service
npm install
npm run dev
```

---

## 📝 License

This project is licensed under the MIT License.

---

## 👨‍💻 Author

- **Ayush Verma** - [ayush12-prog](https://github.com/ayush12-prog)

---

## 🙏 Acknowledgments

- [Next.js](https://nextjs.org/)
- [Express.js](https://expressjs.com/)
- [PostgreSQL](https://www.postgresql.org/)
- [Redis](https://redis.io/)
- [Apache Kafka](https://kafka.apache.org/)
- [Docker](https://www.docker.com/)
- [Radix UI](https://www.radix-ui.com/)

---

<div align="center">
  <h3>⭐ Star this repository if you found it helpful!</h3>
  <p>Made with ❤️ by Ayush Verma</p>
</div>
