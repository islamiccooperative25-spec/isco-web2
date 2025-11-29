# UNIOSUN Islamic CICS Cooperative Society Management System

A comprehensive web-based application for managing cooperative society operations including member management, loan processing, withdrawal requests, and financial reporting.

## 🌟 Features

- **Member Management**: Add, edit, and manage society members
- **Loan Management**: Process loan applications and track repayments
- **Withdrawal Requests**: Handle member withdrawal requests
- **Monthly Deductions**: Manage monthly savings and deductions
- **Financial Reporting**: Generate PDF and Excel reports
- **Role-based Access**: Separate admin and member dashboards
- **Secure Authentication**: JWT-based authentication with bcrypt password hashing

## 🛠️ Technology Stack

### Backend
- **Node.js** with Express.js
- **PostgreSQL** (Neon) - Database
- **JWT** - Authentication
- **bcryptjs** - Password encryption
- **Helmet** - Security headers
- **CORS** - Cross-origin resource sharing

### Frontend
- **React** - UI framework
- **React Router** - Client-side routing
- **Axios** - HTTP client
- **Tailwind CSS** - Styling
- **Lucide React** - Icons

## 📁 Project Structure

```
uniosun-islamic-cics/
├── api/                    # Vercel serverless functions
│   └── index.js           # API entry point for Vercel
├── client/                # React frontend
│   ├── public/
│   └── src/
│       ├── components/    # Reusable components
│       ├── context/       # React context (Auth)
│       ├── pages/         # Page components
│       ├── App.js         # Main app component
│       └── index.js       # Entry point
├── server/                # Express backend
│   ├── controllers/       # Request handlers
│   ├── db/               # Database configuration & schema
│   ├── middleware/       # Custom middleware
│   ├── routes/           # API routes
│   └── index.js          # Server entry point
├── .env                  # Environment variables (not in git)
├── .gitignore           # Git ignore rules
├── env.example          # Environment variables template
├── package.json         # Root dependencies
├── vercel.json          # Vercel configuration
├── DEPLOYMENT.md        # Deployment guide
└── README.md            # This file
```

## 🚀 Quick Start

### Prerequisites

- **Node.js** (v16 or higher)
- **npm** (comes with Node.js)
- **PostgreSQL database** (Neon recommended)

### Installation

1. **Clone the repository**
   ```bash
   git clone <repository-url>
   cd uniosun-islamic-cics
   ```

2. **Install dependencies**
   ```bash
   # Install root dependencies
   npm install
   
   # Install client dependencies
   cd client
   npm install
   cd ..
   ```

3. **Set up environment variables**
   ```bash
   # Copy the example file
   cp env.example .env
   
   # Edit .env and add your configuration
   # - DATABASE_URL: Your Neon PostgreSQL connection string
   # - JWT_SECRET: A secure random string (min 32 characters)
   ```

4. **Initialize the database**
   
   Run the schema in your PostgreSQL database:
   ```bash
   psql 'your-database-url' -f server/db/schema.sql
   ```
   
   Or use the Neon SQL Editor to run `server/db/schema.sql`

5. **Start the development server**
   ```bash
   npm run dev
   ```
   
   This starts both the backend (port 5000) and frontend (port 3000)

6. **Access the application**
   - Frontend: http://localhost:3000
   - Backend API: http://localhost:5000/api

## 🗄️ Database Setup

The system uses PostgreSQL (Neon). The schema includes:

- **users** - Member authentication and profiles
- **loans** - Loan applications and status
- **withdrawals** - Withdrawal requests
- **monthly_deductions** - Savings and repayment records

### Create Admin User

After running the app, register through the UI, then manually update the role:

```sql
UPDATE users SET role = 'admin' WHERE email = 'your-admin-email@example.com';
```

## 📝 Environment Variables

| Variable | Description | Example |
|----------|-------------|---------|
| `NODE_ENV` | Environment mode | `development` or `production` |
| `PORT` | Server port | `5000` |
| `DATABASE_URL` | PostgreSQL connection string | `postgresql://user:pass@host/db` |
| `JWT_SECRET` | JWT signing secret | (random 32+ char string) |
| `REACT_APP_API_URL` | API URL for React app | `http://localhost:5000/api` |

