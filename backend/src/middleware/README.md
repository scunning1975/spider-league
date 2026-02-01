# /backend/src/middleware

Express middleware functions.

## Middleware (planned)

### Authentication
- `auth.ts` - JWT verification, user injection into request

### Validation
- `validate.ts` - Request body/params validation using Joi or Zod

### Error Handling
- `errorHandler.ts` - Global error handler
- `notFound.ts` - 404 handler

### Rate Limiting
- `rateLimiter.ts` - Prevent API abuse

### League Access
- `leagueAccess.ts` - Verify user is member of league
- `commissionerOnly.ts` - Verify user is league commissioner
- `notSuspended.ts` - Block suspended users from certain actions

## Usage

```typescript
// In routes
router.post('/spiders',
  authenticate,
  leagueAccess,
  notSuspended,
  validate(spiderSchema),
  spiderController.submit
);
```
