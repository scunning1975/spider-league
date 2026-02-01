# /src/services/api

Backend API communication layer.

## Files (planned)

- `client.ts` - Base HTTP client (axios/fetch wrapper)
- `auth.ts` - Authentication endpoints
- `leagues.ts` - League CRUD and membership
- `spiders.ts` - Spider submission and management
- `battles.ts` - Battle initiation and results
- `chat.ts` - Message sending (if not using WebSocket)
- `votes.ts` - Punishment voting system
- `websocket.ts` - Real-time connection for chat

## API Client Features

- Authentication token management
- Request/response interceptors
- Error handling and retry logic
- TypeScript response types
