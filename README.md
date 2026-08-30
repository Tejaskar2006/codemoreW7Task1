# JWT Auth Backend

A robust backend authentication mechanism using JSON Web Tokens (JWT) in Node.js and Express.

## Project Structure
- `server.js` - Main entry point
- `models/User.js` - User schema and password hashing
- `controllers/authController.js` - Register, login, and logout controllers
- `routes/authRoutes.js` - API routes
- `middleware/authMiddleware.js` - JWT verification middleware

## Setup Instructions

1. Clone the repository
2. Run `npm install` to install dependencies
3. Copy `.env.example` to `.env` and update the environment variables
   - Ensure you provide a strong `JWT_SECRET`
   - Set up your `MONGO_URI`
4. Run `npm start` to start the server, or `npm run dev` to start with nodemon

## Environment Variables

- `PORT`: The port the server runs on (default: 5000)
- `MONGO_URI`: The MongoDB connection string
- `JWT_SECRET`: Secret key used to sign JWTs
- `JWT_EXPIRES_IN`: JWT expiration time (e.g., `1h`)

## API Documentation

### Register User
- **URL**: `/api/auth/register`
- **Method**: `POST`
- **Body**: `{ "username": "user1", "password": "password123" }`

### Login User
- **URL**: `/api/auth/login`
- **Method**: `POST`
- **Body**: `{ "username": "user1", "password": "password123" }`
- **Returns**: JWT token

### Logout User
- **URL**: `/api/auth/logout`
- **Method**: `POST`
- **Notes**: Mostly handled client-side by deleting the token.

### Get Profile (Protected)
- **URL**: `/api/auth/profile`
- **Method**: `GET`
- **Headers**: `Authorization: Bearer <your_jwt_token>`
