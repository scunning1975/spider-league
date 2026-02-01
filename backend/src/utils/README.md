# /backend/src/utils

Backend utility functions.

## Files (planned)

- `jwt.ts` - JWT token creation and verification
- `password.ts` - Password hashing (bcrypt)
- `random.ts` - Random number generation for game mechanics
- `battleCalculator.ts` - Battle outcome calculation
- `boardLogic.ts` - Board space effects
- `validation.ts` - Common validation helpers
- `errors.ts` - Custom error classes
- `logger.ts` - Logging utility

## Example

```typescript
// battleCalculator.ts
export const calculateBattleOutcome = (
  attacker: SpiderStats,
  defender: SpiderStats
): { winner: 'attacker' | 'defender'; log: BattleEvent[] } => {
  // Apply type advantages
  // Roll for critical hits
  // Calculate damage
  // Return winner and battle log
};
```
