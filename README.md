# 📝 SmartNotes - AI-Powered Note Taking App

A full-stack note-taking application with Django REST API backend and React frontend, featuring user authentication, CRUD operations, and planned AI integration.

## 🚀 Features

### ✅ Backend (Django REST API)
- **User Authentication**: Token-based authentication with Django's built-in User model
- **Notes Management**: Full CRUD operations for notes with user isolation
- **Tags System**: Organize notes with custom tags
- **RESTful API**: Clean, documented API endpoints
- **Admin Interface**: Built-in Django admin for data management
- **Security**: User-specific data isolation and authentication required

### 🎯 Frontend (React - In Progress)
- **Modern UI**: React with responsive design
- **Authentication**: Login/register forms with token storage
- **Notes Interface**: Create, edit, view, and delete notes
- **Tags Management**: Add and manage tags for notes
- **Real-time Updates**: Dynamic content updates

### 🤖 AI Integration (Planned)
- **Note Summarization**: AI-generated summaries
- **Smart Tagging**: Automatic tag suggestions
- **Content Analysis**: Extract key topics and insights

## 🏗️ Architecture

```
SmartNotes/
├── backend/
│   ├── django_backend/          # Django REST API
│   │   ├── config/             # Django settings & URLs
│   │   ├── notes/              # Notes app (models, views, serializers)
│   │   ├── venv/               # Python virtual environment
│   │   └── manage.py           # Django management
│   └── ai_api/                 # Future AI integration
└── frontend/                   # React frontend (in progress)
```

## 🛠️ Technology Stack

### Backend
- **Django 5.2.4**: Web framework
- **Django REST Framework**: API building
- **SQLite**: Database (can be upgraded to PostgreSQL)
- **Token Authentication**: Secure API access

### Frontend (Planned)
- **React**: UI framework
- **Axios**: HTTP client for API calls
- **React Router**: Navigation
- **Local Storage**: Token persistence

## 📋 API Endpoints

| Endpoint | Method | Description |
|----------|--------|-------------|
| `/api-token-auth/` | POST | User authentication |
| `/api/notes/` | GET | List user's notes |
| `/api/notes/` | POST | Create new note |
| `/api/notes/{id}/` | GET | Get specific note |
| `/api/notes/{id}/` | PUT | Update note |
| `/api/notes/{id}/` | DELETE | Delete note |
| `/api/tags/` | GET | List user's tags |
| `/api/tags/` | POST | Create new tag |
| `/api/tags/{id}/` | DELETE | Delete tag |

## 🚀 Quick Start

### Prerequisites
- Python 3.8+
- Node.js 16+
- npm or yarn

### Backend Setup

1. **Navigate to backend directory:**
   ```bash
   cd backend/django_backend
   ```

2. **Activate virtual environment:**
   ```bash
   source venv/bin/activate
   ```

3. **Install dependencies:**
   ```bash
   pip install django djangorestframework
   ```

4. **Run migrations:**
   ```bash
   python manage.py migrate
   ```

5. **Create superuser (optional):**
   ```bash
   python manage.py createsuperuser
   ```

6. **Start development server:**
   ```bash
   python manage.py runserver
   ```

7. **Access admin interface:**
   ```
   http://127.0.0.1:8000/admin/
   ```

### Frontend Setup (Coming Soon)

1. **Navigate to frontend directory:**
   ```bash
   cd frontend
   ```

2. **Install dependencies:**
   ```bash
   npm install
   ```

3. **Start development server:**
   ```bash
   npm start
   ```

## 🧪 Testing the API

### Authentication
```bash
curl -X POST http://127.0.0.1:8000/api-token-auth/ \
  -H "Content-Type: application/json" \
  -d '{"username": "your_username", "password": "your_password"}'
```

### Create Note
```bash
curl -X POST http://127.0.0.1:8000/api/notes/ \
  -H "Authorization: Token YOUR_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{"title": "My Note", "content": "Note content"}'
```

### Get Notes
```bash
curl -X GET http://127.0.0.1:8000/api/notes/ \
  -H "Authorization: Token YOUR_TOKEN"
```

## 🔧 Development

### Backend Development
- **Models**: `backend/django_backend/notes/models.py`
- **Views**: `backend/django_backend/notes/views.py`
- **Serializers**: `backend/django_backend/notes/serializers.py`
- **URLs**: `backend/django_backend/notes/urls.py`
- **Settings**: `backend/django_backend/config/settings.py`

### Frontend Development (Coming Soon)
- **Components**: `frontend/src/components/`
- **Pages**: `frontend/src/pages/`
- **Services**: `frontend/src/services/`
- **Utils**: `frontend/src/utils/`

## 🔐 Security Features

- **Token Authentication**: Secure API access
- **User Isolation**: Users can only access their own data
- **Input Validation**: Serializer-based validation
- **CSRF Protection**: Built-in Django security
- **SQL Injection Protection**: Django ORM protection

## 📊 Database Schema

### Notes Table
- `id`: Primary key
- `user`: Foreign key to User
- `title`: Note title (max 200 chars)
- `content`: Note content (text)
- `summary`: AI-generated summary (optional)
- `created_at`: Timestamp

### Tags Table
- `id`: Primary key
- `name`: Tag name (max 50 chars)
- `user`: Foreign key to User

### Many-to-Many Relationship
- Notes can have multiple tags
- Tags can be assigned to multiple notes

## 🎯 Roadmap

### Phase 1: Backend ✅
- [x] Django REST API setup
- [x] User authentication
- [x] Notes CRUD operations
- [x] Tags system
- [x] API testing

### Phase 2: Frontend 🚧
- [ ] React app setup
- [ ] Authentication UI
- [ ] Notes interface
- [ ] Tags management
- [ ] Responsive design

### Phase 3: AI Integration 📋
- [ ] AI API integration
- [ ] Note summarization
- [ ] Smart tagging
- [ ] Content analysis

### Phase 4: Advanced Features 📋
- [ ] File attachments
- [ ] Note sharing
- [ ] Search functionality
- [ ] Export features

## 🤝 Contributing

1. Fork the repository
2. Create a feature branch
3. Make your changes
4. Add tests if applicable
5. Submit a pull request

## 📝 License

This project is licensed under the MIT License.

## 🆘 Support

For questions or issues, please open an issue on GitHub.

---

**Built with ❤️ using Django & React** 