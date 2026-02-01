# /backend/src/controllers

Request handlers that process incoming HTTP requests.

## Controllers (planned)

- `authController.ts` - Login, register, logout, token refresh
- `leagueController.ts` - League CRUD, join/leave, settings
- `spiderController.ts` - Spider submission, roster, stats
- `battleController.ts` - Battle initiation, resolution
- `chatController.ts` - Message history (real-time via WebSocket)
- `voteController.ts` - Punishment voting
- `boardController.ts` - Board state, movement

## Pattern

Controllers should:
1. Parse and validate request data
2. Call appropriate service methods
3. Format and return response
4. Handle errors appropriately

```typescript
export const submitSpider = async (req: Request, res: Response) => {
  const { leagueId, photoUrl, species, stats } = req.body;
  const userId = req.user.id;

  const spider = await spiderService.create({ userId, leagueId, photoUrl, species, stats });

  res.status(201).json(spider);
};
```
