# /src/types

TypeScript type definitions.

## Files (planned)

- `user.ts` - User and authentication types
- `league.ts` - League and membership types
- `spider.ts` - Spider and stats types
- `battle.ts` - Battle and result types
- `board.ts` - Board, space, and movement types
- `chat.ts` - Message and chat types
- `api.ts` - API request/response types
- `navigation.ts` - Navigation parameter types

## Example Types

```typescript
// spider.ts
interface Spider {
  id: string;
  ownerId: string;
  photoUrl: string;
  species: Species;
  stats: SpiderStats;
  createdAt: Date;
}

interface SpiderStats {
  venom: number;
  speed: number;
  webCraft: number;
  ambush: number;
  durability: number;
  size: number;
  aggression: number;
  intelligence: number;
}
```
