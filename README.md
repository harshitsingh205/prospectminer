# ProspectMiner AI 🎯

> **Advanced AI-powered lead scraping, enrichment, and CRM synchronization platform**

![Python](https://img.shields.io/badge/Python-3.11+-blue)
![FastAPI](https://img.shields.io/badge/FastAPI-0.104+-green)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-16+-336791)
![License](https://img.shields.io/badge/License-MIT-yellow)
![Status](https://img.shields.io/badge/Status-Production%20Ready-brightgreen)

## 📋 Overview

ProspectMiner AI is an enterprise-grade SaaS platform that combines multiple data sources, AI enrichment, and CRM synchronization to provide businesses with high-quality lead data. The platform uses advanced web scraping, intent detection, and GPT-4 powered enrichment to deliver actionable sales intelligence.

### Key Features

- **🤖 AI-Powered Enrichment** - GPT-4 based company and contact profiling
- **🔗 Multi-Source Integration** - LinkedIn, Crunchbase, GitHub APIs
- **📊 Real-Time Dashboard** - 200+ leads with advanced filtering and pagination
- **🔐 Enterprise Authentication** - JWT tokens + API key management
- **🔄 CRM Sync** - Salesforce & HubSpot integration
- **⚡ High Performance** - Redis caching + Celery async tasks
- **📱 Responsive UI** - Mobile-first design across all pages
- **🧪 Production-Grade** - Comprehensive testing suite + monitoring

## 🚀 Quick Start

### Prerequisites

- Docker & Docker Compose (recommended)
- Python 3.11+ (for local development)
- PostgreSQL 16+ (if not using Docker)
- Redis 7+ (if not using Docker)

### Installation with Docker (Recommended)

# Create environment file
cp .env.example .env

# Update .env with your API keys
nano .env

# Start containers
docker-compose up -d

# Run migrations
docker-compose exec web alembic upgrade head

# Access application
# Frontend: http://localhost:5000
# API: http://localhost:8000
# Docs: http://localhost:8000/docs
# PgAdmin: http://localhost:5050
```

### Local Development Setup

```bash
# Create virtual environment
python -m venv venv
source venv/bin/activate  # On Windows: venv\Scripts\activate

# Install dependencies
pip install -r requirements.txt

# Configure environment
cp .env.example .env

# Initialize database
alembic upgrade head

# Start development server
python main.py
```

## 🏗️ Project Structure

```
prospect-miner/
├── api/
│   ├── routes.py          # FastAPI endpoints
│   ├── auth.py            # JWT authentication
│   ├── models.py          # Pydantic schemas
│   ├── scrapers.py        # Web scrapers (LinkedIn, Crunchbase, GitHub)
│   ├── enrichment.py      # GPT-4 enrichment engine
│   ├── tasks.py           # Celery async tasks
│   └── __init__.py
│
├── database/
│   ├── models.py          # SQLAlchemy ORM models
│   ├── schemas.py         # Database schemas
│   └── init.sql           # Database initialization
│
├── tests/
│   ├── test_api.py
│   ├── test_auth.py
│   ├── test_scrapers.py
│   └── conftest.py
│
├── static/
│   ├── css/              # Stylesheets
│   ├── js/               # JavaScript files
│   └── images/           # Images and assets
│
├── templates/
│   ├── index.html        # Home page
│   ├── features.html     # Features page
│   ├── how-it-works.html # Process timeline
│   ├── live-data.html    # Lead dashboard
│   ├── pricing.html      # Pricing plans
│   └── faq.html          # FAQ section
│
├── main.py               # FastAPI application entry
├── config.py             # Configuration management
├── requirements.txt      # Python dependencies
├── docker-compose.yml    # Container orchestration
├── Dockerfile            # Docker image
├── .env.example          # Environment template
└── README.md             # This file
```

## 📚 API Documentation

### Authentication

All API endpoints require authentication using JWT tokens or API keys.

```bash
# Get JWT token
curl -X POST http://localhost:8000/auth/token \
  -H "Content-Type: application/json" \
  -d '{"username": "user", "password": "password"}'

# Use token in requests
curl -H "Authorization: Bearer YOUR_TOKEN" \
  http://localhost:8000/leads
```

### Main Endpoints

#### Scraping
```
POST /api/scrape/search
- Query multiple data sources
- Request body: {"query": "...", "sources": ["linkedin", "crunchbase"]}
```

#### Enrichment
```
POST /api/enrich/leads
- Enrich leads with AI insights
- Request body: {"lead_ids": [...], "enrich_intent": true}
```

#### Lead Management
```
GET /api/leads?page=1&limit=50
- Paginated lead retrieval
- Supports filtering: ?score_min=80&company=...

POST /api/leads
- Create new lead

PUT /api/leads/{id}
- Update lead information
```

#### CRM Sync
```
POST /api/sync/crm
- Sync leads to Salesforce/HubSpot
- Request body: {"lead_ids": [...], "platform": "salesforce"}
```

#### Analytics
```
GET /api/analytics/dashboard
- Dashboard metrics and KPIs
- Returns: leads_count, enrichment_success_rate, sync_status
```

### Full API Documentation

Interactive Swagger UI available at: **http://localhost:8000/docs**

## 🗄️ Database Schema

### Core Tables

**leads**
- id (UUID, PK)
- first_name, last_name, email, phone
- company_name, company_website, company_size
- job_title, seniority_level
- enrichment_data (JSON)
- confidence_score (0-100)
- intent_signals (JSON)
- source (linkedin|crunchbase|github|custom)
- created_at, updated_at

**users**
- id (UUID, PK)
- username, email (unique)
- password_hash
- api_keys
- subscription_tier
- organizations (JSON)
- created_at, updated_at

**crm_integrations**
- id (UUID, PK)
- user_id (FK)
- platform (salesforce|hubspot)
- access_token (encrypted)
- last_sync_at
- sync_status
- created_at, updated_at

**sync_logs**
- id (UUID, PK)
- integration_id (FK)
- record_count
- success_count
- failure_count
- error_messages (JSON)
- sync_type (full|incremental)
- started_at, completed_at

## 🔧 Configuration

### Environment Variables

Key environment variables (see `.env.example` for full list):

```env
# Database
DATABASE_URL=postgresql://user:password@localhost:5432/prospect_miner

# Redis Cache
REDIS_URL=redis://localhost:6379/0

# OpenAI
OPENAI_API_KEY=sk-...
OPENAI_MODEL=gpt-4-turbo-preview

# External APIs
LINKEDIN_ACCESS_TOKEN=...
CRUNCHBASE_API_KEY=...
GITHUB_TOKEN=...

# JWT
SECRET_KEY=your_secret_key_here
JWT_ALGORITHM=HS256
JWT_EXPIRATION_HOURS=24
```

## 📊 Features In Detail

### Lead Scraping

Multi-source aggregation from:
- **LinkedIn** - Company employee data, job history
- **Crunchbase** - Funding info, company metrics
- **GitHub** - Developer profiles, activity logs

```python
from api.scrapers import MultiSourceAggregator

scraper = MultiSourceAggregator()
results = await scraper.scrape_all("python developers", sources=["linkedin", "github"])
```

### AI Enrichment

GPT-4 powered insights:
- Company profiling and market position
- Contact intent detection
- Email/phone verification
- Confidence scoring

```python
from api.enrichment import DataEnricher

enricher = DataEnricher()
enriched = await enricher.enrich_leads(lead_ids, models="gpt-4")
```

### Real-Time Dashboard

Interactive lead management interface with:
- Advanced filtering (score, company, seniority)
- Pagination (load 50/100/200 per page)
- Export to CSV
- Direct CRM sync

## 🧪 Testing

```bash
# Run all tests
pytest tests/ -v

# With coverage
pytest tests/ -v --cov=api --cov-report=html

# Run specific test file
pytest tests/test_api.py -v

# Run with markers
pytest tests/ -v -m "not slow"
```

## 🐳 Docker Commands

```bash
# Build images
docker-compose build

# Start services
docker-compose up -d

# View logs
docker-compose logs -f web

# Run commands in container
docker-compose exec web python -c "..."

# Stop services
docker-compose down

# Database access
docker-compose exec db psql -U postgres -d prospect_miner
```

## 📈 Performance Optimization

- **Caching**: Redis for API responses (3600s TTL)
- **Async Tasks**: Celery workers for scraping/enrichment
- **Database**: Connection pooling (20 connections)
- **Frontend**: Gzip compression, lazy loading
- **API Rate Limiting**: 100 requests per 60 seconds

## 🔐 Security Features

- ✅ JWT token authentication
- ✅ API key rotation support
- ✅ CORS protection
- ✅ SQL injection prevention (ORM)
- ✅ Rate limiting
- ✅ Environment variable encryption
- ✅ HTTPS support (production)
- ✅ Password hashing (bcrypt)

## 📞 API Rate Limits

- Authenticated users: 100 requests/minute
- Scraping endpoints: 10 requests/minute
- Enrichment endpoints: 50 requests/minute
- Public endpoints: 20 requests/minute

## 🐛 Troubleshooting

### Database Connection Issues
```bash
# Check PostgreSQL status
docker-compose ps db

# View database logs
docker-compose logs db

# Reset database
docker-compose exec db psql -U postgres -d prospect_miner -c "DROP SCHEMA public CASCADE; CREATE SCHEMA public;"
```

### Memory Issues
```bash
# Increase Docker memory limit
# Update docker-compose.yml: add mem_limit: 2g to services
```

### API Not Responding
```bash
# Check FastAPI health
curl http://localhost:8000/health

# View API logs
docker-compose logs web
```

## 🤝 Contributing

1. Fork the repository
2. Create a feature branch (`git checkout -b feature/amazing-feature`)
3. Commit your changes (`git commit -m 'Add amazing feature'`)
4. Push to the branch (`git push origin feature/amazing-feature`)
5. Open a Pull Request

## 📄 License

This project is licensed under the MIT License - see [LICENSE](LICENSE) file for details.

## 🙋 Support

- 📧 Email: support@prospectminer.ai
- 💬 Discord: [Join our community](https://discord.gg/prospectminer)
- 📖 Docs: [Full documentation](https://docs.prospectminer.ai)
- 🐛 Issues: [GitHub Issues](https://github.com/yourusername/prospect-miner/issues)

## 🎉 Changelog

### v2.1.0 (Latest)
- ✨ Added AI-powered lead enrichment
- 🔄 Implemented multi-CRM sync
- 📊 Enhanced dashboard with real-time data
- 🚀 Performance improvements (50% faster queries)
- 🔐 Enhanced security measures

### v2.0.0
- 🎨 Redesigned UI for better UX
- 📱 Full mobile responsiveness
- 🌙 Dark mode support
- 🔌 Additional API integrations

### v1.0.0
- 🚀 Initial release
- 📈 Basic lead scraping
- 🔐 Authentication system

---

**Made with ❤️ by the ProspectMiner Team**
