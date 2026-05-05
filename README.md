# Student Exeat Management System

A web-based student exeat request and approval system designed to automate and manage student movement within an institution through a structured, role-based workflow.

## 🎯 Features

✅ **Multi-level Approval Workflow** - Structured approval process with multiple decision points
✅ **Role-Based Access Control** - Students, Wardens, Department Heads, Admin
✅ **Crawford Number Authentication** - Secure student identification
✅ **Real-Time Status Tracking** - Live updates on exeat requests
✅ **Comprehensive Audit Logging** - Full accountability trail
✅ **Automated Notifications** - Email alerts for status changes
✅ **Mobile Responsive** - Works on desktop and mobile devices

## 🏗️ Project Structure

```
student-exeat-management-system/
├── backend/              # Node.js/Express API
│   ├── src/
│   │   ├── models/      # Database models
│   │   ├── routes/      # API routes
│   │   ├── controllers/ # Route handlers
│   │   ├── middleware/  # Custom middleware
│   │   └── utils/       # Utilities & helpers
│   └── package.json
├── frontend/            # React/Next.js UI
│   ├── src/
│   │   ├── components/  # React components
│   │   ├── pages/       # Next.js pages
│   │   ├── store/       # State management
│   │   └── utils/       # Utilities
│   └── package.json
├── package.json         # Root monorepo
├── tsconfig.json        # TypeScript config
├── .env.example         # Environment template
└── README.md            # This file
```

## 🚀 Getting Started

### Prerequisites
- Node.js v18+
- npm or yarn
- MongoDB

### Installation

1. Clone the repository
```bash
git clone https://github.com/Divine-Sam/student-exeat-management-system.git
cd student-exeat-management-system
```

2. Install dependencies
```bash
npm install
```

3. Configure environment variables
```bash
cp .env.example .env
# Edit .env with your configuration
```

4. Start development servers
```bash
npm run dev
```

## 📋 System Roles

### Student
- Submit exeat requests
- View request status
- Track approval progress
- Receive notifications

### Warden
- Review exeat requests
- Approve/Reject requests
- View student information
- Generate reports

### Department Head
- Approve requests from warden
- View department statistics
- Manage department settings

### Admin
- System configuration
- User management
- View audit logs
- Generate comprehensive reports

## 🔐 Authentication

The system uses:
- **Crawford Number** for student identification
- **JWT (JSON Web Tokens)** for session management
- **Bcrypt** for password hashing
- **CORS** for API security

## 📊 Database Schema

### Collections
- `users` - User accounts and profiles
- `exeats` - Exeat requests
- `approvals` - Approval workflow tracking
- `audit_logs` - System activity logging
- `notifications` - User notifications

## 🔄 Exeat Workflow

```
Student Submits Request
        ↓
   Warden Reviews
        ↓
   Warden Approves/Rejects
        ↓
   Department Head Reviews (if approved)
        ↓
   Final Approval/Rejection
        ↓
   Student Notified
```

## 📦 API Endpoints

### Authentication
- `POST /api/auth/login` - User login
- `POST /api/auth/logout` - User logout
- `POST /api/auth/refresh` - Refresh token

### Exeat Management
- `GET /api/exeats` - List requests
- `POST /api/exeats` - Create request
- `GET /api/exeats/:id` - Get request details
- `PUT /api/exeats/:id/approve` - Approve request
- `PUT /api/exeats/:id/reject` - Reject request

### User Management
- `GET /api/users` - List users (Admin)
- `POST /api/users` - Create user (Admin)
- `GET /api/users/:id` - Get user profile
- `PUT /api/users/:id` - Update user

## 🧪 Testing

```bash
# Run all tests
npm test

# Run tests with coverage
npm run test:coverage
```

## 📚 Documentation

Detailed documentation available in the `/docs` directory:
- `API.md` - API documentation
- `DEPLOYMENT.md` - Deployment guide
- `DEVELOPMENT.md` - Development setup
- `ARCHITECTURE.md` - System architecture

## 🛠️ Development

```bash
# Start backend dev server
cd backend && npm run dev

# Start frontend dev server (in another terminal)
cd frontend && npm run dev
```

## 📝 License

MIT License - see LICENSE file for details

## 👨‍💻 Author

**Divine-Sam**

## 🤝 Contributing

Contributions are welcome! Please:
1. Fork the repository
2. Create a feature branch
3. Commit your changes
4. Push to the branch
5. Create a Pull Request