See `env.example` for the complete template.

## 🎯 Available Scripts

### Root Level

```bash
npm run dev          # Run both frontend and backend in development
npm run server       # Run only backend server
npm run client       # Run only frontend
npm run build        # Build client for production
npm run start        # Start production server
npm run vercel-build # Build for Vercel deployment
```

### Client Level

```bash
cd client
npm start            # Start React dev server
npm run build        # Build for production
npm test             # Run tests
```

## 🌐 Deployment

This project is optimized for **Vercel** deployment with a **Neon PostgreSQL** database.

### Deploy to Vercel

See the comprehensive [DEPLOYMENT.md](./DEPLOYMENT.md) guide for detailed instructions.

**Quick steps:**

1. Push code to GitHub
2. Import project in Vercel
3. Add environment variables:
   - `DATABASE_URL`
   - `JWT_SECRET`
   - `NODE_ENV=production`
   - `REACT_APP_API_URL=/api`
4. Deploy!

## 🔒 Security Features

- ✅ JWT-based authentication
- ✅ Bcrypt password hashing
- ✅ Helmet security headers
- ✅ CORS configuration
- ✅ Rate limiting
- ✅ SQL injection protection (parameterized queries)
- ✅ Environment variable protection

## 🧪 Testing

```bash
# Run client tests
cd client
npm test
```

## 📊 API Endpoints

### Authentication
- `POST /api/auth/register` - Register new user
- `POST /api/auth/login` - User login
- `GET /api/auth/me` - Get current user

### Members (Admin only)
- `GET /api/members` - Get all members
- `GET /api/members/:id` - Get single member
- `PUT /api/members/:id` - Update member
- `DELETE /api/members/:id` - Delete member

### Loans
- `GET /api/loans` - Get loans (filtered by role)
- `POST /api/loans` - Create loan application
- `PUT /api/loans/:id` - Update loan status (admin)

### Withdrawals
- `GET /api/withdrawals` - Get withdrawals (filtered by role)
- `POST /api/withdrawals` - Create withdrawal request
- `PUT /api/withdrawals/:id` - Update withdrawal status (admin)

### Health Check
- `GET /api/health` - API health status
- `GET /api/db` - Database connection test

## 🐛 Troubleshooting

### Port Already in Use

```bash
# Windows
netstat -ano | findstr :5000
taskkill /F /PID <PID>

# Linux/Mac
lsof -ti:5000 | xargs kill -9
```

### Database Connection Issues

- Verify `DATABASE_URL` in `.env`
- Check Neon database is active
- Ensure connection string includes `?sslmode=require`
- Verify network/firewall allows connection

### Build Errors

```bash
# Clear cache and reinstall
npm cache clean --force
rm -rf node_modules package-lock.json
npm install
cd client
rm -rf node_modules package-lock.json
npm install
```

## 📚 Documentation

- [Deployment Guide](./DEPLOYMENT.md) - Complete Vercel deployment instructions
- [Database Schema](./server/db/schema.sql) - PostgreSQL schema

## 👥 System Access

### Default Roles

- **Admin**: Full system access, can manage all members and approve requests
- **Member**: Personal dashboard, can apply for loans and withdrawals

### User Registration

Users can self-register, but will have 'member' role by default. Admins must be manually promoted in the database.

## 🔄 Development Workflow

1. Create feature branch: `git checkout -b feature/your-feature`
2. Make changes and test locally
3. Commit: `git commit -m "Description"`
4. Push: `git push origin feature/your-feature`
5. Create pull request
6. After merge, Vercel auto-deploys to production

## 📄 License

MIT License - see LICENSE file for details

## 🤝 Contributing

1. Fork the repository
2. Create your feature branch
3. Commit your changes
4. Push to the branch
5. Create a Pull Request

## 📞 Support

For issues and questions:
- Check the [DEPLOYMENT.md](./DEPLOYMENT.md) guide
- Review existing GitHub issues
- Create a new issue with detailed information

---

**Version**: 1.0.0  
**Last Updated**: November 2025  
**Maintained by**: UNIOSUN Islamic CICS Team