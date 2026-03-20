# IT Consultant Portal

A full-stack web application connecting IT Consultants with Companies.
Built with **React.js**, **Flask**, **MongoDB**, and **JWT Authentication**.

---

## Project Structure

```
it-consultant-portal/
├── backend/
│   ├── app/
│   │   ├── __init__.py              # Flask app factory
│   │   ├── models/
│   │   │   └── db.py                # MongoDB connection
│   │   ├── routes/
│   │   │   ├── auth.py              # Register, Login, /me
│   │   │   ├── user_profile.py      # Consultant profile CRUD
│   │   │   ├── company.py           # Company profile CRUD
│   │   │   ├── candidates.py        # Candidate search + detail
│   │   │   ├── interviews.py        # Interview response CRUD
│   │   │   └── offers.py            # Offer letter CRUD
│   ├── run.py                       # Flask entry point
│   ├── seed.py                      # MongoDB sample data seeder
│   ├── requirements.txt
│   └── .env.example
│
├── frontend/
│   ├── public/
│   │   └── index.html
│   ├── src/
│   │   ├── context/
│   │   │   └── AuthContext.jsx      # JWT auth state
│   │   ├── utils/
│   │   │   └── api.js               # Axios instance
│   │   ├── components/
│   │   │   └── Layout.jsx           # Sidebar + navigation
│   │   ├── pages/
│   │   │   ├── Login.jsx
│   │   │   ├── Register.jsx
│   │   │   ├── Dashboard.jsx        # Role-based dashboard
│   │   │   ├── UserProfile.jsx      # Consultant profile form
│   │   │   ├── CompanyProfile.jsx   # Company profile form
│   │   │   ├── CandidateSearch.jsx  # Search + filter candidates
│   │   │   ├── CandidateDetail.jsx  # Full candidate profile
│   │   │   ├── Interviews.jsx       # Interview tracking
│   │   │   ├── SubmitInterview.jsx  # Submit interview response
│   │   │   ├── OfferLetters.jsx     # View offer letters
│   │   │   └── SendOffer.jsx        # Send offer with live preview
│   │   ├── styles/
│   │   │   └── global.css
│   │   ├── App.jsx
│   │   └── index.js
│   └── package.json
│
└── IT_Consultant_Portal.postman_collection.json
```

---

## Prerequisites

- **Python 3.9+**
- **Node.js 18+** and **npm**
- **MongoDB** (local or Atlas)
- **Postman** (for API testing, optional)

---

## Setup Instructions

### 1. Clone the Repository

```bash
git clone <repo-url>
cd it-consultant-portal
```

---

### 2. Backend Setup (Flask)

```bash
cd backend
```

**Create a virtual environment:**
```bash
python -m venv venv

# Windows:
venv\Scripts\activate

# macOS/Linux:
source venv/bin/activate
```

**Install dependencies:**
```bash
pip install -r requirements.txt
```

**Create your environment file:**
```bash
cp .env.example .env
```

Edit `.env`:
```
MONGO_URI=mongodb://localhost:27017/it_consultant_portal
JWT_SECRET_KEY=your-super-secret-key-change-this
FLASK_ENV=development
FLASK_DEBUG=True
```

**Seed the database with sample data:**
```bash
python seed.py
```

**Start the Flask server:**
```bash
python run.py
```

Flask API will be running at: **http://localhost:5000**

Test with: `curl http://localhost:5000/api/health`

---

### 3. Frontend Setup (React)

Open a new terminal:

```bash
cd frontend
npm install
npm start
```

React app will open at: **http://localhost:3000**

---

### 4. Postman API Testing

1. Open Postman
2. Click **Import**
3. Select `IT_Consultant_Portal.postman_collection.json`
4. The collection variable `BASE_URL` is pre-set to `http://localhost:5000/api`
5. Run **Login** first — the test script auto-saves the token to `{{TOKEN}}`

---

## API Routes Reference

### Authentication
| Method | Endpoint | Description |
|--------|----------|-------------|
| POST | /api/auth/register | Register new user or company |
| POST | /api/auth/login | Login and get JWT token |
| GET | /api/auth/me | Get current user info |

### User Profile (Consultant)
| Method | Endpoint | Description |
|--------|----------|-------------|
| GET | /api/profile/ | Get my profile |
| POST | /api/profile/ | Create / update my profile |
| PUT | /api/profile/ | Update my profile |
| GET | /api/profile/:userId | Get any user profile by ID |

### Company
| Method | Endpoint | Description |
|--------|----------|-------------|
| GET | /api/company/ | Get my company profile |
| POST | /api/company/ | Create / update company profile |
| GET | /api/company/:companyId | Get company by ID |

