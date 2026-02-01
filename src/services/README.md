# /src/services

Business logic and external service integrations.

## Structure

```
services/
├── api/      # Backend API communication
├── ml/       # Machine learning / spider identification
└── storage/  # Local storage and caching
```

## Guidelines

- Services handle all external communication
- Keep services stateless when possible
- Use TypeScript interfaces for all request/response types
- Handle errors consistently
