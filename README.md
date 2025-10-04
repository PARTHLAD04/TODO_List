# MERN Stack Todo Application with Authentication

A full-stack MERN (MongoDB, Express.js, React, Node.js) application with secure user authentication using JWT tokens and bcrypt password hashing. Features a modern, responsive UI built with Tailwind CSS.

## Features

- 🔐 **User Authentication**: Secure signup and login with email/password
- 🔒 **Password Security**: Bcrypt hashing with salt rounds
- 🎫 **JWT Tokens**: Secure token-based authentication
- 🛡️ **Protected Routes**: Middleware-protected API endpoints
- 📱 **Responsive Design**: Modern UI built with Tailwind CSS
- 🎨 **Beautiful Forms**: Styled login/signup forms with validation
- ✅ **Todo Management**: Full CRUD operations for authenticated users
- 🚫 **Error Handling**: Comprehensive error handling and validation

## Tech Stack

### Backend
- **Node.js** - Runtime environment
- **Express.js** - Web framework
- **MongoDB** - Database
- **Mongoose** - ODM for MongoDB
- **bcryptjs** - Password hashing
- **jsonwebtoken** - JWT token generation and verification
- **express-validator** - Input validation
- **cors** - Cross-origin resource sharing
- **dotenv** - Environment variable management

### Frontend
- **React** - UI library
- **React Router** - Client-side routing
- **Axios** - HTTP client
- **Tailwind CSS** - Utility-first CSS framework
- **Context API** - State management

## Project Structure

```
todo-mern/
├── client/                 # React frontend
│   ├── public/
│   │   └── index.html
│   ├── src/
│   │   ├── components/     # React components
│   │   │   ├── Login.js    # Login form with Tailwind styling
│   │   │   ├── Signup.js   # Signup form with Tailwind styling
│   │   │   ├── Dashboard.js # Todo dashboard
│   │   │   ├── Navbar.js   # Navigation bar
│   │   │   └── ProtectedRoute.js # Route protection
│   │   ├── context/
│   │   │   └── AuthContext.js # Authentication state management
│   │   ├── services/
│   │   │   ├── authService.js # Authentication API calls
│   │   │   └── todoService.js # Todo API calls
│   │   ├── App.css         # Custom styles
│   │   ├── App.js          # Main app component
│   │   ├── index.css       # Tailwind imports
│   │   └── index.js        # React entry point
│   ├── package.json        # Frontend dependencies
│   ├── tailwind.config.js  # Tailwind configuration
│   └── postcss.config.js   # PostCSS configuration
├── server/                 # Express backend
│   ├── middleware/
│   │   └── auth.js         # JWT authentication middleware
│   ├── models/
│   │   ├── Todo.js         # Todo model
│   │   └── User.js         # User model with validation
│   ├── routes/
│   │   ├── auth.js         # Authentication routes
│   │   └── todos.js        # Todo routes
│   ├── .env                # Environment variables
│   ├── package.json        # Backend dependencies
│   └── server.js           # Main server file
└── README.md
```

## Setup Instructions

### Prerequisites
- Node.js (v14 or higher)
- MongoDB (local installation or MongoDB Atlas)
- npm or yarn

### Backend Setup

1. Navigate to the server directory:
   ```bash
   cd server
   ```

2. Install dependencies:
   ```bash
   npm install
   ```

3. Create a `.env` file in the server directory with the following variables:
   ```env
   PORT=5000
   MONGODB_URI=mongodb://localhost:27017/todo-mern-auth
   JWT_SECRET=your-super-secret-jwt-key-here
   NODE_ENV=development
   ```

4. Start the server:
   ```bash
   npm run dev
   ```

### Frontend Setup

1. Navigate to the client directory:
   ```bash
   cd client
   ```

2. Install dependencies:
   ```bash
   npm install
   ```

3. Start the development server:
   ```bash
   npm start
   ```

## API Endpoints

### Authentication Routes

