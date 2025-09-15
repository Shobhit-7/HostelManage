# 🚀 University Portal - Backend API

**Developer:** [Shobhit](https://github.com/Shobhit-7)

Robust Node.js backend API for the University Portal Academic & Hostel Management System. Built with Express.js, TypeScript, PostgreSQL, and modern security practices.

## ⚡ Features

- **Type-Safe API**: Full TypeScript implementation with strict typing
- **Database Integration**: PostgreSQL with Drizzle ORM for type-safe queries
- **Authentication**: Session-based auth with Passport.js and bcrypt
- **Role-Based Access**: Granular permissions for students, faculty, and admins
- **Security**: Comprehensive security measures with Helmet, CORS, rate limiting
- **Validation**: Zod schemas for request/response validation
- **Session Management**: PostgreSQL session store for scalability
- **Error Handling**: Structured error responses with proper HTTP status codes
- **Logging**: Request logging with Morgan for monitoring and debugging
- **Performance**: Optimized with compression and connection pooling

## 🛠️ Technology Stack

- **Node.js** 18+ - JavaScript runtime
- **Express.js** 4.21.2 - Fast, minimalist web framework
- **TypeScript** 5.6.3 - Static type checking
- **PostgreSQL** - Reliable relational database
- **Drizzle ORM** 0.39.1 - Type-safe database toolkit
- **Passport.js** 0.7.0 - Authentication middleware
- **bcrypt** 6.0.0 - Password hashing
- **Zod** 3.24.2 - Schema validation
- **Helmet** - Security middleware
- **CORS** - Cross-origin resource sharing
- **Morgan** - HTTP request logger
- **ESBuild** - Fast bundler for production

## 🚀 Getting Started

### Prerequisites
- Node.js 18.0.0 or higher
- PostgreSQL 12 or higher
- npm 9.0.0 or higher

### Installation
```bash
# Clone the repository
git clone https://github.com/Shobhit-7/university-portal-backend

# Navigate to project directory
cd university-portal-backend

# Install dependencies
npm install

# Set up environment variables
cp .env.example .env
# Edit .env with your configuration

# Initialize database
npm run db:push

# Start development server
npm run dev
```

The API will be available at `http://localhost:3000`

## 📦 Available Scripts

```bash
npm run dev          # Start development server with hot reload
npm run build        # Build for production
npm run start        # Start production server
npm run type-check   # Run TypeScript type checking
npm run db:push      # Push schema changes to database
npm run db:generate  # Generate migration files
npm run db:migrate   # Run database migrations
npm run db:studio    # Launch database studio UI
```

## 📁 Project Structure

```
src/
├── routes.ts           # API route definitions and handlers
├── storage.ts          # Data access layer and business logic
├── db.ts              # Database connection and configuration
├── index.ts           # Application entry point and server setup
├── shared/            # Shared types and schemas
│   └── schema.ts      # Database schema definitions
├── types/             # TypeScript type definitions
├── middleware/        # Custom middleware functions
├── utils/             # Utility functions and helpers
└── config/            # Configuration files
```

## 🔒 Environment Configuration

Create a `.env` file in the root directory:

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
HOST=0.0.0.0

# Session Configuration
SESSION_SECRET=your-super-secure-session-secret-at-least-32-characters
SESSION_COOKIE_MAX_AGE=86400000

# Security Configuration
BCRYPT_SALT_ROUNDS=12
RATE_LIMIT_MAX_REQUESTS=100
RATE_LIMIT_WINDOW_MS=900000

# CORS Configuration
FRONTEND_URL=http://localhost:5173
ALLOWED_ORIGINS=http://localhost:5173,http://localhost:3000

# Logging
LOG_LEVEL=info
LOG_FORMAT=combined
```

## 🗄️ Database Schema

### Core Tables

#### Users Table
```sql
CREATE TABLE users (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  username VARCHAR(50) UNIQUE NOT NULL,
  email VARCHAR(255) UNIQUE NOT NULL,
  full_name VARCHAR(255) NOT NULL,
  password_hash VARCHAR(255) NOT NULL,
  role VARCHAR(20) NOT NULL CHECK (role IN ('student', 'faculty', 'admin')),
  is_active BOOLEAN DEFAULT true,
  created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
  updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);
```

#### Students Table
```sql
CREATE TABLE students (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  user_id UUID REFERENCES users(id) ON DELETE CASCADE,
  student_id VARCHAR(20) UNIQUE NOT NULL,
  department VARCHAR(100) NOT NULL,
  year INTEGER NOT NULL,
  hostel_room VARCHAR(20),
  cgpa DECIMAL(3,2),
  created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);
```

#### Faculty Table
```sql
CREATE TABLE faculty (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  user_id UUID REFERENCES users(id) ON DELETE CASCADE,
  faculty_id VARCHAR(20) UNIQUE NOT NULL,
  department VARCHAR(100) NOT NULL,
  designation VARCHAR(100) NOT NULL,
  office_room VARCHAR(20),
  created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);
```

### Academic Tables
- **courses**: Course definitions and metadata
- **enrollments**: Student-course relationships
- **assignments**: Course assignments and deadlines
- **submissions**: Student assignment submissions
- **grades**: Grade records and academic performance

### Hostel Management Tables
- **leave_applications**: Student leave requests
- **room_transfers**: Room change requests
- **mess_subscriptions**: Meal plan management  
- **complaints**: Student complaint system

## 🛡️ Security Implementation

### Authentication & Authorization
```typescript
// Session-based authentication
app.use(session({
  secret: process.env.SESSION_SECRET,
  store: new PostgreSQLStore({
    pool: db,
    tableName: 'sessions'
  }),
  resave: false,
  saveUninitialized: false,
  cookie: {
    secure: process.env.NODE_ENV === 'production',
    httpOnly: true,
    maxAge: parseInt(process.env.SESSION_COOKIE_MAX_AGE)
  }
}));

// Role-based access control
const requireRole = (roles: string[]) => {
  return (req: Request, res: Response, next: NextFunction) => {
    if (!req.user || !roles.includes(req.user.role)) {
      return res.status(403).json({ error: 'Insufficient permissions' });
    }
    next();
  };
};
```

### Password Security
```typescript
// Password hashing with bcrypt
const hashPassword = async (password: string): Promise<string> => {
  const saltRounds = parseInt(process.env.BCRYPT_SALT_ROUNDS || '12');
  return await bcrypt.hash(password, saltRounds);
};

const verifyPassword = async (password: string, hash: string): Promise<boolean> => {
  return await bcrypt.compare(password, hash);
};
```

### Input Validation
```typescript
// Zod schema validation
const userRegistrationSchema = z.object({
  username: z.string().min(3).max(50).regex(/^[a-zA-Z0-9_]+$/),
  email: z.string().email().max(255),
  fullName: z.string().min(1).max(255),
  password: z.string().min(8).max(128),
  role: z.enum(['student', 'faculty', 'admin'])
});
```

## 🔌 API Endpoints

### Authentication Endpoints
```typescript
POST   /api/auth/register     # User registration
POST   /api/auth/login        # User login  
POST   /api/auth/logout       # User logout
GET    /api/auth/me          # Get current user profile
PUT    /api/auth/profile     # Update user profile
POST   /api/auth/change-password  # Change password
```

### Academic Management
```typescript
# Courses
GET    /api/courses          # Get all courses (with pagination)
POST   /api/courses          # Create course (faculty/admin)
GET    /api/courses/:id      # Get course details
PUT    /api/courses/:id      # Update course (faculty/admin)
DELETE /api/courses/:id      # Delete course (admin)

# Enrollments  
GET    /api/enrollments      # Get user enrollments
POST   /api/enrollments      # Enroll in course
DELETE /api/enrollments/:id  # Drop enrollment
GET    /api/courses/:id/students  # Get enrolled students (faculty)

# Assignments
GET    /api/assignments      # Get assignments (by course/user)
POST   /api/assignments      # Create assignment (faculty)
GET    /api/assignments/:id  # Get assignment details
PUT    /api/assignments/:id  # Update assignment (faculty)
POST   /api/assignments/:id/submit  # Submit assignment (student)

# Grades
GET    /api/grades           # Get grades (student: own, faculty: courses)
POST   /api/grades           # Record grade (faculty)
PUT    /api/grades/:id       # Update grade (faculty)
```

### Hostel Services
```typescript
# Leave Applications
GET    /api/leave-applications     # Get applications (filtered by role)
POST   /api/leave-applications     # Submit application (student)
PUT    /api/leave-applications/:id # Update status (admin)
DELETE /api/leave-applications/:id # Cancel application (student)

# Room Transfers
GET    /api/room-transfers         # Get transfer requests
POST   /api/room-transfers         # Submit transfer request (student)
PUT    /api/room-transfers/:id     # Process request (admin)

# Mess Subscriptions
GET    /api/mess-subscriptions     # Get subscriptions
POST   /api/mess-subscriptions     # Subscribe to meal plan
PUT    /api/mess-subscriptions/:id # Update subscription

# Complaints
GET    /api/complaints             # Get complaints
POST   /api/complaints             # File complaint (student)
PUT    /api/complaints/:id         # Update complaint status (admin)
```

### Administrative
```typescript
# User Management
GET    /api/users               # Get all users (admin, with pagination)
POST   /api/users               # Create user (admin)
GET    /api/users/:id           # Get user details (admin)
PUT    /api/users/:id           # Update user (admin)
DELETE /api/users/:id           # Delete user (admin)
POST   /api/users/:id/activate  # Activate/deactivate user (admin)

# System Analytics
GET    /api/analytics/overview  # System overview stats (admin)
GET    /api/analytics/users     # User analytics (admin)
GET    /api/analytics/academic  # Academic analytics (admin)
GET    /api/analytics/hostel    # Hostel analytics (admin)

# Request Processing
GET    /api/requests            # Get pending requests (admin)
PUT    /api/requests/:id        # Process request (admin)
GET    /api/requests/stats      # Request statistics (admin)
```

## 📊 Response Format

### Success Response
```json
{
  "success": true,
  "data": {
    "user": {
      "id": "uuid",
      "username": "john_doe",
      "email": "john@university.edu",
      "fullName": "John Doe",
      "role": "student"
    }
  },
  "message": "Operation completed successfully"
}
```

### Error Response
```json
{
  "success": false,
  "error": {
    "code": "VALIDATION_ERROR",
    "message": "Invalid input data",
    "details": [
      {
        "field": "email",
        "message": "Invalid email format"
      }
    ]
  },
  "timestamp": "2024-01-01T00:00:00.000Z"
}
```

### Pagination Response
```json
{
  "success": true,
  "data": {
    "items": [...],
    "pagination": {
      "page": 1,
      "limit": 20,
      "total": 150,
      "totalPages": 8,
      "hasNext": true,
      "hasPrev": false
    }
  }
}
```

## 🔧 Middleware Stack

### Security Middleware
```typescript
// Helmet for security headers
app.use(helmet({
  contentSecurityPolicy: {
    directives: {
      defaultSrc: ["'self'"],
      styleSrc: ["'self'", "'unsafe-inline'"],
      scriptSrc: ["'self'"],
      imgSrc: ["'self'", "data:", "https:"]
    }
  }
}));

// CORS configuration
app.use(cors({
  origin: process.env.ALLOWED_ORIGINS?.split(',') || ['http://localhost:5173'],
  credentials: true,
  optionsSuccessStatus: 200
}));

// Rate limiting
app.use(rateLimit({
  windowMs: parseInt(process.env.RATE_LIMIT_WINDOW_MS || '900000'), // 15 minutes
  max: parseInt(process.env.RATE_LIMIT_MAX_REQUESTS || '100'),
  message: 'Too many requests from this IP, please try again later.'
}));
```

### Utility Middleware
```typescript
// Request logging
app.use(morgan(process.env.LOG_FORMAT || 'combined'));

// Compression
app.use(compression());

// Body parsing
app.use(express.json({ limit: '10mb' }));
app.use(express.urlencoded({ extended: true, limit: '10mb' }));

// Request ID for tracing
app.use((req, res, next) => {
  req.id = nanoid();
  res.setHeader('X-Request-ID', req.id);
  next();
});
```

## 📈 Performance Optimizations

### Database Optimization
```typescript
// Connection pooling
const pool = new Pool({
  connectionString: process.env.DATABASE_URL,
  max: 20,
  idleTimeoutMillis: 30000,
  connectionTimeoutMillis: 2000
});

// Query optimization with indexes
CREATE INDEX idx_users_email ON users(email);
CREATE INDEX idx_users_username ON users(username);
CREATE INDEX idx_enrollments_student_course ON enrollments(student_id, course_id);
CREATE INDEX idx_assignments_course_due_date ON assignments(course_id, due_date);
```

### Caching Strategy
```typescript
// Redis caching for session data and frequently accessed data
const redis = new Redis(process.env.REDIS_URL);

// Cache user sessions and profile data
const cacheUserProfile = async (userId: string, profile: any) => {
  await redis.setex(`profile:${userId}`, 3600, JSON.stringify(profile));
};
```

## 🧪 Testing

### Unit Testing
```bash
npm run test              # Run all tests
npm run test:watch        # Run tests in watch mode
npm run test:coverage     # Generate coverage report
```

### Integration Testing
```typescript
// API endpoint testing
describe('Authentication Endpoints', () => {
  test('POST /api/auth/login should authenticate user', async () => {
    const response = await request(app)
      .post('/api/auth/login')
      .send({
        username: 'testuser',
        password: 'testpassword'
      });
    
    expect(response.status).toBe(200);
    expect(response.body.success).toBe(true);
    expect(response.body.data.user).toBeDefined();
  });
});
```

### Database Testing
```typescript
// Database integration tests
beforeEach(async () => {
  // Clear test database
  await db.execute(sql`TRUNCATE TABLE users CASCADE`);
  
  // Seed test data
  await seedTestData();
});
```

## 🚀 Production Deployment

### Docker Deployment
```dockerfile
FROM node:18-alpine

WORKDIR /app

# Install dependencies
COPY package*.json ./
RUN npm ci --only=production

# Copy source code
COPY . .

# Build application
RUN npm run build

# Expose port
EXPOSE 3000

# Start application
CMD ["npm", "start"]
```

### Environment-Specific Configuration
```typescript
// Production configuration
const productionConfig = {
  port: process.env.PORT || 3000,
  host: '0.0.0.0',
  database: {
    ssl: true,
    connectionString: process.env.DATABASE_URL
  },
  session: {
    secure: true,
    sameSite: 'strict'
  },
  logging: {
    level: 'warn'
  }
};
```

### Health Checks
```typescript
// Health check endpoint
app.get('/health', async (req, res) => {
  try {
    // Check database connection
    await db.execute(sql`SELECT 1`);
    
    res.json({
      status: 'healthy',
      timestamp: new Date().toISOString(),
      uptime: process.uptime(),
      version: process.env.npm_package_version
    });
  } catch (error) {
    res.status(503).json({
      status: 'unhealthy',
      error: error.message
    });
  }
});
```

## 📊 Monitoring & Logging

### Application Monitoring
- **Health Checks**: Endpoint monitoring for uptime
- **Performance Metrics**: Response time tracking
- **Error Tracking**: Comprehensive error logging
- **Database Monitoring**: Query performance and connection health

### Log Structure
```json
{
  "timestamp": "2024-01-01T00:00:00.000Z",
  "level": "info",
  "requestId": "abc123",
  "userId": "user-uuid",
  "method": "POST",
  "url": "/api/auth/login",
  "statusCode": 200,
  "responseTime": 150,
  "userAgent": "Mozilla/5.0...",
  "ip": "192.168.1.1"
}
```

## 🤝 Contributing

1. Follow TypeScript strict mode guidelines
2. Add comprehensive tests for new endpoints
3. Update API documentation for changes
4. Follow RESTful API design principles
5. Ensure proper error handling and validation

### Code Quality Standards
- **ESLint**: Code linting and style enforcement
- **Prettier**: Consistent code formatting
- **TypeScript**: Strict type checking required
- **Tests**: Minimum 80% code coverage
- **Documentation**: JSDoc comments for all public functions

---

Built with ❤️ by [Shobhit](https://github.com/Shobhit-7) using modern Node.js ecosystem