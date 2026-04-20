# Creator's Platform Backend

Node.js + Express backend for a Creator's Platform.

## Features
- MongoDB connection via Mongoose
- User registration and CRUD operations
- Password hashing with bcrypt
- REST API routes for user management
- Environment variable configuration

## Setup
1. Copy `.env.example` to `.env`
2. Set `MONGODB_URI` and optional `PORT`
3. Install dependencies:

```bash
npm install
```

4. Start the server:

```bash
npm start
```

## API Endpoints
- `POST /api/users/register` - register a new user
- `GET /api/users` - list all users
- `GET /api/users/:id` - get a user by ID
- `PUT /api/users/:id` - update a user
- `DELETE /api/users/:id` - delete a user

## Notes
- Passwords are hashed before storage
- Password fields are excluded from API responses
- `.env` is ignored by git
