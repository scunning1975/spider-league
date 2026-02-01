# /docs/api

API documentation.

## Contents (planned)

- `openapi.yaml` - OpenAPI 3.0 specification
- `websocket.md` - WebSocket events documentation
- `errors.md` - Error codes and handling

## API Overview

### Base URL
```
Production: https://api.spiderleague.app/v1
Development: http://localhost:3000/v1
```

### Authentication
All endpoints (except auth) require Bearer token:
```
Authorization: Bearer <jwt_token>
```

### Endpoints Summary

| Method | Path | Description |
|--------|------|-------------|
| POST | /auth/register | Create account |
| POST | /auth/login | Login |
| GET | /leagues | List user's leagues |
| POST | /leagues | Create league |
| POST | /leagues/:id/join | Join league |
| GET | /leagues/:id | Get league details |
| GET | /leagues/:id/chat | Get messages |
| POST | /leagues/:id/spiders | Submit spider |
| GET | /leagues/:id/board | Get board state |
| POST | /battles | Start battle |
| POST | /votes | Cast punishment vote |

### WebSocket Events

| Event | Direction | Description |
|-------|-----------|-------------|
| `message` | Server → Client | New chat message |
| `spider_submitted` | Server → Client | New spider in league |
| `battle_started` | Server → Client | Battle initiated |
| `battle_result` | Server → Client | Battle outcome |
| `board_update` | Server → Client | Board position changed |
| `vote_started` | Server → Client | New punishment vote |
| `vote_result` | Server → Client | Vote concluded |
