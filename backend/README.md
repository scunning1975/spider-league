# /backend

Backend API server for Spider League.

## Tech Stack (planned)

- **Runtime**: Node.js
- **Framework**: Express.js or Fastify
- **Language**: TypeScript
- **Database**: PostgreSQL (users, leagues, spiders) + Redis (sessions, real-time)
- **Real-time**: Socket.io for chat
- **Auth**: JWT tokens
- **File Storage**: AWS S3 or similar for spider photos

## Structure

```
backend/
├── src/
│   ├── controllers/   # Request handlers
│   ├── models/        # Database models/schemas
│   ├── routes/        # API route definitions
│   ├── services/      # Business logic
│   ├── middleware/    # Auth, validation, error handling
│   ├── utils/         # Helper functions
│   └── config/        # Environment and app config
├── package.json
├── tsconfig.json
└── .env.example
```

## API Endpoints (planned)

- `POST /auth/register` - Create account
- `POST /auth/login` - Login
- `GET /leagues` - List user's leagues
- `POST /leagues` - Create league
- `POST /leagues/:id/join` - Join league
- `GET /leagues/:id/chat` - Get chat messages
- `POST /leagues/:id/spiders` - Submit spider
- `POST /battles` - Initiate battle
- `POST /votes` - Cast punishment vote
