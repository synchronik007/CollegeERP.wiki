# 🎓 SynchronikERP - Technical Documentation

## Table of Contents
- [Overview](#overview)
- [Installation](#installation)
- [Usage](#usage)
- [Configuration](#configuration)
- [Contributing](#contributing)
- [FAQ](#faq)
- [License](#license)
- [Support](#support)
- [Architecture](#architecture)
- [Development](#development)
- [Database](#database)
- [Security](#security)
- [Testing](#testing)
- [Deployment](#deployment)
- [Monitoring](#monitoring)
- [Support & Resources](#support--resources)

## Overview
SynchronikERP is a comprehensive Enterprise Resource Planning system designed specifically for educational institutions. It streamlines administrative tasks, academic management, and student services into a unified platform.

## Installation

### Prerequisites
- Python 3.11+
- Node.js 18+
- PostgreSQL 14+
- Redis (optional, for Celery)

### Backend Setup
```bash
# 1. Clone the repository
git clone https://github.com/yourusername/SynchronikERP.git

# 2. Create and activate virtual environment
python -m venv venv
source venv/bin/activate  # Windows: .\venv\Scripts\activate

# 3. Install dependencies
pip install -r backend/requirements.txt

# 4. Setup database
python manage.py migrate

# 5. Create superuser
python manage.py createsuperuser
```

### Frontend Setup
```bash
# 1. Navigate to frontend directory
cd frontend

# 2. Install dependencies
npm install

# 3. Start development server
npm start
```

## Usage

### API Endpoints
```http
# Authentication
POST /api/auth/login/
POST /api/auth/refresh/
POST /api/auth/logout/

# User Management
GET /api/users/
POST /api/users/create/
PUT /api/users/{id}/update/
```

### Common Operations
```python
# Example: Creating a new student
from student.models import Student

student = Student.objects.create(
    student_id="2024001",
    name="John Doe",
    department="CSE"
)
```

## Configuration

### Environment Variables
```env
# Required Settings
SECRET_KEY=your-secret-key
DEBUG=True/False
DB_NAME=your_db_name
DB_USER=your_db_user
DB_PASSWORD=your_password

# Optional Settings
EMAIL_HOST=smtp.example.com
REDIS_URL=redis://localhost:6379
```

### Schema Structure
```sql
-- Core database schemas
CREATE SCHEMA "ADMIN";      -- User management
CREATE SCHEMA "ACADEMIC";   -- Academic records
CREATE SCHEMA "FACULTY";    -- Faculty management
CREATE SCHEMA "STUDENT";    -- Student records
```

## Contributing

### Development Workflow
1. Fork the repository
2. Create feature branch (`git checkout -b feature/AmazingFeature`)
3. Commit changes (`git commit -m 'Add AmazingFeature'`)
4. Push to branch (`git push origin feature/AmazingFeature`)
5. Open Pull Request

### Code Style
- Python: Follow PEP 8
- JavaScript: ESLint with Airbnb config
- SQL: Uppercase for keywords

## FAQ

### Common Issues
**Q: Schema errors during migration?**
A: Ensure all schemas are created and proper permissions are granted:
```sql
CREATE SCHEMA IF NOT EXISTS "ADMIN";
GRANT ALL ON SCHEMA "ADMIN" TO your_user;
```

**Q: Frontend API connection issues?**
A: Check CORS settings and API endpoint configuration in `.env`

## License
This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.

## Support
- Technical Issues: Create GitHub Issue
- Security Concerns: security@synchronik.co.in
- General Queries: support@synchronik.co.in

## Architecture

### System Architecture
```mermaid
graph TD
    A[Client Layer] --> B[API Gateway]
    B --> C[Service Layer]
    C --> D[Data Layer]
    C --> E[Message Queue]
    E --> F[Background Workers]
```

### Tech Stack Details
- **Frontend**: React 18 with TypeScript
- **State Management**: Redux Toolkit + RTK Query
- **Backend**: Django 4.2 + DRF
- **Database**: PostgreSQL with Schema Separation
- **Caching**: Redis + Django Cache Framework
- **Message Queue**: Celery + Redis
- **Authentication**: JWT + Knox Tokens
- **CI/CD**: GitHub Actions + Docker

## Development

### Environment Setup
```bash
# Backend Setup with Poetry
poetry install
poetry shell
python manage.py migrate
python manage.py runserver

# Frontend Setup with pnpm
pnpm install
pnpm dev
```

### Database Schema Design
```sql
-- Core Schemas
CREATE SCHEMA "ADMIN";     -- User management, permissions
CREATE SCHEMA "ACADEMIC";  -- Academic programs, courses
CREATE SCHEMA "FACULTY";   -- Faculty records, assignments
CREATE SCHEMA "STUDENT";   -- Student records, enrollments
```

### API Structure
```typescript
interface ApiResponse<T> {
  data: T;
  message: string;
  status: 'success' | 'error';
  timestamp: string;
}

interface PaginatedResponse<T> extends ApiResponse<T> {
  pagination: {
    current_page: number;
    total_pages: number;
    total_items: number;
    per_page: number;
  }
}
```

## Security

### Authentication Flow
```mermaid
sequenceDiagram
    Client->>+Server: Login Request
    Server->>+Database: Validate Credentials
    Database-->>-Server: User Data
    Server->>Server: Generate JWT
    Server-->>-Client: JWT + Refresh Token
```

### Permission Levels
```json
{
  "roles": {
    "SUPER_ADMIN": {
      "level": 1000,
      "permissions": ["all"]
    },
    "ADMIN": {
      "level": 900,
      "permissions": ["manage_users", "manage_settings"]
    },
    "FACULTY": {
      "level": 500,
      "permissions": ["view_students", "manage_grades"]
    }
  }
}
```

## Testing

### Testing Strategy
1. **Unit Tests**
   ```python
   @pytest.mark.django_db
   class TestUserAuthentication:
       def test_user_login(self, client):
           response = client.post('/api/auth/login/', {
               'username': 'test@example.com',
               'password': 'secure_password'
           })
           assert response.status_code == 200
   ```

2. **Integration Tests**
   ```typescript
   describe('User Authentication', () => {
     it('should login successfully', async () => {
       const response = await api.post('/auth/login', {
         username: 'test@example.com',
         password: 'secure_password'
       });
       expect(response.status).toBe(200);
     });
   });
   ```

## Deployment

### Docker Configuration
```yaml
version: '3.8'
services:
  backend:
    build: ./backend
    environment:
      - DATABASE_URL=postgresql://user:pass@db:5432/erp
    depends_on:
      - db
      - redis
  
  frontend:
    build: ./frontend
    environment:
      - API_URL=http://backend:8000
```

### CI/CD Pipeline
```mermaid
graph LR
    A[Push] --> B[Lint]
    B --> C[Test]
    C --> D[Build]
    D --> E[Deploy]
```

## Monitoring

### Health Checks
```python
@api_view(['GET'])
def health_check():
    return Response({
        'status': 'healthy',
        'database': check_db_connection(),
        'cache': check_redis_connection(),
        'background_tasks': check_celery_status()
    })
```

### Performance Metrics
- Response Time: < 200ms
- Database Query Time: < 100ms
- Cache Hit Ratio: > 80%
- API Success Rate: > 99.9%

## Support & Resources
- Documentation: [docs.synchronik.co.in](https://docs.synchronik.co.in)
- Support Email: support@synchronik.co.in
- Issue Tracker: GitHub Issues