### Candidates (Company only)
| Method | Endpoint | Description |
|--------|----------|-------------|
| GET | /api/candidates/search | Search candidates (query: skills, domain, location, experience) |
| GET | /api/candidates/:userId | View detailed candidate profile |

### Interviews
| Method | Endpoint | Description |
|--------|----------|-------------|
| POST | /api/interviews/ | Submit interview response (company only) |
| GET | /api/interviews/ | Get all my interviews (role-filtered) |
| PUT | /api/interviews/:id | Update interview record (company only) |
| DELETE | /api/interviews/:id | Delete interview record (company only) |

### Offer Letters
| Method | Endpoint | Description |
|--------|----------|-------------|
| POST | /api/offers/ | Send offer letter (company only) |
| GET | /api/offers/ | Get all offers (role-filtered) |
| GET | /api/offers/:id | Get specific offer details |

---

## MongoDB Collections

### users
```json
{
  "_id": "ObjectId",
  "email": "user@example.com",
  "password": "bcrypt_hashed",
  "role": "user | company",
  "created_at": "ISODate"
}
```

### user_profiles
```json
{
  "_id": "ObjectId",
  "user_id": "ObjectId (ref users)",
  "name": "Alice Johnson",
  "email": "alice@example.com",
  "phone": "+1 555 123 4567",
  "domain": "Full Stack Development",
  "experience": 5,
  "location": "New York, USA",
  "skills": ["React", "Node.js", "Python"],
  "educations": [{ "degree": "", "institution": "", "year": "", "grade": "" }],
  "projects": [{ "title": "", "description": "", "tech": "", "link": "" }]
}
```

### companies
```json
{
  "_id": "ObjectId",
  "user_id": "ObjectId (ref users)",
  "company_name": "TechCorp Solutions",
  "email": "hr@techcorp.com",
  "contact": "+1 800 111 2222",
  "domain": "FinTech",
  "experience": "3-5 years",
  "location": "San Francisco, CA",
  "company_type": "Startup | MNC | SME | ...",
  "founded_year": "2015",
  "skills": ["React", "Python", "AWS"]
}
```

### interview_responses
```json
{
  "_id": "ObjectId",
  "user_id": "ObjectId",
  "company_id": "ObjectId",
  "company_name": "TechCorp Solutions",
  "interview_status": "selected | rejected | pending | on-hold",
  "location": "Remote",
  "domain": "Full Stack",
  "interview_date": "2026-04-15",
  "interview_time": "10:30",
  "interview_mode": "Online | In-Person | Hybrid | Phone",
  "round_1_aptitude": 85,
  "round_2_technical": 90,
  "round_3_coding": 88,
  "round_4_managerial": 82,
  "round_5_hr": 95,
  "interview_points": 440,
  "notes": "Excellent candidate",
  "created_at": "ISODate"
}
```

### offer_letters
```json
{
  "_id": "ObjectId",
  "user_id": "ObjectId",
  "company_id": "ObjectId",
  "company_name": "TechCorp Solutions",
  "offer_data": {
    "position": "Senior Full Stack Developer",
    "salary": "$130,000 / year",
    "start_date": "2026-05-01",
    "location": "Remote",
    "employment_type": "Full-time",
    "benefits": "Health Insurance, 401k, PTO",
    "message": "We are thrilled to have you..."
  },
  "status": "sent",
  "created_at": "ISODate"
}
```

---

## Demo Accounts

After running `python seed.py`:

| Role | Email | Password |
|------|-------|----------|
| Consultant | consultant@demo.com | demo1234 |
| Consultant | alice@demo.com | demo1234 |
| Consultant | bob@demo.com | demo1234 |
| Company | company@demo.com | demo1234 |
| Company | techcorp@demo.com | demo1234 |

---

## Sample API Request / Response

### POST /api/auth/login
**Request:**
```json
{
  "email": "consultant@demo.com",
  "password": "demo1234"
}
```
**Response:**
```json
{
  "token": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9...",
  "user": {
    "id": "65f1a2b3c4d5e6f7a8b9c0d1",
    "email": "consultant@demo.com",
    "role": "user",
    "created_at": "2026-03-19T10:00:00"
  }
}
```

### GET /api/candidates/search?skills=React&domain=Full+Stack
**Response:**
```json
{
  "candidates": [
    {
      "_id": "65f1a2b3...",
      "user_id": "65f1a2b3...",
      "name": "John Developer",
      "domain": "Full Stack Development",
      "experience": 5,
      "location": "New York, USA",
      "skills": ["React", "Node.js", "Python", "MongoDB", "AWS"]
    }
  ],
  "count": 1
}
```

