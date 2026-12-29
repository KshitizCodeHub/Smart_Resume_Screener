# 📘 Complete Project Documentation

## Smart Resume Screener - Technical Deep Dive

**Version:** 1.0.0  
**Last Updated:** October 15, 2025  
**Author:** [Your Name]  
**License:** MIT

---

## 📑 Table of Contents

1. [Project Overview](#project-overview)
2. [System Architecture](#system-architecture)
3. [Technology Stack Deep Dive](#technology-stack-deep-dive)
4. [Database Schema](#database-schema)
5. [API Documentation](#api-documentation)
6. [Frontend Architecture](#frontend-architecture)
7. [Backend Services](#backend-services)
8. [AI/LLM Integration](#aillm-integration)
9. [Document Processing](#document-processing)
10. [File Structure](#file-structure)
11. [Configuration](#configuration)
12. [Dependencies Explained](#dependencies-explained)

---

## 🎯 Project Overview

### What is Smart Resume Screener?

Smart Resume Screener is an AI-powered recruitment automation platform that leverages Large Language Models (LLMs) to intelligently match job candidates with job descriptions.

### Key Features

1. **Multi-Format Resume Parsing**: PDF & DOCX support
2. **Intelligent Text Extraction**: Email, phone, skills, experience
3. **AI-Powered Matching**: Google Gemini 1.5 Pro integration
4. **Interactive Analytics**: Real-time data visualization
5. **Modern UI**: Dark/light theme, responsive design

### Business Value

- **Time Savings**: 90% reduction in screening time
- **Consistency**: Eliminate human bias
- **Scalability**: Handle hundreds of applications
- **Insights**: Data-driven decisions
- **Quality**: Find best-fit candidates faster

---

## 🏗️ System Architecture

### High-Level Architecture Diagram

```
┌─────────────────────────────────────────────────────────────┐
│                        Client Layer                          │
│  Browser (HTML5 + CSS3 + JavaScript + Chart.js)            │
└──────────────────────┬───────────────────────────────────────┘
                       │ HTTPS/REST API
                       ▼
┌─────────────────────────────────────────────────────────────┐
│                    Application Layer                         │
│  FastAPI (Python 3.12) + Services                           │
│  - Document Parser  - Text Extractor                        │
│  - Matcher Service  - LLM Service                           │
└──────────────────────┬───────────────────────────────────────┘
                       │ Motor (Async)
                       ▼
┌─────────────────────────────────────────────────────────────┐
│                      Data Layer                              │
│  MongoDB 8.0+ (resumes, jobs, matches)                      │
└──────────────────────┬───────────────────────────────────────┘
                       │
                       ▼
┌─────────────────────────────────────────────────────────────┐
│                  External Services                           │
│  Google Gemini AI (gemini-1.5-pro)                          │
└─────────────────────────────────────────────────────────────┘
```

---

## 💻 Technology Stack Deep Dive

### Backend Technologies

#### 1. **Python 3.12+**
- **Purpose**: Core programming language
- **Why**: Latest stable, performance improvements, type hints
- **Features Used**: 
  - Async/await for concurrency
  - Type hints for code quality
  - Context managers
  - List comprehensions

#### 2. **FastAPI 0.115+**
- **Purpose**: Web framework for building APIs
- **Why**: High performance, auto-docs, type safety
- **Features**:
  - Automatic OpenAPI/Swagger docs (`/docs`)
  - Pydantic validation
  - Dependency injection
  - CORS middleware
  - Static file serving
  - Background tasks
- **Performance**: Up to 20x faster than Flask

#### 3. **MongoDB 8.0+ with Motor**
- **Purpose**: NoSQL database with async driver
- **Why**: Flexible schema, horizontal scaling, JSON-like docs
- **Motor**: Async MongoDB driver for Python
- **Collections**:
  - `resumes`: Parsed resume data
  - `jobs`: Job descriptions
  - `matches`: Matching results

#### 4. **Uvicorn 0.32+**
- **Purpose**: ASGI server
- **Why**: Lightning-fast, async support
- **Features**: HTTP/1.1, WebSockets, auto-reload, SSL/TLS

### AI/ML Technologies

#### 5. **Google Generative AI (Gemini 1.5 Pro)**
- **Version**: 0.8.3
- **Model**: `gemini-1.5-pro`
- **Why Chosen**:
  - 1 million token context window
  - Superior reasoning capabilities
  - Cost-effective vs GPT-4
  - Free tier available
- **Use Cases**:
  - Resume-job semantic matching
  - Justification generation
  - Skills gap analysis
  - Recommendations

#### ⚠️ **Important Note on LangChain**

**LangChain is NOT used in this project!**

- **Current Approach**: Direct `google-generativeai` SDK integration
- **Reason**: Simplified implementation, less overhead
- **Alternative**: Direct API calls to Gemini
- **Future Consideration**: May add LangChain for:
  - Advanced prompt templates
  - Chain-of-thought reasoning
  - Agent capabilities
  - Vector store integration (RAG)

### Document Processing Libraries

#### 6. **PyPDF2 3.0.1**
- **Purpose**: Primary PDF text extraction
- **Features**: Page-by-page extraction, metadata reading
- **Limitation**: Struggles with complex layouts
- **Fallback**: pdfplumber for failed extractions

#### 7. **pdfplumber 0.11.4**
- **Purpose**: Advanced PDF parsing
- **Features**: Table extraction, character-level analysis, layout preservation
- **Use Case**: When PyPDF2 fails or returns empty text

#### 8. **python-docx 1.1.2**
- **Purpose**: Microsoft Word document parsing
- **Features**: Paragraph/table extraction, style preservation
- **Supported**: .docx format only (not .doc)

### Frontend Technologies

#### 9. **HTML5** (~239 lines)
- Semantic elements
- File input for uploads
- Form validation
- Local Storage API

#### 10. **CSS3** (~1,838 lines)
- CSS Grid & Flexbox layouts
- Custom properties (CSS variables) for theming
- Transitions & animations
- Media queries for responsive design
- Dark mode support

#### 11. **JavaScript ES6+** (~1,285 lines)
- Async/await for API calls
- Fetch API
- Template literals
- Arrow functions
- Destructuring

#### 12. **Chart.js**
- **Purpose**: Data visualization
- **Charts**: Doughnut (Skills Match), Bar (Score Distribution)
- **Features**: Responsive, interactive tooltips, theme-aware

### Additional Libraries

#### 13. **Pydantic 2.10.3**
- Data validation and settings management
- Type checking, JSON serialization

#### 14. **python-multipart 0.0.20**
- File upload handling for FastAPI

#### 15. **python-dotenv 1.0.1**
- Environment variable management from .env files

---

## 🗄️ Database Schema

### MongoDB Collections

#### 1. **resumes** Collection

```javascript
{
  _id: ObjectId("..."),
  filename: "john_doe_resume.pdf",
  email: "john.doe@email.com",
  phone: "+1-555-123-4567",
  name: "John Doe",
  skills: ["Python", "FastAPI", "MongoDB", "Machine Learning"],
  experience_years: 5,
  education: "Bachelor's in Computer Science",
  raw_text: "Full extracted text...",
  created_at: ISODate("2025-10-15T10:30:00Z"),
  updated_at: ISODate("2025-10-15T10:30:00Z"),
  file_size: 245678,
  file_type: "application/pdf"
}
```

**Indexes:**
- `email` (unique, sparse)
- `created_at` (descending)
- `skills` (multikey)

#### 2. **jobs** Collection

```javascript
{
  _id: ObjectId("..."),
  title: "Senior Python Developer",
  description: "Full job description...",
  required_skills: ["Python", "FastAPI", "MongoDB", "Docker"],
  preferred_skills: ["Kubernetes", "AWS"],
  experience_required: 5,
  education_required: "Bachelor's Degree",
  location: "Remote",
  salary_range: "$120,000 - $150,000",
  employment_type: "Full-time",
  created_at: ISODate("2025-10-15T09:00:00Z"),
  is_active: true
}
```

**Indexes:**
- `title` (text index)
- `created_at` (descending)
- `is_active`

#### 3. **matches** Collection

```javascript
{
  _id: ObjectId("..."),
  resume_id: ObjectId("..."),
  job_id: ObjectId("..."),
  score: 85.5,
  recommendation: "Highly Recommended",
  confidence_level: "High",
  justification: "Detailed AI explanation...",
  score_breakdown: {
    technical_skills: 90,
    experience: 85,
    education: 80,
    overall_fit: 88
  },
  skills_analysis: {
    matching_skills: ["Python", "FastAPI", "MongoDB"],
    missing_skills: ["Docker"],
    additional_skills: ["Machine Learning"]
  },
  created_at: ISODate("2025-10-15T11:00:00Z"),
  processing_time_ms: 3456
}
```

**Indexes:**
- Compound: `{resume_id: 1, job_id: 1}` (unique)
- `score` (descending)
- `created_at` (descending)

---

## 🔌 API Documentation

### Base URL
- Development: `http://localhost:8000`
- Production: `https://your-domain.com`

### Endpoints

#### **Health Check**
```http
GET /
Response: { "status": "ok", "message": "Smart Resume Screener API" }
```

#### **Resume Endpoints**

**Get All Resumes**
```http
GET /api/resumes
Response: [{ resume objects }]
```

**Upload Resume**
```http
POST /api/resumes
Content-Type: multipart/form-data
Body: file=@resume.pdf
Response: { "id": "...", "filename": "resume.pdf" }
```

**Get Resume**
```http
GET /api/resumes/{resume_id}
Response: { full resume data }
```

**Delete Resume**
```http
DELETE /api/resumes/{resume_id}
Response: { "message": "Resume deleted" }
```

#### **Job Endpoints**

**Get All Jobs**
```http
GET /api/jobs
Response: [{ job objects }]
```

**Create Job**
```http
POST /api/jobs
Content-Type: application/json
Body: { "title": "...", "description": "...", "required_skills": [...] }
Response: { "id": "...", "title": "..." }
```

**Get/Update/Delete Job**
```http
GET/PUT/DELETE /api/jobs/{job_id}
```

#### **Match Endpoint**

**Match Resume with Job**
```http
POST /api/match
Content-Type: application/json
Body: { "resume_id": "...", "job_id": "..." }
Response: {
  "match_id": "...",
  "score": 85.5,
  "recommendation": "Highly Recommended",
  "confidence_level": "High",
  "justification": "...",
  "score_breakdown": { ... },
  "skills_analysis": { ... }
}
```

### Status Codes
- `200`: Success
- `201`: Created
- `400`: Bad Request
- `404`: Not Found
- `422`: Validation Error
- `500`: Server Error

---

## 🎨 Frontend Architecture

### File Structure
```
app/
├── static/
│   ├── css/
│   │   └── styles.css     (1,838 lines)
│   └── js/
│       └── app.js         (1,285 lines)
└── templates/
    └── index.html         (239 lines)
```

### CSS Architecture

**Theme Variables:**
```css
:root {
  --primary-color: #4f46e5;
  --bg-color: #f8f9fa;
  --card-bg: #ffffff;
  --text-color: #1f2937;
}

[data-theme="dark"] {
  --bg-color: #1a1a1a;
  --card-bg: #2d2d2d;
  --text-color: #e5e7eb;
}
```

**Key Features:**
- CSS Variables for theming
- BEM-like naming
- Mobile-first responsive
- Smooth transitions
- Flexbox & Grid layouts

### JavaScript Architecture

**Key Functions:**
```javascript
// API Calls
async function uploadResume(file)
async function fetchResumes()
async function addJobDescription(data)
async function matchResume(resumeId, jobId)

// UI Updates
function renderResumes(resumes)
function renderJobs(jobs)
function updateAnalytics()
function toggleTheme()

// Charts
function createSkillsChart(data)
function createScoreDistribution(data)
```

---

## ⚙️ Backend Services

### Service Layer
```
app/services/
├── pdf_parser.py          # Document parsing
├── text_extractor.py      # Text extraction
├── matcher.py             # Matching orchestration
├── llm_service.py         # Basic LLM
├── llm_service_enhanced.py # Advanced LLM
└── llm_models.py          # Pydantic models
```

### 1. Document Parser (`pdf_parser.py`)

**Class:** `DocumentParser`

**Methods:**
- `parse_pdf(file_content: bytes) -> str`: Extract text from PDF
- `parse_docx(file_content: bytes) -> str`: Extract text from DOCX

**Process:**
1. Try PyPDF2 first (faster)
2. Fallback to pdfplumber if needed
3. Clean and normalize text
4. Return extracted text

### 2. Text Extractor (`text_extractor.py`)

**Class:** `TextExtractor`

**Methods:**
- `extract_email(text)`: Regex pattern matching
- `extract_phone(text)`: Multiple format support
- `extract_skills_basic(text)`: Keyword matching from taxonomy
- `extract_name(text)`: Name from first lines
- `extract_experience_years(text)`: Calculate years

**Skills Taxonomy:**
- Programming: Python, Java, C++, JavaScript, Go, Ruby, PHP
- Web: React, Angular, Vue, FastAPI, Django, Flask, Express
- Databases: MongoDB, PostgreSQL, MySQL, Redis
- Cloud: AWS, Azure, GCP, Docker, Kubernetes
- AI/ML: TensorFlow, PyTorch, Scikit-learn
- Tools: Git, REST API, GraphQL, CI/CD

### 3. Matcher Service (`matcher.py`)

**Class:** `MatcherService`

**Main Method:**
```python
async def match_single_resume(resume_id, job_id) -> Dict:
    # 1. Fetch resume and job
    # 2. Call LLM service
    # 3. Parse response
    # 4. Store result
    # 5. Return match data
```

### 4. LLM Service Enhanced (`llm_service_enhanced.py`)

**Configuration:**
```python
genai.configure(api_key=GEMINI_API_KEY)

model = genai.GenerativeModel(
    model_name="gemini-1.5-pro",
    generation_config={
        "temperature": 0.7,
        "top_p": 0.95,
        "max_output_tokens": 2048,
    }
)
```

**Prompt Template:**
```python
prompt = f"""
You are an expert HR recruiter.

RESUME: {resume_text}
JOB: {job_description}
REQUIRED SKILLS: {skills}

Analyze and respond in JSON:
{{
    "score": 0-10,
    "justification": "...",
    "matching_points": [...],
    "missing_qualifications": [...],
    "recommendation": "...",
    "confidence_level": "..."
}}
"""
```

**Response Processing:**
1. Remove markdown code blocks
2. Parse JSON
3. Validate fields
4. Convert score to 0-100
5. Return structured data

---

## 📁 File Structure

### Complete Project Structure

```
smart-resume-screener/
├── 📂 .github/
│   └── workflows/
│       └── ci-cd.yml           # GitHub Actions CI/CD
├── 📂 app/
│   ├── 📂 api/
│   │   └── routes.py           # API endpoints
│   ├── 📂 database/
│   │   └── mongodb.py          # MongoDB connection
│   ├── 📂 models/
│   │   ├── resume.py           # Resume schema
│   │   ├── job.py              # Job schema
│   │   └── match.py            # Match schema
│   ├── 📂 services/
│   │   ├── pdf_parser.py       # PDF/DOCX parsing
│   │   ├── text_extractor.py   # Text extraction
│   │   ├── matcher.py          # Matching logic
│   │   ├── llm_service.py      # Basic LLM
│   │   ├── llm_service_enhanced.py # Advanced LLM
│   │   └── llm_models.py       # Pydantic models
│   ├── 📂 static/
│   │   ├── css/
│   │   │   └── styles.css      # All styles (1,838 lines)
│   │   └── js/
│   │       └── app.js          # Frontend logic (1,285 lines)
│   ├── 📂 templates/
│   │   └── index.html          # Main UI (239 lines)
│   └── main.py                 # FastAPI app entry
├── 📂 tests/
│   ├── conftest.py             # Test configuration
│   ├── test_api.py             # API tests
│   ├── test_parser.py          # Parser tests
│   └── test_llm.py             # LLM tests
├── 📄 .dockerignore            # Docker ignore rules
├── 📄 .env.example             # Environment template
├── 📄 .gitignore               # Git ignore rules
├── 📄 CHANGELOG.md             # Version history
├── 📄 CONTRIBUTING.md          # Contribution guide
├── 📄 DEPLOYMENT.md            # Deployment guide
├── 📄 DEPLOYMENT_CHECKLIST.md  # Deployment checklist
├── 📄 Dockerfile               # Docker configuration
├── 📄 docker-compose.yml       # Docker Compose (dev)
├── 📄 docker-compose.prod.yml  # Docker Compose (prod)
├── 📄 LICENSE                  # MIT License
├── 📄 Procfile                 # Heroku configuration
├── 📄 PROJECT_COMPLETE_DOCUMENTATION.md  # This file
├── 📄 README.md                # Main documentation
├── 📄 railway.json             # Railway config
├── 📄 render.yaml              # Render config
├── 📄 requirements.txt         # Python dependencies
├── 📄 runtime.txt              # Python version
└── 📄 pytest.ini               # Pytest configuration
```

---

## ⚙️ Configuration

### Environment Variables (.env)

```env
# Application
ENV=development
DEBUG=True
HOST=0.0.0.0
PORT=8000

# MongoDB
MONGODB_URL=mongodb://localhost:27017
MONGODB_DB_NAME=resume_screener_db

# Google Gemini AI
GEMINI_API_KEY=your_api_key_here

# Security
SECRET_KEY=your-secret-key-here

# File Upload
MAX_UPLOAD_SIZE=10485760  # 10MB
ALLOWED_EXTENSIONS=pdf,docx

# Logging
LOG_LEVEL=INFO
```

### FastAPI Configuration

```python
# app/main.py
app = FastAPI(
    title="Smart Resume Screener",
    description="AI-powered resume matching system",
    version="1.0.0",
    docs_url="/docs",
    redoc_url="/redoc"
)

# CORS
app.add_middleware(
    CORSMiddleware,
    allow_origins=["*"],
    allow_credentials=True,
    allow_methods=["*"],
    allow_headers=["*"],
)

# Static files
app.mount("/static", StaticFiles(directory="app/static"), name="static")
```

---

## 📦 Dependencies Explained

### Production Dependencies (requirements.txt)

```txt
# Web Framework
fastapi==0.115.5          # Modern web framework
uvicorn==0.32.1           # ASGI server
python-multipart==0.0.20   # File upload support

# Database
motor==3.6.0              # Async MongoDB driver
pymongo==4.10.1           # MongoDB Python driver

# AI/ML
google-generativeai==0.8.3 # Google Gemini API

# Data Validation
pydantic==2.10.3          # Data validation

# Document Processing
PyPDF2==3.0.1             # PDF parsing
pdfplumber==0.11.4        # Advanced PDF parsing
python-docx==1.1.2        # DOCX parsing

# Utilities
python-dotenv==1.0.1      # Environment variables
```

### Development Dependencies

```txt
# Testing
pytest==8.4.2
pytest-asyncio
pytest-cov
httpx

# Code Quality
black                     # Code formatter
flake8                    # Linter
isort                     # Import sorter
mypy                      # Type checker

# Security
safety                    # Dependency scanner
bandit                    # Security linter
```

---

## 🔧 Development Workflow

### Setup
```bash
# Clone repository
git clone <repo-url>
cd smart-resume-screener

# Create virtual environment
python -m venv venv
venv\Scripts\activate  # Windows
source venv/bin/activate  # Linux/Mac

# Install dependencies
pip install -r requirements.txt

# Configure environment
cp .env.example .env
# Edit .env with your values

# Start MongoDB
mongod

# Run application
uvicorn app.main:app --reload
```

### Testing
```bash
# Run all tests
pytest

# With coverage
pytest --cov=app --cov-report=html

# Specific test file
pytest tests/test_api.py -v
```

### Code Quality
```bash
# Format code
black app/ tests/

# Lint
flake8 app/ tests/

# Sort imports
isort app/ tests/

# Type check
mypy app/
```

---

## 🚀 Deployment Options

### 1. Docker
```bash
docker build -t smart-resume-screener .
docker run -p 8000:8000 --env-file .env smart-resume-screener
```

### 2. Railway
- Connect GitHub repo
- Add MongoDB service
- Set environment variables
- Deploy automatically

### 3. Render
- Create web service
- Connect repo
- Configure build/start commands
- Add environment variables

### 4. AWS/Azure/GCP
- See DEPLOYMENT.md for detailed guides

---

## 📊 Key Metrics & Statistics

### Code Statistics
- **Total Files**: 30+
- **Total Lines of Code**: ~5,000+
- **Backend (Python)**: ~2,500 lines
- **Frontend (HTML/CSS/JS)**: ~2,500 lines
- **Documentation**: ~2,000 lines

### Performance Targets
- **API Response Time**: < 2 seconds
- **Resume Processing**: < 5 seconds
- **LLM Matching**: < 10 seconds
- **Page Load Time**: < 3 seconds
- **Uptime**: 99.9%

### Supported Formats
- **PDF**: ✅ Full support
- **DOCX**: ✅ Full support
- **DOC**: ❌ Not supported (legacy format)
- **TXT**: ⚠️ Possible with modifications

---

## 🔐 Security Features

- ✅ Environment-based configuration
- ✅ Input validation (Pydantic)
- ✅ File type validation
- ✅ File size limits
- ✅ MongoDB injection prevention
- ✅ CORS configuration
- ✅ No hardcoded secrets
- ✅ Secure document parsing

---

## 🎯 Future Enhancements

### Planned Features
1. Email notifications
2. Advanced analytics with ML
3. Bulk resume processing
4. Multi-language support
5. Mobile app
6. ATS integration
7. Historical trend analysis
8. Collaborative hiring workflows
9. Role-based access control
10. Video interview integration

### Technical Improvements
1. Redis caching
2. PostgreSQL migration option
3. GraphQL API
4. Microservices architecture
5. Kubernetes orchestration
6. CDN integration
7. WebSocket for real-time updates
8. Elasticsearch for search
9. Message queue (RabbitMQ/Kafka)
10. Advanced monitoring (Prometheus/Grafana)

---

## 📞 Support & Resources

### Documentation
- README.md: Quick start guide
- DEPLOYMENT.md: Deployment guide
- CONTRIBUTING.md: Contribution guidelines
- API Docs: http://localhost:8000/docs

### External Resources
- FastAPI: https://fastapi.tiangolo.com/
- MongoDB: https://docs.mongodb.com/
- Google Gemini: https://ai.google.dev/
- Chart.js: https://www.chartjs.org/

---

## 📝 Important Notes

### What's NOT Used
- ❌ **LangChain**: Direct Gemini API integration instead
- ❌ **LlamaIndex**: Not needed for current scope
- ❌ **Vector Databases**: May add in future for RAG
- ❌ **Redis**: Caching not implemented yet
- ❌ **Celery**: Background tasks handled by FastAPI
- ❌ **PostgreSQL**: MongoDB chosen for flexibility

### Technology Decisions
1. **Python 3.12**: Latest stable with performance improvements
2. **FastAPI**: Best performance for Python web frameworks
3. **MongoDB**: Flexible schema for varying resume formats
4. **Gemini**: Cost-effective, powerful, 1M token context
5. **Chart.js**: Lightweight, no jQuery dependency
6. **Vanilla JS**: No framework overhead, faster load times

---

## 📄 License

MIT License - See LICENSE file for details

---

**Document Version**: 1.0  
**Last Updated**: October 15, 2025  
**Maintained By**: [Your Name]

---

<div align="center">

**Smart Resume Screener** - *AI-Powered Recruitment Excellence*

Made with ❤️ and ☕

</div>
