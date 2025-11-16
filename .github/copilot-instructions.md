# Copilot Instructions for React Auth App Backend

## Architecture Overview

This is a JWT-based authentication backend for a React frontend, using a standard Express + MongoDB stack. The project follows a clean MVC architecture with routes → controllers → models pattern.

**Key Components:**
- **Authentication Flow**: Dual-token system (access + refresh tokens) with cookies support
- **Frontend Integration**: CORS configured for `http://localhost:3000` with credentials enabled
- **Database**: MongoDB via Mongoose with validation at the schema level
- **Security**: bcryptjs for password hashing, JWT for token generation

## Critical Patterns

### Token Management (Dual-Token System)
- **Access tokens**: Short-lived (JWT_EXPIRE env var), used for API authentication
- **Refresh tokens**: Long-lived (JWT_REFRESH_EXPIRE env var), stored in User model
- Refresh tokens are stored in the database (`User.refreshToken` field) and validated server-side
- Both tokens generated in `controllers/auth.controller.js` via `generateTokens()` helper
- Logout invalidates refresh tokens by setting `user.refreshToken = null`

### Mongoose Field Selection Pattern
Critical fields use `select: false` in schemas and must be explicitly selected:
```javascript
// Password and refreshToken are hidden by default
const user = await User.findOne({ email }).select('+password'); // Login
const user = await User.findById(id).select('+refreshToken'); // Refresh validation
```

### Authentication Middleware
Protected routes use `authenticateToken` middleware that:
1. Extracts Bearer token from `Authorization` header
2. Verifies JWT and fetches user (excludes password via `.select('-password')`)
3. Attaches user to `req.user` for controller access
4. Returns 401 (no token), 403 (invalid token), or 404 (user not found)

## Environment Configuration

Required `.env` variables (not committed to repo):
```
MONGODB_URI=mongodb://localhost:27017/react-auth-app
JWT_SECRET=your_access_token_secret
JWT_EXPIRE=15m
JWT_REFRESH_SECRET=your_refresh_token_secret
JWT_REFRESH_EXPIRE=7d
PORT=3001
NODE_ENV=development
```

## Development Workflow

**Start development server**: `npm run dev` (uses nodemon)  
**Start production server**: `npm start`  
**Health check endpoint**: `GET /api/health`

### Adding New Protected Routes
1. Create controller function in `controllers/`
2. Define route in appropriate `routes/*.routes.js` file
3. Add `authenticateToken` middleware: `router.get('/endpoint', authenticateToken, controller.function)`
4. Access authenticated user via `req.user._id` in controller

### Error Handling Convention
- Controllers use try-catch with `console.error()` logging
- Return JSON errors with `{ message: string, error?: string }`
- Status codes: 400 (validation), 401 (unauthorized), 403 (forbidden), 404 (not found), 409 (conflict), 500 (server error)
- Global error handler in `server.js` shows stack traces only in development mode

## Data Flow Example: User Login
1. `POST /api/auth/login` → `routes/auth.routes.js` → `authController.login`
2. Controller validates input, finds user with `.select('+password')`
3. `user.comparePassword()` method (defined in User model) validates credentials
4. `generateTokens()` creates access + refresh JWT tokens
5. Refresh token saved to user document, both tokens returned in response
6. Frontend stores tokens (typically in localStorage or httpOnly cookies)
7. Subsequent requests include access token in `Authorization: Bearer <token>` header

## Mongoose Schema Hooks
User model has automatic behaviors via middleware:
- **Pre-save hook**: Auto-hashes password when modified using bcryptjs (salt rounds: 10)
- **Pre-save hook**: Updates `updatedAt` timestamp on every save
- **Instance method**: `comparePassword(candidate)` returns boolean for password validation