---

## Security Notes

1. Change `JWT_SECRET_KEY` in production — use a long random string
2. Set `JWT_ACCESS_TOKEN_EXPIRES` to a `timedelta` (e.g., 24 hours) in production
3. Use HTTPS in production
4. Configure CORS to allow only your frontend domain in production
5. Use MongoDB Atlas with authentication for production databases

---

## Tech Stack

| Layer | Technology |
|-------|------------|
| Frontend | React 18, React Router v6, Axios |
| Backend | Flask 3, Flask-JWT-Extended, Flask-CORS |
| Database | MongoDB, PyMongo |
| Auth | JWT (JSON Web Tokens), bcrypt |
| API Testing | Postman |
| Styling | Custom CSS with CSS Variables |

---

## Changelog — v2 Additions

### Backend
| File | What's new |
|---|---|
| `app/routes/stats.py` | `/api/stats/` — role-aware analytics: selection rate, round averages, mode/domain breakdowns |
| `app/middleware/helpers.py` | `role_required` decorator, `paginate()`, `validate_required()` |
| `manage.py` | `indexes` / `stats` / `reset` CLI commands |
| `tests/test_stats.py` | Stats, edge-case, pagination, and health tests |
| `backend/Dockerfile` | Docker support |

### Frontend
| File | What's new |
|---|---|
| `pages/Analytics.jsx` | Full analytics page — donut charts, bar charts, selection rate ring |
| `pages/NotFound.jsx` | 404 page |
| `components/StatCard.jsx` | Reusable coloured metric tile (accent/success/danger/warning/purple) |
| `components/ProfileCompleteness.jsx` | SVG ring + checklist showing profile fill % |
| `components/ConfirmModal.jsx` | Accessible modal replacing `window.confirm()` |
| `components/Pagination.jsx` | Smart page controls with ellipsis |
| `components/Toast.jsx` | Slide-in toast notification system |
| `components/ErrorBoundary.jsx` | React error boundary with recovery button |
| `utils/hooks.js` | `useFetch` and `useSubmit` custom hooks |
| `utils/helpers.js` | `formatDate`, `formatTime`, `csvToArray`, `scoreColor`, `initials`, validators |
| `pages/Dashboard.jsx` | Upgraded with StatCard, ProfileCompleteness, interview table |
| `pages/Interviews.jsx` | Filter tabs, ConfirmModal delete, score progress bar |

### DevOps
| File | Purpose |
|---|---|
| `docker-compose.yml` | One-command full stack: MongoDB + Flask + React |
| `backend/Dockerfile` | Flask container |
| `frontend/Dockerfile` | React dev container |
| `.gitignore` | Ignores venv, node_modules, .env, __pycache__ |

---

## Docker Quick Start

```bash
# Start everything with one command
docker-compose up --build

# Seed the database (run once after first start)
docker exec itp_backend python seed.py

# Stop
docker-compose down
```

---

## Running Tests

```bash
cd backend
source venv/bin/activate
pip install pytest pytest-cov

# Run all tests
pytest tests/ -v

# With coverage report
pytest tests/ -v --cov=app --cov-report=term-missing

# Run a specific test class
pytest tests/test_api.py::TestAuth -v
pytest tests/test_stats.py::TestStats -v
```

---

## New API Endpoint

| Method | Endpoint | Description |
|--------|----------|-------------|
| GET | /api/stats/ | Analytics for current user (role-aware) |

### GET /api/stats/ — Consultant response example
```json
{
  "role": "user",
  "summary": {
    "total_interviews": 3,
    "selected": 2,
    "rejected": 1,
    "pending": 0,
    "offers_received": 1,
    "avg_interview_score": 432.0,
    "selection_rate": 66.7
  },
  "by_mode": { "Online": 2, "In-Person": 1 },
  "by_domain": { "Full Stack": 2, "Backend": 1 }
}
```

### GET /api/stats/ — Company response example
```json
{
  "role": "company",
  "summary": {
    "total_interviews": 12,
    "selected": 5,
    "rejected": 6,
    "pending": 1,
    "offers_sent": 4,
    "selection_rate": 41.7
  },
  "round_averages": {
    "round_1_aptitude": 76.4,
    "round_2_technical": 71.2,
    "round_3_coding": 68.8,
    "round_4_managerial": 74.1,
    "round_5_hr": 82.5
  },
  "by_mode": { "Online": 8, "In-Person": 3, "Hybrid": 1 }
}
```
