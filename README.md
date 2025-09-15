# 🎓 University Portal - Academic & Hostel Management System

**Developer:** [Shobhit](https://github.com/Shobhit-7)  
**Repository:** https://github.com/Shobhit-7

A comprehensive, modern university management system built with React, TypeScript, Express.js, and PostgreSQL. This full-stack application provides role-based access for students, faculty, and administrators to manage academic courses, hostel services, and administrative tasks efficiently.

## 🌟 Features

### 👨‍🎓 Student Portal
- **Academic Management**: Course registration, assignment submissions, grade tracking, attendance monitoring
- **Hostel Services**: Leave applications, mess subscription management, room transfer requests, complaint filing
- **Personal Dashboard**: CGPA tracking, upcoming deadlines, recent activities, personalized statistics

### 👨‍🏫 Faculty Portal  
- **Course Management**: Create and manage courses, handle student enrollments, course materials
- **Assessment Tools**: Grade assignments, track student performance, attendance management
- **Student Analytics**: View enrolled students, performance metrics, attendance reports

### 👨‍💼 Admin Portal
- **User Management**: Create and manage student/faculty accounts, role assignments
- **Request Processing**: Review and approve leave applications, room transfers, document requests
- **System Analytics**: Monitor system usage, track complaints, manage hostel occupancy, generate reports

## 🛠️ Technology Stack

### Frontend
- **Framework**: React 18 with TypeScript
- **Build Tool**: Vite for fast development and optimized builds
- **UI Components**: Custom component library built on Radix UI primitives
- **Styling**: Tailwind CSS with custom design system
- **State Management**: TanStack React Query for server state
- **Routing**: Wouter for lightweight client-side routing
- **Forms**: React Hook Form with Zod validation
- **Animations**: Framer Motion for smooth transitions

### Backend
- **Runtime**: Node.js with Express.js framework
- **Language**: TypeScript for type safety
- **Database**: PostgreSQL with Drizzle ORM
- **Authentication**: Session-based auth with Passport.js
- **Security**: bcrypt password hashing, CORS, Helmet, rate limiting
- **Validation**: Zod schemas for request/response validation
- **Session Store**: PostgreSQL session storage

### Architecture
- **Pattern**: Modern full-stack architecture with clear separation of concerns  
- **Database Design**: Normalized PostgreSQL schema with proper relationships
- **API Design**: RESTful endpoints with consistent error handling
- **Security**: Role-based access control, secure session management
- **Code Quality**: TypeScript throughout, ESLint, comprehensive error handling

## 📁 Project Structure

```
university-portal/
├── frontend-package/          # React frontend application
│   ├── src/
│   │   ├── components/       # Reusable UI components
│   │   ├── pages/           # Route-based page components
│   │   ├── hooks/           # Custom React hooks
│   │   └── lib/             # Utility functions and configurations
│   ├── package.json         # Frontend dependencies
│   └── vite.config.ts       # Build configuration
│
├── backend-package/          # Express.js backend API
│   ├── routes.ts            # API endpoint definitions
│   ├── storage.ts           # Data access layer
│   ├── db.ts               # Database connection and configuration
│   ├── shared/             # Shared types and schemas
│   ├── package.json         # Backend dependencies
│   └── drizzle.config.ts    # Database ORM configuration
│
└── README.md               # Project documentation
```

## 🚀 Quick Start

### Prerequisites
- **Node.js**: Version 18.0.0 or higher
- **PostgreSQL**: Version 12 or higher  
- **npm**: Version 9.0.0 or higher

### Installation & Setup

#### 1. Frontend Setup
```bash
# Navigate to frontend directory
cd frontend-package

# Install dependencies  
npm install

# Start development server
npm run dev
```
The frontend will be available at `http://localhost:5173`

#### 2. Backend Setup  
```bash
# Navigate to backend directory
cd backend-package

# Install dependencies
npm install

# Configure environment variables
cp .env.example .env
# Edit .env with your PostgreSQL connection details

# Initialize database schema
npm run db:push

# Start development server
npm run dev
```
The backend API will be available at `http://localhost:3000`

#### 3. Environment Configuration
Create a `.env` file in the backend directory:

```env
# Database Configuration
DATABASE_URL=postgresql://username:password@localhost:5432/university_portal
PGHOST=localhost
PGPORT=5432
PGUSER=your_username  
PGPASSWORD=your_password
PGDATABASE=university_portal

# Application Configuration
NODE_ENV=development
PORT=3000
SESSION_SECRET=your-super-secure-session-secret

# CORS Configuration  
FRONTEND_URL=http://localhost:5173
```

## 🔧 Development Scripts

### Frontend Commands
```bash
npm run dev          # Start development server with hot reload
npm run build        # Build optimized production bundle  
npm run preview      # Preview production build locally
npm run type-check   # Run TypeScript type checking
npm run lint         # Run ESLint code linting
```

### Backend Commands  
```bash
npm run dev          # Start development server with auto-reload
npm run build        # Build for production deployment
npm run start        # Start production server
npm run type-check   # Run TypeScript type checking
npm run db:push      # Push schema changes to database
npm run db:studio    # Launch Drizzle database studio
npm run db:generate  # Generate database migration files
```

## 👥 Default Demo Accounts

The system includes pre-configured demo accounts for testing:

| Role | Username | Password | Access Level |
|------|----------|----------|-------------|
| Student | `student` | `password` | Course enrollment, hostel services, personal dashboard |
| Faculty | `faculty` | `password` | Course management, grading, student analytics |
| Admin | `admin` | `password` | Full system access, user management, approvals |

## 📊 Database Schema

### Core Entities
- **Users**: Base user accounts with authentication
- **Students**: Student profiles with academic information
- **Faculty**: Faculty profiles with department details  
- **Courses**: Academic course definitions and management
- **Enrollments**: Student-course relationships
- **Assignments**: Course assignments and submissions
- **Leave Applications**: Hostel leave request system
- **Room Transfers**: Room change request management
- **Complaints**: Student complaint tracking system
- **Document Requests**: Academic document processing

## 🔐 Security Features

- **Authentication**: Secure session-based authentication with Passport.js
- **Password Security**: bcrypt hashing with salt rounds
- **Role-Based Access**: Granular permissions for different user types
- **Session Management**: Secure session storage with PostgreSQL
- **Input Validation**: Comprehensive validation using Zod schemas
- **SQL Injection Protection**: Parameterized queries via Drizzle ORM
- **CORS Protection**: Configurable cross-origin resource sharing
- **Security Headers**: Helmet.js for essential security headers

## 🌐 API Endpoints

### Authentication Endpoints
```
POST /api/auth/register    # User registration
POST /api/auth/login       # User login
POST /api/auth/logout      # User logout  
GET  /api/auth/me         # Get current user profile
```

### Academic Management
```
GET    /api/courses           # Get all courses
POST   /api/courses           # Create new course (faculty/admin)
GET    /api/courses/:id       # Get specific course details
PUT    /api/courses/:id       # Update course (faculty/admin)
DELETE /api/courses/:id       # Delete course (admin)

GET    /api/enrollments       # Get student enrollments
POST   /api/enrollments       # Enroll in course
DELETE /api/enrollments/:id   # Drop course enrollment
```

### Hostel Services  
```
GET    /api/leave-applications      # Get leave applications
POST   /api/leave-applications      # Submit leave application
PUT    /api/leave-applications/:id  # Update application status (admin)

GET    /api/room-transfers          # Get room transfer requests  
POST   /api/room-transfers          # Submit transfer request
PUT    /api/room-transfers/:id      # Process transfer (admin)

GET    /api/complaints              # Get complaints
POST   /api/complaints              # File new complaint
PUT    /api/complaints/:id          # Update complaint status (admin)
```

### Administrative
```
GET    /api/users           # Get all users (admin)
POST   /api/users           # Create new user (admin)
PUT    /api/users/:id       # Update user profile (admin)
DELETE /api/users/:id       # Delete user account (admin)

GET    /api/requests         # Get pending requests (admin)
PUT    /api/requests/:id     # Process request (admin)
```

## 📱 Responsive Design

The application is fully responsive and optimized for:
- **Desktop**: Full-featured experience with sidebar navigation
- **Tablet**: Adaptive layout with collapsible navigation  
- **Mobile**: Mobile-first design with touch-optimized interactions
- **Accessibility**: WCAG 2.1 compliant with keyboard navigation support

## 🚀 Production Deployment

### Docker Deployment
```bash
# Build frontend
cd frontend-package && npm run build

# Build backend  
cd ../backend-package && npm run build

# Create Docker containers
docker-compose up -d
```

### Traditional Deployment
```bash
# Install PM2 for process management
npm install -g pm2

# Deploy frontend (build and serve via nginx/apache)
cd frontend-package
npm run build
# Deploy dist/ folder to your web server

# Deploy backend
cd ../backend-package  
npm run build
pm2 start dist/index.js --name university-portal-api
```

### Environment Variables for Production
```env
NODE_ENV=production
DATABASE_URL=your_production_database_url
SESSION_SECRET=your_production_session_secret
FRONTEND_URL=https://your-frontend-domain.com
PORT=3000
```

## 🤝 Contributing

1. Fork the repository
2. Create a feature branch: `git checkout -b feature/amazing-feature`
3. Make your changes with proper TypeScript types
4. Add tests for new functionality
5. Run linting: `npm run lint`  
6. Run type checking: `npm run type-check`
7. Commit changes: `git commit -m 'Add amazing feature'`
8. Push to branch: `git push origin feature/amazing-feature`
9. Open a Pull Request

## 📝 Code Style Guidelines

- **TypeScript**: Strict mode enabled, proper type definitions required
- **React**: Functional components with hooks, proper prop typing
- **Naming**: PascalCase for components, camelCase for functions/variables
- **Formatting**: Prettier configuration included
- **Linting**: ESLint rules for code quality and consistency

## 📈 Performance Optimizations

- **Frontend**: Code splitting, lazy loading, optimized bundle sizes
- **Backend**: Connection pooling, query optimization, proper indexing  
- **Caching**: React Query caching, session caching
- **Database**: Optimized queries, proper indexes, connection management
- **Assets**: Image optimization, compression, CDN-ready

## 🐛 Troubleshooting

### Common Issues

**Database Connection Error**
```bash
# Check PostgreSQL service status
sudo systemctl status postgresql

# Verify connection string in .env file
# Ensure database exists and user has permissions
```

**Frontend Build Errors**  
```bash
# Clear cache and reinstall dependencies
rm -rf node_modules package-lock.json
npm install

# Check TypeScript version compatibility
npm run type-check
```

**Port Already in Use**
```bash
# Kill process using port 3000
lsof -ti:3000 | xargs kill -9

# Or use different port in .env file
PORT=3001
```

## 📄 License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.

## 👨‍💻 Developer

**Shobhit**  
GitHub: [@Shobhit-7](https://github.com/Shobhit-7)

---

⭐ If you find this project helpful, please consider giving it a star on GitHub!

Built with ❤️ using modern web technologies for efficient university management.