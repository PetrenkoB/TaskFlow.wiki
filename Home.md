Welcome to the TaskFlow wiki!

# TaskFlow Project Overview

## Introduction
TaskFlow is a modern task management system designed for team collaboration and project organization. It provides a robust platform for task tracking, team communication, and project progress monitoring with real-time updates.

## Architecture Overview

### System Architecture
```mermaid
graph TD
    Client[Web Client] --> |HTTP/WebSocket| LoadBalancer[Load Balancer]
    LoadBalancer --> |HTTP| Frontend[Frontend Service]
    Frontend --> |API Calls| Backend[Backend Service]
    Backend --> |SQL| PostgreSQL[(PostgreSQL)]
    Backend --> |NoSQL| MongoDB[(MongoDB)]
    Backend --> |Cache| Redis[(Redis)]
    Backend --> |Storage| S3[AWS S3]
```

## Technology Stack

### Backend
- **Framework**: Flask (Python)
- **API**: RESTful + WebSocket
- **Authentication**: JWT
- **Databases**:
  - PostgreSQL: Main relational database
  - MongoDB: Document storage for logs and analytics
  - Redis: Caching and session management
- **Key Libraries**:
  - `flask-sqlalchemy`: ORM
  - `flask-socketio`: WebSocket support
  - `flask-jwt-extended`: Authentication
  - `pymongo`: MongoDB integration
  - `redis-py`: Redis integration
  - `celery`: Background tasks
  - `gunicorn`: WSGI server


### Frontend (optional)
- **Framework**: React 18
- **State Management**: Redux Toolkit
- **UI Components**: Material-UI (MUI)
- **Real-time Updates**: Socket.IO Client
- **Build Tool**: Vite
- **Testing**: Jest + React Testing Library
- **Key Libraries**:
  - `@reduxjs/toolkit`: State management
  - `@mui/material`: UI components
  - `socket.io-client`: WebSocket communication
  - `react-query`: API data fetching
  - `react-router-dom`: Routing
  - `formik`: Form handling
  - `yup`: Form validation

### Infrastructure
- **Containerization**: Docker
- **Container Orchestration**: Docker Compose
- **Cloud Platform**: AWS
- **CI/CD**: GitLab CI/CD
- **Monitoring**: Prometheus + Grafana
- **Logging**: ELK Stack
- **Storage**: AWS S3
- **Version Control**: Git

## Features

### Task Management
- Create, update, and delete tasks
- Task categorization and prioritization
- Task assignments and reassignments
- Due date tracking
- File attachments (stored in S3)
- Task comments and discussions

### User Management
- Role-based access control (Admin, Manager, User)
- Team management
- User profiles
- Activity tracking
- Email notifications

### Real-time Features
- Live updates for task changes
- Real-time notifications
- Collaborative task editing
- Online presence indicators
- Live chat between team members

### Reporting and Analytics
- Task completion metrics
- Team performance analytics
- Time tracking
- Custom report generation
- Data export capabilities

## Database Schema

### PostgreSQL Tables
```sql
-- Users
CREATE TABLE users (
    id SERIAL PRIMARY KEY,
    username VARCHAR(50) UNIQUE NOT NULL,
    email VARCHAR(120) UNIQUE NOT NULL,
    password_hash VARCHAR(255) NOT NULL,
    role VARCHAR(20) NOT NULL,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);

-- Tasks
CREATE TABLE tasks (
    id SERIAL PRIMARY KEY,
    title VARCHAR(200) NOT NULL,
    description TEXT,
    status VARCHAR(50) NOT NULL,
    priority VARCHAR(20) NOT NULL,
    creator_id INTEGER REFERENCES users(id),
    assignee_id INTEGER REFERENCES users(id),
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    deadline TIMESTAMP
);

-- Comments
CREATE TABLE comments (
    id SERIAL PRIMARY KEY,
    task_id INTEGER REFERENCES tasks(id),
    user_id INTEGER REFERENCES users(id),
    content TEXT NOT NULL,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);
```

### MongoDB Collections
```javascript
// Activity Logs
{
    _id: ObjectId,
    user_id: Number,
    action: String,
    entity_type: String,
    entity_id: Number,
    changes: Object,
    timestamp: DateTime
}

// Analytics
{
    _id: ObjectId,
    type: String,
    data: Object,
    timestamp: DateTime
}
```

## API Documentation

### REST API Endpoints
- `/api/auth/*`: Authentication endpoints
- `/api/tasks/*`: Task management
- `/api/users/*`: User management
- `/api/teams/*`: Team management
- `/api/reports/*`: Reporting and analytics

### WebSocket Events
- `task_update`: Real-time task updates
- `notification`: System notifications
- `user_presence`: Online status updates
- `chat_message`: Real-time chat messages

## Development Setup

### Prerequisites
- Python 3.8+
- Node.js 14+
- Docker and Docker Compose
- AWS CLI configured
- PostgreSQL 13+
- MongoDB 4.4+
- Redis 6+

### Local Development
```bash
# Backend Setup
cd backend
python -m venv venv
source venv/bin/activate
pip install -r requirements.txt
flask run

# Frontend Setup
cd frontend
npm install
npm run dev
```

### Docker Development
```bash
# Start all services
docker-compose up -d

# View logs
docker-compose logs -f

# Stop services
docker-compose down
```

## Deployment

### Infrastructure Requirements
- AWS EC2 instance (t3.medium or better)
- RDS for PostgreSQL
- DocumentDB for MongoDB
- ElastiCache for Redis
- S3 bucket for file storage
- Route 53 for DNS management
- ACM for SSL certificates

### Deployment Process
1. Configure AWS resources
2. Set up GitLab CI/CD variables
3. Push to develop branch for staging deployment
4. Create merge request to main for production deployment

## Monitoring and Maintenance

### Key Metrics
- API response times
- Database performance
- Error rates
- User activity
- Resource utilization

### Backup Strategy
- Daily database backups to S3
- Regular container image backups
- Configuration backups
- Automated backup testing

### Security Measures
- JWT authentication
- HTTPS everywhere
- Rate limiting
- Input validation
- Regular security audits
- Dependency vulnerability scanning

## Contributing
1. Fork the repository
2. Create a feature branch
3. Implement changes
4. Write tests
5. Create merge request
6. Wait for review and approval
