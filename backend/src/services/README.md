# /backend/src/services

Core business logic layer.

## Services (planned)

- `authService.ts` - User authentication, token management
- `leagueService.ts` - League creation, membership, settings
- `spiderService.ts` - Spider CRUD, stat validation
- `battleService.ts` - Battle resolution, outcome calculation
- `boardService.ts` - Board state, movement, space effects
- `chatService.ts` - Message storage and retrieval
- `voteService.ts` - Vote tallying, punishment application
- `notificationService.ts` - Push notification dispatch
- `mlService.ts` - Communication with ML model for spider ID

## Service Pattern

Services contain business logic and interact with models:

```typescript
// battleService.ts
export const resolveBattle = async (
  challengerSpider: Spider,
  defenderSpider: Spider
): Promise<BattleResult> => {
  // Calculate type advantages
  // Apply randomization
  // Determine winner
  // Return result with battle log
};
```

Controllers call services; services call models.
