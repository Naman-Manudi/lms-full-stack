# 🎓 Edunova LMS — AI-Powered Learning Management System

<div align="center">

![React](https://img.shields.io/badge/React-18.3-61DAFB?style=for-the-badge&logo=react&logoColor=white)
![Node.js](https://img.shields.io/badge/Node.js-Express-339933?style=for-the-badge&logo=node.js&logoColor=white)
![MongoDB](https://img.shields.io/badge/MongoDB-Mongoose-47A248?style=for-the-badge&logo=mongodb&logoColor=white)
![Gemini](https://img.shields.io/badge/Google-Gemini_AI-4285F4?style=for-the-badge&logo=google&logoColor=white)
![Stripe](https://img.shields.io/badge/Stripe-Payments-635BFF?style=for-the-badge&logo=stripe&logoColor=white)
![Clerk](https://img.shields.io/badge/Clerk-Auth-6C47FF?style=for-the-badge&logo=clerk&logoColor=white)

**A full-stack, AI-enhanced Learning Management System bridging the gap between educators and students with intelligent content generation, predictive analytics, and collaborative learning tools.**

[🌐 Live Demo](https://lms-full-stack-olive-five.vercel.app/) · [📖 Architecture Docs](#-architecture-overview) · [🚀 Getting Started](#-getting-started)

</div>

---

## 📋 Table of Contents

- [About the Project](#-about-the-project)
- [Features](#-features)
- [Tech Stack](#-tech-stack)
- [Architecture Overview](#-architecture-overview)
- [Project Structure](#-project-structure)
- [Getting Started](#-getting-started)
- [Environment Variables](#-environment-variables)
- [API Endpoints](#-api-endpoints)
- [AI Pipelines](#-ai-pipelines)
- [Screenshots](#-screenshots)
- [Contributing](#-contributing)

---

## 📖 About the Project

Edunova LMS is a **dual-portal** platform designed for:

- **Educators** — Create courses, generate AI-powered quizzes from documents, build visual mindmaps, monitor at-risk students with predictive analytics, and auto-generate balanced study teams.
- **Students** — Enroll in courses via Stripe payments, watch video lectures, take timed quizzes, view AI-generated knowledge diagrams, track progress, collaborate in team chats, and explore AI-powered career roadmaps.

### What Makes It Different?

| Traditional LMS | Edunova LMS |
|---|---|
| Manual quiz creation | 🤖 AI generates quizzes from uploaded PDFs |
| Static content | 🧠 AI generates interactive mindmaps & flowcharts |
| Discover struggling students after they fail | 📊 Predictive analytics flags at-risk students early |
| No collaboration tools | 👥 Auto-generated balanced teams with built-in chat |
| Generic career advice | 🎯 Personalized AI career gap analysis based on actual performance |

---

## ✨ Features

### 🎓 Educator Portal

| Feature | Description |
|---|---|
| **Course Management** | Create, edit, and publish courses with chapters, lectures, and video content |
| **AI Quiz Generation** | Upload a PDF/document → AI generates standalone MCQ quizzes with 60/40 focus-topic enforcement |
| **AI Mindmap Generation** | Enter a topic → AI generates interactive node-edge diagrams with retry/repair pipeline |
| **Predictive Analytics** | Weighted risk scoring (Login 45%, Quiz 30%, Engagement 25%) identifies struggling students |
| **Email Notifications** | One-click email alerts to at-risk students with specific risk reasons |
| **Team Generation** | Balanced Snake Draft algorithm creates teams from quiz scores |
| **Dashboard** | Total earnings, enrolled students, and course statistics at a glance |

### 🧑‍🎓 Student Portal

| Feature | Description |
|---|---|
| **Course Enrollment** | Browse, search, and purchase courses via Stripe Checkout |
| **Video Player** | Stream video lectures with progress tracking per lecture |
| **Timed Quizzes** | Take quizzes with optional time limits and instant scoring |
| **AI Mindmaps** | View interactive diagrams (React Flow) and tree visualizations (D3) |
| **Team Chat** | Real-time messaging within auto-assigned study groups |
| **Career Dashboard** | AI analyzes your actual performance data and generates personalized career roadmaps |
| **Leaderboard** | Global XP ranking across all students |
| **Gamification** | Earn XP and tokens for quiz performance, with perfect score bonuses |

---

## 🛠 Tech Stack

### Frontend
| Technology | Purpose |
|---|---|
| **React 18** + **Vite** | SPA framework with lightning-fast HMR |
| **Tailwind CSS** | Utility-first styling |
| **React Router DOM v7** | Client-side routing with nested layouts |
| **@xyflow/react (React Flow)** | Interactive node-edge diagram rendering |
| **react-d3-tree** | Hierarchical tree visualization |
| **dagre** | Graph auto-layout algorithm |
| **Axios** | HTTP client with Bearer token auth |
| **@clerk/clerk-react** | Authentication UI + hooks |

### Backend
| Technology | Purpose |
|---|---|
| **Node.js** + **Express** | REST API server |
| **MongoDB** + **Mongoose** | NoSQL database with schema validation |
| **Google Gemini AI** | 3 AI pipelines: mindmaps, quizzes, career analysis |
| **Stripe** | PCI-compliant payment processing |
| **Clerk** + **Svix** | JWT auth + webhook signature verification |
| **Zod** | Runtime schema validation for AI outputs |
| **Cloudinary** | CDN-backed image storage |
| **Nodemailer** | Email notifications for at-risk students |

---

## 🏗 Architecture Overview

```
┌─────────────────────────────────────────────────────────────┐
│                    CLIENT (React + Vite)                     │
│  ClerkProvider → AppContext → React Router → Pages/Components│
│                        │                                     │
│              Axios + Bearer JWT Token                        │
└──────────────────────────┬──────────────────────────────────┘
                           │
                           ▼
┌─────────────────────────────────────────────────────────────┐
│                 SERVER (Node.js + Express)                   │
│                                                             │
│  ┌─ CORS ─┐  ┌─ Webhooks ─┐  ┌─ express.json ─┐           │
│  │Whitelist│→ │Clerk/Stripe│→ │  Body Parser   │           │
│  └────────┘  └────────────┘  └────────────────┘           │
│       │                                                     │
│       ▼                                                     │
│  clerkMiddleware() → Routes → [protectEducator] → Controllers│
│                                                             │
│  Controllers ──→ Mongoose Models ──→ MongoDB                │
│       │                                                     │
│       ├──→ Google Gemini AI (Mindmaps, Quizzes, Career)     │
│       ├──→ Stripe API (Checkout Sessions)                   │
│       ├──→ Cloudinary (Image Upload)                        │
│       └──→ Nodemailer (Email Alerts)                        │
└─────────────────────────────────────────────────────────────┘
```

### Key Design Decisions

- **Webhooks before `express.json()`** — Stripe requires raw body for HMAC signature verification
- **Clerk user ID as MongoDB `_id`** — Natural foreign key, no mapping table needed
- **Embedded subdocuments** for Course content — Single `findById()` returns entire course structure, zero JOINs
- **3-attempt AI retry/repair loop** with model fallback — Handles non-deterministic LLM outputs
- **7-stage post-processing pipeline** — Guarantees structurally valid mindmaps despite AI variability

---

## 📁 Project Structure

```
lms-full-stack/
├── client/                          # React Frontend (Vite)
│   ├── src/
│   │   ├── main.jsx                 # Entry: ClerkProvider → AppContext → App
│   │   ├── App.jsx                  # Route definitions (Student & Educator)
│   │   ├── context/
│   │   │   └── AppContext.jsx       # Global state: user, courses, auth token
│   │   ├── pages/
│   │   │   ├── student/             # Home, CourseDetails, Player, QuizPlayer,
│   │   │   │                        # CareerDashboard, Leaderboard, TeamChat, etc.
│   │   │   └── educator/            # Dashboard, AddCourse, ManageQuiz,
│   │   │                            # ManageMindMap, GroupGenerator, etc.
│   │   └── components/
│   │       ├── student/             # Navbar, Footer, CourseCard, Loading
│   │       ├── educator/            # Sidebar, PredictiveAnalytics
│   │       └── mindmap/             # React Flow custom nodes & edges
│   └── package.json
│
├── server/                          # Node.js + Express Backend
│   ├── server.js                    # Entry: DB, CORS, middleware, routes
│   ├── configs/                     # MongoDB, Cloudinary, Multer configs
│   ├── middlewares/
│   │   └── authMiddleware.js        # protectEducator (live Clerk API check)
│   ├── models/                      # 9 Mongoose schemas
│   │   ├── User.js                  # _id = Clerk ID, gamification, lastLogin
│   │   ├── Course.js                # Nested chapters → lectures (embedded)
│   │   ├── Purchase.js              # Status: pending → completed/failed
│   │   ├── Quiz.js                  # Questions with correctAnswer index
│   │   ├── QuizResult.js            # Score tracking per student per quiz
│   │   ├── MindMap.js               # Stores React Flow JSON (nodes + edges)
│   │   ├── CourseProgress.js        # Lecture completion tracking
│   │   ├── StudyGroup.js            # Teams with batch system
│   │   └── Message.js               # Chat messages (compound index)
│   ├── controllers/                 # 10 controller files
│   │   ├── webhooks.js              # Clerk & Stripe webhook handlers
│   │   ├── mindmapController.js     # AI diagram CRUD
│   │   ├── quizController.js        # AI quiz generation + gamification
│   │   ├── analyticsController.js   # At-risk scoring engine
│   │   ├── careerController.js      # AI career gap analysis
│   │   ├── groupController.js       # Snake draft team generation
│   │   ├── chatController.js        # Team chat (REST)
│   │   ├── userController.js        # Enrollment, progress, leaderboard
│   │   ├── educatorController.js    # Course CRUD, dashboard
│   │   └── courseController.js      # Public course listing
│   ├── services/
│   │   └── mindmap.service.js       # AI retry/repair loop + post-processing
│   ├── prompts/
│   │   └── mindmap.prompt.js        # Gemini prompt templates (14 rules)
│   ├── utils/
│   │   └── mindmapSchema.js         # Zod schema for AI output validation
│   └── package.json
│
└── README.md
```

---

## 🚀 Getting Started

### Prerequisites

- **Node.js** v18+
- **MongoDB** (local or [MongoDB Atlas](https://www.mongodb.com/atlas))
- API keys for: [Clerk](https://clerk.com), [Stripe](https://stripe.com), [Google Gemini](https://ai.google.dev), [Cloudinary](https://cloudinary.com)

### Installation

**1. Clone the repository**
```bash
git clone https://github.com/yourusername/lms-full-stack.git
cd lms-full-stack
```

**2. Install server dependencies**
```bash
cd server
npm install
```

**3. Install client dependencies**
```bash
cd ../client
npm install
```

**4. Configure environment variables** (see [Environment Variables](#-environment-variables))

**5. Run the development servers**

```bash
# Terminal 1 — Backend
cd server
npm run server

# Terminal 2 — Frontend
cd client
npm run dev
```

The frontend runs on `http://localhost:5173` and the backend on `http://localhost:5000`.

---

## 🔐 Environment Variables

### Server (`server/.env`)

```env
# Database
MONGODB_URI=mongodb+srv://username:password@cluster.mongodb.net

# Authentication (Clerk)
CLERK_WEBHOOK_SECRET=whsec_xxxxx
CLERK_SECRET_KEY=sk_xxxxx

# Payments (Stripe)
STRIPE_SECRET_KEY=sk_xxxxx
STRIPE_WEBHOOK_SECRET=whsec_xxxxx

# AI (Google Gemini)
GEMINI_API_KEY=AIzaSyxxxxx
GEMINI_API_KEY_CAREER=AIzaSyxxxxx

# Media Storage (Cloudinary)
CLOUDINARY_NAME=xxxxx
CLOUDINARY_API_KEY=xxxxx
CLOUDINARY_SECRET_KEY=xxxxx

# Email Notifications
EMAIL_USER=your-email@gmail.com
EMAIL_PASS=your-app-specific-password

# General
CURRENCY=USD
PORT=5000
```

### Client (`client/.env`)

```env
VITE_BACKEND_URL=http://localhost:5000
VITE_CLERK_PUBLISHABLE_KEY=pk_xxxxx
VITE_CURRENCY=$
```

---

## 📡 API Endpoints

### Authentication & Users
| Method | Endpoint | Description |
|---|---|---|
| POST | `/clerk` | Clerk webhook (user sync) |
| POST | `/stripe` | Stripe webhook (payment events) |
| GET | `/api/user/data` | Get authenticated user data |
| POST | `/api/user/purchase` | Initiate course purchase |
| GET | `/api/user/enrolled-courses` | Get user's enrolled courses |
| POST | `/api/user/update-course-progress` | Mark lecture as completed |
| POST | `/api/user/add-rating` | Rate a course (1-5) |
| GET | `/api/user/leaderboard` | Get top 10 users by XP |

### Educator
| Method | Endpoint | Description |
|---|---|---|
| POST | `/api/educator/update-role` | Upgrade user to educator role |
| POST | `/api/educator/add-course` | Create a new course (multipart) |
| POST | `/api/educator/update-course` | Update existing course |
| GET | `/api/educator/courses` | Get educator's courses |
| GET | `/api/educator/dashboard` | Dashboard stats (earnings, students) |
| DELETE | `/api/educator/delete-course/:id` | Delete a course |

### Courses
| Method | Endpoint | Description |
|---|---|---|
| GET | `/api/course/all` | List all published courses |
| GET | `/api/course/:id` | Get course details (URLs stripped for non-preview) |

### AI — Quizzes
| Method | Endpoint | Description |
|---|---|---|
| POST | `/api/quiz/generate` | Generate quiz from document (AI) |
| POST | `/api/quiz/save` | Save/update quiz |
| POST | `/api/quiz/submit` | Submit quiz answers + earn XP |
| GET | `/api/quiz/all/:courseId` | Get all quizzes for a course |
| GET | `/api/quiz/:quizId` | Get single quiz with attempt data |

### AI — Mindmaps
| Method | Endpoint | Description |
|---|---|---|
| POST | `/api/mindmap/generate` | Generate mindmap from topic (AI) |
| POST | `/api/mindmap/save` | Save diagram to course |
| GET | `/api/mindmap/:courseId` | Get all diagrams for a course |
| DELETE | `/api/mindmap/:mapId` | Delete a diagram |

### AI — Career Analysis
| Method | Endpoint | Description |
|---|---|---|
| POST | `/api/career/analyze` | Generate career gap analysis (AI) |

### Analytics
| Method | Endpoint | Description |
|---|---|---|
| GET | `/api/analytics/at-risk` | Get at-risk students (educator only) |
| POST | `/api/analytics/notify` | Send email notification to student |

### Teams & Chat
| Method | Endpoint | Description |
|---|---|---|
| POST | `/api/group/create` | Generate balanced teams (Snake Draft) |
| GET | `/api/group/batches/:quizId` | Get saved team batches |
| GET | `/api/group/batch/:batchId` | Get teams in a batch |
| GET | `/api/group/student/:courseId` | Get student's teams |
| GET | `/api/chat/:teamId` | Get chat history (last 100 messages) |
| POST | `/api/chat/:teamId` | Send a chat message |

---

## 🤖 AI Pipelines

### 1. Mindmap Generation Pipeline

The most architecturally complex feature — a **3-attempt retry/repair loop** with a **7-stage post-processing pipeline**:

```
Input Topic → Cache Check → Build Prompt (14 rules) → 
Call Gemini (40s timeout) → Parse JSON → Zod Validation →
  ├── Pass → Post-Processing Pipeline:
  │          1. Assert single root
  │          2. Deduplicate nodes
  │          3. Enforce parent edges
  │          4. Prune orphans (BFS)
  │          5. Cap depth & breadth
  │          6. Assign stable IDs
  │          7. Compute metadata
  │          → Cache & Return
  ├── Zod Fail → Send repair prompt with errors → Retry
  ├── 503 Error → Switch to fallback model → Retry
  └── Max retries → Return error
```

### 2. Quiz Generation Pipeline

```
Upload PDF → Base64 encode → Send to Gemini with:
  - Standalone question rules (students don't see the PDF)
  - 60/40 focus-topic split (if teacher notes provided)
  - Strict JSON output format
→ Parse response → Return quiz data → Cleanup temp file
```

### 3. Career Gap Analysis Pipeline

```
Fetch student data (courses, quizzes, progress) →
Build rich performance profile (per-course scores, strongest/weakest) →
Feed real student data into Gemini prompt →
Return: readiness score, strengths, missing skills,
        3 career paths, 4-phase roadmap, personalized advice
```

---

## 🤝 Contributing

Contributions are welcome! Please follow these steps:

1. Fork the repository
2. Create your feature branch (`git checkout -b feature/amazing-feature`)
3. Commit your changes (`git commit -m 'Add amazing feature'`)
4. Push to the branch (`git push origin feature/amazing-feature`)
5. Open a Pull Request

---

## 📄 License

This project is for educational purposes.

---

<div align="center">

**Built with ❤️ using React, Node.js, MongoDB, and Google Gemini AI**

[🌐 Live Demo](https://lms-full-stack-olive-five.vercel.app/)

</div>
