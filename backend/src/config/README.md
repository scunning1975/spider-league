# /backend/src/config

Configuration management.

## Files (planned)

- `index.ts` - Main config export
- `database.ts` - Database connection config
- `auth.ts` - JWT secrets, token expiry
- `storage.ts` - S3/file storage config
- `gameRules.ts` - Game constants (can be shared with frontend)

## Environment Variables

```env
# .env.example
NODE_ENV=development
PORT=3000

# Database
DATABASE_URL=postgresql://user:pass@localhost:5432/spiderleague
REDIS_URL=redis://localhost:6379

# Auth
JWT_SECRET=your-secret-key
JWT_EXPIRES_IN=7d

# Storage
AWS_ACCESS_KEY_ID=xxx
AWS_SECRET_ACCESS_KEY=xxx
AWS_S3_BUCKET=spider-league-photos

# ML Service
ML_API_URL=https://api.example.com/identify
ML_API_KEY=xxx
```

## Config Pattern

```typescript
// index.ts
export const config = {
  port: process.env.PORT || 3000,
  database: {
    url: process.env.DATABASE_URL,
  },
  jwt: {
    secret: process.env.JWT_SECRET,
    expiresIn: process.env.JWT_EXPIRES_IN || '7d',
  },
  // ...
};
```
