# /backend/src/models

Database models and schemas.

## Models (planned)

### User
```typescript
{
  id: string;
  email: string;
  username: string;
  passwordHash: string;
  avatarUrl?: string;
  createdAt: Date;
}
```

### League
```typescript
{
  id: string;
  name: string;
  commissionerId: string;
  inviteCode: string;
  currentRound: number;
  pointsToWin: number;
  createdAt: Date;
}
```

### LeagueMember
```typescript
{
  id: string;
  leagueId: string;
  userId: string;
  boardPosition: number;
  points: number;
  suspendedUntil?: Date;
  joinedAt: Date;
}
```

### Spider
```typescript
{
  id: string;
  ownerId: string;
  leagueId: string;
  photoUrl: string;
  species: string;
  stats: JSON; // SpiderStats object
  createdAt: Date;
}
```

### Message
```typescript
{
  id: string;
  leagueId: string;
  userId: string;
  content: string;
  type: 'text' | 'spider' | 'battle' | 'system';
  metadata?: JSON;
  createdAt: Date;
}
```

### Battle
```typescript
{
  id: string;
  leagueId: string;
  challengerId: string;
  defenderId: string;
  challengerSpiderId: string;
  defenderSpiderId: string;
  winnerId?: string;
  battleLog: JSON;
  createdAt: Date;
}
```

### Vote
```typescript
{
  id: string;
  leagueId: string;
  targetUserId: string;
  initiatorUserId: string;
  reason: string;
  punishmentType: string;
  status: 'pending' | 'passed' | 'failed';
  votesFor: string[];
  votesAgainst: string[];
  expiresAt: Date;
}
```