#### POST /api/auth/signup
Register a new user account.

**Request Body:**
```json
{
  "email": "user@example.com",
  "password": "password123"
}
```

**Response:**
```json
{
  "success": true,
  "message": "User registered successfully",
  "token": "jwt_token_here",
  "user": {
    "id": "user_id",
    "email": "user@example.com",
    "createdAt": "2023-12-01T00:00:00.000Z"
  }
}
```

#### POST /api/auth/login
Authenticate user and receive JWT token.

**Request Body:**
```json
{
  "email": "user@example.com",
  "password": "password123"
}
```

**Response:**
```json
{
  "success": true,
  "message": "Login successful",
  "token": "jwt_token_here",
  "user": {
    "id": "user_id",
    "email": "user@example.com",
    "createdAt": "2023-12-01T00:00:00.000Z"
  }
}
```

#### GET /api/auth/me
Get current user information (requires authentication).

**Headers:**
```
Authorization: Bearer jwt_token_here
```

**Response:**
```json
{
  "success": true,
  "user": {
    "id": "user_id",
    "email": "user@example.com",
    "createdAt": "2023-12-01T00:00:00.000Z"
  }
}
```

### Todo Routes (Protected)

#### GET /api/todos
Get all todos for the authenticated user.

#### POST /api/todos
Create a new todo.

**Request Body:**
```json
{
  "title": "My Todo",
  "description": "Todo description"
}
```

#### PUT /api/todos/:id
Update a todo.

**Request Body:**
```json
{
  "title": "Updated Todo",
  "description": "Updated description",
  "completed": true
}
```

#### DELETE /api/todos/:id
Delete a todo.

## Security Features

### Password Security
- **bcryptjs**: Passwords are hashed using bcrypt with 12 salt rounds
- **Salt Generation**: Unique salt for each password
- **Secure Storage**: Passwords are never stored in plain text

### JWT Authentication
- **Token Expiration**: JWT tokens expire after 7 days
- **Secure Storage**: Tokens stored in localStorage (client-side)
- **Automatic Refresh**: Tokens are automatically refreshed on API calls
- **Protected Routes**: All todo operations require valid JWT token

### Input Validation
- **Email Validation**: Proper email format validation
- **Password Requirements**: Minimum 6 characters
- **Sanitization**: Input sanitization using express-validator

### Error Handling
- **Comprehensive Errors**: Detailed error messages for debugging
- **User-Friendly Messages**: Clear messages for end users
- **Security**: Sensitive information not exposed in errors

## Usage

1. **Sign Up**: Create a new account with email and password
2. **Login**: Authenticate with your credentials
3. **Dashboard**: Access your personal todo dashboard
4. **Manage Todos**: Create, edit, delete, and mark todos as complete
5. **Logout**: Securely log out of your account

## Environment Variables

### Server Environment Variables

| Variable | Description | Default |
|----------|-------------|---------|
| `PORT` | Server port | 5000 |
| `MONGODB_URI` | MongoDB connection string | mongodb://localhost:27017/todo-mern-auth |
| `JWT_SECRET` | Secret key for JWT signing | (required) |
| `NODE_ENV` | Environment mode | development |

## Development

### Available Scripts

#### Server
- `npm start` - Start production server
- `npm run dev` - Start development server with nodemon

#### Client
- `npm start` - Start development server
- `npm build` - Build for production
- `npm test` - Run tests

## Deployment

### Backend Deployment
1. Set environment variables in production
2. Use a process manager like PM2
3. Configure reverse proxy (nginx)

### Frontend Deployment
1. Build the React app: `npm run build`
2. Serve static files from a web server
3. Configure proxy for API calls

## Contributing

1. Fork the repository
2. Create a feature branch
3. Make your changes
4. Add tests if applicable
5. Submit a pull request

## License

MIT License - see LICENSE file for details.

## Support

For support, please contact the development team or create an issue in the repository.
