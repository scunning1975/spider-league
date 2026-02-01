# /backend/src/routes

API route definitions.

## Files (planned)

- `index.ts` - Main router, mounts all sub-routers
- `auth.ts` - Authentication routes
- `leagues.ts` - League management routes
- `spiders.ts` - Spider routes
- `battles.ts` - Battle routes
- `chat.ts` - Chat/message routes
- `votes.ts` - Voting routes
- `board.ts` - Board state routes

## Route Structure

```typescript
// leagues.ts
import { Router } from 'express';
import { authenticate } from '../middleware/auth';
import * as leagueController from '../controllers/leagueController';

const router = Router();

router.use(authenticate); // All league routes require auth

router.get('/', leagueController.getUserLeagues);
router.post('/', leagueController.createLeague);
router.get('/:id', leagueController.getLeague);
router.post('/:id/join', leagueController.joinLeague);
router.delete('/:id/leave', leagueController.leaveLeague);

export default router;
```
